# L2OFF / PTS: standalone connector beside the retail binaries

Docs this file is based on:

- https://docs.forgeport.net/docs/l2off
- https://docs.forgeport.net/docs/l2off/configuration
- https://docs.forgeport.net/docs/l2off/extender
- https://docs.forgeport.net/docs/l2off/delivery
- https://docs.forgeport.net/docs/l2off/authentication
- https://docs.forgeport.net/docs/l2off/catalog
- https://docs.forgeport.net/docs/l2off/features
- https://docs.forgeport.net/docs/l2off/public-data

## What the integration is

The L2OFF connector is a standalone Node process. It reads one generated
`portal.toml`, connects to SQL Server, and runs the SQL or delivery path
configured for the pack. There is no Java code to write.

Purchased items reach the character through the **extender**: the connector
writes a queue job, the extender inside the running game server applies it to
the live character and marks it done, and the connector reports the result.
Forgeport does not ship the extender.

Why not just write to the item tables? `CacheD` keeps loaded characters and
items in memory. Direct writes to inventory, skill, name, gender or position
tables can look right in SQL and stay invisible in game. Never "fix" delivery
by inserting into game tables.

## Prerequisites (check them)

- Node 22 or newer on the connector host (`node --version`). Ask before
  installing anything.
- SQL Server logins for the world and account databases. The owner types the
  passwords; you never see them.
- Outbound WSS access to `wss.forgeport.net:443`.
- An extender delivery path for items (section 1).
- A test account and character for the end-to-end test.

## Files

The owner downloads from **Admin → Game Servers** (server software **PTS /
L2OFF**):

- `portal-connector-pts-<version>.mjs` (button **L2OFF connector (PTS)**)
- `portal.toml` (button **Download portal.toml**, shown once)

Put both in one folder of their own, for example:

```text
forgeport-connector/
  portal-connector-pts-<version>.mjs
  portal.toml
```

The connector does not change the pack's files. If this folder is under git,
add `portal.toml` to `.gitignore` first; it holds the token and, once filled
in, database passwords.

## 1. Decide the delivery path first

Find out which situation matches the extender the server **actually runs**.
Check `l2ext.ini` (look for an `[ItemDelivery]` section), the extender's
documentation, and ask the owner whether they have the extender source and a
working build toolchain.

| Situation | What they have | What can be delivered |
| --- | --- | --- |
| Buildable extender | Source and a working toolchain | Items, plus any other jobs implemented |
| Existing item-delivery extender | A built Vanganth, ilExt or compatible fork with item delivery | Items only |
| No delivery feature | A built extender with no queue consumer | Nothing; players cannot be served |

If none fits, or you cannot tell, stop and ask. Do not leave a delivery
section enabled until something in the game server consumes its queue.

### A. Buildable extender (Forgeport queue)

1. The queue table and stored procedures are public:
   https://github.com/forgeport-net/forgeport-examples/blob/main/l2off/portal_delivery/schema.sql
   (read its README in the same folder). **Do not run it yourself.** Give it
   to the owner to run in SQL Server Management Studio against the **world**
   database of a test server, during maintenance.
2. Contract the extender must implement (from the docs):
   - `L2Server` polls after EnterWorld, applies each job to the live `User`,
     and acknowledges it.
   - `CacheD` runs `lin_PortalDeliveryAsk` and `lin_PortalDeliveryDone` over
     its existing socket.
   - Items use the extender's inventory call; skills use its acquisition and
     DB persistence calls.
   - Both DLLs are deployed and restarted together.
   - The stored procedure returns every column in the documented order,
     using `ISNULL` for fields that don't apply; `amount` is `INT`.
   - Packet handlers stay inside the real handler table bounds. Read the bound
     from the initializer, prefer an opcode still on the do-nothing stub, and
     use one opcode plus subcommands for several job kinds.
3. Enable the poll in `l2ext.ini`:

   ```ini
   [ItemDelivery]
   Enabled = 1
   CheckInterval = 60
   ```

4. Both procedures must be stored with `QUOTED_IDENTIFIER ON`. Give the owner
   this read-only check to run; both rows must show `1`:

   ```sql
   SELECT o.name, m.uses_quoted_identifier
   FROM sys.sql_modules m
   JOIN sys.objects o ON o.object_id = m.object_id
   WHERE o.name LIKE 'lin_PortalDelivery%';
   ```

   If this is wrong, the acknowledgement fails and the same item can be given
   on every poll. No sales until this check and a replay test pass.

The docs describe the contract only; there is no public reference extender
source. If the owner's extender source is unfamiliar to you, explain the
contract and stop rather than guessing at offsets or opcodes.

### B. Existing item-delivery extender

Use the extender's own queue table and positional columns, enable its
`ItemDelivery` feature, and point `[delivery.item].sql` at that table. Common
built extenders use the columns:

```text
jobId, charId, itemId, itemAmount, enchant
```

Read the extender's documentation or config for the exact table name. If you
cannot find it, ask the owner. Remove `[delivery.skill]`, rename, gender and
unstuck sections unless that exact build consumes them. A working item-only
setup is safer than advertised jobs that never run.

### C. No delivery path

Remove all item and skill delivery sections. The connector can still connect,
but players cannot buy on this server. The only fixes are getting buildable
extender source or deploying an extender with a real delivery feature. Tell
the owner plainly.

## 2. Fill in portal.toml

The generated file is a retail High Five starting point, not a guarantee that
this pack's schema is identical. The `[portal]` section (gateway, token) is
complete; do not edit the token. **Every line marked `CHECK` must be verified
against this pack.**

| Section | What goes there | Where to find it |
| --- | --- | --- |
| `[pack]` | Free-text name and chronicle shown in Admin | Ask the owner |
| `[database.world]` | SQL Server connection for characters, world data and the delivery queue | Server/instance and database name: ask the owner or check their SQL Server. **Password: owner types it.** |
| `[database.account]` | Second connection when accounts live elsewhere | `hAuthD.ini` → `[MSSQL]` → `Database` (often `lin2db`). **Password: owner types it.** |
| `[account]` | `passwordFormat`, `codepage`, optional `md5Key` | `hAuthD.ini` of the running login service, see below |
| `[queries]` | Account, character, online, rankings, clan, siege, boss SQL | Generated; check columns against the schema |
| `[catalog]` | Paths to `itemdata.txt` and `skill_pch.txt` the server loads | Server root, e.g. `C:/L2/YOUR_SERVER/CacheDScript/itemdata.txt`, `C:/L2/YOUR_SERVER/Script/skill_pch.txt` |
| `[delivery.*]` | Queue statements and their `window` | Section 1 |
| `[queue]` | `pollSeconds`, `expiryDays` (default 30) | Keep defaults while testing |

### Password format

Read the `hAuthD.ini` used by the **running** login service:

| `hAuthD.ini` | `passwordFormat` |
| --- | --- |
| `MD5Simple = 0`, `SHA1 = 0` | `l2off` |
| `MD5Simple = 1` | `md5simple` |
| `SHA1 = 1` | `sha1` |
| anything you don't recognize | `unknown` |

If both are 1, the daemon uses MD5Simple. `unknown` turns account linking and
creation off instead of guessing. Use it when unsure and tell the owner.

If `[Ext] MD5Password` is not `0`, its value goes into `[account].md5Key`.
That key is a secret: let the owner copy it, or copy it without echoing it in
the chat.

### Codepage

`[account].codepage` must be the ANSI codepage of the machine running hAuthD
(not the connector host, not the SQL collation). Run on the hAuthD host:

```powershell
(Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Nls\CodePage').ACP
```

Common values: 1252 Western European, 1251 Cyrillic, 1250 Central European.
Never guess; a wrong value rejects correct passwords.

### Queries

- Required parameters such as `@account`, `@characterId`, `@itemId`,
  `@count`, `@commandId`, `@limit` must stay in the queries. The connector
  rejects a query that omits one.
- Alias result columns exactly as the docs require (for characters and
  rankings: `characterId, name, level, classId, race, sex, online, pvpKills,
  pkKills, clanName`). See https://docs.forgeport.net/docs/l2off/public-data.
- Add `u.create_date AS createdAt` to `queries.list_characters`, or referral
  level rewards stay unpaid.
- Timestamps for sieges and bosses must be real UTC, not local server time.

### Delivery windows

Each `[delivery.*]` section has `window = "both" | "online" | "offline"`. An
extender queue normally works in both states (`both`). Set it from observed
behavior and test both player states. A wrong window can report success with
nothing delivered.

### Database permissions

Tell the owner to grant the connector's SQL login only what enabled sections
use:

- `SELECT` for account, character, online, ranking, clan, siege, boss and
  Premium-status queries;
- `INSERT` for account creation and queue statements;
- `UPDATE` for queue reporting, Premium delivery and enabled services;
- `CREATE`, `SELECT`, `INSERT`, `UPDATE` on `portal_grant_journal` where
  journaled SQL needs it;
- `DELETE` only if an expiry path removes abandoned queue rows.

### Optional custom bridge

A `bridge.mjs` beside `portal.toml` replaces the SQL profile completely. It
is an advanced override. Do not create one unless the owner asks and the
profile truly cannot express the pack's behavior.

## 3. Start the connector

With the owner's OK, from the folder containing both files:

```text
node portal-connector-pts-<version>.mjs
```

Check the startup output:

- no profile validation error (it names the exact dotted path, e.g.
  `[database.world]`);
- non-zero loaded item and skill counts from the catalog files.

The working directory must be the folder with `portal.toml`. Running the
connector as a Windows service is not covered by the docs.

## 4. Readable item names (optional, recommended)

The server scripts give ids and slugs. For real client names, the owner
uploads text exports of `itemname-e` and `skillname-e` in **Admin → Game
Servers** → **Advanced** → **Item and skill names** (shown as **Item names**
when the server does not deliver skills). See
https://docs.forgeport.net/docs/l2off/catalog.

Then go to [verify.md](verify.md).
