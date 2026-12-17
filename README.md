# Forgeport skills

An [Agent Skill](https://agentskills.io) that lets your own AI coding assistant
connect your Lineage 2 server to [Forgeport](https://forgeport.net). Run the
assistant inside your server's source folder (L2J: aCis, Mobius or another
fork) or on your L2OFF/PTS machine and ask it to connect the server. It
identifies the pack, adds and wires the connector, sets up the configuration
from your Forgeport Admin, guides the build and start, and checks that the
server shows **Connected**. It asks you only for what it cannot find or must
not touch.

The skill follows the official documentation at
https://docs.forgeport.net/docs and the public examples at
https://github.com/forgeport-net/forgeport-examples.

## Before you start

- A Forgeport account with a portal, and access to its Admin.
- Your server:
  - **L2J:** the game-server source and a build that works, Java 17 or newer.
  - **L2OFF / PTS:** the server machine, Node 22 or newer for the connector,
    and an extender that can deliver items (the skill helps you check).
- An AI coding assistant that can read and edit files and run commands:
  Claude Code, OpenAI Codex CLI, Gemini CLI, Cursor, or any agent that reads
  Agent Skills or `AGENTS.md`.
- Ideally a **test copy** of your server. Do everything there first.

## Install

### Claude Code

As a plugin, from inside Claude Code:

```text
/plugin marketplace add forgeport-net/forgeport-skills
/plugin install forgeport-connect@forgeport
```

Or from a terminal:

```text
claude plugin marketplace add forgeport-net/forgeport-skills
claude plugin install forgeport-connect@forgeport
```

Or copy the skill folder by hand, for all projects or for one server folder:

```text
git clone https://github.com/forgeport-net/forgeport-skills
cp -r forgeport-skills/skills/forgeport-connect ~/.claude/skills/
# or, inside your server folder:
cp -r forgeport-skills/skills/forgeport-connect .claude/skills/
```

### OpenAI Codex CLI

Codex reads skills from `~/.agents/skills` (all projects) and from
`.agents/skills` in your project:

```text
git clone https://github.com/forgeport-net/forgeport-skills
mkdir -p ~/.agents/skills
cp -r forgeport-skills/skills/forgeport-connect ~/.agents/skills/
```

In Codex, `/skills` lists it, and typing `$forgeport-connect` calls it
directly.

### Gemini CLI

```text
gemini skills install https://github.com/forgeport-net/forgeport-skills.git --path skills/forgeport-connect --consent
```

Or copy `skills/forgeport-connect` into `~/.gemini/skills/` (all projects) or
`.gemini/skills/` in your server folder.

### Cursor and other assistants

Copy the `skills/forgeport-connect` folder into your assistant's skills
folder (see its documentation). If your assistant does not support skills,
clone this repository next to your server and tell it:

```text
Read forgeport-skills/skills/forgeport-connect/SKILL.md and follow it to connect my server to Forgeport.
```

## Start

Open your assistant in the server folder (or on the L2OFF machine) and say:

```text
Connect my server to Forgeport
```

Other phrases that trigger it: "install the Forgeport connector", "Forgeport
shows my server offline". In Claude Code you can also call it directly with
`/forgeport-connect:forgeport-connect` (plugin) or `/forgeport-connect`
(copied folder).

The assistant will ask you to do the Admin parts yourself: **Admin → Game
Servers → Add game server**, then download the connector files and the
configuration file it tells you where to save.

## Safety

The skill tells the assistant to:

- work on a git branch or a backup copy before changing anything;
- never ask for, print or store database passwords (on L2OFF you type them
  into `portal.toml` yourself);
- never print or commit the server token, and add the config file to
  `.gitignore`;
- never run SQL against your running game server (it prepares the SQL, you
  run it on a test copy first);
- ask before building, starting or stopping servers;
- stop and ask when your pack does not match what the docs describe, instead
  of guessing.

Still: review the changes it makes, keep `portal.properties` / `portal.toml`
private, and test on a copy before production. If a token leaks, regenerate
it in Admin (**Advanced → Danger zone → Regenerate token**).

## Docs

- Connect an L2J server: https://docs.forgeport.net/docs/l2j
- Install and integrate (L2J): https://docs.forgeport.net/docs/porting-guide
- Connect an L2OFF server: https://docs.forgeport.net/docs/l2off
- Complete examples: https://docs.forgeport.net/docs/examples
- Connector updates and checks: https://docs.forgeport.net/docs/versioning

If something is not covered, check the docs or contact Forgeport through
https://forgeport.net.

## License

MIT. See [LICENSE](LICENSE).
