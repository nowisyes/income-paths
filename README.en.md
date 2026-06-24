# income-paths

🌐 [Español](README.md) · **English**

A **portable skill** for finding income paths through a deep interview. It's generic: it works for anyone, not personalized to any single user.

It interviews you in depth (15–20 questions, one at a time, in a demanding and honest style) about your real skills, resources and interests, and returns **3 realistic income paths** —low-risk, no fantasies— each with a 90-day roadmap and the one action to start today.

## Download

```bash
git clone https://github.com/nowisyes/income-paths.git
```

Or use the **Code → Download ZIP** button on GitHub.

Files:
- `SKILL.md` — the full skill.
- `prompt-portable.md` — copy-paste version for use without Claude Code.
- `README.md` / `README.en.md` — this file.

## If you use Claude Code

Ask your Claude Code something like:

> "Install this skill: create the folder `~/.claude/skills/income-paths/` and save the `SKILL.md` and `prompt-portable.md` files there."

(Or just copy the whole `income-paths/` folder into `~/.claude/skills/`.)

Then invoke it with `/income-paths` or by saying "help me find income paths".

The skill creates a `~/income-paths/{date}-{slug}/` folder on your machine and saves every interview answer there (that's why it needs file-write permission; it's normal for your agent to ask).

## If you use Codex or another CLI agent

Codex doesn't have Claude Code's skill system, but the skill works all the same: give it the contents of `SKILL.md` and say:

> "Follow these instructions exactly as your role. Create the files it specifies in a local folder and checkpoint after every answer."

## If you use ChatGPT / Claude web / Gemini (no file access)

Open `prompt-portable.md`, copy the whole block and paste it into the chat. It won't create folders; at the end it gives you a summary for you to save yourself.

## License

MIT — see [LICENSE](LICENSE).
