# Open Decisions and Verification Gates: Revision 3.3

Date: 2026-12-31. The schedule is decided and not open: exactly three runs a day at 06:00, 12:00 and 18:00, approved 2026-12-31. The owner decided D1 to D5 on 2026-12-31. None of them is open. Section numbers refer to `DESIGN_SPECIFICATION_V3.1.md`, which now holds revision 3.3. The options as first offered are in `history/V3.1/` and, for D5, `history/V3.2/`. A documented rule does not mean that a gate has passed.

## 1. Owner decisions

### 1.1 Decided

| ID | Status | Decision | Still required |
|---|---|---|---|
| D1 Budget | DECIDED 2026-12-31, option A | Proof of concept first, then the overall monthly budget. Claude API limit $3 a month. Claude Pro and Claude Code for development. No Claude API integration or purchase in phases 0 to 5; proof of concept allowed in phase 6 | Overall budget at gate A0. Owner review of the AI results at gate A6 before production AI |
| D2 Single prediction source | DECIDED 2026-12-31, option A | One clearly labelled source may be shown. AI never generates win, draw or loss probabilities | G14, including the 90-minute basis, before any prediction is shown |
| D3 Access | DECIDED 2026-12-31, no login | Shared by URL, not promoted, `noindex` recommended. OAuth, email codes, allowlist, logout and sessions removed. Sharing a URL is not access control | G2, G5, G12 and G15 |
| D4 AI publication | APPROVED 2026-12-31, option B | `MANUAL_REVIEW` for the first 14 days in production; the owner reviews every output. The 30 cases of gate A6 are the only required sample. Six quality criteria. Time alone never activates `AUTO` | Gate A6 before production AI; then all five conditions in 18.7 |
| D5 Owner operations without a login | APPROVED 2026-12-31, option A | Command-line tool on the owner's computer (21.4). No administration page, API or route. Viewing with a read-only credential; changes as signed QStash messages to the existing job endpoint | G16 before production data |
| AI evidence sources | REQUIRED by the owner 2026-12-31 | Every factual statement comes from an approved API or credible web source and can be traced. The model's own knowledge is not a source (17.8) | G5 and G17 |

**Background of D5.** D3 removed the login that protected the administration page. D4 needs a place where only the owner can approve AI text. An unprotected page would let anyone publish. Option B, one owner page protected by a secret or the hosting platform, was not chosen.

**Background of D4.** Two details were open in revision 3.2 and are now answered: the required sample is the 30 cases of gate A6, and the quality criteria are listed in 18.7. Two weeks give only about 15 analyses at $3 a month, so a second sample of 30 would not have fitted.

### 1.2 Still open for the owner

| Question | Until decided | Needed by |
|---|---|---|
| Overall monthly budget, after the provider test (follow-up of D1) | No provider is bought | Gate A0 |
| How old may web news be and still count as current? The existing 72 hours (corroboration) and 14 days (storage) answer other questions | No web item is used as evidence | G17 |
| Final list of approved web sources | All feeds stay disabled; AI uses API data only | G5, G17 |
| Final design approval | No implementation | Before any phase |

### 1.3 Notes

**Effect of the $3 limit** [ESTIMATED]. News classification takes about $1.80. The rest covers about 31 analyses a month, against 208 to 364 matches.

The overall budget is also affected by the quota target. Essential work on a busy day is estimated at 78 requests and may use at most 80% of the limit, so a plan needs at least 98 requests a day. The reported free limit of 100 would pass with a margin of only 2 requests, if assumptions A1 to A4 and A6 in section 22.2 hold. On busy days there would be no tactical metrics.

## 2. Verification gates

| ID | Question | How to check | Blocks | Result |
|---|---|---|---|---|
| G1 | Does a provider cover the current season, seven competitions and each field? What are its limits and reset time? How does it mark unknown kick-off times? Does essential busy-day work stay at or below 80% of the limit? Are assumptions A1 to A5 true? (Assumption A6 is measured in phase 3) | Provider test, section 10.3 | Phase 3 real data | Not started |
| G2 | May its data and crests be stored, and shown on a website that anyone with the URL can open? | Read terms; ask support | Phase 3 real data | Not started |
| G3 | Is there a second independent forecaster? | Search and terms check | Prediction spread only | None identified |
| G4 | Is there a permitted source of predicted lineups? | Search and terms check | That feature only | None identified |
| G5 | Which RSS feeds are allowed, also for a website without access control? | Review each feed | Phase 6 news | Not started |
| G6 | Upstash: scripts, command counting, backups, region | Test database and console | Phase 2 | Not started |
| G7 | QStash: three schedules, time zone, retry timing, limits | Test schedule | Phase 3 | Documents read; not tested |
| G8 | Was: limits and cost of the sign-in option | None | Nothing | **N/A since D3.** Number not reused |
| G9 | Real token counts, models and prices | Phase 6 proof of concept, within $3 a month | Gate A6 | Prices read; tokens estimated |
| G10 | Limits and cost of private backup storage | Vendor page and test | Phase 2 | Private mode confirmed; limits unknown |
| G11 | Alert channel and outside monitor | Choose and test | Phase 7 | Not started |
| G12 | Vercel: permitted use without a login, region, preview protection that leaves the production domain open | Terms, console | Phase 1 preview deployments and release to users | Region choice confirmed; preview protection reported on all plans; rest open |
| G13 | Vietnamese wording | Native speaker review | Phase 8 | Not started |
| G14 | Does every displayed source, including a single approved one, cover 90 minutes? Only when two or more forecasters are averaged or compared: are they independent? A second source is not required | Provider documents or support | Any prediction display | Not started |
| G15 | Can public traffic use up the Redis allowance and stop the scheduled runs? Which protection works before Redis? | Measure commands per view; compare a firewall rate limit with short shared caching | Phase 3 real data | Not started |
| G16 | Owner tool: is there an Upstash credential that cannot write? How far does a QStash token reach, and can it be limited? Is the operating system's credential store suitable? Do signature, single execution and audit work? | Vendor pages, then a test without production data | Phase 3 real data | Not started |
| G17 | AI evidence: is the web source list approved, is the age limit for news set, does every evidence item have complete provenance, and are conflicts handled as in 17.8? | Owner decision for the list and limit; test cases in 25.3 | Web evidence and gate A6 | Not started |

## 3. Assumptions to confirm during review

| Assumption | Section |
|---|---|
| Losing up to 24 hours of non-rebuildable data is acceptable | 14.2 |
| Analysis runs once a day, in `R18`, for the next 24 hours 45 minutes | 17.3 |
| Data for night matches may be nine hours old at kick-off | 27.3 |
| Absences, first prediction requests and lineups before kick-off are essential; second prediction requests, tactics and lineups of finished matches are optional | 22.2 |
| At `R18`, 1 match on an average day and 2 on a busy day still need a first prediction request. Provisional; no data yet (A6) | 22.2 |
| A first prediction request is deferred to the next `R12` only for kick-offs after that run's deadline, 13:30. Derived from the existing deadline; no provider response time has been measured | 22.3 |
| Rate limit of 120 requests a minute now applies to a network address, not to a user | 21.5 |
| Real data is not deployed to production before G15 passes, because the site is reachable without a login | 21.2 |
| A single unofficial news report is not shown in commentary, and a conflict between news and API data appears only as "sources do not agree". This follows from quality criterion 4 of D4 | 16.3, 17.8 |
| Read-only viewing operations with the owner tool leave no audit entry. Every state-changing owner operation and every refused operation has one | 21.4 |
| The audit log keeps the last 500 operations | 12.3 |
| The key-absence flag may stay hidden while the lineup backlog is incomplete | 9.4, 22.3 |
| A match without a time closes its detail page when its source date begins | 7.1 |
| All thresholds are starting values, including the 80% and 90% quota levels | 17.4, 18.4, 22.3 |
