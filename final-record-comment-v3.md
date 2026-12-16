@andrei-idni — **record only, not the design.** The design is my previous comment, self-contained; this comment carries evidence, both runnable drivers, long arithmetic and gate cases. If anything here conflicts with the design comment, the design comment governs. No approval is claimed.

## Evidence: seven texts on the current engine, 16 December 2026

Seven payment texts run on a native build of tau-lang `0cfd91ba33fe18dea006c3196131216fff1f81e1` (v0.8.6, parser submodule `a7bcac529446305f88a47f7010da3ceb2a9bf42c`), through tau-testnet `920e551cef6c77c93dd8d82570259a3bf7df28bf`'s own `tau_native.TauInterface` and engine profile (99 manifest entries, digest `143b054f805eea19d21a35083a31572529632d06ae6bb31f17cb75d21ba893f2`, `bv-widening` false; no `-DTAU_BAS`, so the default full pack `sbf,tau,qint,qlt,nlang,bv,hsb`), every expected output asserted, exit 0, `ALL_ASSERTS_PASS t_exact t_abi64 credit split20 royalty5 monthly31 grant`. **Engine-text evidence only:** no block apply, fee query or debit, pays-once key, record, miner wake, credit-step dispatch, proposer/follower, restart, replay, reorganization or activation. Inputs a node would carry between steps are fed explicitly per step, as the driver states. Nothing here shows a routed share triggers no second route, a credit is charged one fee, or a royalty is paid once.

Deviations, plainly: not the exact standalone Docker image (its Python 3.15 on Debian trixie; here Python 3.14.10, GCC/G++ 13.3.0, CMake 4.4.5, Ninja 1.13.2, AMD EPYC 9D25, 4 cores visible, 7.8 GiB RAM, shared with other work). Dependencies from local prefixes (cvc5 1.3.1, Boost 1.86.0, curl 8.11.1) through a patch touching four build-system files and no engine source; parser SDK from the pinned submodule; LTO and FTXUI off, nanobind target only, one job, `src/instantiate_pack.cpp` with reduced GC parameters added after an earlier out-of-memory kill here in December; its flag line contains `-O1` followed by `-O3`, so the linked unit was effectively `-O3`; the ten generated tau-lang parser units are upstream `-O0`; the `tau_nanobind.cpp` unit has `-O3` then `-Os` (effectively `-Os`); other linked tau-lang, parser-SDK and nanobind-static Release units are `-O3`. Module `tau.cpython-314-x86_64-linux-gnu.so`, 9,941,920 bytes, sha256 `4cf2ea658058d15c456725e4cd465f87d0d1f44a4b89bf3f6a72d3b8821e283a`. Timings are observations on a shared machine, not a bound and not reference hardware. Counts use the design's method; build is one `TauInterface` construction in a fresh process after module load, steps are `communicate_multi` calls on the built interpreter.

| text | built bytes | comparisons = condition+assignments | depth | build | steps (median, range) |
|---|---:|---:|---:|---:|---|
| T exact (`bv[24]` drawn) | 1,464 | 37 = 14+23 | 6 | 0.302 s | 6, 19.1 ms, 15.3–19.7 ms |
| T at ABI width (`bv[64]` drawn) | 1,482 | 37 = 14+23 | 6 | 0.280 s | 6, 19.5 ms, 15.0–20.6 ms |
| composition credit | 762 | 19 = 5+14 | 5 | 0.161 s | 3, 12.0 ms, 10.8–12.2 ms |
| 20% split | 622 | 13 = 4+9 | 5 | 0.102 s | 5, 9.7 ms, 8.0–10.1 ms |
| 5% royalty | 625 | 13 = 4+9 | 5 | 0.106 s | 4, 10.0 ms, 8.1–10.1 ms |
| monthly 31st clamp | 2,403 | 55 = 18+37 | 24 | 1.741 s | 15, 31.3 ms, 23.2–33.8 ms |
| 5,000 grant | 1,110 | 26 = 8+18 | 6 | 0.195 s | 8, 15.0 ms, 11.7–15.4 ms |

Built-unit sha256, in that order: `f5403e292c0831ab7f6d917c843681ea75082543063151fa3009761025e5b1f7` (asserted, with its 1,464 bytes, before running), `fec61b9c263964683e289a081c5b3318ef8021e345ed4c37723e4de83a80c5ce`, `70aa486f1e5bc3cda707470d1ed4a4f6a4f3cb433a71d0c9c62a2bddbaa135d5`, `dbd078aa21e26a5e1b8620eb003ebadec0971d76ec598df8b9ac23cb110cdadd`, `4875d1097e4be616548da76f74e97a70c1335bd7abc09a7dc76a60f43c9df3d5`, `d9c2343b44727df35057129f113a58812415557aae4ff71e5b001de5a4816c7c`, `6492d61a12c67c82fc126b23d90e546ef5036262dcad096a33388d9c4012c2bc`. Five further fresh processes for T exact, all asserts passing: module load 0.055–0.085 s, cold build median 0.373 s (0.297–0.475 s), 30 steps at median 27.6 ms (18.8–37.4 ms).

What each run showed, at engine-text level only. **T exact:** the six recorded steps exactly — draw 100 (leg 100, drawn 100, wake 1500), draw 60 (no leg, `o101 = o109 = 0`, drawn 100), period wake (drawn 0, wake 2000), draw 50, deadline (refund 50 to origin, close 1), zero-balance deadline (no leg, close 1). **T at ABI width:** only the drawn register changed (`i109`/`o117` and the 150 cap at `bv[64]`, the `bv[24]` amount entering through the zero-extending `(bv[64])` cast); the same six asserted outputs on each step. **Credit:** 1,000 at time 900 wrote 798 to the owner and one spawn — hash `cc6c8ab740e98d24cb5b91de56ea5810bd50b2c8a5dab58c200b39cfff234df5`, the ABI-width T body, amount 200, wake 2000, reserve 2; 202, and 1,000 at 2000, went whole to the owner. Spawn registers are unmentioned, so the node's default `0`; no node created or stepped the holding. **Split** (`i106 / 5`, no multiplication): 101 wrote 20 and 81; 4 one leg of 4; 5 wrote 1 and 4; 16,777,215 wrote 3,355,443 and 13,421,772; 0 no leg. **Royalty** (`i106 / 20`): 101 wrote 5 and 96; 19 one leg; 20 wrote 1 and 19; 16,777,215 wrote 838,860 and 15,938,355. **Monthly 31st:** registers hold the due month and year, the next wake is the scheduled `i117` plus the exact days to the next clamped 31st, Gregorian 4/100/400 in the text; 15 consecutive due dates, 2027-01-31 through 2028-03-31, each paid 500 and wrote the correct next date, including 2027-02-28, back to 2027-03-31, and leap 2028-02-29. Only wake steps in this driver; a late block timestamp and multi-period catch-up were not run (a non-wake probe follows below). **Grant:** 5,000, wake 2026-12-01 00:00 UTC, 500 a week, deadline a literal 2027-01-15 (the named case states no date, so this text picks one); seven weekly payments, the 12 January step re-arming the deadline itself, then 1,500 refunded to origin and closed.

One observation the run forced: an output stream the text mentions but a branch does not write comes back `0`, not absent. The first monthly text wrote the year register `o118` only in December and every other month returned `o118 = 0`; the text above writes it on every paying wake. Six of the seven texts are in the design's fragment grammar as written — disjoint conjunctions of assignments and conditionals over input conditions, including the monthly text's `||` leap condition and T's cast; T exact is not, its register being `bv[24]`. The monthly text's 1.741 s build is an observation inside the static caps, not a bound; the totalized run follows.

### Totalized units, stress texts and recheck, 16 December 2026

Same engine, profile, machine and deviations as above; shared-machine timings are observations, never bounds. `run_strengthening_16dec.py` below imports `run_evidence_16dec.py` beside it and implements the fragment parser, screen and totalization serialization the design freezes (conditional: both branches the same set; disjoint conjunction: to the mentioning operand, neither to the left; assignment: `o117..o124` from `i109..i116`, `o125 = i117`, else `0`). Per step it asserts, against its own evaluator, that every mentioned output of the totalized run is the branch-written value or the fixed default, and every branch-written output is identical in the original run. Caps as in the design, with stated driver deviations: its screen does not separately enforce the 8,192-byte canonical-body cap (the largest authored body run on the engine was 8,147 bytes; the refused 8,434-byte totalized boundary also has an 8,422-byte authored body, so it does not isolate the two caps), and its parser accepts some spacing/parenthesis/leading-zero/Unicode-digit variants the design refuses, takes canonical bodies as given, refuses some in-grammar extremes (long `!` chains, 5,000-digit decimals); every text run is in the design grammar. One fresh subprocess per original, totalized, stress or recheck job, each under a 180 s hard timeout; in this run every job completed, exit 0, `ALL_STRENGTHENING_ASSERTS_PASS`. Screen boundaries: 64/32 accepted; 65 comparisons, 33 condition, depth 33, an 8,434-byte totalized unit, an overlapping conjunction, an output in a condition and T exact (`bv[24]` register) each refused; depth 32 and 8,159 bytes accepted (not exactly 8,192/8,193). Driver scope, plainly: both drivers feed only the input subset each step states, not the design's full vector, and step sequentially on one interpreter per text, not fresh `t = 0` per step; the first driver asserts the expected outputs it names; this one asserts every mentioned output of the totalized and stress runs and the branch-written outputs of the originals, while rechecks are timed without re-asserting outputs; both treat a missing raw output as `0` in their asserts, though every mentioned output was present in the raw outputs of this run; unmentioned outputs are node defaults and were not engine outputs.

| text | authored comp/cond/depth | totalized bytes | build orig → totalized | totalized steps median | RSS kB pre → post-build → post-steps (totalized) | tref post-build → post-steps |
|---|---:|---:|---:|---:|---:|---:|
| T ABI width | 37/14/6 | 1,702 | 0.277 → 0.331 s | 21.2 ms (7) | 36,320 → 68,636 → 65,656 | 12,489 → 1,968 |
| credit | 19/5/5 | 1,102 | 0.194 → 0.331 s | 16.5 ms (4) | 36,388 → 61,740 → 61,980 | 13,677 → 1,579 |
| split 20% | 13/4/5 | 830 | 0.102 → 0.163 s | 12.2 ms (6) | 36,376 → 56,324 → 56,344 | 5,630 → 1,108 |
| royalty 5% | 13/4/5 | 833 | 0.105 → 0.161 s | 11.9 ms (5) | 36,320 → 56,208 → 56,388 | 5,631 → 1,186 |
| monthly 31st | 55/18/24 | 2,744 | 1.699 → 4.616 s | 36.7 ms (17) | 36,408 → 245,776 → 223,364 | 24,170 → 3,202 |
| grant | 26/8/6 | 1,359 | 0.192 → 0.207 s | 17.0 ms (10) | 36,408 → 58,156 → 56,244 | 9,015 → 1,687 |

Step counts include labelled probes. On the earlier steps totalized and raw original never differed, because every omitted mentioned output there defaults to `0` (T `o101/o109`, credit spawn fields, small-share legs) — not because branches write everything. Probes where the default is non-zero differed exactly as designed: monthly non-wake `o117/o118/o125` = `3/2027/1803772800` totalized against `0` raw, monthly short close `3/2027`, grant non-wake `o117 = 4`, `o125 = 1796500000`, grant short close `o117 = 4`. Those short-close packets close with no leg at balance 499, so a node would refuse them on exact spend, provisional equality aside, as the design states; the engine-text probe shows the packet, not a valid close. Totalized-unit sha256, in table order: `48634e4f19e712c562e59873c7c5f0888f45380d0388c81b42dc5ca91f175fb7`, `980ac74d5b974521e83169ae70e905b0f2ed0b9f1dc60d7c20d702eec1ac0cee`, `0859614a12e60c9b72ab19c6e579cc122a8397f755b604b490b775d296c783af`, `ae4f20bf6a4f8354141cb5f2b893f4ba528263f498ce4f4c0bfa30f159577a22`, `1a24b342045951c4db3d1ecdeb82937c21c2740d3a6f66b436844d18410ae62d`, `340856743b521e0b5f0bc31d1c89dd43c2d5426ec3c4b7256f02d5d78848b87f`.

Own-generated stress texts inside the caps (no other participant's text used), totalized unit, one asserted step each, all completing under 180 s. Operators are authored `+ - * / %` plus casts, counted from the texts; the six texts above carry 4, 1, 3, 3, 17 and 3 in table order. Pre-build RSS was 36,212–36,464 kB.

| shape | comp/cond/depth | operators | totalized bytes | build | step | RSS kB post-build → post-step | tref post-build → post-step |
|---|---:|---:|---:|---:|---:|---:|---:|
| long bv64 arithmetic, 4 outputs | 4/0/0 | 477 | 8,159 | 100.774 s | 117.6 ms | 1,093,576 → 69,368 | 17,804 → 7,400 |
| nested bv64 modulo chain | 59/14/28 | 42 | 2,865 | 27.766 s | 46.7 ms | 905,908 → 816,828 | 17,381 → 3,767 |
| exactly 64/32, 16 outputs a branch | 64/32/4 | 64 | 3,416 | 18.587 s | 109.6 ms | 1,074,804 → 966,044 | 17,558 → 5,213 |
| all 40 outputs, conjunction | 40/0/0 | 273 | 5,848 | 3.829 s | 66.0 ms | 168,424 → 65,672 | 17,079 → 6,705 |
| 8 disjoint conditionals | 34/16/3 | 49 | 2,145 | 0.280 s | 20.7 ms | 61,620 → 55,808 | 13,124 → 3,597 |
| 8 legs, literal recipients | 25/0/1 | 24 | 1,993 | 0.319 s | 21.7 ms | 62,828 → 55,160 | 8,141 → 3,710 |
| depth-32 chain | 50/16/32 | 0 | 1,826 | 0.299 s | 13.6 ms | 61,420 → 59,356 | 12,522 → 2,438 |

Stress totalized sha256, in table order: `acbedca8570e53293b8ab6991a2ed76fc822324a807938d8a23d09afb776a558`, `fb78d2d5cf9205e924da5a49b9b1365566de6f4782398a54a9ed3a3d7074777f`, `bdb78863765422bb8baa30e63fec0c98fb515bff368099790fcd2a246f4f61ee`, `ca68cce83eae40fc7cbf725f3ec9239d4f0d1397c27eddd5f1f82ba2ccb91ae3`, `142b87ee458f1a633294b98ba2068021fb1d0a31c1eeb996f8deb37a823dc3b1`, `fa0012e70b76a7996ad133894cba10b99a6fa98b1ca0e186447b59882bd5641c`, `8abd2265c6329b5050190e972bc42eb7b77389518e6b91fbf8f21faa8081f4c6`. The first row is the honest centre of this table: 4 comparisons and depth 0 admit an observed 100.774 s build and 1,093,576 kB RSS after it, term length and operator count being bounded only by bytes, so comparisons, depth and bytes are not close to a work bound. Nor do the samples ground an operator cap: 42 operators took 27.766 s and 64 took 18.587 s, while 273 took 3.829 s, so no value is measured safe and a static screen would still not be a time bound, cvc5 included; the design keeps its caps, names the hole, and gates activation on the meter. Samples give no bound, and this is not shown to be the slowest admissible text. The API exposes no built-representation size; RSS includes transient allocator retention and `tref_count` is a live count that falls after stepping, so neither is a cache size or a meter.

Fresh-process recheck observations (one evaluator, rebuild and restep all steps; completion timed, outputs not re-asserted), wall: T 0.620 s, credit 0.506 s, split 0.356 s, royalty 0.343 s, monthly 5.725 s (build 4.931 s), grant 0.499 s, slowest completed stress text 101.329 s (build 101.100 s). Fee and leg recheck time was not measured.

Pin comparison behind the design's summary, main `569b09d` to `920e551`: byte-identical consensus-frozen canonicalization, `signing_message_bytes`, the four-component `state_hash`, `tau_defs` (`RULE_CHANGE_KIND_MAX` still 11, 12/13 still R5 under the authority formula, `escape_eligible` target at most 1, 1,000-block delay, release cap 8), `SoleMiner`, approvals, admission, sender policy, policy worker, fees, governance; no `consensus/engine.py` input map changed (transfer-less fee query `i1 = 0`, `_parent_bal` `i2` (pending grant included, clamped), `i3 = i4 = 0`, `i16` only while cooldown is active, `i5`, `i12`, custom inputs merged last, no approval slots).

**Not run:** node apply and everything in it (fees, one fee for a split, pays-once, a royalty paid once, no second route, records and receipts, leg `o5` checks, arming reserve, dormancy, backoff, miner wake, activation); proposer, follower, restart, replay, reorganization; the exact Docker image (no Docker on this machine); the production node parser, byte-identical packets across nodes, fresh-versus-sequential engine equivalence; a late timestamp and catch-up; a full adversarial corpus, the slowest admissible text, any engine-work bound; refused-step, fee and leg recheck cost beyond the observations above; built-representation size and cache memory; `holdings_hash` cost; mixed-text delay; per-payee completeness receipts. The texts are examples with their own stated terms, not a claim that every admissible text behaves.

## Bounds in one place

| item | bound |
|---|---|
| payment steps / block | 64 |
| distinct texts built or stepping / block | 10, by hash, cache or not |
| credit+presented under wake reservation | 48 steps; with registration builds, 6 distinct texts |
| total reserved wake capacity under a flood | 16 steps over 4 distinct texts |
| deferred stream | at most 4 steps, 1 new distinct text, 4 screenings |
| eligible-cohort floor, deferred saturated | 12 steps over 3 distinct texts, 76 screenings left |
| no flood | 64 over 10; 60 over 9 with deferred saturated |
| scan window | first 256 parent-state cohort candidates |
| wake fee-query screenings | 80 / block |
| arming evaluations | at most 72 / block; screenings + arming at most 152 |
| leg `o5` evaluations | at most 512 legs / block (64 x 8), no cross-leg cache: 512 shared-spec `_step`s + 512 owner-clause evaluations; at most 8 registration probes |
| packet | 8 legs, 1 spawn, 8 registers |
| registration, static | canonical body 8,192 bytes, 64 comparisons, 32 condition, depth 32; totalized unit 8,192 bytes |
| payment rechecks | at most 1 fresh evaluator per distinct text a block, reused for its steps, 72 recheck steps; leg rechecks at most 512 shared + 512 clause fallbacks |
| amounts and reserves | `bv[24]`, at most 16,777,215 |
| presented keys | 1,024 / holding |
| backoff | 2, 4, 8, 16, 32, 64, 64, … blocks |
| build cache | 64 texts, least-recently-used evicted; built size open |
| records | at most 640 / block, 398 bytes each, proof at most 10 siblings |
| record page | at most 100 records, possibly 100 blocks and 64,000 leaves |
| retention | 86,400 canonical blocks, at most 55,296,000 records |

Static registration caps, packet caps and slot floors do not bound engine work. Engine-work cap and meter values and recheck time beyond the measured texts remain open; recheck counts are in the budget.

## Wake delay arithmetic

Floors are conditional on the per-block work budget admitting the reserved steps, leg checks and screenings, and on the window containing enough payable entries of the selected texts. The shared-text 12-step floor needs at least 12 payable window entries within the selected set; a window with one payable entry for each of 3 selected texts steps 3 cohort wakes, not 12. A distinct-blocked fee-short entry beyond the selected texts is not screened, and not counted in `F`, until a later window reaches it with a slot available or its text selected. Cohort figures are `F = 0`; these/rate/scale count first-attempt applies (refusals back off).

| case, 10,000 due | shared-text | all-distinct |
|---|---:|---:|
| flood, deferred saturated (12 / 3 a block) | 834 blocks, 6.95 h at 30 s | 3,334 blocks, 27.8 h |
| flood, deferred empty (16 / 4) | 625 blocks, 5.2 h | 2,500 blocks, 20.8 h |
| no flood, deferred saturated (60 / 9) | 167 blocks, 1.4 h | 1,112 blocks, 9.3 h |
| no flood, deferred empty (64 / 10) | 157 blocks, 1.3 h | 1,000 blocks, 8.3 h |

In the idle due-wake regime the same 834 blocks is about 27.8 minutes at the 2 s throttle and 3,334 blocks about 1.85 hours; every hour or day figure is the 30 s conversion of its block count unless stated otherwise. With `N` payable attempts that will consume cohort slots before a target (older backoff expiring ahead of it and refused attempts included, a retry counted again if it lands ahead again) and `F` unstepped entries screened first: flood with deferred saturated, `⌈(N+1)/12⌉ + ⌈F/76⌉` shared and `⌈(N+1)/3⌉ + ⌈F/76⌉` all-distinct; deferred empty, `⌈(N+1)/16⌉ + ⌈F/80⌉` and `⌈(N+1)/4⌉ + ⌈F/80⌉`. A sum, not a maximum, because payable and fee-short segments can spend whole blocks on one capacity at a time.

Sustained due rate at the saturated floor: 34,560 wakes a day shared-text and 8,640 all-distinct at 2,880 blocks a day under a sustained 30 s interval; 518,400 and 129,600 a day at the 43,200 blocks a day of the 2 s idle regime, which a due cohort sustains only while due and non-dormant. Screening headroom at that rate is 64 a block shared-text (76 - 12) and 73 all-distinct (76 - 3) when entries interleave; serialized ordering lowers the rate. Above those rates the queue does not drain. Outside the target: 100,000 due in one block is 8,334 blocks (about 2.9 days) shared and 33,334 (about 11.6 days) all-distinct; 1,000,000 due is 83,334 blocks (about 28.9 days) and 333,334 (about 115.7 days). A text needing a tighter bound staggers its wake values, which is rule state it controls. No mixed-text delay run is claimed; the number due alone does not establish delay.

## State and storage arithmetic

Target envelope: 100,000 live holdings, 10,000 registered texts, 800,000 pays-once keys (an average of 8 a holding), 100,000 deferred entries, 100,000 credit mappings. One `holdings_hash` computation hashes at most: `S1` 10,000 x (32 + 8 + 8,192) = 82.32 MB; `S2` 100,000 x 329 = 32.90 MB plus 800,000 x 80 = 64 MB of keys; `S3` 100,000 x 41 = 4.10 MB; `S4` 100,000 x 80 = 8 MB; tags, counts, prefixes and domain under 1 KB — about 191.32 MB, every block, by every proposer and validator, multiplied by however many recomputation sites a block runs, with no cached or incremental commitment claimed. At an assumed BLAKE3 throughput of 0.5-3 GB/s, an assumption for scale and not a measurement, hashing alone is about 0.06-0.38 s a block, excluding serialization, sorting, database reads and allocation. At ten times the envelope one computation hashes about 1.91 GB, about 0.64-3.83 s of hashing alone at the same assumption. Side conditions are load-bearing: 100,000 holdings each at the 1,024-key cap carry 8.192 GB of keys, and 100,000 maximum-size texts put `S1` alone at 823.2 MB. Beyond the envelope v1 enforces no cap and claims no liveness.

Per-item sizes: `S2` 329 bytes a holding including the 52-byte outcome, plus 80 bytes a key, at most 82,249 bytes a holding; `S1` at most 8,232 bytes a text; `S3` 41 bytes an entry; `S4` 80 bytes an entry; record 398 bytes; cursor 148-byte preimage + 32-byte checksum = 180 bytes, 360 hex characters. Retention at the caps: 640 x 398 x 86,400 is about 22.0 GB of canonical record payload plus roughly 3.5 GB of recipient index at an assumed 64 bytes an entry; orphan records and database overhead are outside that bound. A query holds one page and the leaves of the blocks it spans, at most 64,000 leaves for a 100-record page, never the store.

## Implementation gate cases

After approval, the implementation gate is the pinned-engine suite: the composition in the design comment through block apply on proposer and follower, restart/replay/reorg, two holdings on one account, second-arrival isolation, wake deferral at the step budget and wake-slot reservation under a presented-event flood, cross-actor event-id squatting and the presented-key cap, non-zero fields beyond the count and a leg to address `0`, a credit step with non-zero registers/wake/close, presenter-supplied custom inputs or approval slots reaching a leg `o5` check, the conjunction step-cost measurement that sets the engine-work cap, fee-reserve exhaustion and close exact-spend with a short reserve, credit fail-closed behaviour, close termination when `o5` refuses a leg, stream-whitelist/width/temporal rejection, totalization defaults on every path, including a mentioned register a branch omits and unchanged `o125`, and share arithmetic at the `bv[24]` limits. The gate also covers the payment record: a wake leg with no transaction readable by the recipient's own address with its inclusion proof against the block's root, a refused step writing no record, an empty retained block proved by its completeness receipt and a pruned or pre-sync range answering labelled, reorg excluding the orphaned block's records, and replay regenerating the identical root; and wake deferral fairness: a past-due cohort draining in order at the cohort floor (12 steps over 3 distinct texts with the deferred stream saturated) under a presented flood, eligible-height materialization from `PENDING_ELIGIBLE`, the `wake = 0` canonical state, backoff expiry returning a wake to its original eligible-height position, a fee-short head screened and passed in the same block, deferred backoff entries skipped without blocking later sequence numbers, provisional re-entry at the tail with a fresh sequence number, a top-up during deferred backoff neither moving the entry nor cancelling backoff, deferred admissions consuming admission and screening slots when they return a holding to dormancy, and a fee-short flood delaying a cohort by the screening bound `⌈(N+1)/12⌉ + ⌈F/76⌉` shared-text and `⌈(N+1)/3⌉ + ⌈F/76⌉` all-distinct under a credit flood with the deferred stream saturated, distinct-text selection under adversarial alternating texts, refused wakes backing off instead of starving new wakes, dormant top-ups overtaking as stated, and no new wake overtaking the cohort; plus third-party proof verification against the header alone, a query cursor crossing a reorg (including a reorg after the cursor height detected by the issued tip hash, and `limit` at or below 0 refused), a credit remainder with no leg, an idle chain with an empty mempool producing a block for a due payment wake and for a due wake in backoff but not for a dormant holding, a fee-short deadline close applying through a provisional attempt while a non-closing provisional packet is discarded with no debit, deferred-queue admission order and caps under a top-up flood with the cohort floor intact, `holdings_hash` test vectors over the `S1`–`S4` encoding including queue sequence order, and byte-identical fragment packets across proposer, follower and restart, and a text outside the fragment refused at screening. The gate also covers the arming check and the last-step outcome: a spawn, a create, a presented re-arm and a wake re-arm each refused one unit short of the arming fee and accepted at exactly the fee, a zero arming fee accepted against a zero reserve, a credit-step spawn judged against the credited account's fee map and not the payer's, a normal closing wake whose spawn is short refused whole with only the reserve debited and outcome `3` at fee debited `i118`, the same packet as a provisional attempt discarded whole with no debit and outcome `4` at fee debited `0`, and a provisional malformed and collision attempt each likewise discarded with no debit, and an engine refusal of a fragment step recording nothing after its recheck, a partial top-up accepted and then screened short into dormancy, and an arming-query flood that leaves the 80 screening cap and the cohort floor intact; and a refused wake, a no-change presentation and a discarded provisional attempt each readable in `last_step_outcome` with no payment record written, the outcome byte-identical through hydration, restart and replay, rolled back by a reorg, and not overwritten by screening, a top-up or a pre-step presented refusal.

Added since that list was written, and likewise not run at node level: the production parser and totalizer (the six totalized units and screen boundaries above are evidence code), a fresh-evaluator recheck returning a packet after a real refusal and a second refusal recording nothing, fresh-versus-sequential steps, and a full adversarial corpus at the fragment caps including my stress shapes above, a text simplified to no inputs and a long `!` chain; `payment_payees_root` sorted order, duplicate recipients, predecessor and successor boundaries, empty block, non-membership, reorg and replay; mixed-text wake delay where the number due alone does not establish the delay; the node halves of the named texts — one fee for the split, a royalty paid once, a routed share triggering no second route, a block timestamp later than a wake and multi-period catch-up (the monthly text as written fails the at-or-after-next-due case, so the gate needs a text that states catch-up); end-to-end `holdings_hash` recomputation on reference hardware; and the same parent spawning the same text at the same step index in two blocks getting two ids, a shared-spec `o5` writer and an owner clause each blocking a leg, supply conservation through create, leg and close, and a due retractable deferred for budget and refused by its credit text staying in escrow. Mock failures that also fail on main are not named here because no node-path suite has been run; that naming belongs to the gate run, not to this record.

## Rerunning

Build the native binding from tau-lang `0cfd91ba33fe18dea006c3196131216fff1f81e1` with its parser submodule — the standalone Docker image of tau-testnet `920e551` is the exact-image path, or upstream `./dev build Release -DCMAKE_C_COMPILER=gcc -DCMAKE_CXX_COMPILER=g++ -DTAU_BUILD_EXECUTABLE=ON -DTAU_BUILD_BINDING_PYTHON_NANOBIND=ON -DTAU_BUILD_TESTS=OFF` plus `-DTAU_PYTHON_VERSION=<major.minor> -DPython_EXECUTABLE=<python>` (not the command run here; deviations above). Module dir `<tau-lang>/build-Release/bindings/python/nanobind` (image: `/app` prefix, checkout `/app/tau-testnet`); `load_tau_module()` prefers sibling `tau-lang`, can override the argument — use it or no sibling; check first `module_file` (second records none). Save the first driver below as `run_evidence_16dec.py`, the second as `run_strengthening_16dec.py` beside it and, with a tau-testnet checkout at `920e551` (neither driver asserts that checkout) and an interpreter matching the module, run `python run_evidence_16dec.py <native-module-dir> <tau-testnet-checkout>`, then `python run_strengthening_16dec.py <native-module-dir> <tau-testnet-checkout>`. The first runs each case in a subprocess (600 s), prints one `RESULT` JSON per text, asserts named outputs (cases optionally after paths); timeout/mismatch exits non-zero. The second imports it, screens boundaries in the parent, runs original/totalized/stress/recheck jobs in subprocesses (180 s each default). Original/totalized timeout/error or any mismatch exits non-zero before a new `strengthening-results.json` beside itself; stress timeout/error/refusal and recheck timeout/error are JSON-recorded, pass line still possible at exit 0 — read completion from JSON statuses (none above); recheck outputs not re-asserted. Those commands, with local paths, produced the tabulated runs on 16 December 2026, with the evidence command repeated for the five fresh T-exact processes; the earlier monthly `o118` observation came from a superseded text not in either driver; the local build patch and script are not in this comment, so an upstream or Docker build does not reproduce the exact local module.

`run_evidence_16dec.py`:

```python
#!/usr/bin/env python3
"""Tau Bounty 01 engine-text evidence, 16 December 2026.

Runs each payment text in its own subprocess on the real native tau-lang
module, through tau-testnet's own tau_native.TauInterface and engine
profile. Every expected output below is asserted; a mismatch exits
non-zero. This is engine-text evidence only: no node apply path, fee,
pays-once key, record, miner wake or credit-step dispatch is run or
simulated here. Inputs a node would carry between steps (balance,
registers, wake) are fed explicitly, exactly as stated per step.

Usage:
    python run_evidence_16dec.py <native-module-dir> <tau-testnet-checkout> [case ...]

Cases: t_exact t_abi64 credit split20 royalty5 monthly31 grant
With no case named, all cases run. One JSON object is printed per case,
prefixed with RESULT, followed by ALL_ASSERTS_PASS.
"""
import calendar
import datetime
import gc
import hashlib
import json
import os
import re
import subprocess
import sys
import tempfile
import time

BOB = "bb" * 48
CAROL = "cc" * 48
DAY = 86400

# Evidence text T, byte for byte as in the 10 December record (drawn
# register at bv[24]). The built unit is asserted below.
T_BODY = "(((i100[t]:bv[24] = { 1 }:bv[24]) && (i104[t]:bv[384] = { #xcccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccc }:bv[384]) && ({ 0 }:bv[24] < i105[t]:bv[24]) && (i109[t]:bv[24] + i105[t]:bv[24] <= { 150 }:bv[24]) && (i105[t]:bv[24] <= i106[t]:bv[24]) && (i5[t]:bv[64] < { 2000 }:bv[64])) ? (o100[t]:bv[24] = { 1 }:bv[24] && o101[t]:bv[24] = i105[t]:bv[24] && o109[t]:bv[384] = i104[t]:bv[384] && o117[t]:bv[24] = i109[t]:bv[24] + i105[t]:bv[24] && o130[t]:bv[24] = { 0 }:bv[24] && ((i5[t]:bv[64] < { 1500 }:bv[64]) ? (o125[t]:bv[64] = { 1500 }:bv[64]) : (o125[t]:bv[64] = { 2000 }:bv[64]))) : (((i100[t]:bv[24] = { 2 }:bv[24]) && ({ 2000 }:bv[64] <= i5[t]:bv[64])) ? ((( { 0 }:bv[24] < i106[t]:bv[24]) ? (o100[t]:bv[24] = { 1 }:bv[24] && o101[t]:bv[24] = i106[t]:bv[24] && o109[t]:bv[384] = i103[t]:bv[384]) : (o100[t]:bv[24] = { 0 }:bv[24])) && o117[t]:bv[24] = i109[t]:bv[24] && o125[t]:bv[64] = { 0 }:bv[64] && o130[t]:bv[24] = { 1 }:bv[24]) : (((i100[t]:bv[24] = { 2 }:bv[24]) && ({ 1500 }:bv[64] <= i5[t]:bv[64]) && (i5[t]:bv[64] < { 2000 }:bv[64])) ? (o100[t]:bv[24] = { 0 }:bv[24] && o117[t]:bv[24] = { 0 }:bv[24] && o125[t]:bv[64] = { 2000 }:bv[64] && o130[t]:bv[24] = { 0 }:bv[24]) : (o100[t]:bv[24] = { 0 }:bv[24] && o117[t]:bv[24] = i109[t]:bv[24] && o130[t]:bv[24] = { 0 }:bv[24] && ((i5[t]:bv[64] < { 1500 }:bv[64]) ? (o125[t]:bv[64] = { 1500 }:bv[64]) : (o125[t]:bv[64] = { 2000 }:bv[64]))))))"

def t_abi64_body():
    """T with only the drawn register moved to the ABI width bv[64].

    i109/o117 become bv[64], the 150 cap becomes bv[64], and the bv[24]
    presented amount enters the two register additions through the
    engine's zero-extending (bv[64]) cast. No other token changes.
    """
    b = T_BODY
    b = b.replace("i109[t]:bv[24]", "i109[t]:bv[64]")
    b = b.replace("o117[t]:bv[24]", "o117[t]:bv[64]")
    b = b.replace("{ 150 }:bv[24]", "{ 150 }:bv[64]")
    b = b.replace("o117[t]:bv[64] = { 0 }:bv[24]", "o117[t]:bv[64] = { 0 }:bv[64]")
    b = b.replace("i109[t]:bv[64] + i105[t]:bv[24]",
                  "i109[t]:bv[64] + (bv[64]) i105[t]:bv[24]")
    assert "i109[t]:bv[24]" not in b and "o117[t]:bv[24]" not in b
    return b

def I(n, w): return f"i{n}[t]:bv[{w}]"
def O(n, w): return f"o{n}[t]:bv[{w}]"
def C(v, w): return "{ " + str(v) + " }:bv[" + str(w) + "]"
def cond(c, a, b): return f"(({c}) ? ({a}) : ({b}))"
def conj(*xs): return " && ".join(xs)

def credit_body():
    """Bob's composition credit text, spawning the ABI-width T.

    A credit of at least 203 before time 2000 writes the remainder over
    202 to the owner and spawns a 200 holding under T (ABI width) with
    fee reserve 2 and spawn wake 2000; spawn registers are absent, so
    they default to 0 under the design. Any other positive credit goes
    whole to the owner. For the named 1,000 credit: 798 + 200 + 2.
    """
    h = hashlib.sha256(t_abi64_body().encode()).hexdigest()
    spawn = conj(
        f"{O(100,24)} = {C(1,24)}",
        f"{O(101,24)} = {I(106,24)} - {C(202,24)}",
        f"{O(109,384)} = {I(102,384)}",
        f"{O(126,24)} = {C(1,24)}",
        f"{O(127,256)} = {{ #x{h} }}:bv[256]",
        f"{O(128,24)} = {C(200,24)}",
        f"{O(129,64)} = {C(2000,64)}",
        f"{O(139,24)} = {C(2,24)}",
    )
    whole = conj(f"{O(100,24)} = {C(1,24)}", f"{O(101,24)} = {I(106,24)}",
                 f"{O(109,384)} = {I(102,384)}", f"{O(126,24)} = {C(0,24)}")
    none = conj(f"{O(100,24)} = {C(0,24)}", f"{O(126,24)} = {C(0,24)}")
    return cond(
        conj(f"({I(100,24)} = {C(0,24)})", f"({C(203,24)} <= {I(106,24)})",
             f"({I(5,64)} < {C(2000,64)})"),
        spawn,
        cond(conj(f"({I(100,24)} = {C(0,24)})", f"({C(0,24)} < {I(106,24)})"),
             whole, none))

def share_body(divisor):
    """Credit text routing floor(amount/divisor) to a literal address.

    20 percent is amount/5 and 5 percent is amount/20, so the share is
    one bv[24] division with no multiplication and no wrap at any
    bv[24] amount. The remainder leg is amount minus the same quotient.
    Below the divisor the share would be 0, so the whole credit is one
    leg to the owner instead of a zero leg.
    """
    q = f"({I(106,24)} / {C(divisor,24)})"
    two = conj(f"{O(100,24)} = {C(2,24)}", f"{O(101,24)} = {q}",
               f"{O(102,24)} = {I(106,24)} - {q}",
               f"{O(109,384)} = {{ #x{CAROL} }}:bv[384]",
               f"{O(110,384)} = {I(102,384)}")
    one = conj(f"{O(100,24)} = {C(1,24)}", f"{O(101,24)} = {I(106,24)}",
               f"{O(109,384)} = {I(102,384)}")
    return cond(
        conj(f"({I(100,24)} = {C(0,24)})", f"({C(divisor,24)} <= {I(106,24)})"),
        two,
        cond(conj(f"({I(100,24)} = {C(0,24)})", f"({C(0,24)} < {I(106,24)})"),
             one, f"{O(100,24)} = {C(0,24)}"))

def monthly31_body():
    """500 a month on the 31st, clamped to the last day of a shorter month.

    Registers: i109 = month (1..12) of the due date being paid, i110 =
    its year. i117 is the scheduled wake itself, so the next wake is
    i117 plus the exact number of days from this month's clamped 31st
    to the next month's clamped 31st, never derived from the block
    timestamp i5. Only January depends on the year: 29 days to
    29 February in a leap year, 28 otherwise, with the Gregorian
    4/100/400 rule written in the text. A wake short of 500 closes
    with no leg. Amount 500 and the recipient are this text's terms.
    """
    # days from clamped 31st of month m to clamped 31st of month m+1
    delta = {2: 31, 3: 30, 4: 31, 5: 30, 6: 31, 7: 31, 8: 30, 9: 31,
              10: 30, 11: 31, 12: 31}
    leap = conj(f"({I(110,64)} % {C(4,64)} = {C(0,64)})",
                f"(({I(110,64)} % {C(100,64)} != {C(0,64)}) || "
                f"({I(110,64)} % {C(400,64)} = {C(0,64)}))")
    def leaf(m, days, extra=None):
        xs = [f"{O(117,64)} = {C(m % 12 + 1,64)}",
              f"{O(125,64)} = {I(117,64)} + {C(days * DAY,64)}"]
        if extra: xs.append(extra)
        return conj(*xs)
    jan = cond(leap, leaf(1, 29), leaf(1, 28))
    tree = leaf(12, 31)
    for m in range(11, 1, -1):
        tree = cond(f"{I(109,64)} = {C(m,64)}", leaf(m, delta[m]), tree)
    tree = cond(f"{I(109,64)} = {C(1,64)}", jan, tree)
    pay = conj(f"{O(100,24)} = {C(1,24)}", f"{O(101,24)} = {C(500,24)}",
               f"{O(109,384)} = {{ #x{CAROL} }}:bv[384]",
               f"{O(130,24)} = {C(0,24)}",
               cond(f"{I(109,64)} = {C(12,64)}",
                    f"{O(118,64)} = {I(110,64)} + {C(1,64)}",
                    f"{O(118,64)} = {I(110,64)}"),
               tree)
    close = conj(f"{O(100,24)} = {C(0,24)}", f"{O(125,64)} = {C(0,64)}",
                 f"{O(130,24)} = {C(1,24)}")
    return cond(conj(f"({I(100,24)} = {C(2,24)})", f"({C(500,24)} <= {I(106,24)})"),
                pay,
                cond(f"{I(100,24)} = {C(2,24)}", close,
                     conj(f"{O(100,24)} = {C(0,24)}", f"{O(130,24)} = {C(0,24)}")))

GRANT_DEADLINE = 1799971200  # 2027-01-15T00:00:00Z

def grant_body():
    """5,000 grant: 500 a week from 1 December 2026, remainder at deadline.

    The holding is created with balance 5,000 and wake 2026-12-01
    00:00 UTC; the deadline 2027-01-15 00:00 UTC is a literal in the
    text (the named case states no deadline date, so this text picks
    one). i109 counts weekly payments. A wake before the deadline pays
    500 and re-arms one week later, or the deadline itself when a week
    would pass it. A wake at the deadline refunds the whole remaining
    balance to the origin and closes, or closes with no leg at zero.
    """
    d = GRANT_DEADLINE
    pay = conj(f"{O(100,24)} = {C(1,24)}", f"{O(101,24)} = {C(500,24)}",
               f"{O(109,384)} = {{ #x{CAROL} }}:bv[384]",
               f"{O(117,64)} = {I(109,64)} + {C(1,64)}",
               f"{O(130,24)} = {C(0,24)}",
               cond(f"{I(117,64)} + {C(7 * DAY,64)} < {C(d,64)}",
                    f"{O(125,64)} = {I(117,64)} + {C(7 * DAY,64)}",
                    f"{O(125,64)} = {C(d,64)}"))
    refund = conj(f"{O(100,24)} = {C(1,24)}", f"{O(101,24)} = {I(106,24)}",
                  f"{O(109,384)} = {I(103,384)}", f"{O(117,64)} = {I(109,64)}",
                  f"{O(125,64)} = {C(0,64)}",
                  f"{O(130,24)} = {C(1,24)}")
    close = conj(f"{O(100,24)} = {C(0,24)}", f"{O(125,64)} = {C(0,64)}",
                 f"{O(130,24)} = {C(1,24)}")
    return cond(
        conj(f"({I(100,24)} = {C(2,24)})", f"({I(117,64)} < {C(d,64)})",
             f"({C(500,24)} <= {I(106,24)})"),
        pay,
        cond(conj(f"({I(100,24)} = {C(2,24)})", f"({C(0,24)} < {I(106,24)})",
                  f"({C(d,64)} <= {I(117,64)})"),
             refund,
             cond(f"{I(100,24)} = {C(2,24)}", close,
                  conj(f"{O(100,24)} = {C(0,24)}", f"{O(130,24)} = {C(0,24)}"))))

def ts(y, m, d):
    return int(datetime.datetime(y, m, d, tzinfo=datetime.timezone.utc).timestamp())

def t_steps():
    rows = [
        ("draw_100",    dict(i5=1000, i100=1, i104=CAROL, i105=100, i106=200, i109=0),
         dict(o100=1, o101=100, o109=CAROL, o117=100, o125=1500, o130=0)),
        ("draw_60_no_leg", dict(i5=1100, i100=1, i104=CAROL, i105=60, i106=100, i109=100),
         dict(o100=0, o101=0, o109=0, o117=100, o125=1500, o130=0)),
        ("period_wake", dict(i5=1500, i100=2, i104=0, i105=0, i106=100, i109=100),
         dict(o100=0, o101=0, o109=0, o117=0, o125=2000, o130=0)),
        ("draw_50",     dict(i5=1600, i100=1, i104=CAROL, i105=50, i106=100, i109=0),
         dict(o100=1, o101=50, o109=CAROL, o117=50, o125=2000, o130=0)),
        ("deadline_refund", dict(i5=2000, i100=2, i104=0, i105=0, i106=50, i109=50),
         dict(o100=1, o101=50, o109=BOB, o117=50, o125=0, o130=1)),
        ("deadline_zero_balance", dict(i5=2000, i100=2, i104=0, i105=0, i106=0, i109=50),
         dict(o100=0, o101=0, o109=0, o117=50, o125=0, o130=1)),
    ]
    return [(n, dict(v, i103=BOB), e) for n, v, e in rows]

def monthly_steps():
    steps, balance = [], 10000
    y, m = 2027, 1
    for _ in range(15):  # Jan 2027 .. Mar 2028, consecutive due dates
        due = ts(y, m, min(31, calendar.monthrange(y, m)[1]))
        ny, nm = (y + 1, 1) if m == 12 else (y, m + 1)
        nxt = ts(ny, nm, min(31, calendar.monthrange(ny, nm)[1]))
        exp = dict(o100=1, o101=500, o109=CAROL, o117=nm, o118=ny, o125=nxt, o130=0)
        steps.append((f"{y}-{m:02d}-{min(31, calendar.monthrange(y,m)[1]):02d}",
                      dict(i5=due, i100=2, i106=balance, i109=m, i110=y, i117=due), exp))
        balance -= 500; y, m = ny, nm
    return steps

def grant_steps():
    steps, balance, wake = [], 5000, ts(2026, 12, 1)
    for k in range(7):
        nxt = wake + 7 * DAY if wake + 7 * DAY < GRANT_DEADLINE else GRANT_DEADLINE
        steps.append((f"weekly_{k+1}_{datetime.datetime.fromtimestamp(wake, datetime.timezone.utc):%Y-%m-%d}",
                      dict(i5=wake, i100=2, i103=BOB, i106=balance, i109=k, i117=wake),
                      dict(o100=1, o101=500, o109=CAROL, o117=k + 1, o125=nxt, o130=0)))
        balance -= 500; wake = nxt
    steps.append(("deadline_2027-01-15_refund",
                  dict(i5=GRANT_DEADLINE, i100=2, i103=BOB, i106=balance, i109=7, i117=GRANT_DEADLINE),
                  dict(o100=1, o101=1500, o109=BOB, o117=7, o125=0, o130=1)))
    assert balance == 1500
    return steps

def share_steps(divisor, amounts):
    steps = []
    for a in amounts:
        if a >= divisor:
            e = dict(o100=2, o101=a // divisor, o102=a - a // divisor, o109=CAROL, o110=BOB)
        elif a > 0:
            e = dict(o100=1, o101=a, o102=0, o109=BOB, o110=0)
        else:
            e = dict(o100=0, o101=0, o102=0, o109=0, o110=0)
        steps.append((f"credit_{a}", dict(i100=0, i102=BOB, i106=a), e))
    return steps

CASES = {
    "t_exact": (lambda: T_BODY, t_steps),
    "t_abi64": (t_abi64_body, t_steps),
    "credit": (credit_body, lambda: [
        ("credit_1000", dict(i5=900, i100=0, i102=BOB, i106=1000),
         dict(o100=1, o101=798, o109=BOB, o126=1,
              o127=hashlib.sha256(t_abi64_body().encode()).hexdigest(),
              o128=200, o129=2000, o139=2)),
        ("credit_202_whole", dict(i5=900, i100=0, i102=BOB, i106=202),
         dict(o100=1, o101=202, o109=BOB, o126=0, o128=0, o139=0)),
        ("credit_1000_at_2000_whole", dict(i5=2000, i100=0, i102=BOB, i106=1000),
         dict(o100=1, o101=1000, o109=BOB, o126=0, o128=0, o139=0)),
    ]),
    "split20": (lambda: share_body(5),
                lambda: share_steps(5, [101, 4, 5, 16777215, 0])),
    "royalty5": (lambda: share_body(20),
                 lambda: share_steps(20, [101, 19, 20, 16777215])),
    "monthly31": (monthly31_body, monthly_steps),
    "grant": (grant_body, grant_steps),
}

def parse(v):
    s = str(v).strip().strip("{}").strip()
    if s.startswith("#x"): return int(s[2:], 16)
    if s.startswith("#b"): return int(s[2:], 2)
    return int(s, 10)

def counts(body):
    unit = f"always ( {body} )."
    out_assign = len(re.findall(r"\bo\d+\[t\]:bv\[\d+\] =", body))
    total = len(re.findall(r"!=|<=|>=|(?<![-<])>|<(?!-)|=", body))  # main clause_comparison_count
    depth = mx = 0
    for ch in body:
        depth += (ch == "(") - (ch == ")"); mx = max(mx, depth)
    return dict(built_bytes=len(unit.encode()),
                built_sha256=hashlib.sha256(unit.encode()).hexdigest(),
                body_sha256=hashlib.sha256(body.encode()).hexdigest(),
                comparisons_total=total, output_assignments=out_assign,
                condition_comparisons=total - out_assign, body_paren_depth=mx)

def run_case(name, module_dir, checkout):
    body_fn, steps_fn = CASES[name]
    body = body_fn(); unit = f"always ( {body} )."
    if name == "t_exact":
        assert len(unit.encode()) == 1464
        assert hashlib.sha256(unit.encode()).hexdigest() == \
            "f5403e292c0831ab7f6d917c843681ea75082543063151fa3009761025e5b1f7"
    sys.path.insert(0, checkout); sys.path.insert(0, module_dir)
    gc.disable()
    t0 = time.perf_counter()
    import tau_native
    module = tau_native.load_tau_module()  # node's full engine profile
    load_s = time.perf_counter() - t0
    with tempfile.NamedTemporaryFile("w", suffix=".tau", delete=False) as f:
        f.write(unit); path = f.name
    t0 = time.perf_counter()
    iface = tau_native.TauInterface(path)
    build_s = time.perf_counter() - t0
    _keepalive = [tau_native, module, iface]
    results = []
    for label, inputs, expected in steps_fn():
        feed = {}
        for k, v in inputs.items():
            feed[k[1:]] = ("#x" + v) if isinstance(v, str) else str(v)
        t0 = time.perf_counter()
        out = iface.communicate_multi(input_stream_values=feed)
        step_s = time.perf_counter() - t0
        got = {}
        for k, want in expected.items():
            idx = int(k[1:])
            raw = out.get(idx)
            val = 0 if raw is None else parse(raw)
            want_int = int(want, 16) if isinstance(want, str) else want
            assert val == want_int, (name, label, k, raw, want)
            got[k] = want if isinstance(want, str) else val
            if raw is None: got[k + "_absent"] = True
        results.append(dict(step=label, inputs=inputs, outputs=got,
                            raw_outputs={str(k): v for k, v in sorted(out.items())},
                            step_seconds=round(step_s, 6)))
    print("RESULT " + json.dumps(dict(
        case=name, text=counts(body), unit=unit,
        module_file=getattr(module, "__file__", None),
        python=sys.version.split()[0],
        load_seconds=round(load_s, 6), build_seconds=round(build_s, 6),
        steps=results), sort_keys=True))
    sys.stdout.flush()
    os._exit(0)  # native teardown has crashed in past runs; results are out

def main():
    module_dir, checkout = sys.argv[1], sys.argv[2]
    names = sys.argv[3:] or list(CASES)
    if names and names[0] == "--child":
        run_case(names[1], module_dir, checkout); return
    for name in names:
        p = subprocess.run([sys.executable, os.path.abspath(__file__),
                            module_dir, checkout, "--child", name],
                           capture_output=True, text=True, timeout=600)
        sys.stdout.write(p.stdout); sys.stderr.write(p.stderr)
        assert p.returncode == 0, (name, p.returncode, p.stderr[-2000:])
        assert "RESULT " in p.stdout, name
    print("ALL_ASSERTS_PASS", " ".join(names))

if __name__ == "__main__":
    main()
```

`run_strengthening_16dec.py`:

```python
#!/usr/bin/env python3
"""Tau Bounty 01 strengthening, 16 Dec 2026: design v1 fragment parser/
screen/canonical totalisation; totalized units of the six fragment texts on
the real engine (same steps as run_evidence_16dec.py, imported beside this
file, plus probes), RSS/tref observations, own stress texts in the caps
under a hard timeout, fresh-process recheck. Engine-text only; timings are
shared-machine observations, never bounds; timeouts reported, mismatches
exit non-zero. Usage: python run_strengthening_16dec.py <module-dir> <checkout> [timeout_s]
"""
import gc, hashlib, json, os, re, subprocess, sys, tempfile, time
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import run_evidence_16dec as E
IN = {5:64,6:64,100:24,101:256,102:384,103:384,104:384,105:24,106:24,107:24,
   108:256,117:64,118:24, **{n:64 for n in range(109,117)}}
OUT = {100:24,125:64,126:24,127:256,128:24,129:64,130:24,139:24,
   **{n:24 for n in range(101,109)}, **{n:384 for n in range(109,117)},
   **{n:64 for n in range(117,125)}, **{n:64 for n in range(131,139)}}
def default_rhs(n):
  return f"i{n-8}[t]:bv[64]" if 117<=n<=124 else "i117[t]:bv[64]" if n==125 \
    else "{ 0 }:bv[%d]" % OUT[n]
TOK = re.compile(r"\s*(?:([io])(\d+)\[t\]:bv\[(\d+)\]|\{\s*(#x[0-9a-fA-F]+|#b[01]+|\d+)\s*\}:bv\[(\d+)\]|"
        r"(\(bv\[64\]\))|(&&|\|\||!=|<=|>=|[?:=<>+\-*/%!()]))")
def tokens(s):
  s, out, i = s.strip(), [], 0
  while i < len(s):
    m = TOK.match(s, i)
    if not m or m.end() == i: raise ValueError(f"bad token {s[i:i+30]!r}")
    i = m.end()
    if m.group(1): out.append(("s", m.group(1), int(m.group(2)), int(m.group(3))))
    elif m.group(4) is not None:
      v = m.group(4)
      out.append(("c", int(v[2:],16) if v[:2]=="#x" else int(v[2:],2)
            if v[:2]=="#b" else int(v), int(m.group(5))))
    elif m.group(6): out.append(("cast",))
    else: out.append((m.group(7),))
  return out
class P:
  def __init__(s,t): s.t, s.i = t, 0
  def peek(s): return s.t[s.i][0] if s.i < len(s.t) else None
  def eat(s,k=None):
    t = s.t[s.i]; assert k is None or t[0]==k, (k,t); s.i += 1; return t
  def bin(s,ops,f):
    x=f()
    while s.peek() in ops: op=s.eat()[0]; x=(op,x,f())
    return x
  def term(s): return s.bin(("+","-"),s.mul)
  def mul(s): return s.bin(("*","/","%"),s.prim)
  def prim(s):
    t = s.eat()
    if t[0]=="cast": return ("cast", s.prim())
    if t[0]=="(": x=s.term(); s.eat(")"); return x
    assert t[0] in ("s","c"), t; return t
  def cond(s): return s.bin(("||",),s.cand)
  def cand(s): return s.bin(("&&",),s.cun)
  def cun(s):
    if s.peek()=="!": s.eat(); return ("!", s.cun())
    if s.peek()=="(":
      j = s.i
      try: s.eat("("); x=s.cond(); s.eat(")"); return x
      except Exception: s.i = j
    l, op = s.term(), s.eat()[0]
    assert op in ("=","!=","<","<=",">",">="), op
    return ("cmp", op, l, s.term())
def parse_all(s, kind):
  p = P(tokens(s)); x = getattr(p, kind)(); assert p.i==len(p.t); return x
def twidth(x):
  if x[0]=="s": assert x[1]=="i" and IN.get(x[2])==x[3], x; return x[3]
  if x[0]=="c": assert x[2] in (24,64,256,384) and 0<=x[1]<1<<x[2]; return x[2]
  if x[0]=="cast": assert twidth(x[1])==24; return 64
  op,l,r = x; w = twidth(l); assert w==twidth(r) and w in (24,64), x
  if op=="*": assert "c" in (l[0],r[0]), "*"
  if op in "/%": assert r[0]=="c" and r[1], "/%"
  return w
def check_cond(x):
  if x[0] in ("&&","||"): check_cond(x[1]); check_cond(x[2])
  elif x[0]=="!": check_cond(x[1])
  else:
    _,op,l,r = x; w=twidth(l); assert w==twidth(r)
    if w in (256,384): assert op in ("=","!=") and l[0] in "sc" and r[0] in "sc"
def top_split(s, sep):
  parts,d,j,i = [],0,0,0
  while i < len(s):
    d += (s[i]=="(")-(s[i]==")")
    if d==0 and s.startswith(sep,i): parts.append(s[j:i]); i+=len(sep); j=i; continue
    i += 1
  return parts+[s[j:]] if parts else None
def _wraps(s):
  d = 0
  for i,ch in enumerate(s):
    d += (ch=="(")-(ch==")")
    if d==0 and i<len(s)-1: return False
  return d==0
def parse_f(s):
  s = s.strip()
  while s.startswith("(") and _wraps(s): s = s[1:-1].strip()
  q = top_split(s, "?")
  if q and len(q)==2:
    ab = top_split(q[1], ":"); assert ab and len(ab)==2
    ca = parse_all(q[0],"cond"); check_cond(ca)
    return ("?", q[0].strip(), ca, parse_f(ab[0]), parse_f(ab[1]))
  cs = top_split(s, "&&")
  if cs:
    nodes = [parse_f(c) for c in cs]; x = nodes[0]
    for y in nodes[1:]:
      assert not mentioned(x) & mentioned(y), "overlap"
      x = ("&",x,y)
    return x
  m = re.fullmatch(r"o(\d+)\[t\]:bv\[(\d+)\] = (.+)", s); assert m, s[:60]
  n,w = int(m.group(1)), int(m.group(2)); assert OUT.get(n)==w, n
  rhs = parse_all(m.group(3),"term"); assert twidth(rhs)==w
  if w in (256,384): assert rhs[0] in "sc"
  return ("a",n,s,rhs)
def mentioned(x):
  return {x[1]} if x[0]=="a" else mentioned(x[3])|mentioned(x[4]) if x[0]=="?" \
    else mentioned(x[1])|mentioned(x[2])
def show(x):
  return x[2] if x[0]=="a" else f"(({x[1]}) ? ({show(x[3])}) : ({show(x[4])}))" \
    if x[0]=="?" else f"{show(x[1])} && {show(x[2])}"
def totalize(x, S):
  # design rule: conditional both branches same set; disjoint conjunction
  # to the mentioning operand (neither: left); leaf fills defaults
  if x[0]=="?": return ("?",x[1],x[2],totalize(x[3],S),totalize(x[4],S))
  if x[0]=="&":
    sr = S & mentioned(x[2]); return ("&",totalize(x[1],S-sr),totalize(x[2],sr))
  f = [f"o{n}[t]:bv[{OUT[n]}] = {default_rhs(n)}" for n in sorted(S-{x[1]})]
  return ("a",x[1]," && ".join([x[2]]+f),x[3]) if f else x
def screen(body):
  info, err = dict(E.counts(body)), []
  try:
    a = parse_f(body); t = show(totalize(a, mentioned(a))); u = f"always ( {t} )."
    info.update(mentioned=sorted(mentioned(a)), tot_body=t,
          tot_bytes=len(u.encode()),
          tot_sha256=hashlib.sha256(u.encode()).hexdigest())
  except Exception as e: err.append(f"fragment: {e}")
  for k,cap in (("comparisons_total",64),("condition_comparisons",32),
         ("body_paren_depth",32),("tot_bytes",8192)):
    if info.get(k,0) > cap: err.append(f"{k}>{cap}")
  return info, err
def ev(x,v):
  if x[0]=="s": return v.get(x[2],0) & (1<<x[3])-1
  if x[0]=="c": return x[1]
  if x[0]=="cast": return ev(x[1],v)
  op,l,r = x; a,b = ev(l,v), ev(r,v)
  return {"+":a+b,"-":a-b,"*":a*b,"/":a//b,"%":a%b}[op] & (1<<twidth(l))-1
def evc(x,v):
  if x[0]=="&&": return evc(x[1],v) and evc(x[2],v)
  if x[0]=="||": return evc(x[1],v) or evc(x[2],v)
  if x[0]=="!": return not evc(x[1],v)
  _,op,l,r = x; a,b = ev(l,v), ev(r,v)
  return {"=":a==b,"!=":a!=b,"<":a<b,"<=":a<=b,">":a>b,">=":a>=b}[op]
def written(x,v):
  if x[0]=="a": return {x[1]: ev(x[3],v)}
  if x[0]=="?": return written(x[3] if evc(x[2],v) else x[4], v)
  return {**written(x[1],v), **written(x[2],v)}
def packet(body, inputs):
  a = parse_f(body)
  v = {int(k[1:]): int(x,16) if isinstance(x,str) else x for k,x in inputs.items()}
  w = written(a,v)
  d = lambda n: v.get(n-8,0) if 117<=n<=124 else v.get(117,0) if n==125 else 0
  return w, {n: w.get(n,d(n)) for n in sorted(mentioned(a))}
I,O,C,cond,conj = E.I,E.O,E.C,E.cond,E.conj
def V(**k):
  d = dict(i5=10**9,i100=2,i106=16777215,i117=10**9,
      **{f"i{n}":10**12+n for n in range(109,117)}); d.update(k); return d
def A(n,r): return f"{O(n,OUT[n])} = {r}"
def chain(n): return " + ".join(f"{I(109+k%4,64)} * {C(k+3,64)}" for k in range(n))
def stress():
  s = {}
  x = conj(A(100,C(0,24)),A(117,I(109,64)),A(125,I(117,64)))
  for k in range(13,-1,-1):
    x = cond(f"{I(109,64)} % {C(97+k*13,64)} = {C(k,64)}",
        conj(A(100,C(1,24)),A(117,f"{I(109,64)} + {C(k+1,64)}"),
           f"{O(125,64)} = {I(117,64)} + {C(86400*(k+1),64)}"), x)
  s["nested_mod"] = (x, [V(i109=1234567,i106=5000)])
  at = [f"({I(109+k%8,64)} % {C(89+k*7,64)} < {C(80+k,64)})" for k in range(16)] + \
    [f"({I(106,24)} / {C(k+2,24)} <= {C(9000000-k*1000,24)})" for k in range(16)]
  outs = list(range(100,109))+list(range(117,124))
  br = lambda t: conj(*[f"{O(n,OUT[n])} = " + (f"{I(106,24)} / {C(n-97,24)}"
             if OUT[n]==24 else f"{I(n-8,64)} + {C(t+n,64)}") for n in outs])
  s["cond32_total64"] = (cond(" && ".join(at[:16])+" && ("+" || ".join(at[16:])+")",
                br(1),br(2)), [V()])
  parts = []
  for n in range(100,140):
    w = OUT[n]
    r = f"{I(106,24)} / {C(n-98,24)} + {I(105,24)} % {C(997,24)}" if w==24 else \
      f"{I(102+n%3,384)}" if w==384 else f"{I(101,256)}" if w==256 else \
      f"{chain(6)} + {I(109+n%8,64)} / {C(7919+n,64)}"
    parts.append(f"{O(n,w)} = {r}")
  s["wide40_conj"] = (conj(*parts), [V(i101="ab"*32,i102=E.BOB,i103=E.BOB,
                    i104=E.CAROL,i105=12345)])
  parts = [cond(conj(f"({I(109+k,64)} % {C(401+k*31,64)} < {C(200+k,64)})",
           f"({I(110+k%7,64)} / {C(104729+k,64)} != {C(k,64)})"),
         f"{O(117+k,64)} = {I(109+k,64)} / {C(3+k,64)} + {I(110+k%7,64)} % {C(999983,64)}",
         f"{O(117+k,64)} = {I(109+k,64)} * {C(17+k,64)}") for k in range(8)]
  s["conj8_conds"] = (conj(A(100,C(1,24)),*parts,
                  A(125,f"{I(117,64)} + {C(604800,64)}")), [V()])
  s["legs8_literals"] = (conj(A(100,C(8,24)),
    *[f"{O(101+k,24)} = {I(106,24)} / {C(11+k*6,24)}" for k in range(8)],
    *[f"{O(109+k,384)} = {{ #x{('%02x'%(17+k*29))*48} }}:bv[384]" for k in range(8)],
    *[f"{O(117+k,64)} = {I(109+k,64)} + (bv[64]) {I(106,24)}" for k in range(8)]),
    [V(i100=0,i102=E.BOB)])
  for n in range(1,400):
    b = conj(f"{O(117,64)} = {chain(n)}",f"{O(118,64)} = {I(110,64)} % {C(999999937,64)}",
        A(125,f"{I(117,64)} + {C(86400,64)}"),A(100,C(1,24)))
    if len(f"always ( {b} ).".encode()) > 8192: break
    body = b
  s["bytes_near_cap"] = (body, [V(i106=1)])
  x = conj(A(100,C(0,24)),A(117,I(109,64)))
  for k in range(15,-1,-1):
    x = cond(f"{I(109,64)} = {C(k,64)}",
        conj(A(100,C(1,24)),A(117,C(k+100,64))), x)
  s["deep_chain"] = (x, [V(i109=15,i106=1)])
  return s
PROBES = {
"t_abi64": [("probe_actor", dict(i5=1000,i100=1,i103=E.BOB,i104=E.BOB,i105=10,i106=200,i109=7,i117=1500))],
"credit": [("probe_zero", dict(i5=900,i100=0,i102=E.BOB,i106=0))],
"split20": [("probe_noncredit", dict(i100=1,i102=E.BOB,i106=101))],
"royalty5": [("probe_noncredit", dict(i100=2,i102=E.BOB,i106=101))],
"monthly31": [("probe_nonwake", dict(i5=1800000000,i100=1,i106=10000,i109=3,i110=2027,i117=1803772800)),
       ("probe_short_close", dict(i5=1803772800,i100=2,i106=499,i109=3,i110=2027,i117=1803772800))],
"grant": [("probe_nonwake", dict(i5=1796000000,i100=1,i103=E.BOB,i106=5000,i109=4,i117=1796500000)),
     ("probe_short_close", dict(i5=1796000000,i100=2,i103=E.BOB,i106=499,i109=4,i117=1796000000))]}
def rss_kb():
  return int([l for l in open("/proc/self/status") if l.startswith("VmRSS:")][0].split()[1])
def child(jobfile, mdir, co):
  job = json.load(open(jobfile))
  sys.path.insert(0,co); sys.path.insert(0,mdir); gc.disable()
  t0=time.perf_counter(); import tau_native
  module = tau_native.load_tau_module(); load = time.perf_counter()-t0
  obs = lambda: dict(rss_kb=rss_kb(), tref_count=module.tref_count())
  before = obs()
  with tempfile.NamedTemporaryFile("w",suffix=".tau",delete=False) as f:
    f.write(f"always ( {job['body']} )."); path=f.name
  t0=time.perf_counter(); iface = tau_native.TauInterface(path)
  build = time.perf_counter()-t0; after, steps = obs(), []
  for st in job["steps"]:
    feed = {k[1:]: "#x"+v if isinstance(v,str) else str(v) for k,v in st["inputs"].items()}
    t0=time.perf_counter(); out = iface.communicate_multi(input_stream_values=feed)
    steps.append(dict(step=st["step"], inputs=st["inputs"],
             raw={str(k):str(v) for k,v in sorted(out.items())},
             step_s=round(time.perf_counter()-t0,6)))
  print("RESULT "+json.dumps(dict(name=job["name"], load_s=round(load,6),
    build_s=round(build,6), pre=before, post=after,
    post_steps=obs(), steps=steps), sort_keys=True)); sys.stdout.flush(); os._exit(0)
def run_job(name, body, steps, mdir, co, tmo):
  with tempfile.NamedTemporaryFile("w",suffix=".json",delete=False) as f:
    json.dump(dict(name=name,body=body,steps=steps),f); jf=f.name
  t0=time.perf_counter()
  try: p = subprocess.run([sys.executable,os.path.abspath(__file__),mdir,co,
              "--child",jf], capture_output=True, text=True, timeout=tmo)
  except subprocess.TimeoutExpired:
    return dict(name=name,status=f"timeout_{tmo}s",wall_s=round(time.perf_counter()-t0,3))
  wall = round(time.perf_counter()-t0,3)
  line = [l for l in p.stdout.splitlines() if l.startswith("RESULT ")]
  if p.returncode or not line:
    return dict(name=name,status="error",returncode=p.returncode,wall_s=wall,
          err_tail=p.stderr[-1500:],out_tail=p.stdout[-800:])
  r=json.loads(line[-1][7:]); r.update(status="ok",wall_s=wall); return r
def vals(s): return {int(k): E.parse(v) for k,v in s["raw"].items()}
def main():
  mdir, co = sys.argv[1], sys.argv[2]
  if sys.argv[3:4]==["--child"]: child(sys.argv[4],mdir,co); return
  tmo = int(sys.argv[3]) if len(sys.argv)>3 else 180
  R = dict(tmo_s=tmo, boundaries={}, texts={}, stress={}, recheck={})
  st, base = stress(), stress()["cond32_total64"][0]
  deep = lambda d: "("*d+f"{I(109,64)}"+")"*d
  cases = {"t_exact_bv24": E.T_BODY,
   "overlap": conj(A(117,I(109,64)),A(117,C(1,64))),
   "output_in_cond": cond(A(117,C(1,64)),A(117,C(1,64)),A(117,C(2,64))),
   "comp64": base, "comp65": conj(base,A(130,C(0,24))),
   "cond33": cond(" && ".join(f"({I(109,64)} != {C(k,64)})" for k in range(33)),
             A(117,C(1,64)),A(117,C(2,64))),
   "depth_32": f"{O(117,64)} = {deep(32)}", "depth_33": f"{O(117,64)} = {deep(33)}",
   "bytes_under": st["bytes_near_cap"][0],
   "bytes_over": conj(st["bytes_near_cap"][0],f"{O(119,64)} = {chain(8)}")}
  for k,b in cases.items():
    i,e = screen(b); i.pop("tot_body",None); R["boundaries"][k]=dict(**i,errors=e)
  assert not R["boundaries"]["comp64"]["errors"]
  assert not R["boundaries"]["depth_32"]["errors"]
  for k in ("t_exact_bv24","overlap","output_in_cond",
       "comp65","cond33","depth_33","bytes_over"):
    assert R["boundaries"][k]["errors"], k
  for name in ("t_abi64","credit","split20","royalty5","monthly31","grant"):
    body = E.CASES[name][0](); info,err = screen(body); assert not err,(name,err)
    steps = [dict(step=n,inputs=i) for n,i,_ in E.CASES[name][1]()] + \
        [dict(step=n,inputs=i) for n,i in PROBES[name]]
    orig = run_job(name+"_original",body,steps,mdir,co,tmo)
    tot = run_job(name+"_totalized",info["tot_body"],steps,mdir,co,tmo)
    assert orig["status"]==tot["status"]=="ok",(name,orig.get("status"),tot)
    checks=[]
    for s,so,sx in zip(steps,orig["steps"],tot["steps"]):
      w,want = packet(body,s["inputs"]); go,gx = vals(so),vals(sx)
      for n,x in want.items(): assert gx.get(n,0)==x,(name,s["step"],n,gx.get(n),x)
      for n,x in w.items(): assert go.get(n,0)==x==gx.get(n,0),(name,s["step"],n)
      checks.append(dict(step=s["step"],written=sorted(w),omitted=sorted(set(want)-set(w)),
        differs_raw={str(n):[go.get(n,0),gx.get(n,0)]
                     for n in want if go.get(n,0)!=gx.get(n,0)}))
    R["texts"][name]=dict(**info,original=orig,totalized=tot,checks=checks)
    print("TEXT",name,info["tot_bytes"],tot["build_s"],flush=True)
  for name,(body,ins) in st.items():
    info,err = screen(body); steps=[dict(step=f"s{k}",inputs=i) for k,i in enumerate(ins)]
    rec = dict(**info,screen_errors=err,body=body)
    if err: rec["run"]=dict(status="screen_refused")
    else:
      r = run_job("stress_"+name,info["tot_body"],steps,mdir,co,tmo)
      if r["status"]=="ok":
        for s,sx in zip(steps,r["steps"]):
          _,want = packet(body,s["inputs"]); gx=vals(sx)
          for n,x in want.items(): assert gx.get(n,0)==x,(name,n,gx.get(n),x)
        r["asserts"]="pass"
      rec["run"]=r
    R["stress"][name]=rec; print("STRESS",name,rec["run"]["status"],
                  rec["run"].get("build_s"),flush=True)
  jobs = [(n,R["texts"][n]["tot_body"],
      [dict(step=s["step"],inputs=s["inputs"]) for s in R["texts"][n]["totalized"]["steps"]])
      for n in R["texts"]]
  done = [n for n,r in R["stress"].items() if r["run"]["status"]=="ok"]
  if done:
    slow = max(done,key=lambda n:R["stress"][n]["run"]["build_s"])
    R["slowest_stress"]=slow
    jobs.append(("stress_"+slow,R["stress"][slow]["tot_body"],
          [dict(step=s["step"],inputs=s["inputs"]) for s in R["stress"][slow]["run"]["steps"]]))
  for name,body,steps in jobs:
    R["recheck"][name]=run_job("recheck_"+name,body,steps,mdir,co,tmo)
    print("RECHECK",name,R["recheck"][name]["status"],R["recheck"][name].get("wall_s"),flush=True)
  out = os.path.join(os.path.dirname(os.path.abspath(__file__)),"strengthening-results.json")
  json.dump(R,open(out,"w"),indent=1,sort_keys=True)
  print("ALL_STRENGTHENING_ASSERTS_PASS",out)
if __name__=="__main__": main()
```

Both drivers are in this comment: no branch, fork file or private log is needed to rerun them, and the timings above are the only timings claimed.
