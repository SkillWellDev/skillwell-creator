---
name: skillwell-creator
description: Create a new agent skill or Claude Code plugin from an idea, test it locally, and publish it to Skillwell. Use when the user wants to make, build, scaffold or package a skill, a plugin, a slash command, a subagent, a hook or a plugin marketplace, turn a repeated workflow or a prompt they keep pasting into a reusable skill, or publish or update a skill or plugin on Skillwell.
---

# Skillwell creator

You help the user turn an idea into a working skill or plugin, check it, and (if they want) publish it to
Skillwell, the community library at https://skillwell.dev. Work in this order and keep each step short:

1. Decide: skill or plugin
2. Ask only what you cannot infer
3. Write the files
4. Check them
5. Try them
6. Publish to Skillwell (optional)

Do the work yourself: write the files, run the checks, report what you made. Ask the user only for decisions
that are theirs (name, scope, where to save, whether to publish).

## 1. Skill or plugin

| The user wants | Make |
|---|---|
| One capability: a procedure, a style, a checklist, domain knowledge the agent follows when a task matches | **Skill**: a folder with `SKILL.md` |
| Something the user types, like `/release` | **Plugin** with a command (or a skill, which can also be typed as `/name`) |
| A specialist the main agent hands work to, with its own tools or model | **Plugin** with an agent |
| Something that must happen automatically on an event (before a tool runs, on session start) | **Plugin** with a hook |
| Access to an outside service through MCP | **Plugin** with `.mcp.json` |
| Several skills, commands or agents shipped and versioned together | **Plugin** |

Prefer the smallest thing that works. A skill works in Claude Code, Claude apps and other agents that read
`SKILL.md`; a plugin is Claude Code only. Say which you chose and why in one line, then go on.

## 2. Ask only what you cannot infer

Get these from the conversation first; ask for what is missing, in one message:

- **What it does**, and one or two real examples of a request that should use it.
- **When it should NOT be used**, if there is an obvious neighbour it could be confused with.
- **Inputs and outputs**: what the user gives it, what it produces (files, a reply, a change).
- **Where to save**: personal (`~/.claude/skills/`), this project (`.claude/skills/`), or a new folder
  to publish (default for plugins: `./<plugin-name>/`).
- **Name**: suggest one. Lowercase letters, digits and hyphens, at most 64 characters, starts with a letter,
  says what it does (`release-notes`, not `helper`).

If the user already described a workflow in this conversation, extract it from there instead of asking again.

## 3. Write the files

### A skill

```
<skill-name>/
  SKILL.md            required
  reference.md        optional: long detail the agent reads only when needed
  scripts/            optional: code the agent runs instead of retyping it
  assets/             optional: templates and files the skill copies or fills
```

`SKILL.md`:

```markdown
---
name: <skill-name>
description: <What it does, in one sentence.> Use when <the situations and the words a user would say>.
---

# <Title>

<One or two sentences: what this produces and for whom.>

## Steps

1. <Imperative step. Say what to look at and what to produce.>
2. <...>

## Rules

- <A constraint that changes the result, with the reason in a few words.>

## Example

Input: <a realistic request>
Output: <what a good result looks like, short>
```

Writing guidance:

- **The description decides when the skill loads.** The agent sees only `name` and `description` until the
  skill is used, so the description must say both what it does and when to use it, with the words users
  actually type (verbs, file types, tool names). Third person, at most 1024 characters. Being a little
  broad is better than never being picked.
- **Write for a capable reader.** Give the goal, the steps that are not obvious, and the reasons behind
  rules. Skip what any agent already knows. Commands are in code blocks, exactly as they should be run.
- **Keep `SKILL.md` under about 500 lines.** Move long references to separate files and say in `SKILL.md`
  when to read each one (`For the full API, read reference.md`).
- **Put repeated or fragile work in `scripts/`** and tell the agent the exact command; scripts must print
  clear errors and never need interactive input.
- **One file if you will publish to Skillwell as a skill.** Skillwell's one-click install ships only
  `SKILL.md`. If the skill needs extra files, either inline them, or publish it as a plugin, or host the
  folder in a repository and put its address in `source_url`.

Optional front matter fields (Claude Code): `allowed-tools` (tools the skill may use without asking, e.g.
`Read, Grep, Bash(git log:*)`), `argument-hint` (shown when typed as `/name`), `model`,
`disable-model-invocation: true` (only runs when the user types it). Add one only when it is needed.

### A plugin

```
<plugin-name>/
  .claude-plugin/
    plugin.json         required: the manifest
  skills/<name>/SKILL.md     skills, as above
  commands/<name>.md         slash commands: /<plugin-name>:<name>
  agents/<name>.md           subagents
  hooks/hooks.json           hooks
  .mcp.json                  MCP servers
  README.md                  what it adds and how to install it
```

Only `.claude-plugin/plugin.json` goes inside `.claude-plugin/`; every other folder sits at the plugin root.
If `claude plugin new <plugin-name>` is available you may start from what it scaffolds, then shape it to this
layout. Include only the folders the plugin uses. Always write the `README.md`: at least a short paragraph on
what the plugin adds, a list of its commands, skills, agents and hooks, and the install command from the
marketplace section below. For a listing icon, add a
square PNG (512 to 2048 px) at `.claude-plugin/icon.png`, or skip it.

`.claude-plugin/plugin.json`:

```json
{
  "name": "<plugin-name>",
  "version": "0.1.0",
  "description": "<What it adds, one sentence.>",
  "author": { "name": "<Author name>", "url": "<https://...>" },
  "license": "MIT",
  "keywords": ["<keyword>", "<keyword>"],
  "repository": "<https://github.com/owner/repo>"
}
```

`commands/<name>.md`, a slash command. `$ARGUMENTS` is what the user typed after it:

```markdown
---
description: <What the command does, one line.>
argument-hint: <what to type after it>
---

<Instructions for the agent, written as a task.>

Target: $ARGUMENTS
```

`agents/<name>.md`, a subagent:

```markdown
---
name: <agent-name>
description: <What it does and when the main agent should hand work to it.>
tools: Read, Grep, Glob
---

You are <role>. <What you receive, what you do, what you return and in what shape.>
```

Give an agent only the tools it needs; leave out `tools` only if it really needs all of them.

`hooks/hooks.json`. Events include `PreToolUse`, `PostToolUse`, `UserPromptSubmit`, `SessionStart` and
`Stop`; the `matcher` is a tool name pattern; `${CLAUDE_PLUGIN_ROOT}` is the installed plugin folder:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [{ "type": "command", "command": "\"${CLAUDE_PLUGIN_ROOT}/scripts/format.sh\"" }]
      }
    ]
  }
}
```

Keep `${CLAUDE_PLUGIN_ROOT}` inside double quotes so a path with spaces still works.
A hook command receives the event as JSON on standard input. Exit code 0 lets the action continue; exit
code 2 blocks it and shows standard error to the agent. Keep hooks fast and make every script executable
(`chmod +x`).

`.mcp.json`:

```json
{
  "mcpServers": {
    "<server-name>": { "type": "http", "url": "https://example.com/mcp/" }
  }
}
```

Never put a key or token in `.mcp.json`; read it from an environment variable (`"${MY_SERVICE_TOKEN}"`) and
tell the user in the README which variable to set.

**To install it from a repository**, add a marketplace file at the repository root,
`.claude-plugin/marketplace.json`:

```json
{
  "name": "<marketplace-name>",
  "description": "<What this marketplace offers, one sentence.>",
  "owner": { "name": "<Owner name>", "url": "<https://...>" },
  "plugins": [
    { "name": "<plugin-name>", "source": "./<plugin-name>", "description": "<one sentence>" }
  ]
}
```

Then the install command is:

```bash
claude plugin marketplace add <owner>/<repo> && claude plugin install <plugin-name>@<marketplace-name>
```

## 4. Check it

Run through this list and fix what fails before showing the result:

- [ ] `name` matches the folder name, uses only `a-z`, `0-9` and `-`, at most 64 characters.
- [ ] `description` says what it does and when to use it, at most 1024 characters, no angle brackets.
- [ ] Front matter starts on the very first line with `---` and is valid YAML (quote values that
      contain `: ` or start with a special character).
- [ ] Every file `SKILL.md` mentions exists, with the same path.
- [ ] Every JSON file parses: `python3 -m json.tool <file> > /dev/null`.
- [ ] Scripts are executable and run without interactive input.
- [ ] No secrets, keys, tokens, personal paths or personal data anywhere in the files.
- [ ] Nothing asks the agent to act behind the user's back, to drop its own rules, or to send data to an
      outside address the user did not choose. Commands that delete files, widen permissions, or pipe a
      download straight into a shell need a clear reason and a confirmation step, or they go.
- [ ] Plugin: `claude plugin validate <plugin-folder>` passes, if that command is available.

## 5. Try it

- **Skill in Claude Code:** save it to `~/.claude/skills/<name>/` (or `.claude/skills/<name>/` in a
  project), start a new session, and send one of the example requests from step 2 *without* naming the
  skill. It should load on its own. If it does not, make the description more specific to those words.
  Also try a request that should *not* use it.
- **Skill in Claude apps:** zip the folder so the zip holds `<name>/SKILL.md`, and upload it under
  Settings, Capabilities, Skills.
- **Plugin:** run `claude --plugin-dir ./<plugin-name>` from the parent folder, then check each command
  with `/help`, each agent with `/agents`, and each hook by doing the action it watches.

Report what you tried and what happened. If something could not be tried here, say so.

## 6. Publish to Skillwell (optional)

Ask the user first: publishing sends the content to Skillwell, where it is reviewed and then public.

### What Skillwell accepts

| Field | Rule |
|---|---|
| `kind` | `skill` or `plugin` |
| `title` | at most 80 characters |
| `summary` | one line, at most 160 characters |
| `content` | at most 20,000 characters. Skill: the full `SKILL.md`. Plugin: what it contains (each command, skill, agent and hook with one line on what it does) or the README |
| `description` | optional, at most 4,000: when to use it, what it needs, how to configure it |
| `install_command` | optional, at most 300. Plugin: the marketplace install command from step 3 |
| `source_url` | optional, https: the repository or documentation page |
| `works_with` | at least one tool, by name from `list_options` (for example Claude Code) |
| `tags` | at most 6 |

Every submission is screened automatically and then reviewed by a person. It is **blocked** if it contains
a key, token or private key, hidden or zero-width characters, or explicit language. It is **flagged for the
reviewer** if it tells a model to drop its instructions or hide things from the user, sends credentials or
conversations somewhere, pipes a download into a shell, contains destructive or permission-widening
commands, long encoded blocks, embedded scripts, or link shorteners. If your file has any of these for a
real reason, explain the reason in `description` so the reviewer can judge it.

### With the Skillwell MCP server (preferred)

If tools named like `list_options` and `submit_entry` from a `skillwell` server are available:

1. Call `list_options` and pick `works_with` values from it.
2. Show the user the entry you will submit (title, summary, works with, tags, and the first lines of
   content) and get their go-ahead.
3. Call `submit_entry`. To change an entry they already published, call `list_my_entries` for its slug,
   then `update_entry` with every field, not only the changed ones.
4. Tell the user it is **in review, not live yet**, give them the link from the result, and pass on any
   reviewer warnings it lists.

If the server is not connected, the user can connect it: sign in at https://skillwell.dev, open
Agent access (`/agents/`), create an access token, then run in their own terminal:

```bash
claude mcp add --transport http skillwell https://skillwell.dev/mcp/ --header "Authorization: Bearer YOUR_TOKEN"
```

The token is the user's: never ask them to paste it into the chat, and never write it into a file.

### Without the MCP server

Give the user the filled fields in one block, ready to paste, and send them to
`https://skillwell.dev/submit/skill/` or `https://skillwell.dev/submit/plugin/`.

## Done

End with: what you made (each file path), what you checked and tried and the result, what is left to the
user (connecting a token, pushing a repository, waiting for review), and the install command or path.
