# Changelog

All notable changes to the **cocos-template** project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

---

## [Unreleased] - 2026-06-30

### Summary

No new code changes have been merged to `master` since January 21, 2025. Two performance optimization PRs (#1 and #2) remain open and unmerged since February 28, 2026 — over 4 months. No breaking changes are introduced by the pending PRs.

### Changed (Pending in PRs #1 & #2)

- **Bullet trajectory caching** — `sin`/`cos` computed once at fire time instead of every frame, reducing per-frame CPU cost. ([PR #1](https://github.com/EVESIS111/cocos-template/pull/1), [PR #2](https://github.com/EVESIS111/cocos-template/pull/2))
- **Collision detection early exit** — Boundary checks run before expensive bounding-box intersection tests. ([PR #2](https://github.com/EVESIS111/cocos-template/pull/2))
- **Bullet pool `shift()` → `pop()`** — O(n) re-indexing replaced with O(1) retrieval. ([PR #2](https://github.com/EVESIS111/cocos-template/pull/2))
- **Conditional mask redraws** — `TheRectMask.drawRadius()` skipped when position unchanged. ([PR #2](https://github.com/EVESIS111/cocos-template/pull/2))
- **Eliminated per-frame Vec2 allocations** — `TrackFollow` and `VortexFollow` reuse cached objects. ([PR #2](https://github.com/EVESIS111/cocos-template/pull/2))
- **Cached component lookups** — Leaderboard items, Graphics components, Rect objects cached at init. ([PR #2](https://github.com/EVESIS111/cocos-template/pull/2))
- **Leaderboard `forEach` → `for` loop** — Better runtime performance in WeChat subdomain. ([PR #2](https://github.com/EVESIS111/cocos-template/pull/2))
- **Reused video ad instances** — Default `videoAd` kept alive instead of recreated. ([PR #2](https://github.com/EVESIS111/cocos-template/pull/2))
- **Deduplicated `localStorage` reads** — Single `getItem()` call instead of two. ([PR #2](https://github.com/EVESIS111/cocos-template/pull/2))
- **Cached SDK version** — `wx.getSystemInfoSync()` called once and cached. ([PR #2](https://github.com/EVESIS111/cocos-template/pull/2))

### Removed (Pending in PRs #1 & #2)

- Cleaned up commented-out debug logging and dead code across `launch.js`, `Main.ts`.

### Action Items

- **PRs #1 and #2 need review and merging** — Open for 4+ months, no breaking changes.
- **Changelog PRs #3–#16 need review** — Documentation-only updates accumulated without merging.

---

## [Unreleased] - 2026-03-14

### Summary

Two performance optimization pull requests are open targeting the game engine's per-frame update loop and UI rendering pipeline. Together, they reduce CPU overhead, garbage collection pressure, and redundant I/O calls across 11 files. No breaking changes are introduced.

- **PR #1** - Optimize performance bottlenecks ([#1](https://github.com/EVESIS111/cocos-template/pull/1))
- **PR #2** - Optimize codebase performance ([#2](https://github.com/EVESIS111/cocos-template/pull/2))

### Changed

#### Game Loop & Physics (Performance)

- **Bullet trajectory calculations are now cached at launch time.** Trigonometric values (`sin`/`cos`) are computed once when a bullet is fired instead of every frame, reducing per-frame CPU cost for active bullets. ([Bullet.ts](https://github.com/EVESIS111/cocos-template/pull/2) - PR #2)

- **Collision detection order optimized for early exit.** Cheap boundary checks now run before expensive bounding-box intersection tests, so off-screen bullets are recycled faster without unnecessary collision math. ([Bullet.ts](https://github.com/EVESIS111/cocos-template/pull/2) - PR #2)

- **Bullet pool retrieval changed from `shift()` to `pop()`.** This changes the pool from O(n) array re-indexing to O(1) retrieval, improving frame times when many bullets are active. ([Main.ts](https://github.com/EVESIS111/cocos-template/pull/2) - PR #2)

- **Ball mask redraws now skip when position hasn't changed.** The `TheRectMask.drawRadius()` call in the main update loop is now conditional, avoiding unnecessary graphics redraws on static frames. ([Main.ts](https://github.com/EVESIS111/cocos-template/pull/2) - PR #2)

#### Object Allocation & GC Pressure

- **Tracking missile movement eliminates per-frame Vec2 allocations.** `TrackFollow` now reuses a cached `cc.Vec2` object and computes deltas with raw arithmetic instead of creating temporary vector objects each frame. ([TrackFollow.ts](https://github.com/EVESIS111/cocos-template/pull/2) - PR #2)

- **Vortex movement reuses cached position objects.** `VortexFollow` now reads target position properties once per frame and writes to a reusable `cc.Vec2`, eliminating repeated `cc.v2()` constructor calls. ([VortexFollow.ts](https://github.com/EVESIS111/cocos-template/pull/2) - PR #2)

- **Round-rect mask caches its Graphics component and Rect object.** `TheRectMask` avoids `getComponent()` lookups and `cc.rect()` allocations on every draw call by caching these references at initialization. ([TheRectMask.ts](https://github.com/EVESIS111/cocos-template/pull/2) - PR #2)

#### UI & Leaderboard Rendering

- **Leaderboard item components are cached at initialization.** Both `Rank.ts` (TypeScript client) and `launch.js` (WeChat subdomain) now cache `cc.find()` + `getComponent()` results for all rank list item children, eliminating repeated DOM-like tree traversals in `updateItem()` loops. ([Rank.ts](https://github.com/EVESIS111/cocos-template/pull/2), [launch.js](https://github.com/EVESIS111/cocos-template/pull/2) - PR #2)

- **Leaderboard update loop uses `for` instead of `forEach`.** The subdomain's `launch.js` switches to a traditional `for` loop for better performance in the WeChat mini-game runtime. ([launch.js](https://github.com/EVESIS111/cocos-template/pull/2) - PR #2)

- **"No data" label component is cached.** The `none_data` label reference is stored at init time rather than looked up via `getComponent()` on each render pass. ([launch.js](https://github.com/EVESIS111/cocos-template/pull/2) - PR #2)

#### WeChat Platform & Data Access

- **Video ad instance is reused for the default ad unit.** `wxcontrol.ts` now keeps the default `videoAd` instance alive and only creates new instances for custom video IDs, reducing WeChat API calls and ad initialization overhead. ([wxcontrol.ts](https://github.com/EVESIS111/cocos-template/pull/2) - PR #2)

- **SDK version is cached on first use.** `compareVersion()` in `launch.js` now calls `wx.getSystemInfoSync()` once and caches the result, avoiding repeated synchronous system info lookups. ([launch.js](https://github.com/EVESIS111/cocos-template/pull/2) - PR #2)

- **Local storage reads are deduplicated.** `Global.fetchData()` and `utils.fetchData()` now call `localStorage.getItem()` once per invocation instead of twice (once to check, once to read). ([Global.ts](https://github.com/EVESIS111/cocos-template/pull/2), [utils/index.ts](https://github.com/EVESIS111/cocos-template/pull/2) - PR #2)

- **Scene loader caches fetch result.** `Load.ts` now stores the `fetchData()` result in a local variable instead of calling it twice during initialization. ([Load.ts](https://github.com/EVESIS111/cocos-template/pull/2) - PR #2)

### Removed

- Cleaned up commented-out debug logging and dead code across multiple files (`launch.js`, `Main.ts`).

---

## [1.0.0] - 2025-01-21

### Added

- Initial release of the Cocos Creator WeChat Mini-Game template.
- Game client with bullet shooting mechanics, tracking missiles, and vortex effects.
- WeChat integration: login, ranking system, rewarded video ads, banner ads, and data sharing.
- UI components: custom round-rect mask, animated buttons, popup system.
- Leaderboard subdomain with friend rankings and score uploading.
- Utility modules for network requests, local storage, and platform helpers.

---

*Generated automatically on 2026-03-14 by Tembo daily changelog workflow.*
