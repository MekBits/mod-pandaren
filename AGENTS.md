# mod-pandaren

AzerothCore module that adds pandaren as playable races 20 (Alliance) and 21 (Horde) on a 3.3.5a
client: server SQL overrides plus a client patch built from Mists of Pandaria assets.
Cross-repo rules: the `mekbits:workspace` and `azerothcore:map` skills.

## Build and test

- No build of its own: the `core-build` workflow compiles it with the core
  (`azerothcore/reusable-workflows`); `core_codestyle.yml` checks the C++ style.
- No automated tests. Verify by hand as the README's "Testing" section says (a pandaren of each
  class on both factions, skills, emotes, helmets, barber, world rendering).
- Client patch: `python3 client/build_patch.py --client "<WoW dir>" --assets patch-Z.MPQ --out patch-Z.MPQ`.
  It needs `tools/mpqx` and `tools/mpqpack` (README "Building the MPQ tools").

## Rules

- `data/sql/db-world/zz_pandaren_*.sql` files headed `GENERATED` (02, 05, 07, 08, 09, 10, 13, 30,
  31) are never edited by hand: change the generator in `tools/` or `client/rows/*.csv` and
  regenerate (README "Generated SQL"); a hand edit is lost on the next run.
- The server SQL and the client patch ship together: a rule change on one side needs the other.
  The client must have the patch before the SQL creates the `playercreateinfo` rows.
- The `zz_` prefix keeps these files after every other module's SQL in the updater's order; do not
  rename them.
- `git.mekbits.dk/MekBits/azerothcore` keeps a copy in `modules-local/mod-pandaren` that differs
  only in `05`, `07` and `09` (generated against the server's own DBC files). A change here is
  mirrored there; regenerate those three files there, not by copying.

## Layout

- `data/sql/db-world/` server SQL, run by the database updater; `src/` the one criteria script
  (it also makes the updater read the SQL)
- `tools/` SQL generators and the MPQ tools; `client/` the patch builder and `client/rows/` the
  DBC rows both sides are generated from
