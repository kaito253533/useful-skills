# useful-skills

[繁體中文](README.md) | **English**

A personal collection of Claude Skills. Each skill lives in its own folder containing a `SKILL.md` (required) and any supporting files.

## Skills

| Skill | Description |
| --- | --- |
| [daily-todo](daily-todo/) | Automatically records to-dos and completed tasks per project/topic (with timestamps and deadlines), lists what's left when you say "list todo", and reminds you of overdue and upcoming items. |

## Directory structure

```
useful-skills/
├── daily-todo/
│   ├── SKILL.md            # the skill itself
│   ├── todo.template.md    # template for the todo data file
│   └── todo-data/          # your own todo data (created on first use, in .gitignore, never uploaded)
│       ├── todo.md         # open items + this month's completed items
│       └── archive/        # completed items from earlier months, one file per month (YYYY-MM.md)
└── .gitignore
```

## Installation

Copy the skill folder you want (e.g. `daily-todo/`) into Claude's skills directory (for Claude Code: `~/.claude/skills/`), or import the folder the way your Claude product supports. The folder name must match the `name` in `SKILL.md`.

## daily-todo

### What it does

No commands needed — just talk normally:

| You say | Result |
| --- | --- |
| "Project A needs XXX" | Adds a to-do with its creation time |
| "Project A has to deliver XXX by next Friday" | Adds a to-do and converts the deadline to an absolute date |
| "XXX for project A is done" | Marks it complete with the completion time |
| "list todo" | Lists all open items |
| "list todo for project A" | Lists open items for that project only |
| "What did I finish this week?" | Reviews the completed log |
| "What did I finish in October?" | Reviews that month's archive file |

The skill is written in Traditional Chinese and is tuned for Chinese phrasing (e.g. 「列出todo」「做完了」), but English requests like the ones above work too.

### Deadlines

- Relative expressions such as "next Friday", "end of the month" or "12/15" are converted to absolute dates and confirmed with you (date plus weekday).
- Lists are split into three sections: overdue, due within 3 days, and everything else (grouped by project, sorted by deadline).
- Whenever you add or complete an item, you also get a reminder if anything is overdue or due within 3 days.

### Data file

- Default location: `todo-data/todo.md` inside the skill folder (e.g. `~/.claude/skills/daily-todo/todo-data/todo.md`). It's plain Markdown, so you can view or edit it in any editor.
- All times use the Taipei time zone (`Asia/Taipei`).
- **Monthly archive**: `todo.md` keeps only open items and this month's completed items. On the first write of a new month, completed items from earlier months are moved automatically to `todo-data/archive/YYYY-MM.md`, so the file doesn't keep growing.
- `daily-todo/todo-data/` is in `.gitignore`, so your personal to-dos are never uploaded. When updating the skill, overwrite only `SKILL.md` and `todo.template.md` — don't delete and reinstall the whole folder, or your data goes with it. If your setup needs a different path, just tell Claude to use it.

### Data format

Field labels are written in Chinese: 建立 = created, 完成 = completed, 備註 = note, 已完成紀錄 = completed log.

```
## <project name>
- [ ] <item> | 建立: 2026-11-29 14:30 | deadline: 2026-12-05 | 備註: <optional>

## 已完成紀錄
- [x] <project> | <item> | 建立: 2026-11-29 14:30 | 完成: 2026-12-01 09:10 | deadline: 2026-12-05
```

## Adding a skill

1. Create a new folder at the repo root (lowercase, hyphenated, e.g. `my-new-skill/`).
2. Add a `SKILL.md` whose frontmatter includes `name` (same as the folder) and `description`.
3. Add a row to the Skills table above (in both README files).
4. If the skill produces personal data, keep it in a separate folder and add that folder to `.gitignore`.
