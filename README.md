# 에너지퍼 전력량계 (`S-P-WM-DR11` / `WM03`) ESPHome 로컬화 가이드

**한국어** | [English](README.en.md)

> [!CAUTION]
> **⚠️ 경고 및 면책 조항 (작업 전 필독)**
> - **안전 위험 (감전·화재 주의)**: 분전반 및 AC 220V 전력량계를 분해·조립하는 과정에는 감전 및 화재 등 중대한 안전 위험이 따릅니다. 작업 전 **반드시 메인 차단기를 차단하고 무전압 상태를 확인**한 뒤, 전력량계 메인보드에서 **Wi-Fi 모듈(`WM03`)만 완전히 분리한 상태**에서 3.3V USB-TTL로 작업하세요.
> - **기기 파손 및 벽돌 위험**: 잘못된 배선(예: 5V 인가, 핀 오연결), 펌웨어 플래싱 오류, 조립 불량 등으로 인해 **기기 영구 파손(벽돌화) 및 제조사 보증(A/S) 상실**이 발생할 수 있습니다.
> - **전적 본인 책임**: 이 문서의 모든 내용은 정보 공유 목적으로만 제공됩니다. 본 가이드를 따라 진행하는 과정에서 발생하는 **인적·물적 피해, 기기 파손, 데이터 손실, 오작동 등 모든 결과에 대한 책임은 전적으로 작업자 본인에게 있으며**, 작성자는 어떠한 법적·금전적 책임도 지지 않습니다.

에너지퍼(Enerzipper) Wi-Fi 스마트 전력량계 **`S-P-WM-DR11`** 내부의 Wi-Fi 모듈(**`WM03 WIFI V.1.1`**, `ESP32-WROOM-32E` 4MB)에 **ESPHome** 펌웨어를 올려 클라우드 없이 **Home Assistant와 100% 로컬 연동**하는 가이드입니다.

- **eFuse 미변경**: 순정 Flash Encryption(`DEVELOPMENT` 모드)을 그대로 유지하므로 **언제든 100% 순정 복구 가능**합니다.
- **최초 1회만 시리얼 연결**: 6핀 프로그래밍 헤더(`J301`)로 1회 플래싱 후에는 **무선 OTA** 업데이트가 동작합니다.
- **실시간 9종 센서 (5초 주기)**: 주파수(Hz), 전압(V), 전류(A), 유효전력(W), 무효전력(var), 피상전력(VA), 역률(%), 정방향 누적전력량(kWh), 역방향 누적전력량(kWh).

---

## 준비물

- **전력량계**: 에너지퍼 `S-P-WM-DR11` (내부 Wi-Fi 보드 `WM03 WIFI V.1.1`)
- **3.3V USB-to-TTL 어댑터** (⚠️ 반드시 **3.3V** 설정 — 5V 인가 시 ESP32 손상)
- **점퍼선** (2.54mm 핀헤더 또는 점퍼선/포고핀)
- **PC 환경**: Python 3.10+, [`esptool`](https://github.com/espressif/esptool), [`esphome`](https://esphome.io/)

```bash
pip install esptool esphome
```

---

## Step 1. `WM03` 분리 및 6핀(`J301`) 배선

1. 차단기를 내린 뒤 전력량계에서 **`WM03 WIFI V.1.1`** 모듈을 메인보드로부터 분리합니다.
2. `WM03` 앞면(ESP32 칩이 보이는 면) 우측의 **6핀 헤더(`J301`)**만 USB-TTL 어댑터에 연결합니다.
   *(뒷면의 8핀 커넥터 `JH301`은 메인보드 연결용이므로 건드리지 않습니다.)*

![WM03 J301 6-Pin Pinout](images/j301_pinout.png)

| `J301` 핀 (사각 패드 = 1번) | 신호 | USB-TTL 연결 | 비고 |
| :---: | :---: | :---: | :--- |
| **1** | `EN` | 연결 안 함 | 리셋 핀 (선택) |
| **2** | **`3.3V`** | `3V3` | **절대 5V 연결 금지** |
| **3** | **`TXD0`** | **`RX`** | 교차 연결 |
| **4** | **`GND`** | **`GND`** | 공통 접지 |
| **5** | **`RXD0`** | **`TX`** | 교차 연결 |
| **6** | **`IO0`** | **`GND`와 쇼트** | **백업/플래싱 모드 진입용** |

> [!TIP]
> **플래싱(부트로더) 모드 진입 방법**
> **`J301` 6번(`IO0`)과 4번(`GND`)을 연결한 상태**로 USB-TTL을 PC에 꽂으면 부트로더 모드로 진입합니다.

---

## Step 2. 순정 펌웨어 4MB 전체 백업 (필수 권장)

기존 펌웨어를 백업해 두면 나중에 언제든 순정 상태로 완벽하게 복구할 수 있습니다.
`<PORT>`는 본인 PC의 시리얼 포트로 변경하세요 (예: macOS `/dev/cu.usbserial-*`, Linux `/dev/ttyUSB0`, Windows `COM3`).

```bash
esptool --chip esp32 --port <PORT> --baud 460800 \
  read-flash 0x0 0x400000 enerzipper_wm03_stock_4MB.bin
```

> *참고: `esptool` v4 이하 버전에서는 `read-flash` 대신 `read_flash`(밑줄)를 사용하세요.*
> *백업된 `.bin` 파일에는 기기 고유 정보가 포함될 수 있으므로 절대 공개 저장소에 올리지 마세요.*

---

## Step 3. ESPHome 설정 및 컴파일

1. `secrets.yaml.example`을 복사해 `secrets.yaml`을 만들고 본인 Wi-Fi 정보를 입력합니다.

```bash
cp secrets.yaml.example secrets.yaml
```

```yaml
# secrets.yaml
wifi_ssid: "내_와이파이_이름"
wifi_password: "내_와이파이_비밀번호"
```

2. ESPHome 펌웨어를 컴파일합니다. (최초 컴파일은 ESP-IDF 다운로드로 몇 분 걸릴 수 있습니다.)

```bash
esphome compile enerzipper_wm03.yaml
```

> [!NOTE]
> **왜 일반 `esphome run` 시리얼 플래싱 대신 `compile`만 먼저 하나요?**
> `WM03`는 출고 시 ESP32 Flash Encryption(`DEVELOPMENT` 모드)이 켜져 있습니다.
> [`enerzipper_wm03.yaml`](enerzipper_wm03.yaml)에는 기존 암호화 모드를 그대로 호환하는 설정(`CONFIG_SECURE_FLASH_ENCRYPTION_MODE_DEVELOPMENT: y`, `CONFIG_PARTITION_TABLE_OFFSET: "0xB000"`)이 포함되어 있으며, **최초 1회 시리얼 플래싱 시에만 `--encrypt` 옵션으로 써야** 정상 부팅됩니다.

---

## Step 4. 최초 시리얼 플래싱 (`--encrypt`)

컴파일이 끝나면 `J301` 6번(`IO0`)–4번(`GND`) 쇼트 상태에서 아래 명령어로 플래싱합니다.

```bash
BUILD=".esphome/build/enerzipper-wm03/build"

esptool --chip esp32 --port <PORT> --baud 115200 \
  write-flash --flash-mode dio --flash-freq 40m --flash-size 4MB --encrypt \
  0x1000  "$BUILD/bootloader/bootloader.bin" \
  0xb000  "$BUILD/partition_table/partition-table.bin" \
  0xc000  "$BUILD/ota_data_initial.bin" \
  0x10000 "$BUILD/enerzipper-wm03.bin"
```

> *참고: `esptool` v4 이하 버전에서는 `write-flash` 대신 `write_flash`를 사용하세요.*
> *플래싱 중 `Cannot verify written data if encrypted...` 메시지는 암호화 쓰기 시 정상 출력입니다.*

---

## Step 5. 재조립 및 Home Assistant 연동

1. USB-TTL과 **`IO0`–`GND` 점퍼선을 모두 제거**합니다.
2. `WM03` 모듈을 전력량계 메인보드의 8핀 소켓에 원래 방향대로 단단히 결합하고 케이스를 닫습니다.
3. 차단기를 올려 전원을 인가합니다.
4. 잠시 후 Home Assistant → **설정 → 기기 및 서비스**에서 **`Enerzipper Power Meter`**(`enerzipper-wm03`)가 자동 검색되면 추가합니다.
   - 웹 UI도 `http://enerzipper-wm03.local` (또는 할당된 IP)에서 바로 확인할 수 있습니다.
5. **이후 펌웨어 수정/업데이트**는 시리얼 연결 없이 일반 무선 OTA로 진행할 수 있습니다:

```bash
esphome run enerzipper_wm03.yaml
```

---

## 부록

<details>
<summary><b>🔄 순정 펌웨어 100% 복구 방법</b></summary>

Step 2에서 백업한 `enerzipper_wm03_stock_4MB.bin`은 이미 암호화된 상태의 4MB 전체 덤프입니다.
`J301` 부트로더 모드(`IO0`–`GND` 쇼트)에서 **`--encrypt` 옵션 없이** `0x0`부터 그대로 덮어쓰면 100% 순정 상태로 복구됩니다.

```bash
esptool --chip esp32 --port <PORT> --baud 460800 \
  write-flash 0x0 enerzipper_wm03_stock_4MB.bin
```

</details>

<details>
<summary><b>📊 메인보드 Modbus RTU 프로토콜 요약 (Teridian 71M6511-IGT)</b></summary>

- **인터페이스**: UART2 (`TX=GPIO17`, `RX=GPIO16`), `38400 bps`, `8N1`
- **Slave ID**: `0x01`, **Function Code**: `0x04` (Read Input Registers)

| 주소 (Hex) | 데이터 타입 | 항목 | 단위 / 스케일 |
| :---: | :---: | :--- | :--- |
| `0x0008` | `FP32_R` | 주파수 (Frequency) | `Hz` |
| `0x000A` | `FP32_R` | 전압 (Voltage) | `V` |
| `0x0012` | `FP32_R` | 전류 (Current) | `A` |
| `0x0014` | `FP32_R` | 유효 전력 (Active Power) | `W` |
| `0x0016` | `FP32_R` | 무효 전력 (Reactive Power) | `var` |
| `0x0018` | `FP32_R` | 피상 전력 (Apparent Power) | `VA` |
| `0x001A` | `FP32_R` | 역률 (Power Factor) | `%` |
| `0x001C` | `U_DWORD_R` | 정방향 누적 전력량 (Total Energy) | `Wh` (`× 0.001` → `kWh`) |
| `0x001E` | `U_DWORD_R` | 역방향 누적 전력량 (Reverse Energy) | `Wh` (`× 0.001` → `kWh`) |

</details>

<details>
<summary><b>🛠️ 트러블슈팅</b></summary>

- **`No serial data received` / 연결 실패**
  - `J301` **3번(`TXD0`) ↔ USB-TTL `RX`**, **5번(`RXD0`) ↔ USB-TTL `TX`** 교차 연결 여부를 확인하세요.
  - **6번(`IO0`)과 4번(`GND`)을 먼저 쇼트한 뒤** USB를 꽂았는지 확인하세요.
- **플래싱 후 부팅이 안 됨 (부트 루프)**
  - `esptool write-flash` 명령에 `--encrypt` 옵션과 4개 오프셋(`0x1000`, `0xb000`, `0xc000`, `0x10000`)이 모두 들어갔는지 확인하세요.
  - `IO0`–`GND` 점퍼를 제거한 뒤 전원을 다시 넣었는지 확인하세요.

</details>
