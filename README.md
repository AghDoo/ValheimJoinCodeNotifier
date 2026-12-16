# ValheimJoinCodeNotifier

Valheim 專用伺服器端 BepInEx 插件，監控跨平台遊戲加入碼（Join Code）的變化，並透過 Discord Webhook 自動發送通知。

**ValheimJoinCodeNotifier** 的目標是讓伺服器管理者在加入碼更新時，能即時取得最新資訊，不必手動查看伺服器狀態或重新轉貼加入碼。

## 功能目標

- **監控加入碼變化**：偵測 Valheim 專用伺服器的跨平台加入碼是否更新。
- **Discord 通知**：加入碼發生變化時，透過設定的 Discord Webhook 發送通知。
- **伺服器端運作**：以 BepInEx 插件形式部署於 Valheim 專用伺服器。

## 目標環境

| 項目 | 目標 |
| --- | --- |
| 遊戲 | Valheim |
| 執行環境 | Valheim Dedicated Server |
| Mod Framework | BepInEx 5 |
| 開發語言 | C# |
| 通知服務 | Discord Webhook |

> .NET Target Framework、相依套件及支援的 Valheim／BepInEx 版本，將依實際開發與相容性測試結果確認。

## 安裝與設定

目前專案仍在開發初期，尚未提供可供安裝的 Plugin DLL 或正式 Release。安裝步驟、設定檔位置與參數格式會在功能實作及測試完成後補上。

## 開發狀態

目前規劃中的主要工作：

- [ ] 取得並監控伺服器跨平台加入碼
- [ ] 偵測加入碼變更
- [ ] 設定 Discord Webhook
- [ ] 發送加入碼變更通知
- [ ] 驗證伺服器重啟、網路中斷及加入碼更新等情境
- [ ] 整理安裝、設定與建置文件

## 安全性

Discord Webhook URL 含有可直接發送訊息的憑證，請勿將實際 URL 提交至 Git Repository、公開 Issue 或日誌。正式實作時應透過本機設定檔管理，並避免在錯誤訊息中輸出完整 URL。

---

*This project is a server-side BepInEx plugin for Valheim. It monitors crossplay join-code changes and sends notifications to Discord through a webhook.*
