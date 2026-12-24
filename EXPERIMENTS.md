## Part 1 — Setup Log

- **Repo / App:** `RecallApp` (Kotlin + Jetpack Compose + Material 3 — 3-screen AI sandbox)
- **Test Device:** Samsung Galaxy S24 FE
    - *Key constraint:* Marketed with Galaxy AI, **not** on Google's official ML Kit GenAI / Gemini Nano supported list (Samsung starts at S25/S26). Offline plan: **LiteRT-LM** (open models like Gemma) + hybrid cloud fallback later.
- **Environment:** OS `macOS`, Android Studio `Rabbit 2 | 2026.2.2`, Total setup time `60 mins`
- **Tools Installed:**
    - Claude Code CLI
    - Google Android CLI + official plugin (`android-cli@android-cli-plugin`)
- **Skills Installed (kept lean on purpose):**
    - `jetpack-compose-performance` (10 Markdown files — `SKILL.md` + refs)
    - `litert-lm` (for offline open LLMs on S24 FE)
    - *Why not `--all`?* Every extra skill adds baseline context/token noise; install only what the current milestone needs.

### Gotchas Hit (Blog Gold)
1. **Plural command:** `android skill` fails — the right subcommand is `android skills add <skill> --project=.`.
2. **Wrong target folder on a fresh repo:** Because `RecallApp` had no `.claude/` folder yet, `android skills add jetpack-compose-performance --project=.` dropped the 10 files into `.agents/skills/`, which Claude Code doesn't scan.
    - *Fix:* Moved to `.claude/skills/` and removed `.agents/`. Pass `--agent=claude-code` explicitly on future installs (`android skills add --agent=claude-code litert-lm --project=.`).
3. **Separate Git identity for blog repos:** Used `git config --local` (and `includeIf` pointing to a non-dot `~/gitconfig-personal` file so OS file explorers don't block creating a dotfile).
4. **S24 FE / Gemini Nano expectation gap:** Checked official device support *before* writing code so the architecture starts with an `AiEngine` interface instead of hardcoding Gemini Nano.

### Verification (Step 5)
- `adb devices` (S24 FE): `pass`
- `./gradlew assembleDebug`: `pass-21s`
- Claude Code sees both skills (`jetpack-compose-performance`, `litert-lm`): `yes`