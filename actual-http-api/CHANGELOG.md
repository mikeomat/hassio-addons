## [26.12.1] - 2026-12-17

**Upstream Release:** [26.12.1](https://github.com/jhonderson/actual-http-api/releases/tag/26.12.1)

**Please upgrade.** This release fixes an authentication bypass
([GHSA-2g58-j3cv-r8qx](https://github.com/jhonderson/actual-http-api/security/advisories/GHSA-2g58-j3cv-r8qx)).

### Impact
In versions before 26.12.1, these endpoints could be read without an API key:

- `GET /v1/budgets` (budget names, sync IDs, owner/user IDs)
- `GET /v1/actualhttpapiversion` (server version)

### Changes
- All `/v1` routes now require the `x-api-key` header in production.
- API keys are now compared in constant time.

### Action needed
- Upgrade to 26.12.1.
- Add `x-api-key` to any health checks or monitors that call these endpoints.
- Unknown `/v1` paths without a valid key now return 403 instead of 404.

### What's Changed
* chore: bump js-yaml from 5.5.0 to 5.5.1 by @dependabot[bot] in https://github.com/jhonderson/actual-http-api/pull/158
* chore: bump js-yaml from 5.5.1 to 5.6.0 by @dependabot[bot] in https://github.com/jhonderson/actual-http-api/pull/159
* https://github.com/jhonderson/actual-http-api/commit/4229c1c15b5976634fd716eaeace91164ef450d4, thanks @kstimp 

**Full Changelog**: https://github.com/jhonderson/actual-http-api/compare/26.12.0...26.12.1

Thanks to @kstimp for reporting this issue and contributing the fix.

---


## [26.12.0] - 2026-12-01

**Upstream Release:** [26.12.0](https://github.com/jhonderson/actual-http-api/releases/tag/26.12.0)

- https://github.com/jhonderson/actual-http-api/pull/153: feat: apply a category's goal templates for a month, and preview the amount. Thanks @nowak-mariusz
- https://github.com/jhonderson/actual-http-api/pull/156: feat: sign in to Actual with a session token instead of the password. Thanks @acolombo11
- https://github.com/jhonderson/actual-http-api/pull/157: feat: close the Actual client after a period without requests. Thanks @nowak-mariusz

**Full Changelog**: https://github.com/jhonderson/actual-http-api/compare/26.11.0...26.12.0

---


## [26.11.0] - 2026-11-02

**Upstream Release:** [26.11.0](https://github.com/jhonderson/actual-http-api/releases/tag/26.11.0)

**Full Changelog**: https://github.com/jhonderson/actual-http-api/compare/26.10.1...26.11.0

---


## [26.10.1] - 2026-10-27

**Upstream Release:** [26.10.1](https://github.com/jhonderson/actual-http-api/releases/tag/26.10.1)

## What's Changed
* chore: bump dotenv from 18.0.4 to 18.0.5 by @dependabot[bot] in https://github.com/jhonderson/actual-http-api/pull/141
* chore: bump supertest from 7.3.0 to 7.3.1 by @dependabot[bot] in https://github.com/jhonderson/actual-http-api/pull/142
* chore: bump js-yaml from 5.4.2 to 5.4.3 by @dependabot[bot] in https://github.com/jhonderson/actual-http-api/pull/143
* chore: bump dotenv from 18.0.5 to 18.0.6 by @dependabot[bot] in https://github.com/jhonderson/actual-http-api/pull/144
* chore: bump express from 5.2.1 to 5.3.0 by @dependabot[bot] in https://github.com/jhonderson/actual-http-api/pull/145
* chore: bump dotenv from 18.0.6 to 18.0.7 by @dependabot[bot] in https://github.com/jhonderson/actual-http-api/pull/146
* feat: expose the bank reported balance as include_bank_balance by @PhilRW in https://github.com/jhonderson/actual-http-api/pull/147
* chore: bump dotenv from 18.0.7 to 18.0.8 by @dependabot[bot] in https://github.com/jhonderson/actual-http-api/pull/148
* chore: bump dotenv from 18.0.8 to 18.0.9 by @dependabot[bot] in https://github.com/jhonderson/actual-http-api/pull/150


**Full Changelog**: https://github.com/jhonderson/actual-http-api/compare/26.10.0...26.10.1

---


## [26.10.0] - 2026-10-04

**Upstream Release:** [26.10.0](https://github.com/jhonderson/actual-http-api/releases/tag/26.10.0)

## What's Changed
* chore: bump jest from 30.5.0 to 30.5.1 by @dependabot[bot] in https://github.com/jhonderson/actual-http-api/pull/128
* Expose importBudget as POST /budgets/import by @x-rous in https://github.com/jhonderson/actual-http-api/pull/127
* chore: bump js-yaml from 5.4.1 to 5.4.2 by @dependabot[bot] in https://github.com/jhonderson/actual-http-api/pull/129
* chore: bump dotenv from 17.4.2 to 18.0.0 by @dependabot[bot] in https://github.com/jhonderson/actual-http-api/pull/130
* chore: bump jest from 30.5.1 to 30.5.2 by @dependabot[bot] in https://github.com/jhonderson/actual-http-api/pull/131
* chore: bump dotenv from 18.0.0 to 18.0.1 by @dependabot[bot] in https://github.com/jhonderson/actual-http-api/pull/132
* chore: bump dotenv from 18.0.1 to 18.0.2 by @dependabot[bot] in https://github.com/jhonderson/actual-http-api/pull/133
* chore: bump supertest from 7.2.2 to 7.3.0 by @dependabot[bot] in https://github.com/jhonderson/actual-http-api/pull/134
* chore: bump dotenv from 18.0.2 to 18.0.3 by @dependabot[bot] in https://github.com/jhonderson/actual-http-api/pull/135
* chore: bump dotenv from 18.0.3 to 18.0.4 by @dependabot[bot] in https://github.com/jhonderson/actual-http-api/pull/136
* chore: bump version to 26.10.0 by @x-rous in https://github.com/jhonderson/actual-http-api/pull/138
* feat: add schedule notes endpoints by @nowak-mariusz in https://github.com/jhonderson/actual-http-api/pull/137
* feat: add transaction merge and set preference new endpoints introduced in v26.10.0 by @x-rous in https://github.com/jhonderson/actual-http-api/pull/139

## New Contributors
* @nowak-mariusz made their first contribution in https://github.com/jhonderson/actual-http-api/pull/137

**Full Changelog**: https://github.com/jhonderson/actual-http-api/compare/26.9.0...26.10.0

---


## [26.9.0] - 2026-09-04

**Upstream Release:** [26.9.0](https://github.com/jhonderson/actual-http-api/releases/tag/26.9.0)

## What's Changed
* chore: bump js-yaml from 5.2.3 to 5.3.0 by @dependabot[bot] in https://github.com/jhonderson/actual-http-api/pull/115
* chore: bump js-yaml from 5.3.0 to 5.4.1 by @dependabot[bot] in https://github.com/jhonderson/actual-http-api/pull/118
* chore: bump jest from 30.4.2 to 30.5.0 by @dependabot[bot] in https://github.com/jhonderson/actual-http-api/pull/119
* Upgrade @actual-app/api to 26.9.0 and expose payeeNameNormalization by @x-rous in https://github.com/jhonderson/actual-http-api/pull/121
* Expose budget preferences as GET /budgets/{budgetSyncId}/preferences (26.8.0) by @x-rous in https://github.com/jhonderson/actual-http-api/pull/126
* Expose account groups CRUD endpoints (26.9.0) by @x-rous in https://github.com/jhonderson/actual-http-api/pull/123
* fix: the api endpoints accept a budgetsyncid paramet... in rules.js by @anupamme in https://github.com/jhonderson/actual-http-api/pull/112
* Export budget through the official exportBudget API and drop archiver (26.8.0) by @x-rous in https://github.com/jhonderson/actual-http-api/pull/125

## New Contributors
* @anupamme made their first contribution in https://github.com/jhonderson/actual-http-api/pull/112

**Full Changelog**: https://github.com/jhonderson/actual-http-api/compare/26.8.1...26.9.0

---


## [26.8.1] - 2026-08-09

**Upstream Release:** [26.8.1](https://github.com/jhonderson/actual-http-api/releases/tag/26.8.1)

## What's Changed
* chore: bump js-yaml from 5.2.2 to 5.2.3 by @dependabot[bot] in https://github.com/jhonderson/actual-http-api/pull/113

**Full Changelog**: https://github.com/jhonderson/actual-http-api/compare/26.8.0...26.8.1

---


## [26.8.0] - 2026-08-03

**Upstream Release:** [26.8.0](https://github.com/jhonderson/actual-http-api/releases/tag/26.8.0)

## What's Changed
* chore: bump js-yaml from 5.2.1 to 5.2.2 by @dependabot[bot] in https://github.com/jhonderson/actual-http-api/pull/110
* Fix encrypted budget reopen handling by @antoncuranz in https://github.com/jhonderson/actual-http-api/pull/111


**Full Changelog**: https://github.com/jhonderson/actual-http-api/compare/26.7.0...26.8.0

---


## [26.7.0] - 2026-07-03

**Upstream Release:** [26.7.0](https://github.com/jhonderson/actual-http-api/releases/tag/26.7.0)

## What's Changed
* chore: bump js-yaml from 4.2.0 to 5.0.0 by @dependabot[bot] in https://github.com/jhonderson/actual-http-api/pull/104
* chore: bump js-yaml from 5.0.0 to 5.1.0 by @dependabot[bot] in https://github.com/jhonderson/actual-http-api/pull/105
* chore: bump js-yaml from 5.1.0 to 5.2.0 by @dependabot[bot] in https://github.com/jhonderson/actual-http-api/pull/106
* feat: Add consolidated account balances endpoint with optional filtering by @patterueldev in https://github.com/jhonderson/actual-http-api/pull/55
* chore: bump js-yaml from 5.2.0 to 5.2.1 by @dependabot[bot] in https://github.com/jhonderson/actual-http-api/pull/107
* chore: bump @actual-app/api from 26.6.0 to 26.7.0 by @dependabot[bot] in https://github.com/jhonderson/actual-http-api/pull/108


**Full Changelog**: https://github.com/jhonderson/actual-http-api/compare/26.6.1...26.7.0

---


## [26.6.1] - 2026-06-09

**Upstream Release:** [26.6.1](https://github.com/jhonderson/actual-http-api/releases/tag/26.6.1)

## What's Changed
* fix: [C5] fix export endpoint broken by archiver v8 ESM upgrade by @x-rous in https://github.com/jhonderson/actual-http-api/pull/92
* fix: [C1] replace forEach with for...of in deleteTransactions by @x-rous in https://github.com/jhonderson/actual-http-api/pull/88
* fix: [C2] replace internal note API usage with official getNote/updateNote by @x-rous in https://github.com/jhonderson/actual-http-api/pull/89
* fix: [C3] parse cutoff_date as local Date to avoid UTC timezone offset by @x-rous in https://github.com/jhonderson/actual-http-api/pull/90
* fix: [C4] use URL ruleId as authoritative source in updateRule route by @x-rous in https://github.com/jhonderson/actual-http-api/pull/91
* fix: [P1] forward initialBalance in createAccount by @x-rous in https://github.com/jhonderson/actual-http-api/pull/93
* fix: [P2] forward hidden filter in getCategories and getCategoryGroups by @x-rous in https://github.com/jhonderson/actual-http-api/pull/94
* fix: [P3] forward resetNextDate in updateSchedule by @x-rous in https://github.com/jhonderson/actual-http-api/pull/95
* chore: [P5][D6] fix budget month Swagger schema accuracy by @x-rous in https://github.com/jhonderson/actual-http-api/pull/96
* fix: [M3] swap deprecated runQuery for official aqlQuery internally by @x-rous in https://github.com/jhonderson/actual-http-api/pull/100
* feat: [M2] expose getCommonPayees as GET /common-payees endpoint by @x-rous in https://github.com/jhonderson/actual-http-api/pull/98
* feat: [M1] expose getIDByName as GET /id-by-name endpoint by @x-rous in https://github.com/jhonderson/actual-http-api/pull/97

**Full Changelog**: https://github.com/jhonderson/actual-http-api/compare/26.6.0...26.6.1

---


## [26.6.0] - 2026-06-03

**Upstream Release:** [26.6.0](https://github.com/jhonderson/actual-http-api/releases/tag/26.6.0)

## What's Changed
* chore: bump archiver from 7.0.1 to 8.0.0 by @dependabot[bot] in https://github.com/jhonderson/actual-http-api/pull/83
* chore: bump jest from 30.4.0 to 30.4.2 by @dependabot[bot] in https://github.com/jhonderson/actual-http-api/pull/84
* chore: bump swagger-jsdoc from 6.2.8 to 6.3.0 by @dependabot[bot] in https://github.com/jhonderson/actual-http-api/pull/85
* chore: bump js-yaml from 4.1.1 to 4.2.0 by @dependabot[bot] in https://github.com/jhonderson/actual-http-api/pull/86
* Bumping actual nodejs api version from 26.5.2 to 26.6.0

**Full Changelog**: https://github.com/jhonderson/actual-http-api/compare/26.5.2...26.6.0

---


## [26.5.2] - 2026-05-10

**Upstream Release:** [26.5.2](https://github.com/jhonderson/actual-http-api/releases/tag/26.5.2)

## What's Changed
* chore: bump jest from 30.3.0 to 30.4.0 by @dependabot[bot] in https://github.com/jhonderson/actual-http-api/pull/82

**Full Changelog**: https://github.com/jhonderson/actual-http-api/compare/26.5.0...26.5.2

Use `docker pull jhondersonyy/actual-http-api:26.5.2` or `docker pull jhonderson/actual-http-api:latest`

---


## [26.5.0] - 2026-05-05

**Upstream Release:** [26.5.0](https://github.com/jhonderson/actual-http-api/releases/tag/26.5.0)

## What's Changed
* feat: Add endpoints to set and delete notes by @ansidian in https://github.com/jhonderson/actual-http-api/pull/75
* chore: bump dotenv from 17.4.1 to 17.4.2 by @dependabot[bot] in https://github.com/jhonderson/actual-http-api/pull/76
* chore: enhance importTransactions to accept options for defaultCleare… by @cgrinds in https://github.com/jhonderson/actual-http-api/pull/79
* chore: bump @actual-app/api from 26.4.0 to 26.5.0 by @dependabot[bot] in https://github.com/jhonderson/actual-http-api/pull/80

## New Contributors
* @ansidian made their first contribution in https://github.com/jhonderson/actual-http-api/pull/75
* @cgrinds made their first contribution in https://github.com/jhonderson/actual-http-api/pull/79

**Full Changelog**: https://github.com/jhonderson/actual-http-api/compare/26.4.0...26.5.0

Use `docker pull jhondersonyy/actual-http-api:26.5.0` or `docker pull jhonderson/actual-http-api:latest`

---


## [26.4.0] - 2026-04-07

**Upstream Release:** [26.4.0](https://github.com/jhonderson/actual-http-api/releases/tag/26.4.0)

## What's Changed
* chore: bump jest from 30.2.0 to 30.3.0 by @dependabot[bot] in https://github.com/jhonderson/actual-http-api/pull/66
* fix bug in deleteRule function parameter Fixes #67 by @x-rous in https://github.com/jhonderson/actual-http-api/pull/68
* chore: bump dotenv from 17.3.1 to 17.4.0 by @dependabot[bot] in https://github.com/jhonderson/actual-http-api/pull/69
* chore: bump dotenv from 17.4.0 to 17.4.1 by @dependabot[bot] in https://github.com/jhonderson/actual-http-api/pull/73
* chore: bump @actual-app/api from 26.3.0 to 26.4.0 by @dependabot[bot] in https://github.com/jhonderson/actual-http-api/pull/74

## New Contributors
* @x-rous made their first contribution in https://github.com/jhonderson/actual-http-api/pull/68

**Full Changelog**: https://github.com/jhonderson/actual-http-api/compare/26.3.0...26.4.0

Use `docker pull jhondersonyy/actual-http-api:26.4.0` or `docker pull jhonderson/actual-http-api:latest`

---


## [26.3.0] - 2026-03-08

**Upstream Release:** [26.3.0](https://github.com/jhonderson/actual-http-api/releases/tag/26.3.0)

Changes:
- Upgrading actual-api dependency to version `26.3.0`
- use Actual‑QL for accounts/balancehistory to make it more efficient

Use `docker pull jhondersonyy/actual-http-api:26.3.0` or `docker pull jhonderson/actual-http-api:latest`

---


## [26.2.1] - 2026-02-25

**Upstream Release:** [26.2.1](https://github.com/jhonderson/actual-http-api/releases/tag/26.2.1)

Changes:
- Upgrading actual-api dependency to version `26.2.1`
- Added run-query route by @snqyz in https://github.com/jhonderson/actual-http-api/pull/56

Use `docker pull jhondersonyy/actual-http-api:26.2.1` or `docker pull jhonderson/actual-http-api:latest`

---


## [26.2.0] - 2026-02-04

**Upstream Release:** [26.2.0](https://github.com/jhonderson/actual-http-api/releases/tag/26.2.0)

Changes:
- Adding support for custom host and port for swagger through environment variables (thanks to @PhilRW)
- Upgrading actual-api dependency to version `26.2.0` (thanks to @kvakulo)

Use `docker pull jhondersonyy/actual-http-api:26.2.0` or `docker pull jhonderson/actual-http-api:latest`

---


## [26.1.0] - 2026-01-07

**Upstream Release:** [26.1.0](https://github.com/jhonderson/actual-http-api/releases/tag/26.1.0)

Changes:
- Add support for merging payees (thanks to [snqyz](https://github.com/snqyz) 🎉)
- Upgrading actual-api dependency to version `26.1.0`

Use `docker pull jhonderson/actual-http-api:26.1.0` or `docker pull jhonderson/actual-http-api:latest`

---


## [25.12.0] - 2025-12-04

**Upstream Release:** [25.12.0](https://github.com/jhonderson/actual-http-api/releases/tag/25.12.0)

Changes:
- Add support for deleting transactions in batch
- Add support for secrets
- Upgrading actual-api dependency to version `25.12.0`

Use `docker pull jhonderson/actual-http-api:25.12.0` or `docker pull jhonderson/actual-http-api:latest`

---


