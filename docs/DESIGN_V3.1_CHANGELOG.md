# Changelog: Design Specification V3 to V3.3

Date: 2026-12-31. "Resolved" means the specification now contains a rule. It does not mean that an outside service was tested or that code exists.

## Revision 3.3: D4 completed, D5, and AI evidence sources

Date: 2026-12-31. Documentation only. This is **not** the final design approval, and no gate has passed. The revision 3.2 state of all four documents is kept unchanged in `history/V3.2/`.

**New decisions**

| ID | Decision | Change | Sections changed |
|---|---|---|---|
| R33-01 | D5, option A | Owner command-line tool. Viewing with a read-only credential; changes as signed QStash messages to the existing job endpoint; confirmation and audit log. New key `ops:audit` | 1.3, 1.4, 2.2, 2.3, 5.1, 12.3, 14.1, 19.8, 20.1, 21.2, 21.4, 21.5, 23.3, 25.3, 26, 27, 28 |
| R33-02 | AI evidence sources policy | Only approved APIs and approved web sources. Each evidence item stores its origin and full provenance; each claim is a fact or an interpretation; rules for old data, conflicts, abstention and the model's own knowledge | 1.3, 2.2, 3.7, 6.8, 10.2, 16.1, 16.2, 16.3, 17.1, 17.3, 17.4, 17.6, 17.7, 17.8, 25.3, 26, 27, 28 |
| R33-03 | D4 quality criteria | Six criteria for the manual review; one critical error keeps manual review on | 1.3, 18.7, 25.3 |

**Clarifications of existing decisions**

| ID | Subject | Change | Sections changed |
|---|---|---|---|
| R33-04 | D4 sample | The 30 cases of gate A6 are the only required sample. Every output of the first 14 days is reviewed. The five conditions stay. The setting value `REVIEW_THEN_AUTO` is now `MANUAL_REVIEW`, because nothing changes by itself | 1.3, 2.2, 2.3, 18.7, 22.5, 25.3, 27.1 |
| R33-05 | G14 | The 90-minute basis applies to every displayed source, also a single one. Independence applies only when two or more are averaged or compared. The requirement is not weaker | 8.1, 27.2 |
| R33-06 | Checklist and version table | The checklist shows separately: decided, documented, implemented, verified, approved | 1.2, 28 |

**Consistency corrections**

| ID | Contradiction | Correction | Sections changed |
|---|---|---|---|
| R33-07 | Commentary could show a single unofficial report as "chưa xác nhận", but D4 criterion 4 excludes unverified and conflicting claims | Only `OFFICIAL` or `MULTIPLE_PUBLISHERS` news is evidence. A conflict becomes a `GAP` item | 3.7, 16.2, 16.3, 17.4, 17.6, 17.8, 27.3 |
| R33-08 | News is deleted after 14 days, but an analysis is kept longer, so its source could be lost | Provenance is copied into the analysis | 17.6, 17.8 |
| R33-09 | Secrets were allowed only in the production environment, but the owner tool needs two credentials | Exception stated, with rules | 21.4, 21.5 |
| R33-10 | The release checklist asked for an audit entry for every owner operation, but viewing leaves none (21.4) | Checklist wording now follows 21.4: state-changing and refused operations have an entry, read-only viewing does not. The audit rules are unchanged | 28 |

- **New gates:** G16 (owner tool) and G17 (AI evidence). None has started.
- **Unchanged:** D1 to D3, the $3 limit, three schedules, all quota figures and reservations, retries, safe-defer rule, technology, RSS as the only way to read web sources, assumptions A1 to A6, and the acceptance of gate A6.

## Revision 3.2: owner decisions D1 to D4

Date: 2026-12-31. Documentation only. This records decisions; it is **not** the final design approval. The last V3.1 state of all four documents is kept unchanged in `history/V3.1/`. File names stay the same, so existing references still work.

| ID | Decision | Change | Sections changed |
|---|---|---|---|
| R32-01 | D1, option A | Proof of concept first; overall budget at gate A0. Claude API limit $3 a month, none before phase 6. Estimate recalculated: about 31 analyses a month, was 84 at $5 | 1.3, 2.2, 2.3, 10.3, 10.4, 18.4, 18.5, 22.5, 22.6, 25.3, 26, 27.1, 27.3, 28 |
| R32-02 | D2, option A | One labelled source allowed. G14 stays required | 1.3, 2.2, 2.3, 6.4, 10.2, 22.5, 25.3, 26, 27.1, 28 |
| R32-03 | D3, no login | Login, OAuth, email codes, allowlist, logout, sessions, user records and administration page removed. The allowlist decision of 2026-12-31 is `SUPERSEDED` | 1.3, 1.5, 2.2, 2.3, 3.4, 5.1, 5.6, 6.2, 9.5, 12.1, 12.3, 12.4, 14.1 to 14.4, 15, 16.5, 17.6, 17.7, 18.1, 18.2, 19.1, 19.8, 20.1 to 20.3, 21, 22.3, 22.5, 22.6, 23, 25, 26, 27, 28 |
| R32-04 | D4, option B | Owner review first; five conditions before automatic publication, never by time alone. Gate A6 unchanged | 1.3, 2.2, 2.3, 18.2, 18.7, 22.5, 25.3, 26, 27.1, 28 |
| R32-05 | Result of D3 and D4 | New open decision D5: how the owner approves AI text and starts manual actions without a login | 1.4, 2.3, 21.4, 27.1 |

| Gate | Change |
|---|---|
| G2, G5 | Must now cover display on a website without access control |
| G8 | N/A. The number is not reused |
| G9 | Measured in the phase 6 proof of concept and blocks gate A6. Before, it blocked the start of phase 6, although no API use is allowed earlier |
| G12 | Preview protection must leave the production domain open. The two documents named different blocked steps; they now agree |
| G15 | New: public traffic must not use up the Redis allowance |
| G1, G14 | Unchanged as requirements |

- **Kept after removing the login:** input validation, rate limiting (now for each address), secret handling, security headers, signed job endpoints, SSRF rules, encrypted backups, previews without production secrets.
- **Redis:** the seven `auth:*` keys are removed. One key, `limit:{scope}:{subject}`, keeps the rate limit. Application data, quota, locks and all other keys are unchanged.
- **Clarified:** version table (1.2); gate A6 (30 AI cases) and assumption A6 (first prediction requests at `R18`) are different things (1.4).
- **Unchanged:** seven competitions, three schedules, no live score, news as AI input only, AI only on material change, all quota figures and reservations, retries, safe-defer rule, assumptions A1 to A6.
- Entries below that mention sign-in, D3 options or P1-16 describe earlier versions.

## Revision 3 clarification: first prediction terms and the defer boundary

Date: 2026-12-31. Documentation correction only. It is not an owner approval and changes no quota figure.

| ID | What was unclear | Correction | Sections changed |
|---|---|---|---|
| R3-09 Terms | "First prediction" meant a request, an answer or stored data. The context called every missing prediction essential, but 19.2 made a retry after an empty answer optional | First prediction request, successful provider response and first prediction data are defined. The existing policy is kept: only a successful response without data makes the retry at `R18` optional | 17.3, 19.1, 19.2, 19.3, 19.4, 19.7, 22.2, 22.3, 25.3 |
| R3-10 Defer boundary | A refused request could be deferred to `R12` for a kick-off from 12:00, the moment that run starts | Deferred only for kick-offs after 13:30, the existing deadline of `R12`, up to 18:45. The same boundary applies to a first request when the time is published after `R18`. Class, quota, status and log are stated | 19.2, 22.3, 25.3, 27.3 |

- **Acceptance tests in 25.3:** one case for each situation at `R12`; defer cases for 12:00, 12:01, 13:30, 15:00, 18:45, 03:00 and a second refusal.
- **Unchanged:** all quota figures, 80% target, 90% ceiling, `used` and `held`, reserves, priorities, retries, snapshot, AI evidence rules, three schedules, D1 to D4, and A6 as a provisional assumption.

## Revision 3 correction: first predictions at R18

Date: 2026-12-31. This corrects the quota figures of revision 3 below. The earlier text is kept as history. It is not an owner approval.

| ID | What was inconsistent | Correction | Sections changed |
|---|---|---|---|
| R3-06 First prediction | 19.2 let `R18` fetch a missing first prediction, but 22.2 did not count or reserve it. 19.2 also said that every match has one before analysis | Three kinds of prediction request defined. `R18` first predictions are essential, with a provisional allowance of 1 / 2 (A6) | 1.2, 10.3, 17.3, 18.2, 19.1, 19.2, 19.3, 19.4, 19.7, 22.2, 22.3, 24.2, 25.3, 27.3 |
| R3-07 Reservation | No rule held these requests, or said what happens when they do not fit | Held from `R12` on. Refusal, deferral, alert and analysis without a prediction are defined | 17.3, 18.2, 19.7, 22.3, 25.3 |
| R3-08 Weekly check | It was unclear whether the daily totals include it | Not included. Monday totals are shown separately | 19.3, 22.2, 22.3, 25.3 |

| Estimate, average / busy | Before | Corrected |
|---|---|---|
| `R12` essential | 26 / 39 | 26 / 39 |
| `R18` essential | 15 / 16 | 16 / 18 |
| `R06` essential | 21 / 21 | 21 / 21 |
| Essential | 62 / 76 | 63 / 78 |
| Optional | 45 / 94 | 45 / 94 |
| All planned work, Tuesday to Sunday | 107 / 170 | 108 / 172 |
| All planned work, Monday, at most | Not stated | 115 / 179 |
| Smallest daily limit for essential work | 95 | 98 |
| Margin on a busy day with a limit of 100 | 4 | 2 |

- **Acceptance tests added in 25.3:** time confirmed after `R12`; `R12` did not run; failed first request; refused and deferred request; analysis without a prediction; duplicate prevention; provider without a prediction; allowance in the daily plan; protection from optional work; release of the allowance; Monday total. Existing cases were recalculated: 27 and 28 matches, and 96 requests.
- **Unchanged:** three runs at 06:00, 12:00 and 18:00, the 80% target and 90% ceiling, the `R06` reserve, the immutable snapshot, the AI evidence rules, the class of every other request, and D1 to D4.
- `PROJECT_CONTEXT.md` was brought up to date. Interpretation 1 in section 4 is therefore out of date where it says that the context mentions results only at 06:00.

## Revision 3: three daily runs

Date: 2026-12-31. Owner decision, approved 2026-12-31: exactly three runs a day at 06:00, 12:00 and 18:00 (`R06`, `R12`, `R18`). The schedule 06:00, 12:00, 17:00, 22:00 is `SUPERSEDED`.

| ID | Change | Sections changed |
|---|---|---|
| R3-01 Schedule | `R17` and `R22` replaced by `R18` in schedules, run identifiers, order, deadlines and diagrams | 15, 19, 28, 1.2, 1.3, 2.2, 7.3, 9.2, 12.4, 12.5, 14.3, 17.6, 19.1, 19.2, 19.4, 19.5, 20.2, 22.1, 25.3, 26 phase 3, 27.2 |
| R3-02 Quota | Recalculated for each run without assuming grouped match requests. Lineups of finished matches are now optional, with a backlog | 9.4, 10.3, 10.4, 19.2, 19.3, 22.2, 22.3, 22.4, 25.3, 27.1 |
| R3-03 Snapshot | The `R06` and `R12` match list is stored once and never changed. Before, only the selection time was stored | 7.5, 12.3, 19.4, 19.7, 25.3 |
| R3-04 Freshness | New `staleAfter` rules for one essential collection a day | 24.2, 25.3 |
| R3-05 AI window | `R18` is the only AI run. The window is 45 minutes to 24 hours 45 minutes, so an 18:30 match is not missed. `R12` fetches first predictions for the same window | 16.2, 17.3, 17.4, 18.3, 18.4, 18.5, 18.6, 18.7, 25.3, 27.1, 27.3 |

| Estimate, average / busy | Four runs (`SUPERSEDED`) | Three runs |
|---|---|---|
| Essential | 71 / 87 | 62 / 76 |
| Optional | 32 / 67 | 45 / 94 |
| All planned work | 103 / 154 | 107 / 170 |

Optional work rises because the earlier figure counted 20 matches per lineup request, which is not verified. The number of requests actually sent stays below the target.

## Revision 2: four corrections

Date: 2026-12-31. The schedule and quota figures in this part describe revision 2. Four runs a day are `SUPERSEDED` by revision 3.

| ID | Problem in the first draft | Correction | Sections changed |
|---|---|---|---|
| R2-01 Match time | `kickoffAt` was required, so a match with only a date needed an invented time | `kickoffAt` may be `null`; added `matchDate`, `matchDateTimeZone` and the state `AWAITING_UPDATE`; removed `kickoffTimeConfirmed`; defined sorting and lifecycle | 1.2, 3.7, 5.4, 6.1, 7.1, 7.2, 7.4, 8.2, 8.7, 10.3, 11.1, 11.5, 11.7, 11.8, 12.1, 12.3, 13.3, 17.3, 17.4, 19.2, 20.2, 25.3, 25.4, 27.2, 27.3, 28 |
| R2-02 Provider quota | The test asked for use below 90%, while a busy day needed up to 140 requests; the example had nothing to spare | 80% target, 90% ceiling, essential and optional classes, rules for skipped tactics | 9.5, 10.3, 10.4, 19.2, 19.3, 2.3, 22.2 to 22.4 (22.4 is new), 22.5 and 22.6 (renumbered), 23.2, 24.2, 25.3, 26 phase 3, 27.1, 27.2, 28 |
| R2-03 AI evidence | Summary and uncertainties had no evidence; one changed fact hid the whole commentary | Every sentence is a claim with evidence; values inserted by code; two-stage validation; state for each claim | 6.8, 12.3, 17.1, 17.2, 17.5, 17.6, 17.7, 18.1 to 18.5, 25.3, 25.4, 26 phase 6, 28 |
| R2-04 Reconciliation | `R12` ignored matches that became eligible after `R06` | `R06` and `R12` use the same selection from `idx:pending` | 1.3, 7.5, 12.3, 19.1 to 19.4, 19.7, 22.2, 23.2, 25.3, 26 phase 3, 27.3, 28 |

Consequences:

- Former sections 22.4 and 22.5 are now 22.5 and 22.6.
- With the `R12` allowance, the estimate is 71 essential requests on an average day and 87 on a busy day. All planned work is 103 and 154.
- A limit of 100 requests a day, which is only reported, would not pass on these estimates.
- The support check adds about $0.001 to each analysis. The monthly estimates in 18.5 were recalculated.

## 1. Main changes

| Change | V3 section | V3.1 section | Origin |
|---|---|---|---|
| Hourly checks replaced by exactly four runs (`SUPERSEDED`), then by exactly three | 10.6, 14 | 19 | Owner decision |
| Competitions left, fixtures and match centre, standings and results right | 5.1 to 5.5 | 3.2 to 3.6 | Owner decision, P1-01 |
| Display state after kick-off | 5.6, 6.1, 6.3 | 7 | P1-02 |
| One Redis catalogue; each match stored once | 10.5 | 12 | P1-08 |
| Material change separated from hash change | 13.3 | 17.2 to 17.5 | P1-12 |
| One AI record and lifecycle | 11.7, 13.4, 13.5 | 17.6, 18 | P1-11, P1-14 |
| Provider test before real data | 19 | 10.3, 26 | P0-01 |

## 2. Review issues

### P0

| ID | Specification status | V3.1 section | Still open |
|---|---|---|---|
| P0-01 | Addressed: no provider assumed, test defined, fallback and gate added | 10.1 to 10.4, 22, 26 phase 0 | G1, G2, D1 |
| P0-02 | Addressed: single-source form, automatic activation from two forecasters, no invented source | 6.4, 8.1, 8.8 | G3, G14, D2 |

### P1

| ID | Resolution | V3.1 section | Still open |
|---|---|---|---|
| P1-01 | Approved layout, new widths and wireframes | 3.2 to 3.6 | None |
| P1-02 | `AWAITING_RESULT` and match notice | 7 | None |
| P1-03 | Source and fallback for each field; PPDA out of the layout | 9, 10.2 | G1, G4 |
| P1-04 | Resumable initial load; 90% coverage rule | 9.4, 9.5 | G1 |
| P1-05 | Quota day per provider; 06:00 reserve | 22.1 to 22.3 | G1 |
| P1-06 | 24-hour window, step limits, one retry layer | 19.2, 19.5, 19.6, 22 | G1, G7 |
| P1-07 | Compare with current version, Lua commit, fencing | 13 | G6 |
| P1-08 | Complete key table | 12.3 | G6 |
| P1-09 | Deterministic identifiers, export, restore | 11.3, 14 | G10 |
| P1-10 | Separate environments; previews use sample data | 12.2 | None |
| P1-11 | One lifecycle: minor keeps, material labels, false claims are hidden | 18.1 to 18.3 | None |
| P1-12 | Stored baseline values and field rules | 17.2 to 17.5 | Thresholds to tune |
| P1-13 | Attempt limits, reservation, monthly stop | 18.4 to 18.6 | D1, G9 |
| P1-14 | `MatchAnalysis`, `NEWS_ITEM`, `NewsItem extends ProvenancedRecord` | 11.5, 11.6, 17.6 | None |
| P1-15 | Fetch and prompt protections | 16.3 to 16.5 | G5 |
| P1-16 | Allowlist, first administrator, removal, previews | 21 | D3, G8 |
| P1-17 | Steps, checkpoints, order, signature | 19.4 to 19.8 | G7 |
| P1-18 | Run history, owner alerts, outside monitor | 23 | G11 |

### P2

| ID | Resolution | V3.1 section |
|---|---|---|
| P2-01 | Self-contained; version history; database wording removed | 1 |
| P2-02 | "Not collected" differs from "no matches" | 5.3, 5.4 |
| P2-03 | Limits follow the planned runs; frozen data never old | 24.2 |
| P2-04 | About 144,000 commands a month, estimated | 12.4 |
| P2-05 | Private responses, one region | 5.6 |
| P2-06 | Every unsuccessful response is a failed attempt; 30 reviewed examples | 17.7 |
| P2-07 | Every eligible match in `R06` and `R12`, whatever its date | 7.5 |
| P2-08 | Terms and rights are gates; initials as fallback | 10.2, 16.1, G2, G5, G12 |
| P2-09 | Three runs keep Redis active; export before a pause | 12.5 |
| P2-10 | Our code writes all metadata | 17.6 |
| P2-11 | Failure and security cases | 25.3 |
| P2-12 | Followed leagues removed; Zustand only when needed | 6.2 |

## 3. Where each V3 section went

| V3 | V3.1 | Change |
|---|---|---|
| 1 | 1, 2 | Rewritten |
| 2, 3 | 2.1, 2.4, 3.1 | Kept |
| 4 | 4 | Unchanged |
| 5 | 3, 5 | New layout; date rules kept |
| 6 | 5, 6, 7, 9 | Kept, plus states after kick-off |
| 7 | 6, 20 | Updated structure |
| 8 | 3.7 | New labels |
| 9 | 11.1 | Kept; matches without a time added |
| 10.1 to 10.4 | 11, 15 | News joined to provenance; live fields removed |
| 10.5 to 10.8 | 12, 13, 14, 22, 24 | Rewritten |
| 11 | 8, 17 | Arithmetic unchanged |
| 12 | 16 | Security added |
| 13 | 17, 18 | Rewritten |
| 14 | 19 | Replaced |
| 15 | 21 | Expanded |
| 16 | 3.8 | Unchanged |
| 17 | 25.2 | Unchanged, cases added |
| 18, 19 | 1.3, 26, 27, 28 | Rewritten |

## 4. Interpretations to check

These follow from the source documents but are not word-for-word owner decisions.

1. **12:00 results.** `R12` checks every eligible open match, as requested in revision 2. The context still mentions results only at 06:00.
2. **Change detection in code.** The context gives this to Haiku. The V3.1 task asks for fixed rules, so Haiku now only classifies news.
3. **Analysis window of 24 hours 45 minutes, in `R18` only.** Later matches show fixtures, standings and results only.
4. **Search box.** V3 drew one without defining it. V1 leaves it out.
5. **AI confidence value.** V3 let the model rate its own confidence. V3.1 uses the certainty of the evidence instead.
6. **"Rạng sáng" group.** Removed, following the V3 default.
7. **Tactical notes and thresholds.** All numeric thresholds are starting values.
8. **Live fields.** `minute` and `addedMinutes` are removed because nothing uses them.
9. **`PROJECT_CONTEXT.md`** was updated in revision 3 with the approved decisions of 2026-12-31. Its older rules are kept and marked `SUPERSEDED`.
10. **`AWAITING_UPDATE`.** The approved text "Đã bắt đầu, chờ kết quả" is used only when a kick-off is known to have passed. A match without a time shows "Chưa chốt giờ, chờ cập nhật" instead, because saying that it started would be a guess.
11. **Class of each request.** Treating absences, first predictions and lineups before kick-off as essential is a design proposal. So is treating tactics, second predictions and lineups of finished matches as optional.
12. **One AI run a day.** This follows from the schedule: `R18` is the only run after absences and news are collected.
