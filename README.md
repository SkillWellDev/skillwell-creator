# Skillwell creator

A skill that takes an idea to a working agent skill or Claude Code plugin, and publishes it to
[Skillwell](https://skillwell.dev).

When you ask your agent to make a skill, a plugin, a slash command, a subagent or a hook, it:

1. Picks the smallest thing that works: a skill, or a plugin with commands, agents, hooks or an MCP server.
2. Asks only what it cannot work out from the conversation.
3. Writes the files from templates: `SKILL.md`, `plugin.json`, commands, agents, `hooks.json`, `.mcp.json`
   and `marketplace.json`.
4. Checks them (names, front matter, JSON, scripts, secrets, risky commands, `claude plugin validate`).
5. Tries them in Claude Code.
6. Publishes to Skillwell through its MCP server, or gives you the fields for the submit form. Nothing is
   published without your go-ahead, and every entry is reviewed before it is public.

## Install

Claude Code:

```bash
mkdir -p ~/.claude/skills/skillwell-creator && curl -fsSL https://raw.githubusercontent.com/SkillWellDev/skillwell-creator/main/skillwell-creator/SKILL.md -o ~/.claude/skills/skillwell-creator/SKILL.md
```

Start a new session, then ask for something like "make a skill that writes release notes", or type
`/skillwell-creator`.

Claude apps: zip the `skillwell-creator` folder and upload it under Settings, Capabilities, Skills.

## Publishing to Skillwell from your agent

Sign in at https://skillwell.dev, open Agent access, create a token, then:

```bash
claude mcp add --transport http skillwell https://skillwell.dev/mcp/ --header "Authorization: Bearer YOUR_TOKEN"
```

## License

MIT
