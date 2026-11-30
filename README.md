<p align="center">
  <img src="diet-ahrefs.png" alt="Diet Ahrefs logo" width="460">
</p>

# Diet Ahrefs

An agent skill for getting the Ahrefs data you need without burning through your API units.

*Same great data. Fewer units.*

## What it does

- Starts with 25–50 rows and only the fields needed. Skips date comparisons unless you ask about change over time.
- Uses first-party data when it can answer the question, and reuses results instead of pulling them again.
- Asks before calls likely to cost more than 2,000 units. For very large table pulls, it offers an Ahrefs CSV export once and moves on if you decline.

## Getting started

Connect [Ahrefs MCP](https://docs.ahrefs.com/en/mcp/docs/introduction) separately; this skill guides how your agent uses it.

- **Claude Code:** Put [`SKILL.md`](SKILL.md) at `~/.claude/skills/diet-ahrefs/SKILL.md` (or `.claude/skills/diet-ahrefs/SKILL.md` in a project).
- **Claude.ai:** Put [`SKILL.md`](SKILL.md) inside a `diet-ahrefs` folder, zip the folder itself, and upload it as a skill.
- **Other agents:** Follow your agent’s installation instructions, keeping `SKILL.md` inside a folder named `diet-ahrefs`.

Try asking: “Use Ahrefs to find the top 25 organic keywords for `example.com` in Australia.”

## Tuning

Lower the 2,000-unit threshold in `SKILL.md` if you have a smaller monthly allowance. The cost table reflects observed calls in October–November 2026, not guaranteed prices. Check [Ahrefs’ official cost rules](https://docs.ahrefs.com/en/api/docs/limits-consumption) for current details.

## License

[MIT](LICENSE) · [Changelog](CHANGELOG.md)

Diet Ahrefs is an unofficial project and is not affiliated with Ahrefs.
