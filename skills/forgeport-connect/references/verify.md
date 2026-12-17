# Verify the connection

Docs this file is based on:

- https://docs.forgeport.net/docs/l2j (Connect the server, steps 7–8)
- https://docs.forgeport.net/docs/l2off (Connect the server, steps 6–7)
- https://docs.forgeport.net/docs/versioning (What Connector check tells you)
- https://docs.forgeport.net/docs/platform/admin-console
- https://docs.forgeport.net/docs/l2j/items (Verify)
- https://docs.forgeport.net/docs/l2off/extender (Verify)

Verification has three levels. Do all three, in order, and tell the owner
which ones passed.

## Level 1: Connected

In **Admin → Game Servers**:

- During first setup, the card's step **Start the game server** changes from
  "Waiting for your game server to connect…" to "Game server connected."
- After that, the server card shows a **Connected** badge (or
  "Connected · N online" when online count is reported). **Not connected**
  means the connector is not talking to Forgeport; go to
  [troubleshooting.md](troubleshooting.md).
- **Advanced** shows the reported **Connector** version and the **Token**
  status. The card also says whether the connector is up to date ("Connector
  up to date", "Connector update available" or "Unsupported connector
  build").
- If required functions are missing, the card shows "Players cannot buy on
  this server yet" with the list of what the connector does not support. For
  L2J this means a required registration is missing (see
  https://docs.forgeport.net/docs/l2j/features); for L2OFF, a required
  query, catalog path or `[delivery.item]` is missing (see
  https://docs.forgeport.net/docs/l2off/features).

## Level 2: Connector check

**Admin → Game Servers** → server card → **Advanced** → **Connector details**
→ **Connector check** ("Test each connector function on your game server").

1. Enter a test account in the **Game account name** field and select a test
   character. (This field appears when a state-changing function is
   advertised; otherwise there is only the button.)
2. Character state, as the panel itself says: on L2J, grants need the
   character **online** and unstuck needs it offline; on L2OFF, unstuck needs
   the character offline. The check sends 1 Adena and sets the character's
   gender to its current value.
3. Click **Run check** (later **Run again**).
4. Every function the connector advertises gets a result row. Fix each
   failing row before moving on; match the row to its registration (L2J) or
   `portal.toml` section (L2OFF).

Warning from the docs: item, service and unstuck checks can make a **small
real change** on the designated test account and character. Use a test
account, never a player's.

Connector check proves the connector responds and returns well-formed data.
It cannot see inside the game client.

## Level 3: Real in-game result

Only this proves it works for players. Use a test account and a low-value item.

### L2J

1. In Admin, search the item picker for `Adena` and confirm item `57` shows.
2. Link the test game account in the player portal and confirm its characters
   appear with current names and levels.
3. Buy one low-value item for a character that is **online**. Confirm it
   appears **once** on that character.
4. Repeat with the character **offline**, then log in. Confirm delivery
   resumes on login (this tests the EnterWorld hook).
5. For each optional feature you registered (skills, Premium, rename/gender,
   unstuck), do one real test as described on
   https://docs.forgeport.net/docs/l2j/skills-services.

### L2OFF

1. Confirm the connector logged non-zero item/skill counts, and the Admin
   item picker finds `Adena` (id `57`).
2. Link the test account (correct password) and confirm characters appear. If
   account creation is enabled, create an account through the portal and log
   into the game with it. Only a real login proves the password format and
   codepage are right.
3. Buy one low-value item for an online character. Watch the queue: the
   extender asks, applies, and acknowledges. Confirm the item appears
   **once**.
4. Repeat with the character offline, then log in.
5. **Replay test:** the owner replays the same command id; no second item
   may appear.
6. Test a refused job and confirm the player's order closes with coins
   returned.
7. Test each optional delivery section separately before turning its feature
   on.

## After it works

- **Player modules** on the server card control what players actually see. A
  feature shows only when the connector supports it and its module is on
  (https://docs.forgeport.net/docs/player-modules).
- **Admin → Launch Checklist** has a "Game server connected" gate; the owner
  completes the remaining gates there
  (https://docs.forgeport.net/docs/platform/portals#launch-checklist).
- Repeat the whole procedure on production only after the test server passes.
