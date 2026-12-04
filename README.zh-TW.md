# RL78_F24_ISP_Boot_loader_Xmodem

[繁體中文](README.zh-TW.md) | [English](README.md)

[完整指南（繁體中文）：Markdown](docs/PROJECT_GUIDE.md) | [HTML](docs/PROJECT_GUIDE.html) | [PDF](docs/PROJECT_GUIDE.pdf)

R7F124FPJ5xFB 的 XMODEM-CRC128 Boot。此 Device Boot 僅接受所選的更新介面與協定。

## 配對範例

- [Transfer](https://github.com/released/RL78_F24_Xmodem_Transfer)
- [Boot](https://github.com/released/RL78_F24_ISP_Boot_loader_Xmodem)
- [App](https://github.com/released/RL78_F24_ISP_Boot_loader_Xmodem_app)

## 硬體與介面

| 項目 | 設定 |
| --- | --- |
| 時脈 | X1 4 MHz／CPU 40 MHz |
| 更新連線 | UART1 TX／RX P74／P75，115200 8-N-1 |
| 診斷 Log | UART0 TX／RX P15／P16，115200 8-N-1 |
| 更新中斷 | UART1 RX vector 0x40 |
| Timer vector | 0x2E |
| Flash 實作 | RFD Type02<br>Flash busy 期間的呼叫在 RAM 執行 |

- Vector 值為實體向量的 byte address，不是通道編號。
- UART0 僅傳送文字。
- 二進位資料 UART 的 TX／RX 交叉連接，並確認共地與相容的邏輯電位。

## 映像與中斷所有權

- Boot 區域為 0x0000..0x1FFF，共 8 KiB，至少保留 512 bytes 餘裕。
- App 向量位於 0x2000..0x20FF。Metadata 位於 0x2100..0x21FF，共 256 bytes。App code 從 0x2200 開始。
- 完整 App BIN 上限為 247 KiB。0x3FC00..0x3FFFF 為保護區。映像大小包含向量、metadata、padding 與四個 bytes 的 CRC32。
- Boot 持有實體向量。AA 選擇 Boot handler，55 透過 App table 轉送。一般 handler 使用 RETI，BRK 保留 RETB。

## 設定與應用程式編輯

- `image_metadata_config.h`：MCU／Flash／格式／Boot identity。
- `isp_transport_config.h`：所選的 ISP bus／protocol，metadata reader 使用相同數值。
- `boot_app_handoff.h`：保留 RAM 與 AA／55 owner。
- `hal/isp/`：協定引擎與 transport services。
- `hal/image/`：獨立的 metadata parser 與預期 profile。

App release／IRQ 設定由配對的 [App 專案](https://github.com/released/RL78_F24_ISP_Boot_loader_Xmodem_app) 管理。

## Smart Configurator

1. 從 CS+ 的 Smart Configurator 節點開啟此專案同名的 `.scfg`。
2. 編輯後執行 **Generate Code**，再回到 CS+ 執行 **Rebuild**。
3. UART0 保持為獨立的文字 Log。

- Pre-build 檢查 MCU、腳位、時脈、serial contract 與實際產生的暫存器值。
- 檢查後產生此專案的 `sc_peripheral_config.generated.h`，供 runtime 初始化。此 header 是輸出，不是手動編輯的輸入。
- 更新連線設定變更時，配對 Boot 的 `isp_transport_config.h` 以及 Boot／App／Transfer 的 SC 設定也須相容。

既有 runtime 保留 ISR、queue、mailbox、protocol 與 vector 處理。設定步驟見 [SC workflow](https://released.github.io/slide_boot_loader_for_RL78/serial-device.html#serial-scfg-workflow)。

## 建置與檔案

以 CS+ 與已安裝的 CC-RL toolchain 開啟 `RL78_F24_ISP_Boot_loader_Xmodem.mtpj`，執行 **Build／Rebuild**。

專案鉤子會產生並檢查所選映像。[`build.ps1`](build.ps1) 是選用的命令列入口。

| DefaultBuild 內的檔案 | 用途 |
| --- | --- |
| `boot0000_1FFF.hex` | 以燒錄器僅安裝 8-KiB Boot 區域 |

完整 project HEX／MOT／ABS 可能包含 IDE／device-file 區域，不能當作 Boot-only 安裝檔。

## Tool 操作與協定

- App／Transfer 可透過選用的 command 0x25 提供 UART 診斷。
- Device RX errors／drops、TX timeouts 與 queue snapshot，和 Bridge counter 分開計算。
- 欄位說明見 [diagnostic fields](https://released.github.io/slide_boot_loader_for_RL78/serial-device.html#serial-uart-diagnostics)。

1. 以燒錄器安裝 Boot，在 Tool 選擇 **UART / Xmodem > XMODEM-CRC**。
2. 載入配對 App 的更新 BIN，執行 **Discover Target**。
3. 目前為 App 時先執行 **Enter Boot**，再於有效 App 的 30-second 閒置期限內執行 **Start Device Update**。若已發現 Boot，可直接開始更新。

- Framed ISP control 先暫存 metadata，再檢查 START。
- XMODEM-CRC128 傳送資料，使用 128-byte blocks、CRC16，最後以 0x1A 補齊。
- 完整映像的 CRC32 仍須通過，才能接受 EOT 並啟動 App。EOT 僅發送一次。

- App／Transfer 的診斷 command 24 啟動 RAM CRC32 sink，不進行 Flash programming。
- Tool 核對 389 bytes，包含最後不足一個 block 的資料，並執行 PING、96-byte ECHO 與 counter 測試。
- Receiver 精確比對重複 block。診斷資料不擦寫 Flash，也不要求 reset。

- 只有有效的已安裝 App 會提供版本下限。政策啟用時，允許相同或較新的版本。
- 明確的 force 操作僅針對單次 transaction 略過版本排序。Identity、layout、最低 Boot 版本、metadata、vector 與 CRC 檢查仍然有效。

[PROTOCOL.md](PROTOCOL.md) 說明 byte layout 與 transport 行為。[Tool 操作與接線](https://released.github.io/slide_simple_renesas_isp_tool/#uart-device-operation) 提供共用流程與報告入口。

離線建置與 model 結果，不能代表電氣、實體 IRQ／Flash、動態 stack、restart 或斷電情境已通過實板驗證。

## 工程入口

- `custom_func.c` 提供 `hardware_init()` 初始化與 `loop()` 前景服務。應用程式的初始化與前景工作放在這些 callback，保留既有通訊 service 呼叫。
- 所選的 main／startup adapter 管理入口與交接。
- 產生的周邊原始檔留在 `src/`。使用 Code Generator 或 Smart Configurator 後，保留 MTPJ 的來源檔選擇，再重建檢查映像與向量。

## 專案配置與獨立建置

- 此專案包含自己的來源碼、設定 header 與建置工具，不需要相鄰的 Boot、App 或 Transfer checkout 才能編譯。
- 專案資料夾名稱須與 `.mtpj` 檔名相符。從 ZIP 解壓縮時，必要時移除下載附加的資料夾尾碼。
- 在 CS+ 開啟專案並選擇 **Rebuild**。本地 build hooks 不依賴相鄰 checkout。

| 位置 | 責任 |
| --- | --- |
| `custom_func.c` | `hardware_init()` 初始化、`loop()` 週期工作與 runtime orchestration |
| `hal/device` | Device、clock、peripheral 與 CPU handoff APIs |
| `hal/image` | Metadata parser／profile、映像驗證與軟體 CRC |
| `hal/flash` | 所選映像需要的 Flash 存取與 geometry APIs |
| `hal/isp` | Update／Transfer protocol 與 transport APIs |
| 根目錄設定 header | 本地 MCU／Flash、handoff 與通訊契約 |
| `tools` 與根目錄 PowerShell helpers | 本地 metadata／IRQ 產生與已連結映像檢查 |
| `src` | Code Generator 或 Smart Configurator 周邊原始碼 |

- 只有目前 CS+ 專案設定註冊的原始檔會參與連結。
- 產生的 main／vector 實作不得成為第二個有效入口。
- 程式碼產生後，保留 `custom_func.c` callbacks 與所選 startup adapter。

- Boot 與 App 各自持有本地契約。安裝配對映像時，MCU、Flash layout、image format、IRQ ABI、handoff 與通訊設定須相容。
- App release 在 App 專案的 `app_image_config.h` 與 `app_irq_handlers.h` 編輯。重建所選 App 後，重新產生 metadata、vectors、update BIN 與 timing BINs。
- App-only 建置不需要 Boot sources，也不改寫 Boot。選用的合併映像封裝可在 validated Boot artifacts 存在時讀取它們。

## Standalone 驗證

- 燒錄後離開 debug mode，移除 E2 Lite，再進行 standalone 檢查。
- 更新完成須確認 END／EOT、App startup 與全部 256 installed metadata bytes 一致。END／EOT 結果未知時保留 report 並讀取狀態，不自動擦除或重寫。

## 角色與啟動流程

- 角色：Boot。
- [F24／Xmodem Boot／App 流程與平台差異](https://released.github.io/slide_boot_loader_for_RL78/architecture.html#boot-flow-f24-xmodem)。
- Transfer 使用自己的 programmer HEX，不進入 Flash 更新路徑。
- Boot 與 App 維持配對的映像及 IRQ 契約。
