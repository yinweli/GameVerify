# GameVerify

**GameVerify** 是可供 Claude Code 與 Codex 使用的遊戲規則驗證 Skill。設計階段用具體案例檢查規格，實作後用相同案例比對遊戲結果。

## 核心能力

- 分開回報三種結論：規格內部是否一致、實作是否符合規格、設計假設是否成立。
- 執行前先獨立寫下預期值，不用待測程式產生自己的答案。
- 涵蓋零值、門檻、同分、多項需求競爭與不變條件。
- 以拆分、合併、改序等對照測試，以及跨系統因果鏈與長期模擬找出規則漏洞。
- 找到反例後逐步縮小，優先找出不依賴未定裁決的反例。
- 每個案例標記通過、未通過、無法判定、設計疑慮或待測試；只有違反已確認的條件才判未通過。
- 預設只回報結果；使用者要求時才修改規格或保留測試檔。

## Repository 結構

```text
GameVerify/
├── README.md
├── CHANGELOG.md
└── skills/
    └── game-verify/
        ├── SKILL.md
        ├── agents/
        │   └── openai.yaml
        └── references/
            └── allocation.md
```

一般驗證只需讀取 `SKILL.md`；涉及整數分配或報告需要範例時，才讀取 `references/allocation.md`。`agents/openai.yaml` 提供 Codex 介面使用的顯示名稱、簡短說明與預設提示。

## 安裝

將 `skills/game-verify/` **整個資料夾**複製到所使用工具的 Skill 目錄：

| 工具 | 個人 Skill 目錄 | 專案 Skill 目錄 |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Codex | `~/.agents/skills/` | `.agents/skills/` |

安裝後應有 `~/.claude/skills/game-verify/SKILL.md` 或 `~/.agents/skills/game-verify/SKILL.md`。實際路徑與重新載入方式依所使用工具的版本為準。

不安裝也可以使用：在任務中直接指定 `SKILL.md` 的完整路徑。

## 使用範例

- 「使用 game-verify 驗證資源與工程規格。試算兩項工程競爭三種資源時，瓶頸解除後的分配結果。」
- 「使用 game-verify 比較艦隊拆分前後的總供應。列舉小整數組合，找出不依賴同分裁決的反例。」
- 「使用 game-verify 推演物流中斷到恢復的三個回合。逐回合列出供應、工程進度與尚未定義的結算時機。」

要保留回歸案例或修改規格時，在任務中指定範圍。

## 與其他 Skill 的分工

- **GameCraft：** 提供遊戲設計原則，用來提出與審查玩法、系統設計。
- **SpecKeeper：** 建立與維護設計規格，管理定案狀態、權威來源與待決事項。
- **DocCraft：** 撰寫與改寫給人或 AI 代理讀的文件。
- **CodeCraft：** 依確認的規格實作程式，並執行相關驗證。
- **GameVerify：** 以情境試算與對照測試驗證遊戲規則與實作，回報反例與規則缺口。
- **RepoFlow：** 負責 Git 工作樹、Commit、分支、PR 與合併程序。

每個 Skill 都可以獨立安裝，不強制依賴其他 Skill。專案有更明確的規範時，以專案規範為準。

## 維護

- 版本紀錄見 [CHANGELOG.md](CHANGELOG.md)。
- 每個 PR 直接在 CHANGELOG 寫入新版號，不使用 Unreleased。
- 建議測試：觸發條件、預期值獨立推導、反例縮小、草稿矛盾標為暫定、只回報時不改檔。
- 未加入 `LICENSE`，公開授權方式由 Repository 擁有人決定。
