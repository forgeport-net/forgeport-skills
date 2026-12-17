# L2J: add the connector to a Java source pack

Docs this file is based on:

- https://docs.forgeport.net/docs/l2j
- https://docs.forgeport.net/docs/porting-guide
- https://docs.forgeport.net/docs/l2j/configuration
- https://docs.forgeport.net/docs/l2j/features
- https://docs.forgeport.net/docs/l2j/items
- https://docs.forgeport.net/docs/examples
- https://docs.forgeport.net/docs/architecture

## What the integration is

You add two JARs and write one pack-specific class, `ForgeportIntegration.java`.
The connector core handles the connection, protocol, catalog search, delivery
journal, retries and response formatting. Your class supplies only what is
specific to the pack: database access, password verification, character
queries, live player lookups, and the pack calls that change the game.

The core does no reflection, scanning or autodetection. Your class imports the
public connector API (`net.forgeport.connector.*`) and the exact game-server
classes it uses. A wrong import fails the build. That is intended.

## Prerequisites (check them)

- Java 17 or newer for build and runtime (`java -version`).
- The game-server source and a working build. Ask the owner whether the
  current source builds and runs before you change anything.
- A database user that can create and update Forgeport's journal table
  `portal_command`: `CREATE`, `SELECT`, `INSERT`, `UPDATE` (and `ALTER` only
  when upgrading a journal made by an older core). The pack's own DB user
  usually has this. Do not ask for its password; if unsure, tell the owner
  which rights are needed.
- Outbound WSS access from the game server host to `wss.forgeport.net:443`.

## 1. Identify the fork

Do not decide from the chronicle name alone. Check the source.

| Signal | aCis (example: aCis 409, Interlude) | Mobius (example: CT_2.6, High Five) |
| --- | --- | --- |
| Package root | `net.sf.l2j` | `org.l2jmobius` |
| Source folder | `aCis_gameserver/java/...` | `java/org/l2jmobius/...` |
| Connection pool | `net.sf.l2j.commons.pool.ConnectionPool` | `org.l2jmobius.commons.database.DatabaseFactory` |
| Password format | BCrypt (`net.sf.l2j.commons.crypt.BCrypt`) | SHA-1 digest, Base64 encoded |
| Character id column | `characters.obj_Id` | `characters.charId` |
| Player name table | `PlayerInfoTable` | `CharInfoTable` |

Useful searches (adapt to the OS):

```text
grep -rl "package net.sf.l2j" --include=*.java . | head
grep -rl "package org.l2jmobius" --include=*.java . | head
grep -rn "class GameServer" --include=*.java .
grep -rn "class EnterWorld" --include=*.java .
grep -rn "class Shutdown" --include=*.java .
```

Then confirm the password format in the **login server's** real verification
code (search for where the login server checks a password). Confirm the
character id column in the pack's SQL schema files (for example the
`characters` table in the `sql/` folder).

**Decide:**

- Matches aCis signals → start from the aCis example.
- Matches Mobius signals → start from the Mobius example.
- A different L2J fork → start from the small template in the porting guide
  and borrow only verified parts of the examples (see section 4).
- Not L2J at all, or the signals are mixed → stop and ask (ground rule 7).

## 2. Add the two JARs

The owner downloads from **Admin → Game Servers** (setup step **Install the
connector**):

- `portal-connector-core-<version>.jar` (button **Connector core (prebuilt jar)**)
- `minimal-json-0.9.5.jar` (button **minimal-json 0.9.5 (required)**)

Put both in the pack's library folder (the docs show `lib/` next to `config/`)
and add both to the **build and runtime classpath**. Keep exactly one
connector-core version on the classpath.

How to add them depends on the pack's build. The docs do not cover each build
tool. Look at how the pack already references its other third-party JARs (in
`build.xml`, `pom.xml`, `build.gradle`, an Eclipse `.classpath`, and the start
scripts that launch the GameServer). Add the two JARs the same way. Show the
owner the diff.

## 3. Write ForgeportIntegration.java from an example

Complete examples for connector core 2.5.0 are bundled with this skill, so you
do not need network access. Read the one that matches the fork in full before
writing anything:

- aCis 409 (Interlude): [examples/acis-409.md](examples/acis-409.md)
- Mobius CT_2.6 High Five: [examples/mobius-ct26-highfive.md](examples/mobius-ct26-highfive.md)

They are copies of https://docs.forgeport.net/docs/examples/acis-409 and
https://docs.forgeport.net/docs/examples/mobius-ct26-highfive. If Admin offers
a newer core than 2.5.0 and you have network access, check those pages for
changes. The files in https://github.com/forgeport-net/forgeport-examples can
lag behind; when they differ, follow the bundled copy or the docs page.

Never invent connector API names. If you cannot read an example, stop and say
so instead of writing the class from memory.

Install target used by the examples:

- aCis: `aCis_gameserver/java/net/sf/l2j/gameserver/portal/ForgeportIntegration.java`
- Mobius: `java/org/l2jmobius/gameserver/portal/ForgeportIntegration.java`

Then adapt it to this exact revision:

1. **Check every import.** For each game-server import in the example,
   confirm the class exists at that package path in this source. Where it
   moved or was renamed, find the equivalent and change the import. If there
   is no clear equivalent, stop and ask.
2. **Check every method call** on pack classes (`World`, `ItemData`,
   `SkillTable`/`SkillData`, `Player.addItem`, etc.) against the real
   signatures in this source.
3. **Check every SQL column** against the pack's schema: `accounts`
   (login, password, access level), `characters` (id, name, level, class,
   race, sex, online, pvp/pk, clan id, account name), `clan_data`,
   `character_skills`, `character_subclasses`.
4. **Check the password check** against the login server's real code. Never
   compare a stored hash as plain text.
5. Keep the `Bridge` domain types and the `Delivery.apply(...)` boundary
   exactly as in the example.

Change only paths, columns, password rules and pack calls that differ. Do not
restructure the class.

## 4. Other L2J forks: the minimal template

For a fork that is neither aCis nor Mobius, start from the template in
https://docs.forgeport.net/docs/porting-guide. It registers the database
plus the five functions required for a usable server:

| Need | Registration |
| --- | --- |
| Delivery journal | `.database(...)`: the pack's connection provider |
| Link a game account | `.credentials(...)` returning `CredentialsResult` |
| List its characters | `.characters(...)` returning `List<GameCharacter>` |
| Find items in Admin | `.items(...)` returning a fresh `Stream<GameItem>` |
| Deliver purchased items | `.itemDelivery(...)` returning a `Delivery` |
| Resume delivery after login | `.playerOnlineEvents()` plus the EnterWorld call |

Before writing it, locate each of these in the source. If you cannot find one
unambiguously, stop and ask the owner:

- the connection pool / connection provider;
- the login server's password verification code and the accounts table;
- the characters table, its id column and the account column;
- how to look up an online player by object id;
- the loaded item template table and how to look up one template;
- the normal "add item to player" call;
- the EnterWorld packet handler and the shutdown sequence.

Optional registrations (add only what you can implement and the owner wants;
each is documented on its docs page): `.onlineCount`, `.accountCreation`,
`.skills` / `.skillDelivery` / `.characterSkills`, `.accountPremiumStatus` /
`.accountPremiumDelivery`, `.characterServices`, `.unstuck`, `.rankings`,
`.clans`, `.sieges`, `.bosses`. Omitting one simply disables that feature;
there are no placeholder methods. See
https://docs.forgeport.net/docs/l2j/features,
https://docs.forgeport.net/docs/l2j/skills-services and
https://docs.forgeport.net/docs/l2j/public-data.

## Rules for handler code (from the docs)

- **Never change the game before returning `Delivery.apply(...)`.** Do all
  refusal checks first (player online? same account? item template exists?),
  then return `Delivery.apply(() -> theActualAddItem(...))`. Forgeport writes
  its journal before running the change. An early change can repeat after a
  reconnect.
- Refusals: `Delivery.offline()`, `Delivery.invalidTarget()`,
  `Delivery.invalidItem()`, `Delivery.refused(code)`, `Delivery.retryable(...)`.
- Database-only entitlements (for example Premium) use
  `Delivery.applyInTransaction(connection -> ...)`.
- Preserve enchant level. Create non-stackable items one unit at a time.
  The examples show how.
- Catalog providers must return a **fresh stream on every call** and filter
  null templates.
- An account with no characters returns an empty list, not an error.
- Use parameterized SQL only.
- `GameCharacter` takes an optional creation date (`createdAt`, an `Instant`,
  or `null`). Mobius maps its `createDate` column. Stock aCis has no such
  column, so it passes `null`; referral level rewards then stay unpaid. Do not
  add columns to the owner's tables yourself. Mention it and let the owner
  decide.

## 5. Wire startup, login and shutdown

Three calls, all required:

| Where | Call | Placement |
| --- | --- | --- |
| GameServer startup | `ForgeportIntegration.start();` | After the world and game data tables are initialized |
| EnterWorld | `ForgeportIntegration.playerOnline(player);` (examples) or `Forgeport.playerOnline(player.getAccountName(), player.getObjectId());` (template) | After the player is fully in the world: aCis after `player.spawnMe()`, Mobius after `player.setEnteredWorld()` |
| Shutdown | `ForgeportIntegration.shutdown();` (examples) or `Forgeport.shutdown();` | In the game-server shutdown sequence |

For startup, find where the GameServer finishes loading item, skill and NPC
data and the world, and place the call after that. Show the owner the exact
lines you chose. For other forks, find the equivalent "player entered world"
point; if there is none you can identify, stop and ask.

## 6. Install config/portal.properties

The owner downloads `portal.properties` from setup step **Add
portal.properties**. It must sit at `config/portal.properties` relative to the
GameServer working directory (the Mobius example uses
`game/config/portal.properties`). Ask the owner to put the file there
themselves. Then check it without printing the token:

```text
grep -c '^Token=gps_' config/portal.properties
```

Generated content (token shown as a placeholder):

```properties
Enabled=True
GatewayUrl=wss://wss.forgeport.net/
Token=YOUR_TOKEN

#HeartbeatSeconds=15
#DeliveryWindow.DELIVER_ITEM_GRANT=online
#DeliveryWindow.DELIVER_SKILL_GRANT=online
#DeliveryWindow.CHARACTER_SERVICES=online
#DeliveryWindow.UNSTUCK_CHARACTER=offline
#Unstuck.X=82698
#Unstuck.Y=148638
#Unstuck.Z=-3473
```

- `Enabled`, `GatewayUrl`, `Token`: required. Keep the generated values.
- Delivery windows (`online`, `offline`, `both`) must match what the code
  really does. The example handlers use live player objects, so `online` is
  right for them; unstuck SQL runs on offline characters, so `offline`. A
  wrong window can cause a silent failure. Leave the defaults unless you
  changed the handler behavior.
- `Unstuck.X/Y/Z` are used only if `.unstuck(...)` is registered (defaults
  point to Giran).

Add the file to `.gitignore`:

```text
config/portal.properties
```

(Use the real path relative to the repo root.) If it was already committed,
tell the owner to regenerate the token in Admin (**Advanced** → **Danger
zone** → **Regenerate token**) after removing it from git, because the old
value is exposed.

## 7. Build and restart

With the owner's OK: build with the pack's normal build command, deploy the
same JARs that were compiled against, restart the GameServer, and read the log
for the Forgeport connection message or an exception. Then go to
[verify.md](verify.md).
