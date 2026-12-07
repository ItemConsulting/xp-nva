# NVA changes and the next release

Updated 10 Nov 2026. Nothing has been changed in the code yet. This is the handoff for the work: what Sikt is changing, what was decided, and the tasks in order.

## What Sikt is changing

On **28 Feb 2027** Sikt switches off Cristin API v2 and removes `/cristin/` from the NVA Cristin Proxy API's paths, for example `/cristin/person/{id}` → `/person/{id}`.

- **This app calls proxy paths,** so it must be released, and installed by every customer, before that date.
- **Sikt's migration guide** came out on 6 Nov 2026: `migrating-from-cristin-api-v2.md` in `~/apps/nva-api-documentation`, a clone of `BIBSYSDEV/nva-api-documentation`. The README there covers versioning and the User-Agent request.
- **New paths:** on 10 Nov the new paths still returned 403 (`/person/{id}`, `/organization/7464.0.0.0`, `/funding-sources`), and the `/cristin/` ones returned 200. Don't switch until the new ones answer.
- **Login:** none needed. Read endpoints are open. Without a token, requests may be throttled under high load. One nightly import doesn't need one, so token support was left out on purpose.
- **Fields:** Sikt promises never to change or delete existing fields. The guide doesn't say whether the URI *values* in the data change, such as `identity.id`, `.../cristin/person/{id}`. Match on numeric IDs, never on full URIs.

## Who uses this app

Each customer installs its own copy and sets `institution` in `no.item.xp.nva.cfg`. Customer sites read the `no.item.nva.results` repo directly with their own queries. They don't import code from this app.

- **`xp-niva`** (NIVA, server-rendered): uses the person selector (`no.item.nva:person`) and queries the results repo, matching employees on contributor IDs.
- **A second customer site** (headless, Guillotine) is planned. Its content stores Cristin result IDs and Cristin person IDs. It also shows employees' publications from other institutions.

**Decided 10 Nov 2026: no shared library.** The sites behave differently, and each keeps its own queries. Instead, this app stores stable lookup fields on each result node (task 5) and documents them in the README as a contract. Renaming or removing one is a breaking release.

## Tasks, in order

1. **One place for paths.**
   - **Use the base URL constant:** `lib/nva/client.ts` hard-codes `https://api.nva.unit.no/...` in each call instead of using `NVA_BASE_URL` from `constants.ts`.
   - **Proxy paths as constants:** add the proxy paths (person, organization, funding sources) as constants with the `/cristin` prefix, so switching is a one-line change once the new paths answer.

   | Line | Endpoint | Function | Used by |
   |---|---|---|---|
   | 94 | `/cristin/person/{id}` | `getPerson` | `services/person` (person selector) |
   | 131 | `/cristin/person` (search) | `searchPerson` | `services/person` |
   | 166 | `/cristin/organization/{id}` | `getOrganization` | `lib/nva/organizations.ts` (names in the person selector) |
   | 193 | `/cristin/funding-sources` | `listFundingSources` | `services/funding-sources` |
   | 218 | `/cristin/funding-sources/{id}` | `getFundingSource` | `services/funding-sources` |

   `/search/resources`, `/publication/{id}` and `/verified-funding/nfr` aren't under `/cristin/` and don't change.

2. **User-Agent header.** Sikt's README asks every client to send a `User-Agent` with a contact email. No call sends one today. Add it to every request, with the email from app config, falling back to a fixed Item address.

3. **Fix `getCristinId`** (`lib/nva/utils.ts`).
   - **The bug:** it reads `otherIdentifiers.cristin`, which was empty on all 6,170 search hits checked on 10 Nov.
   - **Where the ID is:** NVA puts it in `additionalIdentifiers` as `{ "type": "CristinIdentifier", "value": "10522118" }`.
   - **The fix:** read that, keep the old field as a fallback, and update `types.ts`.
   - **Who notices:** today the "Cristin: …" text in the result selector never shows.

4. **Use the full contributor list.**
   - **The limit:** `lookupResultsByContributor` (`lib/nva/storage.ts:91`) queries `contributorsPreview`, which stops at 10 contributors. A person listed after position 10 never matches.
   - **The fix:** search hits carry the full `contributors` list. A check of 40 publications with up to 162 authors found it complete.
   - **Or skip it:** task 5 makes this moot if the lookup moves to the stored person IDs.

5. **Stored lookup fields.** On import, write a `lookup` object at the node's top level, not inside `data`. That keeps `data` the unchanged NVA result that `xp-niva` already queries.
   - **The fields:**
     - `nvaId`: the identifier
     - `cristinId`: from task 3
     - `personIds`: the numeric IDs of all contributors, taken from the last part of `identity.id`
     - `institutionIds`: the top-level institution number of each affiliation, for example `7464` from `.../7464.12.0.0`
     - `category`: `publicationInstance.type`
     - `year`
   - **Existing nodes:** `importResults` (`lib/nva/repos.ts`) only rewrites a node when `data` changed, so add a version marker on `lookup` and rewrite nodes that lack it, or existing nodes never get the fields.
   - **`personIds` can be empty.** Unverified contributors have no `identity.id`. Document that a site must never turn an empty list into a filter, which matches everything.
   - **Contract:** document the fields in the README. Also correct the README's claim that the raw response is in `data.raw`; it is `data` itself.

6. **Lookups on the new fields** (`lib/nva/storage.ts`, `services/nva-result`).
   - **By person ID:** replaces the full-URI contributor match.
   - **By Cristin ID:** the result selector's `ids` must resolve both NVA IDs and Cristin IDs. The headless customer's content stores Cristin IDs, and they must keep showing in Content Studio.

7. **Cache chosen persons in the person selector** (`services/person`).
   - **Today:** both search and showing an already chosen person call NVA live (`getPerson`). If NVA is slow or down, opening content shows a bare ID.
   - **The fix:** store each person after the first lookup, in a small repo or with `lib-cache`, and show chosen persons from there. Search can stay live; the old Cristin app also searched live.
   - **Promised:** a customer report already says chosen persons are shown from a local copy.

8. **Optional per-person import,** for the headless customer. It imports the publications of a list of person IDs, including ones from other institutions, with `GET /search/resources?contributor={id}`. Sikt's guide names this as the replacement for Cristin's `/persons/{id}/results`.
   - **Stale deletion:** `deleteStaleResults` deletes every node the institution import didn't see, so per-person results would be deleted each night.
   - **The fix:** record on each node which imports brought it in, for example `lookup.sources: ["institution", "person:12345"]`. Each import should only delete nodes it alone owns.
   - **Off by default,** so NIVA's setup doesn't change.

9. **Mark removed results instead of deleting them.**
   - **Today:** `deleteStaleResults` deletes every node the last complete import didn't see.
   - **Why that's a problem:** customer content refers to results by ID, so a deletion silently empties references.
   - **What the headless customer learned on Cristin** (three problems, fixed in its own repo):
     - **A stale marker:** an import-time institution marker was never removed when a result left the institution's list, and 51 results were wrongly listed.
     - **A crashing list:** results deleted at the source broke a live contributor lookup and with it the whole list.
     - **Contributors without IDs:** an empty person-ID list became a filter that matched every employee.
   - **Its repair policy:** never delete a result node; hide removed results unless content uses them; stop if the source list looks incomplete or more than 5% would change.
   - **Mark, don't delete:** set `lookup.removed: true` with the date. Clear it if the result comes back. Customer queries filter on it.
   - **Recalculate `lookup` on every import:** do it whenever the import touches a node, so a result that stays has correct `institutionIds`. A result that leaves the institution's list is never updated again, so `removed` is what keeps it out of institution lists.
   - **Guards before marking anything:**
     - only after a complete import, where fetched equals `totalHits`
     - refuse if more than 5% of nodes would be marked
     - treat reaching `MAX_PAGES` (100 × 100 = 10,000 results) as incomplete; today it isn't, and the rest would be deleted (NIVA had 7,915 results on 10 Nov)
   - **Customer query changes:** sites must start filtering `lookup.removed`. `xp-niva`'s note says so.

10. **Release.** Bump the version, then install it for each customer before 28 Feb 2027. After installing, check:
   - the person and funding-source selectors
   - the nightly import
   - that the `lookup` fields are filled in

Not planned, on purpose: a shared library, token login, and importing projects or units. None of the sites shows Cristin projects or units today.

## XP 7 and XP 8: two release lines (decided 7 Dec 2026)

NIVA stays on XP 7, and CICERO moves to XP 8 in the week of 25 Jan 2027. Both need this app, so it has
two release lines. This is the same setup as `xp-forms`, where `main` is 0.4.x on XP 7.14 and `next` is
1.0.0-beta on XP 8.1, publishing prereleases.

| Branch | XP | Versions | Who installs it |
|---|---|---|---|
| `main` | 7.16 (`xpVersion = 7.16.2`) | 1.x | NIVA. CICERO too, if its XP 8 launch slips. |
| `next` | 8.1 (`xpVersion = 8.1.0`) | 2.0.0-beta.x, then 2.0.0 | CICERO on XP 8 |

- **The Sikt work goes on `main` first.** Tasks 1–10 and the fixes from the review below are needed on
  XP 7 for NIVA before 28 Feb. Release them as 1.x from `main`.
- **Merge `main` into `next` regularly, in one direction only.** Make fixes on `main` and merge them forward.
  Never merge `next` into `main`. Commit only XP 8 changes directly to `next`.
- **Make `next` from `main`.** Then upgrade it with Enonic's upgrade tool: `xpVersion`, `@enonic-types/*`
  8.x, and the descriptors and code paths XP 8 changes. Keep the node shape and the `lookup` contract
  the same on both lines, so a customer's queries don't change when it moves to XP 8.
- **CICERO's timing:** a 2.0.0 beta with tasks 1–10 must be ready for the XP 8 test environment from
  11 Jan. If XP 8 slips, CICERO installs 1.x on XP 7 instead (the fallback in CICERO's plan).
- **When NIVA moves to XP 8,** `main` can become the XP 8 line. Decide that with the team then.

## Found in the review of 1 Dec 2026

The code and Sikt's docs were checked against the tasks above. These are missing or need changing.
Line numbers are from 1 Dec.

**Broken or risky now. Do these first:**

- **Wrong config file name in the docs.** The app key is `no.item.nva`, so XP reads `no.item.nva.cfg`, but
  `README.md` (lines 13–15, and the selector name `no.item.xp.nva:nva-result` on 35/42), `CLAUDE.md`,
  this file and the admin tool (`nva-import.ftlh:27`) say `no.item.xp.nva.cfg`. A customer following
  the README gets no `institution`, and `main.ts` then skips the import silently. Fix the four
  places and log a warning when `institution` is missing. Add it to task 10's checks.
- **Guard the deletion before task 9.** The import loop (`import-nva-results.ts:43–97`) stops on empty
  hits, a missing cursor, a cursor not starting with `NVA_BASE_URL`, a short page or `MAX_PAGES`, and
  never compares what it fetched with `totalHits`. Only the 50 % guard (`repos.ts:149`) protects the
  data: a stop at 76 % would delete about 1,900 of NIVA's results. Require fetched = `totalHits`
  before deleting (or marking), now. Derive the page cap from `totalHits` instead of a fixed
  10,000 (NIVA had about 7,900).
- **Result selector paging.** `services/nva-result/nva-result.ts:51` and `:81` pass the offset
  `start` as NVA's `page`; use `Math.floor(start / count)`.
- **Person selector crashes** on a person without identifiers (`person.ts:72`) or affiliations
  (`:81`): the whole list fails. It also waits up to 30 s per call (`HTTP_TIMEOUT`); use about 5 s
  for selectors. The funding selectors drop chosen values when NVA fails; extend task 7's cache to them.
- **The result selector offers results the site can't show:** numeric and fallback searches return
  NVA hits from any institution, which aren't in the results repo. Restrict it to the local repo,
  or import what is picked.
- Smaller: `escapeNoql` doesn't escape `\`; `deleteStaleResults` deletes while paging by offset
  (may skip stale nodes); the person sort comparator ignores its second argument; verified-funding
  returns `total = count`, so scrolling stops after one page.

**Task 6 (lookups by Cristin ID):**

- Answer the `ids` request with the **requested** id as the hit's `id`, not the NVA identifier, or
  Content Studio probably still won't match the stored value (unverified).
- It depends on tasks 3 and 5 and their backfill. Release them together.
- Old Cristin results outside the institution's import won't be in the repo; fall back to a live
  `search/resources?cristin_identifier=`.

**Against Sikt's docs (check before switching):**

- `GET /cristin/funding-sources/{id}` isn't in the migration guide, only the list. Check that
  `/funding-sources/{id}` exists, or filter the list.
- `institution=`, `cristin_identifier=`, `sort=identifier`, `nextSearchAfterResults` and any
  result window limit are documented in the nva-search-api README, which isn't cloned. Read it.
- Keep plain `application/json`. The guide's `version=2024-12-01` simplified responses would change
  `data`, which customers query directly. Note it in task 5's contract.
- No call handles HTTP 429. Honour `Retry-After`, and give each customer a random start minute
  instead of everyone at 03:00.

## Related

- `~/apps/niva/xp-niva/docs/nva-upgrade.md`: what changes in NIVA's site once tasks 5 and 6 are released.
- `~/apps/niva-cvpartner-nva-integration`: NIVA's Flowcase sync, with the same deadline (`plan.md`).
