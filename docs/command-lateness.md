# Command lateness (T-002)

Design and test vectors for [issue 1](https://github.com/PodUtils/podnode/issues/1).
The vectors are inputs and expected results for the future Rust test
`command_lateness_guard`. No Podnode binary or executable test exists yet.

## Dispatch contract

Stamp an imperative when the sender submits it, before any queue. Keep its
original stamp on replay. Use monotonic microseconds for commands and
heartbeats. Use the node clock at dispatch, including time in local queues.
Keep the guard for the same logical session across a transport resume.
Start a new guard when either clock epoch changes. Exclude frames from the
old session before priming the new guard.

Prime the guard from a fresh heartbeat. On a new session, use a heartbeat
sent in response to a new node probe to exclude buffered samples. Until
then, refuse each imperative with `unprimed` and make zero handler calls.
A first heartbeat only establishes a reference. Absolute transit time is
unknown.

For a stamped sample, subtract sender time from node time in signed wide
arithmetic. Call this offset D. The first heartbeat sets baseline B to D.
For each later heartbeat or imperative, set B to the smaller of D and the
previous B plus floor(elapsed node microseconds / 1000). Measure elapsed
time since the preceding sample. Save B and the sample time. Relative age
is D minus B. Dispatch an imperative once for this delivery if age is at
most its configured per-kind limit. Otherwise return `stale { age_us }`
and make zero handler calls. This guard assumes authenticated, sequenced
transport; it does not deduplicate deliveries.

For path recovery, use fresh probe replies and a configured heartbeat age
limit. Start a timer at the first late reply. Clear it on a timely reply.
After more than five seconds of consecutive late replies, set B to the
current reply's offset and clear the timer. Commands may lower B or track
bounded drift, but cannot force a reset by draining a backlog. If probes
stop arriving, retain the baseline across the silence.

State and query frames bypass the guard and do not train it. Apply the
latest desired-state version. Answer a query regardless of its age.

## Deterministic fixtures

Use a mock ordered transport and record handler calls and replies. Advance
fake clocks to the values below. Never sleep. All times are microseconds.
The sender reads 1,000,000,000 plus S. The node reads R. Both limits are
2,000,000 in these fixtures. Repeat with the 1,000,000,000 added to R
instead of S. Expect identical results.

Start with an empty guard. Deliver rows in order. Hold queued frames
through the 30-second gap. Run once on an open stream and once with a
transport resume immediately before the burst. Use the same logical
session in both runs.

| Frame | S | R | Expected dispatch result |
| --- | ---: | ---: | --- |
| imperative | 0 | 0 | unprimed |
| fresh heartbeat | 0 | 30000 | primed |
| imperative | 100000 | 270000 | call |
| heartbeat | 270000 | 300000 | timely |
| buffered imperative | 300000 | 30300000 | stale, age_us 29940000 |
| buffered imperative | 29200000 | 30300000 | call |
| state, version 8 (current 7) | 310000 | 30300000 | apply version 8 |
| query | 320000 | 30300000 | answer |
| imperative | 30300000 | 30330000 | call |

For the age boundary, start a new guard for each row. Prime at S = R = 0.
Deliver one imperative at R = 3,000,000. Drift permits B to rise by 3,000.

| S | Relative age | Expected result |
| ---: | ---: | --- |
| 997001 | 1999999 | call |
| 997000 | 2000000 | call |
| 996999 | 2000001 | stale, age_us 2000001 |

For drift and resync, prime at S = R = 0. For i = 1 through 36,000,
deliver a fresh heartbeat with S = 99,995 × i and R = 100,000 × i.
Expect every reply to be timely (50 ppm drift for one hour). Continue
for 52 samples with the same formulas and add 3,000,000 to R. Expect
51 late replies at 100 ms intervals. At reply 51 exactly five seconds
have elapsed since the first late reply. Reply 52 resets B. An imperative
with the same stamp and arrival time as reply 52 must dispatch.

For a negative control, replace the drift divisor 1000 with 1. Repeat the
outage fixture. The first buffered imperative now dispatches. The test
must fail on its expected stale reply and zero handler calls.
