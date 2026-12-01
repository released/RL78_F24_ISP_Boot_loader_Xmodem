# RL78_F24_ISP_Boot_loader_Xmodem 使用與架構

[專案首頁](../README.zh-TW.md) · [English entry](../README.md)

Xmodem ISP Bootloader，接收並驗證配對的 App 更新映像。

## 第一次使用

1. 以燒錄器安裝 Boot 專案的 `DefaultBuild/boot0000_1FFF.hex`。
2. 離開 Debug 並拔除 E2 Lite，以 standalone 執行。
3. 完成 Tool 的 **Open + Probe Host**，選擇 **UART / Xmodem → XMODEM-CRC**。
4. 載入 App 專案的 `DefaultBuild/RL78_F24_ISP_Boot_loader_Xmodem_app_update.bin`。
5. 執行 **Discover Target**。目前為 App 時先執行 **Enter Boot**。
6. 執行 **Start Device Update**。完成條件為 END/EOT、App 啟動及全部 256 bytes installed metadata 一致。

## 接線與建置

| 項目 | 設定 |
| --- | --- |
| MCU | RL78/F24，R7F124FPJ5xFB |
| 時脈 | X1 4 MHz，CPU 40 MHz |
| 資料 UART1 | TX P74／RX P75，115200，8-N-1 |
| 診斷 UART0 | TX P15／RX P16，115200，8-N-1 |
| 本專案交付檔 | `DefaultBuild/boot0000_1FFF.hex` |

TX/RX 交叉連接，並使用共地與相容邏輯電壓。
以 CS+ 開啟 `RL78_F24_ISP_Boot_loader_Xmodem.mtpj`，執行 Build／Rebuild。
Smart Configurator 設定變更後先 Generate Code，再 Rebuild。
App-only 建置不需要配對 Boot checkout。

## 前景服務與中斷分工

`main.c` 與選定 startup adapter 呼叫 `hardware_init()`，再持續呼叫 `loop()`。
UART RX ISR 收集有限資料，封包解析與回覆由前景執行。

```mermaid
flowchart TD
  accTitle: F24 Xmodem Boot 更新與啟動
  accDescr: Boot 檢查 RAM 交接與已安裝 App。更新前驗證映像契約，接收後檢查完整 CRC 與中斷向量，成功後才啟動 App。
  A[Reset 進入 Boot] --> B{App 有效且未要求停留}
  B -->|是| C[AA55 IRQ 所有權與 RAM 交接至 App]
  B -->|否| D[接收並驗證控制封包]
  D --> E{START 與 metadata 契約有效}
  E -->|否| F[拒絕更新並保留 Boot]
  E -->|是| G[依序接收資料並寫入 App 分區]
  G --> H{END 長度 CRC 與向量有效}
  H -->|否| F
  H -->|是| I[完整回覆後 Reset]
  I --> A
  F --> D
```

## 資料驗證與 RAM 交接

Xmodem 使用有框架的 ISP 控制命令。串流採用 XMODEM-CRC128，每個 128-byte block 核對編號及 CRC16 後回覆 ACK。

Boot 在 START 前核對 MCU、分區與 metadata。資料依序接收，END 檢查完整長度、CRC32、metadata 與 App 向量。完整驗證後才重啟 App。

Boot 與 App 使用 `boot_app_handoff.h` 保留 RAM，區分返回 Boot、更新完成及 App 交接。IRQ 所有權使用 AA／55。

## 限制與結果判讀

- Boot 為 8 KiB，App 起點為 `0x02000`。
- 完整 App BIN 上限為 247 KiB，即 252,928 bytes，包含向量、metadata、padding 與 CRC32。
- 最後 `0x3FC00–0x3FFFF` 保留。
- Boot/App 的 MCU、介面、IRQ ABI、分區與 metadata 契約須相容。
- END/EOT 結果未知時保留報告並讀取狀態，不自動重複擦除或更新。

更新成功以 App 啟動及全部 installed metadata 確認，不能只由進度 100% 判斷。
冷啟動與故障恢復的證據範圍見[實板紀錄](https://released.github.io/slide_boot_loader_for_RL78/experiments.html#f24-xmodem-update-measurements)。

## 程式位置

- `custom_func.c`：`hardware_init()` 初始化與 `loop()` 前景服務。
- `hal/device`：板級初始化、UART、timer 與 CPU 交接。
- `hal/isp`：封包、狀態與資料傳輸。
- `hal/image`：metadata 與 CRC 驗證。
- `hal/flash`：選定更新角色的 Flash 服務。
- `tools`：專案內建置、metadata 與封裝檢查。

[封包格式](../PROTOCOL.md) · [工程與接線](https://released.github.io/slide_boot_loader_for_RL78/xmodem-device.html#upgrade-f24-xmodem)
