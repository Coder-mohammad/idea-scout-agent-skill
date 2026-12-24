# idea-scout

An agent skill that finds hackathon and side-project ideas from live evidence instead of the model's memory, and checks every idea against what already exists.

Ask any AI for hackathon ideas and you get the same ones every other team gets, many of them already built. This skill changes what the agent works from:

1. **Bans the obvious.** The agent writes down its first 10 to 15 ideas, then can't use them.
2. **Collects evidence.** Real complaints from app reviews, Hacker News, GitHub and Stack Exchange, plus tech released in the last 120 days.
3. **Pairs them at random,** so the model can't fall back on familiar combinations.
4. **Checks each idea** on Devpost, GitHub, Hacker News, the App Store, npm, research papers and the web.
5. **Rejects unproven ideas.** A script refuses any idea without saved search results, real evidence and working links.

## Install

Needs Python 3.8+, git and internet access. No API keys.

**Claude Code**

```bash
git clone https://github.com/Coder-mohammad/idea-scout-agent-skill.git ~/.claude/skills/idea-scout
```

**Codex, and other agents that read `~/.agents/skills`** (such as Cursor, Gemini CLI and GitHub Copilot)

```bash
git clone https://github.com/Coder-mohammad/idea-scout-agent-skill.git ~/.agents/skills/idea-scout
```

**Any other agent:** clone it anywhere and say "Read SKILL.md in that folder and follow it."

Then start a new session. To update later, run `git pull` in that folder.

The search script has been tested on macOS, directly and inside Codex's sandbox. Other agents and systems should work but are untested, so please open an issue if something breaks.

### Extra step for Codex

Codex blocks internet access for commands by default, so searches fail until you allow it. Either approve the command when Codex asks, or edit `~/.codex/config.toml`:

```toml
# At the top of the file. The default, "cached", can miss recent projects.
web_search = "live"

# Applies to every command Codex runs in its workspace sandbox, not just this skill.
[sandbox_workspace_write]
network_access = true
```

Call the skill by name, because recent Codex versions show the model only skill names: `$idea-scout find me hackathon ideas for ...`

## Use

> Find me hackathon ideas. Tracks: health, climate. 24 hours, 3 people, we know React and Python. Event: https://...

> Does this already exist: an app that shows which hostel washing machine is free?

Tell it 2 or 3 things that annoyed you recently. That is the best input, because no other team has it.

You can also run the check yourself, from the skill's folder:

```bash
python3 scripts/scout.py check laundry "washing machine monitor" "vibration sensor laundry" "hostel laundry queue"
```

## Limits

- It can't prove an idea is new. It shows what it searched and the closest things it found.
- The built-in sources lean towards developers and app users.
- Sites limit automated searches. If Devpost refuses, the script stops asking for an hour and the agent uses web search instead. Setting `GITHUB_TOKEN` raises GitHub's limit (optional).
- Your search words go to public websites, so don't put secrets in them.

## License

[Apache 2.0](LICENSE)
