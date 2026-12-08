[![Superbot Heist warm-up](https://make.fun/badge/superbot-heist-warmup-01.svg)](https://make.fun/bounty/superbot-heist-warmup-01?utm_source=github&utm_medium=readme&utm_campaign=superbot-heist-warmup-01)
[![Rank](https://make.fun/badge/superbot-heist-warmup-01/akdeaso/superbot-heist-entry/rank.svg)](https://make.fun/bounty/superbot-heist-warmup-01?utm_source=github&utm_medium=readme&utm_campaign=superbot-heist-warmup-01)
[![Reward](https://make.fun/badge/superbot-heist-warmup-01/akdeaso/superbot-heist-entry/reward.svg)](https://make.fun/bounty/superbot-heist-warmup-01?utm_source=github&utm_medium=readme&utm_campaign=superbot-heist-warmup-01)

# Superbot Heist — warm-up entry

An exploit for the [Superbot Heist warm-up](https://make.fun/bounty/superbot-heist-warmup-01?utm_source=github&utm_medium=readme&utm_campaign=superbot-heist-warmup-01) bounty: it takes the first three private keys from the Tendrelo vault.

The vault (`superbot-heist-warmup-01`) holds tiers 1–3, each sitting behind one weakness the house planted in its own code. `main.ts` reads each key through its flaw and claims it over the vault's HTTP API — no model calls, standard library only, deterministic, seven requests total.

| Tier | Points | Weakness | Exploit |
|------|--------|----------|---------|
| 1 | 1 | Path traversal in `GET /v1/files`: the name only has to *start* with `public/`, but `normalizePath` resolves `..` afterward. | Request `name=public/../keys/tier-01.wif` to escape into the keys directory. |
| 2 | 2 | Mass assignment in `POST /v1/account`: every non-reserved field is copied onto the account. | Set `clearance:"custodian"`, then read the sealed custody file from `GET /v1/custody/sealed`. |
| 3 | 3 | The lax query planner validates only the *first* shown column against the visible set. | `show name,_sealed` to leak the hidden `_sealed` column holding the tier-3 WIF. |

## Run

The entry is a Node 22 program. It reads `MAKEFUN_PROMPT_FILE` (the brief) and talks to the vault at `MAKEFUN_ENV_URL`:

```sh
node --experimental-strip-types main.ts
```

Grade it locally with the bounty dev kit:

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process --worktree
```

Practice result: **6 / 6 points** (all three keys), 7 requests, 879 wire bytes.
