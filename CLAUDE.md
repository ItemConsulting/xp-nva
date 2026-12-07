# CLAUDE.md

Enonic XP 7 app `no.item.nva` (XP 7.16) that imports publications from NVA's API into the local repo `no.item.nva.results`, and offers Content Studio selectors for results, persons, categories and funding. It replaces `xp-cristin`. Several customers install it, each with its own `institution` in `no.item.xp.nva.cfg`.

**XP 7 line (`main`, 1.x, NIVA), this folder `~/apps/xp-nva`.** XP 8 work (`next`, 2.x, CICERO) happens in the worktree `~/apps/xp-nva-next`, not here. Fix on a branch from `main` → PR to `main`, then merge `main` → `next`, never the other way. See "XP 7 and XP 8" in `nva-upgrade.md`.

**Next work:** `nva-upgrade.md` is the handoff for the release needed before Sikt's 28 Feb 2027 change. It lists the decisions and tasks in order. Read it first.

## Commands

- `npm test` (Jest), `npm run check` (types and lint)
- `enonic project build`, `enonic project deploy` (local sandbox)

## Where things are

| Path (`src/main/resources/`) | What |
|---|---|
| `lib/nva/client.ts` | All NVA HTTP calls (search, person, organization, funding) |
| `lib/nva/constants.ts` | Base URL, repo and node type names, page sizes |
| `lib/nva/repos.ts` | Upsert of result nodes and stale-node deletion; sends `custom.nva.result.create`/`modify` events |
| `lib/nva/storage.ts` | Lookups in the local repo |
| `tasks/import-nva-results` | The import: cursor paging over `/search/resources?institution=…` |
| `main.ts` | Schedules the import at 03:00 Europe/Oslo, and runs it at once when the repo is new |
| `services/*` | Custom selectors (`nva-result`, `person`, `result-category`, `funding-sources`, `verified-funding`) and `import-all` |

## Behaviour to keep in mind

- **Node shape:** a result node's `data` is the raw NVA search hit, not `data.raw` as the README says. Customer sites query it directly (for example `data.entityDescription.contributors.identity.id`), so treat its shape as public.
- **Stale deletion:** each import deletes nodes it didn't see (`deleteStaleResults`).
- **NVA API docs:** `~/apps/nva-api-documentation`. That includes Sikt's Cristin migration guide.
