# Ash Chang

BMC 韌體工程師，現任 Supermicro BMC Firmware Engineer。
負責 Gen12 至 Gen15 之 Legacy BMC 與 OpenBMC 韌體維護、DMTF Redfish 管理介面開發與問題分析。
國立中央大學資訊工程研究所碩士。

## 工作經歷

- **BMC Firmware Engineer｜Supermicro（2026.03–至今）**：
  維護 Gen12–Gen15 平台之 Legacy BMC 與 OpenBMC，9 個月內合併 78 筆 MR 並同步至多平台分支。
  聚焦 DMTF Redfish 標準介面開發，涵蓋 Sensors、Power、Network 與 GPU 管理功能：
  完成 Redfish 2025.4 schema 升級與版本對齊；實作 Absolute / Idle session timeout 分離並修正非法 timestamp 導致的 service crash；強化 BIOS 檔案上傳檢查、參與 Anti-rollback ID 設計、實作換憑證不斷線並修補憑證 modulus 驗證繞過；修正 NetworkProtocol port 行為、DST/AutoDST 時間 offset 與 GPU 溫度門檻及 ThermalSubsystem PATCH 權限檢查。
  `OpenBMC` `Legacy BMC` `Redfish` `Linux` `Embedded`

- **創辦人｜五元工作室（2023.09–2025.12）**：
  於《新楓之谷》虛擬寶物交易市場建立線上交易品牌，獨立經營超過 3,000 人的 Line 交易社群，累積超過 3,000 名買賣客戶與 4,000 筆 8591 交易紀錄，負責營運、行銷與客服。

## 專案與研究

- **[Valorant-Tracker](https://github.com/AshChang0221/Valorant-Tracker)**：
  Discord Bot，追蹤 Valorant 帳號對戰紀錄，產生比賽計分板圖卡與賽前預測（fork 自 [Ian-I-Chien/Valorant-Tracker](https://github.com/Ian-I-Chien/Valorant-Tracker)）。
  `Python` `SQLite` `Discord.py`

- **碩士論文｜PSO-XGB 網路流量分類**：
  以粒子群最佳化（PSO）調整 XGBoost 超參數並進行特徵選擇，於 CIC-Darknet2020 資料集驗證。相較手動調參之 XGBoost，準確率提升 5.2% / 6.78%，預測時間縮短 23.52% / 9.27%。
  `Python` `XGBoost` `PSO` `Packet Analysis`

- **邊緣運算整合 SD-WAN**：
  以 Mininet 建置 SD-WAN 拓撲，透過 Ryu 實作流量調度，作為邊緣運算資源配置的驗證平台。發表於 2022 ICTC、2022 TANET。
  `SDN` `SD-WAN` `Mininet` `Ryu`

## 開發方式

將 AI 開發工具整合進韌體開發流程，協助程式設計、問題分析與除錯，加速 Build、Code、Upload、Debug 的開發迴圈。
持續探索生成式 AI 與自動化工作流程在工程領域的應用，減少重複性任務，將精力集中在系統設計、架構思考與高價值問題的解決。

## 其他

- 碩士期間以聽眾身分參與 IETF 113、IETF 114 國際會議。
- Email：a725825822@gmail.com
