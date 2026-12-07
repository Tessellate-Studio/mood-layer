# Security — disposition log

Dependency alerts and security findings are triaged per the shared policy in
`forge/standards/security-triage.md` (forge plugin). Each triaged item gets a row
here: date → alert → disposition (fix / accept / not-applicable) → why.

Privacy posture of this app (context for triage): **local-only, with TWO
sanctioned exceptions** (the circle relay, and opt-in crash reports — both
reviewed below). All user data (emotion check-ins, journal text) stays
on-device in AsyncStorage. No accounts, no analytics. Any dependency or change
that would move emotional data off the device is a security/privacy finding by
definition — see the hard rules in `CLAUDE.md`. A **third exception is
proposed but not yet decided** — see "Usage analytics" below; until the user
explicitly accepts it, the posture above still reads as two, and any PR that
starts sending events off-device ahead of that decision is a finding.

## Crash reports — sanctioned exception #2 (privacy review, 2026-08-13)

User-decided 2026-08-13, invoking the hard rule's own escape hatch ("until the
user explicitly decides otherwise, then tracker + a privacy review"). Full
reasoning and the rejected alternative (a local-only crash journal):
`memory/decisions/adr-001-crash-reporting.md`.

- **Off by default, opt-in only.** `settingsStore.crashReportingEnabled`
  starts `false`; only the Settings toggle flips it. Off = the SDK never
  initializes; turning it off closes the client immediately, not next launch.
- **What leaves the phone (when on):** error type, message, stack trace, the
  navigation trail as bare route names, and diagnostic device/OS/app contexts.
  The shape of a failure.
- **What never leaves, enforced in code:** `user` (no ids), IP
  (`sendDefaultPii: false`), `request` (urls/headers — the relay bearer token
  lives there), `extra`, `contexts.state` (a zustand dump would be the entire
  journal), `server_name`, and every non-navigation breadcrumb — console and
  network crumbs dropped outright, navigation crumbs keep the route name and
  lose their params. Tracing, screenshots, view-hierarchy capture: all off.
- **CORRECTION (2026-08-17), found by testing on a real device.** The
  scrubbing claim above was true only for JS errors. A NATIVE crash is sent
  by the Android/iOS SDK without passing through the JS layer, so
  `beforeSend`/`scrubEvent` never ran on it — and a forced native crash
  reached Sentry (issue MOOD-LAYER-1) carrying `user.id` and `user.geo`
  (city-level, derived from the request IP). Every unit test passed while
  that was shipping. **Fixed** by `enableNativeCrashHandling: false`, so
  every event Sentry can receive is a JS event and therefore scrubbed;
  native-only failures (OOM, ANR, native-module crashes) are consequently
  NOT reported, which is the accepted trade (ADR-001). Regression row 16.
- **ACCEPTED RESIDUAL — city-level geolocation (`user.geo`).** Sentry derives
  it from the request IP inside its own ingest pipeline, and every available
  control was tried and empirically failed to remove it, each verified against
  a real delivered event:
  1. `sendDefaultPii: false` in the SDK — geo still present.
  2. **Prevent Storing of IP Addresses** (org + project) — geo still present;
     the raw IP is dropped but the geography already derived from it is not.
  3. An Advanced Data Scrubbing rule on `$user.geo` — geo still present
     (event `431cb420…`, 2026-08-19). Scrubbing rules run against the event
     **as the SDK submitted it**, and `user.geo` does not exist at that
     point — the ingest pipeline adds it afterwards. A rule cannot remove a
     field that is not there yet.

  **Disposition: accepted.** What ships is country + city, on an opt-in-only
  channel, with no user id, no IP stored, and no device id. City-level
  coarseness is what most crash reporters emit by default. If this ever needs
  to be zero, the remaining routes are a Sentry support request or a
  self-hosted Relay in front of ingest — neither justified at this stage.
  **Do not re-state in any doc that geo is stripped: it is not.**
- **Enforcement is tests, not config claims:**
  `src/__tests__/crashReporting.test.ts` asserts each line above. A regression
  there breaks this review, loudly.
- **Trust boundary:** Sentry (org `bot-h0`, EU region) receives the scrubbed
  events. No DSN configured → the code is inert, so any build without
  `EXPO_PUBLIC_SENTRY_DSN` behaves exactly as before this change.
- **Expo Go:** skipped entirely (native module; importing it there is the
  import-time crash class that red-screened the v1 launch).
- **Residual risk (accepted):** an error message interpolating user text would
  ship that text inside `exception.value`. No code does this today; scrub at
  the throw site if one is added — a scrubber cannot tell which substring is
  a feeling.
- **Play Store:** needs a "Crash logs — optional" data-safety entry when the
  listing is filled in (mood-layer#134).

## Usage analytics — PROPOSED, not yet a sanctioned exception (scoped 2026-08-26)

Not decided. Scoped in response to the user wanting to know which
features/moods are most used and whether the app is understandable enough to
avoid silent abandonment. Full reasoning, tool comparison, and rejected wider
scope: `memory/decisions/adr-002-usage-analytics.md`.

Recorded here now, ahead of a decision, so a future security sweep doesn't
mistake a stray analytics dependency for something already reviewed — it
isn't. Do **not** treat this section as authorization to send events
off-device; treat the "TWO sanctioned exceptions" line above as still
accurate until ADR-002's status changes from "proposed" to "accepted."

**Proposed shape**, narrower than the literal ask because the literal ask
(which *moods*) is the exact data class this app promises never leaves the
device:
- Event-level only — screen views, feature taps, session starts, onboarding
  step/completion — enum-only properties, never a mood word, intensity,
  journal/reflection text, or any free-form string.
- No persistent per-user or per-device identifier; no account; anonymous
  session-scoped id only, discarded on app close.
- Off by default, one Settings toggle, same three-gate shape as crash
  reporting (consent / Expo Go guard / allowlist enforced in code + tests).
- Tool TBD (Aptabase vs. self-hosted or EU-hosted PostHog) — see ADR-002 for
  the comparison; either choice must have autocapture/session-replay/heatmaps
  verifiably off before this section can be marked accepted.

## Circle relay — the sanctioned exception (privacy review, 2026-07-18)

User-decided 2026-07-18: circle sharing may deliver app-to-app through a relay.
The trust boundary, reviewed before code ([the BACKLOG P0 entry](https://github.com/Tessellate-Studio/mood-layer/blob/a6516bf/BACKLOG.md#L22-L39)):

- **What leaves the phone:** ONLY the gated weekly summary string — the same
  text "Share this week" hands to the OS share sheet (`shareSummary`, gated by
  the person's `sees` level). Never check-ins, notes, reflections, or the
  vocabulary of a specific day.
- **Encrypted before transit:** sealed on-device with `nacl.box` (tweetnacl)
  to the recipient's public key. The relay stores an opaque `{nonce, box}`.
- **Send-and-forget server:** Supabase edge function `moodlayer-relay`
  (alate project, dedicated `moodlayer` schema — NOT exposed via PostgREST;
  the function talks to Postgres directly). Deployed with `verify_jwt` **OFF**
  — the per-pairing bearer tokens below are the auth, so a redeploy that turns
  it back on locks every paired device out. Rows delete on fetch; unclaimed
  invites expire at 48 h, unfetched messages at 14 days (inline sweeps).
- **Identity:** device keypair in the OS secure store (`expo-secure-store`);
  pairing = QR/link invite handshake; auth = relay-minted per-pairing bearer
  tokens. No emails, phone numbers, or accounts anywhere.
- **Revocation:** unpair (either side) deletes the pairing server-side and
  cascades pending messages; removing a person locally also drops their
  pairing and received statuses.
- **Automation (phase 2, 2026-07-18):** scheduled sends do NOT move where
  anything happens — a periodic on-device background task (WorkManager)
  builds and seals the same gated summary on the phone at the cadence the
  user set per person (evening / weekly), and the same wake pulls the inbox,
  raising a local notification that names WHO arrived, never what. No push
  infrastructure; no new server knowledge.
- **Residual risks accepted:** relay metadata (pairing ids, message timing,
  blob sizes) is visible to the server operator (the user themselves);
  tokens live in AsyncStorage alongside other app state.

| Date | Alert / finding | Disposition | Why |
|---|---|---|---|
| 2026-07-18 | Circle relay moves a summary off-device | accepted (scoped) | User-decided exception; E2E-encrypted, send-and-forget, gated summary only — see review above |
| 2026-07-28 | `brace-expansion` high (GHSA-mh99-v99m-4gvg) | accepted | Patched in 5.0.8, but `glob`/`minimatch` pin `^1`/`^2` — unreachable without a major bump. Build-time only (jest, eslint, Metro); no app-input path |
| 2026-07-28 | `postcss` high (`<=8.5.17`) | **deferred** — safe pass breaks the test suite | See sweep note below |
| 2026-07-28 | `uuid` moderate (GHSA-w5hq-g745-h8pq, `<11.1.1`) | accepted | Build-time only, via `xcode` ← `@expo/config-plugins`; only fix is an Expo major |
| 2026-08-03 | `brace-expansion` high ×2 (GHSA-mh99-v99m-4gvg, GHSA-3jxr-9vmj-r5cp) | **fixed** | → 5.0.9. Supersedes the 2026-07-28 "accepted" row above — the safe pass now resolves it without breaking the suite |
| 2026-08-03 | `postcss` high (`<=8.5.17`, GHSA-r28c-9q8g-f849) | **fixed** | → 8.5.25. Supersedes the 2026-07-28 "deferred" row above; closes issue #48 |
| 2026-08-03 | `uuid` moderate (GHSA-w5hq-g745-h8pq) | accepted | Unchanged from 2026-07-28 — build-time only, via `xcode` ← `@expo/config-plugins` and `@expo/ngrok` (dev) |

## Security sweep — 2026-12-07

**Lockfile fix (build-time):** `cross-spawn` 7.0.6→7.1.2 (GHSA-ghv9-86vm-4v8m critical, plus two highs: `@expo/spawn-async`, `@react-native/debugger-shell`), `ws` 7.5.11→7.5.14 and 8.21.x→8.23.1 (GHSA-37g9-w4hg-h9qr high: Metro, dev-middleware, `@expo/cli`, jsdom), `terser` 5.48.0→5.51.4 (moderate: Metro minifier), `node-forge` 1.4.3→1.4.4 (low: `@expo/cli`). `glob` 13.0.7 and `minimatch` 10.2.6 came along inside their ranges. Targeted `npm update <pkg> --package-lock-only --no-save`; manifest untouched. Verified: `npm ci`, `tsc --noEmit`, jest. Results are in the PR body.

Distinct vulnerable packages: 8 on `origin/master` (4 on 2026-11-30, plus `cross-spawn`, `ws`, `terser` and `node-forge` from the December advisory wave) → 4 after the fix: `zod`, `uuid`, `glob`, `minimatch`, unchanged from 2026-11-30. No runtime-reachable finding. The local-only data posture is unaffected.

### Daily-task activity since 2026-11-30

Dismissed `tolerable_risk`: `cross-spawn` #65 (2026-12-01), `glob` #63, #64 (12-01). Open Dependabot alerts: 0.

## Security sweep — 2026-11-30

**No fix PR.** Distinct vulnerable packages: 5 → 4 — `deepmerge` no longer appears. Remaining: `zod` (high, build-time via `@expo/cli`; nested 3.25.76, fix is the 4.x major), `uuid`, `glob`, `minimatch` (Expo / jest toolchain majors) — unchanged from 2026-11-16. Targeted `npm update` moved `glob` 13.0.7 and `minimatch` 10.2.6 but both stay inside the advisory ranges, so nothing was taken. No runtime-reachable finding; local-only data posture unaffected.

### Daily-task activity since 2026-11-16

Dismissed `tolerable_risk`: `minimatch` (2026-11-17). Open Dependabot alerts: 0.

## Security sweep — 2026-11-16

**Lockfile fix:** `node-forge` 1.4.1→1.4.3 (moderate, build-time: `@expo/cli` chain). Targeted `npm update node-forge --package-lock-only --no-save`; manifest untouched. Verified: `npm ci` ok, `tsc --noEmit` clean, jest 47/51 suites on a loaded first run, the 4 reds (`quiltRender`, `tabIcon`, `fieldGuideScreen`, `screenSmoke`, timeouts) pass 45/45 on rerun — the known cold-run flake, not the bump.

Distinct vulnerable packages: 6 → 5 (`zod` high build-time via `@expo/cli`; `uuid`, `glob`, `minimatch`, `deepmerge` — Expo / jest toolchain majors). Otherwise unchanged from 2026-11-02. No runtime-reachable finding; local-only data posture unaffected.

### Daily-task activity since 2026-11-02

Dismissed `tolerable_risk`: `node-forge` ×4 (2026-11-16), `glob` (11-03). Open Dependabot alerts: 0.

## Security sweep — 2026-11-02

**No fix PR.** `npm audit` shows 5 distinct vulnerable packages (headline 60, no critical), unchanged in kind from 2026-10-27. A targeted lockfile re-resolve (`npm update zod --package-lock-only`) moved nothing.

| Package | Severity | Path | Disposition |
|---|---|---|---|
| `zod` | high | `@expo/cli` (build-time) | Accepted; alert dismissed by the daily task 2026-10-28 (`tolerable_risk`). Latest 4.6.7 is a major |
| `uuid`, `glob`, `minimatch`, `deepmerge` | moderate / low | Expo / RN / jest toolchain | Accepted, build-time; each needs an Expo, RN or jest-expo major. `deepmerge` alert dismissed 2026-10-30 |

No runtime-reachable finding; the local-only data posture is unaffected. Open Dependabot alerts: 2 (`glob`, `minimatch`, both medium).


## Security sweep — 2026-10-27

**Lockfile fix opened after the first pass:** PR [#153](https://github.com/Tessellate-Studio/mood-layer/pull/153) — `node-forge` →1.4.1 via targeted `npm update --package-lock-only`. After #153: 2 distinct (`uuid`, `zod`). Distinct vulnerable packages: 3 (npm headline 8). Open Dependabot alerts: 0.

| Package | Severity | Path | Disposition |
|---|---|---|---|
| `node-forge` | high | `@expo/code-signing-certificates` ← `expo` | Accepted: Expo signing tooling, dev machine only |
| `zod` | high | `@expo/cli` ← `expo` | Accepted: Expo CLI, dev machine only |
| `uuid` | moderate | transitive | Accepted: no reachable fix short of the Expo major; not re-traced this run |

No data path to or from the device is touched by any of these (privacy posture unchanged).

### Not done this run

Re-resolve and `npm view` re-checks were run. `uuid` has no reachable fix; `zod` needs the Expo major.

## Security sweep — 2026-10-12

The safe pass fixed three build-tooling packages in PR [#150](https://github.com/Tessellate-Studio/mood-layer/pull/150), one of them a new **critical**. The PR is lockfile-only: the manifest is untouched and no packages were added or removed.

| | 2026-10-05 (after #148) | before this sweep | after #150 |
|---|---|---|---|
| Distinct vulnerable packages | 3 | 7 | **4** |
| Raw headline | 53 | 61 | **58** |

Four new upstream advisories landed since 2026-10-05. Three are fixed by #150. The fourth, `sprintf-js`, is genuinely unpatched and dev-only.

### Fixed

All three are Expo / React Native CLI tooling and never reach the APK. Verified on the branch: `npm ci` ok, `tsc --noEmit` clean, jest 51 suites / 600 tests passed, identical to the baseline. The baseline was run twice per the cold-install note; the first run had three load-induced timeouts and the second was clean.

| Package | Severity | Advisory | Path | PR |
|---|---|---|---|---|
| `shell-quote` 1.9.0 → 1.12.0 | **critical** | GHSA-pqg4-j6r4-53mv | `react-devtools-core` ← `react-native` | #150 |
| `compression` 1.8.1 → 1.8.2 | high | GHSA-vc2v-76pw-4v95 | `@expo/cli` ← `expo` (dev server) | #150 |
| `source-map-js` 1.2.1 → 1.2.2 | high | GHSA-68fv-2mgg-jv7q | `postcss` ← `@expo/metro-config` ← `expo` (bundler) | #150 |

The `shell-quote` advisory is critical by CVSS, but here the package is only reached by React DevTools' shell-argument quoting on a developer machine. It was fixed because the patch was in range and the suite stayed green, not because it was reachable from the app.

### New — accepted residual, dev-only, genuinely unpatched

| Package | Severity | Advisory | Path | Registry check |
|---|---|---|---|---|
| `sprintf-js` 1.0.3 | moderate | GHSA-hp3w-g68c-fv3c (`<=1.1.3`) | `argparse` ← `js-yaml` ← `@istanbuljs/load-nyc-config` ← `babel-plugin-istanbul` ← `@jest/transform` ← `jest` (devDependency) | `npm view` → **1.1.3**, which is itself in range. No fix exists |

No issue was filed, per the necessity bar.

### Unchanged

A full lockfile re-resolve on top of the safe pass moved nothing else.

- **`braces`, `node-forge`:** still genuinely unpatched. `npm view` → 3.0.3 and 1.4.0, both re-verified today and both inside their ranges. Unchanged from 2026-10-05.
- **`uuid`:** build-time via `xcode`, capped behind an Expo major. Unchanged from 2026-07-03.

### Dependabot — owned by the daily task

This sweep used the alert list read-only.

- **Alerts dismissed by the daily task since 2026-10-05: 2.** `node-forge` #49 and `braces` #50, both `tolerable_risk` on 2026-10-05, both tracing the same paths as the entry above.
- **Alerts closed as fixed since 2026-10-05: 10.** `brace-expansion` #40–#48 and `http-cache-semantics` #51, by #148.
- **Issues it filed:** none.
- **Open alerts: 0.** Dependabot has raised no alert for `shell-quote`, `compression`, `source-map-js` or `sprintf-js`. This file is the record for those.
- **Open Dependabot PRs:** none.

### Re-check triggers

- **A `sprintf-js` release above 1.1.3, a `braces` release above 3.0.3, or a `node-forge` release above 1.4.0:** the next safe pass takes it.
- **An Expo major** clears `uuid`.

---

## Security sweep — 2026-10-05

**`decode-uri-component` is gone.** The safe pass fixed two build/dev-tooling packages in PR [#148](https://github.com/Tessellate-Studio/mood-layer/pull/148), which is lockfile-only with the manifest untouched. Two new upstream advisories are build-time and genuinely unpatched.

| | 2026-09-21 | before this sweep | after #148 |
|---|---|---|---|
| Distinct vulnerable packages | 2 | 5 | **3** |
| Raw headline | 16 | 55 | **53** |

### `decode-uri-component` — cleared by an ordinary bump, not by this sweep

PR #145 (2026-10-03) was Dependabot's `minor-patch` group bump of `@react-navigation/*`, moving 7.3.18 → 7.19.x.

The newer `@react-navigation/native` no longer depends on `query-string`. That removed `query-string@7.1.3` and `decode-uri-component@0.2.2` from the lockfile entirely, and Dependabot alert #13 closed as fixed the same day.

This closes the tracked item carried since the 2026-09-05 correction. The route that cleared it was a 7.x minor, not the v8 release the re-check trigger expected. badige is still on v6 and records the same route in its own log.

### Fixed

| Package | Severity | Advisory | PR |
|---|---|---|---|
| `brace-expansion` (15 nested copies → 1.1.21 / 2.1.7 / 5.0.12) | high | GHSA-qhr7-859c-m2p7, GHSA-6j4f-fj2g-mc7p, GHSA-q2hr-2g5m-vwhr | #148 |
| `http-cache-semantics` 4.2.0 → 4.3.0 (dev-only) | high | GHSA-ch52-4w7c-c8xp | #148 |

Both are build or dev tooling (eslint, jest, RN codegen, rimraf). No packages were added or removed.

Verification: `npm ci` ok and `tsc --noEmit` clean. jest gave 51 suites / 600 passed, identical to the baseline. The baseline was run twice per the cold-install note.

### New — accepted residual, build-time, genuinely unpatched

| Package | Severity | Advisory | Path | Registry check |
|---|---|---|---|---|
| `braces` 3.0.3 | high | GHSA-vfj7-8cjw-p6xm (`<=3.0.3`) | `micromatch` ← `@jest/transform` ← `babel-jest` (also Metro) | `npm view` → **3.0.3**, itself in range |
| `node-forge` 1.4.0 | high | GHSA-86w9-cpqp-85rv (`<=1.4.0`) | `@expo/cli` ← `expo` | `npm view` → **1.4.0**, itself in range |

No issue was filed, per the necessity bar.

`uuid` is unchanged from 2026-07-03: build-time via `xcode`, capped behind an Expo major.

The safe pass and a full lockfile re-resolve moved nothing else.

### Dependabot — owned by the daily task

This sweep used the alert list read-only.

- **Alerts dismissed by the daily task since 2026-09-21: 1.** That was `http-cache-semantics` #51, `tolerable_risk`, on 2026-10-05. It is now also fixed by #148.
- **Issues it filed:** none.
- **Open alerts: 9.**
  - `brace-expansion` #40, #42, #43, #45–#48 are cleared by #148.
  - `node-forge` #49 and `braces` #50 are build-time and unpatched as above. They are left for the daily task.
- **Open Dependabot PRs:** none.

### Re-check triggers

- A `braces` release above 3.0.3, or a `node-forge` release above 1.4.0, means the next safe pass takes it.
- An Expo major clears `uuid`.

---

## Security sweep — 2026-09-21

**Clean pass, nothing reachable.** Distinct vulnerable packages **2 → 2**; raw
headline **20 → 16**. The safe pass (`npm audit fix`, no `--force`) reported
zero lockfile changes, and so did a full lockfile re-resolve against the
unchanged manifest. No PR was opened here this sweep.

### The headline fell without this sweep touching anything

Worth stating plainly, because it is the mirror image of the usual warning in
these logs. The raw count went **20 → 16** while distinct vulnerable packages
stayed at 2. Nothing was fixed here — ordinary merges since 2026-09-09 (the
`zustand` bump in #94, the BACKLOG migration in #141) reshaped the tree so that
fewer *dependents* of the same two leaves are counted separately.

This is the same mechanism that made alate mobile read 23 → 53 on 2026-07-28
while real exposure went *down*; it simply ran in the pleasant direction this
time. Neither number is evidence about exposure on its own. **Distinct
vulnerable packages is the count that means something, and it did not move.**

### Current disposition — both unchanged

| Package | Severity | Disposition | Unchanged from |
|---|---|---|---|
| `decode-uri-component` | moderate | **Tracked, not currently reachable, not dismissed.** The `overrides` remediation is a CJS/ESM trap that greens `npm audit` while breaking every `query-string` call — see the 2026-09-05 correction below | 2026-09-05 |
| `uuid` | moderate | Accepted residual — build-time via `xcode`, capped behind an Expo major | 2026-07-03 |

`@xmldom/xmldom`, `browserslist` and `baseline-browser-mapping` stay gone:
PR #115's 0.8.15 bump is holding, three sweeps on.

### Dependabot — owned by the daily task since 2026-09-19

Per the user's instruction, all Dependabot work (bump PRs *and* alerts) now
belongs to the daily `dependabot-pr-triage-daily` task. This sweep used the
alert list read-only.

- **Alerts dismissed by the daily task since the last sweep: none** in this repo.
- **Issues it filed: none** in this repo.
- **Open Dependabot alerts: 1** — `decode-uri-component` (GHSA-vcc3-ghjq-m6fr).
  Deliberately still open: tracked, not accepted.
- **Open Dependabot PRs: none.**

### Re-check triggers (unchanged)

- Stable `@react-navigation` **v8** ships → clears `decode-uri-component`
  outright (v8 pins `query-string@^9.4.0`, which carries
  `decode-uri-component@^0.5.0`).
- An Expo major → clears `uuid`.

---

## Security sweep — 2026-09-09

Safe pass (`npm audit fix`, no `--force`, lockfile-only — `package.json`
untouched). PR [#115](https://github.com/Tessellate-Studio/mood-layer/pull/115).

Distinct vulnerable packages: **5 → 2.** Raw headline: **23 → 20.**

### Fixed

| Package | Severity | Advisory | PR |
|---|---|---|---|
| `@xmldom/xmldom` → 0.8.15 | high / moderate | GHSA-w2rr-34g9-rvrj, GHSA-4w3w-2rp5-g8jm, GHSA-c7q8-3ch8-vqpv, GHSA-27p8-2357-5qqv, GHSA-8344-3jmq-59r6, GHSA-965w-775f-mr7g, GHSA-93r5-fhx6-vmg9, GHSA-x4fp-j954-r2f4, GHSA-6h8r-xr42-gp59, GHSA-6gmq-8vp8-gcm6, + others | #115 |
| `browserslist` 4.28.4 → 4.28.9 | high | GHSA-c83g-rgw3-j3cx, GHSA-73wf-gq98-2v4g | #115 |
| `baseline-browser-mapping` → 2.11.21 | moderate | GHSA-w5vr-8v7q-w6rv | #115 |

The `@xmldom/xmldom` bump is the whole story of this sweep: **~24 open
Dependabot alerts collapse into one lockfile line.** Every one of those advisory
ranges shares a `<=0.8.14` ceiling, so 0.8.15 clears the lot at once.

All three are build-time — xmldom via `plist` ← `@expo/config-plugins`
(prebuild), the other two via Babel/Metro browser-target resolution. Nothing
here ships in the binary.

> **Why this app could take the fix and badige could not.** badige carries the
> identical `@xmldom/xmldom` chain and had to accept it as a residual: there it
> resolves to 0.7.13 behind `@expo/plist`'s `~0.7.7` pin under Expo SDK 50, so
> the fix needs an expo major. This app's newer SDK resolves `plist`
> differently, leaving the bump semver-reachable. Same advisory, different
> reachability — worth remembering before assuming the two apps should show the
> same disposition.

### Verification

`npm ci` exit 0; `npx jest` **50 suites / 599 tests passing**, identical to the
baseline captured before the change.

### Also in PR #115 — the hook that blocked every lockfile commit

Not a vulnerability, but it is why this sweep nearly shipped nothing here.

`.husky/pre-commit` §4 exempts `package-lock.json` from the 500KB guard with
`grep -v`, then pipes into `xargs ls -l`. When the lockfile is the **only**
staged file, that pipeline goes empty — and `xargs` with empty stdin still runs
the command, so bare `ls -l` listed the whole repo root. The guard then measured
untracked build output (`app-release.apk`) and the very lockfile it had just
exempted, and blocked the commit.

Net effect: **no lockfile-only commit could land in this repo** — precisely the
shape of every dependency-patch commit. Fixed by guarding the empty case
explicitly (not `xargs -r`, a GNU extension and not portable here).

### Accepted residual / still open

| Package | Severity | Status |
|---|---|---|
| `uuid` | moderate | Unchanged — build-time via `xcode`, still capped behind an Expo major |
| `decode-uri-component` | moderate | **Left untouched deliberately.** Being handled in #93 / #110 by another session; this sweep did not open a competing fix or contradict that triage |

No alerts were dismissed here this sweep — the ones this PR fixes are left open
so they auto-close on merge rather than being recorded as "accepted".

---

## Security sweep — 2026-09-01

Safe pass (`npm audit fix`, no `--force`) — lockfile-only, `package.json`
untouched. Verified: `npm ci` clean, `npx tsc --noEmit` clean,
`npx jest --no-coverage` **404/404** — identical to the pre-fix baseline.

Distinct vulnerable packages: **5 → 3.** Distinct advisories: **6 → 4.**
Raw `npm audit` headline: **27 → 24.**

### Fixed — safe pass

| Package | Sev | Was → now | Advisory |
|---|---|---|---|
| `js-yaml` | high | → **3.15.2** / **4.3.2** | GHSA-5p4m-2wfm-xmqj (both the `<3.15.1` and `<4.3.1` ranges) — **fully resolved** |
| `nanoid` | high | → **3.3.18** | GHSA-2v37-7h3g-55p8 (custom generators loop indefinitely at size zero) — **fully resolved** |

Both advisories were published since the 08-03 sweep. Both were reachable
inside existing pins, so the safe pass simply took them.

### Needs upgrade (tracked) — 1, and it is runtime

| Package | Sev | Advisory | Current → Required | What breaks |
|---|---|---|---|---|
| `decode-uri-component` | moderate | GHSA-vcc3-ghjq-m6fr | 0.2.2 → 0.5.0 | **Runtime, not build tooling.** Path: `query-string@7.1.3` (pins `^0.2.2`) ← `@react-navigation/core@7.21.13` ← `@react-navigation/native`, a direct dependency of this app. It ships in the bundle and parses URL query strings on the deep-link path. Patched in 0.5.0, unreachable behind `query-string@7`'s `^0.2.2` pin; `query-string@8` dropped the dependency outright. npm's only offer is a **downgrade** to `@react-navigation/native@3.8.4` — rejected, that is a navigation-stack rewrite. Clears on a `@react-navigation` major. |

Exposure is a denial of service (exponential decoding of malformed
percent-encoded input) triggered by a crafted deep link — an app hang, not
data disclosure. **Not dismissed**, because it is runtime-reachable and the
fix is real but deferred; the alert stays open per the triage standard.


> **Correction (2026-09-05).** Four things in the row above are wrong. The most
> important is the severity-relevant one: **this is not reachable in this app.**
> All registry facts below were verified 2026-09-05 and are stated as of that
> date.
>
> **1. It is NOT runtime-reachable here.** `decode-uri-component` ships in the
> bundle, but nothing can reach it. `@react-navigation/core` calls `query-string`
> at exactly one site — `getStateFromPath` (`7.21.13`,
> `lib/module/getStateFromPath.js:586`) — gated behind
> `const isLinkingEnabled = linking ? linking.enabled !== false : false;`.
> This app never passes the prop: `src/navigation/AppNavigator.tsx:142` is
> `<NavigationContainer ref={navigationRef} onReady={flushPendingNavigation}>`,
> with no `linking`, no `prefixes`, no `scheme` in `app.json`, no `expo-linking`
> dependency and no `Linking.*` call anywhere in `src/`. **There is no deep-link
> entry point, so no attacker-controlled string reaches `parse()`.** The
> 2026-09-01 entry asserted the deep-link path without checking this app's own
> navigation config.
>
> **2. "Clears on a `@react-navigation` major" — premature, not wrong.**
> `@react-navigation/core@7.21.13` is the `latest` dist-tag and is what is
> installed here; it still pins `query-string@^7.1.3`, so there is no v7 release
> to move to. But a **major does** eventually clear it:
> `@react-navigation/core@8.0.0-alpha.34` (dist-tag `next`, published
> 2026-08-19) pins `query-string@^9.4.0`, resolving to a release carrying
> `decode-uri-component@^0.5.0`. The v8 line is alpha-only today, so the real
> trigger is **the stable v8 release** — keep watching react-navigation majors.
>
> **3. "`query-string@8` dropped the dependency outright" — no.** Every
> `query-string@8` release still depends on it (`^0.2.2` through 8.0.3, `^0.4.1`
> from 8.1.0). Only `9.5.0+` carries `^0.5.0`. This was the "verify, don't
> infer" rule not being applied — `npm view query-string@8
> dependencies.decode-uri-component` shows it in one line.
>
> **4. The obvious remediation is a trap — it breaks the app AND greens the
> audit.** An `overrides` pin to `decode-uri-component@^0.5.0` resolves cleanly
> and makes `npm audit` report `found 0 vulnerabilities`, while breaking every
> call:
>
> ```
> parse("plain=1")      -> TypeError: decodeComponent is not a function
> parse("id=abc%20def") -> TypeError: decodeComponent is not a function
> ```
>
> It is a **module-format** break, not an API break. `0.2.2` is CommonJS
> (`module.exports = fn`); `0.4.1` and `0.5.0` are ESM-only (`"type":"module"`,
> `exports` map with no `require` condition). `query-string@7.1.3` is CommonJS
> and does `require('decode-uri-component')` at `index.js:3`, calling it at
> `:233`. Verified under Node **and** under this app's own
> `babel-preset-expo` driven through a Metro-style CJS registry — Babel and
> Metro do not rewrite `require()` calls at all (`esModuleInterop` applies only
> to `import`), so the require receives `exports.default = fn` and is not
> callable. It fails on `plain=1`, i.e. every query string, not just malformed
> input.
>
> Two related traps: overriding **`query-string` to 9.5.x** — which is what
> `npm audit fix --force` offers — is *also* broken, because query-string@9 is
> default-export-only while react-navigation does `import * as queryString`, so
> `queryString.parse` is `undefined`. And pinning **`0.3.0`** keeps CJS but is
> still inside the advisory range. (Note `0.4.2` was never published; the
> advisory range `<=0.4.2` is effectively `<=0.4.1`.)
>
> **What does work,** verified functional under both Node and Metro, if this app
> ever needs it: `patch-package` on `query-string@7.1.3` changing line 3 to
> `const _duc = require('decode-uri-component'); const decodeComponent =
> _duc.default || _duc;`, combined with the `^0.5.0` override. alate is applying
> exactly this, because alate *does* have a linking config. **The Mood Layer is
> not taking it** — adding a build-time dependency and a `postinstall` to patch
> an unreachable code path is not worth it here.
>
> **Revised disposition: tracked, not currently reachable — and NOT dismissed.**
> Severity as-shipped is lower than recorded (no entry point), but this becomes
> live the moment anyone adds a `linking` prop or a URL scheme. The re-check
> trigger is therefore two-headed: **(a)** this app gains a deep-link entry
> point, or **(b)** stable `@react-navigation` v8 ships and this app moves to
> it, which clears it outright.

### Accepted residual — 2

| Package | Sev | Advisory | Reason |
|---|---|---|---|
| `image-size` 1.2.1 | high ×2 | GHSA-w3rx-r6r6-pgpr (ICNS infinite loop), GHSA-5p2g-fcmc-qvqq (JXL/HEIF infinite loop) | **Build-time only, and genuinely unpatched.** Path: `metro@0.83.7` (pins `^1.0.2`) ← `@react-native/community-cli-plugin` ← `react-native`. Metro is the bundler — it runs on a dev machine or EAS runner, never in the shipped app. Verified against the registry this sweep: advisory range is `<=2.0.2` and **2.0.2 is the latest published version**, so unlike most entries in this log there is no version to upgrade to. This is a real no-patch case, not a capped pin. |
| `uuid` 7.0.3 / 3.4.0 | moderate | GHSA-w5hq-g745-h8pq | **Unchanged from 2026-08-03 / 2026-07-28.** Build-time only: `xcode@3.0.1` (`^7.0.3`) ← `@expo/config-plugins`, and `@expo/ngrok` (a devDependency). The advisory covers v3/v5/v6 **called with a `buf` argument**; `xcode` calls only `uuid.v4()` with no args. Only fix is an Expo major. |

Both `image-size` advisories are new since 08-03. Note the disposition reason
differs from most of this log: `image-size` cannot be fixed by anyone right
now, whereas `uuid` is capped by a pin. The re-check plans differ accordingly —
see below.

### Privacy posture — unchanged

No dependency moved in this sweep touches the network, storage, or crypto
path. `tweetnacl`, `expo-secure-store`, the Sentry configuration, and the
circle-relay code are untouched. The local-only posture, the two sanctioned
exceptions (circle relay, opt-in crash reports), and the still-undecided
status of ADR-002 usage analytics all stand exactly as recorded above.

`js-yaml` and `nanoid` are both build/tooling-adjacent transitive packages;
neither is reached by app code that handles emotion check-ins or journal text.

### Re-check triggers

- **`image-size` publishing anything above 2.0.2** — this one cannot clear on
  our side at all. Nothing we upgrade fixes it until upstream ships.
- ~~A `@react-navigation` major (or `query-string` 7 → 8 inside it) — clears
  `decode-uri-component`, the only runtime finding.~~ — **corrected 2026-09-05.**
  The `query-string` 7 → 8 half is wrong (v8 never dropped the dep), and it is
  not a runtime finding here — this app has no `linking` prop and no URL scheme,
  so the path is unreachable. A **stable `@react-navigation` v8** does clear it
  (the v8 alpha already pins `query-string@^9.4.0`). See the correction note above.
- An Expo major — clears `uuid`.

## Security sweep — 2026-08-03

**The 2026-07-28 deferral is resolved.** That sweep discarded the safe pass
because it broke the React Native jest environment; issue #48 tracked it for a
human to land deliberately. Re-tested this sweep: **the breakage is gone.**
`npm audit fix` now moves the lockfile and the suite stays green at 331/331
across two consecutive runs, with `tsc --noEmit` clean and `npm ci` clean.

Nothing about this repo changed to fix it — upstream did. `brace-expansion`
backported its fix to the 1.x/2.x lines, so the resolution no longer has to
drag `@react-native/babel-preset` and `@react-native/babel-plugin-codegen`
along with it. The 2026-07-28 decision was correct on the evidence available
then; it simply expired.

### Fixed — safe pass (`npm audit fix`, no `--force`, lockfile-only)

`package.json` untouched.

| Package | Sev | Was → now | Advisory |
|---|---|---|---|
| `brace-expansion` | high | → 5.0.9 | GHSA-mh99-v99m-4gvg **and** GHSA-3jxr-9vmj-r5cp — **both fully resolved** |
| `postcss` | high | → 8.5.25 | GHSA-r28c-9q8g-f849 — **fully resolved** |

Distinct advisories: **4 → 1.** Distinct vulnerable packages: **3 → 1.**
Raw `npm audit` headline: **14 → 12**, and — unusually for this ecosystem — the
number moved the honest way for once: **both high-severity findings are gone**,
leaving 12 moderate entries that are all chain-flagged parents of the single
remaining `uuid` advisory.

### Accepted residual — 1

| Package | Sev | Advisory | Reason |
|---|---|---|---|
| `uuid` 7.0.3 / 3.4.0 | moderate | GHSA-w5hq-g745-h8pq | Unchanged from 2026-07-28. Build-time only: `xcode@3.0.1` (`^7.0.3`) ← `@expo/config-plugins`, and `@expo/ngrok@4.1.3` (`^3.3.2`, a devDependency). The advisory covers v3/v5/v6 **called with a `buf` argument**; `xcode` calls only `uuid.v4()` with no args. Only fix is an Expo major. |

### Privacy posture — unchanged

No dependency moved in this sweep touches the network, storage, or crypto path.
`tweetnacl`, `expo-secure-store`, and the circle-relay code are untouched; the
local-only posture and the single sanctioned relay exception above still hold.

### Verification

`npm ci` clean on a fresh tree, `npx jest --no-coverage` **331/331 twice**,
`npx tsc --noEmit` clean. Baseline before the fix was identical (331/331).

> **Windows note for the next sweep.** `npm audit fix` left the lockfile
> internally inconsistent (`@emnapi/wasi-threads@1.2.2` vs `1.2.3`) and `npm ci`
> refused with `EUSAGE`. `npm install` reconciled it, `package.json` still
> untouched. Separately, `npm ci`/`npm install` hit `ENOTEMPTY` and
> `Permission denied` deleting `node_modules` — a Windows file-locking
> artifact, **not** a lockfile defect. `cmd /c rmdir /s /q node_modules`
> followed by `npm ci` cleared it. Don't read those two failures as the same
> problem; only the first one is about the lockfile.

## Security sweep — 2026-07-28

`npm audit` on `master`: **53 vulnerabilities (44 high, 9 moderate)** — but only
**3 packages carry a real advisory**. The other 50 are parents flagged solely
for depending on them.

### Nothing was shipped this cycle — and why

The safe pass (`npm audit fix`, no `--force`) does fix real things here:
`postcss` resolves outright and two of `brace-expansion`'s three advisories
clear, taking distinct vulnerable packages from **3 → 2**.

It also **breaks the test suite**. The fix moves 140 packages (68 added, 36
removed, 36 changed), including `@react-native/babel-preset` and
`@react-native/babel-plugin-codegen`, and the React Native jest environment
stops initialising:

```
Invariant Violation: __fbBatchedBridgeConfig is not set, cannot invoke native modules
```

6+ suites fail (`settings`, `reflections`, `practiceFlowScreen`, `screenSmoke`,
`quiltRender`, `fieldGuideScreen`) — every suite that renders a component.
Baseline before the fix is green at **331/331**, so this is caused by the bump,
not pre-existing.

Per `forge/standards/security-triage.md` (rule 4: the unit suite must stay
green after every fix) the lockfile change was **discarded, not merged**. Both
remaining findings are build-time-only with no app-runtime path, so shipping a
broken RN jest environment to patch them is the wrong trade. Tracked as an
issue for a human to land deliberately, most likely alongside the next Expo
SDK upgrade.

### Flaky-first-run note

The very first `jest` run after a cold `npm install` failed 3 tests across 2
suites (`fieldGuideScreen`, plus one other); the next two runs passed 331/331
with no changes. Worth knowing before reading a single red CI run as a real
regression.

### Correction to a claim worth not repeating

An advisory range written `<=X` does **not** mean "no patch exists" — it
usually means X was the newest release when the advisory was published. Checked
against the registry on 2026-07-28: `postcss` is at 8.5.24 (range `<=8.5.17`)
and `brace-expansion` at 5.0.8 (range `<=5.0.7`). Both are patched upstream;
they are unreachable here only because the pinning parents cap the major. The
one genuine no-patch-exists case in this ecosystem is `ip` (advisory `<=2.0.1`,
latest release 2.0.1) — which this app does not depend on.
