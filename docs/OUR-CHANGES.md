# Our changes on top of the original FreeLLMAPI

The ledger of what `distorx/integration` adds to `tashfeenahmed/freellmapi`. Every update
from the original is checked against this list (skill `preserve-our-changes`). Run a proof
from `server/` with `npx vitest run --pool=forks <file>`.

| Change | Why | Where | Proof | Off switch |
|---|---|---|---|---|
| Stall failover | An attempt with no output is abandoned and the next route is tried; covers the time before a stream opens and non-streaming requests | `server/src/lib/fallback-loop.ts` (`getAttemptStallTimeoutMs`, stall timer, `renewInFlightAbort`), `server/src/routes/proxy.ts` (`noteFirstByte`) | `src/__tests__/lib/fallback-loop-stall.test.ts` | settings `attempt_stall_timeout_ms`, `attempt_stall_timeout_nonstream_ms` (0 = off, the default) |
| Paid-plan flag on a key | A subscription key's own model list is discovered and used; the catalog lists free models only | `server/src/routes/keys.ts`, `services/builtin-model-discovery.ts`, `services/catalog-sync.ts`, migration `20261120_000001_key_paid_plan.ts`, `client/.../edit-key-dialog.tsx` | `routes/keys-paid-plan.test.ts`, `services/builtin-model-discovery.test.ts`, `services/catalog-sync.test.ts` | the switch on the key (off by default) |
| Ollama balance and reserve | Reads Ollama Cloud's balance, lowers the score as it runs out, and keeps a reserved share unused | `providers/ollama-balance.ts`, `services/provider-quota.ts`, `services/scoring.ts`, `services/router.ts` | `services/ollama-balance-guard.test.ts` | setting `quota_reserve_percent_<platform>` (0 = off) |
| Balance re-read while in use | A key being spent is polled at most once a minute, so the reserve engages in time | `services/provider-quota.ts`, `services/health.ts` | `services/ollama-balance-guard.test.ts` | env `QUOTA_POLL_IN_USE_INTERVAL_MS` (0 = off) |
| Retired models are unavailable | A model retired by the original is refused by name with the reason, and `/v1/models` says `retired` and never lists it as available. What counts as retired is the original's own definition since #2142 | `services/model-state.ts` (`findServableModelByModelId`, `unservableModelReason`, both on the original's `retiredUpstreamSwitchedOffSql`), `services/model-listing.ts` (`retired`, `availableExpr`), `lib/inbound-chat.ts`, `routes/proxy.ts`, `routes/responses.ts`, `services/gemini-map.ts` | `services/model-retirement.test.ts`, `routes/models-ready-only-default.test.ts` | none |
| Ollama decision model | Ollama models can serve as the routing decision model | `services/decision.ts`, `providers/index.ts` | `services/decision.test.ts` | chosen in settings |

## Update log

### 2026-12-10: 158 commits from the original (up to `3251ddd`, release v0.16.70)
- Conflicts in twelve files, each decided by hand; all six changes kept, two adapted.
- **Retired models, adapted.** The original now has its own rule (#2142, #2240,
  `retiredUpstreamSwitchedOffSql`): a retired model whose switch is off is kept out of every
  selector, per active chain, and a model the user owns is never retired. Our own predicate
  `upstreamRetiredSql` is gone; our helpers read the original's. What stays ours: the request
  by name is refused before it is routed, the error says "was retired by its provider", and
  `/v1/models` carries `retired` and does not count the model as available. The original's
  test expected such a model under `?execution_status=ready`; in the fork it is not listed
  there, and the test says so.
- **Balance re-read while in use, noted.** The original's new embeddings path counts as a key
  in use, so an embeddings request can also trigger the re-read. Its test counts upstream
  calls and now sets `QUOTA_POLL_IN_USE_INTERVAL_MS=0`, as our other counting tests do.
- Stall failover: our `noteFirstByte` hook now rides inside the original's new per-model
  network route (`withModelEgress`, #1947).
- Paid-plan flag: kept our gates, took the original's `isToolcallDecision` exclusion. Our
  migration `20261120_000001_key_paid_plan` sits in date order among the ten new ones.
- Ollama decision model: kept next to the original's five new decision platforms and its
  format argument for custom endpoints (#2148).
- New dependency in the server: `openid-client` (single sign-on, off unless configured);
  `node_modules` must be redeployed with this update.
- Proof on Node 24: server 6,868 passed, 6 skipped; cli 215; client 617; the proof files
  above pass.

### 2026-11-22: 18 commits from the original (up to `ef97f50`)
- Conflicts in three files, each decided by hand; all six changes preserved, one adapted.
- **Stall failover, adapted.** The original added its own per-attempt silent-window cap
  (#1960: setting `fallback_attempt_silent_ms`, default 60 s, streaming only, armed when the
  upstream stream opens). Both now run side by side. Ours still covers what theirs does
  not: the time before a stream opens, adapters that fake a stream, and non-streaming
  requests. The original's `abortInFlight` now renews the abort controller itself, so our
  `renewInFlightAbort` hook only marks the surface that opts in to our timeout.
- Paid-plan discovery: kept our gates, took the original's new `specialistTask(id, platform)` call.
- Proof: full server suite 5,689 passed, 6 skipped; the seven proof files above 137 passed.
