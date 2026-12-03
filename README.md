# FC Trade Manager — API Tests

**English** | [Português (BR)](README.pt-BR.md)

![Postman](https://img.shields.io/badge/Postman-collection-FF6C37?logo=postman&logoColor=white)
![Newman](https://img.shields.io/badge/Newman-6.x-FF6C37)
![Node.js](https://img.shields.io/badge/Node.js-20%2B-339933?logo=nodedotjs&logoColor=white)

Automated **API test suite** for [FC Trade Manager](https://github.com/fc-trade-manager/backend): a Postman collection run from the command line with **Newman**, producing JUnit and HTML reports. It covers authentication, catalog, prices, watchlist, trades, dashboard, alerts, data isolation between users and health checks, and follows the API section of the [test plan](https://github.com/fc-trade-manager/docs).

> **Unofficial fan project.** It is not affiliated with, endorsed by or connected to Electronic Arts. All data used by the tests is fictional.

---

## Table of contents

- [What is covered](#what-is-covered)
- [Repository structure](#repository-structure)
- [Prerequisites](#prerequisites)
- [Running the suite](#running-the-suite)
- [Environment variables](#environment-variables)
- [Reports](#reports)
- [How the suite works](#how-the-suite-works)
- [Known limitations](#known-limitations)
- [Related repositories](#related-repositories)

---

## What is covered

74 requests in 8 folders. Every request name starts with its test plan ID (`API-AUT-01`, `API-WL-05-A`...), so a failure in the report points straight to the plan.

| Folder | IDs | What it checks |
| --- | --- | --- |
| Authentication (AUT) | `API-AUT` | Register, duplicate e-mail, invalid data, login, refresh token rotation and reuse detection, logout, protected routes without token |
| Catalog (CAT) | `API-CAT` | Public listing, filters (overall, position, rarity, name), pagination, invalid paging, card by id |
| Prices (PRC) | `API-PRC` | Manual price, range validation (200 to 15,000,000), 24h / 7d / 30d history, invalid period, unknown card, manual price over simulated (RN10) |
| Watchlist (WL) | `API-WL` | Add, target validation, duplicates, update, last price and 24h change, sorting, delete |
| Trades and Dashboard | `API-TRD` | Buy and sell, validation, profit after the 5% fee and average cost, selling more than the position, edit and delete consistency, dashboard totals |
| Alerts (ALT) | `API-ALT` | Buy and sell alerts, no duplicates, re-arming, changing a target, mark as read |
| Isolation (ISO) | `API-ISO` | A user cannot read, change or delete another user's watchlist item, trade or alert |
| Health (HLT) | `API-HLT` | `/health` and `/health/ready` |

## Repository structure

```
api-testing/
├── collections/    Postman collection
├── environments/   Postman environments (local test)
├── reports/        Newman output (git-ignored)
└── package.json    Newman and the HTML reporter, plus the run scripts
```

## Prerequisites

- **Node.js 20 or newer**.
- The **API running in test mode**. This is not optional: the alert tests wait for the background service, so it must check quickly and no simulated price may change a card in the middle of a test.

| Setting | Test value | Default |
| --- | --- | --- |
| `PriceAlert:CheckIntervalSeconds` | `5` | `60` |
| `PriceSimulation:Enabled` | `false` | `true` |

With the Docker Compose environment, use the test override (`docker-compose.test.yml`), which already sets both.

Without Docker, set them as environment variables **in the same terminal** that starts the API (they last only for that session):

```powershell
# PowerShell, from the solution folder of the backend
$env:PriceAlert__CheckIntervalSeconds = "5"
$env:PriceSimulation__Enabled = "false"
dotnet run --project FcTradeManager.API --launch-profile http
```

The API must answer at the `baseUrl` of the environment (`http://localhost:5041` by default).

## Running the suite

```bash
npm install            # first time only
npm test               # whole suite, database without price history
npm run test:seeded    # whole suite, database loaded with price_seed.sql
npm run test:folder -- "Alerts (ALT)"   # a single folder
```

Use the folder names exactly as they appear in the collection. To point at another API, override the URL without editing the environment:

```bash
npm test -- --env-var baseUrl=http://localhost:8080
```

In CI use `npm ci` instead of `npm install`.

### Using Postman instead

Import the collection and the environment, pick the environment in the top right corner and run the collection with the Collection Runner. The same requirements about the API apply.

## Environment variables

Set in the file under `environments/`:

| Variable | Default | Meaning |
| --- | --- | --- |
| `baseUrl` | `http://localhost:5041` | Base URL of the API |
| `alertIntervalSeconds` | `5` | Must equal the API's `PriceAlert:CheckIntervalSeconds`. The suite uses it to decide how long to wait for alerts |
| `seeded` | `false` | `true` when the demo prices (`price_seed.sql`) are loaded in the database |

Everything else (tokens, card ids, user names) is created and stored by the suite itself while it runs.

### Why `seeded` exists

The 24h price change depends on a snapshot that is at least 24 hours old, and the API only records prices with the current time. So that old history can only come from the seed, and the opposite case (cards with no history at all) only exists without it. The two scenarios cannot share one database:

| | `seeded=false` | `seeded=true` |
| --- | --- | --- |
| `API-WL-05-A` (change from a snapshot of 24h or more) | skipped | runs |
| `API-WL-05-B` (two recent prices, and a single price) | runs | skipped |

In CI, run the suite twice: once on a clean database and once after loading the seed. For local runs on a database that already has prices, keep `seeded=true` in your own environment file (`*.local.postman_environment.json` is git-ignored).

## Reports

Both are written to `reports/`, which is created automatically:

- `reports/report.html`: visual report with every request, assertion and failure.
- `reports/junit.xml`: for CI systems to publish as test results.

![report](docs/img/report.png)

## How the suite works

- **Self-contained.** Each folder starts by registering a brand-new user, and cards are picked at random, so runs never depend on earlier data and nothing has to be cleaned up. The database grows with every run; reset it with `docker compose down -v` when you want a clean slate.
- **Preconditions in the pre-request script.** Cases that need state (trades, alerts, another user's data) build it through the API before the request under test, and the request itself is the last step of the scenario.
- **Polling, not fixed waits.** Alert tests poll `GET /api/alerts` for a limited time. If the alert does not show up, the setup fails with a message that names the settings above.
- **One assertion helper.** Every request checks the status code, a response time under 1000 ms and, for errors, a `message` (or the validation `errors`).

## Known limitations

- **The 1000 ms check fails the test.** The test plan treats it as a warning, which Newman has no concept of.
- **No simulated price through the API.** `API-PRC-06` checks the RN10 rule as an invariant (no simulated price shares a minute with a manual one); the exact "same minute" case is covered by the backend unit tests.
- **Pipelines** (GitHub Actions and Azure DevOps) are planned and not part of this repository yet.

## Related repositories

| Repository | Description |
| --- | --- |
| [backend](https://github.com/fc-trade-manager/backend) | ASP.NET Core API under test |
| [frontend](https://github.com/fc-trade-manager/frontend) | React interface |
| [price-seed-script](https://github.com/fc-trade-manager/price-seed-script) | Generates `price_seed.sql` |
| [docs](https://github.com/fc-trade-manager/docs) | Requirements and test plan |
| [e2e-testing](https://github.com/fc-trade-manager/e2e-testing) | E2E suite (Playwright) |
| [performance-testing](https://github.com/fc-trade-manager/performance-testing) | Performance suite (k6) |
