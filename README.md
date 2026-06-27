# system-upgrade

A portable agent skill that runs high-leverage **system-upgrade meta-prompts** on your
own setup — the agent harness that produces all your output, your security posture, your
strategic focus, and the durability of all three. Most prompts improve one task. These
improve the thing that produces every future task, so they pay off repeatedly and reward
the strongest model you have.

Works on any capable agent that reads skills — Claude Code, Codex, and others — and shines
with maximum reasoning effort.

## What's inside

Seventeen prompts across six areas:

- **Harness optimization** — goal orientation, Bitter-Lesson trimming, self-model audit,
  memory that compounds, defining "better", the autonomy ladder.
- **Security** — prompt-injection posture, deployed-infrastructure attack surface.
- **Life & work** — focus (Ikigai), where you're most wrong, what 10×s vs. dies, decisions
  into policy, the one binding constraint, the bus-factor audit.
- **Development** — the autonomous maintenance loop (with an honest fit check).
- **Public presence** — consolidating scattered work into one durable home.
- **Cross-config consistency** — reconcile the configs across the agents you actually run.

The value isn't just the prompts — it's the **running layer** most prompt lists skip: when
to run each (by trigger, not calendar), how to run them without doing harm (apply changes,
gate the irreversible ones, gather full context before strategic conclusions), how to keep
it portable across agents, and a bias toward *cutting* scaffolding rather than adding it.

## Install

Drop the `system-upgrade/` folder into your agent's skills directory:

- **Claude Code**: `~/.claude/skills/` (or a project `.claude/skills/`).
- **Other agents**: their skills/instructions directory. The skill reads `SKILL.md` plus
  `references/prompts.md`.

Then ask your agent to "run the system upgrade", or point it at one area ("audit my
harness", "do a security pass", "help me find my focus").

## Credit

Adapted from Daniel Miessler's essay
[*Prompts to Run When Fable Comes Back*](https://danielmiessler.com/blog/prompts-to-run-when-fable-comes-back).
The five prompt categories and the original 16 prompts are his. This skill contributes its
own phrasing, a seventeenth prompt (cross-config consistency), and the running layer —
cadence, safety rails, portability, and per-prompt notes — distilled from running the full
set in practice.

## License

MIT — see [LICENSE](LICENSE).
