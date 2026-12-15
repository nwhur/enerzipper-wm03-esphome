# Enerzipper Power Meter (`S-P-WM-DR11` / `WM03`) ESPHome Local Guide

[한국어](README.md) | **English**

> [!CAUTION]
> **⚠️ WARNING & DISCLAIMER (READ BEFORE PROCEEDING)**
> - **High Voltage & Safety Risk (AC 220V)**: Opening a breaker panel or power meter involves serious risks of electric shock and fire. **Always turn off the main circuit breaker and verify zero voltage** before starting. Perform all flashing strictly on the **completely detached `WM03` Wi-Fi module** using a 3.3V USB-to-TTL adapter.
> - **Risk of Permanent Hardware Damage**: Incorrect wiring (e.g., applying 5V, miswiring pins), flashing errors, or improper reassembly may **permanently damage or brick your device** and will **void the manufacturer warranty**.
> - **Proceed Entirely at Your Own Risk**: This guide is provided for informational purposes only. **You assume full and sole responsibility** for any personal injury, property damage, hardware failure, data loss, or malfunction resulting from following this guide. The author assumes no liability whatsoever.

This guide explains how to flash **ESPHome** onto the internal Wi-Fi module (**`WM03 WIFI V.1.1`**, `ESP32-WROOM-32E` 4MB) of the **Enerzipper `S-P-WM-DR11`** smart power meter for **100% local Home Assistant integration** without any cloud dependency.

- **No eFuse changes**: Preserves the factory Flash Encryption (`DEVELOPMENT` mode), allowing **100% stock firmware recovery** at any time.
- **One-time serial flash**: After a single flash via the 6-pin header (`J301`), all future updates work over **wireless OTA**.
- **9 real-time sensors (5s interval)**: Frequency (Hz), Voltage (V), Current (A), Active Power (W), Reactive Power (var), Apparent Power (VA), Power Factor (%), Total Energy (kWh), and Reverse Energy (kWh).

---

## Requirements

- **Power Meter**: Enerzipper `S-P-WM-DR11` (internal Wi-Fi board `WM03 WIFI V.1.1`)
- **3.3V USB-to-TTL Adapter** (⚠️ Must be **3.3V** — 5V will damage the ESP32)
- **Jumper wires** (2.54mm pin header / jumper wires / pogo pins)
- **PC Tools**: Python 3.10+, [`esptool`](https://github.com/espressif/esptool), [`esphome`](https://esphome.io/)

```bash
pip install esptool esphome
```

---

## Step 1. Detach `WM03` and Wire the 6-Pin Header (`J301`)

1. Turn off the breaker and unplug the **`WM03 WIFI V.1.1`** module from the meter mainboard.
2. Connect your USB-to-TTL adapter to the **6-pin header (`J301`)** on the front (ESP32 side) of the `WM03` board.
   *(You do **not** need to touch the 8-pin `JH301` connector on the back.)*

![WM03 J301 6-Pin Pinout](images/j301_pinout.png)

| `J301` Pin (Square Pad = Pin 1) | Signal | USB-TTL Connection | Notes |
| :---: | :---: | :---: | :--- |
| **1** | `EN` | Not connected | Reset / Enable (Optional) |
| **2** | **`3.3V`** | `3V3` | **NEVER connect 5V** |
| **3** | **`TXD0`** | **`RX`** | Cross-connect |
| **4** | **`GND`** | **`GND`** | Common ground |
| **5** | **`RXD0`** | **`TX`** | Cross-connect |
| **6** | **`IO0`** | **Short to `GND`** | **Required for bootloader/flash mode** |

> [!TIP]
> **Entering Bootloader (Flash) Mode**
> Short **`J301` Pin 6 (`IO0`) to Pin 4 (`GND`)** *before* plugging the USB-TTL adapter into your PC.

---

## Step 2. Back Up the Stock 4MB Firmware (Recommended)

Taking a full 4MB dump allows you to restore the exact factory state later.
Replace `<PORT>` with your serial port (e.g., macOS `/dev/cu.usbserial-*`, Linux `/dev/ttyUSB0`, Windows `COM3`).

```bash
esptool --chip esp32 --port <PORT> --baud 460800 \
  read-flash 0x0 0x400000 enerzipper_wm03_stock_4MB.bin
```

> *Note: On `esptool` v4.x or earlier, use `read_flash` (underscore) instead of `read-flash`.*
> *Keep your `.bin` backup private—never commit it to a public repository.*

---

## Step 3. Configure & Compile ESPHome

1. Copy `secrets.yaml.example` to `secrets.yaml` and fill in your Wi-Fi credentials:

```bash
cp secrets.yaml.example secrets.yaml
```

```yaml
# secrets.yaml
wifi_ssid: "YOUR_WIFI_SSID"
wifi_password: "YOUR_WIFI_PASSWORD"
```

2. Compile the ESPHome firmware (the first build may take a few minutes to download ESP-IDF):

```bash
esphome compile enerzipper_wm03.yaml
```

> [!NOTE]
> **Why `esphome compile` + `esptool --encrypt` instead of `esphome run`?**
> The `WM03` ships with ESP32 Flash Encryption (`DEVELOPMENT` mode) enabled in eFuse.
> [`enerzipper_wm03.yaml`](enerzipper_wm03.yaml) matches this configuration (`CONFIG_SECURE_FLASH_ENCRYPTION_MODE_DEVELOPMENT: y`, `CONFIG_PARTITION_TABLE_OFFSET: "0xB000"`). The **initial serial flash must use `--encrypt`** so the encrypted bootloader and app can boot properly.

---

## Step 4. Initial Encrypted Serial Flash (`--encrypt`)

With `J301` Pin 6 (`IO0`) shorted to Pin 4 (`GND`), flash the compiled binaries:

```bash
BUILD=".esphome/build/enerzipper-wm03/build"

esptool --chip esp32 --port <PORT> --baud 115200 \
  write-flash --flash-mode dio --flash-freq 40m --flash-size 4MB --encrypt \
  0x1000  "$BUILD/bootloader/bootloader.bin" \
  0xb000  "$BUILD/partition_table/partition-table.bin" \
  0xc000  "$BUILD/ota_data_initial.bin" \
  0x10000 "$BUILD/enerzipper-wm03.bin"
```

> *Note: On `esptool` v4.x or earlier, use `write_flash` instead of `write-flash`.*
> *The message `Cannot verify written data if encrypted...` is normal during encrypted flashing.*

---

## Step 5. Reassemble & Connect to Home Assistant

1. Disconnect the USB-TTL adapter and **remove the `IO0`–`GND` jumper**.
2. Plug the `WM03` module back into the meter mainboard in its original orientation and close the enclosure.
3. Turn the circuit breaker back on.
4. In Home Assistant, go to **Settings → Devices & Services** and adopt the discovered **`Enerzipper Power Meter`** (`enerzipper-wm03`) device.
   - The local web UI is also available at `http://enerzipper-wm03.local` (or its IP address).
5. **All future firmware updates** can be done wirelessly via standard ESPHome OTA:

```bash
esphome run enerzipper_wm03.yaml
```

---

## Appendix

<details>
<summary><b>🔄 Restoring Stock Firmware (100% Recovery)</b></summary>

The `enerzipper_wm03_stock_4MB.bin` dump from Step 2 is already encrypted.
In bootloader mode (`IO0`–`GND` shorted), write it back from `0x0` **WITHOUT `--encrypt`**:

```bash
esptool --chip esp32 --port <PORT> --baud 460800 \
  write-flash 0x0 enerzipper_wm03_stock_4MB.bin
```

</details>

<details>
<summary><b>📊 Mainboard Modbus RTU Protocol Reference (Teridian 71M6511-IGT)</b></summary>

- **Interface**: UART2 (`TX=GPIO17`, `RX=GPIO16`), `38400 bps`, `8N1`
- **Slave ID**: `0x01`, **Function Code**: `0x04` (Read Input Registers)

| Address (Hex) | Value Type | Parameter | Unit / Scaling |
| :---: | :---: | :--- | :--- |
| `0x0008` | `FP32_R` | Frequency | `Hz` |
| `0x000A` | `FP32_R` | Voltage | `V` |
| `0x0012` | `FP32_R` | Current | `A` |
| `0x0014` | `FP32_R` | Active Power | `W` |
| `0x0016` | `FP32_R` | Reactive Power | `var` |
| `0x0018` | `FP32_R` | Apparent Power | `VA` |
| `0x001A` | `FP32_R` | Power Factor | `%` |
| `0x001C` | `U_DWORD_R` | Total Energy | `Wh` (`× 0.001` → `kWh`) |
| `0x001E` | `U_DWORD_R` | Reverse Energy | `Wh` (`× 0.001` → `kWh`) |

</details>

<details>
<summary><b>🛠️ Troubleshooting</b></summary>

- **`No serial data received` / Failed to connect**
  - Verify TX/RX crossover: `J301` **Pin 3 (`TXD0`) ↔ USB-TTL `RX`**, **Pin 5 (`RXD0`) ↔ USB-TTL `TX`**.
  - Ensure **Pin 6 (`IO0`) is shorted to Pin 4 (`GND`)** *before* powering on via USB.
- **Does not boot after flashing (boot loop)**
  - Confirm that `--encrypt` and all four offsets (`0x1000`, `0xb000`, `0xc000`, `0x10000`) were used in `esptool write-flash`.
  - Confirm that the `IO0`–`GND` jumper was removed before normal power-on.

</details>
