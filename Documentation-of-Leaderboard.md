How it's implemented:

Backend and client --> Every 2 Hour Cron Jobs run

Implementation: Railway Host with backend leaderboard main branch, 

runs cron job to save API

Leaderboard backend PR: https://github.com/recodehive/leaderboard/pull/1

Leaderboard backend: https://github.com/recodehive/leaderboard

changes in the Main repo: https://github.com/recodehive/recode-website/pull/1907

Backend Cron Scraper: The Express backend runs a background scheduled cron job (every 2 hours) that scrapes public, unarchived organization repositories, filters for merged PRs matching the "recode" label, aggregates repository statistics, and counts discussions.
Point & Streak Aggregation: Contributors are scored according to Recode rules (Level 1 = 10, Level 2 = 30, Level 3 = 50 points). Streaks are calculated based on active daily consecutive PR merge dates.

---

## High-Level Architecture

```text
GitHub Org Repositories + PR Metadata + Discussions
                │
                ▼
     Backend Scheduled Scraper (cron, every 2h)
                │
        score + streak + org stats aggregation
                │
                ▼
     Atomic Cache Writes (leaderboard.json, stats.json)
                │
                ▼
         Express API endpoints
       /api/leaderboard   /api/stats
                │
                ▼
 Frontend CommunityStatsProvider fetches both
 (parallel requests + in-memory date filtering/sorting)
```

---

Atomic Cache Storage: Scraper data is written atomically to leaderboard.json and stats.json inside the cache directory (compatible with persistent volume mounts).

Backend API: Serves the cached datasets instantly via /api/leaderboard and /api/stats.
Frontend Context Hook: The frontend React context (CommunityStatsProvider) fetches from these two backend API routes in parallel on page load. Client-side sorting and date filtering (week/month/year/all-time) are preserved in memory for instant, responsive UI transitions.

<img width="1712" height="415" alt="image" src="https://github.com/user-attachments/assets/2dcbb95b-c4de-4a55-acbc-f68cf9d2b305" />

`Files Changed:`

`Backend (this repository)`

`server.js: Setup API routes, CORS configs, and initialized startup checks.`

`utils/cacheHelper.js [NEW]: Implements atomic file writes (writeJsonAtomic) to prevent corruption, file exists checks, and fallback JSON models.`

`functions/generateLeaderboard.js: Replaced legacy scraper. Implements GraphQL repository traversal, label scoring weight filters, active streak checks, and discussions count queries.`

`functions/generateCALeaderboard.js: Integrates atomic writes and generation locks.`

`jobs/updateOSLeaderboard.js: Schedules OS leaderboard cron jobs.`

`jobs/updateCALeaderboard.js: Standardizes cron patterns.`

`Frontend (recode-website repository)`

`docusaurus.config.ts: Declares backendApiUrl customField and removes deprecated gitToken client exposing.`

`src/lib/statsProvider.tsx: Removes client-side scraping pipelines. Fetches and parses backend API endpoints and binds to context states.`

`src/services/githubService.ts: Removes dead code path helper methods.`



### API Contract

### A. `GET /api/leaderboard`
Returns the contributors array and legacy compatibility aliases.
```json
{
  "success": true,
  "updatedAt": 1781548394726,
  "lastUpdated": 1781548394726,
  "generated": true,
  "contributors": [
    {
      "username": "contributor1",
      "avatar": "https://github.com/contributor1.png",
      "profile": "https://github.com/contributor1",
      "points": 60,
      "prs": 2,
      "prDetails": [
        {
          "title": "PR 2 - Docs",
          "url": "https://github.com/recodehive/repo1/pull/2",
          "mergedAt": "2026-06-15T12:00:00Z",
          "repoName": "repo1",
          "number": 2,
          "points": 50
        }
      ],
      "streak": 2
    }
  ]
}
```

### B. `GET /api/stats`
```json
{
  "success": true,
  "updatedAt": 1781548394731,
  "lastUpdated": 1781548394731,
  "totalStars": 984,
  "totalForks": 1107,
  "totalContributors": 467,
  "totalRepositories": 10,
  "publicRepositories": 9,
  "discussionsCount": 42
}
```

## Why This Migration Was Needed

### Previous approach (before this PR)
- Frontend performed or orchestrated data scraping/computation logic.
- Heavy API usage and processing happened at request/runtime.
- Higher latency for page loads and filter transitions.
- Exposure risk around token usage patterns on the client.
- More brittle UI behavior when GitHub rate limits or network errors occurred.

### New approach (this PR)
- Backend performs periodic scraping in scheduled cron jobs.
- Results are computed once per interval and stored as cache JSON files.
- Frontend fetches lightweight precomputed payloads from backend endpoints.
- Filters/sorting happen instantly in-memory on already-fetched data.
- Better reliability, lower response latency, and cleaner separation of concerns.

## Migration Strategy
1.  **Backend Deploy (Railway):** Deploy backend and map `CACHE_DIR` to a persistent volume (e.g. `/data`) to preserve cached listings across restarts. Set `PORT` (default `5000`) and the private `GIT_TOKEN`.
2.  **Frontend Config:** Expose `BACKEND_API_URL` pointing to the deployed backend server domain.
3.  **Authentication:** Clerk login gate remains unchanged. Discussions panel continues fetching via restricted token until a discussions backend proxy endpoint is introduced in a future PR.

## Testing Performed
*   **Backend Unit Tests:** Verified repository discovery, unarchived filters, point weights, and active streak resets using mock datasets.
*   **E2E Headless Browser Testing:** Used Puppeteer to verify:
    *   **Podium:** Rendered 1st, 2nd, and 3rd rank performer cards correctly.
    *   **Table:** Populated ranking rows, usernames, avatars, and badges.
    *   **Stats Cards:** Displayed correct community values.
    *   **PR Modal:** Clicking a row count badge successfully launched the PR List Modal with correct titles, URLs, and points.



| File | Description |
| ---- | ----------- |
| docusaurus.config.ts | Adds `backendApiUrl` to browser-exposed config; (still) exposes `gitToken` via `customFields`. |
| src/lib/statsProvider.tsx | Replaces client-side scraping pipeline with backend fetch + mapping into existing context state. |
| src/services/githubService.ts | Removes org stats scraping/aggregation methods that are no longer used by the frontend. |

<img width="1099" height="489" alt="image" src="https://github.com/user-attachments/assets/45a06049-b0d2-4a7d-9773-6a89c867279a" />
## Scope of Changes

## Backend (`recodehive/leaderboard`)

### 1) `server.js`
Responsibilities introduced/updated:
- Initializes backend service runtime.
- Configures CORS for frontend consumption.
- Exposes API routes:
  - `GET /api/leaderboard`
  - `GET /api/stats`
- Performs startup checks (including cache/readiness handling).

### 2) `utils/cacheHelper.js` (new)
This module introduces robust cache I/O primitives:
- **Atomic JSON writes** (`writeJsonAtomic`) to avoid partial/corrupted files.
- File existence checks.
- Fallback JSON model behavior for missing/invalid cache.
- Compatibility with persistent volume mounts (e.g., Railway `/data`).

### 3) `functions/generateLeaderboard.js`
Core generation logic:
- Traverses public, unarchived organization repositories (GraphQL-driven path).
- Filters merged PRs tagged with the `recode` label.
- Applies **Recode point weights**:
  - Level 1 = 10
  - Level 2 = 30
  - Level 3 = 50
- Aggregates contributor-level data:
  - total points
  - PR count
  - PR details
- Computes streaks based on consecutive active merge days.
- Aggregates org stats:
  - stars, forks, contributors, repo counts
  - discussions count

### 4) `functions/generateCALeaderboard.js`
Enhancements include:
- Integration with atomic cache writing.
- Generation locking to prevent overlapping runs and race conditions.

### 5) `jobs/updateOSLeaderboard.js`
- Schedules OS leaderboard generation via cron.
- Runs at defined interval (every 2 hours as described).

### 6) `jobs/updateCALeaderboard.js`
- Standardizes cron schedule behavior/patterns with the updated approach.

---

## Frontend (`recode-website`) integration changes

> Mentioned in PR as consumer-side migration updates.

### 1) `docusaurus.config.ts`
- Adds `backendApiUrl` in custom fields.
- Removes deprecated client-side `gitToken` exposure.

### 2) `src/lib/statsProvider.tsx`
- Replaces client scraping pipelines with backend API fetches.
- Fetches `/api/leaderboard` and `/api/stats` in parallel.
- Preserves existing date filtering and sorting logic in context state.

### 3) `src/services/githubService.ts`
- Removes dead code and no-longer-needed scraping helpers.

---

## Data Flow in Detail

## A) Scheduled generation flow (backend)

1. Cron job triggers generation cycle.
2. Backend fetches org repository metadata (public + non-archived).
3. Backend fetches merged PRs matching recode criteria.
4. Backend computes:
   - contributor points
   - per-contributor PR details
   - streaks
   - org-level aggregate stats
5. Writes output to cache atomically:
   - `leaderboard.json`
   - `stats.json`
6. API endpoints serve these files directly with metadata (`updatedAt`, flags).

## B) Request-time flow (frontend)

1. App loads Community Stats context.
2. Provider concurrently requests:
   - `GET /api/leaderboard`
   - `GET /api/stats`
3. UI receives precomputed payload quickly.
4. Date-range filtering (week/month/year/all-time) occurs client-side in-memory.
5. UI transitions remain instant without repeat scraping.

---

## Caching Strategy

## Cache artifacts

- `leaderboard.json`
- `stats.json`

## Cache behavior
- Updated by cron (not by every incoming API request).
- Intended for persistent storage path via `CACHE_DIR`.
- Persists across restarts when mounted to a volume.

## Atomic write mechanism (important)
Instead of writing directly to target JSON:
1. Write to temp file.
2. fsync/close.
3. Rename temp → target.

This minimizes risks of:
- Partial writes on process crash.
- Corrupted files during concurrent read/write.
- Inconsistent response payloads.

---

## Concurrency & Safety Controls

- **Generation lock** prevents overlapping job runs.
- Standardized cron intervals reduce scheduling drift and duplicated work.
- Endpoint reads are from stable cache snapshots (post-atomic rename).
- Fallback behavior ensures API resilience if cache is not ready.

---

## API Contract

## 1) `GET /api/leaderboard`

Returns leaderboard dataset and compatibility aliases.

Example shape:

```json
{
  "success": true,
  "updatedAt": 1781548394726,
  "lastUpdated": 1781548394726,
  "generated": true,
  "contributors": [
    {
      "username": "contributor1",
      "avatar": "https://github.com/contributor1.png",
      "profile": "https://github.com/contributor1",
      "points": 60,
      "prs": 2,
      "prDetails": [
        {
          "title": "PR 2 - Docs",
          "url": "https://github.com/recodehive/repo1/pull/2",
          "mergedAt": "2026-06-15T12:00:00Z",
          "repoName": "repo1",
          "number": 2,
          "points": 50
        }
      ],
      "streak": 2
    }
  ]
}
```

### Key fields
- `updatedAt` / `lastUpdated`: cache generation timestamp.
- `generated`: indicates payload originated from generation pipeline.
- `contributors[]`: leaderboard entries with profile, score, PR details, streak.

---

## 2) `GET /api/stats`

Returns org-level aggregate metrics.

Example shape:

```json
{
  "success": true,
  "updatedAt": 1781548394731,
  "lastUpdated": 1781548394731,
  "totalStars": 984,
  "totalForks": 1107,
  "totalContributors": 467,
  "totalRepositories": 10,
  "publicRepositories": 9,
  "discussionsCount": 42
}
```

### Key fields
- Repository ecosystem totals (`totalStars`, `totalForks`, etc.).
- `discussionsCount` included in cached stats response.
- Timestamp parity with generation cycle.

---

## Scoring Model

Contributor points are assigned by labeled PR level according to Recode rules:

- **Level 1** → 10 points  
- **Level 2** → 30 points  
- **Level 3** → 50 points  

Total contributor points are the sum of all qualifying merged PR point values.

---

## Streak Model

Streaks are computed from contributor merge activity dates:

- A day counts as active if contributor has qualifying merge activity.
- Consecutive active days extend streak.
- Break in day-to-day continuity resets current streak sequence logic.

(Exact edge-case interpretation—timezone/day-boundary handling—depends on implementation details in generation function.)

---

## Cron & Refresh Cadence

- Scheduled backend scraper runs **every 2 hours**.
- Frontend reads latest cached snapshot at page load.
- This gives near-real-time leaderboard with bounded API cost and fast UX.

---

## Environment & Deployment

## Required/important environment variables

- `PORT`  
  Backend server port (default noted as 5000).

- `GIT_TOKEN`  
  Private token used by backend to query GitHub APIs.

- `CACHE_DIR`  
  Directory for persistent cache artifacts (`leaderboard.json`, `stats.json`).

## Recommended deployment pattern (Railway example)

1. Deploy backend service.
2. Attach persistent volume.
3. Set `CACHE_DIR` to mounted path (e.g., `/data`).
4. Set secret `GIT_TOKEN`.
5. Ensure frontend has `BACKEND_API_URL` targeting deployed backend domain.

---

## Frontend Integration Contract

Frontend provider should:

1. Fetch `/api/leaderboard` + `/api/stats` in parallel.
2. Handle loading/error states centrally in context.
3. Keep filter/sort transformations local and in-memory.
4. Avoid introducing any direct scraping/tokenized GitHub API calls from client.

---

## Reliability Characteristics

## Improvements delivered

- Lower frontend latency.
- Reduced client complexity.
- Better isolation of secret token usage (server-side).
- Controlled refresh model via scheduler.
- Less risk of runtime failures from GitHub rate limits during page render.

## Remaining known boundary

- Discussions panel still uses restricted token path in existing architecture.
- A dedicated backend proxy for discussions is planned for a future PR.

---

## Testing & Validation Checklist

Use this checklist for regression confidence:

## Backend generation
- [ ] Cron triggers on expected cadence.
- [ ] Generation lock prevents overlapping runs.
- [ ] `leaderboard.json` and `stats.json` are produced in `CACHE_DIR`.
- [ ] Atomic write path does not leave partial files on interrupted write.

## API endpoints
- [ ] `GET /api/leaderboard` returns `success: true` and contributor payload.
- [ ] `GET /api/stats` returns expected aggregate fields.
- [ ] `updatedAt/lastUpdated` reflect latest generation.
- [ ] Fallback behavior works if cache missing on cold start.

## Frontend behavior
- [ ] Provider fetches both endpoints in parallel.
- [ ] Week/month/year/all-time filters still produce expected subsets.
- [ ] Sorting remains stable and responsive.
- [ ] No client GitHub token usage remains in removed paths.

## Deployment verification
- [ ] Persistent volume mounted and writable.
- [ ] Cache persists through backend restart.
- [ ] `BACKEND_API_URL` points to live backend.
- [ ] CORS allows frontend origin(s).

---

## Operational Runbook (Quick)

### If leaderboard appears stale
1. Check backend logs for cron execution timestamps.
2. Verify `GIT_TOKEN` validity/rate limits.
3. Confirm cache files updated in `CACHE_DIR`.
4. Confirm frontend is hitting correct backend URL.

### If API returns fallback/empty data
1. Verify cache files exist and contain valid JSON.
2. Verify generation function completed successfully.
3. Check lock state (stuck lock scenarios).
4. Restart service only after checking persistent volume health.

### If stats mismatch expected GitHub values
1. Verify repository filtering rules (public/unarchived).
2. Verify PR label filters and merged-state conditions.
3. Check discussions count query path and permissions.

---

## Security Notes

- Do not expose `GIT_TOKEN` to frontend bundles.
- Keep token in backend secret manager/environment.
- Ensure CORS is restricted to trusted frontend origins where feasible.
- Avoid logging sensitive headers/tokens in request logs.

---

## Future Enhancements

- Add backend proxy endpoint for discussions data (remove restricted token client dependency).
- Add cache versioning/ETag headers for smarter frontend cache validation.
- Add metrics/telemetry (generation duration, fail counts, cache age).
- Add explicit health endpoint exposing generation freshness.
- Add tests around timezone boundaries for streak calculations.

---

