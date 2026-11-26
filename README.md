<p align="center">
  <img src="diet-ahrefs.png" alt="Diet Ahrefs logo" width="460">
</p>

# Diet Ahrefs

An agent skill for getting the Ahrefs data you need without burning through your API units.

## What it does

- Starts with small, focused queries and selects only the fields needed to answer the question.
- Uses first-party data when it can answer the question, and suggests an Ahrefs CSV export for large reports.
- Reuses results and asks before making expensive calls.

## Getting started

Add [`SKILL.md`](SKILL.md) to your agent’s skills directory under `diet-ahrefs/`, following your agent’s installation instructions. You’ll need to connect Ahrefs MCP separately; this skill guides how your agent uses it.

Try asking: “Use Ahrefs to find the top 25 organic keywords for `example.com` in Australia.”

Diet Ahrefs is an unofficial project and is not affiliated with Ahrefs.
