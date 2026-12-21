# Sanctum — architecture & working notes

Living reference for the app. **Start with [PASSPORT.md](PASSPORT.md)** — a short
map that points to the sections you need — then read those, not the whole file.
This records not just what exists but *why*, and the traps that have already
cost real time.

- **Live:** https://rohanhonrao.github.io/BatClaude/
- **Repo:** `rohanhonrao/BatClaude` (public; contains only app code — never user data)
- **Target device:** a Google Pixel. The phone is the real target, not desktop.

---

## 1. What this is

A private, offline-first personal "super-app" — a PWA installed to the home
screen. All user data lives in the browser's IndexedDB on the device. There is
no backend and no account. Sync is opt-in and scoped to **Hearth** — shared
lists and shared money (sections 8b, 8d). Treasury, Keyring and Strongbox never
leave the device. The network calls are:

| Call | Purpose | What it sends |
|---|---|---|
| GitHub Pages | app files | nothing |
| currency-api (jsdelivr) | FX rates for the converter | a currency code |
| Firebase RTDB | Hearth live sync — **only if opted in** | AES-GCM ciphertext |

### Modules (the hub is the app entry)

| Module (display name) | id | File | State |
|---|---|---|---|
| Treasury | `finance` | `js/app.js` | done — cash-flow ledger, expenses, budgets, accounts, converter |
| Keyring | `passwords` | `js/passwords.js` | done — encrypted vault, biometric-only unlock |
| Strongbox | `docs` | `js/docs.js` | done — encrypted IDs/records, separate passcode vault |
| Hearth | `hearth` | `js/hearth.js` | done — the shared sub-app: one header, two tabs, one sync connection |
| ├ Lists | — | `js/household.js` | done — lists by store, priority, due dates, notes/links (supersedes Grocery) |
| └ Money | — | `js/joint.js` + `js/split.js` | done — shared costs, income-ratio split, settle-up, editable categories, week / month / calendar-year summaries with per-category drill-down |
| Slate | `todos` | `js/todos.js` + `js/when.js` | done — personal tasks, natural-language dates, repeats. **Not shared** |
| Movies / Sports / Stocks | — | — | placeholders, `ready:false` in the registry |

**Alcove** (perfume collection) and **Concerts** (NY/NJ gigs) were built and then
**removed at the user's request** (Dec 2026) — "we'll work on creating a better
one later". Both are recoverable from git, and what they taught is kept in
section 14, so a rebuild does not repeat their mistakes.

Stocks is intended to include a **daily 6am agent** producing buy/sell signals —
not started.

---

## 2. Deploy & update pipeline — read before touching `sw.js`

Push to `main`, GitHub Pages publishes in ~30-90s. Verify with `curl`, never
assume.

### The trap that cost the most time

GitHub Pages serves everything with `Cache-Control: max-age=600`, and
`cache.addAll()` **goes through the browser's HTTP cache**. A new service
worker therefore re-cached *stale bytes* under a new cache name and served them
cache-first indefinitely. Symptom: the user sees **no change at all** across
many version bumps, while local dev (which sends `no-cache`) looks correct.

Fixed in the `sw.js` install handler — keep it this way:

```js
const res = await fetch(new Request(url, { cache: 'reload' }));  // bypass HTTP cache
```

Also: assets are cached **individually**, not via `addAll`. One failed request
used to reject the whole install, leaving the worker inactive and the app pinned
to the previous version forever. And `register()` uses `{ updateViaCache: 'none' }`.

### Every ship must bump BOTH

- `sw.js` — `const CACHE = 'sanctum-vNN'`
- `js/shell.js` — `export const APP_VERSION = 'NN'` (displayed on the hub)

### Getting a stuck device unstuck

1. In-app: **Settings → Check for updates → Refresh** (clears caches, reloads)
2. Or fully close the app and reopen **twice**
3. Never suggest Chrome's "Delete data" — that wipes IndexedDB (their finance
   data and vaults)

---

## 3. File map

```
index.html          shell + global error boundary + stale-cache reset button
sw.js               offline cache (see section 2)
manifest.webmanifest  PWA identity; explicit "id" so Chrome offers reinstall
js/
  shell.js          ENTRY. hub, module registry + mounting, back gesture,
                    install prompt, update banner, settings. Owns APP_VERSION.
  ui.js             toast + bottom sheet + pushNav (history). Single source —
                    modules must NOT reimplement these.
  db.js             IndexedDB wrapper, export/import backup
  util.js           money/date formatting, settings, icon(), seed data
  app.js            TREASURY module (largest file)
  projection.js     cash-flow engine: schedule expansion, ledger, balances
  compute.js        balances/flows with as-of-today cutoffs
  charts.js         dependency-free SVG charts
  csv.js            CSV import/export
  rates.js          FX rates (cached for offline)
  crypto.js         envelope encryption (DEK wrapped by password/recovery/biometric)
  shamir.js         2-of-3 secret sharing for the recovery kit
  vaultlock.js      per-namespace vault used by Strongbox/Keyring
  applock.js        biometric gate for opening the app
  hearth.js         HEARTH shell: shared header, Lists/Money tabs, the single
                    "Share live" sheet, sync started once for every store
  household.js      Hearth's Lists tab
  joint.js          Hearth's Money tab
  todos.js          SLATE module (personal, never synced)
  when.js           SLATE parsing: natural-language dates, repeats, buckets
  passwords.js docs.js  modules
  split.js          JOINT maths: ratios, cent-exact shares, balances,
                    weeks, monthly + calendar-year summaries
                    (fixed/variable, per-category, share vs paid)
```

There are deliberately **no** `scripts/`, `data/` or `img/` directories and no
GitHub Actions workflows: they existed only for Concerts and Alcove (section 14).
If a future module brings any back, remember git does not track empty
directories — a script that writes into a directory whose last file was deleted
must `mkdir` it first.

---

## 4. Shell / module contract

Every module exports exactly two things:

```js
export function setXHubHandler(fn) { ... }   // shell hands back a "return to hub" fn
export async function mountX() { ... }       // render into #app
```

To register a new module in `js/shell.js`:

1. `import { mountX, setXHubHandler } from './x.js'`
2. add an entry to `MODULES` (`{ id, name, icon, desc, ready }`)
3. add a branch in `openModule()`
4. call `setXHubHandler(goHub)` inside `showHub()`
5. add the file to `sw.js` ASSETS, and bump both versions

Modules render into `#app` and use `ui.js` for sheets/toasts. Their header shows
a hub button via `data-hub`.

### Back gesture

`ui.js#pushNav()` pushes one history entry per navigation step (module open,
route change, sheet open). `shell.js#onPopState` pops exactly one: close sheet,
then the module's own back, then hub, then exit. Treasury exposes `financeBack()`
for its sub-routes.

---

## 5. Data layer (`js/db.js`, `DB_VERSION = 8`)

All stores keyed by `id` except `settings` (keyed by `key`).

| Store | Shape |
|---|---|
| `accounts` | id, name, kind (checking/savings/cash), type (legacy), icon, balance (opening), buffer, currency, archived |
| `transactions` | id, type (income/expense/transfer), amount, accountId, toAccountId?, categoryId?, date YYYY-MM-DD, note, createdAt, recurringId?, scheduledFor?, adjustment? |
| `categories` | id, name, type, color, icon, archived |
| `budgets` | id, categoryId, amount (monthly) |
| `recurring` | scheduled items: id, name, type, amount, accountId, toAccountId?, categoryId?, frequency, nextDate, endDate?, paused, day2? |
| `goals`, `holdings` | savings goals; investment holdings |
| `settings` | key/value (currency, name, homeView, cfHorizon, deviceDEK, ...). May still hold inert keys from removed modules — `concertArtists`, `concertsCache`, `alcoveReference`, `alcoveReferenceLocal` — nothing reads them |
| `vault` | passwords: id, blob {iv,ct}, updatedAt |
| `docs` | documents: id, blob {iv,ct}, updatedAt (separate passcode vault) |
| `grocery` | Household items (name kept for continuity): id, listId, order, name, qty, priority 0/1/2, due, note, url, checked, updatedAt |
| `lists` | Household lists, usually a store: id, name, icon, order |
| `jointPeople` | id, name, incomeGross, incomeNet |
| `jointCategories` | id, name, icon, kind fixed/variable, rule ratio/equal |
| `jointExpenses` | id, date, desc, amount, categoryId, payerId, rule, customPct, recurringId? |
| `jointSettlements` | id, date, fromId, toId, amount, note |
| `jointRecurring` | id, name, amount, categoryId, payerId, frequency, nextDate, paused |
| `jointMeta` | single record `id:'config'`: basis gross/net |
| `todos` | id, title, notes, due (ISO or null), priority 0/1/2, done, doneAt, repeat `{unit,interval}`, createdAt, updatedAt — **never synced** |
| `perfumes` | **DORMANT — no module reads it.** Alcove's store, kept on purpose: the user's bottles are still in it on their phone and `exportAll()` backs up every store in the list, so removing the definition would drop them from backups (it would not delete them from the device). Shape: id, name, house, concentration, kind original/dupe, dupeOf (believed), dupeConfirmed, gender, status collected/coveted, notes, sellers[] {name, kind bottle/decant, price, size, url, authenticity, note}, createdAt, updatedAt — never synced. Do not tidy it away; see section 14 |

Which person *this phone* is lives in `settings.jointMe` — **device-local and
never synced**, otherwise both phones would think they were the same person.

Adding a **store** requires bumping `DB_VERSION`. Adding **fields** does not —
prefer optional fields with derived defaults (e.g. `kindOf(account)` derives
`kind` from the legacy `type`, so no migration was needed).

---

## 6. Treasury — the important logic

### Cash-flow ledger (the "wheel")

One screen, one scroller: past, today, and projection sharing a **single running
balance column**. `projection.ledger()` folds all pre-window history into an
opening figure then walks forward, so each row carries the balance *after* it and
the last past row equals today's balance exactly (no seam).

UI specifics that took several attempts — do not regress these:

- The wheel is a **fixed-height container**, sized in JS to exactly the space
  below the readout, so the *page* never scrolls. One scroller only.
- `scroll-snap-type: y mandatory` + `scroll-snap-stop: always` gives the
  "clickety" feel; each newly focused row fires `navigator.vibrate(6)`.
- Spacers must be `(wheelHeight - rowHeight) / 2`, computed in JS. A hard-coded
  percentage leaves rows off-centre from the detent band.
- The carried-forward marker uses the **Today row's shape** (label left, full
  amount right), not the transaction columns.
- Chart, stats and horizon live in a **Summary sheet**, not on the main view.

### Time rules (easy to get wrong)

- `compute.js` (`accountBalance`, `monthlyFlow`, `spendByCategory`) cuts off at
  **today**. Future-dated transactions must never inflate the current balance,
  current-month spend, or budgets.
- `projection.js` is the **only** place future money counts.
- Future-dated *logged* transactions are real projection events — a bug once made
  such money vanish entirely.
- Double-counting is prevented by stamping `recurringId` + `scheduledFor` on a
  transaction posted from a schedule.

### Adding a transaction

The sheet has a **Done / Upcoming** toggle. Upcoming + "Just once" saves a
future-dated transaction; Upcoming + a repeat saves a `recurring` record instead.

---

## 7. Security model (current state)

**Master-password encryption is deliberately DEFERRED.** The app opens straight
to the hub via `crypto.autoUnlock()`, which uses a device key stored beside the
data. That encrypts at rest but is **not** a security boundary — say so plainly,
never oversell it.

Built and parked, ready to switch on:

- `crypto.js` envelope model: a random DEK encrypts data; the DEK is wrapped
  separately by password (PBKDF2), recovery key (HKDF) and biometric (WebAuthn
  PRF). Changing the password only re-wraps the DEK, never re-encrypts data.
- **Recovery decided: 2-of-3 Shamir shares** (`shamir.js`). Any 2 of 3 recover.
  Zero-knowledge, no backdoor.
- `applock.js` — optional biometric gate to *open* the app (a screen lock).
- Keyring and Strongbox each have their own `vaultlock.js` namespace with
  biometric-only unlock.

Still open: **multi-device sync** — needs an E2EE backend; the crypto is
deliberately sync-ready (only ciphertext would move).

---

## 8b. Live sync (`js/sync.js`)

Optional real-time sharing between two phones, used by **Hearth** (both tabs).
`hearth.js` owns the only "Share live" sheet and calls `Sync.start` **once for
every Hearth store**, so pairing covers lists and money together. Neither tab
starts sync itself; each just registers `onHearthRefresh` to say how to redraw.

- **No SDK.** Firebase Realtime Database is driven over plain REST, and its
  `Accept: text/event-stream` endpoint pushes changes, so the app keeps zero
  runtime dependencies and stays offline-capable.
- **End-to-end encrypted.** Every record is AES-256-GCM sealed with a key
  derived (PBKDF2, 120k) from a shared passphrase before upload. The server
  holds `{at, data:{iv,ct}}` and cannot read it. Verified: a pushed payload
  contains no plaintext.
- **Per-record last-write-wins** on `updatedAt`, with **tombstones** for
  deletes — without them the peer re-adds whatever was just deleted.
- A single **pairing code** carries dbUrl + roomId + passphrase, so only one
  person ever touches Firebase. See `SETUP-SYNC.md`.
- `validateDbUrl()` is the only accepted way to check a pasted URL. It exists
  because the obvious check (`/firebase/`) matches the console URL — see the
  gotchas table. Two host shapes are valid: `<instance>.firebaseio.com`
  (us-central1) and `<instance>.<region>.firebasedatabase.app` (everywhere else).
- Security rests on encryption plus an unguessable 22-char room id; there is no
  user auth. Fine for a shopping list, **deliberately not used for the vaults**.

---

## 8c. Joint — Hearth's Money tab (`js/joint.js`, `js/split.js`)

Answers "what do we owe each other?", which is a different question from the
personal Treasury module. They share no data on purpose.

### The maths (`split.js`, unit-tested — 20/20)

- **Integer cents throughout.** Splitting dollars as floats drifts; over months
  of rent that becomes a real disagreement. Shares are derived so they always
  sum *exactly* to the amount: round all but the last, give the last the
  remainder.
- **People are sorted by id before allocating**, so both phones compute an
  identical split. Without this the rounding remainder could land on different
  people and the two devices would disagree about the balance.
- **Ratio** = each person's income over the total, from either gross or
  take-home (`jointMeta.basis`). No income entered yet falls back to an even
  split rather than dividing by zero.
- **Per-expense rules**: `ratio`, `equal`, `payer` (all theirs), `other` (all
  the partner's), `custom` (payer's %). Blank means "use the category default".
- **Net position** = what you paid − your share, with settlements counting like
  payments. With two people the nets mirror exactly, so the UI shows one number.

- `effectiveRule(expense, categories)` resolves which rule applies: the
  expense's own override, else the **category's** default, else income ratio.
  Every share computation must go through it — see the gotchas table.
- `monthlySummary({people, expenses, categories, basis, month})` returns the
  month's `total`, `byKind` (fixed/variable), per-person `share` **and** `paid`,
  and a per-category breakdown carrying each person's share. Share and paid are
  deliberately both reported: share is what you owe, paid is what left your
  account, and the gap is what settling up moves.
- `monthKey` / `inMonth` / `shiftMonth` / `monthsWithActivity` handle the month
  cycle. `shiftMonth` does the arithmetic on the key rather than via `Date`, so
  it can't be moved by a timezone.

### Behaviour worth preserving

- **Settle-up is essential**, not a nicety: without it the balance grows forever
  and stops meaning anything.
- Fixed costs are **scheduled items that post themselves** on their due date
  (`materialiseRecurring`), capped at 24 catch-up periods so a long gap can't
  spin.
- **Categories are fully user-editable** — add, rename, re-icon, switch
  fixed/variable, change the default split rule, delete. `categoryEditor()` with
  no argument creates one. Deletion is guarded three ways: refused if any
  expense **or** any scheduled item still points at the category (either would
  leave a dangling `categoryId`), and refused for the last remaining category
  because `expenseSheet` falls back to `cats[0]`. Names must be unique,
  case-insensitively. Icons come from `CAT_ICONS`, all of which must exist in
  the bundled Tabler font — a name that isn't there renders as a blank square.
- **Add expense sits at the top**, under the balance and beside Settle up (alone
  when square). It used to follow the expense list, so in Month or Year it was
  below the entire summary *and* every expense — the most frequent action was
  the hardest to reach. The header is not sticky, so a header button would have
  scrolled away just the same.
- **Tapping a category in any summary — Week, Month or Year — opens every
  expense in that category for that period** (`categorySheet`), with the
  category's total and each person's share and paid. Week gained the same
  total / people / category breakdown as month and year so it has something to
  tap; it is Monday–Sunday, matching the weekly cycle.
- **`period()` is the one definition of "what is in view".** The expense list,
  the summary and the drill-down all filter through it, and the drill-down keys
  categories with the same `categoryId || '_none'` rule `periodSummary` groups
  by. So a category's drill-down can never list a different set of expenses
  than the one its total was built from — including an expense whose category
  was deleted, which lands under "Uncategorised" in both places.
- Editing an expense from inside a drill-down returns **to that list**, not all
  the way out: `expenseSheet(existing, onDone)` re-opens via `onDone` in place
  rather than calling `closeSheet()` first, which would hit the popstate race in
  the gotchas table.
- **Month and year summaries share one code path.** `periodSummary()` takes a
  `match` predicate; `monthlySummary()` and `yearSummary()` are both thin
  wrappers, so the two views can never disagree about what a category cost or
  who carried it. `yearSummary` additionally returns all **twelve** months —
  including empty ones, so the shape of the year reads correctly — and the Year
  tab renders those as a strip you can tap to open a month.
- The year is **January to December**, with no fiscal-year offset. The user was
  explicit about this.
- Both views report **share and paid separately** per person. They are different
  numbers and the gap between them is what settling up moves; it is *not* the
  running balance, which spans every period.
- Percentages in the header are derived (round the first, subtract for the
  rest) so they read as 100 — rounding each independently showed "53% / 48%".
- Joint reuses the **same encrypted sync room as Household**; pairing once
  covers both.
- The **first-run setup screen offers "Join with a pairing code"**. Without it the
  second phone would enter both people again and end up with two disconnected
  datasets; the screen says so explicitly.

---

## 8d. Hearth — the shared sub-app (`js/hearth.js`)

Household and Joint were separate modules, but from the user's side they are one
thing: the stuff two people run together. They already shared a single encrypted
sync room, so keeping them apart meant two pairing screens for one connection and
two places to look. Hearth merges them behind one header with two tabs.

- **Hearth owns** the header, the Lists/Money tab switch, the hub button, the
  single `shareSheet()`, and sync. `household.js` and `joint.js` keep their own
  logic and render their own bodies.
- Each tab calls `hearthHeader(active, actions)` for its header and
  `bindHearthHeader(root)` to wire it. `actions` is that tab's own header button
  (manage lists / settings); the sharing button is common and doubles as the
  live indicator (`.header-btn.live`).
- **Sync starts once, for `ALL_STORES`**, in `mountHearth()`. A tab registers
  `onHearthRefresh(fn)` so a push from the other phone redraws whichever tab is
  open, without either tab knowing about the other.
- The active tab is remembered in `settings.hearthTab` (device-local).
- `hearth.js` imports `household.js`/`joint.js` and they import back — a
  deliberate ES-module cycle. It is safe **only** because nothing is used at
  module top level; if you ever hoist a `hearthHeader(...)` call or read
  `ALL_STORES` at load time, it will throw on a TDZ error.

---

## 8e. Slate — personal tasks (`js/todos.js`, `js/when.js`)

Personal tasks. **Deliberately not shared** — no sync, no pairing, nothing
leaves the device. Hearth is where shared things live; keeping the two apart is
the whole point of having both.

The bet is that a to-do app lives or dies on capture speed, so the surface is
one text box that understands dates and priority, and everything else is
optional editing afterwards.

### Parsing (`when.js`, pure and unit-tested — 14/14)

`parseWhen(text, todayISO)` returns `{title, due, repeat, priority}`. Rules are
ordered longest-first so "next friday" beats "friday" and "every other week"
beats "every week". Repeats are checked before one-off dates, because
"every friday" is a repeat and not a date.

**The rule that matters: a phrase is only consumed if it is unambiguous.**
Silently eating part of someone's title is worse than making them set a date by
hand. A bare weekday is the one genuinely ambiguous token, so it is only taken
when introduced by on/by/due or when it ends the line, and never when glued to
more characters. That is what keeps `read Friday Night Lights` and
`monday.com subscription` intact — both were broken before the guard.

Priority comes from `!` / `!!` anywhere in the line.

The quick-add box shows a **live preview** of the parse before committing, so
the behaviour is never a surprise after the fact.

### Behaviour worth preserving

- **Ticking a repeating task rolls it forward, it does not complete it.**
  `nextDue()` advances from the due date so a weekly task keeps its weekday,
  but skips past today in a loop — a task ignored for a month comes back
  tomorrow rather than firing a month of missed occurrences.
- Tasks are grouped by **when they are due** (overdue / today / tomorrow / this
  week / later / no date), not by folder. The useful question is "what needs
  doing now", not "where did I file this".
- `addMonthsISO` clamps to the end of a shorter month, so a monthly task set on
  the 31st does not skip February.
- All date maths is on `YYYY-MM-DD` strings via local-midnight `Date`s, so a
  timezone can never shift a due date.

---

## 9. Design system (`css/styles.css`)

- **Near-monochrome by design.** Platinum/ivory accent `--accent: #E9E4DA` on
  near-black `--bg: #0A0A0B`. Colour is reserved for meaning (green/red money,
  amber warnings). `--gold` remains as an alias to `--accent` so older inline
  styles keep working.
- **Fonts bundled offline** in `/fonts`: Inter for UI and all numbers; **Cinzel**
  for the wordmark and page headers only. Cinzel is a capitals face and reads
  badly in mixed case, so lock/setup prompts stay in Inter.
- Page headers uppercase, tracked `0.11em`; the SANCTUM wordmark `0.2em`.
- Icons: **Tabler webfont**, bundled. `util.icon()` renders `ti-*` names and
  still falls back to legacy emoji stored in older records.
- Numbers use tabular figures everywhere.

---

## 10. Testing — how to actually verify

There is **no Node, npm, or Python on this machine.** Two techniques:

### Pure logic: Windows JScript (`cscript //Nologo //E:JScript`)

Strip `export`, concatenate with a test file, run. ES3 limits apply: no arrow
functions, `let`/`const`, default params, `for...of`, `Map`, `JSON`, or trailing
commas — a small shim plus `perl` to strip trailing commas handles most of it.
This has caught real bugs: month-end rollover, vanishing money, and the
opening-balance invariants.

### UI: the in-app browser

`mcp__Claude_Browser__preview_start {name:"batvault"}` then `javascript_tool`,
`get_page_text`, `read_console_messages`, `computer{action:"screenshot"}`.

Rules learned the hard way:

- **Resize to `mobile` (375x812) before judging layout.** Desktop width hides
  real problems; one layout bug survived three rounds because of this.
- **Take a screenshot — do not measure coordinates.** "Columns aligned" was
  technically true while the row looked cramped and clipped.
- The preview does **not** fire scroll events for programmatic scrolling —
  dispatch `new Event('scroll')` manually.
- Clear the SW and caches and reload **twice** to see fresh code locally.
- Tool names are `mcp__Claude_Browser__*`. `preview_eval` / `preview_screenshot`
  do not exist; a failure there is not an outage.

---

## 11. Gotchas already paid for

| Symptom | Cause |
|---|---|
| Updates never reach the phone | HTTP cache poisoning the SW cache (section 2) |
| `position: sticky` silently broken | an ancestor animating `transform` creates a containing block; entry animations are opacity-only now |
| Rows off-centre in the wheel | percentage spacers instead of `(H - rowH)/2` |
| Balance wrong, or money vanishing | future-dated rows counted (or not) in the wrong engine (section 6) |
| Blank screen, or every `db` call hangs forever | an IndexedDB version upgrade blocked by **another open tab** still holding the old version. Bit again when `DB_VERSION` went 6 → 7 for `todos`: the module mounted but never rendered, with no console error. Close every other tab on the origin before testing a version bump |
| Install option missing in Chrome | a stale WebAPK still registered; removing the home-screen icon does not uninstall it |
| A new setting's default appears to be ignored | a value already saved in `settings` wins over the code default. Changing a default needs a one-time migration flag stored in `settings` (Concerts used one to move users from LA to NY/NJ), not just a new fallback |
| A category set to 50/50 still split by income | choosing "Category default" stores `rule: ''` on the expense. `''` is not `undefined`, so `shareOf`'s default parameter never fired and it fell through to income ratio. The expense form's live preview resolved the category rule, so it previewed 50/50 and settled by income. Always resolve through `Split.effectiveRule` |
| Sharing set up but nothing ever syncs | the Firebase **console** URL was pasted instead of the database URL. The old guard only tested for the string "firebase", which `console.firebase.google.com` contains, so a dead connection was created silently. `Sync.validateDbUrl` now requires a `firebaseio.com` / `firebasedatabase.app` host and no path |
| Home-screen logo cropped | the maskable icon was drawn to the web spec's safe circle (radius 0.4·S). Android's adaptive icon only guarantees the centre 72 of 108dp — radius ≈0.33·S. The arch's corners sat at 0.36·S, inside the spec but inside the crop band too. Fit the mark's **diagonal** within 0.30·S |
| A sheet reopened after closing vanishes instantly | `closeSheet()` pops history asynchronously; the pending popstate then closes the *replacement* sheet. `openSheet()` already swaps content in place — never close first |

---

## 12. Decisions log

- **PWA, not native** — no Node/Python locally, zero build step, instant deploy.
- **On-device only** — no accounts, no servers. Backup is JSON/CSV export.
- **USD default**, INR and others selectable; live converter included.
- **Cash flow uses scheduled items only.** No estimates, nothing invented — the
  user explicitly rejected auto-estimating variable spend.
- **Identity:** BatVault became **Sanctum**; all bat references removed. The logo
  is a minimal pointed arch, a single stroke, defined as `ARCH_D` in `shell.js`
  and mirrored by a PowerShell/System.Drawing script for the PNGs.
- **Activity tab** is now largely redundant beside the ledger. The user is
  deciding what it should become — leave it alone until then.
- **Joint splits everything by income ratio**, including variable costs. The
  user's opening brief said variable would be 50/50, then chose ratio-for-all
  when asked directly; the later answer stands. The rule lives on the
  *category*, so flipping Groceries back to 50/50 is two taps, not a rebuild.
- **Both gross and take-home are stored**, with a switch for which drives the
  split. Take-home is the default because deductions can make gross a poor
  proxy for who can actually afford what.
- **"Take-home" means net pay *plus* pre-tax retirement contributions**, by the
  user's choice (Aug 2026). Pure net pay would make whoever saves more into
  retirement look poorer and hand them a smaller share of the rent, which they
  judged unfair. The field therefore will not match the net line on a payslip —
  the person editor says so, so nobody "corrects" it later.
- **Weekly cadence** for reviewing, but the balance is continuous and settled
  on demand — money that crosses a week boundary is never stranded.
- **Module names are rooms and objects in a house, not job descriptions**
  (Aug 2026). Hearth set the pattern and the user liked it; "Finance",
  "Passwords", "Documents" and "To-do" were job descriptions and felt generic
  beside it. Now **Treasury, Keyring, Strongbox, Slate, Hearth**, under
  **Sanctum** — a sanctum being a private inner room, which the arch mark and
  Cinzel already implied. If the placeholders are ever built, the same register
  suggests Marquee / Terrace / Exchange. (Alcove, the perfume module, was named
  in the same register — the recess a collection sits in — before it was removed.)
  **The names are display strings only.** Module ids (`finance`, `passwords`,
  `docs`, `todos`), store names and function names are unchanged, so renaming
  cost no migration. Do not "tidy" the ids to match the names — that *would*
  be a migration, and `settings` keys like `jointMe` reference nothing else.
- Joint is **for two people**. `split.js` mostly generalises, but
  `balanceBetween` assumes two; adding a third person means a settlement graph.
- **Household and Joint merged into Hearth**, one sub-app with Lists and Money
  tabs. They were always the same thing to the user — what the two of them run
  together — and they already shared one sync room, so two pairing screens for
  one connection was a bug waiting to happen. Named by Claude at the user's
  invitation; easy to rename (the string lives in `hearthHeader` and the
  `MODULES` entry).
- **Icon geometry targets Android, not the spec.** See the gotchas table: the
  maskable mark is sized to the adaptive icon's real safe zone, which is tighter
  than what the maskable spec promises.
- **Alcove and Concerts were removed** (20 Dec 2026), at the user's request:
  "trash the Alcove and Concerts module. We'll work on creating a better one
  later." Not a verdict that the ideas were wrong — a decision to rebuild them
  properly rather than keep patching. Everything was deleted from the app *and*
  its supporting machinery (scripts, data, images, the six-hourly concert
  workflow), but the **`perfumes` store was kept** so the user's bottles survive
  on their phone and in backups. Recoverable from git at `2cc1a00`. The lessons
  are preserved in section 14; **read it before rebuilding either module.**
- **Four flat agents, not an org chart** (20 Dec 2026). Work in this repo is
  split across **Lucius** (apps, this repo's code and docs), **Alfred**
  (personal ops), **Oracle** (job search) and **Gordon** (money and records),
  defined in `.claude/agents/`. The user chose peers over a chief-of-staff
  router, and no handoff files, because routing and coordination cost tokens.
  Each agent reads only its own file; the root `CLAUDE.md` is deliberately
  short because every agent loads it. This file's rules (docs, shipping,
  verification) moved into `lucius.md`. `.claude/settings.json` makes Lucius the
  default agent here so ordinary sessions behave as before. **Personal data for
  Alfred, Oracle and Gordon goes in `private/` (gitignored)** — the repo is
  served by Pages, so anything committed is potentially public. **`private/`
  is backed up to Google Drive** (Drive for Desktop, "Computers" → My Laptop),
  Gordon's folder included, by the user's choice. This is separate from the
  app: **Sanctum itself still sends nothing to Drive** and the §1 network-calls
  table is unchanged. Local is the source of truth; keep account numbers and
  tax IDs out of Gordon's files.
- **`PASSPORT.md` is the entry point for Lucius** (20 Dec 2026): a ~120-line map
  (identity, modules, non-negotiables, which section to open, history, open
  threads) so a session reads that instead of this whole file. It deliberately
  holds no detail of its own — it points here — so it can't drift far; updating
  it is a Rule 1 row in `lucius.md`.

---

## 13. House style

See [CLAUDE.md](CLAUDE.md) for the working agreement. In short:

- **Docs ship in the same commit as the code.** The user has asked never to
  have to request this again; treat a change with stale docs as unfinished.
- Verify before claiming. Say plainly when something is unverified.
- Never invent data (times, prices, bios) — omit the field.
- Bump both versions on every ship and confirm live with `curl`.
- Commit messages explain the *why*, including bugs found while verifying.

---

## 14. Removed modules — and what they left behind

**Alcove** (perfume collection) and **Concerts** (NY/NJ gigs) were removed on
20 Dec 2026 at the user's request, to be rebuilt better later. This section
exists so that rebuild starts from what was learned, not from scratch.

### Getting them back

Everything is in git. `2cc1a00` is the last human commit with both modules
intact; the 237 commits after it are only the concert bot refreshing
`data/concerts-nynj.json` and `data/artists.json`.

```bash
git show 2cc1a00:js/alcove.js                 # read one file
git checkout 2cc1a00 -- js/alcove.js img/perfumes data/perfumes.json   # restore
```

Restoring means re-doing the wiring that was removed: the `shell.js` import,
`MODULES` entry, `setXHubHandler` call and `openModule` branch; the `sw.js`
precache entries (and a `CACHE` bump); and the CSS blocks. Read the old
`shell.js` diff for the exact lines. A restored `sw.js` that lists a missing file
fails `cache.addAll()` and **bricks updates** (section 2) — check every entry.

### What is still on the user's phone

Nothing was deleted from the device. Removing code never touches IndexedDB.

- **`perfumes` store** — their bottles. Deliberately still in `db.js`, so backups
  still include it and a rebuilt module finds its data (section 5).
- Inert `settings` keys: `concertArtists`, `concertsCache`, `alcoveReference`,
  `alcoveReferenceLocal`. Nothing reads them.
- On GitHub: the `alcove` label and issues #1–#6 (all closed) remain.

### What Concerts was

Browser-side scraping is impossible (Bandsintown and Ticketmaster both fail
CORS from a page), so a GitHub Action compiled Songkick listings into a
same-origin JSON file every six hours. Songkick blocks the Actions runner's IP
after about five pages, so coverage was built across runs with saved `cursors`
rather than in one crawl. Regions were the New York and Jersey City metros; South
Jersey sits under Songkick's *Philadelphia* metro and was never covered. The
window ran from today to the end of the third month ahead. Details for followed
artists were looked up (MusicBrainz as the fallback) and cached in `artists.json`,
rechecked every 45 days. The Anthropic cloud-agent route was abandoned because it
needs the user to connect their own GitHub account.

**Lessons that outlive it:**

- **A job meant to run on its own needs a cron.** The workflow was
  `workflow_dispatch` only, so it ran when someone pressed a button and sat five
  weeks stale before anyone noticed.
- **Commit every file the job writes.** It committed the listings but not
  `artists.json`, so each run re-fetched every artist and the 45-day recheck never
  applied.
- **A sanity floor is not a regression guard.** A check of "at least 20 results"
  let a throttled crawl overwrite 258 listings with 89. Compare against what was
  there before.
- **Include progress state in the change signature.** A run that found nothing
  new exited before writing and never advanced its cursor, so it retried the same
  page for ever.
- **Git does not track empty directories.** Deleting the last file in `data/`
  meant a fresh checkout had no `data/`, and the next script died with ENOENT.
- **A blocked scraper is not a slow one.** Backoff did nothing; the same pages
  returned 200 from a home connection. Spread work across runs, do not wait longer.

### What Alcove was

Two shelves — **Collected** and **Coveted**, no combined view — rendered as a
three-across grid of bottle photographs rather than a list. Adding a bottle
asked for exactly three things: name, house, shelf. Wear, original-or-dupe,
dupe-of, notes and where to buy were meant to arrive from research, not typing.
A reference file (`data/perfumes.json`) was seeded by house and matched against
what the user typed; anything unmatched could be requested as a pre-filled GitHub
issue that a session with repo access answered by committing to the file.

Two rules ran through it, and a rebuild should keep both: **a dupe claim is
community consensus, attributed to a source and never stated as fact**, and
**the app never asserts that a seller is authentic** — it only records the
judgement the user made. Best price was computed from user-entered prices only,
excluded suspect sellers, and preferred a verified seller over a cheaper
unchecked one.

**Lessons that outlive it:**

- **Tolerant matching may drop filler, never content.** `EDP`, punctuation and a
  repeated house name do not identify a product; `Black`, `Elixir`, `Qahwa`,
  `Him` and `Her` do. A prefix match guarded by "only if exactly one candidate
  qualifies" looks safe and is not — the guard fires only when the library holds
  the longer name. Rasasi lists 39 bottles starting "Hawas", so `Hawas Black`,
  `Hawas Fire` and `Hawas Elixir` all came back as plain `Hawas`, wearing its
  photo, price and dupe claim. Match exact key or nothing; put genuine alternate
  names in the data (`aka`) where they are deliberate and show in a diff. A miss
  costs a placeholder; a wrong match costs trust in every field.
- **Derived data written onto a record needs an invalidation path, not just a
  write path.** Research was copied onto each bottle. Fixing the matcher did not
  fix the records it had already poisoned, because the fill only wrote blanks.
  Track which fields a machine set (`fromResearch`) so they can be retracted
  without touching anything the user typed.
- **Make "missing" visible.** The placeholder monogram looked deliberate, so
  "no data", "lookup failed" and "working as designed" were indistinguishable —
  that hid a broken matcher across two rounds of "where are my photos?". A
  fallback chain is only as good as its middle rung: after adding one, assert
  that something actually reaches it. (The reference file shipped with no image
  URLs at all and the photo path was dead for a week.)
- **When two layers disagree, compare freshness.** A one-off pasted entry
  shadowed a better one that later landed in the repo, for good, with no error.
  Prefer the newer `checkedAt`; let the local layer win only ties.
- **A field nothing renders is a bug.** Aghori's price was stored in rupees and
  displayed nowhere until someone looked.
- **Keep "covered" apart from "requested".** The reference file's `houses` list
  mixed researched houses with ones the user merely named, which read as
  coverage that did not exist.
- **Nothing watches an issue label.** There was no bot behind it. Filing an
  issue queued work for the next session; say so, rather than implying a queue
  is draining. Automating it needs the Claude GitHub App, which only the user
  can install.
- **If a step exists only because the machine could not carry the data across,
  it is the machine's bug, not the user's job.** The user rejected a
  copy-prompt-and-paste-into-the-phone flow outright. The fix was to stop
  researching bottle by bottle and seed the library by house, once, in the repo.

**Photographs.** Catalogue shots arrive on white paper, which looks cheap on a
near-black page. The fix was to key them onto the app's own ground and bake it
into the JPEGs (transparent PNGs run to megabytes; the app is offline-first and
has no light theme). Method: a flood fill seeded from the border across
near-white neutral pixels, so a white label *inside* the bottle survives; then a
morphological close plus a per-row span fill for clear glass, which really is the
same 255 as the paper behind it and defeats any threshold; then un-mix the
anti-aliased edge so no white halo remains. A source with a soft drop shadow
cannot be fixed by a threshold — crop it out at the source. The tool was
`scripts/darken-bottle-shots.ps1` (inline C#; a per-pixel PowerShell loop over
the set took minutes). It is in git at `2cc1a00`.

**Look at the output.** Every defect in that pipeline — holes through crystal,
a halo from a shadow, a background face caught in a crop — was found by opening
the image, not by reasoning about the code.
