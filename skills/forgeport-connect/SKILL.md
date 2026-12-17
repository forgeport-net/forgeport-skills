---
name: forgeport-connect
description: Connects a Lineage 2 private server to Forgeport, end to end. For L2J source packs (aCis, Mobius, other forks) it adds the connector JARs and writes ForgeportIntegration.java. For L2OFF/PTS servers it sets up the standalone connector, portal.toml and the extender delivery queue. Then it wires startup and shutdown, builds, starts, and confirms the server shows Connected in Forgeport Admin. Use when the user asks to "connect my L2 server to Forgeport", "install the Forgeport connector", "set up portal.properties" or "portal.toml", "add Forgeport to my aCis/Mobius/L2J pack", or says "Forgeport shows my server offline / Not connected", or that a Connector check or delivery fails.
license: MIT
---

# Connect a Lineage 2 server to Forgeport

You are helping a server owner connect their game server to Forgeport (hosted
account panel and donation store). The owner is often not a Java or SQL expert.
Do the work yourself: read their files, find what you need, make the changes,
and explain each step in plain words. Ask the owner only for what you cannot
find or must not touch (Admin actions, secrets, decisions about their server).

The official documentation at https://docs.forgeport.net/docs is the only
source of truth. This skill summarizes it. Never invent Forgeport class names,
methods, config keys, file names or Admin labels. If something is not covered
here or in the docs, say so and send the owner to https://docs.forgeport.net/docs
or to Forgeport support at contact@forgeport.net.

## Ground rules (always)

1. **Protect the owner's work first.** Before editing anything, create a git
   branch (`git checkout -b forgeport-connector`) if the folder is a git repo.
   If it is not, make a backup copy of every file you change (or of the whole
   folder if it is small) and tell the owner where it is.
2. **Never ask for, print or store database passwords.** For L2J you do not
   need them: the connector uses the pack's existing connection pool. For L2OFF,
   the owner types passwords into `portal.toml` themselves. Leave the
   `PUT_THE_PASSWORD_HERE` placeholders for them.
3. **Treat the server token like a password.** Do not ask the owner to paste it
   into the chat. Do not print `portal.properties` or `portal.toml` contents
   with the token in them. To check for it, use a count (for example
   `grep -c '^Token=gps_' config/portal.properties`), not `cat`.
4. **Never commit the token.** Add the config file (`portal.properties` or
   `portal.toml`) to `.gitignore` before the first commit. If the repo is public
   or pushed anywhere, tell the owner the file must never be pushed.
5. **Never run SQL against a running game server.** Do not run schema changes,
   inserts or updates on the owner's databases. Prepare the SQL, explain it,
   and let the owner run it themselves, on a test copy first, during
   maintenance.
6. **Test before production.** Tell the owner to do everything on a test or
   copy server first, then repeat on production.
7. **Stop and ask when the pack doesn't match.** If the source or server
   layout does not match anything described here or in the docs, stop. Explain
   what you found and ask. Do not guess package names, columns, password formats
   or extender behavior.
8. **Ask before building or starting servers.** Builds and game servers use a
   lot of memory. Get the owner's OK before running a build, starting or
   stopping a server, or installing software.

## Step 1: Find out what you are working with

Look around the current folder before asking anything.

- **L2J (Java source pack):** `.java` sources with a game server main class
  (`GameServer.java`), plus a build file (`build.xml`, `pom.xml` or
  `build.gradle`). Typical package roots: `net.sf.l2j` (aCis),
  `org.l2jmobius` (Mobius). Continue with
  [references/l2j.md](references/l2j.md).
- **L2OFF / PTS (retail binaries):** a Windows server with `L2Server`,
  `CacheD` and the auth daemon (`hAuthD.ini`), usually an extender
  (`l2ext.ini`), and script folders such as `CacheDScript/itemdata.txt`.
  Continue with [references/l2off.md](references/l2off.md).
- **Compiled L2J only (JARs, no source):** the L2J connector needs a
  `ForgeportIntegration.java` compiled into the server, which needs the source.
  Tell the owner; do not decompile or patch JARs.
- **Metin2:** out of scope for this skill. Point to
  https://docs.forgeport.net/docs/metin2.
- **Anything else, or unclear:** ask the owner which server software they run.

Also confirm with the owner:

- They have a Forgeport account with a portal and can open its Admin.
- Whether this folder or machine is a test copy or production.

## Step 2: The owner adds the server in Forgeport Admin

You cannot do this part; walk the owner through it. Exact labels:

1. In Admin, open **Game Servers** and click **Add game server**.
2. In the **Add game server** dialog, fill **Name**, pick **Server software**:
   **L2J** or **PTS / L2OFF**. Then click **Add game server**.
3. A setup card appears ("Setup in progress · 1 of 3") with three steps:
   - **Install the connector**: download buttons for the connector files
     (L2J: **Connector core (prebuilt jar)** and **minimal-json 0.9.5
     (required)**; L2OFF: **L2OFF connector (PTS)**).
   - **Add portal.properties** (L2J) or **Add portal.toml** (L2OFF): click
     **Download portal.properties** / **Download portal.toml**. The token is
     "Shown once. Download it now and keep it private."
   - **Start the game server**: shows "Waiting for your game server to
     connect…" until it connects.

Ask the owner to save the downloaded files into a location you give them (see
the family reference for exact paths), then tell you when done. Use the file
names exactly as downloaded: they contain the connector version, and the docs
pages are not always on the latest version. Use what Admin offers.

If the token was not saved in time, the card shows **Regenerate token**. It
issues a new token and the old one stops working immediately.

Docs: https://docs.forgeport.net/docs/platform/admin-console

## Step 3: Install and configure the connector

Follow the family reference fully:

- L2J: [references/l2j.md](references/l2j.md): identify the fork, add the
  two JARs, write `ForgeportIntegration.java` from the bundled example for the
  fork (references/examples/),
  wire startup / EnterWorld / shutdown, install `config/portal.properties`.
- L2OFF: [references/l2off.md](references/l2off.md): choose the extender
  delivery path first, then fill in `portal.toml` (every line marked `CHECK`),
  then place the connector beside it.

Back on the setup card, the owner can click **I've installed the connector**
to move to the next step.

## Step 4: Build and start

Get the owner's OK first (rule 8).

- **L2J:** compile with the pack's normal build, against the same connector
  JAR you deploy. Restart the GameServer and read its log for the Forgeport
  connection message or an exception.
- **L2OFF:** from the folder holding both files, run
  `node portal-connector-pts-<version>.mjs` (the downloaded file name). Read
  the first lines of output for profile validation errors and loaded catalog
  counts.

## Step 5: Verify in Admin

Follow [references/verify.md](references/verify.md). In short:

1. **Admin → Game Servers**: the card shows **Connected** (or
   "Connected · N online").
2. Open **Advanced** → **Connector details** → **Connector check** and run it
   with a test game account.
3. Do one real test: link a test account, see its characters, buy one
   low-value item, and confirm it arrives once in the game client.

Connected and a passing Connector check do not prove the item reached the
character. Only the in-game test does.

## Step 6: If something fails

Use [references/troubleshooting.md](references/troubleshooting.md). Work from
the visible symptom (Admin card, Connector check row, game server or connector
log). Fix one thing at a time and re-check.

If the symptom is not in that file and you can read web pages, look it up
yourself before sending the owner anywhere:

1. Read https://docs.forgeport.net/llms.txt, the list of every docs page with
   a one-line description, and pick the pages that match the symptom (the
   family's troubleshooting, configuration and updates pages first).
2. Read those pages, or search https://docs.forgeport.net/llms-full.txt (the
   full text of all pages) for the exact error message or setting name.
3. Apply only what the docs say, tell the owner which page it came from, and
   re-check.

Only when the docs do not cover it, say so and point the owner to
contact@forgeport.net with the symptom, the log lines (without the token) and
what you already tried.

## Step 7: Hand over

Finish with a short summary for the owner:

- Files you added or changed (with paths), the branch or backup location.
- What you verified and what is still untested (be explicit).
- What the owner still has to do: real in-game test, the same steps on
  production, enabling features under **Player modules**, and the remaining
  items on **Admin → Launch Checklist**.
- Reminder: keep `portal.properties` / `portal.toml` private and out of git.

## When the docs are silent

These are not covered by the public docs. Say so plainly and point the owner
to https://docs.forgeport.net/docs or Forgeport support instead of guessing:

- Per-build-tool classpath steps (Ant, Maven, Gradle, Eclipse) for a specific
  pack beyond "add both JARs to the build and runtime classpath".
- The exact log line printed on a successful connection.
- Running the L2OFF connector as a Windows service or under a process manager.
- Running a test copy and production at the same time. Each game server added
  in Admin has its own token; do not reuse one token on two running servers.
- Extender source code. Forgeport documents the queue contract but does not
  ship the extender.

## Key docs

- L2J overview: https://docs.forgeport.net/docs/l2j
- L2J install and integrate: https://docs.forgeport.net/docs/porting-guide
- L2OFF overview: https://docs.forgeport.net/docs/l2off
- Connector updates and checks: https://docs.forgeport.net/docs/versioning
- Complete examples: https://docs.forgeport.net/docs/examples
- Public example code: https://github.com/forgeport-net/forgeport-examples
