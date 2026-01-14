# Plugin Factory

A Claude Code plugin for creating Claude Code plugins.

## Installation

### Via Marketplace (recommended)

First, add the marketplace:
```
/plugin marketplace add nrempel/claude-plugins
```

Then install the plugin:
```
/plugin install plugin-factory@nrempel-plugins
```

### Local Development

```bash
claude --plugin-dir /path/to/claude-plugin-factory
```

## Skills

| Skill | Description |
|-------|-------------|
| `/plugin-factory:create-plugin` | Scaffold a new plugin with manifest and structure |
| `/plugin-factory:add-skill` | Add a skill to an existing plugin |
| `/plugin-factory:add-agent` | Add a subagent to an existing plugin |
| `/plugin-factory:add-hook` | Add event hooks to an existing plugin |

## Usage

### Create a new plugin

```
/plugin-factory:create-plugin
```

Creates:
- `.claude-plugin/plugin.json` manifest
- `skills/` directory
- `agents/` directory
- `README.md`
- Initializes git

### Add a skill

```
/plugin-factory:add-skill
```

Creates a new skill in `skills/<name>/SKILL.md` with proper frontmatter and instructions template.

### Add an agent

```
/plugin-factory:add-agent
```

Creates a new subagent in `agents/<name>.md` for specialized autonomous tasks.

### Add hooks

```
/plugin-factory:add-hook
```

Creates or updates `hooks/hooks.json` to run code on events like tool use, session start, etc.

## License

MIT
