# Week 5: Gateway Firmware

**Status**: ✅ Complete
**Focus**: Transform Node 2 into LoRa-to-Desktop Gateway with JSON telemetry

---

## Overview

![Week 5](image.png)

This week builds on Week 3's binary protocol implementation to create a production gateway that bridges wireless LoRa sensor data to desktop infrastructure via defmt/RTT logging.

**What's New in Week 5**:

- JSON telemetry output via defmt/RTT (visible in probe-rs terminal)
- BMP280 sensor integration (gateway's local temperature/pressure - optional)
- JSON-formatted telemetry stream
- Compact NDJSON format (117 bytes per packet)

---

## Hardware Configuration

### Node 2 - Gateway Node

- **MCU**: STM32F446RET6 (Cortex-M4F @ 84 MHz, HSI clock)
- **Board**: NUCLEO-F446RE
- **Radio**: REYAX RYLR998 LoRa Module (UART4 @ 115200 baud)
- **Local Sensor**: BMP280 (Temperature & Pressure)
- **Display**: SSD1306 OLED 128x64 I2C
- **USB**: USB-CDC for telemetry output to desktop
- **Power**: USB-powered via ST-Link
- **Debug**: LED on PA5
- **ST-Link Probe**: `0483:374b:066DFF3833584B3043115433`

### Pin Configuration

| Peripheral | Protocol | Pin(s) | Function                          |
| ---------- | -------- | ------ | --------------------------------- |
| LED        | GPIO     | PA5    | Status indicator (toggles @ 2 Hz) |
| I2C1 SCL   | I2C      | PB8    | Sensor & Display bus clock        |
| I2C1 SDA   | I2C      | PB9    | Sensor & Display bus data         |
| UART4 TX   | UART     | PC10   | LoRa module transmit              |
| UART4 RX   | UART     | PC11   | LoRa module receive               |
| USART2 TX  | UART     | PA2    | ST-Link VCP transmit              |
| USART2 RX  | UART     | PA3    | ST-Link VCP receive               |

### I2C Device Addresses

- **OLED Display (SSD1306)**: 0x3C
- **BMP280 Sensor**: 0x76 (SDO to GND)

### BMP280 Wiring (Node 2)

**Connections**:

- BMP280 VCC → Nucleo 3.3V
- BMP280 GND → Nucleo GND
- BMP280 SCL → PB8 (shared with OLED SCL)
- BMP280 SDA → PB9 (shared with OLED SDA)
- BMP280 SDO → GND (sets I2C address to 0x76)

**Note**: BMP280 shares the I2C1 bus with the OLED display. Both devices can be connected to the same SCL/SDA lines.

---

## System Architecture

```text
┌─────────────────────────────────────────────────────────────┐
│                        Node 2 Gateway                        │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  LoRa RX (UART4)  →  Parse Binary  →  Validate CRC          │
│                         ↓                                     │
│                    BMP280 Read (optional)                     │
│                         ↓                                     │
│                    Format JSON                                │
│                         ↓                                     │
│              ┌──────────┴──────────┐                          │
│              ↓                     ↓                          │
│       defmt/RTT Output        OLED Display                    │
│     (JSON via probe-rs logs)  (Real-time metrics)             │
│              ↓                                                │
│      probe-rs → stdout                                        │
└──────────────┬──────────────────────────────────────────────┘
               ↓
         Desktop (Week 6 service parses JSON from logs)
```

---

## Week 5 Objectives

### Core Deliverables

- [x] Copy configuration from Week 3 (memory.x, .cargo/)
- [x] Add BMP280 dependency (optional sensor)
- [x] Initialize BMP280 sensor on I2C bus (graceful fallback if missing)
- [x] Create JSON formatting function (compact NDJSON)
- [x] Output JSON via defmt logging on packet reception
- [x] UART error flag clearing (ORE, FE, NF)
- [x] Test JSON output via probe-rs terminal
- [x] End-to-end test: Node 1 → Node 2 → Desktop logs

### Success Criteria

- [x] JSON telemetry appears in probe-rs output
- [x] JSON streams at ~10 second intervals (with LoRa packets)
- [x] BMP280 initialization doesn't crash if sensor missing
- [x] OLED shows packet metrics
- [x] No compiler warnings
- [x] Graceful handling of missing sensors

---

## JSON Output Format

```json
{
  "timestamp_ms": 12345,
  "node_id": "N2",
  "node_1": {
    "temperature": 25.3,
    "humidity": 55.2,
    "gas_resistance": 125000
  },
  "node_2": {
    "temperature": 24.8,
    "pressure": 1013.25
  },
  "signal": {
    "rssi": -75,
    "snr": 8
  },
  "stats": {
    "packets_received": 42,
    "crc_errors": 0
  }
}
```

Each line is a complete JSON object (newline-delimited JSON).

---

## Building

### Build Gateway Firmware

```bash
cargo build --release
```

### Flash to Node 2

```bash
cargo build --release && probe-rs run --probe 0483:374b:066DFF3833584B3043115433 --chip STM32F446RETx target/thumbv7em-none-eabihf/release/wk5-gateway-firmware
```

### Shell Alias (Recommended)

```bash
alias gw='cargo build --release && probe-rs run --probe 0483:374b:066DFF3833584B3043115433 --chip STM32F446RETx target/thumbv7em-none-eabihf/release/wk5-gateway-firmware'
```

---

## Testing JSON Output

### Run Gateway with probe-rs

```bash
# Flash and monitor (using alias from above)
gw

# OR manually:
probe-rs run --probe 0483:374b:066DFF3833584B3043115433 --chip STM32F446RETx target/thumbv7em-none-eabihf/release/wk5-gateway-firmware
```

### Example probe-rs Output

```
[INFO ] JSON sent via VCP: {"ts":3500,"id":"N2","n1":{"t":28.3,"h":54.5,"g":82948},"n2":{},"sig":{"rssi":-30,"snr":13},"sts":{"rx":1,"err":0}}
```

### JSON Format

```json
{
  "ts": 12345,
  "id": "N2",
  "n1": { "t": 28.4, "h": 53.7, "g": 83440 },
  "n2": {},
  "sig": { "rssi": -36, "snr": 12 },
  "sts": { "rx": 42, "err": 0 }
}
```

**Field Descriptions**:

- `ts`: Timestamp (milliseconds since boot)
- `id`: Node ID ("N2" for gateway)
- `n1`: Node 1 sensor data (temperature, humidity, gas resistance)
- `n2`: Node 2 gateway sensors (empty if BMP280 not wired)
- `sig`: Signal quality (RSSI in dBm, SNR in dB)
- `sts`: Statistics (packets received, CRC errors)

### Week 6 Integration

Week 6 desktop service will:

1. Run `probe-rs` as subprocess
2. Parse stdout for lines containing `"JSON sent via VCP:"`
3. Extract and deserialize JSON
4. Process telemetry data

---

## OLED Display Layout

**Current 5-line format** (128x64 with FONT_6X10):

```text
Line 1: T:25.3C H:55.0%      (Node 1 sensors)
Line 2: Gas:83k              (Node 1 gas resistance)
Line 3: N2 RX #0042          (Packet sequence)
Line 4: Net:18 915MHz        (Network ID, frequency)
Line 5: RSSI:-75 SNR:8 #42   (Signal quality, total packets)
```

**Note**: BMP280 pressure, uptime, and VCP status display are optional enhancements (deferred for now).

---

## Dependencies

Key crates added in Week 5:

```toml
# BMP280 sensor for gateway local telemetry (optional)
bmp280-ehal = "0.0.6"
```

Inherited from Week 3:

- `stm32f4xx-hal = "0.23.0"` - Hardware abstraction layer (USART2, I2C, UART4)
- `cortex-m-rtic = "1.1"` - RTIC framework
- `serde`, `postcard`, `crc` - Binary protocol
- `ssd1306`, `embedded-graphics` - Display drivers
- `shared-bus` - I2C bus sharing
- `heapless` - Stack-allocated data structures (JSON buffering)

See [Cargo.toml](Cargo.toml) for complete dependency list.

---

## Project Structure

```text
wk5-gateway-firmware/
├── src/
│   └── main.rs          # Gateway firmware (USART2 VCP + BMP280)
├── .cargo/
│   └── config.toml      # Build configuration (from Week 3)
├── Cargo.toml           # Dependencies with Week 5 additions
├── memory.x             # Linker script for STM32F446 (from Week 3)
├── README.md            # This file
├── NOTES.md             # Implementation notes and learnings
├── TROUBLESHOOTING.md   # Common issues and solutions
└── TODO.md              # Local task tracking
```

---

## Foundation from Week 3

This repository builds on the working Week 3 binary protocol:

- ✅ LoRa RX parsing with postcard deserialization
- ✅ CRC-16-IBM-3740 integrity validation
- ✅ ACK/NACK transmission back to Node 1
- ✅ RTIC-based interrupt-driven architecture
- ✅ Shared I2C bus with mutex management
- ✅ OLED display with real-time metrics

**Week 3 Achievement**: Binary protocol with 60% payload reduction, 600m range validated, 95% success rate.

**Week 5 Goal**: Transform into production gateway with USB output and local telemetry.

---

## Next Steps (Week 6)

After Week 5 completion, the gateway outputs JSON via defmt/RTT. Week 6 will:

1. Create async Rust service (Tokio) to spawn `probe-rs` subprocess
2. Parse probe-rs stdout for JSON telemetry lines
3. Deserialize and process NDJSON telemetry stream
4. Implement structured logging (`tracing`)
5. Add graceful shutdown handling
6. Prepare for MQTT/InfluxDB integration (Week 7)

**Note**: The Week 6 service will use `tokio::process::Command` to run probe-rs and parse its output stream.

---

## References

- **Week 3 Repository**: [wk3-binary-protocol](../wk3-binary-protocol/)
- **Overall Plan**: [PLAN.md](../DOCS/PLAN.md)
- **Weekly Details**: [PLAN_WEEKLY.md](../DOCS/PLAN_WEEKLY.md)
- **Implementation Plan**: [Plan file](.claude/plans/)

---

_Author: Antony (Tony) Mapfumo_
_Part of the 12-Week IIoT Systems Engineer Transition Plan_
_Week 5 of 12 - Gateway Firmware with USB-CDC Output_
