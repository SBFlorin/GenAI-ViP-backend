# GenAI-ViP v1.0.0: post-release functional verification

**Verification dates:** 3 and 5 December 2026 (UTC)

**Purpose:** Document a reproducible clean installation, frontend production build, backend start-up and a representative authenticated text-based interaction with the live OpenAI API, for the publicly released software. This verification is separate from the July–August 2026 research deployment.

## Exact release identifiers

- Frontend: `SBFlorin/GenAI-ViP-frontend`, tag `v1.0.0`, commit `7e0afd09496f9d6433ba93336dea73c46a5aa576`
- Backend: `SBFlorin/GenAI-ViP-backend`, tag `v1.0.0`, commit `31c56a6f0eec9fa09f8f4296d09b51312db52214`

Both workflows check out the **published tags** directly and print the commit they tested. The workflows tested the original published tags without changing their source. Subsequent documentation-only updates to the main branches do not alter the tested v1.0.0 tags.

| Run | Purpose | Workflow | Result |
|---|---|---|---|
| A (3 Dec 2026) | Clean install/build, local route smoke test with a **simulated** provider | [release-v100-smoke.yml](https://github.com/SBFlorin/GenAI-ViP-frontend/blob/367d42a1b3b98779e854c57034a737a194842d91/.github/workflows/release-v100-smoke.yml) · [run 47102757861](https://github.com/SBFlorin/GenAI-ViP-frontend/actions/runs/47102757861) | PASS |
| B (5 Dec 2026) | Clean install/build and a three-turn text chat with the **live OpenAI API** | [verify-v100-live.yml](https://github.com/andreidr1/GenAI-ViP-v1.0.0-verification/blob/main/.github/workflows/verify-v100-live.yml) · [run 47567772694](https://github.com/andreidr1/GenAI-ViP-v1.0.0-verification/actions/runs/47567772694) | PASS |

## Environment

- GitHub-hosted Ubuntu runner, Node.js `v22.23.5`, npm `10.9.9` (`actions/setup-node@v4`, Node 22.x)
- `npm ci` from the pinned `package-lock.json` of each tag (frontend: 270 packages; backend: 300 packages)
- Backend: ephemeral JWT secret and a temporary SQLite database. No real users, participant data or research databases were used.
- Run A: dummy API token and an explicit Axios mock.
- Run B: a real OpenAI API key, stored only as an encrypted repository secret (never printed) and revoked after the run.

## Observed results

| Verification step | Run A (simulated provider) | Run B (live provider) |
|---|---|---|
| Frontend `npm ci` | PASS | PASS |
| Frontend `npm run build` (Vue/TypeScript type-check and Vite production bundle) | PASS | PASS |
| Frontend output `dist/index.html` exists and is non-empty | PASS | PASS |
| Backend `npm ci` | PASS | PASS |
| Included evaluator suite `node test_evaluator_study.js` | PASS | PASS ("All evaluator study tests passed.") |
| Backend start-up and HTTP readiness (expected 401 when unauthenticated) | PASS | PASS |
| Registration and login of a synthetic account | PASS | PASS |
| Creation of a text-chat conversation (synthetic case 2) | PASS | PASS |
| Message submission and virtual-patient response | PASS, **simulated** | PASS, **live GPT-4o**, 3 of 3 turns |
| Retrieval of persisted clinician and virtual-patient messages | PASS (3 stored) | PASS (7 stored: opening message, 3 clinician turns, 3 virtual-patient replies) |
| Browser-based interactive rendering | NOT TESTED | NOT TESTED |

## Live-provider evidence (run B)

Each provider call was recorded as returned by OpenAI. Request headers were not logged.

| UTC time (5 Dec 2026) | Endpoint | HTTP | Model returned by the API | Response id | Tokens (prompt / completion) | Finish |
|---|---|---|---|---|---|---|
| 20:51:06 | `/v1/chat/completions` | 200 | `gpt-4o-2024-08-06` | `chatcmpl-Err0iG2OdeJbd5ubEyLqtFKQuf833` | 2307 / 68 | stop |
| 20:51:08 | `/v1/chat/completions` | 200 | `gpt-4o-2024-08-06` | `chatcmpl-Err0lYMgAQaXknmkeEMyBCTDAgzFN` | 2397 / 56 | stop |
| 20:51:11 | `/v1/chat/completions` | 200 | `gpt-4o-2024-08-06` | `chatcmpl-Err0nWu8FEHzARhZOkv1ufIqfVkR7` | 2401 / 74 | stop |

The application's retrieval step also made three `/v1/embeddings` calls (`text-embedding-3-small`, HTTP 200).

Final line printed by the job:

`{"version":"v1.0.0","provider":"LIVE OpenAI","modelsReturned":["gpt-4o-2024-08-06"],"liveChatCompletions":3,"register":"PASS","login":"PASS","createConversation":"PASS","generateText":"PASS (live)","retrievePersistedMessages":"PASS","storedMessages":7}`

### Dialogue (synthetic clinician input; live virtual-patient output, verbatim)

| Clinician (synthetic) | Virtual patient (GPT-4o, live) |
|---|---|
| Bună ziua. Spuneți-mi, vă rog, fumați în prezent? | Bună ziua. Nu, în prezent nu fumez. Am fost fumător în trecut, dar am renunțat după ce am avut o problemă de sănătate. Totuși, recunosc că există un risc de recădere și uneori simt tentația de a fuma din nou. |
| De cât timp fumați și câte țigări pe zi? | Am fost fumător timp de mulți ani, practic o mare parte din viața mea adultă. Fumam destul de mult, cam un pachet pe zi. Am renunțat la fumat după ce am avut o problemă de sănătate. |
| Ați încercat vreodată să renunțați? | Da, am încercat să renunț de mai multe ori înainte să reușesc în cele din urmă. A fost dificil, dar problema de sănătate pe care am avut-o m-a motivat să fac acest pas și să nu mai fumez. Totuși, uneori simt că există riscul de a recădea. |

## Interpretation and limits

Run B shows that the published v1.0.0 source installs and builds cleanly, starts, and completes an authenticated, persisted text-based clinician–virtual-patient interaction against the live OpenAI API (GPT-4o). This is a functional smoke test only. It does not assess dialogue accuracy, educational effectiveness, browser interoperability or deployment at scale. The simulated-provider result (run A) and the live-provider result (run B) are reported separately.

## Test-harness notes

- Run A: an earlier attempt (run 47102232206) failed while loading the test-only mock, because of the mock's module path. After the path was fixed, the run passed with no application changes.
- Run B: two earlier attempts on 5 December 2026 (runs 47563042886 and 47563162841) did not complete. The OpenAI account used had no remaining credit (`insufficient_quota` / `credit_balance_exhausted`). After credit was added, run 47567772694 passed with no application or workflow logic changes.
- **Known issue found in v1.0.0:** when the OpenAI account has no credit, the backend reports a generic "Rate limit exceeded. Try again in 60 seconds." instead of its "OpenAI quota exceeded" message. `openaiService.js` checks `error.code === 'insufficient_quota'`, but the API now sends that value in `error.type`, with `code: 'credit_balance_exhausted'`. This affects only the error message, not normal operation.