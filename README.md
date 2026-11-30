# useful-skills

**繁體中文** | [English](README.en.md)

個人收集的 Claude Skills。每個 skill 一個資料夾，內含 `SKILL.md`（必要）與其他輔助檔案。

## Skills

| Skill | 說明 |
| --- | --- |
| [daily-todo](daily-todo/) | 自動記錄各案子/題目的待辦與完成事項（含時間與 deadline），說「列出todo」就列出剩餘項目，並提醒逾期與即將到期的項目。 |

## 目錄結構

```
useful-skills/
├── daily-todo/
│   ├── SKILL.md            # skill 本體
│   ├── todo.template.md    # 待辦資料檔範本
│   └── todo-data/          # 你自己的待辦資料（第一次使用時自動建立，已加入 .gitignore，不會上傳）
│       ├── todo.md         # 未完成項目 + 本月完成紀錄
│       └── archive/        # 較早月份的完成紀錄，每月一檔（YYYY-MM.md）
└── .gitignore
```

## 安裝

把想用的 skill 資料夾（例如 `daily-todo/`）複製到 Claude 的 skills 目錄，或依你使用的 Claude 產品的方式匯入該資料夾。資料夾名稱需與 `SKILL.md` 裡的 `name` 一致。

## daily-todo

### 它做什麼

不用下指令，直接在對話中說：

| 你說 | 結果 |
| --- | --- |
| 「A 案子要做 XXX」 | 新增待辦，記錄建立時間 |
| 「A 案子下週五前要交 XXX」 | 新增待辦，換算並記錄 deadline |
| 「A 案子的 XXX 做完了」 | 標記完成，記錄完成時間 |
| 「列出todo」 | 列出所有未完成項目 |
| 「列出 A 案子的 todo」 | 只列出該案子的未完成項目 |
| 「這週完成了什麼」 | 從已完成紀錄回顧 |
| 「10 月完成了什麼」 | 從該月的歸檔檔回顧 |

### Deadline 處理

- 「下週五」「月底」「12/15」等說法會換算成絕對日期並與你確認。
- 列表分三區：已逾期、3 天內到期、其他（依案子分組，依 deadline 排序）。
- 每次新增或完成事項時，若有逾期或 3 天內到期的項目，會順帶提醒。

### 資料檔

- 預設位置：skill 資料夾內的 `todo-data/todo.md`（例如 `~/.claude/skills/daily-todo/todo-data/todo.md`），格式為 Markdown，可直接用編輯器查看或修改。
- 所有時間使用台北時區（`Asia/Taipei`）。
- **按月歸檔**：`todo.md` 只保留未完成項目與本月的完成紀錄。進入新月份後第一次寫入時，上個月以前的完成紀錄會自動搬到 `todo-data/archive/YYYY-MM.md`，檔案不會越來越長。
- `daily-todo/todo-data/` 已列入 `.gitignore`，你的個人待辦不會被上傳。更新 skill 時只覆蓋 `SKILL.md` 與 `todo.template.md`，不要整個資料夾刪掉重裝，以免資料檔一起被刪。若你的環境路徑不同，可在對話中告訴 Claude 改用其他路徑。

### 資料格式

```
## <案子名稱>
- [ ] <事項> | 建立: 2026-11-29 14:30 | deadline: 2026-12-05 | 備註: <選填>

## 已完成紀錄
- [x] <案子> | <事項> | 建立: 2026-11-29 14:30 | 完成: 2026-12-01 09:10 | deadline: 2026-12-05
```

## 新增 skill

1. 在根目錄建立新資料夾（小寫、連字號，例如 `my-new-skill/`）。
2. 放入 `SKILL.md`，開頭 frontmatter 需有 `name`（與資料夾同名）和 `description`。
3. 在上方 Skills 表格加一列（中英文 README 都要加）。
4. 若 skill 會產生個人資料，請把資料放在獨立資料夾並加入 `.gitignore`。
