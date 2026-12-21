# Sanctum — passport

**State as of v60 (20 Dec 2026).** Read this first. It is a map, not the
reference: every claim points to the `ARCHITECTURE.md` section that holds the
detail. Open only the sections your task touches — the full file is long.

## Identity

A private, offline-first personal "super-app" — a PWA on the user's Google
Pixel (the phone is the real target, not desktop). Formerly BatVault. Vanilla ES
modules, no build step, no dependencies, no backend, no accounts. Data lives in
the browser's IndexedDB (`DB_VERSION = 8`).

- **Live:** https://rohanhonrao.github.io/BatClaude/ — GitHub Pages from `main`.
- **Repo is public.** App code only. Never commit user data (§1).
- **No Node/npm/Python on this machine.** `gh` is installed and authenticated.
- **Only three network calls:** GitHub Pages (nothing sent), currency-api (a
  currency code), Firebase RTDB for Hearth sync **only if opted in** (ciphertext). §1.

## Modules

Display names are the room-and-object register (Sanctum is the building).
**Ids differ from names and must not be "tidied"** — it would be a migration. §12.

| Name | id | Files | Shared? | State |
|---|---|---|---|---|
| Treasury | `finance` | `app.js`, `projection.js`, `compute.js` | never | done |
| Keyring | `passwords` | `passwords.js`, `vaultlock.js` | never | done |
| Strongbox | `docs` | `docs.js`, `vaultlock.js` | never | done |
| Hearth (Lists + Money) | `hearth` | `hearth.js`, `household.js`, `joint.js`, `split.js`, `sync.js` | **only this** | done |
| Slate | `todos` | `todos.js`, `when.js` | never | done |
| Movies / Sports / Stocks | — | — | — | placeholders (`ready:false`) |

Entry is `js/shell.js` (hub, registry, back gesture, `APP_VERSION`). Shared
toast/sheet/history live in `js/ui.js` only. Module contract: §4.

## Non-negotiables

1. **Every ship bumps both** `CACHE` in `sw.js` **and** `APP_VERSION` in
   `js/shell.js`, then is confirmed live with `curl`. Never remove
   `cache: 'reload'` in the SW install — updates silently stop reaching the phone. §2
2. **New store ⇒ bump `DB_VERSION`.** New fields don't — make them optional. §5
3. **Future money is counted only in `projection.js`.** `compute.js` cuts off at
   today. §6
4. **Shares go through `Split.effectiveRule`.** Integer cents; people sorted by
   id before allocating. §8c, §11
5. **Never `closeSheet()` then `openSheet()`** — popstate closes the new sheet. §11
6. **Treasury, Keyring and Strongbox never leave the device.** Sync is
   Hearth-only; Slate is deliberately unshared. Don't extend sharing unasked. §1, §8b
7. **Master-password encryption is deferred.** Don't oversell the at-rest
   encryption — say plainly it isn't a security boundary. §7
8. **Keep the `perfumes` store** (dormant; the user's bottles). §5, §14
9. **Dates are `YYYY-MM-DD` strings**, never timezone-sensitive `Date` maths. §8e
10. **Never invent data.** Omit the field rather than guess.

## Open the right section

| If you're touching… | Read |
|---|---|
| `sw.js`, versions, "update didn't arrive" | §2 |
| Adding a module | §4 |
| A store or field | §5 |
| Cash-flow, balances, ledger UI | §6 |
| Vaults, crypto, recovery | §7 |
| Sync, Firebase, pairing | §8b + `SETUP-SYNC.md` |
| Hearth Money / splits | §8c, §8d |
| Slate, dates | §8e |
| CSS, fonts, icons | §9 |
| Testing | §10 |
| Something odd | §11 gotchas table first |
| "Why is it like that?" | §12 decisions log |
| Rebuilding Alcove or Concerts | §14 — read it first |

## How to verify

- Pure logic: `cscript //Nologo //E:JScript` (ES3 limits). §10
- UI: `preview_start {name:"batvault"}` (port 4599), **resize to 375x812 and
  screenshot** before judging layout. Don't measure coordinates.
- Bumping `DB_VERSION` locally hangs if another tab on the origin is open. §11
- Say plainly what is unverified.

## How we got here

1. **Treasury first:** cash flow, expenses, scheduled items, then the single
   snapping ledger "wheel" with one running balance.
2. **Rebrand** BatVault → Sanctum, full redesign (near-monochrome platinum on
   near-black, Cinzel headers, Inter numbers, Tabler icons). §9
3. **Updates never reached the phone** — HTTP cache poisoned the SW cache.
   Fixed; it is the costliest bug so far. §2
4. **Keyring and Strongbox**, biometric app lock, back gesture.
5. **Household** (replaced Grocery) with live E2EE sync; **Joint** (shared
   money); merged into **Hearth**. Firebase is set up and both phones paired.
6. **Slate** added; modules renamed to the house register.
7. **Alcove and Concerts** built, then **removed 20 Dec 2026** at the user's
   request ("we'll work on creating a better one later"). Restore point `2cc1a00`;
   app is v60. Their lessons are in §14.
8. **Agent split** (Dec 2026): Lucius builds apps; Alfred, Oracle and Gordon
   handle other parts of the user's life. They are flat peers. **Lucius never
   touches `private/`.**

## Open threads

- **Master-password encryption:** designed (2-of-3 Shamir), parked in code.
  The biggest remaining security gap; the user knows. §7
- **Alcove / Concerts rebuild:** wanted "better", no plan yet. §14
- **Movies / Sports placeholders:** not started.
- **Stocks:** §1 mentions a planned daily agent producing buy/sell signals. The
  user asked for daily picks and it was declined (not a licensed advisor); a
  plan/tracker/journal was offered instead. **Do not build signals; ask first.**
- **Activity tab:** the user is deciding what it should become — leave it alone. §12

## The user, for building

- Wants bespoke, polished, private tools — dislikes generic free finance apps.
- "The machine carries the data, not the user": no copy-and-paste relay flows.
- Docs ship in the same commit as the change; they asked never to have to say so again.
- Names things in the house register; matches new module ids to display names.
