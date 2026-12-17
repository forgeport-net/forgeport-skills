# AGENTS.md

This repository contains one Agent Skill: `skills/forgeport-connect/`.

When the user asks to connect a Lineage 2 server to Forgeport, install the
Forgeport connector, set up `portal.properties` or `portal.toml`, or fix a
server that Forgeport shows as not connected:

1. Read `skills/forgeport-connect/SKILL.md` and follow it step by step.
2. Load the files under `skills/forgeport-connect/references/` when SKILL.md
   points to them (`l2j.md`, `l2off.md`, `verify.md`, `troubleshooting.md`).
3. Do the work in the user's **game server** folder, not in this repository.
   If the user opened this repository by mistake, ask for the path to their
   server source (L2J) or server machine folder (L2OFF).

The ground rules in SKILL.md always apply: branch or back up first, never ask
for or print database passwords or the server token, never commit the token,
never run SQL against a running game server, test on a copy first, and stop
and ask when the pack does not match the documentation.

Source of truth: https://docs.forgeport.net/docs
