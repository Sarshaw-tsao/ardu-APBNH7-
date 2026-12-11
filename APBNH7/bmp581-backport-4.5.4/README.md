# BMP581 driver backport 到 ArduPilot 4.5.4（APBNH7 用）

## 結論

ArduPilot `Copter-4.5.4` 原本沒有 BMP581 driver，`BARO BMP581 I2C:0:0x47` 這行
hwdef 在 4.5.4 上編不過。本目錄把 BMP581 driver 從 `Copter-4.6.0` 移植回 4.5.4，
讓 APBNH7 的 hwdef 不用改就能用。

## 來源

- 基準：`Copter-4.6.0` tag，commit `9cc2b9d59a54868be94e53bd45fc4279e33f6b9f`
- 目標：`Copter-4.5.4` tag，commit `fd1bcc6182bf7527643ca1a4648c3b68ca016ce4`
- 原始 driver 加入於 commit `be8af427dd3487ba49600805a6d64777b46501d6`（2024-08-21）
- **沒有用 master（2026）的程式碼**：master 後來多了「讀三次才採信」的修正
  （PR #34265），那個修正不在這份 backport 裡，刻意用 4.6.0 當基準，
  減少與 4.5.4 的 API 差異。

## 檔案

| 檔案 | 用途 |
|---|---|
| `AP_Baro_BMP581.cpp` | 新 driver，放到 `libraries/AP_Baro/` |
| `AP_Baro_BMP581.h` | 新 driver 標頭，放到 `libraries/AP_Baro/` |
| `backport-bmp581-to-4.5.4.patch` | 其餘 6 個檔案的修改，`git apply` 套用 |
| `README.md` | 本說明 |

## 套用步驟（在乾淨的 4.5.4 原始碼根目錄）

```bash
git clone --depth 1 --branch Copter-4.5.4 https://github.com/ArduPilot/ardupilot.git
cd ardupilot

# 1. 複製兩個新檔案
cp /path/to/bmp581-backport-4.5.4/AP_Baro_BMP581.cpp libraries/AP_Baro/
cp /path/to/bmp581-backport-4.5.4/AP_Baro_BMP581.h  libraries/AP_Baro/

# 2. 套用 patch（只改下面 6 個檔案）
git apply /path/to/bmp581-backport-4.5.4/backport-bmp581-to-4.5.4.patch

# 3. 放上 APBNH7 的 hwdef（已在 Sarshaw-tsao/ardu-APBNH7- 的 APBNH7/hwdef.dat）
#    再依 ArduPilot 正常流程編譯，例如：
#    ./waf configure --board APBNH7
#    ./waf copter
```

## Patch 改了什麼（共 6 個檔案，新增 14 行、修改 1 行）

| 檔案 | 改動 |
|---|---|
| `libraries/AP_Baro/AP_Baro.cpp` | 加 `#include "AP_Baro_BMP581.h"`；`BARO_PROBE_EXT` bitmask 註解加 `13:BMP581`；外接 I2C probe 清單加 BMP581 兩筆（0x46 / 0x47） |
| `libraries/AP_Baro/AP_Baro.h` | Probe enum 加 `PROBE_BMP581=(1<<13)` |
| `libraries/AP_Baro/AP_Baro_config.h` | 加 `AP_BARO_BMP581_ENABLED`（預設跟著 `AP_BARO_BACKEND_DEFAULT_ENABLED`，即預設開啟） |
| `libraries/AP_Baro/AP_Baro_Backend.h` | DevType 加 `DEVTYPE_BARO_BMP581 = 0x15`（BARO_DEVID 用） |
| `Tools/scripts/build_options.py` | 加 `Feature('Baro', 'BMP581', 'AP_BARO_BMP581_ENABLED', ...)`，可從 build options 開關 |
| `Tools/scripts/decode_devid.py` | baro_types 加 `0x15 : "DEVTYPE_BARO_BMP581"`（純除錯顯示用） |

**沒改的東西**：`libraries/AP_HAL_ChibiOS/hwdef/scripts/chibios_hwdef.py`
不需要改——4.5.4 的 `BARO` 處理是通用的，會把 hwdef 的 `BARO BMP581 …`
展開成 `ADD_BACKEND(AP_Baro_BMP581::probe(...))`，4.5.4 與 4.6.0 這段程式
完全沒有 BMP581 相關差異。

## hwdef（不用改）

```text
BARO BMP581 I2C:0:0x47
```

- I2C 位址：driver 內定 `0x46`（SDO 低）和 `0x47`（SDO 高），定義在
  `AP_Baro_BMP581.h` 的 `HAL_BARO_BMP581_I2C_ADDR` / `HAL_BARO_BMP581_I2C_ADDR2`。
  APBNH7 用的是 **0x47**，與 hwdef 一致。
- `I2C:0` 是指 hwdef 裡 `I2C_ORDER` 的第 0 條 bus，也就是 APBNH7 的 I2C2。
- 這行在 4.5.4 + 本 backport 下走 `HAL_BARO_PROBE_LIST`（內建氣壓計路徑）；
  patch 裡的 probe 清單則是給外接氣壓計（`BARO_PROBE_EXT`）用的，
  兩條路都補上了。

## 與 4.6.0 相比，改了什麼（只有一處）

`AP_Baro_BMP581.cpp` 的 `probe()`：

```cpp
// 4.6.0 原文：
AP_Baro_BMP581 *sensor = NEW_NOTHROW AP_Baro_BMP581(baro, std::move(dev));
// backport 改成 4.5.4 的寫法：
AP_Baro_BMP581 *sensor = new AP_Baro_BMP581(baro, std::move(dev));
```

原因：`NEW_NOTHROW` 是 4.5.4 之後才加進 `libraries/AP_Common/AP_Common.h`
的（4.5.4 的該檔完全沒有 `nothrow`），4.5.4 的 `AP_Baro_BMP388.cpp`
`probe()` 也是用 plain `new`。除此一行外，`.cpp` 其餘 192 行與 4.6.0
完全相同；`.h` 與 4.6.0 逐字相同（SHA-1 `e220ac73…`）。

其餘 API 都有在 4.5.4 核對過：`AP_Baro_Backend` 建構子、`register_sensor()`、
`set_bus_id()`、`_copy_to_frontend()`、`_sem`，以及 `AP_HAL::Device` 的
`set_speed / bus_type / set_read_flag / read_registers / write_register /
set_device_type / setup_checked_registers / register_periodic_callback /
check_next_register / get_bus_id`，4.5.4 的 `AP_Baro_BMP388.cpp` 全部都有用到，
因此 driver 不需要其他改寫。

刻意**沒有**一起移植的東西（都是不相關的）：

- `DEVTYPE_BARO_SPA06 = 0x16`（另一顆氣壓計，4.6.0 順便加的）
- `build_options.py` 裡 DUMMY 那行的註解化（4.6.0 的無關變更）
- Renode 模擬器檔案、autotest 測試檔、ReleaseNotes（不影響實機編譯）

## 尚未驗證（重要）

- **沒有跑過編譯**：本次工作只用 GitHub 讀檔核對，沒有 clone、沒有安裝
  toolchain、沒有執行 `./waf`。Patch 已用 `git apply --check` / `git apply`
  在一份乾淨的 4.5.4 檔案副本上驗證過，6 個檔案套用後與本目錄的預期結果
  逐字相同，但這只證明 patch 套得上，不代表編得過。
- 下一步要做的事：照上面步驟套用後，為 APBNH7 編譯（`./waf copter`），
  上機後在 Mission Planner / MAVLink 確認 `BARO` 有出現、高度會動。
  若編譯報錯，把錯誤訊息貼回來再修。
- 另外提醒：APBNH7 的 `hwdef.dat` 裡 SPI/I2C 預設腳位、晶振 8 MHz、
  Board ID 9999、IMU 旋轉角都還是待核對的佔位值，與這份 backport 無關，
  飛行前仍要逐項確認。
