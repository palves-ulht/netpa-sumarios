---
name: preencher-sumarios
description: Drafts and posts the weekly class summaries (sumários) to netPA, Universidade Lusófona's academic system, for the class this project belongs to. Use when the user says "preenche os sumários", "lança os sumários", "fill the sumários", "fill the summaries", "post this week's summaries", or asks what summaries are missing in netPA.
---

# Preencher sumários no netPA

Post the lesson summaries for this class to netPA. The netPA work is done by a bundled script; your job is to find which lessons are open, draft good summaries from this project's materials, get the user's approval, and post.

Before each command below, resolve the plugin root in the same shell invocation (shell
variables do not persist between separate tool calls):

- **Claude Code:** `PLUGIN_ROOT="$CLAUDE_PLUGIN_ROOT"`.
- **Copilot CLI:** it does not expose `CLAUDE_PLUGIN_ROOT` to skills. Find this skill's installed `SKILL.md`, then derive the plugin root:
  `COPILOT_ROOT="${COPILOT_HOME:-$HOME/.copilot}"; SKILL_FILE="$(find "$COPILOT_ROOT" "$HOME/.agents" -path '*/skills/preencher-sumarios/SKILL.md' -print -quit 2>/dev/null)"; test -n "$SKILL_FILE" || { echo "Could not locate the installed netpa-sumarios skill" >&2; exit 1; }; PLUGIN_ROOT="$(cd "$(dirname "$SKILL_FILE")/../.." && pwd)"`.

Run the script from the project folder, so it finds `netpa.toml`: `python3 "$PLUGIN_ROOT/scripts/sumarios.py"`.

## Hard rules

- **Never post without explicit approval in chat** of the exact text shown. Run with `--simular` first; run with `--confirmar` only after the user says yes to that plan. Edits mean a new `--simular` and a new yes.
- **Never read, print, cat or quote `netpa.toml`** — it holds the user's password. Only check that it exists (`ls`). Never put the password on a command line.
- Lessons in state **Faltou** are past the deadline and read-only on the web. Do not try to post them. Tell the user to post them late from the Lusófona mobile app, which asks for a justification. Offer to draft the Summary/Description text for them to paste there.

## Workflow

### 1. Check setup

Look for `netpa.toml` in the project folder (or a parent). If it's missing, stop and explain the one-time setup: copy `$PLUGIN_ROOT/netpa.exemplo.toml` into the class folder as `netpa.toml` and fill in `user`, `ano_letivo` and, optionally, `uc` for this class. You may write these yourself if the user tells you their netPA user and the UC; never write the password.

The password:
- **Claude Code on the user's Mac:** leave `password` out of `netpa.toml`; the script reads it from the macOS Keychain (service `netpa`). If the Keychain has no entry, the script fails at login. Ask the user to run `security add-generic-password -s netpa -a <user> -w` in their own terminal.
- **Cowork (sandbox, no Keychain):** the user writes `password = "..."` into `netpa.toml` themselves; never take it in chat. Suggest adding `netpa.toml` to `.gitignore` if the folder is a git repo.

### 2. List what's open

```bash
python3 "$PLUGIN_ROOT/scripts/sumarios.py" listar
```

Each line is `date weekday time  UC (code) / turma  state`. "Por Lançar" lessons can be posted. If there is nothing "Por Lançar", say so (and mention any "Faltou") and stop.

Turma prefixes: `T…` = theory (Teórica), `L…` = lab (Laboratorial), `P…` = practical (Prática). Usually all turmas of the same kind in one week get the same summary — confirm this from the list rather than assuming (e.g. two theory lessons for the same turma in one week need different texts and a `datas` filter).

### 3. Draft the summaries from the class materials

For each open week and each kind of lesson, work out what was taught on that date:

- Search this project for that week's materials: the semester plan / calendar (often lists lesson number → date → topic), slide decks, worksheets (fichas), quizzes. Match by date, week number or lesson number.
- Look at what was already posted for earlier weeks: the previous `sumarios/*.toml` week files in this project, to continue the numbering and keep the style consistent. `listar --todos` shows which lessons are already posted.
- If the materials don't make it clear which content went with that date, ask the user — don't guess.

Style: if the project has `sumarios/estilo.md` (the teacher's own examples, rules and notes about their turmas), follow it — it overrides the defaults. Otherwise follow `references/estilo.md`, and once a few weeks are posted, offer to create `sumarios/estilo.md` from `$PLUGIN_ROOT/estilo.exemplo.md`.

Write in European Portuguese:
- **resumo**: short title, max 100 characters.
- **texto**: 2–6 lines, one topic per line; each line becomes a paragraph. Plain text, no bold, no markdown.

### 4. Write the week file

Save it in the project as `sumarios/<monday-date>.toml` (create the folder if needed); it's the record of what was posted. Format:

```toml
de = "2026-09-28"          # Monday of the week
# ate = "2026-10-04"       # optional, default de + 6 days

[[sumario]]
turmas = ["T*"]
tipo = "Teórica"           # Teórica | Teórico-prática | Prática | Seminário | Laboratorial
resumo = "Tema A - parte 2"
texto = """
Primeiro tópico da aula
Segundo tópico da aula
"""

[[sumario]]
turmas = ["L*"]
tipo = "Laboratorial"
resumo = "Tema A - exercícios"
texto = """
Exercícios sobre o tema A
"""
```

Optional per block: `presencas = 18` (default = number enrolled, which is what the user normally posts). If the script reports `nº de presenças inválido ('0')`, netPA has nobody enrolled in that turma (it happens with some turmas; note it in `sumarios/estilo.md` so you ask up front next time). Ask the user how many students attended, then add `presencas` to that turma's block. Give it its own block if the other turmas should keep the default, `datas = ["2026-09-29"]`, `uc = <código>`, `bibliografia`, `observacoes`, `link`.

### 5. Simulate and get approval

```bash
python3 "$PLUGIN_ROOT/scripts/sumarios.py" lancar sumarios/2026-09-28.toml --simular
```

Show the user, compactly: each lesson that will be posted (date, turma), and the full resumo + texto for each block. Mention lessons that are open but have no summary in the file, and any Faltou. Ask for a yes or for edits.

### 6. Post

Only after an explicit yes:

```bash
python3 "$PLUGIN_ROOT/scripts/sumarios.py" lancar sumarios/2026-09-28.toml --confirmar
```

The script re-reads netPA after posting and prints `✓`/`✗` per lesson. Report that result as-is. If any `✗`, tell the user to check those lessons in netPA in the browser; do not retry blindly.

## Errors

See `references/problemas.md` for login failures, network errors, and netPA changes.
