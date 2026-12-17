# Troubleshooting: symptom → cause → fix

Only from the docs' troubleshooting pages:

- https://docs.forgeport.net/docs/l2j/troubleshooting
- https://docs.forgeport.net/docs/l2off/troubleshooting

Start from what is visible. L2J: the GameServer log and **Admin → Game
Servers**. L2OFF: the connector output, then SQL Server and extender logs.
Change one thing at a time, restart, re-check. Never print the token while
debugging.

If the symptom is not listed here, say so, then look it up in the live docs
if you can read web pages: start from https://docs.forgeport.net/llms.txt
(every page with a description) or search
https://docs.forgeport.net/llms-full.txt (full text) for the exact error.
If the docs do not cover it either, send the owner to Forgeport support at
contact@forgeport.net with the symptom and log lines (never the token). Do not
guess.

## L2J

### Server stays Not connected

- **Causes:** `ForgeportIntegration.start()` never runs; `Enabled=False`;
  bad token; the JARs are missing at runtime; outbound WSS is blocked.
- **Fix:** confirm both JARs are on the **runtime** classpath (start
  script), not only the build. Confirm `config/portal.properties` is in the
  GameServer **working directory**. Confirm the start call is reached (log or
  breakpoint). Check the host can reach `wss.forgeport.net:443`. If the token
  was regenerated, the owner downloads the configuration again.

### Connector check fails

- **Causes:** a registered provider throws, returns an invalid domain object,
  or queries the wrong schema.
- **Fix:** match the failed row to its registration
  (https://docs.forgeport.net/docs/l2j/features). Read the GameServer
  exception. Have the owner test the SQL with the same database user.

### Account linking fails

- **Causes:** wrong password transform; wrong account database; a blocked
  account treated as a bad password.
- **Fix:** read the login server's real verification code and match it.
  Test one known account in both the game client and Forgeport. Never compare
  the stored hash as plain text.

### Characters do not appear

- **Causes:** the query filters the wrong account column; invalid
  race/sex/class mapping; invalid model fields.
- **Fix:** run the query for the linked (normalized) account and map every
  row to `GameCharacter`. An account with no characters returns an empty list.

### Catalog search returns nothing

- **Causes:** `.items(...)` missing; the stream is reused; null templates
  reach the mapper.
- **Fix:** return a fresh stream on every call and filter nulls. Search for
  `Adena` and confirm item `57` exists in the loaded data.

### Purchase completes but the item does not arrive

- **Causes:** target offline; login hook missing; the handler validates the
  wrong player; the change ran outside `Delivery.apply(...)`.
- **Fix:** confirm `.playerOnlineEvents()` **and** the EnterWorld call are
  both present. Test online and offline separately
  (https://docs.forgeport.net/docs/l2j/items).

### Delivery requires reconciliation

- **Cause:** an exception or interrupted journal update after the change
  started. The connector cannot prove whether the game change happened.
- **Fix:** do not replay blindly. Have the owner check the character's
  inventory or entitlement, then resolve the order in **Admin → Delivery
  issues**.

## L2OFF

### Server stays Not connected

- **Causes:** Node older than 22; started from the wrong directory; stale
  token; outbound WSS blocked.
- **Fix:** `node --version`; confirm `portal.toml` sits beside the `.mjs` and
  you start from that folder. Read the first startup error. Download a fresh
  profile only if the token was regenerated (then carry the verified settings
  over).

### Connector exits before connecting

- **Causes:** invalid TOML; a missing required SQL parameter; an unreadable
  catalog path; incomplete database settings.
- **Fix:** go to the exact dotted path named in the validation error. Every
  `CHECK` line must match this pack.

### Account linking fails

- **Causes:** wrong database, `passwordFormat`, codepage, `md5Key`, or
  account blocking query.
- **Fix:** follow https://docs.forgeport.net/docs/l2off/authentication, then
  compare one known account through Connector check and a real game login.

### Characters do not appear

- **Causes:** `@account` filters the wrong column, or result aliases don't
  match the row contract.
- **Fix:** the owner runs `queries.list_characters` with the connector's SQL
  login and the linked account. No characters = zero rows, not an error.

### Catalog search returns nothing

- **Causes:** a path points at another server root; unreadable file; the name
  table was uploaded for another game server.
- **Fix:** check startup record counts, then
  https://docs.forgeport.net/docs/l2off/catalog.

### Purchase is queued but item never arrives

- **Causes:** no extender consumer; mismatched DLLs/opcodes; delivery
  disabled in `l2ext.ini`; player not yet in an eligible state.
- **Fix:** observe whether `lin_PortalDeliveryAsk` runs, whether the
  live-player call succeeds, and whether `lin_PortalDeliveryDone` consumes the
  row (https://docs.forgeport.net/docs/l2off/extender).

### Item arrives more than once (urgent)

- **Causes:** the acknowledgement update fails, or the unique command-id
  guard is missing.
- **Fix, immediately:** the owner disables sales (for example **Hide from
  players** in the card's **Danger zone**, which pauses purchases). Verify
  both procedures store `uses_quoted_identifier = 1`, verify the filtered
  unique index on `command_id`, replay one test command. Resolve affected
  orders only after checking in-game inventory.

### Queue row consumed but order stays pending

- **Causes:** `refused_code` / `reported_at` columns missing; the connector
  cannot poll results; acknowledgement to Forgeport not completed yet.
- **Fix:** keep `reported_at` connector-owned (the extender must not write
  it). Check the result-polling SQL and permissions, and the connector log for
  retries.

## Both

- **Token regenerated or leaked:** **Advanced** → **Danger zone** →
  **Regenerate token** makes the old token stop working immediately. Install
  the new config file before restarting.
- **"Unsupported connector build" / update available:** follow
  https://docs.forgeport.net/docs/l2j/updates or
  https://docs.forgeport.net/docs/l2off/updates.
