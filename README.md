# grill-with-whiteboard

A Claude Code skill that interviews you in rounds to sharpen a plan, process or design. While it asks, it draws a whiteboard (today vs. proposed, open questions) and keeps a context doc with a glossary, the decisions taken and the assumptions still open. It does not start the work until you confirm the shared understanding.

## Install

As a plugin, in Claude Code:

```
/plugin marketplace add marcosxavier88/grill-with-whiteboard
/plugin install grill-with-whiteboard@grill-with-whiteboard
```

Or copy `skills/grill-with-whiteboard/` into `~/.claude/skills/`.

## Use

Ask Claude to "grill", "stress-test" or "whiteboard" a plan, or call the skill by name.

The whiteboard and the doc use artifact/document tools when the session has them; otherwise the diagrams go inside the context doc.

## Credits

Adapted from the `grilling` and `domain-modeling` skills in [mattpocock/skills](https://github.com/mattpocock/skills) (MIT).

## License

[MIT](LICENSE)
