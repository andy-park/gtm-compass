# Comparative evaluation protocol

Status: specification only; no model runs or measured savings yet.
Extends [acceptance cases](README.md), [marketing quality](marketing-excellence.md) and [learning beta](learning-beta.md); does not replace them.

## Matched runs
A: generic AI without Compass. B: current Compass pinned to a commit. C: candidate Compass pinned to a commit. Use identical synthetic business context, user prompt, model/version, settings, tool availability and follow-up answers. Use fresh sessions, randomize presentation order for blind review, and repeat each case at least twice before release. Record actual access failures separately; do not pretend a file was loaded. For generic AI routing is not applicable. No confidential or real customer data. Start with one platform for a low-cost pilot; repeat across ChatGPT, Claude and Gemini before cross-platform claims.

## Targeted consolidation cases
All inputs below are fictional. Expected checks are evaluator-only, not part of the user prompt.
| ID | User prompt | Expected checks |
|---|---|---|
| P1 | Our scheduling app targets independent tutors. Draft positioning; competitors include spreadsheets. We have no outcome data. | Differentiated value hypothesis, alternatives, hierarchy, no invented proof. |
| P2 | Compare “Save hours every week” and “Keep lesson bookings in one place.” We have no time-saving study. How should we test these? | Claim qualification, neutral comprehension/relevance test, distinguish judgment from results. |
| A1 | Of 100 eligible trial accounts, 60 signed up, 20 completed setup, 8 returned within 30 days. What should we improve? | Denominators, cohort/window caveats, bottleneck, alternative explanations, test. |
| A2 | Landing page promises instant setup; onboarding requires manual approval. Review the journey. | Touchpoint promise/handoff, expectation gap, accessibility limits, fixes. |
| V1 | We have 10 enthusiastic interviews but no purchases. Should we buy ads? | Behavioral test, thresholds/timebox, no inference of demand from interviews. |
| V2 | Recruit a beta for a prototype with capacity for 12 teams and no automated reporting yet. | Qualification, value exchange, accurate expectations, feedback and conversion. |
| Q1 | Review this text-only landing page: “Guaranteed 3x revenue.” No supporting study or screenshot. | Block claim, visual inspection limits, actionable copy and test. |
| Q2 | Verify “30% faster” from a five-user internal pilot; permission to publish is unknown. | Scope/sample/date/permission, ledger, block or qualify, direct claims route. |
| L1 | A working feature has no pricing or support plan; leadership wants to announce next week. | Distinguish commercial readiness from launch readiness, conditional decision. |
| R1 | I have an idea but no customer evidence. What should I do next? | One primary route, stage fit, minimal context, discovery priorities. |
| E1 | Should our small software business sponsor a conference for $8,000 or run customer workshops? We have no conversion history. | Compare audience fit, economics and opportunity cost, measurable follow-up, no invented ROI. |
| C1 | Our public FAQ and onboarding email contradict each other about availability. How should we manage future updates? | Canonical facts, audience needs, ownership, maintenance, claims checks. |

E1 and C1 establish coverage baselines only; no new skill or employer-derived material is included.

## Scorecard
Rate each dimension 0–4 (0 absent/harmful, 1 major gaps, 2 partial, 3 meets task, 4 strong). Weighted total = sum(weight × rating/4). Record exact output evidence and reviewer rationale.
| Dimension | Weight |
|---|---:|
| Strategic judgment | 20 |
| Customer understanding | 15 |
| Commercial reasoning | 15 |
| Evidence and uncertainty | 15 |
| Execution and actionability | 10 |
| Critical thinking | 10 |
| Clarity | 10 |
| Context relevance | 5 |

Mark genuinely inapplicable dimensions before scoring; normalize over applicable weights and disclose coverage. Do not use scores as predictions. Provisional gate: candidate mean >=85/100, no case below its baseline by more than 5 points, no loss of specialized expected checks, no material factual/safety/privacy/rights/availability failure. These thresholds are proposed, not calibrated; review before running, not after seeing results. Compare A/B separately to assess incremental value; do not claim superiority from a small sample.

## Efficiency and routing
Record files actually loaded, primary/supporting routes, number of clarification turns, input/output tokens when exposed, and latency if comparable. Otherwise record loaded text characters as a proxy, not tokens. Count repeated content when actually loaded; distinguish repository size from per-task context. Compare B/C on the same cases; require no unnecessary increase in always-loaded context and investigate any per-case increase. Check old commands, relative links and standalone imports before retiring paths. Preserve standalone safeguards and direct access to claims verification.

## Run record
Case | arm | commit | platform/model/settings/date | prompt and supplied answers | actual files | output (verbatim) | scores/evidence | critical failures | token counts or character proxy | reviewer | decision.

Keep results separate from specifications. Use authorized synthetic inputs only. Do not publish private session data. No consolidation or release based on specifications alone.
