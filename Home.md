# Maestro Repo Wiki

> 統一調度 AI PR 審查機器人的收斂層。以下 78 頁由 Qoder Repo Wiki 產生，內容對應 `master` 分支；程式碼連結皆指向本倉庫，Mermaid 圖表由 GitHub 直接渲染。

**原始碼**：[mikeah2011/maestro](https://github.com/mikeah2011/maestro) ｜ **設計文件**：[docs/DESIGN.md](https://github.com/mikeah2011/maestro/blob/master/docs/DESIGN.md) ｜ **README**：[README.md](https://github.com/mikeah2011/maestro/blob/master/README.md)

---

### 總覽與指南

- [部署與發布](部署與發布)
- [測試策略](測試策略)
- [開發者指南](開發者指南)
- [快速開始](快速開始)
- [專案概覽](專案概覽)
- [資料模型](資料模型)
- [API 參考](API-參考)
- [Git 平台整合](Git-平台整合)

### 系統架構

- [系統架構](系統架構)
- [系統上下文與分層架構](系統上下文與分層架構)
- [Git Platform 整合](Git-Platform-整合)
- [核心循環引擎（LoopOrchestrator）](核心循環引擎（LoopOrchestrator）)
- [輪次預算（RoundBudget）](輪次預算（RoundBudget）)
- [事件系統（EventEmitter）](事件系統（EventEmitter）)
- [提交節流（CommitThrottle）](提交節流（CommitThrottle）)
- [問題處理管道](系統架構-—-問題處理管道)
- [狀態機（StateMachine）](狀態機（StateMachine）)
- [AI Provider 架構](AI-Provider-架構)
- [AIProvider 抽象介面](AI-Provider-架構-—-AIProvider-抽象介面)
- [Classifier 分類器](系統架構-—-問題處理管道-—-Classifier-分類器)
- [ClaudeCodeProvider（claude CLI）](AI-Provider-架構-—-ClaudeCodeProvider（claude-CLI）)
- [ClaudeProvider（Anthropic API）](AI-Provider-架構-—-ClaudeProvider（Anthropic-API）)
- [ConvergenceMonitor 收斂監控](系統架構-—-問題處理管道-—-ConvergenceMonitor-收斂監控)
- [Dedup 三層去重管道](系統架構-—-問題處理管道-—-Dedup-三層去重管道)
- [FixEngine 自動修復引擎](FixEngine-自動修復引擎)
- [SecretScanner 敏感資訊掃描](系統架構-—-問題處理管道-—-SecretScanner-敏感資訊掃描)

### 核心循環引擎

- [核心循環引擎](核心循環引擎)
- [CommitThrottle 提交節流](CommitThrottle-提交節流)
- [EventEmitter 事件系統](EventEmitter-事件系統)
- [LoopOrchestrator 循環協調器](LoopOrchestrator-循環協調器)
- [RoundBudget 輪次預算](RoundBudget-輪次預算)
- [StateMachine 狀態機](StateMachine-狀態機)

### 問題處理管道

- [問題處理管道](問題處理管道)
- [Classifier 分類器](問題處理管道-—-Classifier-分類器)
- [ConvergenceMonitor 收斂監控](問題處理管道-—-ConvergenceMonitor-收斂監控)
- [Dedup 三層去重管道](問題處理管道-—-Dedup-三層去重管道)
- [SecretScanner 敏感資訊掃描](問題處理管道-—-SecretScanner-敏感資訊掃描)

### AI 自動修復引擎

- [AI 自動修復引擎](AI-自動修復引擎)
- [AIProvider 抽象介面](AI-自動修復引擎-—-AIProvider-抽象介面)
- [ClaudeCodeProvider（claude CLI）](AI-自動修復引擎-—-ClaudeCodeProvider（claude-CLI）)
- [ClaudeProvider（Anthropic API）](AI-自動修復引擎-—-ClaudeProvider（Anthropic-API）)
- [FixEngine 修復引擎](FixEngine-修復引擎)

### CLI 命令參考

- [CLI 命令參考](CLI-命令參考)
- [maestro audit — 審計分類決策](maestro-audit-—-審計分類決策)
- [maestro doctor — 環境診斷](maestro-doctor-—-環境診斷)
- [maestro init — 初始化設定](maestro-init-—-初始化設定)
- [`bots list` — 列出機器人](bots-list-—-列出機器人)
- [`maestro loop status` — 查看狀態](loop-status-—-查看狀態)
- [循環恢復 — `maestro loop resume`](loop-resume-—-恢復循環)
- [bots register — 註冊機器人](bots-register-—-註冊機器人)
- [bots unregister — 移除機器人](bots-unregister-—-移除機器人)
- [loop start — 啟動循環](loop-start-—-啟動循環)
- [loop stop — 停止循環](loop-stop-—-停止循環)
- [maestro bots — 機器人管理](maestro-bots-—-機器人管理)
- [maestro loop — 循環控制](maestro-loop-—-循環控制)

### 設定指南

- [設定指南](設定指南)
- [環境變數展開語法](環境變數展開語法)
- [設定優先順序與載入機制](設定優先順序與載入機制)
- [Bots Registry 設定](Bots-Registry-設定)
- [Git Platforms 設定](Git-Platforms-設定)
- [Language Plugins 設定](Language-Plugins-設定)
- [Security 設定](Security-設定)
- [Stop Conditions 設定](Stop-Conditions-設定)
- [自訂 HTTP 提供者](Custom-HTTP-Provider)
- [AI Providers 設定](AI-Providers-設定)
- [Claude Provider（Anthropic API）](Claude-Provider（Anthropic-API）)
- [Google Gemini Provider](Google-Gemini-Provider)
- [Local Ollama Provider](Local-Ollama-Provider)
- [OpenAI Provider](OpenAI-Provider)
- [Provider Routing Table 配置](Provider-Routing-Table-配置)

### 外部整合與擴充

- [外部整合與擴充](外部整合與擴充)
- [自訂 AI Provider](自訂-AI-Provider)
- [自訂 Git Platform](自訂-Git-Platform)
- [Bot Registry 擴充](Bot-Registry-擴充)
- [Claude Code Skill 整合](Claude-Code-Skill-整合)
- [GitHub Action 使用](GitHub-Action-使用)
- [GitLab CI 範本](GitLab-CI-範本)
- [MCP Server 整合](MCP-Server-整合)

---

共 78 頁。
