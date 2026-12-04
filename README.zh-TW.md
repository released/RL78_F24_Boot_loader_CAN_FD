# RL78／F24 MCU CAN FD Device Boot

[繁體中文](README.zh-TW.md) | [English](README.md)

4 MHz RL78／F24 target board 的獨立 CAN FD Boot 工程。Boot、App 與 Transfer 各自包含該工程使用的來源碼與建置工具。

## 硬體與介面

| 設定 | 值 |
| --- | --- |
| MCU | R7F124FPJ5xFB，256 KiB Flash、24 KiB RAM |
| Clock | X1 4 MHz、PLL 80 MHz、CPU／CAN 40 MHz |
| CAN | P10 TX、P11 RX、P12 STB LOW，nominal 500K／data 2M、BRS |
| Control／response／block | Standard IDs 0x700／0x701／0x720 |
| Control／block payload | FD 0..8 bytes／FD 64 bytes（wire DLC 15） |
| App UART | P15 TX、P16 RX、115200，V1／V2 counter |
| Recovery | SW1 P137 LOW |
| IRQ owner | Boot 0xAA／App 0x55 |
| Image | Target F24B、IRQ ABI F2V1、CAN protocol 5、image format 6 |

使用支援 CAN FD 的 transceiver，analyzer 設為 500K／2M。實際 transceiver 電源、standby 與接線依安裝硬體確認。

## Flash 與映像契約

完整映像 CRC 讀取使用 32-bit byte-address 運算，跨越 64 KiB Flash 邊界。Image range、trailer address 與移植檢查見 [CRC 位址參考](https://released.github.io/slide_boot_loader_for_RL78/#image-crc-linear-address)。

| 位址 | 用途 |
| --- | --- |
| 0x0000..0x1FFF | Boot、physical vectors 與 options |
| 0x2000..0x20FF | 完整 64-slot App branch table |
| 0x2100..0x217F | 128-byte metadata core |
| 0x2180..0x21FF | 128-byte metadata reserved FF |
| 0x2200 起 | App startup／code／constants |
| App start＋image size－4 | CRC32 tail，不計入自身 CRC |
| 0x3FC00..0x3FFFF | 受保護的最後 1 KiB |
| RAM 0xFF710..0xFF71F | No-init owner／handoff |

- `image_metadata_config.h` 負責 geometry、format、policy 與 Boot identity。
- `can_boot_config.h` 負責 IDs 與 compiled rate masks。`hal/device/f24_device_config.h` 負責實際 FD timing／RXMB overrides。
- Metadata 要求 mode mask 2、nominal mask 4、data mask 2，Classical image 不相容。Parser 為獨立編譯的 `image_metadata.c/.h`，搭配 project profile。

## 接收與 IRQ 職責

- RXMB0 以 64-byte 容量接收 standard control 0x700 與 block 0x720。`Device_CanRxIsr` 確認 RMND、檢查 header／length，再存入八-entry RAM queue。
- Main loop 負責 metadata／CRC／Flash 及有界 TX polling。Driver vect ISR 關閉，Boot 透過完整 AA／55 dispatcher 擁有 physical 0x4C。App 在 0x4C 註冊自己的 no-vect RETI handler。
- Queue 滿時丟棄最新 frame，overwrite／invalid reads 也會丟棄。Sticky faults 與 saturating discarded-frame observations 可由 `Device_CanRxFaults()`／`Device_CanRxDrops()` 及 debugger map symbols 觀察。
- Flash busy 期間以關閉 interrupts 的方式執行已檢查的 RAM-only RFD chain。Host 等待 COMMIT ACK 後才傳下一 block。
- Boot reply 使用設定的 standard response ID、FD＋BRS 與八 payload bytes。詳見 [FD 接收／Flash 流程](https://released.github.io/slide_boot_loader_for_RL78/#can-fd-device-rx)。

## 建置與檢查

以 CS+ 與 CC-RL 開啟此工程的 `.mtpj`，執行 **Build / Rebuild**。既有工程建置 hooks 會自動執行。

<details><summary>選用命令列建置</summary>

可直接使用工程的 CS+ CC-RL 建置。以下為在此 Boot 目錄使用 Windows PowerShell 5.1／.NET 的替代入口：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

</details>

- Native software models 為維護者檢查。一般 MCU 建置使用 CS+ 及既有 PowerShell hooks，不需要 Python。
- Pre／post-build hooks 核對所選工程並檢查 linked outputs。封裝限制 8 KiB Boot、至少 512 bytes spare，並檢查完整 vectors、metadata、CRC、Flash bounds 與 RAM-only RFD。
- App-only 建置不改寫 Boot。Preparation 保留 project-relative generator bookkeeping，只移除 iodefine command comment 的機器路徑，不改變 SFR declarations 或 toolchain 安裝設定。
- SC 重新產生後使用相同建置入口。

## 燒錄器與 Tool 使用檔案

| 產物 | 用途 |
| --- | --- |
| `DefaultBuild/boot0000_1FFF.hex` | 燒錄器安裝 Boot |
| App `DefaultBuild/flash_app_variable_CRC.hex` | 燒錄器安裝封裝後 App |
| App `boot_app.hex` | 合併 Boot／App 燒錄映像 |
| App `DefaultBuild/RL78_F24_Boot_loader_CAN_FD_app_update.bin` | Tool CAN FD App 更新 |
| App `DefaultBuild/app_build_report.html` | 實際 linked metadata、CRC／hash 與 IRQ report |

1. 以燒錄器安裝此 Boot，搭配相符的 FD App。Raw App MOT 或 combined binary 不能作為 Tool update image。
2. 經 Misc 更新 MCU Host App，取得 FD burst capability bit13，Host Boot 不變。
3. Tool 選 CAN FD／500K／2M，再 Discover。若目前執行 App，先 Enter Boot，再載入配對 BIN 並 Start Device Update。
4. 存在有效 App 時，ENTER 至 START 前的 inactivity window 為 30 秒，到期後須重新 Discover。
5. 完成條件是 END CRC 與 reset 後 App confirmation，不能僅依 progress 判定。

## 編輯與參考資料

App 輸入為 `app_image_config.h` 與 `app_irq_handlers.h`。產生的 INC、identity 與 vector 檔案為輸出，見 [metadata／vector 實作指南](https://released.github.io/slide_boot_loader_for_RL78/#device-metadata-vector-workshop)、[IRQ ownership](https://released.github.io/slide_boot_loader_for_RL78/#device-irq-ownership)與 [CAN FD 指南](https://released.github.io/slide_simple_renesas_isp_tool/#can-fd-update)。

## 驗證範圍

- Clean builds 與 software models 檢查 metadata、IRQ／Flash bounds、FD packing、CRC、retry／replay 與 malformed input。實體 FD bus／RFD／IRQ／power acceptance 須有實板證據。
- 一般 500K／2M／BRS 接收與 App 更新已有保存的實板證據：standalone Transfer tests、初次 Boot 燒錄及 App → ENTER → update → APP_READY／live identity。
- 該次更新 Host error counters 無增加，UART counter 持續執行。長時間壓力、queue-full 與 power／fault recovery 仍為獨立 acceptance 項目。

## 工程入口

- `custom_func.c` 提供 `hardware_init()` 初始化與 `loop()` 前景服務。應用程式的初始化與前景工作放在這些 callback，保留既有通訊 service 呼叫。
- 所選的 main／startup adapter 管理入口與交接。
- 產生的周邊原始檔留在 `src/`。使用 Code Generator 或 Smart Configurator 後，保留 MTPJ 的來源檔選擇，再重建檢查映像與向量。

## 專案配置與獨立建置

此專案包含自己的來源碼、設定 header 與建置工具，不需要相鄰的 Boot、App 或 Transfer checkout 才能編譯。資料夾名稱須與 `.mtpj` 檔名相符，必要時移除 ZIP 下載附加的尾碼。可在 CS+ 執行 Rebuild，或使用以下本地 PowerShell 入口：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

| 位置 | 責任 |
| --- | --- |
| `custom_func.c` | `hardware_init()` 初始化、`loop()` 週期工作與 runtime orchestration |
| `hal/can` | 此專案使用的 CAN service、controller driver 與 adapter |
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

## 角色與啟動流程

- 角色：Boot。
- [F24／CAN FD Boot／App 流程與平台差異](https://released.github.io/slide_boot_loader_for_RL78/architecture.html#boot-flow-f24-can-fd)。
- Transfer 使用自己的 programmer HEX，不進入 Flash 更新路徑。
- Boot 與 App 維持配對的映像及 IRQ 契約。
