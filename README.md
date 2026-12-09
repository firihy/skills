# skills

Agent skills by [@firihy](https://github.com/firihy), for Claude Code, Codex and other agents that
read `SKILL.md`.

## Install

```sh
npx skills add firihy/skills --skill echo-back -g -a claude-code -a codex
```

Drop `-g` to install into the current project instead of globally. Drop the `-a` flags to choose
agents interactively.

## Skills

### echo-back

Restates your request in its own words and waits for you to confirm before doing anything. Use it
before a big or ambiguous task, so a misunderstanding costs one message instead of a wrong result.

**Manual only.** The agent never starts it on its own. Type `/echo-back` (Claude Code) or
`$echo-back` (Codex), with or without a request after it. With nothing after it, it recaps the last
real request in the conversation.

The recap has up to three parts:

- **Understood:** the goal, plus the details and limits you gave, in your words
- **Assumed:** anything the agent inferred (left out if empty)
- **Unclear:** numbered questions, each with a recommended answer (left out if empty)

#### Confirming is not the same as authorizing

A recap being right doesn't mean you want the work done now. So echo-back separates the two:

| You reply | What happens |
|---|---|
| `yes`, `ok`, `correct` | Recap confirmed. The agent says so and asks whether to go ahead. It does nothing yet. |
| `yes, go ahead`, `correct, do it` | Recap confirmed and work authorized. The agent starts. |
| `accept the recommendations` | Those open questions are settled. Still not a go-ahead. |
| `no, X should be Y` | The agent updates the recap (just the changed part if small) and waits again. |

#### Lists ending in "etc."

When you write something like "check typing, linting, etc.", echo-back treats your items as examples
of a wider category. It keeps your items under **Understood** and lists everything it would add under
**Assumed**, so you can trim the scope before any work starts. For broad categories this list can be
long; that's deliberate.

## License

[MIT](LICENSE)
