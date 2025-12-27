# Troubleshooting Guide - Week 5 Gateway Firmware

---

## Build Issues

### Error: `use of undeclared crate or module`

**Symptoms**:
```
error[E0433]: failed to resolve: use of undeclared crate or module `usb_device`
```

**Cause**: Missing dependency in Cargo.toml

**Solution**:
```toml
# Add to [dependencies] section:
usbd-serial = "0.2"
usb-device = "0.3"
bmp280 = "0.2"
```

Run `cargo clean && cargo build --release`

---

### Error: `cannot find type BMP280 in this scope`

**Symptoms**:
```
error[E0412]: cannot find type `BMP280` in this scope
```

**Cause**: Missing import statement

**Solution**:
Add to imports in main.rs:
```rust
use bmp280::{BMP280, Oversampling, IIRFilter, PowerMode};
```

---

### Error: `static contains unimplemented expression`

**Symptoms**:
```
error: static contains unimplemented expression
  --> src/main.rs:XXX
   | static mut EP_MEMORY: [u32; 1024] = [0; 1024];
```

**Cause**: This is actually fine - it's a const initialization

**Solution**: Ensure using `static mut` not `const`. If error persists, move declaration to module scope (outside function).

---

## USB Enumeration Issues

### USB Device Not Appearing

**Symptoms**: No `/dev/ttyACM0` after flashing

**Debug Steps**:

1. **Check USB cable**: Ensure it's a data cable, not charge-only
   ```bash
   lsusb
   # Should see STMicroelectronics device
   ```

2. **Check dmesg for errors**:
   ```bash
   dmesg | tail -30
   # Look for USB device messages
   ```

3. **Verify GPIO pins**:
   - PA11 and PA12 must be configured as alternate function
   - Check pin configuration in code

4. **Check USB interrupt handler**:
   - Must call `usb_device.poll()` regularly
   - Verify `#[task(binds = OTG_FS)]` is present

---

### Device Appears then Disappears

**Symptoms**: `/dev/ttyACM0` appears briefly then vanishes

**Causes**:
1. USB polling not happening (interrupt handler issue)
2. Firmware crash after USB init
3. USB descriptors invalid

**Debug**:
```bash
# Watch USB events in real-time
sudo udevadm monitor --environment --udev

# Check if device is resetting repeatedly
dmesg -w
```

**Solution**:
- Add defmt logging in USB interrupt handler
- Verify endpoint memory is static mut
- Check USB device builder configuration

---

### Permission Denied on `/dev/ttyACM0`

**Symptoms**:
```bash
$ cat /dev/ttyACM0
cat: /dev/ttyACM0: Permission denied
```

**Cause**: User not in `dialout` group

**Solution**:
```bash
# Add user to dialout group
sudo usermod -a -G dialout $USER

# Log out and log back in, then verify
groups
# Should see "dialout" in the list

# Or change permissions temporarily (not recommended)
sudo chmod 666 /dev/ttyACM0
```

---

## BMP280 Sensor Issues

### BMP280 Init Failed

**Symptoms**:
```
defmt: BMP280 init failed
PANIC: BMP280 init failed
```

**Causes**:
1. Wrong I2C address (0x76 vs 0x77)
2. SDO pin not connected to GND
3. I2C bus wiring issue
4. BMP280 not powered

**Debug Steps**:

1. **Check I2C address**:
   ```rust
   // Try both addresses
   bmp280::i2c::Address::SdoGnd  // 0x76 (SDO → GND)
   bmp280::i2c::Address::SdoVdd  // 0x77 (SDO → VDD)
   ```

2. **Scan I2C bus** (use logic analyzer or add scanner code):
   ```rust
   for addr in 0x00..=0x7F {
       if i2c.write(addr, &[]).is_ok() {
           defmt::info!("Found device at 0x{:02X}", addr);
       }
   }
   ```

3. **Check wiring**:
   - VCC → 3.3V
   - GND → GND
   - SCL → PB8
   - SDA → PB9
   - SDO → GND (for 0x76 address)

---

### BMP280 Readings Invalid

**Symptoms**: Temperature reads 0.0 or pressure reads 0.0

**Causes**:
1. Sensor not reset before configuration
2. Insufficient delay after reset
3. Sensor in wrong power mode
4. Configuration not applied

**Solution**:
```rust
// Proper initialization sequence
bmp.reset().ok();
for _ in 0..100000 { cortex_m::asm::nop(); }  // ~10ms delay

let config = bmp280::Config {
    temperature_oversampling: Oversampling::X2,
    pressure_oversampling: Oversampling::X16,
    iir_filter: IIRFilter::Coefficient4,
};
bmp.set_config(config).ok();
bmp.set_control(PowerMode::Normal).ok();  // Must be Normal, not Sleep

// Wait for first measurement
for _ in 0..100000 { cortex_m::asm::nop(); }
```

---

## Runtime Issues

### No JSON Output on USB

**Symptoms**: `/dev/ttyACM0` exists but `cat` shows nothing

**Debug**:

1. **Check if Node 1 is transmitting**:
   - Verify Node 1 is flashed and running
   - Check Node 1 OLED shows sensor readings

2. **Check LoRa reception**:
   - Add defmt logging in uart4_handler
   - Verify UART interrupt is firing
   - Check packets_received counter

3. **Check USB write**:
   ```rust
   // Add debug logging
   let json = format_json_telemetry(...);
   defmt::info!("Sending JSON: {}", json.as_str());
   let bytes_written = serial.write(json.as_bytes());
   defmt::info!("Wrote {} bytes", bytes_written.unwrap_or(0));
   ```

---

### Garbled JSON Output

**Symptoms**: Partial or corrupted JSON in USB output

**Causes**:
1. USB write buffer overflow
2. Concurrent writes from multiple tasks
3. JSON buffer too small

**Solution**:
```rust
// Ensure writes are atomic with lock
cx.shared.usb_serial.lock(|serial| {
    let json = format_json_telemetry(...);
    // Write complete JSON in one call
    let _ = serial.write(json.as_bytes());
});

// Increase buffer if needed
heapless::String<512> → heapless::String<768>
```

---

### System Hangs After USB Disconnect

**Symptoms**: Gateway stops responding when USB cable unplugged

**Cause**: Code blocking on USB write when device disconnected

**Solution**: USB writes should never block. Use non-blocking writes:
```rust
// Write returns error if USB disconnected - that's OK
let _ = serial.write(json.as_bytes());  // Use let _ = to ignore errors
```

**User preference**: System should continue silently when USB disconnected (Week 5 design decision).

---

## Display Issues

### OLED Not Updating

**Symptoms**: Display frozen or showing stale data

**Causes**:
1. I2C bus conflict between BMP280 and display
2. Display update in wrong task
3. Lock contention

**Debug**:
```rust
defmt::info!("Display update start");
cx.shared.display.lock(|disp| {
    // ... display code ...
    defmt::info!("Display flush complete");
});
```

**Solution**:
- Display updates should only happen in tim2_handler
- BMP280 reads should use separate I2C proxy
- Ensure flush() is called after drawing

---

### Display Shows Wrong Data

**Symptoms**: Temperature/pressure values don't make sense

**Causes**:
1. Unit conversion error (centidegrees, basis points)
2. Float formatting issue
3. Cached data not updating

**Fix Unit Conversions**:
```rust
// Node 1 data (from binary protocol)
let temp = parsed.sensor_data.temperature as f32 / 10.0;  // centidegrees → °C
let hum = parsed.sensor_data.humidity as f32 / 100.0;     // basis points → %

// BMP280 data (already in correct units)
let gw_temp = gateway_temp;    // Already in °C
let gw_press = gateway_pressure; // Already in hPa
```

---

## Performance Issues

### High CPU Usage

**Symptoms**: LED blinks slowly or erratically

**Cause**: Interrupt handlers doing too much work

**Solution**:
- USB interrupt: should only call `poll()` - no logging!
- UART interrupt: drain bytes, defer processing
- Timer interrupt: can do more work (lower priority)

---

### Slow USB Output

**Symptoms**: Long delay between LoRa RX and JSON appearing on desktop

**Debug**:
Add timestamps to track latency:
```rust
defmt::info!("Packet RX at {}", uptime_ms);
// ... processing ...
defmt::info!("USB TX at {}", uptime_ms);
```

**Expected latency**: <100ms from LoRa RX to USB TX

---

## Compilation Warnings

### `unused variable` or `unused import`

**Solution**: Remove or prefix with underscore:
```rust
let _ = result;  // Explicitly ignore result
use some_module as _;  // Import for trait, not direct use
```

---

### `field is never read`

**Cause**: Struct field defined but not used

**Solution**:
- Remove if truly unused
- Or prefix with `_`: `_field_name`
- Or use `#[allow(dead_code)]` if intentionally keeping for future

---

## Testing Checklist

When things aren't working, test in order:

1. ✅ **Build succeeds**: `cargo build --release`
2. ✅ **Flash succeeds**: `probe-rs run ...`
3. ✅ **LED blinks**: Indicates timer interrupt working
4. ✅ **USB enumeration**: `ls /dev/ttyACM0`
5. ✅ **BMP280 reads**: Check defmt logs for sensor values
6. ✅ **LoRa RX works**: Flash Node 1, check Node 2 OLED updates
7. ✅ **JSON output**: `cat /dev/ttyACM0`
8. ✅ **End-to-end**: Node 1 → LoRa → Node 2 → USB → Desktop

---

## Getting Help

If stuck after trying above:

1. **Check defmt logs** via RTT:
   ```bash
   probe-rs run ... # Logs appear in terminal
   ```

2. **Use logic analyzer**:
   - I2C bus (check BMP280 communication)
   - UART (check LoRa RX)

3. **Compare to Week 3**:
   - Week 3 LoRa RX worked - what changed?
   - Restore Week 3 binary, verify hardware OK

4. **Review NOTES.md** for design rationale

5. **Consult plan file** for expected behavior

---

*Last Updated*: 2025-12-27
*Will be updated as issues are discovered during implementation*
