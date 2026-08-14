# A three-layer persistent memory skill for DeepSeek Harness: your agent stops forgetting between sessions

Author: [@yunyu422](https://github.com/yunyu422) · Project: `memory-system` · [Repository](https://github.com/yunyu422/memory-system)

If you have used WorkBuddy, you probably remember its persistent memory file system: three layers of memory, each with a different job — a permanent user profile, per-project workspace memory, and an auto-learned cloud profile. The biggest pain point for any agent is that *every session starts from zero*: decisions from last week, the user's preferences, and the project's conventions all evaporate.

I've been using **DeepSeek Harness (DSH)**, an open-source agent host framework, and found that its Skill mechanism is a perfect fit for replicating this memory system — **with zero framework changes**. It's just a standard `SKILL.md` skill bundle.

## The three layers

| Layer | File | Lifetime | Purpose |
|---|---|---|---|
| L1 User profile | `~/.dsh/memory/USER.md` | Permanent | Work / school / major / goals / active projects / key decisions / communication preferences |
| L2 Workspace memory | `<project>/.memory/logs/YYYY-MM-DD.md` + `<project>/.memory/MEMORY.md` | Project lifetime | Daily logs (what was done / conclusions) + long-term project conventions |
| L3 Learned profile | `~/.dsh/memory/PREFERENCES.md` | Auto-accumulating, decays | Long-term preferences auto-learned from interactions, with evidence and confidence |

## How it works

The skill defines complete session-start and task-end routines:

- **Session start**: the agent reads all three layers → applies the user's communication preferences, the project's command conventions and architecture decisions, and yesterday's open questions.
- **During work**: it captures durable facts and project decisions stated by the user, but avoids churning the disk mid-turn.
- **Task end**: writes today's log (what was done / conclusions / open questions / next steps), merges cross-session project conventions into `MEMORY.md`, and promotes observed preferences into the profile using the evidence rule.

## Design details worth mentioning

1. **Write triggers, not write-every-turn.** L1 is only written when the user explicitly states a durable personal fact; L3 uses the "explicitly stated **or** observed ≥2 times" evidence rule — so a one-off "let's use X this time" never gets misrecorded as a long-term preference.
2. **Confidence mechanism.** Profile entries carry `high/medium` confidence plus evidence. When the user reverses a preference, it is not silently deleted — the reversal date and reason are annotated, preserving history.
3. **Privacy & security built in.** No credentials/keys ever go into any memory file; L1 is user-owned and agent-managed, never rewritten wholesale; "forget X" removes a specific entry precisely.
4. **Cloud sync is optional.** A pure local skill can't run a real cloud backend, but pointing `~/.dsh/memory/` at a private Git repo or a synced folder (OneDrive/Dropbox) gives you a cross-machine "cloud profile".
5. **Zero dependencies, pure Markdown.** The memory files are plain Markdown — readable by any toolchain (Claude Code / Codex / Cursor) if you ever switch.

## Install

```powershell
Copy-Item -Recurse .\skill\memory-system "$env:USERPROFILE\.dsh\skills\memory-system"
```

DSH hot-refreshes the skill catalog on every step — no restart needed. After install, just say "remember \<fact\>", "/memory-system", or "what did we do today".

## Usage examples

- "Remember: write code comments in Chinese from now on" → writes to L1/L3
- "What did we do today" → reads today's log and summarizes
- "Project conventions" → reads MEMORY.md
- "Forget X" → precise removal
- "Memory status" → lists the state of all three layers

## Feedback

Repo: [https://github.com/yunyu422/memory-system](https://github.com/yunyu422/memory-system). Issues and PRs welcome — e.g. adapting to more agent hosts, a real cloud-sync backend (via DSH's plugin mechanism), or encrypted memory files.

---

*This is an independent open-source project, not affiliated with DeepSeek.*
