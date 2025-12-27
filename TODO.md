# Week 5 Local TODO

**Week Focus**: Gateway Firmware Implementation
**Started**: 2025-12-27

---

## Implementation Tasks

### Phase 1: Setup ✅
- [x] Copy memory.x from Week 3
- [x] Copy .cargo/config.toml from Week 3
- [x] Add USB dependencies (usbd-serial, usb-device)
- [x] Add BMP280 dependency
- [x] Add USB imports to main.rs
- [x] Add BMP280 imports to main.rs
- [x] Define USB type aliases

### Phase 2: RTIC Resources ✅
- [x] Add USB resources to Shared struct (usb_serial, usb_device)
- [x] Add BMP280 to Shared struct
- [x] Add gateway_temp, gateway_pressure to Shared
- [x] Add crc_errors counter to Shared
- [x] Add uptime_ms to Local struct

### Phase 3: Initialization 🔄
- [x] USB peripheral initialization in init()
- [x] BMP280 sensor initialization in init()
- [x] USB interrupt handler (OTG_FS)
- [ ] **NEXT**: Test build and fix compilation errors

### Phase 4: BMP280 Reading
- [ ] Add BMP280 reading to tim2_handler
- [ ] Cache temperature in gateway_temp
- [ ] Cache pressure in gateway_pressure
- [ ] Add error handling for sensor read failures

### Phase 5: JSON Formatting
- [ ] Create format_json_telemetry() function
- [ ] Include timestamp_ms field
- [ ] Include node_1 sensor data
- [ ] Include node_2 (BMP280) data
- [ ] Include signal quality (RSSI, SNR)
- [ ] Include statistics (packets_received, crc_errors)
- [ ] Add newline terminator

### Phase 6: USB Output
- [ ] Call format_json_telemetry() in uart4_handler
- [ ] Write JSON to usb_serial after successful packet parse
- [ ] Handle CRC errors (increment crc_errors counter)
- [ ] Test with `cat /dev/ttyACM0`

### Phase 7: Enhanced OLED Display
- [ ] Update tim2_handler for 6-line layout
- [ ] Add BMP280 pressure display (Line 2)
- [ ] Add uptime in HH:MM:SS format (Line 3)
- [ ] Add USB connection indicator (Line 4)
- [ ] Add CRC errors counter (Line 6)
- [ ] Test display fits in 128x64 screen

### Phase 8: Testing
- [ ] Build without warnings
- [ ] Flash to Node 2
- [ ] Verify USB enumeration (`/dev/ttyACM0`)
- [ ] Verify BMP280 reads temperature/pressure
- [ ] Verify OLED shows all metrics
- [ ] Flash Node 1 with Week 3 firmware
- [ ] End-to-end test: Node 1 → Node 2 → Desktop JSON
- [ ] Test USB disconnect behavior (continue silently)
- [ ] Test USB reconnect (output resumes)

### Phase 9: Documentation
- [x] Create README.md
- [x] Create NOTES.md
- [x] Create TROUBLESHOOTING.md
- [x] Create TODO.md (this file)
- [ ] Update README with actual wiring diagram
- [ ] Add example JSON output to README
- [ ] Document any issues encountered
- [ ] Run `cargo fmt`
- [ ] Final review

---

## Hardware Setup Tasks

- [x] **Wire BMP280 to Node 2**:
  - [x] VCC → 3.3V
  - [x] GND → GND
  - [x] SCL → PB8 (shared with OLED)
  - [x] SDA → PB9 (shared with OLED)
  - [x] SDO → GND (for 0x76 address)
- [ ] Verify I2C connections with logic analyzer (optional)
- [ ] Test BMP280 with simple read before integration

---

## Current Status

**What works**:
- ✅ Project setup complete
- ✅ Dependencies added
- ✅ Type definitions added
- ✅ RTIC resources configured
- ✅ USB initialization code written
- ✅ BMP280 initialization code written
- ✅ USB interrupt handler implemented

**What's next**:
- 🔄 Build and fix compilation errors
- 🔄 User is wiring BMP280 to Node 2

**Blockers**:
- None (proceeding with baby steps approach)

---

## Notes

- Following baby steps approach: build → test → fix → repeat
- BMP280 wiring in progress by user
- Will test each component independently before integration
- USB output tested with simple `cat` before building Week 6 service

---

## Quick Commands Reference

```bash
# Build
cargo build --release

# Flash
probe-rs run --probe 0483:374b:066DFF3833584B3043115433 --chip STM32F446RETx target/thumbv7em-none-eabihf/release/wk5-gateway-firmware

# Check USB
ls -la /dev/ttyACM*
dmesg | tail -20

# Test USB output
cat /dev/ttyACM0

# Format code
cargo fmt

# Alias
alias gw='cargo build --release && probe-rs run --probe 0483:374b:066DFF3833584B3043115433 --chip STM32F446RETx target/thumbv7em-none-eabihf/release/wk5-gateway-firmware'
```

---

*Last Updated*: 2025-12-27
*Update this file as you complete tasks!*
