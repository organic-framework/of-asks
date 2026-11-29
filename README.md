# `of-asks`

Standalone Bench package for [Organic Framework](https://github.com/organic-framework/organic-framework) v2: how an agent asks its owner a question or files an owner-hands task, with customizable Lua state machines, 12+ tuning settings, canonical event records, and operational skills.

## Installation via `Benchfile`

```lua
package "of-asks" {
  git = "https://github.com/organic-framework/of-asks.git",
  tag = "v2.0.0",
}
```

Then lock and verify digests:

```bash
of-rs bench install --project /path/to/org
of-rs bench check   --project /path/to/org
```

## Exports

- **Roles**: `asker`, `decider`
- **Settings**: `route`, `held_tags`, `held_answer_in`, `list_order`, `urgent_within`, `escalate_after`, `remind_question_after`, `remind_question_every`, `remind_task_every`, `stale_after`, `dead_end_after`, `group_similar`, `check_time_estimates`, `card_reader`, `spot_questions`, `spot_gate`, `spot_model`, `language`
- **Generators**: `question` (`app/objects/question.lua`, `app/objects/task.lua`)
- **Modules**: `decide`, `write-card`, `file`, `amend`, `deliver`, `remind`, `escalate`, `answer`, `take-answer`, `spot-question`, `blocked` (extendable: `file`, `deliver`, `answer`, `spot-question`)
- **Records & Views**: `records/events.lua`, `records/views/asks.lua`
- **Skills**: `skills/decide-to-ask/SKILL.md`, `skills/write-card/SKILL.md`, `skills/take-answer/SKILL.md`

## Tests

```bash
OF_HOME=/path/to/organic-framework sh tests/run.sh
```

## License

Apache-2.0 — see [LICENSE](LICENSE).
