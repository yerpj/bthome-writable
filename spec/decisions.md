# Decisions log

One entry per resolved question. `[VERIFY]` entries record the measured result
that closed a risk; `[DECISION]` entries record an owner ruling. Entries are
append-only: supersede, never rewrite.

---

## D-005 — `bthome-ble` tolerance of the `0xFF` declaration object  [VERIFY, T0.5]

**Status:** closed, 2026-09-08. **Closes risk #1.** **Result: primary path confirmed** —
the declaration lives in the BTHome service data; the manufacturer-data fallback
(§3.1, open decision 3) is **not needed** and stays a documented contingency only.

**Method.** `bthome-ble` 3.24.0 (latest on PyPI at the time of writing), fed
synthetic BTHome v2 advertisements through `BTHomeBluetoothDeviceData.update()`.
Reproducible as `tools/tests/test_bthome_ble_tolerance.py` (8 tests, part of CI).

**Findings.**

1. **`0xFF` is free.** `MEAS_TYPES` holds 95 object IDs, the highest assigned is
   `0xF2`. No collision with the declaration ID.
2. **An unknown object ID is skipped quietly, not fatally.** In the V2 branch of
   `_parse_payload`, an ID absent from `MEAS_TYPES` logs at **DEBUG**
   (`"Invalid Object ID found in payload"`) and `break`s out of the object loop.
   No exception, no WARNING/ERROR, and every object parsed *before* it is kept
   and dispatched normally.
3. **Therefore placement is not free: the declaration MUST be last.** Objects
   after it are silently lost. Verified both ways — declaration last keeps
   `battery` + `light`; declaration first yields no sensors at all. §3.1's
   SHOULD becomes a **MUST** in the normative spec (see D-006).
4. **"Last" also satisfies the ascending-ID rule for free.** `bthome-ble` emits a
   real `WARNING` when object IDs are not in ascending order. `0xFF` is above
   every assigned ID, so putting the declaration last is simultaneously the
   ordering-compliant position. No warning observed.
5. **Multi-instance works and its upstream naming matches our model.** Three
   `0x1E` objects in one packet become `light_1`, `light_2`, `light_3` —
   suffixed by 1-based occurrence index *in packet order*. Upstream entity
   naming and our positional bitmask indices therefore agree by construction,
   which is a free consistency win for §3.1 multi-instance.
6. **The write-only pattern (§3.2) is safe upstream.** A zero-length object
   (`0x53` text, len 0) is skipped by `bthome-ble` (`obj_data_length == 0` →
   `continue`, and the loop still advances — no hang) and produces no sensor
   entity. Preceding sensors are unaffected. So a write-only placeholder costs
   nothing on the core-BTHome side.
7. **Encrypted advertising behaves identically.** The declaration sits inside the
   ciphertext and meets the same object loop after decryption; a payload with a
   trailing `0xFF` declaration decrypts, verifies the bindkey, and yields its
   sensors. Nonce confirmed as `MAC(6, natural order) || 0xD2 0xFC ||
   device-info byte || counter(4 LE)`, matching §3.4's plan to vary the
   device-info byte per direction.

**Consequences for the spec.** §3.1 placement becomes normative (MUST be last);
open decision 3 (manufacturer-data container details) is de-prioritised;
risk #1 closed.

**Caveat.** This pins behaviour of `bthome-ble` 3.24.0. Point 3 in particular is
an implementation detail of upstream's parser, not a documented guarantee —
worth re-running on version bumps (the test is in CI, so a regression surfaces
on the next dependency update).

---

## D-006 — Declaration placement: last element  [DECISION, T0.2]

**Status:** proposed by the agent on the strength of D-005, awaiting owner
confirmation.

Normative wording: the declaration object MUST be the last element of the
BTHome service data. Rationale in D-005 points 3 and 4.

---

## D-001 — GATT service and characteristic UUIDs  [DECISION, T0.2]

**Status:** revised 2026-09-10 on Gordon's advice, superseding the values chosen
by the owner on 2026-09-08.

```
Service:              2FAA0001-3B0B-4B1A-9E2A-B4C2952E62F2
Write characteristic: 2FAA0002-3B0B-4B1A-9E2A-B4C2952E62F2
```

Properties on the characteristic: `write`, `write-no-response`.

The first choice was two independent UUID v4s — `2FAA47BC-…` and `639333F3-…` —
on the reasoning that the values are arbitrary and need only be collision-free.
That is true and still misses the convention: in Bluetooth one randomly assigns
*one* 128-bit UUID and varies the second 16-bit group per characteristic. The
device then stores one base instead of two unrelated UUIDs, which on a board
with 64 kB is the whole point. The base here keeps the low 96 bits of the
original service UUID, so only the discriminator is new.

This was exactly the question §6 of `for-gordon.md` put to him, and it is the
reason the values were held provisional rather than frozen early.

**Still provisional until the first public release.** They freeze permanently
there (risk #11) and must never change after.

---

## D-002 — Bitmask bit numbering  [DECISION, T0.2]

**Status:** adopted as recommended in the working document, awaiting Gordon's
acknowledgement (trivial, but pin it before anyone writes a second
implementation).

Bit *n* of the declaration bitmask refers to the *n*-th BTHome object of the
same packet, **bit 0 = the first object**, counting objects (not bytes) from the
start of the payload, the device-information byte excluded. Confirmed against
Gordon's own example: `40 0161 1E01 FF02` has battery at position 0 and the
light at position 1, and declares `0x02` = bit 1 = the light.

---

## D-003 — Simultaneous BLE connection cap  [DECISION, T0.2]

**Status:** decided by the owner, 2026-09-08. **Default 2.**

**Corrected 2026-09-23.** This said "user-configurable through the integration's
options flow". There is no options flow: `async_setup_entry` reads
`CONF_MAX_CONNECTIONS` from `entry.options`, and nothing can put it there. The
cap is effectively fixed at 2. Adding the flow is on the Home Assistant
quality-scale list rather than here.

**Done 2026-10-23, and the cap had to be repaired first: D-132.**

A typical ESPHome Bluetooth proxy offers three connection slots; capping at two
leaves room for an Espruino UART/Web-IDE session (the coexistence rule of §5).
Made configurable for setups with several adapters or proxies. Zero-config is
preserved: the option has a working default and is never required.

---

## D-004 — License  [DECISION, T0.2]

**Status:** decided by the owner, 2026-09-08. **MIT**, both sides, one `LICENSE`
at the repo root. Matches Espruino's own license and keeps friction lowest for
an eventual merge into BTHome.

---

## D-007 — Confirmation timeout before revert  [DECISION, T0.2]

**Status:** decided by the owner, 2026-09-08. **Adaptive:
`max(5 s, 2 × observed advertising interval)`**, replacing the fixed 5 s default
proposed in the working document.

There is no acknowledgement in this protocol: after a write, HA shows the new
value optimistically and waits for the device's next advertisement to confirm
it. A fixed 5 s window produces false reverts on any device advertising more
slowly than that — the actuator really did change, but the HA entity snaps back.
HA already observes each device's advertising interval, so the window can be
derived from it at no configuration cost: a 5 s floor for healthy devices,
two intervals of grace for slow ones. Zero-config is preserved (§ rule 4).

Applies to read-write entities only; write-only entities (§3.2) are stateless
and never wait for confirmation.

---

## D-008 — Encrypted write payload field order  [DECISION, T0.2]

**Status:** decided by the owner, 2026-09-08. **Supersedes the working document
§3.4**, which specified `[counter][ciphertext][MIC]`.

The encrypted write payload is:

```
<ciphertext> <counter u32 LE> <MIC 4>
```

i.e. exactly BTHome's encrypted-advertising layout minus the device-information
byte, which for writes is implicit (§5.1 of PROTOCOL.md).

**Why the change.** The working document's order was almost certainly written in
passing rather than chosen: it makes the two directions differ for no benefit.
Aligning them lets both implementations share one framing routine — concretely
relevant on the Espruino side, which must build encrypted advertising *and*
parse encrypted writes on a RAM-constrained target. It also removes a gratuitous
divergence from a specification whose case to the BTHome maintainers rests on
reusing BTHome's own formats.

The rejected alternative kept the counter at fixed offset 0, so a device could
check it before decrypting without knowing the payload length. Marginal: the
length of a GATT write is always known.

**To do:** flag the correction to Gordon in espruino#8013 — it is a detail, but
the working document is the shared artefact and it now differs from the spec.

---

## D-009 — Write-only detection is limited to variable-length objects  [DECISION, T1.2]

**Status:** decided by the agent while implementing, **flagged to the owner for
relay to Gordon** — it narrows a sentence of §3 that was written loosely.

**The problem.** §3 says a write-only object is declared by advertising it "with
an empty/zero value". For a variable-length object that is unambiguous: a length
byte of 0 cannot occur any other way. For a **fixed-length** object it is not
detectable at all — a light that is off advertises `1E 00`, byte-identical to a
"zero value" placeholder. A receiver cannot tell a write-only trigger from an
actuator that happens to be in its zero state, and guessing wrong means either
exposing a stateless entity for a real switch, or applying the confirm/revert
model to something that will never confirm.

**The resolution.** Write-only is recognised only for variable-length objects
(text, raw) advertising length 0, and — once T2.1 lands them — for event-class
objects, whose "none" value is already a defined no-op rather than a state.
Every other object is treated as read-write.

**Why this loses nothing.** Write-only exists for actuators with no meaningful
uplink: a display, a buzzer, a trigger. Those are exactly the variable-length
and event-class objects. A write-only *boolean* is close to meaningless, and a
device wanting one can advertise an event object instead.

**Spec change required:** §3's "empty/zero value" should become "a
variable-length object advertising a length of 0, or an event-class object
advertising its 'none' value". Not applied to PROTOCOL.md yet — §3 is
co-designed and rule 2 sends it through Gordon.

**Cross-version re-check (2026-09-08).** D-005's findings were re-run against
`bthome-ble` **3.22.1**, the version Home Assistant 2025.1 pins — the release the
integration's test harness actually runs on. Every conclusion holds: `0xFF` is
free (that release's highest assigned ID is `0x65`), unknown IDs are skipped
quietly, and all fourteen advertising fixtures parse to exactly their expected
sensors with no log record above DEBUG. The integration's manifest therefore
requires `bthome-ble>=3.22.1` rather than the newest release.

---

## D-010 — The confirmation window opens when the write lands  [VERIFY + fix, T1.2]

**Status:** closed on hardware, 2026-09-08. Measured end to end: Home Assistant
2026.7.4 on a Raspberry Pi 3 with its built-in adapter, writing to a Puck.js
running the reference module.

**What was wrong.** The confirmation window (§6, D-007) was started as soon as
the entity queued its value. That folded four things into a window meant to
measure only one:

```
click ─┬─ debounce ─┬─ connect ─┬─ write ─┬─ disconnect ─┬─ adapter resumes ─┬─ next adv
       │            │           │         │              │  scanning         │
       └────────────────────── window was measured from here ─────────────────┘
                                          └── window should start here ───────┘
```

**What it looked like.** Every toggle bounced. Traced from the entity state:

```
turn_on    500 ms  on     (optimistic)
          5343 ms  off    (window expired -- reverted)
          7312 ms  on     (the confirming advertisement finally arrived)
```

The write always worked. The receiver simply gave up before the device could
answer, then corrected itself two seconds later — which reads to a user as an
actuator that refuses commands and then obeys anyway.

**Why the tests missed it.** They mock the transport, so a write "completes"
instantly and the two start times coincide. Only a real radio separates them:
a host with one Bluetooth adapter cannot scan while it is connected, so several
seconds pass between the click and the first moment a confirmation could even be
observed.

> **Corrected by D-047.** True of the Windows host this was measured on, not of
> single-adapter hosts in general: a Raspberry Pi running BlueZ keeps scanning
> while connected. The seconds are real, but they are connection setup. The fix
> below stands either way.

**The fix.** The coordinator now reports when a queued write has actually been
delivered, and the entity opens its window then. A write that fails outright
reverts immediately rather than waiting out a window for an answer that cannot
come.

**Result.** Three consecutive toggles from the Home Assistant UI, each settling
in under a second with no spurious transition, and the device's advertising
independently confirmed as `4000cf01641e01ff04` — light object `1E 01`.

**Consequence for the spec.** None: §6 already says the window covers the
device's refresh. This was an implementation reading of it, and the diagram
above is worth keeping for whoever implements the next receiver.

---

## D-011 — Reverting takes evidence, not just elapsed time  [VERIFY + fix, T1.2]

**Status:** closed on hardware, 2026-09-08. Refines D-010, which fixed *when*
the confirmation window opens; this fixes *what* closes it.

**What was wrong.** The window was purely a timer. A receiver could therefore
revert an entity having heard nothing at all from the device — a verdict
reached on no evidence, and quite possibly wrong, since the device may have
obeyed and simply not been heard.

That is not a corner case. A host with a single Bluetooth adapter **cannot scan
while it is connected**, and takes seconds to resume afterwards. Every write
therefore begins with a deliberate blackout of exactly the channel the
confirmation must arrive on. Measured on the development host: four
advertisements caught in thirty seconds from a device advertising every two,
with complete silence for stretches after each connection.

**The rule now.** An unconfirmed value is reverted only once **both** hold:

- the confirmation window has elapsed (D-007's adaptive value), and
- at least **two** advertisements have arrived since the write landed.

Two rather than one, because a single packet can already have been in flight
when the write was issued and says nothing about whether the device obeyed.

A ceiling still bounds the wait, so a device that has genuinely gone away does
not pin an entity optimistically forever — and in that case the entity is on its
way to `unavailable` anyway, which is the honest thing to show.

**Result.** Four consecutive toggles from the Home Assistant UI, each settling
in under half a second, none with a spurious transition. The warning logged on a
real timeout now carries both numbers, so the two failure modes read apart at a
glance: `did not advertise the written value within 1.0 s (0 advertisement(s)
heard since the write)` is a deaf host, while the same message with two or more
is a device that was asked and declined.

**Note for the spec.** §6 says a receiver "MUST revert if no confirming
advertisement arrives within its confirmation window" and leaves the window to
the implementation, so nothing there needs changing. But the window being a
duration is the obvious reading, and it is the wrong one — worth a sentence when
§6 is next revised, so the next implementer does not rediscover this.

---

## D-012 — A stale GATT cache makes a write vanish silently  [VERIFY + fix, T1.2]

**Status:** closed on hardware, 2026-09-09. Found while installing Gordon's
`homeassistant-espruino` integration alongside this one.

**Symptom.** Writes stopped taking effect, with no error anywhere. The transport
reported success, the device kept advertising, two or three advertisements
arrived after each write — and the value never changed. The receiver duly
reverted the entity and, in effect, blamed the device.

**Cause.** Every host caches a device's GATT table, and BlueZ persists that
cache across restarts of Home Assistant. **An Espruino device rebuilds its GATT
table every time code is uploaded to it**, so for this class of device the cache
going stale is routine rather than exceptional. A write resolved through a stale
cache lands on a handle that no longer means what it did, and reports success.

This is the worst failure this integration can have: nothing errors, so nothing
is retried, and the only visible effect is an entity that snaps back — which
reads as a device fault.

**The fix, in two parts.**

- Connect with `BleakClientWithServiceCache` and resolve the characteristic
  explicitly. If it is missing from the cached table, clear the cache,
  rediscover, and try once more before giving up.
- When a write *was* delivered and the device was heard from afterwards but
  never acted (the D-011 condition), drop the cached table so the next write
  rediscovers it. That is exactly what a stale cache looks like from outside,
  and clearing it is harmless in the other case — a device that genuinely
  rejected the write.

**Result.** Six consecutive real state changes, all applied, no reverts logged.
Before the fix, only the first write after a Home Assistant restart worked.

**Note for the spec.** Nothing in §4 is wrong, but this is worth a sentence in
the implementation notes: a receiver MUST NOT treat a successful GATT write as
evidence the write arrived where it was meant to. §6 already says advertising is
the only evidence of application; this is the same lesson one layer down.

**Aside.** This is also why the earlier "the host's radio is flaky" diagnosis was
only half right. The Windows adapter really does scan badly, and that did cause
several false alarms — but it was masking this, which was real.

---

## D-013 — Where the latency actually is  [VERIFY, T1.2]

**Status:** measured 2026-09-09, Home Assistant 2026.7.4 on a Raspberry Pi 3
with its built-in adapter, no proxy.

The round trip felt slow — eight to fourteen seconds from click to the device
acting — and the obvious suspect was the confirmation model. It is not. Debug
logging of the write path against entity transitions gives:

| Phase | Time |
|---|---|
| Coalescing debounce | 250 ms |
| **BLE connection, including discovery** | **5.4 – 10.4 s** |
| MTU negotiation, write, disconnect | ~2.3 s |
| Device applies, advertises, receiver parses | **~1.0 s** |

**Confirmation costs one second.** Roughly 95 % of the latency is establishing
the connection, and none of it is the protocol.

**The advertising interval is a direct lever on it**, because a central can only
begin a connection when it catches a connectable advertising event. Changing the
example device from 2000 ms to 200 ms, everything else identical:

| Advertising interval | Write path (connect + write + disconnect) | Median |
|---|---|---|
| 2000 ms | 7.7 · 12.7 · 12.7 · 8.7 s | ~10.7 s |
| 200 ms | 3.0 · 25.3 · 3.0 · 3.3 s | ~3.0 s |

A 3.5x improvement from one device-side parameter. The outliers in both rows are
a connection attempt failing and being retried, which the slower interval makes
both likelier and more expensive.

**Consequences.** The remaining ~3 s is still connection setup, so that is where
any further work belongs — not in the confirmation model, and not in the wire
format. The two directions worth pursuing are making the device easier to
connect to (advertising interval, connection parameters, staying fast for a
while after an interaction) and not reconnecting at all (holding the connection
briefly, or letting an ESPHome proxy own it while the host keeps scanning).

Note also that the MTU negotiated was 23 despite the receiver asking for 64, so
§4.4's default-MTU worst case is the live case here, not a corner case.

---

## D-014 — Device-side latency: fast advertising while interacting  [T1.1]

**Status:** implemented and measured on hardware, 2026-09-09. Follows D-013,
which established that ~95 % of the round trip is establishing the connection.

Three levers were considered on the device side. One turned out to be already
pulled, and two are now in the module.

**Connection interval — nothing to do.** Espruino already adjusts it
automatically: "when connected it's as fast as possible (7.5 ms)", relaxing only
after a minute idle. A short write burst never reaches that. Overriding it would
have been a change with no upside.

**Fast advertising while a receiver is around.** A central can only *begin* a
connection when it catches a connectable advertising event, so the idle interval
taxes every write, and again on every retry. Advertising fast all the time fixes
that and flattens the battery, so the module does it only when someone is
plainly interacting: from `NRF.on("connect")` until `fastTimeout` (default 30 s)
after `NRF.on("disconnect")`. Real use comes in bursts, so the first command
pays the idle interval and the rest do not.

**`whenConnected: true`.** The nRF52 can keep advertising during a connection,
switching to non-connectable packets for its duration — which is what floors
`fastInterval` at 100 ms, since the BLE spec does not allow non-connectable
advertising below that. Without it the device goes silent exactly when a
receiver most wants to hear it: during and just after the write it is sending.

**Measured**, same device, same receiver, six toggles each, `idle 2000 ms`:

| Configuration | Median | Min | Failures |
|---|---|---|---|
| Baseline: no fast advertising, no `whenConnected` | 10.7 s | 8.7 s | — |
| Fast advertising, `whenConnected: false` | 3.6 s | 3.2 s | 1/6 |
| Fast advertising, `whenConnected: true` | **1.7 s** | 1.7 s | 1/6 |

Steady state is **1.7 s**, from 8.7–13.8 s. The first command of a burst still
pays the idle interval (5–7 s), which is the deliberate trade for battery.

`whenConnected` halves the round trip on its own, and the failure rate is
identical with and without it — so it is not implicated in the occasional write
that does not take, which remains the cache-or-rejection question of D-012 and
self-heals.

---

## D-015 — A Bluetooth proxy is not part of the design target  [DECISION, T1.2]

**Status:** decided by the owner, 2026-09-09.

An ESPHome Bluetooth proxy would help the latency a great deal: it establishes
the connection while the host's own adapter keeps scanning, which removes the
deafness that dominates every measurement here. It is also Home Assistant's
recommended topology.

It is nevertheless **excluded from the design target**. Nothing tells us a given
user runs one, and nothing tells us their device is in range of it if they do.
A protocol whose usability depends on optional extra hardware is a protocol that
will disappoint most of the people who try it.

**So the reference environment is the worst realistic one:** a host with a
single Bluetooth adapter, which cannot scan while it is connected. Every
latency figure in these notes is measured there, and every optimisation is
judged there.

This is what makes `whenConnected` (D-014) load-bearing rather than a nicety,
and it is why the confirmation model counts advertisements rather than seconds
(D-011): on a single-adapter host, the receiver is deaf precisely because it
wrote.

> **Corrected by D-047.** "Cannot scan while it is connected" was a Windows/WinRT
> observation generalised into a property of single-adapter hosts. BlueZ on a
> Raspberry Pi keeps scanning throughout a connection. The worst realistic
> environment is still the right design target, and `whenConnected` and the
> evidence-counting confirmation are still worth having — for WinRT, for
> devices out of range or asleep — but not for the reason given here.

---

## D-016 — Receiver-side latency work  [T1.2]

**Status:** implemented and measured, 2026-09-09. Completes the latency work of
D-013 and D-014 on the side this project controls.

**Leading-edge coalescing.** The write queue used a trailing debounce: every
change waited 250 ms before going out, so that a burst produced one write. But a
single click — the overwhelmingly common case — paid that quarter second to
save a connection in the rare case. The queue now fires immediately and
coalesces *behind* the write in flight instead of in front of it. A burst still
produces two writes rather than a dozen, because the connection takes seconds
and everything queued during it merges into one follow-up.

**Redundant writes are not sent at all.** A payload identical to the one just
written, or one whose every value the device already advertises, achieves
nothing and costs a multi-second connection. Both are now skipped. This matters
more than it sounds: re-asserting state on a schedule is ordinary automation
practice. A payload carrying a write-only object is never skipped — a trigger
has no advertised value, and firing it again is the whole point.

**The MTU is only asked about when it matters.** Every write used to read
`mtu_size`, which each backend answers differently and some warn about. Now only
payloads above the 20 bytes a default MTU carries ask.

**Measured**, eight toggles, same device and receiver as D-014:

| | Median | Min | Max | Failures |
|---|---|---|---|---|
| Baseline (D-013) | 10.7 s | 8.7 s | 13.8 s | — |
| Device-side work (D-014) | 1.7 s | 1.7 s | 7.5 s | 1 in 6 |
| ...plus receiver-side (this) | **1.7 s** | **1.2 s** | 7.1 s | **0 in 8** |

The median does not move, and should not have: the round trip is connection-
bound, and none of this makes a connection faster. What it does is take a fixed
250 ms off every command, remove connections that never needed to happen, and —
on this run — clear the intermittent failure. Eight for eight is not proof that
the failure of D-012 is gone, but it is the first clean run.

**Where the remaining time is.** Roughly 1.2 s of steady-state round trip, of
which the connection is still the large majority. Further gains have to come
from establishing connections faster, which on a single-adapter host is largely
out of our hands.

---

## D-017 — How much data a write can actually carry  [VERIFY, T2.1]

**Status:** measured 2026-09-09 against a Puck.js, from a Windows host
(negotiated MTU 53). Prompted by the question of whether a Home Assistant sensor
value can be pushed to a screen on an Espruino device.

**The MTU is a hard ceiling, not a performance hint.** §4.4 says receivers
SHOULD negotiate at least 64 and devices SHOULD support long writes. What
actually happens is that a payload larger than `MTU - 3` is **refused outright**
— `BleakGATTProtocolError`, no attempt at a prepared write:

| Write payload | Text characters | Result |
|---|---|---|
| 6 – 50 bytes | 4 – 48 | arrived intact |
| 52 bytes and up | 50 and up | refused by the stack |

50 is exactly `53 - 3`. The device's characteristic was declared with room for
128 bytes, so the limit is the transport, not the device.

**So: budget a write-all payload against the MTU, and do not rely on long
writes.** A text object costs two bytes of overhead (`0x53`, length) plus its
characters, and shares the payload with every other writable object, since a
write always carries all of them (§4.2).

**What that means in practice.** At the 23-byte MTU that BLE guarantees, a whole
write-all payload is 20 bytes — around **18 characters** of text once the object
header is paid, less if the device has other writable objects. At a negotiated
53, it is 48. Enough for `21.4 °C` or `Salon 21.4C 62%` in either case; not
enough for a paragraph.

**An unresolved caveat.** The Home Assistant side reported an MTU of 23, but
that is bleak's placeholder until `_acquire_mtu()` is called on the BlueZ
backend, so the real negotiated value there is **unknown and may be higher**.
The receiver now asks properly before warning. Establishing the true figure on
that path needs the `text` platform, which is T2.1.

**And the reliability point, which matters more than the size.** A text object
is write-only, so §6's confirmation model does not apply: the device never
advertises what it was told, and nothing reports that a write landed. Combined
with D-012 — a write can be reported as successful and do nothing — pushing a
display value is currently **fire-and-forget with no way to detect a loss**.
For a value refreshed on a timer that is tolerable, since the next write
corrects it. For a one-shot command it is not, and §3 should probably say so.

---

## D-019 — `interval` is the advertising interval; each entry reads on its own  [T1.1]

**Status:** decided by the owner and implemented, 2026-09-09. Supersedes a first
attempt that split the option the wrong way.

**The model.**

- **`interval` is the BTHome advertising interval**, as BTHome and the upstream
  Espruino module mean it: how often the radio transmits. It is therefore the
  ceiling on how fresh a receiver's view can be — nothing can be perceived to
  change faster than the device transmits.
- **Each entry may carry its own `interval`**: how long its value may be reused
  before `get()` is called again. Omitted, it **inherits the advertising
  interval**, which is the fastest a change could be perceived anyway.

An entry's interval can only make a value appear *less* often than the
advertising interval, never more. The packet still goes out every advertising
interval carrying the cached reading; what is skipped is the call to `get()`.

**This is where the device's CPU budget is allocated, and only the person
writing the sketch can decide it.** Reading a relay's GPIO is free; reading a
CO2 sensor can take tens of seconds. Nothing in the module should assume either,
which is why inheritance is the default rather than "read every time".

Inheriting rather than always reading matters for one case in particular: the
packet is rebuilt not only on the advertising timer but also immediately after a
write, so that the confirmation goes out at once (§6.2). With "read every time",
every write would drag every sensor into a fresh reading — including the slow
one. `interval: 0` asks for exactly that behaviour where it is wanted, which is
a value that must be fresh in the confirmation and is cheap enough to read
there.

**The first attempt was wrong.** It kept `interval` as the sensor refresh and
added `advertisingInterval` for the radio — inverting which one is the familiar
name, and still forcing every sensor onto one schedule. The right split is
per-entry, and `interval` should mean what it means everywhere else in BTHome.
`advertisingInterval` is gone.

**Writable entries ignore their read interval** and are always read fresh.
Otherwise a write could be confirmed with a value read before it, which from the
outside looks exactly like the device refusing the write.

**Why `interval` is the knob worth tuning.** It sets three things at once: how
fresh the receiver's view is, how long the first command of a burst waits (a
central can only begin a connection when it catches an advertising event), and
what the device spends its battery on while nothing is happening. Measured on
the reference setup:

| `interval` | First command of a burst | Steady state |
|---|---|---|
| 2000 ms | 5 – 9 s | 1.7 s |
| 500 ms | 4.2 s | 1.7 s |

The steady state does not move: once a receiver is around the device is in fast
mode (D-014) and this no longer applies. What changes is the cold-start cost.

A value outside the 20–10000 ms the radio accepts is **refused at setup** rather
than silently clamped by the firmware. `setAdvertisingInterval()` changes it at
runtime — driven by `tools/set_adv_interval.py` — because choosing the number
means trying it against a real receiver, and reflashing to try a number is a
poor way to find out.

---

## D-020 — Suppressing a repeated write must not outlive the burst  [T1.2]

**Status:** found and fixed on hardware, 2026-09-09, within an hour of being
introduced.

D-016 added two suppressions for writes that would achieve nothing. One
compares the payload against what the device currently advertises — sound,
because advertising is the source of truth (§6). The other compared it against
the payload last sent, to drop the trailing write of a burst that ends where it
started.

**The second one was kept as instance state, and that was wrong.** It records
what was *sent*, not what the device *did*, and a write can be delivered and do
nothing (D-012). So after an unconfirmed write the receiver refused to send that
value ever again: the entity reverted, the user asked once more, and the request
was discarded as redundant. A transient failure became a permanent one.

Observed as five consecutive toggles failing with nothing in the log but
`skipping 1e01, which would change nothing` — the receiver quietly declining to
do the only thing that could have recovered.

The memory is now local to one flush loop, which is the only scope where it was
ever meaningful. Six toggles after the fix: median 2.2 s, min 1.3 s, no
failures.

**The lesson worth keeping.** An optimisation that skips work has to be founded
on evidence about the device, not on the receiver's memory of its own
intentions. The advertised-state check passes that test; the last-payload check
only does within a window where nothing can have changed underneath it.

---

## D-021 — The advertising interval hurts the cold start faster than linearly  [VERIFY]

**Status:** measured 2026-09-09 on the reference setup, at the owner's request
to see 5 s for himself.

| `interval` | First command after idle | Warm |
|---|---|---|
| 500 ms | 4.2 s | 1.7 s |
| 2000 ms | 5 – 9 s | 1.7 s |
| **5000 ms** | **8.1 s, 36.9 s, and one outright failure** | 1.2 – 4.6 s |

Two and a half times the interval does not cost two and a half times the wait.
A central can only begin a connection when it catches an advertising event, so a
missed or failed attempt costs a whole further interval plus the connector's own
backoff — and at 5 s those compound into tens of seconds, or into giving up.

The warm case is untouched, as ever: once a receiver is around the device is in
fast mode (D-014) and this value no longer applies.

**So the interval is not a smooth dial.** Somewhere between 2 s and 5 s the
cold-start cost stops being an annoyance and becomes a failure mode. A device
that wants a long idle interval for battery reasons needs something else to
carry the first command — the `fastTimeout` window covering the likely next
interaction, a button that wakes it into fast advertising, or an accepted
"press twice" behaviour.

---

## D-022 — A device can silently lose its program  [INCIDENT]

**Status:** cause established 2026-09-09; fixed by D-023.

Mid-session the Puck stopped advertising BTHome entirely, while still answering
its console. `bw`, `BTHomeWritable` and `setup` were all undefined — no program
was running — and `Storage` held a `.bootcde` of **3511 bytes containing only
the example source**, without the module it depends on. On boot that code runs,
throws on an undefined `BTHomeWritable`, and leaves the device with nothing.

Recovered by erasing `.bootcde` and `.varimg` and re-uploading with `save()`.

**Cause: a half-finished install of the right shape.** The owner had written
`.bootcde` by hand, which is exactly where application code belongs. What was
missing is the other half of the convention: `require("X")` resolves from
Storage under the bare name `X`, so the modules have to be there too, and they
were not. The application booted, threw on an undefined `BTHomeWritable`, and
left nothing running.

The uploader in use at the time could not have produced that layout, and its
`save()`/`.varimg` approach is what made the convention easy to get half-right:
it inlined the module into one stream rather than installing it, so there was no
step whose absence was visible. D-023 replaces it.

**Worth knowing regardless of cause.** A device whose boot code references
something its boot code does not define is bricked in a way that looks exactly
like a flat battery: still connectable, advertising nothing. Anyone debugging a
silent device should check `require("Storage").list()` early.

---

## D-023 — Install the way Espruino installs: modules in Storage, app in `.bootcde`

**Status:** adopted 2026-09-09, verified on hardware.

Until now the uploader inlined every `require`d module into one stream and
called `save()`, which writes a `.varimg` memory image. That works, and it is
the wrong shape for a device meant to be left running.

The convention Espruino actually implements, confirmed in `jswrap_modules.c`
("Has it been manually saved to Flash Storage?"), is that `require("X")` looks
in Storage for a file named exactly `X` — no `.js`. The suffix is appended only
on the network path, never on the Storage path. So:

```
Storage "BTHome"           the upstream module, by its bare name
Storage "BTHomeWritable"   this project's module, likewise
Storage ".bootcde"         the application, run at boot
```

`tools/espruino_deploy.py` writes that layout; `tools/espruino_upload.py` keeps
its place for iterating, where pushing everything into RAM is the point.

**Why it is better, not merely idiomatic.** The modules live in flash instead of
RAM, on a board with 64 kB of it. The application keeps its ordinary `require()`
calls, so the file that runs on the device is the file in the repository rather
than a generated bundle. And boot no longer depends on a memory image, which is
the fragile part: a `.varimg` is restored *instead of* running `.bootcde`, so
one left behind silently masks every subsequent install — the deployer erases it
for that reason.

Verified end to end: deploy, then `E.reboot()`, then the device advertises
`4000060164054d29001e00ff08` on its own. That is the check D-022 needed.

### Three Windows-side findings, none of them about BTHome

Worth writing down because each cost real time and each looks like a device
fault:

1. **`async with await connect(...)` connects twice.** `BleakClient.__aenter__`
   calls `connect()` itself, so an already-connected client gets connected
   again, and on WinRT the second call hangs — uncancellably, so even
   `asyncio.wait_for` will not break it. Self-inflicted, and it presented as
   "the device is unreachable".
2. **Forcing uncached service discovery hangs on this host.** The integration
   must keep doing it (D-012), because the layout it addresses changes. Tools
   that only speak Nordic UART must not: that service is fixed, so the cache
   cannot be wrong, and asking anyway wedges the adapter.
3. **A connection attempt is a race against the advertising interval**, and one
   attempt is not a fair test. At 5 s the host catches roughly one packet per
   30 s and `BleakError: Unreachable` usually means "missed the window", not
   "no device". Retrying is the honest reading — and it is the same cold-start
   cliff D-021 describes, met from the tooling side.

---

## D-024 — At 5 s, the interval costs refresh rate, not interaction latency

**Status:** measured 2026-09-09, through Home Assistant, on the flash install.

The advertising interval was raised to 5000 ms — deliberately slow — to see what
it breaks. Measured end to end, from a Home Assistant service call to the
illuminance sensor reporting the LED's effect:

```
TURN ON    t+0.7s  lux 109.4      TURN OFF   t+0.7s  lux 592.7
           t+1.7s  lux 585.0                 t+1.7s  lux 106.6
           t+6.5s  lux 591.3                 t+5.6s  lux 107.2
           t+11.4s lux 588.5                 t+11.4s lux 103.1
```

**The action and its confirmation land in 1.7 s at a 5 s interval**, and the
readings that follow arrive about every 4.8–5 s. Those two numbers measure
different things, and the distinction is the whole point:

- 1.7 s is the *warm* path. The device is in fast advertising during and after
  the connection (D-014), so the idle interval does not apply to it at all.
- ~5 s is the idle refresh rate — how often a value the user did not ask about
  gets updated. This is what the interval actually buys battery with.

So the interval is not a latency dial for anything a user clicks. It is a
latency dial for the *first* interaction after a quiet period (D-021, where the
cliff lives) and a refresh-rate dial for everything else. A device can afford a
long idle interval far more comfortably than the naive reading suggests —
provided something covers the cold start.

A caution about measuring this: an earlier run interleaved commands faster than
the confirmation arrived, and read the previous command's confirmation as the
current one's — a 590 lux "response" to turning the LED *off*. At a slow
interval, a measurement loop has to wait out the confirmation or it will report
the loop inverted.

---

## D-025 — Changing the UUIDs is invisible to discovery

**Status:** measured 2026-09-10, migrating the reference device and its Home
Assistant install to the D-001 revision.

The change worried me more than it deserved. Because **the service UUID is never
advertised** (§4.1), nothing a receiver uses to *find* a device depends on it:
discovery keys on the BTHome service data `0xFCD2`, the config flow's device
list is built from that, and the entity layout keys on positions. The UUID only
matters after a connection is already open.

So the migration is: deploy the device, put the new integration in place,
restart, re-add. Verified end to end afterwards — 102 -> 583 lux on, 591 -> 110
lux off, through Home Assistant, with the device merge (`bthome` and
`bthome_writable` on one device) intact.

The one hazard is the one already known: a receiver holding a cached GATT
database would keep writing to a characteristic that no longer exists. Nothing
new was needed for it — D-012's explicit characteristic resolution and
cache-clear-on-unconfirmed is exactly this case.

### Removing stale entities is not a registry operation

Five sensors from an earlier firmware layout (temperature, humidity, pressure
and two extra batteries) survived on the same MAC. Deleting them from the entity
registry looked like it worked and it did not: Home Assistant's `bthome`
integration restores its known sensor set from its config entry at startup, so
they were all back after the next restart.

What actually removes them is deleting the config entry and letting discovery
re-create it. Worth knowing before reaching for the registry, and worth knowing
that a device's entity list is owned by whichever integration created it — here
the stock `bthome` integration owns every sensor, and this project's owns only
the switch. That division is deliberate: we depend on `bthome-ble` for parsing
rather than duplicating it.

---

## D-026 — T1.3: AES-CCM on the nRF52 is a go, and needs no JavaScript AES

**Status:** measured 2026-09-10 on Puck.js 2v27 (nRF52832, 64 kB RAM), against
the shared test vectors. Reproducible with `python -m tools.ccm_bench`.

The task asked for ms/frame and a go/no-go on implementing CCM in JavaScript.
The premise turned out to be wrong in a useful way: **no AES has to be written
in JavaScript at all.**

Puck.js has no `AES.ccmEncrypt` — the firmware guards CCM behind `USE_AES_CCM`
and this build does not set it — but it does have native AES, and CCM is made
entirely of parts it provides:

- the tag is a **CBC-MAC**: CBC with a zero IV over `B0 || padded plaintext`,
  taking the last ciphertext block;
- the keystream is `E(A0) || E(A1) || …`, and since **ECB encrypts each block
  independently**, one ECB call over the concatenated counter blocks yields all
  of it at once, whatever the payload length.

So a frame costs **two native calls plus some framing**. All four advertising
vectors are reproduced byte-for-byte on the device, ciphertext and MIC.

```
CCM frame     31.8 ms      (superseded: see D-028, now 75 ms)
of which AES   4.5 ms
```

> These numbers are from the first implementation, which asked the cipher for
> the whole frame in two calls. That turned out to fail under memory pressure
> (D-028); the version that works costs 75 ms.

**Go.** And by a wider margin than the raw number suggests, because the cost is
per *packet rebuild*, not per advertisement: `refreshAdvertising` runs on
`interval`, and the radio then repeats that payload for free. At a 1 s interval
that is about 3 % of one core, on a device whose only other job is reading a
sensor.

### The interesting part is that AES is 14 % of it

Profiling the rest, per call:

```
8-byte XOR loop        5.62 ms     <- the single largest item
counter-block loop     3.40 ms
ECB + wrap             3.20 ms
CBC + wrap             2.53 ms
Uint8Array.set(13)     0.88 ms
```

**Touching a typed array element from JavaScript costs about 0.7 ms** on this
board. Eight of them outweigh the whole of AES. An attempt to optimise by
hoisting the buffers out of the function and patching them in place made it
marginally *worse* (28.4 ms), because `fill`, `subarray` and `set` are the same
kind of interpreted work.

The lever, if this ever needs to be faster, is removing per-byte JavaScript
loops — not touching the crypto. Which is also the shape of the upstream defect
below: a working CTR would delete the largest loop outright.

---

## D-027 — Espruino's AES CTR mode ignores its `iv`  [UPSTREAM DEFECT]

**Status:** found 2026-09-10 on Puck.js 2v27 while implementing D-026.

`AES.encrypt(data, key, {iv: …, mode: "CTR"})` returns the same bytes for any
`iv`. Two IVs sharing no byte produce identical output, and that output is
exactly `E(0…0)` — the counter block is always zero.

```
iv 000102…0e0f  ->  1838858c73da85d4885458a8e5dbda4f
iv ffeeddcc…00  ->  1838858c73da85d4885458a8e5dbda4f
E(zero block)   =   1838858c73da85d4885458a8e5dbda4f
```

CBC and ECB honour their parameters and match a reference implementation
exactly; `OFB` returns `undefined` rather than a result.

**This is worth reporting for its own sake, not only for ours.** Counter mode
with a fixed counter block reuses one keystream for every message under a key,
so two ciphertexts XOR to the two plaintexts XORed. Anyone reaching for CTR on
Espruino — the natural choice for a stream cipher over a nonce — gets something
that looks right and offers no confidentiality across messages. Written up for
espruino#8013 in `for-gordon.md`.

For this project it is only an inconvenience: the ECB route above is unaffected,
and costs one extra XOR loop that a working CTR would have absorbed.

---

## D-028 — `AES.encrypt` fails on large inputs long before memory runs out

**Status:** measured 2026-09-10 on Puck.js 2v27, while making AESCCM.js pass the
vectors on hardware.

`AES.encrypt` allocates its result as one contiguous run of the variable heap.
When no run that long is free it prints `ERROR: Not enough memory for result`
and **returns `undefined`** — which the caller then hands to
`new Uint8Array(...)`, producing `Unsupported first argument of type undefined`
several frames away from the cause.

The threshold is not a size limit. It moves with how full the heap is:

```
                        free blocks   16   32   48   64   128
sketch running                 1494    ok   ok   ok  FAIL  FAIL
fresh interpreter              2567    ok   ok   ok    ok    ok
```

and with a console session's own variables in the way, even 32 bytes failed.
`process.memory().free` is no guide, because it counts free blocks rather than
consecutive ones: a REPL `new Uint8Array(256)` succeeded in the same session
where a 48-byte AES call did not.

**What this changes.** AESCCM.js asks for at most 32 bytes per call and builds
them in a buffer allocated once, at module load, while the heap is still clean.
CBC chains across calls through its IV, so splitting the MAC costs only the
extra call. With that, all 16 vectors pass on-device including the 30-byte one,
which had failed.

The cost is real: **75 ms per frame against 38 ms** for the version that did it
in two big calls. Not, as I first assumed, from replacing `fill` with a loop —
restoring the native `fill` changed nothing measurable. It is the extra
JavaScript around the cipher: more function calls, more `subarray`, more
per-block bookkeeping. On this interpreter that is what costs, and it is the
same lesson as D-026 from the other side.

At a 1 s advertising interval, 75 ms is about 7.5 % of one core. Still a go.

**Worth reporting upstream.** An allocation failure that returns `undefined`
rather than throwing turns a resource problem into a type error somewhere else,
and the message names memory when memory is not what ran out.

---

## D-029 — A device can silence itself inside `setup()`  [INCIDENT]

**Status:** caused, understood and guarded 2026-09-11. Recovery needs the
button.

Deploying the encrypted example left the Puck advertising nothing at all. The
cause is a two-step failure, and the second step is the one that matters:

1. `NRF.setAdvertising` refused the encrypted payload with
   `ERR 0xc (DATA_SIZE)`. The module's capacity check had passed, because it
   checks the plaintext against §2.3's arithmetic and the radio's real limit is
   lower than that arithmetic says (D-030).
2. **The radio stops advertising to reconfigure**, so the throw left it stopped.
   `setup()` aborted, `.bootcde` reproduced the failure on every boot, and a
   device that does not advertise cannot be connected to — so it cannot be
   fixed over the air at all.

That is D-022's silhouette again, from a different direction: a device that is
alive, powered and completely unreachable. Only now the cause is ours.

**The guard.** `refreshAdvertising` catches a rejected payload, falls back to
the smallest valid BTHome packet — device-info and packet id, three bytes, which
any radio will take — and only then throws, naming the size the radio refused.
The device stays findable and connectable, so the next deployment fixes it.

**The lesson is narrow and worth stating plainly:** on this platform, code that
configures the radio must not fail after stopping it. Validating harder is not
enough, because the limit that matters is the radio's and it was not the one in
the specification.

Recovery on a Puck.js is physical: hold the button through boot until all three
LEDs light, then release — a self-test runs, the saved code is not loaded and
not erased, and the device is connectable again.

---

## D-030 — §2.3's budget is optimistic: this radio takes less  [SPEC ISSUE — for the owner]

**Status:** measured 2026-09-14 on Puck.js 2v27 with `tools/adv_budget.py`.
**Not acted on in the specification**, per rule 2: §2.3 is co-designed and this
needs Gordon.

```
advertising options                     max service data
module defaults                                       17
without whenConnected                                 17
without discoverable                                  17
showName:false                                        20
```

So the answer is **17, not 24**, and `showName:false` buys three of the missing
seven. Neither `whenConnected` nor `discoverable` costs anything, which rules
out the trade D-014 would have made painful. Where the remaining four go is not
established; the radio simply refuses.

Plain, this project's example spends 13 bytes and now has four to spare rather
than eleven. Encrypted it needs 21, which is why it was refused: with
`showName:false` an encrypted device has **11 bytes for objects**, and the
example had to drop its battery reading to fit in 10.

The module gained two options rather than guessing: `showName`, and
`maxServiceData` for a sketch to declare what its radio really takes. The
default stays at §2.3's 24, so nothing changes for anyone who has not measured.

§2.3 works the budget out as `31 - 3 (Flags AD) - 4 (service data header) = 24`
bytes of BTHome service data. Asked directly, with the options this module uses
(`connectable`, `discoverable`, `whenConnected`), the radio accepts 13 bytes and
refuses 20:

```
NRF.setAdvertising({0xFCD2: new Uint8Array(n)}, {interval, connectable,
                    discoverable, whenConnected})
  n = 13  ok
  n = 20  ERR 0xc  (DATA_SIZE)
  n = 24  ERR 0x9  (INVALID_LENGTH)
```

The exact ceiling between 14 and 19 is not yet known — the device silenced
itself (D-029) before the bisection ran, and it needs measuring again with the
several option combinations, since `whenConnected` is the likely culprit: it
makes the stack keep a second form of the payload.

**Why it matters more for encryption.** Plain, this project's example spends 13
bytes and fits with nothing to spare. Encrypted, the counter and MIC add 8, so
the same device asks for 21 — over the line. That is not an implementation
detail to work around: it means **§2.3's stated capacity does not hold on the
reference platform**, and an encrypted device has far less room than the
specification promises.

Options for the owner, none of them mine to pick:

1. State the real budget in §2.3 and reduce it for encrypted devices
   accordingly, which is honest but platform-specific.
2. Keep §2.3's arithmetic as the protocol's limit and require implementations to
   enforce whatever their radio actually accepts, which is what the module now
   does defensively.
3. Drop `whenConnected` for encrypted devices if that is what buys the bytes —
   trading D-014's latency work against capacity.

Until this is settled, an encrypted device on Espruino must keep its object
list short, and a receiver cannot assume 23 bytes are available.

---

## D-031 — Deployments were silently corrupt, and nothing checked

**Status:** found and fixed 2026-09-14, recovering from D-029.

After the button recovery the Puck still would not advertise, and the reason was
not the one being chased. `bw.setup()` threw `Got [ERASED] expected ID` — an
Espruino *parser* error. The module in Storage had a hole in it: a chunk of the
file that was never written, still erased flash.

The console has no flow control, `espruino_deploy.py` sends a file as a few
hundred `Storage.write()` statements back to back, and a dropped statement
leaves exactly that. **Nothing verified what arrived.**

What makes it nasty is Espruino's laziness: a function's body is parsed when it
first runs, not when the module loads. So a damaged module `require`s cleanly,
reports `typeof` as an object, and fails later from whichever function happened
to span the gap — arbitrarily far from the deployment that caused it. Both
D-022 and D-029 wore that same face, and this was hiding behind them.

**The fix is the obvious one, which should have been there from the start.**
After writing each file the deployer asks the device for `E.CRC32` of what it
stored and compares it with the host's, rewriting up to three times and failing
loudly rather than leaving a device to break later. It earned its place on the
first run: `AESCCM` came back with the wrong CRC and the rewrite fixed it.

The plain example then deployed, booted and closed its loop: 104.4 lux off,
598.3 on, 5.7x.

**Worth generalising.** Every silent-device incident in this project so far —
D-022, D-029, this one — presents identically: powered, connectable or not,
advertising nothing. The way to tell them apart is to ask the device something
and read the answer, not to infer from the radio. `require("Storage").list()`,
a CRC, `bw.plan()`: each of these would have separated these three causes in
seconds.

---

## D-032 — The bench can cut the power, so nothing has to be permanent

**Status:** in place 2026-09-14, at the owner's suggestion and on his hardware.

The Puck now sits on a switchable 3V3 rail driven by an OOTY board — a hardware
debug aid on the bench, reachable over a serial port. `tools/ooty.py` drives it:

```
python -m tools.ooty state | on | off | cycle
```

Two things follow, and together they close the worst failure mode this project
has had.

**The application no longer lives in flash.** `espruino_deploy.py` now puts the
modules in Storage, erases `.bootcde`, and sends the sketch over the console to
RAM. A sketch that throws while configuring the radio can leave a device
advertising nothing — unconnectable, therefore unfixable over the air — and from
`.bootcde` that repeats at every boot (D-029). In RAM it lasts until the next
reset. `--to-flash` is still there for a device meant to run unattended.

**And a reset is now a command.** Verified in both directions: with the sketch
running from RAM the device advertises `400014016405d328001e00ff08`; after
`ooty cycle` it comes up as a bare `Puck.js f7b9` with no service data at all.

What this buys is not convenience. Twice — D-029 and D-031 — work stopped
because a device could only be recovered by a finger on a button, which meant
waiting for someone to be in the room. Experiments that could brick the board
were, until now, things to avoid. They are now things to try: measuring what the
radio will really accept (D-030) means deliberately handing it payloads it will
refuse.

The OOTY's own protocol client is imported from its repository rather than
reimplemented here; `OOTY_PATH` points at the checkout. `VM` is not a check on
this rail — it watches the switched VBUS input, a different one.

---

## D-033 — T3.1 is done: encryption works on hardware, both directions

**Status:** verified 2026-09-14 on Puck.js 2v27, application running from RAM.

**Advertising.** The device seals its packets as BTHome v2 does, and the library
that will have to read them agrees: `bthome-ble` reports `bindkey_verified=True`
and decodes `{packet_id: 17, illuminance: 110.32, light: False}` out of
`41089f7e2ffbbedc298d8510000000368e105d`.

**Writes.** A sealed write with device-info `0xFF` in its nonce (§5.1) is
accepted and applied, and the proof is physical rather than an echo — the same
closed loop as ever, through the cipher:

```
write light on   (counter 73174)  ->  illuminance 599.64, light True
write light off  (counter 73175)  ->  illuminance 110.29, light False
replay of the first write         ->  counter_not_increasing, state unchanged
```

That last line is §5.2 doing its job: a byte-perfect replay whose MIC verifies
is still refused, because its counter does not advance. Reproduced twice.

One honest gap: the first attempt, immediately after deployment, silently
changed nothing — no error reached `onError`, and it has not recurred in the
runs since. Not explained, and not reproduced. Worth remembering if writes are
ever seen to be dropped right after an upload.

---

## D-034 — A cached module's source is an offset into flash, not a copy

**Status:** found and fixed 2026-09-14. Explains several earlier mysteries.

After the modules deployed with matching CRCs and loaded with the right exports,
the sketch still failed:

```
Uncaught SyntaxError: Got [ERASED] expected EOF
    at setup (:1:1)
```

Printing the offending function gave the answer at once. This is
`BTHomeWritable.encodeDeclaration`, straight off the device:

```
function (pos) {
t.subarray(start, Math.min(start + 16, pt
```

That body is **AESCCM's source text**. Espruino keeps a function's source as an
*offset into the flash file it was parsed from*, not as a copy, and `require()`
caches the module object in RAM. So rewriting the module files underneath a
cached module — which is exactly what a deployment does — leaves those offsets
pointing at whatever now occupies the address. The functions then read as
erased, or as a neighbour's text.

Nothing detects it: `Storage.read()` returns the right bytes, the CRC matches,
`Object.keys(module).length` is right, and the failure only appears when a
function body is finally parsed, blamed on the line that called it.

**The fix is one statement**: `Modules.removeAllCached()` after writing the
modules and before running the sketch.

### What this retrospectively explains

- **The deployment that "corrupted" AESCCM.** D-031's CRC check is still doing
  real work — it catches genuine dropped writes — but some of the confusion
  attributed to dropped statements was this instead.
- **D-033's one unexplained failure**, where the first write after a deployment
  silently did nothing. A stale cached module is a very good candidate: the
  write path would have been parsed out of moved flash.
- **Why a power cycle always seemed to fix things.** It clears the cache, which
  is the actual repair.

The general lesson matches D-031's: on this platform, a device that answers
every question correctly can still be broken, because the thing that is wrong is
only read later. Ask it to *run* something, not just to describe itself.

---

## D-035 — The screen works, and the write ceiling is not always the MTU

**Status:** measured 2026-09-14 on a nice!nano (2v29.105) with an SSD1306.

The use case the project was started for now runs: a Home Assistant sensor value
on a BLE screen, the device polling nothing and configured by nobody.

```
python -m tools.push_text --address CD:F5:77:3A:B2:16 \
    --entity sensor.bureau_mobilesensf7b9_illuminance
-> writes 5314496c6c756d696e616e6365203130332e30336c78
-> device is showing: "Illuminance 103.03lx"
```

The device advertises `40 0010 02 220b 5300 ff04` — die temperature, then the
text object at **length zero**, then a bitmask pointing at it. That is §3's
write-only placeholder on real hardware: the screen's contents never leave the
device, and there is no confirmation to be had. `push_text.py` reads the sketch's
own variable back instead, which is a debugging aid and not a protocol feature —
worth remembering when reading its output as if it were proof.

**D-017 needs qualifying.** It concluded the ceiling is MTU−3, from 48
characters at MTU 53 on a Puck.js. On this board `tools/text_limits.py` gets
**126 characters** through, and stops there because 128 is the module's
`maxWriteLength` default — `0x53`, a length byte, and 126 bytes of text. So the
MTU binds on some stacks and the device's own RAM budget on others, and a
receiver cannot assume either. Both are worth probing before deciding what a
device can be sent.

### Two things this board cannot do

- **No crypto at all.** `AES` is undefined and `process.env.MODULES` lists only
  `timer,Flash,Storage,heatshrink,neopixel`, so AESCCM has nothing to build on
  and an encrypted sketch cannot run here. Encryption is a per-firmware
  capability, not a per-project one.
- **No `E.getBattery()`** — that is a Puck.js function. The example reports the
  nRF52 die temperature instead.

---

## D-036 — The text platform, using what Home Assistant already has

**Status:** implemented and verified on hardware 2026-09-14. First half of T2.1.

Home Assistant already has the entity for this — `text`, with its
`text.set_value` service — so nothing was invented. A writable BTHome text
object becomes a `text` entity, and setting it sends one write of §4.2.

Verified end to end on the nice!nano with its SSD1306:

```
text.set_value "Salut JP depuis HA"   -> service returns in 0.34s
the entity reads back "Salut JP depuis HA"
the device's own variable reads "Salut JP depuis HA"
```

### The state is what was sent, and says so

§3 forbids applying the confirm/revert model to a write-only object, and this is
the first platform where that bites. Three consequences, each deliberate:

- **The entity's value is read out of the base class's optimistic value**, not
  kept in a field of its own. The first version did keep a separate copy, and a
  test caught what that costs: a write that never reached the device left the
  entity still displaying the text, because `_revert()` clears the optimistic
  value and knew nothing about the copy. One source of truth, and a failed write
  takes the text down with it.
- **`_write_finished` no longer opens a confirmation window for a write-only
  object.** It would have expired every time — the device advertises a
  zero-length placeholder for ever — and the entity would have dropped back a
  second after each write.
- **The state is unknown until something is sent, including after a restart.**
  No `RestoreEntity`: restoring a remembered value would assert something Home
  Assistant cannot check, and this entity's whole character is that it cannot
  check.

### What is not enforced, and why

`native_max` is 255, which is the BTHome length byte's limit rather than the
link's. The real ceiling is the smaller of the negotiated MTU minus framing and
the device's own `maxWriteLength` — 48 characters on one board, 126 on another
(D-017, D-035). Neither is knowable from the platform, so an over-long write
fails and is reported rather than being prevented by a guess.

---

## D-037 — T2.1: the object↔platform table, and the list it replaces

**Status:** written and implemented 2026-09-14. `spec/PLATFORMS.md`.

The mapping is now a document rather than four ids in a dict, and it is
**derived from `bthome-ble` at runtime** — `protocol.describe()` classifies an
object from upstream's own table, so this project never keeps a copy of BTHome's
object list to go stale. Of 95 objects: 59 numeric, 28 binary, 3 event, 1
string, 1 raw, 3 metadata.

### The switch platform was wrong, and in an interesting way

It exposed four binary classes — `generic`, `power`, `light`, `lock` — on the
reasoning that a `motion` switch is nonsense. It is, but the conclusion did not
follow. **A device does not declare an object writable by accident**: the bit
costs it a byte of advertising and a GATT service. A device advertising a
writable `garage_door` has a garage door, and refusing it made that device
unusable in the name of protecting its owner from it.

All 28 binary classes are now offered, named after the BTHome class. A device
that declares something strange presents as something strange, which is the
truthful outcome rather than a curated one.

### Numbers get their bounds from the encoding, and say so

Range, step and unit come from the object's width, signedness and factor: a
2-byte unsigned object with factor 0.01 offers 0 … 655.35 in hundredths.

These are the *encoding's* limits, not the device's. BTHome gives a device no
way to say its dimmer stops at 100, so the slider reaches 655.35 and the device
is entitled to reject the write. Not a defect to paper over with a guess —
documented instead, in `PLATFORMS.md` and in the platform's own docstring.

### Left open rather than invented: light + brightness

The task asks for a `light` with a brightness slider. **BTHome has no way to
express which level belongs to which light** — no grouping, no parent id. The
options (adjacency as a convention, a new object id, or leave them apart) all
have costs, and choosing is a protocol decision, not an implementation one
(rule 2). Written up in `PLATFORMS.md` for the owner and Gordon. Until then a
writable light is a switch and a writable level is a number, unpaired.

### A harness bug the new tests exposed

`fast_confirmation`, which shrinks the confirmation window, was an autouse
fixture declared in `test_switch.py` — so it applied only there. The number
tests ran against the production ceiling: two minutes for the suite, and a
revert test that timed out instead of reverting. Moved to `conftest.py`.

Worth remembering generally: an autouse fixture in a test module is not a
property of the suite, and the failure looks like the code being slow rather
than the harness being scoped wrongly.

---

## D-038 — T2.1 complete: the button platform, and a hole in §4.3

**Status:** implemented 2026-09-14. T2.1's four platforms are `switch`,
`number`, `text`, `button`.

A writable event object becomes **one button per value of its vocabulary**, read
from `bthome-ble`: seven for a button object, two for a dimmer. The same
reasoning as the switch platform's widening — the vocabulary is BTHome's, and
picking a favourite from it would make the rest unreachable.

Buttons never confirm. The entity base gained an explicit `_confirms` flag for
it: write-only objects are detected from the payload, but an event object is
fixed-length and looks ordinary, so nothing in the bytes says §6 cannot apply.
Without the flag every press would have logged a revert warning a second later.

### §4.3 promises a no-op that one object does not have

§4.3 says an event object is left alone by sending its "none" value, `0x00`.
Checked against `bthome-ble`'s own vocabulary:

```
0x3A button   0x00 = none
0x3C dimmer   0x00 = none
0x3B command  0x00 = off        <- a real command
```

Since a write carries *every* writable object (§4.2), a device declaring a
writable command alongside anything else cannot have that other thing written
without also sending the command something — and with the current wording that
something is `off`. Toggling a light would switch something off as a side
effect, silently, and the protocol would call the write correct.

**Not fixed here.** §4.3 is co-designed, so this is written up as
`for-gordon.md` §12 with three ways out. Meanwhile `0x3B` is not offered as a
control and `no_op_value()` refuses it rather than guessing — declining is the
conservative reading, not a decision.

This is the second time the event class has turned out to be looser than the
specification assumed; D-009 was the first. Both were found by implementing
against a real vocabulary rather than against the prose.

---

## D-039 — T2.2 on hardware: position really is the address

**Status:** verified 2026-09-14 on the Puck with three writable lights.

`espruino/examples/three-lights.js` advertises three `light` objects sharing one
object ID, and `tools/multi_instance.py` checks the claim §2.1 rests on. Both
sides count independently — a host reading a bitmask, a device that has sorted
its own objects — where every previous test had them counting the same way by
construction against a fixture.

```
declared writable: 3 objects at positions (2, 3, 4)
position 0: [0,0,0] -> [1,0,0]  (1e011e001e00)   ok, advertised [1,0,0]
position 1: [1,0,0] -> [1,1,0]  (1e011e011e00)   ok, advertised [1,1,0]
position 2: [1,1,0] -> [1,1,1]  (1e011e011e01)   ok, advertised [1,1,1]
desynchronised write (0f001e011e01)              ok, refused, unchanged
```

The last line is risk #8 on hardware: an object ID that does not match the
layout loses the whole write rather than the part the device understood.

What makes this worth running rather than only unit-testing is the shape of the
failure it looks for. Positional addressing does not fail with an error — it
switches the wrong light and reports success.

### And it found a real defect, which fixtures could not

With three lights on the air, Home Assistant showed a
`number.bureau_mobilesensf7b9_packet_id` — a slider for BTHome's packet counter.
Its unique id was `…-4`, the same position as one of the lights.

The live parsing is correct; the entity is debris from some earlier moment. But
the mechanism it proves is the point: **a declaration bit addressing the packet
id parses into a perfectly ordinary object**, and the number platform will
happily build a control from it. `PLATFORMS.md` had already written down that
the protocol's own fields are never controls; nothing enforced it.

Now one gate does, `protocol.controllable()`, which every platform passes
through — so the rule lives once rather than four times, and a fifth platform
inherits it.

The `bitmask-beyond-object-count` and `declaration-marks-itself` fixtures
covered the *malformed* cases. This was the case where the declaration is
well-formed and points somewhere it should not, which no fixture described
because no fixture was written for a device that is merely wrong rather than
broken.

---

## D-040 — T2.3: availability, measured by cutting the power

**Status:** verified 2026-09-14, with the rail under program control (D-032).

The half of T2.3 that had never been run, because until this week it needed
someone to pull a battery.

```
ooty off
  t+  1s   switch.…_light  off
  t+214s   switch.…_light  unavailable
ooty on, sketch redeployed
  t+  1s   switch.…_light  off
```

**Unavailable after 3 min 34 s**, and available again on the first advertisement
after it comes back. The delay is Home Assistant's own Bluetooth tracker, not
ours: `async_track_unavailable` decides when a device has gone quiet, and this
integration only listens. Worth knowing as a number rather than a promise —
nothing here makes a device disappear faster than that, and a user watching a
switch after unplugging something will wait a few minutes for it to grey out.

The device-merge half of T2.3 was already verified (D-025): one device card,
`bthome`'s sensors and this integration's switch on it.

### A consequence of the RAM deployment worth stating

The device came back on the rail and stayed unavailable, because there was
nothing to come back to: with the application in RAM and `.bootcde` erased
(D-032), a power cut wipes the program. That is the protection working as
intended — a sketch that breaks the radio is undone by a power cut — and it is
also why "unavailable on power-off" needed a redeployment to test its other
half.

For a device meant to run unattended, `--to-flash` puts the sketch in
`.bootcde` and a power cut becomes a reboot instead. The bench wants the
opposite, which is why it is not the default.

---

## D-041 — T3.2: the receiver half of §5, and the failure that has no symptom

**Status:** implemented and verified on the Puck 2026-09-14. Phase 3 complete.

Home Assistant now speaks §5: it reads encrypted advertising, seals its writes
with §5.1's write nonce, persists the counter §5.2 requires, and resynchronises
when it has fallen behind. All 16 test vectors reproduce through the
integration's own code.

### Encryption changes what discovery can see

For a plain device the declaration is in the advertising. For an encrypted one
**the only readable byte is the device-information byte** — everything else,
including whether the device has anything writable at all, is inside the
ciphertext. So the flow asks for the bindkey first and decides afterwards, and
the key is proved by decrypting an advertisement the device has already sent
rather than accepted on trust:

```
offered:      Puck.js f7b9 (C8:80:32:AD:F7:B9)
wrong key  -> step bindkey, error wrong_bindkey
right key  -> step confirm -> entry created
```

This also fixed a gap the plain path had hidden: `async_step_user` filtered
candidates by their declaration, so an encrypted device could be *discovered*
and never added by hand.

### The counter failure is invisible from both ends

The bench device had a persisted write counter of 73238 from earlier hardware
tests. A freshly configured Home Assistant starts at 1, so every write was
refused as a replay — and §6 gives a device no way to say so. From the user's
side: a switch that flicks on and returns to off, for ever.

That is what `note_unconfirmed()` is for. Two consecutive writes that are
delivered, followed by advertisements that do not change, and the counter jumps
forward by 100 000. Verified end to end:

```
stored counter 130 -> two unconfirmed writes -> stored counter 100133
next write accepted; the device's own counter advanced to 100135
```

Forward is the only safe direction, and it costs nothing: a device MUST accept a
jump, MUST refuse a repeat, and 32 bits is a century of writes.

### I misread my own test, twice

Worth recording because the mistake is built into the thing being tested.

The first run of four toggles "succeeded" — each command was followed 12 seconds
later by the state I had asked for. It had not succeeded: the entity was still
showing its optimistic value, because the confirmation ceiling is 60 s and I had
looked before it expired. Decrypting the advertising directly said `light:
False` throughout.

**An optimistic entity looks exactly like a working one.** Every test of this
protocol has to read the device rather than the receiver, and I have now written
that down twice (D-039 said the same about positional addressing) after failing
to apply it.

## D-042 — A bindkey outlived the firmware that needed it  [INCIDENT]

**Status:** found and guarded 2026-09-15, after the owner reported that the
Light button in Home Assistant no longer lit the LED.

Nothing was broken. Every part in isolation was healthy, which is what made it
take a diagnosis rather than a glance:

- the Puck was advertising `40 00 01 01 64 05 96 28 00 1e 00 ff 08` — packet id,
  battery, illuminance, light at 0, and `ff 08` declaring position 3 writable
- its GATT table carried `2faa0001…` / `2faa0002…` with write properties
- the integration deployed on the Home Assistant share was byte-identical to
  the repository
- writing `1e 01` directly to the characteristic was confirmed in 219 ms

The mismatch was in the config entry. It still held the bindkey from T3.2, when
the Puck ran the encrypted example; the Puck had since been reflashed with the
plain one. `_write_now` sealed every write because a key was configured, without
ever asking whether the device was still using one. The Puck read the sealed
payload as ordinary BTHome objects, failed, and rejected the whole write per
§4.2 — correctly, and in total silence.

**The asymmetry is the bug.** The opposite case was already handled: no bindkey
plus encrypted advertising is logged. A bindkey plus plaintext advertising had
no branch at all, so the only symptom available to the user was "the control
stopped working". That is the same shape as D-029, D-039 and D-041: this
protocol's failures are quiet by construction, and every one of them has to be
given a voice deliberately.

**The guard.** The coordinator now tracks `advertises_encrypted` from the
device-information byte of the last advertisement. When a key is configured and
the device is demonstrably advertising in clear, the write is refused with a
message naming both facts and the two ways out.

`None` is treated as "not yet known", not as "plain": refusing before the first
advertisement arrives would break the opening write of every session.

**Why refuse rather than downgrade.** Sending plaintext instead would have made
a stale bindkey self-healing, and would have fixed this incident with no
intervention. It is refused because an attacker able to make a keyed device
appear to advertise in clear would then be handed unsealed writes. The choice is
behind `ALLOW_PLAINTEXT_DOWNGRADE` in `const.py` — **[DECISION]** the owner may
overturn it; it is receiver policy, not part of §5.

## D-043 — The device was holding the connection, and every symptom pointed elsewhere  [INCIDENT]

**Status:** understood and cleared 2026-09-15. Cost: a Home Assistant restart, a
host reboot, two integrations disabled and re-enabled, all of them irrelevant.

Home Assistant could not write to the Puck. What it logged was:

> `Failed to connect after 9 attempt(s): No backend with an available connection
> slot ... The proxy/adapter is out of connection slots or the device is no
> longer reachable`

Both halves of that sentence were false. The adapter had three free slots of
five, and the device was advertising at RSSI -56 with `connectable: true`, heard
0 s earlier. The message is `bleak_retry_connector`'s generic blurb appended
after N failures, and it describes the receiver because that is the only side it
can see. The actual state -- **the peripheral already has a central, and an
Espruino accepts one** -- has no representation in it at all.

Chasing the receiver cost the whole evening:

- restarting Home Assistant: no change
- reloading all four Bluetooth entries: no change
- disabling the `espruino` integration (4 entries), suspected of holding the
  Nordic UART link: no change, and it was innocent
- disabling the relay automation that writes to the nice!nano continuously: no
  change
- rebooting the Home Assistant OS host: cleared two genuinely stale BlueZ
  allocations that had survived a Home Assistant restart -- and still did not
  fix the write

One power cycle of the Puck fixed it. First write afterwards: 3.1 s, then four
more at 3.0-3.4 s.

**The likely holder was this workstation.** The bench tools connect over BLE
from Windows, and Windows keeps an ACL link open well past `disconnect()`. That
also explains the one observation that should have redirected me hours earlier:
*direct writes from Windows kept working while Home Assistant never could*. I
read that as "the device is fine, so the fault is in Home Assistant". It was
evidence of the opposite -- the link was held here.

**The rule this yields.** A local BLE tool run can lock Home Assistant out of a
device indefinitely, and it presents as a receiver fault. Before blaming the
receiver, power-cycle the device. It is thirty seconds against an evening.

**What it did not turn out to be.** The coordinator does not leak connection
slots: with the relay automation running again, the nice!nano's slot is taken
and released normally, and only the `led_ble` device stays allocated -- which it
does by design. That suspicion is closed.

**What remains open.** The three ESPHome Bluetooth proxies are `loaded` as
integrations but register no scanner: every diagnostic said `1 scanner(s)
registered, 1 scanning, 1 connectable`. A working proxy would have given the
Puck a second connectable path and this incident would have been survivable
rather than total. Owner's call, outside this project.

## D-044 — T2.4 was finished without ever being written down

**Status:** audited and closed 2026-09-16. No code changed; this entry exists
because the task did not have one, and a masterplan whose record disagrees with
its repository is worse than one that is merely behind.

T2.4 asks for four things, and each is already carried by a named test rather
than by a claim:

- **Timeout and revert.** `test_an_unconfirmed_write_reverts` writes, then keeps
  the device advertising *the old value* four times. The entity goes back to
  what the device says and the log names the reason. That is §6.4 exactly: the
  device was heard from, and it did not obey.
  `test_a_write_that_never_reaches_the_device_reverts_at_once` covers the other
  half, where the write never lands, and reverts without waiting out a window
  that has nothing to wait for.
- **Warning surfacing.** The revert asserts on `caplog`, so the message is part
  of the contract rather than a courtesy. (Its promotion to the logbook belongs
  to T4.1, not here.)
- **Batching into one write-all.** `test_rapid_toggles_coalesce_into_one_write`
  spams three commands and asserts the device received exactly `["1e00"]` — one
  connection, not three. `test_a_single_click_is_not_delayed_by_the_debounce`
  guards the other direction, because a trailing debounce would have paid for
  that with the common case (D-020).
- **Stateless write-only paths.** `test_a_write_only_object_is_never_suppressed`
  — a trigger has no advertised value to compare against, and re-sending it is
  the entire point.

The confirmation window itself is covered beyond the acceptance criterion:
`test_the_confirmation_window_follows_the_advertising_interval`,
`test_a_deaf_host_waits_out_the_ceiling_instead_of_the_window` and
`test_a_heard_device_is_written_off_after_the_window_not_the_ceiling` separate
the three cases that a single fixed timeout would have conflated.

**Why it slipped.** T2.4 was implemented incrementally while chasing other
tasks, so it never had the moment of completion that produces a decision entry.
The lesson is small and worth keeping: a task that is finished in passing is a
task nobody can later prove was finished.

## D-045 — The nice!nano has AES now, and the vectors prove it on the board

**Status:** verified 2026-09-16, after the owner rebuilt the firmware.

Its build previously reported `timer,Flash,Storage,heatshrink,neopixel`. It now
reports `timer,Flash,Storage,heatshrink,crypto,neopixel` on Espruino 2v29.242,
board `NICENANO`, and `require("crypto").AES` is a function.

That list is necessary and not sufficient, so the vectors were run on the board
itself: **all 12 pass**, four advertising and eight write. Both directions, the
zero and maximum counters, the forward jump, and the two replay cases.

`tools/verify_device_ccm.py` is that check, made repeatable. It uploads
`AESCCM.js`, feeds it every vector whose MIC is meant to verify, and compares
against `test-vectors.json` — the same contract both test suites consume
(CLAUDE.md rule 6). The negative vectors are deliberately excluded: they test
that a *receiver* refuses something, which says nothing about this firmware's
arithmetic.

**Why a module list is not an answer.** Three of this project's encryption
findings were invisible from the build flags and only appeared on hardware: AES
CTR mode ignores its `iv` (D-027), `AES.encrypt` fails on large inputs long
before memory runs out (D-028), and the radio refuses payloads that §2.3's
arithmetic says should fit (D-030). A board that lists `crypto` can still be a
board that computes the wrong thing.

**Two things the reflash took with it.** `require("Storage").list()` came back
empty, so the modules and the OLED application are gone — the board advertises
as a bare `Espruino b216` with nothing but the Nordic UART. Anything depending
on it, including the illuminance relay automation in Home Assistant, is pointing
at a device that no longer runs the code. Redeploying is a `tools.espruino_deploy`
away and was deliberately not done here: the question asked was about the
firmware, and installing an application answers a different one.

## D-046 — This firmware drops the service-data UUID, and the name is not free  [INCIDENT]

> **Superseded in part, 2026-09-17.** Gordon pointed out that `2v29.242` was an
> intermediate build and that current master is fine. Verified on the same
> nice!nano reflashed to `2v29.396`: `NRF.getAdvertisingData({0x180F:[1,2,3]},
> {showName:false})` returns `2 1 6 6 22 15 24 1 2 3`, UUID present. So the UUID
> finding below was a transient bug, not a property of master, and "appears
> unreported" was wrong — it was already fixed. The raw-form workaround is not
> needed. **Re-measured on 396 (2026-09-17, D-049):** the name is still refused
> rather than shortened. Service data accepted: 5 bytes with the name
> ("Espruino b216"), 20 without -- two fewer than on `.242` in both cases, the
> two bytes of the UUID that `.396` emits again. `showName: false` stays
> necessary on this board.

**Status:** measured on the nice!nano, 2v29.242, board `NICENANO`, 2026-09-16.
Two separate findings, both from one failed deployment. The first is ours to
work around; the second is not ours at all.

### The name is part of the 31 bytes, and §2.3 never said so

Redeploying `oled-text.js` failed three times with
`the radio refused 10 bytes of service data: ERR 0x9 (INVALID_LENGTH)`. The same
application advertised the same 10 bytes on this board before it was reflashed.

Measured by bisection on the device, asking the radio to accept service data of
each length until it stopped refusing:

| `showName` | service data accepted |
| --- | --- |
| true | 7 bytes |
| false | 22 bytes |

The difference is 15 — `2 + len("Espruino b216")`, the whole name. This firmware
does **not** shorten the local name to make a packet fit; it refuses the packet.
A Puck.js gave back only 3 bytes for the same switch (D-030), so it evidently
does shorten. The reflash is what changed it here: the board previously
advertised as `WL2Home`, seven characters, and came back with the thirteen-
character default.

The arithmetic that actually holds on this board, with 31 bytes to spend:

    3  flags
    4  manufacturer data -- Espruino's company ID, always present
    4  service data header and UUID
    2 + len(name), if showName

leaving 20 bytes without a name and 5 with this one. §2.3 counts neither the
manufacturer data nor the name, which is the whole of why its budget is
optimistic (D-030) — now with the two missing terms named.

**Changed.** `oled-text.js` sets `showName: false`, and says why. The guard in
`refreshAdvertising` now drops the name in its retreat unconditionally: the
fallback packet exists to keep a device findable after a rejection, and a
fallback that can itself be refused is not a fallback. Being findable matters
more than being named.

### The bigger one: `NRF.setAdvertising` omits the 16-bit UUID

With the name gone the application ran, advertised 10 bytes, and Home Assistant
still showed nothing. The air says why. Compare the two boards:

    puck   len=16 type=0x16  d2 fc 40 00 d6 01 64 05 ef e7 00 1e 01 ff 08
    nano   len=11 type=0x16  40 00 78 02 f0 0a 53 00 ff 04

The nano's service-data structure has **no UUID**. The BTHome payload is byte-
for-byte correct and begins where `d2 fc` should be, so a receiver reads the
first two bytes as the UUID and files the device under `0x0040`. No BTHome
receiver will ever recognise it.

It is not the key form. Asked directly, every spelling produces the same
UUID-less structure, including a standard UUID that has nothing to do with this
project:

    {0xFCD2:[1,2,3]}   ->  02 01 06 04 16 01 02 03
    {"FCD2":[1,2,3]}   ->  02 01 06 04 16 01 02 03
    {64722:[1,2,3]}    ->  02 01 06 04 16 01 02 03
    {0x180F:[1,2,3]}   ->  02 01 06 04 16 01 02 03

**A workaround exists and is proven.** `NRF.setAdvertising` also takes a raw
array of AD structures, and that form emits the UUID correctly:

    NRF.setAdvertising([2,1,6, 13,0x16,0xd2,0xfc, ...payload], {showName:false})
    ->  02 01 06 0d 16 d2 fc 40 00 77 02 f0 0a 53 00 ff 04

### The cause, from Espruino's own changelog

The owner was right to send me to the changelog. The entry is in the
**unreleased** section, above `2v29`, which is exactly what a firmware calling
itself `2v29.242` is built from -- a master build 242 commits past the release:

> **BLE: switch to our own code for creating advertisement packets (shared
> across all platforms).**

and, in the same batch:

> BLE: Allow `NRF.getAdvertisingData({},{name:"foo"})` to force a name for a
> specific advertising packet

So the packet builder was rewritten, and both observations above are that
rewrite: the 16-bit service-data UUID is no longer emitted, and the local name
is no longer shortened to make a packet fit. The Puck.js, on a release build,
still has the old builder and is unaffected -- which is why two boards running
the same module disagree.

A search of the Espruino issues, discussions and forum turned up nothing about
the missing UUID, so this appears to be unreported. It is worth reporting: it is
not a BTHome problem, and any Espruino sketch advertising service data on a
master build is silently producing packets no receiver will match. The evidence
to send is the four-line probe above -- `{0x180F:[1,2,3]}` is the persuasive
one, because it has nothing to do with this project.

**[DECISION] Not taken unilaterally.** Moving the module to the raw form would
make it responsible for the flags, the name and the manufacturer data on every
board — including the ones where the object form works — to route around what
looks like a firmware regression. That trade belongs to the owner and to Gordon,
and the evidence above is what the question should be asked with.

Until then the nice!nano cannot carry BTHome on this build. The Puck is
unaffected.

## D-047 — A single-adapter host *can* scan while connected; that was WinRT

**Status:** measured 2026-09-16, after enaon challenged the claim in
espruino#8013. He was right.

The claim, repeated in seven places and posted to the discussion, was that a
host with one Bluetooth adapter cannot scan while it is connected, and that this
is where the seconds before a confirmation go. It came from the Windows host,
where the adapter did go silent around a connection and took four to eight
seconds to recover — and was then stated as a property of single-adapter hosts.

Measured on the Home Assistant Raspberry Pi (BlueZ), three runs of 15 s each.
The control is a device nobody connects to (`WL2-Time`), so it isolates the
host's scanning from anything the Puck does while connected:

| run | control, idle | control, during a write to the Puck |
|---|---|---|
| 1 | 15 adverts, widest gap 1.52 s | 12 adverts, widest gap 4.03 s |
| 2 | 12 adverts, 3.03 s | 13 adverts, 2.92 s |
| 3 | 12 adverts, 3.02 s | 12 adverts, 3.45 s |

The control keeps arriving at its usual rate; the one 4 s gap is inside the
idle spread. **The Pi scans while connected.** The Puck itself is heard *more*
during a write, which is its fast advertising after a connection (D-014).

**What survives.** The seconds are real; they are connection setup — waiting for
a connectable advertising event, connecting, the MTU exchange, the write, the
disconnect — which is what the latency figure already said ("the median is
connection-bound"). The designs the claim justified stand on other grounds:
the confirmation window still counts evidence rather than only time (WinRT
exists, and a device can be out of range or asleep), and `whenConnected` still
keeps a device audible to anyone listening.

**Corrected** in `coordinator.py`, `entity.py`, `tools/bthome_write.py`,
`tools/closed_loop.py`, and annotated rather than rewritten in D-010,
D-015, and `docs/first-use-case.md` §5.4, so the
record shows what was believed and when it stopped being.

## D-048 — Protocol v2: a list of writable types, one characteristic each, no advertised state  [SPEC, agreed with Gordon]

**Status:** agreed in espruino#8013 on 2026-09-17/18, written into
`PROTOCOL.md` 2.0-draft.1.

### How it was reached

1. Gordon asked whether events should be writable at all, since `0x3B command`
   has no "none" value and version 1's write-all forced one onto it.
2. The owner proposed four generic actuator objects (switch, level, action,
   text). Gordon declined, rightly: typed objects — icon, unit, zero
   configuration — are what BTHome is for, a thermostat target belongs in °C, and
   one object ID is easier to obtain than four. The proposal also used IDs
   `0xF0`–`0xF2`, which are taken; the free-ID check had covered only the
   measurement table.
3. Gordon proposed instead: one GATT characteristic per writable entity, and a
   `0xFF` object listing the writable object IDs, with no advertised values and
   the write response as validation.
4. Agreed with two additions from the owner's side: the object ID stays in each
   write as a desync guard, and BTHome's existing settings revision (`0x65`) plus
   readable characteristics cover devices whose values change by themselves. A
   read-after-write was proposed and dropped at Gordon's suggestion: write with
   response already says the write was delivered, and applying it is the
   device's job.

### What changed from version 1

| Version 1 | Version 2 |
|---|---|
| `FF <bitmask>` marking positions of advertised objects | `FF <id> <id> …` listing writable types |
| Writable values advertised; advertising confirms a write | Not advertised; write response is the evidence |
| One characteristic, write-all in packet order | One characteristic per entry, one object per write |
| No-op values (§4.3), write-only rules (§3) | Gone: only the entry written is touched |
| Events not safely writable (`0x3B`) | Events writable: a write triggers only its own entry |
| Confirmation window and revert (§6) | Assumed state, or read state via `0x65` |
| Up to 8 writable objects | Limited only by advertising space |

Gone with them: the packet-id shift in the bitmask, the fixed-length write-only
ambiguity, and the `0x3B` no-op problem.

### Choices made while writing it

Not discussed in the thread; implementation-level, recorded so they can be
questioned:

- **UUIDs.** Service `2FAA0000-…`, entry *k* at `2FAAkkkk-…`, as Gordon sketched.
- **Values keep BTHome's own encoding**, including the length byte of
  variable-length objects, even though a write's length is known. One encoder per
  side for advertising and writes, and "no new data format" stays literally true.
- **Reads are sealed too**, with device-information byte `0xFE` in the nonce, so a
  read, a write and an advertisement can never be replayed as one another.
- **No automatic resend of an acknowledged write**, because toggle and step are
  not idempotent.
- **A device must not bump `0x65` for a write it received**, so writing does not
  trigger a pointless re-read.
- **Entries a receiver does not know are still counted**, so the characteristic
  numbers of the entries after them do not shift.

### What it costs

The version 1 implementations, tests, vectors and several documents are
obsolete. Worth it: the receiver loses its most intricate machinery (the
confirmation window, D-010/D-011; redundancy suppression, D-020; no-op
composition), and the device loses write-all parsing and the capacity limit of
eight. What is lost is the observation of state by listening, which §3 of the
specification replaces for the devices that need it.

## D-049 — Protocol v2 on hardware: what held, and two bugs it found  [VERIFY]

2026-09-17. Puck.js `C8:80:32:AD:F7:B9` (2v27), Windows host for the bench tools,
Home Assistant 2026.7.4 through the ESP32 proxy `esp32-bluetooth-proxy-1f1020`.

**Held.**

| Check | Result |
|---|---|
| `tools.bthome_write --payload 1e01` on light-loop | acknowledged; connect 1.7 s, write 16 ms |
| `tools.closed_loop` | illuminance 103 → 595 → 103 lux, 5.8× |
| `tools.reject_matrix` | `objectid_mismatch`, `truncated` ×2, `trailing_bytes`; lamp unchanged |
| `tools.multi_instance` on three-lights | entries 1, 2, 3 each moved only their lamp; `0f00` on entry 1 refused |
| button-light: write then read | read `1e01`; revision unchanged by the write (§3.2) |
| button-light: local toggle | revision 0x50 → 0x51, read `1e00` |
| HA: first sight after restart | state read from the device, not assumed |
| HA: switch on | LED on, `lamp.on` true |
| HA: local toggle | HA shows `off` ~2 s after the bench tool let go of the link |

Advertising of light-loop is `40 00 <pid> 01 <batt> 05 <lux×3> FF 1E`, 11 bytes.

**Bug 1 — a failed re-read counted as done.** The coordinator recorded a new
settings revision as seen *before* reading it. An Espruino device serves one
central at a time; the read fired while the bench tool held the link, failed,
and the state stayed stale until the next change. Now the revision moves only
after a successful read, and a failed read is retried on a later advertisement
once `READ_RETRY` (10 s) has passed. Test:
`test_a_re_read_that_fails_is_tried_again_on_a_later_advertisement`.

**Bug 2 — deploying from RAM leaked the previous sketch.** `espruino_deploy`
stopped timers but did not `reset()`, so globals, `NRF.on()` listeners and the
module cache piled up. After three deployments the Puck had 109 of 2630 blocks
free and `require("BTHomeWritable")` failed with "Got UNFINISHED TEMPLATE
LITERAL" — an out-of-memory symptom, not a syntax error. After `reset()`, the
module plus a sketch leaves 1834 blocks free. The tool now sends `reset()`.

**Not yet on hardware:** an encrypted device on v2 (sealed write, sealed read
under 0xFE). Both sides consume the same vectors, including the read direction.

**Afterwards (same day).** The v1 entity-registry rows left in Home Assistant
(25 of them, unavailable or restored-only) were removed, and the v2 entities
renamed to the old IDs, so the `Puck illuminance -> OLED` automation reaches the
nice!nano again: the sketch reported `shown = "Lux 102.47"`. The nice!nano runs
`oled-text.js` from flash on 2v29.396, 8 bytes of service data, 10974 blocks free.
The name budget on 396 is recorded under D-046.

## D-050 — Response time against the advertising interval, and what the sweep exposed  [VERIFY]

2026-09-18, both devices, seven intervals from 100 ms to 10 s, three "first"
commands (each after 35 s of silence, past `fastTimeout`) and four or five
following ones per interval. Tools: `tools/latency_sweep.py` from the bench
host, `tools/latency_sweep_ha.py` through Home Assistant. Numbers, tables and
the figure: `docs/measurements.md` §1.

**The headline is the one D-021 and D-024 already implied, now with a curve.**
The interval is a cold-start dial: commands that follow one another land in
0.35–1.7 s at every interval, while the first after a quiet period grows faster
than the interval does — 0.9 s at 100 ms to 45 s at 10 s from the bench host,
1.0 s to 8.2 s through Home Assistant. At a 2 s interval, 57–82 % of a first
command is spent waiting to catch an advertisement.

**New: fast advertising speeds the radio, not the packet.** `goFast()` drops the
advertising interval to 100 ms, but `st.timer` keeps rebuilding the packet at
`st.interval`, so a sensor value is re-read at the *idle* rate whatever the
radio is doing. It shows up as the one curve that does not flatten: the Puck's
witness is its advertised illuminance, and its following commands climb to 18 s
at a 10 s interval, where the nice!nano — witnessed on its own console — stays
at 1 s. Nothing is wrong with either number; they measure different things.

Worth deciding later, not now: whether `goFast()` should also rebuild faster.
It would make an advertised actuator effect visible within the fast window, at
the cost of re-reading sensors more often exactly when the radio is already
costing more.

**Failure rate, stated rather than averaged away.** Seven of 49 commands to the
Puck through Home Assistant produced no effect, against two of 56 to the
nice!nano. Every one was logged on the entity ("the command did not reach the
device … Failed to connect"), so none was silent — which is what D-042 asked of
this integration.

**Method notes, because two of them cost an hour.**

- A witness must require a *transition*. The first version accepted the state
  the lamp already had, timing a command at nothing whenever it was sent where
  it already was, and drifting out of step after any failure.
- The bench host must be timed from *catching an advertisement*, not from
  `BleakClient(address)`: connecting by address alone answers "device not found"
  the moment WinRT's cache has gone cold, which at a 10 s interval is every
  time.
- The host's Bluetooth stack stopped opening connections part-way through, and
  cycling the radio through the Windows `Radio` API fixed it — no administrator
  rights needed. An earlier reading of "the host has gone deaf" was wrong: both
  devices were at a 10 s interval, so one packet in 25 s was correct. Judge the
  host by whether a connection opens, not by the packet count.
- The Puck stopped refreshing its advertising at one point — same payload, same
  packet id, minutes on end — and Home Assistant could then no longer reach it.
  `bw.setAdvertisingInterval()` restarted it. Nothing outside the device says
  this has happened except that it goes quiet, which is worth remembering before
  blaming a receiver.

## D-051 — A write now republishes at once, and that is worth about ten seconds  [T1.1]

2026-09-18, prompted by the owner asking whether an advertisement could be
forced rather than waited for. It could, and the module was not doing it.

**What was wrong.** `handleWrite` called `goFast()`, which dropped the
advertising interval to 100 ms and rebuilt the packet — but only when the rate
actually changed. The first write after a quiet period therefore republished at
once, and every write after it, with the device already fast, did not: fast
advertising repeats the packet the device already holds, so a sensor measuring
what the write did was not re-read until the next scheduled rebuild, which runs
at the idle interval. D-050 measured the consequence without naming the cause:
the Puck's advertised effect trailed its own write by up to 18 s at a 10 s
interval, while the nice!nano — watched on its console rather than on the air —
stayed at one second.

**The change.** `goFast()` now always rebuilds, and `handleWrite` reports a
refused packet through `onError` rather than letting it escape into `onWrite`.
One extra packet rebuild per write, at the moment someone is waiting for it.

**Measured on the Puck at a 10 s idle interval, on air, with a host scanner:**

| Write | Effect advertised after |
|---|---|
| first, device idle | 0.31 s |
| second, device already fast | 0.41 s |
| third | 0.42 s |

Before the change the second and third would have waited for the rebuild timer.
Home Assistant, on the same device with the link already open, showed the change
0.3–0.7 s after the write — so device and receiver together account for about a
second, and what remains in D-050's through-Home-Assistant figures is Home
Assistant establishing a connection, not the device answering.

**For the specification, not decided here (CLAUDE.md rule 2).** §7 lists what a
device must do and says nothing about when it must republish. A line such as
"a device SHOULD publish a fresh advertisement as soon as it has applied a
write, rather than at its next scheduled rebuild" would make this behaviour
part of the contract instead of a quality of this module. Worth putting to
Gordon, since it costs a device one packet rebuild per write and buys a receiver
the difference measured above.

## D-052 — The sweep, done properly: ten samples, a shorter ladder, medians  [VERIFY]

2026-09-18, at the owner's request: more samples, and stop at 4 s. Seven
intervals — 100, 200, 400, 700, 1200, 2000, 4000 ms, each about 1.8x the one
below — ten first commands and eight following ones per interval per device.
250 measurements. Tables and figure: `docs/measurements.md` §1.

**What the earlier three-sample runs could not say.** These distributions are
skewed: a connection attempt that misses its advertising window waits out
another interval, so every interval carries a few samples far above the rest.
On the nice!nano at 2 s the median first command is 1.90 s and the mean 4.30 s.
Three samples could not separate those, and `docs/measurements.md` now leads
with the median and prints the mean beside it.

**The owner's prediction, tested.** One to two advertising intervals for a first
command. Measured, the connect phase behaves as *a fixed cost plus about half an
interval*: on the nice!nano, 0.31, 0.40, 0.46, 0.56, 0.43, 1.86, 6.46 s across
the ladder — a floor near 0.3 s that has nothing to do with advertising, with
the wait for an advertising event taking over past about 1 s. As a multiple of
the interval that reads 3.1x, 2.0x, 1.15x, 0.80x, 0.35x, 0.93x, 1.61x: a small
multiple, never a constant, because which term dominates changes along the way.

**Following commands are flat** at 1–3 s everywhere, as `fastTimeout` intends.

**The Puck is not the nice!nano, and the difference is not the protocol.** Its
median connect time is three to five times longer at the same interval, and
**13 of its 125 writes stalled past 5 s inside `write_gatt_char`**, several
within milliseconds of 16.1 s — a timeout and a retry, not a slow device. The
nice!nano: 0 of 124. Same module, same proxy, same Home Assistant; what differs
is the hardware, a coin cell against USB, and the position in the room.
**Unresolved**, and a reason not to quote the Puck's figures as the protocol's.

**Three commands of 249 were never delivered**, all at 4 s, each logged on its
entity.

### Two tools came out of this

- `bw.setFastTimeout(ms)` on the module, the counterpart of
  `setAdvertisingInterval`. Every first-command sample has to wait out the fast
  window, so the 30 s default turned each interval into eight minutes of
  waiting; at 3 s the campaign went from two hours to forty-five minutes. The
  sweep sets it and restores 30 s afterwards. It does not touch what is
  measured — only how long it takes the device to return to its idle interval.
- `tools/summarise_latency.py`, which prints the tables from the raw samples,
  so a number in the document can be traced to the run that produced it.

## D-053 — The Puck's stalled writes were its LED, not the protocol  [VERIFY]

2026-09-18, on the owner's hypothesis: a coin cell has a high internal
resistance, an LED draws a few milliamps, and the radio transmits from the same
rail — so the stalls of D-052 might be the battery sagging rather than anything
in the link.

Tested with `espruino/examples/light-loop-no-led.js`, identical to `light-loop.js`
in everything a receiver can see — same entries, same intervals, same writable
light on 2FAA0001 — except that applying a write drives no pin. Same sweep, same
ladder, same receiver, immediately afterwards.

| Same Puck, same sweep | LED driven | LED not driven |
|---|---|---|
| Write, median | 141 ms | **36 ms** |
| Write, 90th percentile | 6636 ms | **37 ms** |
| Write, worst | 16153 ms | 4061 ms |
| Writes stalled past 5 s | 13 of 125 | **0 of 126** |
| Connect, median | 2.56 s | **0.39 s** |
| Commands never delivered | 1 | **0** |

The 90th percentile is the number that matters: with the LED, one write in ten
took more than 6.6 s; without it, 37 ms. That is a failure mode disappearing,
not a mean shifting. The several stalls within milliseconds of 16.1 s look like
a supervision timeout and a retry — consistent with the link dropping while the
rail sagged, not with a device that is merely slow.

**First commands without the LED**, 100 ms to 4 s: 0.34, 0.41, 0.53, 0.74, 0.42,
0.40, 0.43 s. The Puck is now faster than the mains-powered nice!nano, and the
figures stop climbing with the interval.

**What this changes.**

- D-052's Puck column measured a power supply, not a protocol. It stays in
  `docs/measurements.md` as the cautionary case, relabelled, with this run beside
  it. The nice!nano's figures are unaffected.
- A measurement of write latency on a device that actuates anything from a coin
  cell is measuring the cell. Any future latency work uses a device that drives
  no load, or one on mains.
- It also says something for the specification's readers rather than its text: a
  battery device that switches a real load should expect its own writes to be the
  least reliable moment in its life, and a receiver that reports failures plainly
  (D-042) matters more on such a device than on a powered one.

**Left unexplained:** at 1.2 s and above, the no-LED connect medians fall to 0.32
and then 0.10 of an interval — faster than the half-interval a fresh connection
should average. The proxy is probably reusing a recent connection. It does not
affect the comparison above, both runs having the same receiver, but it does
limit what the long-interval rows can say about the cost of catching an
advertisement.

## D-054 — The sweep, with the proxy out of the way and the phase sampled  [VERIFY]

2026-09-18, at the owner's request: measure without the ESP32 proxy, check that
nothing else is advertising faster, and add a random delay before each command
so the measurement cannot lock onto the advertising phase. All three changed the
result, and the third changed it most.

**What was wrong with the earlier runs.**

- *The proxy reused connections.* Some first commands opened a link in less than
  half an interval — faster than catching an advertisement allows. Disabling the
  ESPHome proxy (both its own entry and its Bluetooth entry) leaves Home
  Assistant on the Raspberry Pi's adapter, which hears the Puck at −56 dBm and
  the nice!nano at −63 dBm: weaker than the proxy's −38, and enough.
- *Every sample was taken at the same phase.* The idle wait was a fixed 5 s, so
  ten samples at one interval all landed at the same point of the device's
  advertising cycle — and that point is what decides how long the receiver
  waits. Each first command now waits the idle period plus a uniform random
  fraction of one interval; bursts get a smaller random gap so they cannot fall
  into lockstep with the receiver's write debounce.
- *The advertising was assumed rather than checked.* Verified on the air before
  starting: one BTHome train per device, nothing faster, observed gaps at
  0.98–1.01× the configured interval. A first check read 0.14× on the Puck and
  was wrong — it was taken inside the fast-advertising window, which the sweep
  shortens to 3 s and waits out before every sample.

**The result, 252 commands, no failures, no stalls.** Median connect time, in
seconds, across 100 ms → 4 s:

| | 100 ms | 200 ms | 400 ms | 700 ms | 1.2 s | 2 s | 4 s |
|---|---|---|---|---|---|---|---|
| Puck.js | 0.33 | 0.51 | 0.65 | 1.40 | 1.86 | 4.38 | 9.30 |
| nice!nano | 0.26 | 0.78 | 0.73 | 1.79 | 2.70 | 3.68 | 14.56 |

As a multiple of the interval both devices sit between **1.5× and 3.9×** with no
systematic trend — two firmwares, two payload types, agreeing within the spread.
That is the honest answer to "how long does a first command take": one or two
advertising events plus the connection's own handshake.

**A receiver-side finding.** Following commands are flat at about 1.9 s on both
devices, and the split says why: 1.4–1.6 s of it is this integration holding the
second command behind the first (`WRITE_DEBOUNCE`, D-020). The radio part is a
few hundred milliseconds. The warm path is bounded by the receiver, not by the
device or the interval — worth knowing before anyone tunes a device to improve
it.

Superseded runs are kept under `docs/data/archive/`: with the proxy, with three
samples, and with the LED driven (D-053).

## D-055 — The low-frequency clocks, and why they are not the story  [VERIFY]

2026-09-20, on the owner's hypothesis that the nice!nano connects less well
because its crystal is not properly tuned. Measured rather than argued.

**Drift against the host clock, over four minutes** (`getTime()` on the device
compared with `perf_counter()` on the bench host, through the serial console for
the nice!nano and the BLE console for the Puck):

| Device | Drift |
|---|---|
| Puck.js, nRF52832 | **+23 ppm** |
| nice!nano, nRF52840 | **−62 ppm** |

The nice!nano is three times further from nominal, which is the shape of the
owner's hypothesis. It is also far too small to matter here: 62 ppm of a 4 s
advertising interval is 250 µs, against scan windows measured in milliseconds
and a BLE sleep-clock requirement of ±500 ppm. It is three to four orders of
magnitude below the seconds the sweep measures.

**And the devices do not actually differ in connection cost.** Connect time as a
multiple of the interval, median per interval, from D-054:

| | 100 ms | 200 ms | 400 ms | 700 ms | 1.2 s | 2 s | 4 s |
|---|---|---|---|---|---|---|---|
| Puck.js | 3.35 | 2.54 | 1.62 | 2.00 | 1.55 | 2.19 | 2.33 |
| nice!nano | 2.56 | 3.92 | 1.81 | 2.56 | 2.25 | 1.84 | 3.64 |

Mean 2.23× against 2.65×, paired difference +0.43 with a standard deviation of
0.81 over seven intervals, and the sign changes twice. Not distinguishable from
zero on this data.

### Is it the nRF52832 versus the nRF52840?

No — the difference is in the board's clock configuration, not the chip family.
Read from the devices themselves (`peek32`, stable across repeated samples):

| Register | Puck.js | nice!nano |
|---|---|---|
| `FICR.INFO.PART` | `52832` | `52840` |
| `FICR.INFO.VARIANT` | `AAE0` | `AAD0` |
| `CLOCK.LFCLKSRC` | 0 = RC | 1 = crystal |
| `CLOCK.LFCLKSTAT` | `0x10000` = running, source RC | `0x10000` = running, source RC |

Both parts offer the same low-frequency options — an internal RC oscillator,
calibrated by the SoftDevice against the high-frequency clock, or an external
32.768 kHz crystal. The Puck.js asks for the RC, which is right for a board that
fits no crystal. **The nice!nano asks for the crystal and appears to be running
on the RC anyway**, which is what "not properly tuned" would look like at its
worst: an LFXO that never starts, and a silent fall back.

Two cautions on that reading. The CLOCK peripheral belongs to the SoftDevice, so
a register read from the application is indicative rather than authoritative;
and the way to settle it — driving LFXO by hand — is not worth doing on a device
that is part of a working bench. What is settled is the part that matters: both
clocks are within ±62 ppm, which is fine for BLE, and neither explains a
connection time measured in seconds.

**Where it will cost something** is power, not latency: a peripheral with a less
certain sleep clock must widen its receive windows around each connection event.
That is a battery question, and this project has not measured battery.

## D-056 — Signal level does change the first command, and by a lot  [VERIFY]

2026-09-20, on the owner's question of whether RSSI explains the difference
between the two devices. Unlike the clock (D-055), this one has a mechanism that
operates at the right scale: a central cannot connect until it catches an
advertising event, and an advertisement lost to a weak link costs a whole
advertising interval.

**The experiment.** One device, one position, one advertising interval (1.2 s),
ten first commands per setting, and the only thing that changes is the device's
transmit power. `tools/tx_power_experiment.py`.

| Transmit power | Heard at | First command, median | worst | Lost |
|---|---|---|---|---|
| +4 dBm | −44 dBm | **0.38 s** | 3.52 s | 0 |
| −8 dBm | −51 dBm | **0.67 s** | 5.29 s | 0 |
| −20 dBm | −66 dBm | **1.87 s** | 7.11 s | 0 |

**Twenty-two decibels multiply the median by five**, at a constant advertising
interval, and nothing is lost: this is not a link that fails, it is a link that
misses advertisements and waits out another interval each time. Roughly +0.3 s
per 7 dB at this interval, which is a quarter of an interval per 7 dB.

**And the two bench devices are far apart.** Measured in a single scan from one
receiver, so the comparison is fair: **Puck.js −42 dBm, nice!nano −62 dBm**. The
nice!nano radiates about 20 dB weaker although it sits closer to that receiver —
an antenna or matching property of that board, not of the protocol. At the
Raspberry Pi the gap is smaller, about 7 dB, which by the slope above predicts
the nice!nano being a few tenths of a second slower at a 1.2 s interval. D-054
measured it 0.84 s slower there: same sign, same order, and still inside the
spread of ten samples.

**So the ranking of causes for a slow first command is:** the advertising
interval first, the link budget second, and the device's clock nowhere (D-055).

### Two measurement notes worth keeping

- **Home Assistant's RSSI is not a measurement.** Its diagnostics reported −62
  then −65 dBm while the device's radiated level fell by 24 dB. It is whatever
  the last advertisement happened to carry, and the scanner had not caught up.
  The experiment therefore measures the level itself, with a scan.
- **A background run can outlive its completion notice.** The first attempt at
  this experiment was still driving the device's transmit power while a manual
  check drove it too; both readings were worthless. Killed and re-run. Worth
  remembering before trusting any bench result that overlapped another job.

## D-057 — The band is busy where it matters, and that is as far as the evidence goes

2026-09-20, on the owner's reading of D-056: if a merely 22 dB drop costs a
factor of five, the link margin must be going somewhere, and a noisy 2.4 GHz
band is the obvious candidate. Two measurements, one conclusive and one not.

**The band, surveyed from the bench host.** Five access points in 2.4 GHz, *all
of them on channel 1*, all at full signal, mean channel utilisation 33 %.
WiFi channel 1 spans 2401–2423 MHz. BLE advertises on 2402, 2426 and 2480 MHz,
so **one of the three advertising channels sits under a permanently busy
transmitter**, and the other 11 access points in range are on 5 GHz where they
cost nothing. That is a real, measured impairment of a third of the advertising
surface, and it is consistent with what D-056 found: a link at −66 dBm, which
should be comfortable against a −90 dBm sensitivity, behaving as if it were
marginal.

**The packet loss itself was not isolated.** The attempt: have the nice!nano
scan for the Puck's advertisements at a known 1 s interval, counting what
arrives, with the Puck at +4 and at −20 dBm. Alternating the two settings twice
gave 49 %, 47 %, 78 %, 78 % of the expected events — the same numbers for both
power levels, varying by run rather than by condition. The listener's own scan
duty cycle dominates, and at this distance 24 dB of transmit power changes
nothing it hears. Measuring reception properly needs a receiver whose scan
window can be opened fully, which Espruino's `NRF.setScan` does not expose.

**So:** the environment is demonstrably hostile on advertising channel 37, which
is a good explanation for D-056's steep dependence on level, and it remains an
explanation rather than a demonstration. What is measured stands on its own —
level matters, and by a factor of five over 22 dB — whatever the reason turns
out to be.

Worth noting for anyone reading the latency figures: they were taken in a
building with five strong access points parked on the one WiFi channel that
overlaps BLE's first advertising channel. A quieter site should do better, and
a site with access points on channels 1, 6 and 11 would do worse.

## D-058 — The size of a write is MTU−3, and fragmentation is out of scope  [DECISION, owner]

2026-09-20, ruled by the owner after asking whether a long text is sent as
several messages. It is not, and now the specification says so rather than
wishing otherwise.

**The rule (§4.4, rewritten).** A write carries one object in one ATT Write
Request, so at most `ATT_MTU - 3` bytes: the opcode and the attribute handle take
the other three. For a length-prefixed object two more are its own framing, so
text carries `ATT_MTU - 5` characters. A device may accept less, its
characteristic declaring a maximum of its own; the effective ceiling is the
smaller of the two.

**What changed.** Draft.1 said devices SHOULD support queued (long) writes "so
that text is not limited by the MTU". That was aspirational: D-017 measured a
payload above `MTU - 3` being refused outright by the stack, with no attempt at a
prepared write, and no implementation has ever done otherwise. The specification
now states the limit as a limit, requires a receiver not to attempt long writes,
and forbids silent truncation — a value that does not fit is a command that
fails, visibly, like any other.

**Fragmentation stays out of scope.** Splitting a value across several writes
would need sequence numbers, an assembly rule, and a statement about what a
device displays between the pieces. None of that exists, and inventing it here
would be inventing a data format, which this extension exists not to do. It also
would not be free: each piece is a separate command, and a command costs a
connection — about two seconds on this bench (D-054), so a 300-character message
would take six.

Consequences recorded elsewhere: `PLATFORMS.md` states the ceiling for the text
platform, and an over-long write fails rather than being truncated.

**Corrected 2026-09-23.** This said the integration refuses such a write in
`_check_mtu`. It does not: `_check_mtu` reads the negotiated MTU, logs at debug
and returns. The refusal comes from `bleak`, which raises rather than splitting
the write. The outcome satisfies §4.4 and nothing in the integration decides it
— which is worth knowing before anyone relies on the message a user sees.

The specification moves to **2.0-draft.2**. Worth mentioning to Gordon as a
tightening rather than a change of mechanism: it says what every implementation
already does.


## D-059 — One connection carries one command  [DECISION, owner]

**Status:** decided by the owner 2026-09-20, implemented the same day.

> *"Ne considérons pas de commandes multiples. On reste sur un mécanisme simple :
> on ouvre la connexion, on envoie la commande unique, dès qu'on a la
> confirmation GATT on ferme la connexion. On reste simple, pour maximiser la
> fiabilité de notre Release à venir."*

**The rule.** Connect, write one object, wait for the device to acknowledge it,
disconnect. Nothing is bundled. Commands that happen to be queued together are
delivered one connection each, in order.

**What it replaces.** The coordinator used to drain its queue as a *batch*: one
connection carried every command waiting for the device, then paused 250 ms
(`WRITE_DEBOUNCE`) to let anything that arrived meanwhile ride the next
connection. The constant is gone, and so is the pause; a following command now
reconnects as soon as the one before it is acknowledged.

**Why simplicity wins here.** A batch has a failure mode a single command does
not: the link can drop part-way, so some commands are delivered and some are
not, and the receiver has to work out which, report both outcomes, and decide
whether it may retry any of them. That bookkeeping (`written`, partial
reporting) existed only to serve batching. With one command per connection a
failure is unambiguous — that command failed, nothing else is in doubt — which
is what a release is easier to trust for.

**What it costs.** A burst pays a connection per command instead of one
connection for the burst. On this bench that is about two seconds each (D-054)
rather than two seconds plus a few tens of milliseconds. The cost is real and
accepted: bursts are the rare case, and the common case — one click — is
unaffected, since a single command never benefited from batching.

**Coalescing stays**, and is now the only guard against an unbounded queue. A
source faster than the link — a slider dragged, an automation re-asserting state
— would otherwise queue a connection per change forever. Per entry, last value
wins, still *behind* the write in flight rather than in front of it (D-020), so
the first change goes out immediately. Events (`coalesce=False`) are exempt: two
presses stay two presses.

**Revisited 2026-09-22, and deferred.** An independent review pointed out that
this decision's argument covers *batching* -- several objects behind one
acknowledgement, ambiguous when the link drops mid-batch -- and not *link reuse*,
where the queue drains over one connection with a separate response per write.
That has no ambiguity, and `async_read_all` already does it on the read path.

Worth about 2.5 s to 0.6 s for a scene of eight entries on one device, since a
repeated command is 0.31 s of which 14 ms is the write. It would also make a
ramp possible: coalescing currently collapses the steps, and at 36 ms rather
than 310 ms per write far fewer would be.

**The owner deferred it to a future release.** Not rejected on its merits: the
gain serves multi-entry scenes, which are not yet the common case, and holding
the link makes the device unreachable to other centrals for as long as the queue
takes (D-043), which would need a cap. Nothing here blocks it later -- the write
path takes one command at a time and would gain an outer loop, not a rewrite.

**Measurement note.** D-054's *following command* figures were taken with the
batching and its 250 ms pause in place, and its "of which queued" column is
mostly that pause. The *first command* figures — the subject of that campaign —
never waited on it and stand unchanged. `docs/measurements.md` now says so;
re-running the following-command half before release would be worth the hour.


## D-060 — The sweep re-run on one command per connection  [VERIFY]

**Status:** measured 2026-09-20, at the owner's request, after D-059. Both
devices, 100 ms to 5 s in seven steps, 252 commands. Raw samples in
`docs/data/write-puck-switch.json` and `write-nano-text.json`; the pre-D-059
campaign is kept beside them in `data/archive/write-*-batched.json`.

**The instruction included a methodological one:** make sure `fastTimeout` does
not contaminate two measurements on the same node. It is the right thing to
worry about — a first command and a following command are the two sides of the
fast window, so a sample on the wrong side measures the other case under this
one's label, which is worse than a lost sample because it looks like data.

**How it is now guaranteed rather than assumed.** The sweep stamps every
connection to the device, including the ones that set the interval, and records
with each sample how long the device had been left alone *when the command was
issued*. A first command counts only if that exceeds `fastTimeout`, a following
one only if it does not; anything else is flagged and dropped from the summary.
The run is refused outright unless the idle wait clears the window by 3 s and
the burst gap falls inside it. Settings: window 8 s, idle 12 s plus a uniform
random fraction of one interval, burst gap 1 s, window restored to 30 s at the
end. **251 delivered commands, none on the wrong side.**

**Median first command, and the link's share of it, in seconds:**

| | 100 ms | 200 ms | 400 ms | 800 ms | 1.6 s | 3.2 s | 5 s |
|---|---|---|---|---|---|---|---|
| Puck.js | 0.31 | 0.59 | 1.01 | 1.99 | 5.09 | 8.70 | 9.26 |
| connect / interval | 2.8× | 2.8× | 2.4× | 2.4× | 3.2× | 2.7× | 1.8× |
| nice!nano | 0.47 | 0.50 | 0.82 | 3.23 | 5.79 | 11.72 | 8.87 |
| connect / interval | 4.2× | 2.0× | 1.9× | 3.9× | 3.5× | 3.6× | 1.8× |

**A first command costs two to three advertising events, not one.** The expected
answer was one to two. The multiple sits at 1.8–3.2× on the Puck and 1.8–4.2× on
the nice!nano, and there is no interval where either device managed one. The
explanation consistent with it: a receiver does not listen continuously, it scans
with a duty cycle and splits its attention across three advertising channels, so
several of a device's events go by before one is caught — and on this bench one
of those three channels sits under a permanently busy WiFi transmitter (D-057).
Neither cause was isolated here, so 2–3× is this bench's figure, not the
protocol's. It is also the only part of the cost the protocol cannot shorten:
30 to 50 ms remain once the connect time is subtracted.

**Following commands collapsed, and that is D-059 showing.** Median **0.34 s on
the Puck and 0.52 s on the nice!nano**, flat at every interval, with **0.00 s**
of queue everywhere. The previous campaign measured 1.9 s, of which 1.4–1.6 s
was the integration holding the second command behind the first. Removing the
batching removed the pause it needed. The warm path is now bounded by the radio
— a connection to a device already advertising at 100 ms — which is exactly what
the two-speed advertising exists to provide, and it means the receiver is no
longer the thing to fix.

**One command of 252 was lost**, on the nice!nano at 5 s: no acknowledgement
inside 60 s. Nothing stalled past 5 s. The weaker link failing once at the
slowest interval is the expected shape; one sample is not a rate.

**A correction, stated because it was nearly invisible.** The sweep first
stamped the idle time *after* each command returned, charging the command's own
duration to it, and flagged a 9.6 s following command on the nice!nano as though
it had been issued outside the fast window — it had been issued 1.9 s after the
previous one. The tool now reads the idle time at issue, and both datasets carry
the corrected annotation, derived exactly as `idle_for_s - total_ms/1000`. The
correction is an upper bound on the true idle time, so it is conservative in the
direction that matters. No timing was touched; recomputing the Puck's data
changed nothing and the nice!nano's changed one boolean.

**What this says about the two-speed advertising (§4.3).** It earns its keep
twice over now. Each command opens its own connection, so every command in a
burst re-enters the fast window, and the flat 0.3–0.5 s above is what that buys.
Without it, D-059 would have made a burst cost one full first command per step.


## D-061 — The tail at slow intervals is the receiver retrying, not the protocol  [VERIFY]

**Status:** measured 2026-09-21, at the owner's request. *"Refais la mesure à 3.2
et 5 secondes, je pense qu'il y a eu une anomalie quelque part."* There was one.

**What looked wrong.** In D-060 the ladder stopped behaving at its last two
paliers: the nice!nano's median first command *fell* from 11.72 s at 3.2 s to
8.87 s at 5 s, and both devices dropped to 1.8× the interval there after sitting
at 2.4–3.9× everywhere else.

**The first thing found was that the numbers were not reproducible.** Re-running
the same two paliers with twenty first commands each moved the median by 30 to
50 %, on both devices, in both directions:

| | 3.2 s, first run | re-run | 5 s, first run | re-run |
|---|---|---|---|---|
| Puck.js | 8.66 s | 5.59 s | 9.22 s | 13.46 s |
| nice!nano | 11.68 s | 8.94 s | 8.83 s | 11.32 s |

Noise around a true value does not move a median that far in both directions on
both devices. Something discrete was being sampled.

**Pooling both runs shows what.** 120 first commands at those two intervals, and
the time to open the link falls into two groups separated by an **eleven-second
hole with nothing in it**:

| | n | range |
|---|---|---|
| opened the link | 103 | 0.1 – **19.4 s** |
| *nothing* | 0 | 19.4 – 30.5 s |
| opened it late | 12 | **30.5** – 49.8 s |

The far group is 10 % of first commands, mean 37.7 s — and it **does not scale
with the advertising interval** while the near group does. A cost identical at
3.2 s and at 5 s is not made of advertising events.

**It is `establish_connection(..., max_attempts=2)`.** An attempt that times out
is followed by a second one, and the pair costs a fixed penalty on top of
whatever the interval was going to cost. The five commands lost across the two
campaigns are the case where the second attempt failed as well, inside the
sweep's 60 s window. With ten samples per palier, catching one retry instead of
three moves the median by seconds, which is exactly the instability observed.

**What it does not change.** Not the protocol, and not the first five rows,
where no sample fell in the far group. Excluding the retried commands, the link
opens in **1.9–2.9× the interval** at 3.2 s and 5 s — the same two to three
advertising events as everywhere else (D-060). The slow end of the ladder is not
where the mechanism degrades; it is where a fixed 20-odd-second penalty becomes
visible against a longer baseline instead of hiding in it.

**What it does change.**

- `docs/measurements.md` quotes those two rows from thirty samples, marked †,
  and carries the two-group table. Every other row is still ten.
- Ten samples is enough where the spread is one interval wide and not enough
  where a second mechanism is mixed in. Any future ladder should run the slow
  paliers longer, or filter the retried commands out and count them separately.
- **Worth deciding before release:** whether `max_attempts=2` is right. It buys
  a command that would otherwise be lost, at the price of a 40-second one. A
  receiver that reported the failure at 20 s and let the user retry would be
  more predictable; a receiver that retried in the background would be less
  visible. This is the owner's call, and nothing here forces it.

The figure plotted the mean, which at these paliers carries the retry group: the
nice!nano's *following* curve rose to 3.6 s at 5 s on the strength of two samples
out of sixteen, the other fourteen sitting between 0.27 and 1.30 s. That point is
re-measured and the figure's statistic is changed in D-062.


## D-062 — A repeated command costs a third of a second, and the figure says so  [VERIFY]

**Status:** measured 2026-09-21, at the owner's request. *"Refais les mesures
pour le NiceNano à 5 secondes, pour le délai des commandes répétées uniquement,
car je veux exprimer ici le comportement typique du mécanisme, non les
particularités du banc d'essai ci-présent."*

**The measurement.** Ten separate bursts of eight repeated commands, each burst
preceded by one command that opens the device's fast-advertising window —
separate bursts rather than one long one, so that a single lucky stretch of air
cannot stand for the rest. **Eighty samples, none lost, none retried:**

| | |
|---|---|
| median | **0.36 s** |
| quartiles | 0.29 / 0.44 s |
| ninth decile | 0.59 s |
| range | 0.21 – 1.94 s |
| mean | 0.43 s |

The distribution is tight and has no far group at all. For comparison, the
sixteen samples this replaces had a median of 0.48 s and a mean of **3.64 s** —
that mean being two samples, one retried connection at 41.0 s and one slow one at
9.6 s, against fourteen between 0.27 and 1.30 s.

**The table's cell pools all ninety-six samples**, nothing discarded, and reads
0.37 s. `docs/data/write-nano-repeat-5s.json` holds the dedicated run on its own.

**The figure now plots the median.** It had been changed to the mean for
legibility, which was right about the whiskers and wrong about the statistic:
the mean follows the retry group, and the retry group is this receiver's
connection policy on this bench (D-061), not what the mechanism does. A figure
asked to show typical behaviour has to use the statistic that describes it. The
mean, the full range and the retry count stay in the tables, per interval, where
a number meant for comparison belongs.

**What it settles about the warm path.** A repeated command costs about a third
of a second on both devices — 0.33 s median on the Puck, 0.40 s on the
nice!nano across every interval — and the advertising interval does not enter
into it, because the device is advertising at 100 ms throughout (§4.3). The
worst of eighty samples was 1.94 s. That is the number to quote for a burst, and
it is bounded by the radio rather than by the receiver for the first time since
D-020.


## D-063 — Encryption works on hardware; the write counter has no way back  [HW] [DECISION, owner]

**Status:** tested 2026-09-21 on the Puck.js running `encrypted-light.js`, the
bindkey from `test-vectors.json`. The last gap in version 2's hardware coverage
is closed, and it found a release blocker.

**What passed.**

| Step | Result |
|---|---|
| Device seals its advertising | `41 1b 07 65 dc …`, device-info `0x41` — encrypted, BTHome v2 |
| Home Assistant recognises it needs a key | discovery raised the `bindkey` step by itself |
| The key decodes the packet | flow accepted it and read the declaration out of the plaintext |
| Entry created, entities offered | `switch.…_light`, assumed state |
| A sealed write reaches the device | acknowledged in 71 ms, `bthome_writable_write` fired, no error |
| A sealed write is *applied* | **no** — see below |
| The same write with the right counter | **yes**: 103 → 599 → 100 lx, LED on and off |
| Advertising decoded off the air here | illuminance read out of the sealed packet with the same key |

The closed loop is therefore proved end to end with nothing in clear: Home
Assistant's own `seal_write` produced the bytes the device accepted, and the
confirmation was a physical measurement read out of sealed advertising.

**What failed, and why it matters more than it looks.** The device persists a
write-counter high-water mark in `.bwctr`; it was at **100135** from earlier
testing. The config entry had just been re-created, so the receiver's counter
restarted at 0 and sent 1. The module refused it — `counter_not_increasing`,
correctly, that is replay protection doing its job — **after** the GATT write had
been acknowledged, because §3 acknowledges before validating.

So from Home Assistant nothing is wrong. The switch toggles. The write reports
success, with a timing event and no error. The device never changes. There is no
message, no log line, no unavailable entity — the one failure mode the whole
design was meant to avoid.

**And there is no way out.** `Coordinator.resynchronise()` exists, does the right
thing, and is called by nothing: no service, no button, no automatic trigger.
`grep` finds one reference, its own log line. §5.3 asks a receiver to offer
resynchronisation and this one does not.

**How a user reaches this state**, none of it exotic: deleting and re-adding the
device; restoring Home Assistant from a backup older than the counter; moving the
device to a second Home Assistant; reinstalling the integration. The device keeps
its mark across all of them because it is in flash.

**Options, for the owner.**

1. **A service** (`bthome_writable.resynchronise_counter`, an entity target).
   Smallest change, matches §5.3, but the user has to know it exists — and the
   symptom gives them nothing to search for.
2. **Detect and resynchronise automatically.** The receiver cannot see the
   rejection, but it can see that nothing changed: for a device with readable
   entries, a read-back that still shows the old value after a write is evidence.
   For a write-only device there is no evidence at all.
3. **Ask the device.** A characteristic exposing the current write counter, read
   once at setup, would remove the failure rather than paper over it — and that
   is a protocol change, so it goes through Gordon (rule 2).
4. **Resynchronise on every fresh entry.** A new entry could start its counter
   from a jump above anything plausible rather than from 0. Cheap, no UI, no
   protocol change; it spends counter space, which is 32 bits and not scarce.

My recommendation is **4 plus 1**: make a newly created entry start high so the
common case never occurs, and offer the service for the rest. But the encrypted
path should not ship until one of these is in, because the failure is silent and
the user has no move.

**Bench note.** The device's mark is now past 100201. Anything testing writes to
this Puck with encryption must start above that, or clear `.bwctr`.


## D-064 — A failed command raises, and a write counter never starts behind  [DECISION, owner]

**Status:** decided by the owner 2026-09-21 after a survey of what Home
Assistant actually does, implemented the same day. Closes the two questions left
open by D-061 and D-063.

### What the ecosystem does, since the answer turned on it

Surveyed in the installed packages and in the published sources of the core
integrations. The convention is a **split across two layers**, and it is the
same on every radio:

| Layer | Behaviour |
|---|---|
| Transport / vendor library | retries silently, `debug` logging only |
| Integration | raises `HomeAssistantError` when the retries are exhausted |

| | attempts | per attempt | worst case |
|---|---|---|---|
| `bleak-retry-connector` 4.7.0 | 4 | 20 s | ~80 s |
| pySwitchbot | 4 command attempts, each up to 4 connections | | far more |
| zigpy (ZHA) | 3 | 5 s, 28 s on sleepy devices | ~84 s |
| Z-Wave JS | 3 | 30 s callback | ~90 s |

Below zigpy there are two further invisible layers — EmberZNet's APS
retransmits up to three times, 802.15.4's MAC up to three more — so one `turn_on`
can be dozens of transmissions. Nothing logs a *successful* retry above `debug`,
nothing raises a repair, and there is **no ADR, no quality-scale rule and no
timeout** on how long an action may block.

**So our 30–50 s is unremarkable and `max_attempts=2` is already conservative**,
below the ecosystem default of 4. The nearest precedent is yalexs-ble, which
uses 2 for a user-initiated write with the comment that such a write *"should
fail fast and report to the user"*. That is this project's case exactly.

### The decision

**`max_attempts` stays at 2.** The earlier instinct — cut to 1 so that a
command fails at 20 s rather than arriving at 40 — was wrong, and the data says
why: all twelve retried connections in D-061 *succeeded*. The retry is not
futile, it is merely invisible. (Contrast node-zwave-js, which removed its
retry-after-ACK precisely because that one could not help.)

**What was genuinely out of line is that the action could not fail.**
`async_apply` queued the write and returned, so the action reported success
whatever happened afterwards. No integration surveyed does that; the closest,
Z-Wave's fire-and-forget to a sleeping node, is deliberate store-and-forward
with the command durably queued in the driver, which this is not — here the
command is merely late.

The action now **waits for its own write** and raises `HomeAssistantError` with
a translated message when it does not land, per the Silver `action-exceptions`
rule (ADR-0022). The logbook entry stays: the exception is for whoever pressed,
the logbook for whoever reads back later.

Three consequences worth stating:

- **An action can now block for seconds.** That is the ecosystem's price too,
  and Z-Wave charges more of it.
- **A superseded command is not a failure.** Coalescing drops a queued value
  when a newer one arrives for the same entry; nothing failed, so that caller is
  told it succeeded. Tested.
- **A stopped queue strands nobody.** Whatever ends the flush loop settles every
  waiting caller with an error rather than leaving it awaiting a write that will
  never happen.

### The write counter (D-063's blocker)

**A counter now starts from the wall clock when the stored mark is behind it**
(`COUNTER_EPOCH_SEED`, `_starting_counter`). Wall time only moves forward, so a
freshly created entry is above every counter any earlier receiver can have sent,
without asking the device anything — the device on the bench sat at 100135,
decades below the clock. It is a forward jump, which §5.3 requires a device to
accept, and it costs counter space there is plenty of: seconds since 1970 leave
about 2.5 billion values inside 32 bits. A running installation keeps its own
place, because the stored mark wins when it is ahead.

That removes every ordinary way in: deleting and re-adding the device, restoring
a backup, moving the device to another Home Assistant, reinstalling.

**And §5.3's resynchronisation is finally offered**, as a config-category button
on keyed devices only — *Resynchronise write counter*. `resynchronise()` had
existed since T2 and was called by nothing. The button covers what the clock
cannot: a device whose own flash was restored, or one deliberately given a high
counter. A plain device is offered no such button, because it would do nothing.

Not chosen, and why: a service would have needed the user to know it exists, and
the symptom gives them nothing to search for; asking the device for its counter
would remove the failure outright but is a protocol change, so it goes through
Gordon (rule 2) rather than in here.

### Verified on hardware, 2026-09-21

Home Assistant restarted onto this build, the Puck.js running
`encrypted-light.js`, its stored mark past 100201.

| | |
|---|---|
| A plain action now blocks until the write lands | 1210 ms, then returns; the LED is on before the call returns |
| The encrypted entry, deleted and re-created | the exact case that failed in D-063 |
| A sealed write through Home Assistant | **114 → 601 → 111 lx**, the Puck's own light sensor read back out of sealed advertising |
| The resynchronisation button | offered on the keyed entry, absent on the plain one |

One incident on the way, worth recording because it is the failure mode D-029
warned about: an interrupted deployment left the sketch stopped, so the device
advertised nothing and could not be connected to in order to be fixed. The OOTY
rail switch recovered it in one power cycle, which is what it is on the bench
for.


## D-065 — A regression guard for reliability and latency  [T4]

**Status:** built and calibrated 2026-09-21, baseline recorded at `c4e3c88`.
`tools/regression.py`, documented in `docs/regression.md`.

**Why, in one line:** every change that moved this project's numbers passed
every test while doing it.

| What moved | By how much | What caught it |
|---|---|---|
| The batching's pause behind a second command | 1.5 s per command | a hardware campaign (D-059, D-060) |
| One connection in ten timed out and was retried | 30–50 s, reported as success | a re-measure the owner asked for (D-061) |
| A re-created entry restarted its write counter at 0 | every encrypted write refused, silently | the first encrypted hardware test (D-063) |

575 unit tests across three suites, and not one of them could have seen any of
those. They are not the kind of fault a unit test is shaped to find: nothing
threw, nothing returned the wrong bytes, and the integration behaved exactly as
written. What changed was how long it took and whether it arrived.

**What it does.** One advertising interval — 1 s, a guard rather than the ladder
of D-060 — eight first commands and sixteen repeated ones per device, about
three minutes each. It compares seven numbers with a recorded baseline and exits
non-zero on a regression, so it can gate a release.

**The baseline, 2026-09-21:**

| | Puck.js | nice!nano |
|---|---|---|
| First command, median | 1.74 s | 2.54 s |
| First command, p90 | 5.58 s | 5.12 s |
| Repeated command, median | 0.31 s | 0.28 s |
| Repeated command, p90 | 0.51 s | 0.58 s |
| The write itself | 36 ms | 43 ms |
| Delivered | 100 % | 100 % |
| Connected without a retry | 100 % | 100 % |

**Calibrated by running it, not by choosing numbers.** A second run against that
baseline passed with the first-command median at 2.25 s against 1.74 (Puck) and
2.98 against 2.54 (nano) — a quarter to a third of run-to-run movement on an
unchanged build, which is the same order as the 30–50 % seen at the slow paliers
(D-061). The thresholds are ×1.6 plus a floor for a median, ×2.0 plus a floor
for a 90th percentile, and ten to twenty points for a fraction. Generous on
purpose: the faults above were factors of five and twenty, and a guard that
fails on weather is a guard someone switches off.

**Three refusals worth naming**, because each is a way this kind of harness
usually rots:

- **A run containing a sample on the wrong side of the fast window is not
  judged at all.** That sample measures the other case under this one's label
  (D-060). It is a broken measurement, not a regression, and the run says so.
- **A suspiciously fast result is flagged rather than celebrated.** Through the
  ESP32 proxy, first commands came back faster than catching an advertisement
  allows, because it reuses a recent link (D-054). A number far below the
  baseline means the bench stopped measuring the same thing.
- **The bench is configured by the harness, not by memory.** `tools/ha_bench.py`
  disables the proxy and the OLED automation and restores exactly what it
  changed. Both were disabled by hand before every campaign so far, which is one
  more way for a run to be quietly incomparable.

**The policy is pure and tested without a radio.** `compare()` and `summarise()`
take dictionaries and return verdicts; ten tests in `tools/tests/test_regression.py`
pin the judgement — what counts as noise, what counts as a regression, what
counts as the bench having changed. Changing a threshold is a reviewable diff
rather than a number buried in a run.

**The one way this becomes worthless** is a baseline quietly re-recorded to make
a run pass. `docs/regression.md` says so, and the baseline carries the date, the
commit and the bench it was taken on so that a re-recording is visible in the
history.

**Not covered, and worth knowing.** One bench, one interval, two devices: this
guards against *this project* getting slower or less reliable, not against a
different radio environment. The encrypted path is not in it either — it needs a
device reflashed with a key, which is a hardware step rather than a command.


## D-066 — A second receiver, and what it says the numbers belong to  [VERIFY]

**Status:** measured 2026-09-21. `tools/second_receiver.py`, raw samples in
`docs/data/second-receiver.json`.

Every latency figure in this project came from one central: Home Assistant on a
Raspberry Pi 3, one `bcm43438`, one BlueZ. *"A first command costs two to three
advertising events"* could have been the protocol's or that stack's, and nothing
measured so far could tell them apart. The bench host is a second central --
Windows, WinRT, `bleak`, a different adapter -- and it was sitting there unused
for this question.

Same boundary, same interval (1 s), same sample plan as the regression guard,
same fast-window guarantee. 48 commands, none lost, none retried.

| | Home Assistant | bench host | ratio |
|---|---|---|---|
| **Puck.js**, first command, median | 1.74 s | 5.42 s | 3.1× |
| first command, p90 | 5.58 s | 19.85 s | 3.6× |
| repeated command, median | 0.31 s | 0.41 s | 1.3× |
| repeated command, p90 | 0.51 s | 1.90 s | 3.7× |
| the write itself | 36 ms | **14.2 ms** | 0.39× |
| **nice!nano**, first command, median | 2.54 s | 3.88 s | 1.5× |
| first command, p90 | 5.12 s | 15.83 s | 3.1× |
| repeated command, median | 0.28 s | 0.46 s | 1.6× |
| the write itself | 43 ms | **14.5 ms** | 0.34× |

**What it settles.** The *shape* is the protocol's and the *size* is the stack's.
Both receivers agree on everything that matters structurally: a first command is
dominated by getting a link open, a repeated command is cheap and flat because
the device is advertising fast, and the write itself is milliseconds. What moves
is the multiplier — the same command, to the same device, at the same interval,
costs **1.5 to 3.6 times more** through a different central.

So the published figures are not flattered by a favourable stack; they are the
**optimistic end**. An implementer should expect a first command to vary by
about a factor of three with the receiver, and should not read "2 to 3
advertising events" as a property of the mechanism.

**What it newly shows.** The write itself takes **14 ms**, not 36 or 43. Those
larger numbers are what Home Assistant's path costs on top of the GATT exchange,
not what the exchange costs — a third of the figure quoted since D-049 belongs
to the receiver. The likeliest cause is the connection interval each stack
negotiates, since a write with response costs one or two of them; that is a
hypothesis, not a measurement, and it is not worth chasing because 14 ms and
43 ms are both negligible beside the seconds spent opening the link.

**A caveat that nearly became the result.** The first attempt produced two
successes and then four straight connection failures. The host could still
*hear* the Puck perfectly — 28 advertisements in 10 s — so it was not the
device, the interval, or the air: the host's own stack had wedged, which it does
(D-047). Cycling its radio fixed it and the re-run lost nothing at all. Had the
run been reported as it stood, this decision would have said the Windows host
loses two commands in three, which is false. The lesson is the same one as D-052:
**a receiver that cannot connect is not evidence about the protocol until the
receiver has been eliminated.**

`tools/host_radio.py` now does that cycling, the host's equivalent of
`tools/ooty.py` for the board. No administrator rights: Windows exposes the
switch through `Windows.Devices.Radios`.

**A flaw in the bench harness, found the same way.** `bench_prepared` restores
what it changed, which is right when another agent deliberately configured the
bench — and wrong after a run that died: the killed first attempt left the proxy
disabled, the second found it already disabled, changed nothing, and faithfully
put it back as found. It now says so in as many words rather than printing
"already as wanted", because the usual reason for nothing to change is an
earlier run that did not finish.

**Still not answered.** Two centrals is better than one and still not a
population. Neither is on someone else's site, and both talk to the same two
devices in the same room, so the radio conditions (D-057) are common to both.


## D-067 — Encryption costs nothing on the path a user feels  [VERIFY]

**Status:** measured 2026-09-21 at the owner's request. Raw samples in
`docs/data/encrypted-vs-plain.json`, report in `docs/measurements.md` §1b.

The regression campaign, unchanged, run on the same Puck.js at the same 1 s
advertising interval: once on `light-loop.js` in clear, once on
`encrypted-light.js` sealed under the published test-vector bindkey.

| | In clear | Encrypted |
|---|---|---|
| First command, median | 1.74 s | 2.32 s |
| Repeated command, median | 0.31 s | 0.36 s |
| The write itself | 36.0 ms | **36.1 ms** |
| Delivered | 24/24 | 24/24 |

**No measurable difference.** Everything sits inside the spread the unencrypted
build shows against itself — that one moved the first-command median from 1.74 s
to 2.25 s on an unchanged device (D-065).

**The narrow claim this supports.** Sealing costs nothing on the path a user
experiences as command latency: catching an advertisement, opening the link,
getting the write acknowledged. On this device that is seconds, and AES-CCM does
not touch it.

**The claim it does not support, and I nearly made it.** §3 has the device
acknowledge a write *before* unsealing it. The device's crypto therefore falls
after the acknowledgement this campaign times — in the window between Home
Assistant believing it is done and the lamp moving. This measurement cannot see
it, by construction of the protocol.

An earlier guess of 71 ms came from a single sample taken during D-063 and was
not representative; it should not be quoted. The bounds that remain are D-028's
31.8 ms and 75 ms per AES-CCM frame, and the 8 service-data bytes a sealed packet
spends on the counter and MIC — the reason the encrypted example carries no
battery reading.

**What would settle it:** time the applied effect rather than the
acknowledgement, with the light loop as the witness. `tools/closed_loop.py`
already does that shape of measurement in clear.


## D-068 — The device-information byte is a bitfield, and the receiver read it as a value  [VERIFY]

**Status:** found by an independent review 2026-09-22, fixed the same day.

`is_encrypted()` compared BTHome's device-information byte with `0x41`. It is a
bitfield (§2.1): bit 0 encryption, bit 1 MAC included, bit 2 trigger-based, bits
5-7 the version. Every consequence followed from that one line:

- **A sleepy encrypted device transmits `0x45`** and was called unencrypted, so
  the receiver parsed ciphertext as an object stream and the config flow never
  asked for a bindkey.
- **The nonce used our own constant** rather than the byte the device
  transmitted, which §5.1 requires and `bthome-ble` does
  (`BTHomeData.get_nounce_uuid`). Nothing a device sealed under any other flag
  combination could authenticate.
- **The MAC-included flag was ignored.** With bit 1 set the objects start seven
  bytes in, not one, and the nonce is built from the MAC inside the packet --
  which differs from the advertised address for a device using a random one.
  `bthome-ble` skips seven; this skipped one, in three places.

**Why no test caught it.** Every fixture and every test vector in the repo is
`0x40` or `0x41`, because the reference firmware sets no other flag. The suites
were green and the integration worked with exactly one device family -- ours --
which undercuts the entire adoption case.

**The fix.** `is_encrypted` tests bit 0; `mac_included`, `objects_at` and
`nonce_address` are new and used by the coordinator, the config flow and
`decrypt_advertising`; the transmitted byte goes into the nonce. Five tests
cover `0x42`, `0x43` and `0x45`, and all four of the new ones fail against the
old code -- checked by reverting it.

`DEVICE_INFO_BYTE_ADVERTISING` stays, with its role narrowed in the comment: it
is what the reference firmware transmits and what the shared vectors are written
against, and nothing may compare a real advertisement with it.

**The lesson, which is the review's and not mine:** a fixture set that only ever
contains what our own firmware emits tests the firmware, not the protocol.


## D-069 — The advertising counter is persisted, and the entity set survives a restart  [VERIFY]

**Status:** two of the three fixes the independent review of 2026-09-22 asked
for, done the same day. The third, link reuse, the owner deferred (D-059).

### Nonce reuse across reboots

`st.advCounter` started at 0 on every boot, and `seal()` uses it for both
advertising and sealed reads. Same key, same nonce, different plaintext: the
keystream is recoverable, across the whole of the two directions the device
*sends*. The write direction was safe only because the device verifies those
itself and its mark lives in `.bwctr`.

The comment justified it by "bthome-ble allows for it" — which is about that
library's replay filter exempting counters below 100, a different concern from
nonce hygiene, and not a licence to repeat one.

**Fixed** with the same high-water-mark discipline as the write counter, one
file holding `{w, a}`, migrating a bare number written by earlier firmware.

Two details that decide whether it works:

- **The stride is 1 000 000, not 64.** An advertisement is sealed on every
  packet rebuild — once a second idle, ten times a second in the fast window.
  At the write stride that is a flash write every six seconds, which destroys
  the flash in a day. At this one it is one every eleven days, and one per
  twenty-eight hours in the worst case. What it spends is counter values, of
  which there are 4.29 billion.
- **The mark is claimed at `setup`, not on the way past it.** A mark written
  only when the counter reaches it would never be written on a device that
  reboots more often than it sends a million packets — which is every device —
  and the counter would restart at 0 exactly as before. This is the version of
  the fix that actually fixes it; the first one did not, and the test caught it.

### Entities that outlive the device being quiet

`add_entities_as_declared` builds entities from `coordinator.declaration`, and
that was only ever populated by parsing an advertisement. A restart while the
device was asleep or out of range therefore left it with **no entities at all**
— and an automation naming one breaks, where an unavailable one merely waits.
Core `bthome` restores its sensor set from the config entry for this reason.

**Fixed:** the declaration is stored in the config entry when its layout or
revision changes, and restored at setup. It is a cache and never authority: the
first advertisement replaces it, and anything malformed is ignored rather than
failing setup.

### The unique id now carries the object ID

`f"{address}-{entry}"` omitted it while the "already built" set was keyed by
`(entry, object_id)`. Firmware that changed entry 1 from a light to something
else therefore built a second entity claiming the first one's identity —
"Platform does not generate unique IDs", and neither control works.

### Tests

Six new, and every one of them fails against the code it replaces — checked by
reverting. The Espruino harness gained a `Storage` fake, which is what let a
reboot be expressed at all.


## D-070 — The prose said things the code did not  [DECISION, ruled]

**Status:** seven corrections made 2026-09-23, one spec question handed over.
Found by the independent review of 2026-09-22, which was asked to check a few
load-bearing claims against the code and found that several did not hold.

| Claim | What is true |
|---|---|
| D-058: "the integration already refuses an over-long write (`_check_mtu`)" | `_check_mtu` reads the MTU, logs at debug and returns. `bleak` raises. The outcome is right; nothing here decides it |
| D-003: `max_connections` is "user-configurable through the integration's options flow" | There is no options flow. The cap is fixed at 2 |
| `measurements.md`: "9.26 s at 5 s on the Puck" | 12.34 s. 9.26 was the pre-D-061 figure, left behind when the table above it was re-measured |
| Dossier: "the boards have not been run with a bindkey since the rewrite" | They have, on 2026-09-21 (D-063, D-064) |
| `README.md`: "protocol version 2.0-draft.1" | 2.0-draft.2 since D-058 |
| `PLATFORMS.md`: 95 objects, including three metadata ones | 92, and `0xF0`–`0xF2` are not in the library at all |
| Dossier: the battery objection, answered with a latency measurement | Not answered. This project has measured no power (D-055) |

**The last one is the one that matters.** BTHome's constituency is coin-cell
sensors, §7 asks for connectable advertising at all times, and the module
advertises at 100 ms for thirty seconds after every disconnect. Answering "it
costs battery" with "the interval does not set latency" answers a different
question, and a maintainer will notice. The dossier now says so, and names the
measurement as the one to run before submitting.

**Handed to the owner rather than changed (rule 2).** §4.4 says *"Receivers
SHOULD negotiate an ATT MTU of at least 64 bytes"*. The reference receiver never
asks: `bleak` exposes no MTU-request API on BlueZ, so on the platform Home
Assistant runs on this SHOULD is not implementable at all — it is whatever the
stack negotiated. Options, none of which I may take unilaterally:

1. Keep it and note that it is advisory where the stack allows it.
2. Drop it, and state the ceiling as the MTU in force rather than one to seek.
3. Keep it as a device-side SHOULD instead, since a peripheral *can* request an
   MTU and Espruino does.

**Ruled: option 2** (D-073, agreed with Gordon). §4.4 no longer asks anyone to
negotiate anything; it states the ceiling as the MTU in force. *"The maximum
write size should be whatever MTU was negotiated."* The `[DECISION]` marker in
this entry's own heading outlived the ruling by ten days, which is why
`tools/tests/test_stale_markers.py` now counts them.

**What made this possible.** Every one of these passed review because prose is
not tested. The measurement figures now have `summarise_latency` to regenerate
them and the regression guard to catch drift; the claims about code have
nothing. Worth a cheap check before release: grep the docs for function names
and confirm each does what the sentence says.


## D-071 — Clamping is the device's business, not the protocol's  [DECISION, owner]

**Status:** ruled by the owner 2026-09-25, closing the question the independent
review of 2026-09-22 raised as its runner-up finding.

> *"Oublions la gestion de l'écrêtage, on considère hors scope. On est
> responsable de faire transiter une commande, pas de ce que le device en
> fait."*

**The question.** A `number` entity derives its bounds from the object's
encoding, so a device may be sent a value outside its real range; `PLATFORMS.md`
says it is entitled to clamp or reject. §3.2 forbids it from bumping the
settings revision in response to a write, so the receiver is never told to look
again and goes on showing what it sent.

**The ruling.** Out of scope. This extension carries a command to a device and
reports whether it was delivered. What the device does with the value is the
device's design, and a receiver that tried to verify it would be claiming an
authority the protocol does not give it.

**What that settles, and what it costs.**

- No read-back after a write. It would have cost 15–40 ms on every write — a
  round trip on an already-open link, so cheap — but it races the device: §3
  acknowledges before the value is applied, so a prompt read can return the old
  value and be believed. Paying on every write for a rare case, and being wrong
  sometimes, is worse than not looking.
- It only ever covered devices implementing §3.2's readable characteristics
  anyway. A write-only device has nothing to read.
- The state model stays as designed: what an entity shows is what was last
  written or last read, never an inference.
- A device that cares can still make itself honest -- readable characteristics
  and a revision it bumps for its own reasons. The receiver re-reads on a
  revision change and on first sight, so the divergence corrects itself at the
  next one, and at every restart.

**One wording point for Gordon, not a request.** §3.2's *"A device MUST NOT
change `0x65` in response to a write"* forbids the one thing a device could do
to fix this locally. Under this ruling that is consistent -- we do not ask
devices to report it -- but a permissive *MAY* would let a device that wants to
be honest be so, at no cost to one that does not. Worth a sentence if §3.2 is
reopened for another reason; not worth reopening it for.


## D-072 — The settings revision cannot be declared writable  [DECISION, owner]

**Status:** ruled by the owner 2026-09-29. `PROTOCOL.md` §2.1, spec at
**2.0-draft.3**. Raised by the independent review's object inventory.

`0x65` was declarable. §2.1 forbade `0x00`, `0xFF` and `0xF0`–`0xF2`; `0x65`
classifies as an ordinary numeric object, so a device listing it in its
declaration would have been given a 0–255 slider labelled "settings revision",
and a user could have written it.

**Why it belongs with the others.** `0x65` is how a device announces that its own
state moved (§3.2). A receiver able to write it would be driving the signal that
exists to inform it: write the revision, and the receiver re-reads because it
thinks the device changed something. It is protocol machinery, exactly like the
packet id and the declaration itself.

**Why it was fixed rather than asked about.** Rule 2 sends protocol changes
through Gordon, and it binds the *agent's* initiative, not the owner's. The
owner ruled; the precedent is D-058, where the MTU ceiling was decided here,
written into the spec, and carried to the discussion as a tightening rather than
a question. Gordon is told, not consulted — there is no trade to arbitrate,
only an omission of the same class as five entries already in the list.

**Blast radius: none.** No device declares it, the change only removes an
offering, and a forbidden entry is still *counted*, so no characteristic
renumbers. A receiver that has not adopted the rule keeps offering it, which is
as harmless as it was before.


## D-073 — Gordon's review: a length byte, one declaration, no MTU floor  [SPEC, agreed with Gordon]

**Status:** agreed in espruino#8013 on 2026-09-29, implemented the same day.
`PROTOCOL.md` **2.0-draft.4**.

### The length byte, which was his condition

> *"Yes, absolutely! Sorry, I didn't think that through when I posted my example.
> Yes, it should absolutely have a length on it."* — and then: *"please could you
> put the length after 0xFF, and then I'll roll this out in my actual home"*.

The declaration is now `FF <n> <ids…>`. It was the only BTHome object that did
not delimit itself, so the only one a parser had to *stop* at rather than step
over. One byte buys that back, and 255 entries is a ceiling no advertising
payload approaches.

`0xFF` MUST still be last, but the reason has changed and is now written down as
such: not because the format demands it, but because the reference parser stops
at an ID it does not know (D-005). Once `0xFF` is assigned, the rule can go.

### One declaration per device

Gordon found §2.2's rotation rule over-specified: *"Do we need to request this?
It feels like it doesn't really matter as long as it is broadcast."* His
suggestion was to forbid divergent `0xFF` payloads instead. The owner went
further and simpler: **a device has one declaration**, whatever it rotates.

That drops both the frequency floor and the consistency rule, because neither
has anything left to govern. The cost is that every writable entry must fit in
one advertising payload — accepted: entry numbers are positions in one list, and
a list arriving in pieces has no defined order.

### No MTU floor

> *"I don't feel like we need this… Since we're only changing one value per write
> now, everything apart from text+raw will be 4 bytes or less, so should fit in
> the standard MTU even with encryption?"*

Right, and §4.4 now says so: at the guaranteed MTU of 23 a write carries 20
bytes, the largest fixed-length object is five, encryption adds eight. Only text
and raw are ever constrained. The SHOULD is gone — it helped nothing that fits
anyway, and D-070 had already found the reference receiver cannot honour it.

He also suggested letting the BLE stack split long writes. Not taken yet, and
said so in the reply: D-017 measured the stack refusing an over-long payload
outright rather than preparing a write. Replacing an unimplementable SHOULD with
an untested promise would not be progress. Worth an afternoon of measurement
later.

### What he raised that was already done

- *"I don't think we should rely on the device saving the write counter."* Ours
  does (`.bwctr`), and D-069 extended it to the advertising and read directions
  — where it is not a hardening but a correctness fix, because the device seals
  those itself and a counter restarting at zero reuses a nonce. Replied with
  that distinction rather than agreeing flatly.
- *"What happens when Home Assistant reboots? Do we save the counter value?"*
  Yes (D-064), and a freshly created entry seeds from the wall clock, which was
  the silent blocker D-063 found.

### What is still open with him

His overflow window — *"accept anything from LAST+1 to (LAST+1000)&0xFFFFFFFF"*
— is right about wrap-around and wrong about forward jumps, which it also
bounds. Two of ours land far outside it: the clock seed of D-064 (about 1.7
billion) and the resynchronisation of D-072 (100 000), the second of which §5.3
itself asks receivers to offer. Raised in the reply; needs either a wider window
or resynchronisation defined as something other than a jump. **Not implemented
until he answers** — the device would otherwise refuse its own receiver.

### Also agreed

`PLATFORMS.md`'s open question about how a brightness finds its light is out of
scope: *"dealing with the meaning of the stuff that appears in home assistant is
probably out of scope of the spec anyway."* Consistent with D-071.

And he offered his own bench — a NAS container with ESPHome proxies rather than
the Pi's own adapter — which is the second site every measurement in this repo
has been asking for.


## D-074 — One receiver per device  [DECISION, owner]

**Status:** ruled by the owner 2026-09-30, written into §5.3. Raised while
assessing Gordon's counter window (D-075).

**The case.** Two independent receivers — two Home Assistant installations, or
Home Assistant plus a phone app or a script — each keep their own write counter.
The device keeps one: the highest it has accepted. So the moment one receiver
pulls ahead, the other is permanently behind, because its counter advances by one
per write and never catches up. Every one of its writes is refused, and refused
**silently**, since §4.2 acknowledges before validating.

It is a more plausible failure than the one the counter exists to prevent: a
replay needs 2³¹ writes to go by, this needs two installations.

**The ruling: out of scope.** A device answers to the installation that owns it.
That is already what these devices imply — an Espruino serves one central at a
time — and the alternatives all cost more than the case is worth:

- a readable counter characteristic would fix it, and the re-created-entry case
  with it, but it is a protocol addition and one more thing every device must
  implement;
- making the refusal visible would need the device to answer after validating,
  which is the read-after-write §4.2 deliberately does not have.

**What is written down** is the failure mode, not just the rule, because it is
silent and someone will meet it: §5.3 now says a second receiver may read
advertising freely, and that writing needs the first one to stop.

**Not affected:** a Bluetooth proxy. An ESP32 proxy relays GATT and holds no
key, no counter and no state — the receiver is Home Assistant behind it. Any
number of proxies is fine.


## D-075 — How other protocols resynchronise a counter, and what it says about ours  [VERIFY]

**Status:** researched 2026-09-30, while weighing Gordon's counter window. Not a
decision: the evidence behind one, put to him in espruino#8024 and awaiting his
answer.

**The question.** A receiver loses its write counter — reinstalled, restored from
an old backup, moved, or simply a config entry created afresh — and has no idea
what the device is at. It cannot guess low, and §4.2 acknowledges a write before
validating it, so it never learns that its writes are being dropped. D-063 met
this on hardware; D-064 answered it by seeding from the receiver's clock.

### What everyone else does

| Protocol | Mechanism | How lost state resolves |
|---|---|---|
| **Zigbee R23** §4.6.3.8 | challenge + authenticated answer | Receiver sends an 8-byte random challenge; the peer returns its current frame counter MIC'd under the link key; the receiver **adopts it even if it is lower**. Mandatory since 2023 |
| **Matter 1.4** §4.18 | the same (MCSP) | `MsgCounterSyncReq` carries a challenge, `MsgCounterSyncRsp` returns the current counter, group-key authenticated |
| **KNX Data Secure** | clock seed **and** a handshake | Sequence seeded from the device clock — as D-064 does — with `S-A_Sync_Req/Res` on top |
| **Z-Wave S2** | no counter at all | Nonce Get / Nonce Report; nothing persisted, nothing to catch up |
| **SwitchBot, Nuki, Fast Pair** | read the current value | The device hands out its current IV or nonce before each command |
| **Bluetooth Mesh** | epoch above the counter | IV Index ‖ SEQ; past the +42 recovery window, re-provision |
| **LoRaWAN 1.1** | persist or start a new session | `MAX_FCNT_GAP` was *removed* as unnecessary at 32 bits; recovery is a rejoin |

**The decisive detail, and the answer to "what stops the resync itself being
replayed":** freshness comes from a **random challenge**, not from the counter's
monotonicity. That is why Zigbee can adopt a *lower* value safely — the answer is
MIC'd under the link key and bound to a nonce the receiver generated seconds
earlier.

### Three findings that bear on this project

**1. The counter is not secret anywhere, and two specs publish it deliberately.**
NIST SP 800-38C §5.3 asks a nonce to be non-repeating, not secret or random.
Zigbee R23's `Security_Challenge_rsp` *"SHALL NOT be APS encrypted"* and its whole
payload is the device's current counter. Matter returns it plainly. BTHome
already puts it in the clear in every encrypted advertisement. **Publishing it is
the solution, not the risk** — which retires the instinct that kept D-063 from
choosing this.

**2. "Accept a low counter after a reboot" is the mechanism everyone has publicly
regretted.** LoRaWAN 1.0.x's counter reset is the documented replay hole, removed
in 1.1 (*"ABP device must never reset frame counters"*). Matter's spec warns about
its own trust-first mode in as many words. And `bthome-ble` accepts any counter
below 100 for exactly that reason — the subject of an open *"BTHome is not secure
at all"* issue upstream. Tolerable for uplink sensors; not something a downlink
should inherit.

**3. A wide acceptance window is not how anyone solves lost state.** LoRaWAN
deleted `MAX_FCNT_GAP`; EnOcean deprecates its implicit-RLC window for new
designs and calls it a denial-of-service surface; Mesh and Zigbee have no forward
window at all. The half-space rule survives only where a counter genuinely rolls
over — Matter's *group* counters (§4.6.5.2). Gordon's `LAST+0x80000000` is
therefore right for what it is for, wrap-around, and is not the mainstream answer
to amnesia.

### What it says about D-064

Clock seeding has **one** precedent, KNX — and KNX ships a sync handshake
alongside it. So it is defensible as a default and is not a substitute for
asking. Its own weaknesses stand (D-064's own list): it is a guess, it fails
silently when wrong, and a Raspberry Pi has no RTC, so a config entry created
before NTP lands could seed from a stale clock.

### What was put to Gordon

A readable characteristic carrying the device's current write counter. The
construction is nearly free here: reads are already sealed under the read
direction byte `0xFE`, so the answer cannot be forged by anything without the
bindkey.

**With one correction, posted as a follow-up.** Sealing stops forgery, not
**replay**: nothing checks a read's counter (`open_read` decrypts and returns),
so something impersonating the device could serve an old sealed counter, and a
receiver that has just lost its state cannot tell it is stale. It would seed too
low and be refused in silence — a denial of service rather than a compromise,
and it needs an active impersonator rather than a listener, but it is real.
Hence the proposal follows Zigbee's shape: **the receiver writes a random value
first and the device seals it alongside the counter**, so a replayed response
carries the wrong one.

Note also that the clock seed is immune to that particular attack, having no
interaction at all — an argument for keeping both, the clock as the default and
the read to correct it.

**Implemented behind an option, 2026-09-30, at the owner's request.** Off by
default on both sides, so nothing normative changes and rule 2 is not overturned
— but it can be demonstrated rather than argued about.

- **Device:** `counterReport: true` in `setup()` adds a characteristic at
  `2FAA1000-…` (see D-077). Write 8 random bytes, read
  back `seal(challenge || counter u32 LE)` under the read direction byte. The
  counter reported is the last one the device accepted.
- **Receiver:** `ALLOW_COUNTER_SYNC` in `const.py`. When on and a bindkey is
  set, `async_sync_write_counter()` runs once at setup, before the first write
  rather than after one fails — a refused write is silent (§4.2), so there is
  nothing to react to. It resumes at `reported + 1`.
- **A device that does not offer it loses nothing:** the read finds no
  characteristic, the clock seed of D-064 stands, and the run is unaffected.

Six tests, and the one that matters is `test_a_report_for_another_challenge_is_refused`:
a captured report is *genuine* and stale, and a receiver that has just lost its
state has nothing else to judge it by. Sealing alone would have accepted it.


## D-076 — The write counter is ahead, not merely greater  [SPEC, agreed with Gordon]

**Status:** proposed by Gordon in espruino#8024, accepted 2026-09-30, implemented
the same day. `PROTOCOL.md` §5.3, **2.0-draft.5**.

**The rule.** With `LAST` the last counter the device accepted, a counter `C` is
accepted when `(C - LAST) mod 2³²` lies in `1 … 0x80000000`. Half the space.
Everything else is refused.

**What it replaces.** `counter <= st.writeCounter` — strictly greater, plainly.
That was wrong in both directions:

- **It never wrapped.** At `0xFFFFFFFF` the device would have refused every write
  for ever, because `0` is not greater than `0xFFFFFFFF`. Nobody would have
  reached it, but it was a dead end with no way out.
- **It had no room for a receiver that lost its place**, which §5.3 asks for and
  which this project does twice: resynchronisation jumps 100 000 (D-072), and a
  config entry created afresh seeds from the clock, about 1.8 billion (D-064).
  Gordon's first proposal, a window of 1000, would have refused both — silently,
  which is the shape of the bug D-063 found on hardware. Raising it is what made
  the exception I was asking for unnecessary.

**What it gives up, as a number.** A captured write becomes acceptable again once
the device has passed `C + 2³¹` — 68 years at one write a second. Pinned by a
test rather than left as an assertion.

**A detail worth its comment.** The persisted mark is now kept inside 32 bits, so
what is stored is what goes on the wire. A counter that has just wrapped sits
below its old mark and will not persist until it climbs past it again; harmless,
since the window accepts a wrapped counter on its own, and it takes 2³² writes
to arrive.

**§5.3 also now names the recipe for a receiver with nothing to jump from**:
seed from its own system clock. That is what D-064 does, and Gordon's *"add
0x80000000 and try again"* does not cover it — adding to `LAST` requires knowing
`LAST`, which is exactly what has been lost. The clock needs nothing from the
device, and lands inside the window.

Four tests, all four failing against the old comparison — checked by reverting
it. **Still open with him:** the readable counter of D-075, which would remove
the guess rather than widen the tolerance for it.


## D-077 — Characteristic numbers 1000 and above belong to the protocol  [SPEC, agreed with Gordon]

**Status:** proposed by Gordon in espruino#8024 on 2026-10-01, taken the same
day. `PROTOCOL.md` §4.1, **2.0-draft.6**.

The counter report of D-075 was put at `2FAAFFFF`, on the reasoning that entries
are numbered from 1 so the top of the range is out of their reach for ever.

> *"Sounds good - just make it `2FAA1000-...` or something like that?"*

He is right, and for a reason the original choice missed: **`FFFF` is a dead
end.** A second control characteristic would have had to go at `FFFE`, then
`FFFD`, counting backwards from the ceiling. `1000` opens a block instead.

So §4.1 now splits the second 16-bit group rather than merely moving one number:

| Range | Meaning |
|---|---|
| `0000` | the service |
| `0001`–`0FFF` | entries, and nothing else |
| `1000`+ | the protocol's own characteristics |

A declaration carries at most 255 entries (§2.1, D-073), so the entry range has
sixteen times the room it can ever need, and the next control characteristic has
somewhere obvious to go.

**On his other remark** — *"Shame about the complexity but it's good to properly
fix these niggles"* — worth recording that the complexity is entirely opt-in. Off
by default on both sides: a device that does not want the resynchronisation adds
no characteristic and pays nothing, and a receiver that does not ask is exactly
what it was before. Only the pair that wants the problem solved carries it.


## D-078 — draft.6 on hardware: three passes, three faults, one of them the protocol's  [HW]

**Status:** 2026-10-01, Puck.js and Home Assistant. Ten days of work had been
validated in simulation only; this is what a bench said about it.

### What passed, and was the point of the exercise

| Change | Evidence |
|---|---|
| **The declaration's length byte** (D-073) | On air as `ff 01 1e`; the receiver parsed it, built the entity, and the closed loop ran — 597 lux |
| **`.bwctr` migration** (D-069) | The Puck held the legacy bare number `1790017430`; after the new module it read `{"w":1790017430,"a":1000000}` — the write mark preserved exactly, the advertising mark claimed at setup |
| **The counter window** (D-076) | Sealed writes accepted across a gap of 834 000, and refused when behind |
| **The counter report** (D-075, D-077) | At `2FAA1000`: challenge in, 20-byte sealed report out, counter `1790951593` matching `.bwctr` exactly. **A replay with a different challenge was refused**, which is the whole reason the challenge is there |
| **The encrypted loop end to end** | 112 → 597 → 111 lux through Home Assistant |
| **The resynchronisation button** (D-072) | Pressed, counter moved 1790851530 → 1790951591 |

### Fault 1 — the device walks ahead of the receiver at every reboot

The one that matters, and it is the protocol's, not an implementation slip.

§5.3 tells a device to persist its counter periodically and, on resume, to
*"continue strictly above anything it may have accepted"*. Ours does: it stores
`counter + 64` and resumes from the mark. **So every reboot puts the device up to
64 ahead of the receiver, and nothing tells the receiver.** Every write is then
refused — silently, because §4.2 acknowledges before validating — until the
receiver's own counter has climbed past, which takes up to 64 commands nobody
can see failing.

Caught verbatim from the device:

```
counter_not_increasing | write counter 1790951530 is not ahead of 1790951593
```

This is the thing that broke the encrypted loop three times today and sent me
looking at the wire format, the window and the cache before the device said what
was actually wrong.

**It is also the argument D-075 was waiting for.** The counter report is not a
convenience for the re-created-entry case; it is the answer to an asymmetry the
specification itself creates. With it enabled the receiver asked, adopted
`1790951593 + 1`, and the loop ran. **Recommend turning `ALLOW_COUNTER_SYNC` on
by default** once Gordon has ruled: a device that does not offer the
characteristic is unaffected, and one that does stops silently losing commands
after every reboot.

> **Since ruled on, by the owner rather than by Gordon** — D-080, 2026-10-01.
> Turning it on immediately exposed a fault that had made it do nothing at all:
> the first look is defeated by the receiver's own cached GATT table. Gordon has
> still not said whether the characteristic should be normative.

### Fault 2 — a Bluetooth proxy with a stale table acknowledges writes it never delivers

An hour went into this one. Home Assistant reported a successful write — entry
1, 101 ms, `bthome_writable_write` fired — and the device's `onWrite` never ran.
Written directly from the bench host, the same bytes to the same characteristic
worked every time.

It was the ESP32 proxy. An Espruino rebuilds its GATT table on every upload, and
the proxy was relaying against the table it had cached. Disabling it, the next
write arrived (`SET= false` on the device) and the loop ran.

**Nothing in the stack can see this.** The acknowledgement is genuine — it comes
from the proxy — so the receiver has no failure to report and the user has a
switch that toggles and a lamp that does not. Worth knowing before blaming the
protocol, and worth saying to anyone replicating on a bench where firmware
changes often. D-012 is the same disease one layer down.

### Fault 3 — the unique-id change orphaned every existing entity

Ours, introduced in D-069 and invisible to the tests because a fresh test
registry has nothing to orphan. Adding the object ID to the unique id meant
every row already in the registry was never claimed again: it showed as
unavailable for ever while the live entity took a new `entity_id` with `_2` on
the end — which breaks every automation that names it.

Fixed with `async_migrate_entries`, and two things learned writing it:

- **The old shapes are ambiguous.** `<mac>-1-1e` (entry 1 of a light) and
  `<mac>-1-01` (value 1 of entry 1) are indistinguishable. The first attempt
  guessed, rewrote the live entity onto a stale one's identity, and failed the
  whole config entry. The migration now reads the *domain*: only the button
  platform ever carried a value.
- **The identities now say what they are** — `<mac>-e<entry>-<objid>` and
  `<mac>-e<entry>-<objid>-v<code>` — so nothing has to guess again.

A leftover row whose target identity is already taken is left alone rather than
migrated, because a collision fails the config entry and the user loses every
control instead of one stale row.

**And the second device found the rest of it.** The nice!nano orphaned its text
entity anyway, because the migration read the declaration from the config entry
and that entry -- created before D-069 -- had none stored: it returned early,
every time, for exactly the devices that needed it. The layout is in fact
available during setup, from the last advertisement the Bluetooth stack already
holds, so the migration now runs after that seed and takes the declaration from
the coordinator. The Puck passed only because it had been re-added recently
enough to have stored one -- a migration tested on the device that does not need
it proves nothing.

### Fault 4 — the counter report's buffer and its timing

Two device-side slips, both found by reading back the raw characteristic:

- `maxLen` was sized to the **question** (8 bytes) rather than the answer (20),
  so the sealed report did not fit.
- Espruino stores what a central wrote into the characteristic's own value
  **after** `onWrite` returns, so the answer written there was overwritten by
  the question. Deferred by one turn of the event loop, and guarded with a
  try/catch so an exception cannot leave the characteristic holding a challenge
  that reads back as a report nobody can authenticate.

### What this says about the method

Nothing here was visible in 601 unit tests. Two of the four faults are only
expressible against real flash and a real radio — a storage migration and a
proxy's cache — and the one that matters is a consequence of the specification
being right about the device and silent about the receiver.

## D-079 -- the key and the device can disagree, and only one direction said so  [HW]

**Status:** 2026-10-01. Found by running the bench back to a working state after
a latency campaign, which is the ordinary way into it rather than a contrived one.

### What happened

The latency campaign deploys an unencrypted build, because the measurement is
about the radio and not about AES. Afterwards the Puck was reflashed with
`encrypted-light.js` and the sealed closed loop was run again. It reported
success on every write and the lamp never moved:

```
turn_on  (Home Assistant seals the write) ...
illuminance before 97.18 lx
illuminance lit    97.66 lx
```

An hour went into the counter before the config entry was read:

```
Puck.js f7b9 -> {'declaration': {'layout': [30], 'settings_revision': None}}
```

**No bindkey at all.** The entry had been created while the device advertised in
clear, so Home Assistant was writing plaintext to a device that requires
sealing, and §4.2 acknowledges before validating. There is no symptom by
construction.

### Two faults, both ours

**The guard existed in one direction only.** D-042 made *key configured, device
in clear* refuse loudly. The mirror -- *device sealed, no key here* -- fell
through and wrote in clear. It is now the same loud refusal, and the message
names the remedy.

**There was no way to give a configured device a key.** The flow asks for one
only at discovery; after that the advice in D-042's own error message was to
delete the device and add it again, which discards every entity id and so every
automation naming one -- the same damage D-078 fault 3 was about. A device can
gain or lose encryption at any time: reflashed firmware, a key turned on, a
measurement campaign. `async_step_reconfigure` now sets or clears the key in
place, proving it against a live advertisement first and refusing to clear it
while the device is still sealed. It is also what the HA quality scale expects
at Silver, so the gap was two gaps.

### And the contract had drifted

Looking for a sealed fixture to test the new step against turned up something
else: `tools/gen_test_vectors.py` still emitted the declaration **without its
length byte** (`ff1e`), two commits after D-073 put it in §2.1, while the file
it wrote claimed `spec_version: 2.0-draft.6`. The advertising fixtures had been
updated; these had not. Every test that opened them passed, because they all
checked the crypto and none parsed what came out -- so §8's sealed worked
examples disagreed with §2.1 and nothing noticed. Rule 7 makes that a spec bug,
not a tooling slip.

Regenerated, and the HA suite now parses the declaration out of every sealed
vector it opens. The reconfigure tests read their sealed payload from the
vectors file rather than copying it, since copying it was wrong within the hour.

### And the proxy did it again, on the same afternoon

Putting the bench back took three firmware deployments to the Puck, and after
the last one Home Assistant's writes stopped having an effect while the same
write from the bench host worked every time -- D-078 fault 2 exactly. Measured
rather than assumed this time:

```
after reload:    96.85 -> 98.48 lx   FAIL   (HA's own cache was not the problem)
proxy disabled: 100.24 -> 598.68 lx  PASS
```

**And the stale table survives a reconnect.** Disabling and re-enabling the
proxy's config entry did not clear it: the cache is the ESP32's, not Home
Assistant's, so only the proxy rebooting fixes it. This one has no restart
button, no web server and is not on the switchable rail, so it cannot be
rebooted from here at all.

The bench is therefore left with the proxy **disabled**, which is what every
measurement campaign here already does for the duration of a run. On a bench
where firmware changes several times an hour a proxy that acknowledges writes it
discards is worse than no proxy. Re-enable it after rebooting the ESP32, never
before.

### What this says about the method

Both faults are failures of **symmetry**, and both were invisible for the same
reason: the test wrote the state it then checked. Nothing created a receiver
that disagreed with its device, because no test had a reason to -- it took
putting the bench back the way a user would. §4.2's acknowledge-before-validate
is the multiplier on all of it: every mismatch in this family is silent, so it
has to be caught at the receiver or not at all.

### Verified on hardware, after the restart that loaded it

| Step | Evidence |
|---|---|
| The reconfigure step, on a real device | `flow start: form reconfigure` then `abort reconfigure_successful`; the key was proved by decrypting a live advertisement, not merely accepted |
| The entry kept its identity | same `entry_id`, and `switch.bureau_mobilesensf7b9_light` kept its name -- no `_2`, so no automation broke |
| The key reached the receiver | the entry now reads `{'bindkey': <set>, 'declaration': ...}` |
| D-072's button appeared with it | `button.bureau_mobilesensf7b9_resynchronise_write_counter`, created because a key now exists |
| The sealed loop, end to end | 101 -> 597 -> 101 lx through Home Assistant, sealed both ways, confirmed by the device's own light sensor |
| The whole chain | the Puck's sealed advertising decoded by core BTHome, its illuminance carried by an automation to the nice!nano's screen: `text.espruino_b216_text = 'Lux 97.87'` against `sensor...illuminance = 97.87` |

**And D-078 fault 1 reproduced on the way**, from nothing more exotic than a
reflash: the first sealed loop failed silently (100.8 -> 99.5 lx), one press of
the resynchronise button fixed it (101.2 -> 596.5 lx). The device walks ahead at
every reboot and the receiver is never told. A button the user must find, after a
failure they cannot see, is a workaround for a question the device could answer
-- which is the argument for `ALLOW_COUNTER_SYNC`, still the owner's to make.

## D-080 -- ask the device for its counter, by default  [DECISION, ruled]

**Status:** 2026-10-01, ruled by the owner: *"Active ALLOW_COUNTER_SYNC par
defaut"*. `ALLOW_COUNTER_SYNC` is now `True`.

### Why the default moved

It was off because it was a protocol addition nobody had ruled on (rule 1, and
rule 2 is not the agent's to overturn). What changed is the evidence, not the
argument: the case it answers is **not** the unusual one it was written for.

§5.3 has a device resume strictly above anything it may have accepted. A device
that obeys it -- ours stores `counter + 64` and resumes from the mark -- is
therefore up to 64 ahead of its receiver after **every reboot**, and nothing in
the protocol tells the receiver. Every write is refused until the receiver
climbs past, and refused in silence, because §4.2 acknowledges before
validating. It was reproduced twice from nothing more exotic than a reflash
(D-078 fault 1, then again in D-079, where one press of the resynchronise button
turned 100.8 -> 99.5 lx into 101.2 -> 596.5 lx).

The two alternatives are both worse. A button the user has to find, after a
failure they cannot see, is not a remedy. Persisting the counter on every write
is one flash erase-write per command on a coin cell.

### What it costs a device that does not offer it

Nothing it can notice: the read finds no characteristic, the cached GATT table
is dropped in case that is what was hiding it (D-012), and the clock seed of
D-064 stands. The price is one short connection per configured encrypted device
per Home Assistant restart. Plain devices are never asked at all.

### What was missing, and is no longer

The parsing of a report had five tests; **the coordinator's own path had none**,
because the fake GATT client only understood a characteristic object and that
path passes a UUID string. Turning a code path on by default without a test
through it is how D-078 happened. Now covered: the counter is adopted strictly
above what the device reports and the mark persisted; a device without the
characteristic is left exactly as it was; a plain device spends no connection
finding out; and a replayed report leaves the counter alone rather than walking
it backwards, which is the one direction §5.3 forbids.

`espruino/examples/encrypted-light.js` now sets `counterReport: true`, so the
bench's sealed example offers what the receiver asks for.

### Validated on hardware, and it took two goes

First attempt, with the flag on and the device offering the report: **the sealed
loop still failed** (100.0 -> 100.0 lx). The cause was ours and is the same
disease as D-012: a device that has just gained the characteristic is exactly a
device whose GATT table changed, so the cached copy Home Assistant held did not
have it. The code dropped the cache and returned -- meaning the one connection
the receiver spends was always the one that could not succeed, and on a device
whose firmware changes, that is every time. **The feature did nothing at all the
first time it was ever needed.** It now looks again behind a freshly dropped
table, and that second look is the useful one.

With the retry, the acceptance test is unambiguous. Device reflashed (so it
resumes ahead) and Home Assistant restarted (so its table is stale), then the
sealed loop with **no button pressed and no reload**:

```
illuminance before  95.29 lx
illuminance lit    598.70 lx
illuminance after   98.29 lx     PASS
```

### What it does not close, measured rather than assumed

Asking happens at setup. **A device that restarts while Home Assistant keeps
running is still not noticed**, and the failure is still silent:

```
(reflash the device; Home Assistant NOT restarted)
FAIL: 99 -> 100 -> 97 lx
```

A reload fixed it (103 -> 598 -> 102 lx), as does the button. So D-080 closes the
restart case and leaves the live-reboot case open.

**It is not obvious that a receiver can close it.** Every signal available today
is unreliable: a reflash takes seconds, so Home Assistant never marks the device
unavailable; the packet id is one byte and wraps constantly; and the advertising
counter's forward jump on resume is the size of whatever stride that particular
firmware chose. A refused write cannot be seen at all, because §4.2 acknowledges
before validating. Which means the honest answers are protocol-shaped -- a reboot
indicator in the advertising, or a receiver that asks once per write session --
and rule 2 puts both with the owner and Gordon rather than here. Raised in the
draft for Gordon; **nothing invented in the code.**

While it is open, the remedy is the button of D-072, and the user has to be told
it exists -- `docs/home-assistant-install.md` now says so, and no longer claims
an automatic resynchronisation after two failures. There never was one:
`resynchronise()` has exactly one caller, and it is the button.

## D-081 -- a status survey, and the five things it found  [DECISION, ruled]

**Status:** 2026-10-03. An independent survey was asked where the project
actually stands against §7's phases. The useful part was not the status; it was
that reading the two implementations side by side found a defect neither
suite could see.

### Fault -- `0x3B command` was offered by the receiver and impossible on the device

`PLATFORMS.md` said *"`0x3B command` **is offered**, which version 1 could not
do"*, and the receiver does offer it: five buttons, encoding a bare opcode as
`<0><opcode>` and a stepped one as `<1><opcode><step>`.

The device could accept **neither**. Its framing is
`<argument length, low 5 bits><opcode><arguments>`, which is neither a fixed
width nor BTHome's ordinary length byte, and the module had only those two
shapes. Measured before the fix:

```
{id:0x3B, variable:true} + [3B 01 03 01] -> trailing_bytes
{id:0x3B, variable:true} + [3B 00 01]    -> trailing_bytes
{id:0x3B, length:2}      + [3B 01 03 01] -> trailing_bytes
```

So **no declaration existed** that made a command writable: `variable` refused
everything, and a fixed length refused whichever shape it was not. The module
now knows the framing from the object ID alone -- `{id:0x3B, set:...}`, no
length, because the length is the specification's to decide -- and reads only
the low five bits, BTHome reserving the upper three.

**Why neither suite saw it.** Each tested its own side against its own
expectations: the receiver's five buttons encode correctly, and the device
parses correctly everything it was asked about. Nothing made them meet, because
the shared fixtures had no command in them. There is one now
(`writable-command`, two writes of different lengths through one entry), and
the JS fixture test no longer derives a command's length from the write it is
about to parse -- doing that handed the parser the answer.

### Drift -- the signed-object table was three ids behind

`SIGNED_IDS` in the module is a hand-kept copy of `bthome-ble`'s, and `0x59`,
`0x5A`, `0x5B` had been added upstream without it: every negative value of
those types would decode as a large positive one. Invisible because the
upstream `BTHome` module has no type name reaching them, so only a device
declaring one by raw id would have met it.

Completed, and `tools/tests/test_signed_ids.py` now reads the table out of the
JavaScript and compares it with the library both ways. The Python side avoids
this class of bug by never copying the table; the JavaScript cannot import it,
so the next best thing is a test that fails when the copy falls behind.

### Documentation -- a correction that was wrong twice

`PLATFORMS.md` carried *"Corrected 2026-09-23"*, attributing its object counts
to `bthome-ble` 3.9.2 and stating that the metadata objects `0xF0`-`0xF2` *"are
not in the library"*. Recounted:

| library | objects | `0xF0`-`0xF2` |
|---|---|---|
| 3.22.1 (integration) | 92 | absent |
| 3.24.0 (tools) | 95 | **present** |

The counts were right for 3.22.1, not 3.9.2; and the ids were added later
rather than never present, so the earlier total of 95 had been right for a
library newer than the one it named. This is the third instance of D-070's
disease -- prose is not tested -- and the second where the *correction* was the
error.

### Stale markers

A `[DECISION]` marker claims someone still has to choose. Found claiming it
falsely: D-070's own heading, ten days after §4.4 was settled by D-073;
`PLATFORMS.md` heading a question `Open:` that Gordon had ruled out of scope;
and five in the working document for mechanisms version 2 deleted. All now
carry their disposition, and `tools/tests/test_stale_markers.py` requires every
marker outside this archive to say what became of it or be listed as genuinely
open -- which is two: the plaintext-downgrade policy, and the markers' own
definition.

**And the working document itself.** `CLAUDE.md` names it the source of truth
while its §3 and §7 describe version 1 -- same-packet rule, write-all, no-op
conventions, confirmation by advertising, all deleted. Rewriting it is the
owner's; until then it opens with a warning naming `PROTOCOL.md` instead, and a
test keeps the warning there.

### Ruled: battery is out of scope

The dossier had carried *"the experiment to run before submitting"* since
D-055. The owner's ruling: *"laisse tomber la mesure de consommation, ce n'est
pas le role de ce module"*.

And on reflection that is the stronger answer, not a concession. A BTHome
sensor already chooses its advertising interval; a writable one chooses the
same way, and the downlink neither raises it nor needs it raised, because the
idle interval does not set command latency (D-024, D-060). What the module adds
is bounded, configurable and only after someone connected: 100 ms for 30 s. A
figure for one coin cell would describe that board's advertising budget. The
objection is now answered in the dossier by argument, and says so rather than
implying a measurement exists.

### What the survey did not change

`raw` `0x54` is reported `offered` by the receiver and built by no platform, so
a device declaring it gets no entity and no diagnostic. **Left alone by the
owner's ruling**, and recorded here rather than silently: it is a cosmetic
inconsistency in one method's return value, not a path anything takes.

### And the CI gained the two checks the receiving ends run

`hassfest` and `hacs/action`, so a submission fails here rather than on
someone else's pull request. Adding hassfest immediately found the manifest's
keys unsorted -- `bluetooth` after `name` instead of first -- which is what
that check exists for. Neither could be run locally; the first CI run is the
proof, not this entry.

## D-082 -- align the secure mode on core `bthome`, line by line  [DECISION, ruled]

**Status:** 2026-10-05. The owner's instruction: *"vois ce que tu peux faire
pour t'aligner au maximum sur bthome actuel sans casser de mecanismes lies a
bthome-writable. Notre objectif etant l'acceptation de notre modification par
les reviewer bthome."* Prompted by a real incident, below.

### The incident that started it

The owner noticed the Puck's illuminance no longer moved in Home Assistant
while the LED plainly lit. Neither the sensor nor our integration was at
fault: core `bthome`'s own config entry for that device held **no bindkey**,
because the entry predated the device being reflashed encrypted. Its sensor
was frozen on its last plaintext reading -- `97.87` -- and stayed *available*,
because availability follows advertising presence and the device was still
advertising.

Core `bthome` had done the right thing: a reauthentication flow was waiting,
`bthome get_encryption_key reauth`. **Ours would not have raised one.** That is
what the comparison then turned up systematically.

### Identical before this, and verified so

| | `bthome_ble.parser` | us |
|---|---|---|
| nonce | `mac[6] || D2FC || device-info[1] || counter u32 LE` | identical |
| device-info byte | as transmitted (`_get_adv_info`) | as transmitted (D-068) |
| nonce MAC | the packet's when the flag says so (`get_mac_readable`) | `nonce_address()` ~~same rule~~ **this was false when written: the MAC was read as transmitted and theirs is reversed. Fixed in D-083, and now pinned against `BTHomeData.get_nonce()` rather than asserted** |
| framing | `ciphertext || counter || MIC[4]` | identical |
| key | 16 bytes, 32 hex characters | identical |

Our writes and reads reuse that construction with a different device-info
value in the nonce (`0xFF`, `0xFE`), which is the extension itself and touches
nothing on BTHome's advertising path.

### Four things adopted

**1. A reauthentication flow.** The gap, and the one a reviewer would have
found first, because `reauth` is the convention for a credential that stopped
working. Core raises it after **two** failures -- *"we only ask for
reautentification after the decryption has failed twice"* -- and so do we, for
their reason: one failure is a stray packet, and a flow raised for one teaches
the user to dismiss them. We previously logged a warning and went quiet, which
is this session's recurring failure shape (D-078, D-079, D-080) in a fourth
place.

The flow carries the advertisement that would not open, as core carries its
whole `DeviceData` and reads `last_service_info` off it. Without that the first
implementation aborted on `not_on_the_air`, because a notification answered an
hour later finds the device quiet -- caught by the test, not by reasoning.

**2. The advertising replay check**, copied rather than invented, thresholds
included: refuse a counter that has not increased, *unless* the key has never
opened anything (nothing to compare against) or the new value is below 100 (a
wrap, or a battery change). We had no check at all. The impact was small -- a
replayed advertisement reasserts a declaration, not a command -- but a packet
this integration acts on should be one core `bthome` would have shown the user.

**3. `sleepy_device`**, their key name and their rule: `sleepy_device or
super().available`. A trigger-based device is not absent between its events,
and it is persisted in the config entry so its controls are available straight
after a restart rather than hours later. Same literal string, so a device
configured in both integrations reads the same in both.

**4. Their vocabulary.** The key step is `get_encryption_key`, not `bindkey`;
the errors are `expected_32_characters` and `decryption_failed`, in core's own
wording, and they sit on the `bindkey` field rather than on `base`; the field
is `vol.All(str, vol.Strip)`. None of it changes behaviour. All of it means a
reviewer reads their own code.

### Kept, and why

`async_step_reconfigure` (D-079) has no counterpart in core. It stays: reauth
answers *the key stopped working*, reconfigure answers *I want to change or
remove the key*, and only the second can clear a key from a device that went
back to advertising in clear. It is a superset, not a divergence.

Our config flow also scans with `connectable=True` where core passes `False`.
Deliberate: core only listens, we have to connect.

### Still divergent, and not ours to close

**Two integrations, two copies of one key, with nothing linking them** -- which
is exactly what bit the owner. No amount of alignment fixes it from here; a
merge into core `bthome` does. It belongs in the dossier as an argument *for*
the merge rather than as a defect.

**We are not a `PassiveBluetoothProcessorCoordinator`.** Core builds on that
helper; we hold our own coordinator because we also connect, write, read back
and queue. Converting is a structural change with no behavioural gain, and it
would be better done as part of a merge than before one. Recorded, not
attempted (and it is D-070's open note, still open).

### Verified on hardware, and it took a detour

The reproduction is the incident itself: reflash the Puck with a **different**
bindkey, leave the receiver's alone.

```
FLOW step='get_encryption_key' source='reauth' entry=01M3VJN3PG6BYYD8KB0WDWSZWZ
wrong key  -> form get_encryption_key {'bindkey': 'decryption_failed'}
right key  -> abort reauth_successful
sealed loop -> PASS: 108 -> 602 -> 111 lx
```

Exercised twice, because putting the original key back on the device raises it
again from the other side. The replay check appeared on hardware unprompted:
four duplicate packets skipped, *"the new encryption counter (12000229) is not
larger than the previous value (12000229)"* -- the local adapter delivering the
same advertisement twice, which is exactly what it is for.

### Two things the detour taught

**`/api/error_log` returns 404 on this installation, and nothing writes a log
file to `/config`.** Every *"no errors in the log"* in this session's earlier
entries rested on a 404 and was worth nothing. The log is reachable at the
`system_log/list` WebSocket command, which also carries tracebacks. The first
attempt at this validation failed and explained nothing because of it.

**And the first failure was the bench, not the code.** `system_log` showed the
Pi's adapter wedged -- *"Failed to connect after 10 attempt(s)"*,
*"bluetooth_auto_recovery: Could not reset the power state of hci0"*, *"last
advertisement 65s ago"* -- so no advertisement reached the coordinator during
the window, and nothing could have been counted. Core `bthome`'s flow, which I
took as proof the packets were arriving, was a leftover from the owner's own
incident an hour earlier. Reading a stale flow as live evidence cost most of
the detour.

### And a real defect, found by the crash it caused

`system_log` carried an unretrieved task exception:

```
File "/config/custom_components/bthome_writable/coordinator.py", line 778,
  in async_sync_write_counter
...  in split_sealed
    raise ProtocolError(f"{len(payload)} bytes is shorter than the framing...")
```

`open_counter_report` promises *"or None if the report is not this one's"*, and
every caller treats None as *"could not be opened"*. A payload **shorter than
the framing** did not return None: `split_sealed` raised, through two openers,
and killed the background task D-080 had just made run by default. A device can
answer anything, so that is wire data rather than a programming error, and
`_open` now returns None for it. Four occurrences before the fix, none after.

### Where the number came from

Everything above was read out of
`homeassistant/components/bthome/{__init__,config_flow,coordinator,const,strings}`
and `bthome_ble/parser.py` as installed in this repo's own test environment,
rather than from memory of them.

## D-083 -- an independent audit, and the reversed MAC it found  [DECISION, ruled]

**Status:** 2026-10-05. The owner asked for an analysis of bthome-writable by
a neutral agent: bugs, and consistency with official BTHome. It was given the
installed `bthome-ble` and the installed core `bthome` to read, told to verify
before asserting, and told explicitly to treat **this file** as a claim to
check rather than as evidence. It found something ten days of our own work,
two earlier reviews and 648 passing tests had not.

### Fault 1 -- the nonce was built from the MAC backwards  [fixed]

The in-packet MAC of a BTHome v2 advertisement travels **least-significant
byte first**. `bthome_ble.parser.BTHomeData._get_mac` does
`to_mac(bthome_mac_reversed[::-1])`. `nonce_address()` returned `payload[1:7]`
as transmitted. Verified here before the finding was accepted:

```
bthome-ble reads the MAC : A4:C1:38:8E:1F:2B
we read the MAC          : 2B:1F:8E:38:C1:A4
nonce bthome-ble : a4c1388e1f2bd2fc430b000000
nonce ours       : 2b1f8e38c1a4d2fc430b000000
```

Any device setting the MAC-included flag -- legal, and readable by core
`bthome` throughout -- was **unusable**, and since D-082 it also raised a
reauthentication flow telling the user their correct key was wrong. The
reference firmware clears the flag, which is why no bench caught it.

**Three places were wrong, not one.** The code; a test that asserted the
mistake, so the suite defended it; and this file, where D-082's comparison
table said *"same rule"*. A test written from the same misunderstanding as the
code it tests is worth less than no test: it turns a bug into a requirement.

**So the guard is now an oracle rather than an expectation.**
`test_our_nonce_is_the_nonce_bthome_ble_builds` compares our nonce with
`BTHomeData.get_nonce()` for both states of the flag and for a device whose
advertised address differs from the one it transmits; a second test does the
same for the other two things read out of that byte. An encrypted device is
readable exactly when the receiver agrees with that library, so the library is
the only thing worth asserting against. Everything hand-written here was
hand-written by whoever misunderstood the format.

### Fault 2 -- a read that did not authenticate counted as a success  [fixed]

`async_read_all` returned `True` as soon as the *connection* succeeded, however
many entries then failed to authenticate or decode. `_read_loop` took that as
permission to mark the settings revision read, so a refused entry stayed stale
until the revision moved again -- for a setpoint nobody touches twice, for
ever. §3.2 exists to prevent exactly that, defeated by its own success check.
And `_revision_read`'s docstring claimed the opposite: *"Moves only when a read
succeeds."*

It now returns `not failed`, a partially-read device keeps the entries that did
answer, and two tests pin both directions so the fix cannot become *always*
return False.

### Fault 3 -- §5.6 did not exist  [fixed, and needs the owner's eye]

Both implementations ship the counter report, D-080 made the receiver ask for
it **by default**, and `PROTOCOL.md` contained no mention of it: zero hits for
`2FAA1000`, "counter report" or "challenge". For a project whose ask is an ID
reservation, the normative document did not describe the protocol the code
speaks. The mechanism was agreed with Gordon in D-075/D-077; the text was
simply never written.

Written now as §5.6, optional throughout, with the exchange, the reason the
challenge is there, and five MUST/SHOULD requirements. The document is bumped
to **2.0-draft.7** and both generators with it. §9 says plainly that Gordon has
ruled on its characteristic number and not on whether it belongs in the
document. **The owner should read §5.6 before it goes to him.**

### Fault 4 -- the dependency pins are mutually unsatisfiable  [partly fixed]

Measured, not argued:

```
HA 2025.1.4 : core bthome requires bthome-ble==3.9.1
us          : bthome-ble>=3.22.1
hacs.json   : homeassistant 2025.1.0
```

Two integrations with incompatible pins on one instance reinstall each other's
library on every restart, and whichever module is on disk first is what both
then run against. Our floor is load-bearing: without `0x65` in `MEAS_TYPES` the
object walk stops at the settings revision and the declaration behind it
disappears (D-005).

The declared minimum was therefore a false promise, and is now **2026.7.0** --
the version where the two have actually been measured coexisting, on this
bench. `docs/home-assistant-install.md` says why, and
`tools/tests/test_library_floor.py` plus a companion in the HA suite now pin
the reason, which until today was two steps removed from the number and so
read like caution.

**Still open, and the owner's.** The oldest Home Assistant that works is
probably older than 2026.7 and nobody has established which. Two other routes
exist and both are packaging policy rather than correctness: carry our own
`0x65` length so the floor can drop to core's pin, or declare no `bthome-ble`
requirement at all and use whatever core `bthome` installed. Note also that
the test environment pins 2025.1.4, so the suites no longer run against the
version we claim to support -- they still prove the logic, they just do not
prove the floor.

### Fault 5 -- a control outlived its layout and still wrote  [fixed]

New firmware turns entry 1 from a light into a text. Nothing removes the
entities built for the old layout, so the stale switch stayed operable: it
handed its value to the **new** entry's encoder and produced `53 01`, a text
object claiming one character and carrying none. §4.2 acknowledged it before
the device refused it, so Home Assistant reported success and showed the switch
as on.

`still_declared(number, object_id)` is the device's own desync guard, on the
receiving side. Such a control is unavailable -- already enough for the
ordinary path, since Home Assistant drops a service call aimed at an
unavailable entity -- and the write path refuses as well, for any caller that
does not go through entity extraction. Both layers are tested.

The existing layout-change test only ever changed the *number* of entries,
which is why this went unseen. There is now one that changes a **type**.

### Recorded, not fixed

Kept so none of it is lost. Nothing below was in the owner's list.

| # | Finding | Note |
|---|---|---|
| 6 | The read and flush tasks use `hass.async_create_task` rather than `entry.async_create_background_task`, so they outlive an unload -- a reload can have two coordinators connecting to a one-central device. Home Assistant's lingering-task assertion would catch it, but `ha/tests/conftest.py` overrides `verify_cleanup` to a bare `yield` | Real, and the overridden fixture is why the suite is silent |
| 7 | `_check_mtu` does none of what its docstring claims (*"refused outright rather than split"*): it logs once below 64, a floor §4.4 deliberately dropped, and a 40-character text write goes out unchecked while the entity advertises `native_max = 255` | Prose contradicting code, the D-070 disease again |
| 8 | `raw` `0x54` is reported `offered` and no platform builds it: the confirm step would promise one writable object and setup create nothing | Left alone by the owner's ruling (D-081) |
| 9 | `CONF_MAX_CONNECTIONS` is read from options no options flow can set, and `connection_semaphore()` keys by limit *value*, so two entries with different limits get two semaphores -- not the process-wide cap the comment claims | Two defects in one knob |
| 10 | Numbers carry a unit and no `device_class`, so no conversion for a Fahrenheit user; entity names are hardcoded English with no `entity:` section in `strings.json` | Core review would block on this |
| 11 | `async_sync_write_counter` sets `self._counter = reported + 1` unconditionally. A command issued during the setup window is sealed with the clock seed (~1.76e9); the sync then drops the counter to ~1 and every later write is behind what the device just accepted. `max(self._counter, reported + 1)` closes it | **Fixed 2026-10-06**: the adoption is skipped when `reported + 1` is not ahead of the counter we hold, which is the only direction §5.3 allows. In the case it exists for -- a receiver behind a device that restarted ahead -- `reported + 1` is larger and wins, so the guard costs nothing where it is needed. Guarded by `test_asking_never_moves_the_counter_backwards` |
| 12 | Clock seeding leaves the device's acceptance window after 2038-01-19: once `time.time() > 2**31` a seeded receiver is *behind* in circular terms and every write is refused, with the resync button unable to help | Suspected |
| 13 | The Espruino advertising fallback publishes `[info, 0x00, pid]` -- for a keyed device `info` is `0x41`, "encrypted", over an unsealed body | **Fixed 2026-10-07** (D-088): sealed when a key is set, and the harness can now refuse a packet so the fallback is actually executed |
| 14 | The connect and disconnect handlers are registered on every `setup()` with no removal; `goFast()` is the connect handler and can throw `advertising_rejected` into it unguarded, where `handleWrite` guards the same case | **Fixed 2026-10-07** (D-088): subscribed once per module load, both handlers guarded, and the harness now counts subscriptions |
| 15 | The receiver never checks the BTHome version bits (5-7); `bthome-ble` refuses anything that is not version 2, so a future-version packet is parsed here and dropped there. And `0x50` (timestamp) classifies as numeric, so it would be offered as a 0-4294967295 number box | Suspected |

### On consistency with BTHome, which was the other half of the question

The verdict was that the protocol work is idiomatic and well argued -- `0xFF`
last, values as BTHome objects byte for byte, `0x65` used for what it was made
for, the direction byte in the nonce *"a genuinely elegant divergence that is
stated and justified"* -- and that the pushback would be elsewhere:

**We re-implement what `bthome-ble` owns.** Advertising decryption, the replay
check, the device-info flags, the object walk. Only the `0xFF` offset genuinely
needs local code. That is contrary to **our own rule 3**, and it is the direct
cause of fault 1.

Which is the lesson of this entry. D-082 aligned the *vocabulary* and the
*policies* a day earlier and left in place the duplication that produces the
bugs: the alignment done then was the visible one, not the deep one.
`BTHomeData` has a public surface -- `get_nonce`, `get_encrypted_payload`,
`get_mic`, `get_associated_data`, `get_mac_readable`, `is_sleepy_device` -- so
delegating the whole advertising path and keeping only the declaration walk is
available without touching a private method. **Not done here**: it is a
restructuring with no behavioural gain now that the oracle guards exist, and it
belongs with a merge rather than before one. Recorded as the shape of the real
fix.

### What this says about the method

Three independent reviews have each found something the previous two missed,
and this one found the worst by reading the *library* rather than the code. The
pattern across D-078, D-079, D-080, D-081 and this entry is one failure shape:
**§4.2 acknowledges before validating, so every disagreement in this protocol is
silent.** Faults 1, 2 and 5 are all that shape. A guard worth having compares
us with something outside the project -- the library, the device, a light
sensor -- because a test written from our own understanding shares our
misunderstandings, and fault 1 is what that costs.

## D-084 -- the documentation audit: the spec contradicted itself  [DECISION, ruled]

**Status:** 2026-10-05. The owner asked for the whole repository's
documentation to be brought up to date. A second neutral agent checked every
factual claim in every document against the code, under the same rules as
D-083: verify, do not trust; report, do not repair.

### The one that matters -- §2.1 was contradicted by every illustration of it

D-073 put a count byte in the declaration, agreed with Gordon. The normative
rule was updated. **Every illustration of it was not**: all four worked
examples of §8, the inline example in §2.2, one more in prose in §2.3, the
size arithmetic in §2.4, the hardware-test procedure a tester compares real
bytes against, and the figure offered for the Espruino discussion.

```
was:  40 00 09 01 61 FF 1E            is:  40 00 09 01 61 FF 01 1E
was:  40 00 09 FF 1E 1E 53            is:  40 00 09 FF 03 1E 1E 53
was:  the declaration costs 1 + n     is:  2 + n
```

So the document that asks BTHome to reserve an object ID taught its format
wrongly in six places for twelve days, while `spec/advertising-fixtures.json`
-- generated from the implementations, and normative by rule 7 -- carried the
count byte the whole time. 648 tests passed throughout, because no test read
the specification.

**`tools/tests/test_spec_examples.py` now reads it.** Each §8 example is
compared with the fixture it illustrates, byte for byte, and a second check
walks the whole document for any declaration whose count does not match the
object IDs after it. Written as a function rather than inline so the checker
itself is exercised against the strings the document used to contain -- the
first draft of it missed `... FF 1E` at the end of a line, which is exactly
the shape of the historical mistake, and a guard that does not catch the bug
it was written for is worse than none. It then found a sixth instance nobody
had reported, `FF 57` in §2.3.

### Two documents still taught version 1, one of them to agents

**`CLAUDE.md`** named `SPEC-WORKING-DOCUMENT.md` as the source of truth and
told every session to start by re-reading its §3 -- the abandoned protocol.
Its own one-line description of the project was version 1 too: *"writes new
values ... to a single GATT characteristic ... the refreshed advertising is
the confirmation"*. Both of those are the opposite of version 2. An agent
following those instructions would have implemented the wrong protocol, and
the only reason none did is that the working document's banner (added in
D-081) contradicted the file pointing at it.

**`docs/discussion-status-2026-09-16.md`** described the bitmask, the
write-all payload and advertising-as-confirmation as current, with no banner.
It has one now, like `docs/first-use-case.md`.

### A SHOULD the reference receiver deliberately disobeys

§4.2 said *"Several writes to one device SHOULD share a connection."* D-059 is
the owner's ruling that it must not, and D-060 measured why: a second command
sat behind the first for 1.5 s. The spec kept the old SHOULD for six weeks
after the ruling that reversed it. It now states one command per connection,
and says what the earlier draft asked.

### Commands that do not run, and figures that disagree

| Where | What was wrong |
|---|---|
| `docs/walkthrough.md` | `tools.bthome_write --payload 1e01` -- no `python -m`, and `--address` is required |
| `docs/first-use-case.md` | `python -m tools.reject_matrix` without the required `--address` |
| `espruino/HARDWARE-TEST.md` | `reject_matrix` after a setup that installs `single-light.js`, whose state is `light`, while the tool defaults to `lamp.on` -- it would report a failure on a correct device |
| `README.md` | POSIX venv paths in a Windows checkout, and a pip line naming `bthome-ble` again after the paragraph above it warns that doing so causes the version clash |
| `docs/shared-bench.md` and others | **no document mentioned `HA_URL` or `HA_TOKEN`**, which four tools require and fail without |
| `docs/measurements.md` | *"Every tool above takes `--address`"* -- two of them take `--device` |
| `docs/espruino-quickstart.md` | the encrypted bundle called *self-contained* still `require`s `AESCCM`, a repo-local module the Web IDE cannot fetch: pasting it gives a device that advertises and throws on its first seal |

Numbers that disagreed with their own evidence: the connect-time multiples
(1.8× against tables whose minima are 2.0× and 1.9×), the first-command
latency in the walkthrough (five to seven seconds against a baseline median of
1.7 s -- the ninth decile quoted as the typical case), the three-light
declaration (4 bytes, in the figure and in the measurements, against the 5 the
same paragraph derives), `PLATFORMS.md`'s object counts still attributed to
the library version the file itself says was the wrong answer, and the object
budget stated as 7-22 when D-049 had measured 5.

### Test counts: removed rather than guarded

`docs/regression.md` and `ha/HARDWARE-TEST.md` both stated exact suite sizes
and all four numbers were wrong. They are gone. A count in prose drifts on
every test added, and the only cheap guard would have to collect from two
virtualenvs that cannot import each other. **A number nothing checks is a
number that is wrong**, so the claim was deleted instead of corrected -- what
mattered in that sentence was never the count.

### Undocumented, now documented

- **`counterReport`** was absent from the module's own Options list and from
  the quickstart, while D-080 made Home Assistant ask for it by default. A
  reader following the quickstart built a device that could not answer.
- **The reauthentication flow** (D-082) was not mentioned: the install guide
  described Reconfigure but never said Home Assistant asks on its own.
- Two of the eight examples appeared in no document.

### And one more claim the code made and did not honour

`MIN_MTU = 64`, logged as *"the protocol asks for 64"*, twelve days after
§4.4 dropped that floor (D-073) -- and `_check_mtu`'s docstring said a large
write *"is refused outright"* when the function only writes a debug line.
Renamed `COMFORTABLE_MTU`, with both the message and the docstring saying what
it actually is: the size above which anything this protocol sends certainly
fits, and a note in the log rather than a refusal.

### What this says about the method

Every fault here is the same one as D-083's, moved one layer out: **prose is
not tested, so it drifts in the direction nobody looks.** The pattern is
sharpest in the declaration count byte -- the code was changed, the generated
contract was regenerated, three test suites went on passing, and the document
that teaches the format stayed wrong, because nothing in the project read it.

The guards that work are the ones that compare a claim with something outside
the claim: the §8 examples against the fixtures, `SIGNED_IDS` against the
library (D-081), the nonce against `BTHomeData.get_nonce()` (D-083). The
guards that do not exist are for prose that describes behaviour, and that is
still most of `docs/`. Three audits have each found a documentation fault the
previous two missed; the only durable answer is fewer unverifiable claims,
which is why the test counts were deleted rather than fixed.

## D-085 -- the two HACS checks this repository cannot pass yet  [DECISION, ruled]

**Status:** 2026-10-06. The validation job added in D-081 went red on its
first run and stayed red, which is what it was for. `hassfest` passed --
including the manifest key order it had just been given -- and the HACS action
reported two things, neither of them in the code:

- **`brands`**: the domain is not registered in `home-assistant/brands`.
  Nothing inside this repository can satisfy that; it is a pull request there,
  task T4.3.
- **`topics`**: the GitHub repository has no topics. A settings field, not a
  file.

Both are release work rather than defects. The owner's ruling: ignore both for
now -- *"ignore la en attendant, mais assure-toi qu'on ne va pas l'oublier sur
le long terme"*.

### Why an ignore needed more than a comment

A permanently red tick teaches people to stop reading ticks, so leaving it was
worse than ignoring it. But an ignore with a comment beside it is exactly the
shape of thing this project keeps finding rotted: D-084 found five `[DECISION]`
markers outliving their rulings, a `SHOULD` outliving the decision that
reversed it, and four test counts nobody rechecked. A note that says *"remove
this when the brands PR lands"* is a note that will be read once, by whoever
wrote it.

### So the exemption checks whether it is still deserved

A step in the same job asks, on every run, whether either ignored check could
now pass, and **fails the build when one could**, naming the word to delete:

- the repository's topics, from the GitHub API with the run's own token;
- `custom_integrations/<domain>/icon.png` in `home-assistant/brands`, with the
  domain read out of `manifest.json` so it cannot drift from the thing being
  registered.

It never fails for being unable to answer -- a rate-limited API or a network
blip prints a notice and passes. The only red it can produce is the one worth
acting on, which is the test every guard in this project has to meet: a guard
that cries wolf gets disabled, and a guard nobody can act on is noise.

Verified before pushing, by running each branch of the shell against fabricated
answers: `topics=0, brands=404` (today) exits 0; any state where an exemption
has become unnecessary exits 1; an unreadable answer exits 0.

The same two items are now in the dossier's pre-submission list, because a
mechanism that lives only in CI is invisible to whoever is deciding whether to
submit.

### And a claim corrected in passing

The comment above that job said the HACS action was pinned. It is not: the tag
selects a wrapper that runs a Docker image tagged `main`, and `hassfest`
publishes only `master`. Both deliberately track what the receiving end
currently requires -- which is the point of running them, and also means either
can go red without this repository having changed.

## D-086 -- a refused write will say so  [DECISION, agreed with Gordon]

**Status:** 2026-10-06, agreed in espruino#8024. Gordon raised seven points on
the counter report; the reply addressed each and he assented to all of it. A
thumbs-up rather than a line-by-line review, so this records the direction
agreed, not a detailed specification review.

### What was agreed

**Espruino will be able to fail a write with an ATT error.** His words: that
Espruino does not allow it today is not a reason for a write with acknowledgement
not to fail when the counter is wrong.

**This needs nothing new from the protocol.** §4.2 has said since draft.1 that a
device SHOULD reject a write with an ATT error where its platform allows it, and
names Espruino as the exception. Lifting the limitation makes an existing SHOULD
start being honoured. The receiver needs no change either: a failed GATT write
already raises through `bleak` and reaches the user as an error (D-064).

**And then a refused write triggers the counter report**, which was Gordon's own
suggestion: a wrong counter means a restarted device, so ask it on the next
write. That is the answer to D-080's open question -- better than either option
put to him, because it needs no new bit in the advertising and no new SHOULD
about when to ask.

### What was declined, and why

He offered `0xFF` inside the declaration's own list as an error marker. Declined:
**the list is positional.** Entries are numbered from 1 in the order they appear
and that order is the mapping to characteristic numbers (§4.1), so a marker that
is not an entry breaks it.

`0x26` (BTHome's `problem` binary sensor, one byte -- a real object, checked
against `bthome-ble`) is kept as a documented fallback for platforms that cannot
fail a write, not as the primary signal: it is device-wide rather than bound to
the write that failed, it costs advertising bytes, and a receiver can miss the
packet.

`Receiver` stays as the word for the central, with a line in §1 saying so -- it
is BTHome's own term and renaming it would make this document disagree with the
one it extends. The counter persistence MUST stays, because the counter report
is optional and a device may not offer it.

### Nothing to implement yet, and that is deliberate

The work is Espruino's first. Until a write can fail, a failed write means an
unreachable device or a connection slot taken, and asking for the counter in
those cases spends a connection for nothing. So:

- **Espruino**, Gordon: let a write characteristic reject with an ATT error.
- **This module**, then: return that error from the counter check and the desync
  guard, which both currently throw after the stack has already answered.
- **The receiver**, then: re-ask the counter on a refused write rather than once
  at set-up, which also makes `ALLOW_COUNTER_SYNC` (D-080) a cheaper default.
- **§4.2**, then: drop the parenthetical naming Espruino as unable.

An open question nobody has raised yet: a receiver has to tell *this write was
refused for its counter* from *this write was refused for its contents*, or it
will re-ask the counter after every malformed write. Whether that is a distinct
ATT error code or a convention is for when the firmware exists.

### Why this one matters more than its size

§4.2 acknowledging before validating is the single cause behind D-078, D-079,
D-080 and two of D-083's three faults: every disagreement in this protocol is
currently silent, so each one had to be found by a bench rather than reported by
a device. This closes the class, not an instance.

## D-087 -- the first outside tester, and the bug only they could see  [HW]

**Status:** 2026-10-06. @enaon ran it on their own installation and posted
what happened. This is the second site the dossier has been asking for since
D-055, and it took one afternoon to find something three independent reviews,
648 tests and a month of bench work had not.

Their setup, and none of it is ours: an RPi4b running OpenWrt, Home Assistant
in podman, **six ESPHome proxies** and the local BlueZ adapter. It worked --
*"seems to be working fine, both using local BT and the proxies"* -- with two
observations.

### What they saw

> every so often, I can see that once I call changed(), the HA connects more
> than once, 2 or 3 times, it gets the reading on the first try, but connects
> again

Exactly right, and two separate faults underneath it.

**One: the re-read loop continued on the wrong condition.** `_read_loop`
looped while a `_read_again` flag was set, and *any* advertisement arriving
during the read set it. A device advertises every second or so and a read
takes a connection, so an ordinary read almost always had an advertisement
land inside it. The condition that actually means "there is newer state to
fetch" is the settings revision having moved past the one just read, and that
is what the loop tests now.

**Two, and the one that explains "2 or 3": the guard was re-entrant.**

```python
if self._read_task is not None and not self._read_task.done():
    return
self._read_task = self.hass.async_create_task(self._read_loop())
```

`async_create_task` starts the coroutine **eagerly**, so `_read_loop` is
already running while `self._read_task` still refers to the previous,
finished task. An advertisement handled in that window -- and these arrive
from a callback, synchronously -- found no read in progress and started
another one. Instrumented rather than reasoned about: three consecutive
`running=False` with the revision already advertised and not yet read.

The guard is now a plain flag set *before* the task is created, cleared in a
`finally`. Six proxies make the symptom worse because they make
advertisements arrive more often, which is why this site saw it and ours did
not.

### Why no test caught it

`test_the_same_settings_revision_does_not_read_again` pushes its
advertisement **after** the read has settled. The whole fault lives in the
window *during* the read, and nothing exercised that window. The new test
pushes from inside `read_gatt_char`, so the timing is the device's rather than
one the test arranged, and asserts one connection per revision.

### The other observation, which is the design

> The BTH writable extension does not get the battery advertized, I have to
> use the normal BTH extension to get it

Working as intended, and a documentation failure rather than a protocol one.
This integration adds **controls only**; sensors keep coming from core
`bthome`, and both are meant to be set up on the same device. Reimplementing
the sensor side here would be a second answer to a question Home Assistant has
already answered (rule 3).

`docs/home-assistant-install.md` said the entities *land on the same card as
the sensors core BTHome created*, which assumes the reader already knows both
are needed. It now says so first, in a sentence -- together with the seam that
follows from it: an encrypted device needs its bindkey typed into both
integrations, with nothing linking them (D-082), which is an argument for
merging rather than a defect to fix from outside.

### What this says about the method

Both faults are timing, and timing is what a second site buys. The bench here
has one adapter and one proxy; theirs has seven radios hearing the same device,
so the window between creating a read task and assigning it gets hit instead of
being missed. Everything else in this file was found by measuring harder on the
same bench. This was found by someone else plugging it in.

## D-088 -- two faults worth fixing before the module is published  [DECISION, ruled]

**Status:** 2026-10-07. Gordon tested `bthome-writable` on his own Puck.js --
*"works great"*, connections brief, no missed writes, unencrypted -- and asked
for the standalone modules in EspruinoDocs *"as soon as you're happy"*. That
is the third site, and the first from the person who would host the module.

The owner's ruling: fix these two first. They are both in the file he would
host, both harmless on a bench where `setup()` runs once and the radio accepts
the packet, and both stop being harmless the moment the module is copied,
edited and re-run by people whose board and object count nobody knows.

### The safety net told receivers a lie

`refreshAdvertising` checks nothing it can avoid checking, but a radio can
still refuse a packet. When it does, the module publishes a minimal one
instead -- because a device that is not advertising cannot be connected to,
and so cannot be repaired over the air (D-022, D-029). Better a poor packet
than a silent device.

That packet kept the device-information byte, including its **encrypted**
bit, while carrying plaintext. Every receiver therefore tried to decrypt
something that had never been encrypted, failed, and concluded the key was
wrong. Since D-082 a receiver reacts to repeated failures by asking the user
to re-enter a key that was never at fault -- so a packet published to keep the
device reachable produced an accusation against its owner.

Now sealed when a key is set. Eleven bytes, and the fallback already turns the
local name off, so it fits anywhere the unsealed three did.

### Subscriptions to the Bluetooth stack accumulated

The module asks the stack to tell it about connections, so it can advertise
faster while a receiver is about. It asked again on **every** `setup()` and
never cancelled the previous ask, so a second run reacted twice to every
connection and a third three times. The flag preventing that cannot live in
`st`, which `setup()` rebuilds wholesale; it is module-level now.

Mostly wasted work -- except that each reaction rebuilds the advertising, and
that can throw. The throw landed inside the stack's own callback, where
nothing is prepared to catch it, while `handleWrite` has guarded the same case
since D-078. Both handlers are wrapped now, and a failure goes to the
device's `onError`, which is where its own code can hear it.

A device being developed on is a device whose `setup()` runs again and again,
which is exactly the population EspruinoDocs would hand it to.

### The test harness could not see either one

Both faults were listed as *suspected* in D-083 and stayed suspected because
nothing could exercise them. The fake `NRF.on` kept only the latest handler,
so a module stacking a second looked identical to one that did not, and the
fake `setAdvertising` never refused anything, so the fallback had never once
been executed. The harness now counts subscriptions and can be told to refuse
a packet by size.

Four tests followed, and the fourth caught a mistake of mine: refusing *every*
packet makes the fallback fail too, and what reaches `onError` is then the
radio's own error rather than ours. The case the net exists for is a large
packet refused and a small one accepted, which is what the test does now.

### On publishing

Recommended, and soon. Publishing makes `require("BTHomeWritable")` resolve
from espruino.com, which removes the standalone-bundle workaround from the
quickstart, the `AESCCM` caveat beside it, and most of the reason
`tools/build_espruino_bundle.py` exists.

Two things stay true and are worth saying rather than hiding. Gordon and
@enaon both tested **unencrypted**, so the sealed path still has one bench.
And D-086 will change this module again once Espruino can refuse a write --
which is an argument for publishing now rather than waiting, since EspruinoDocs
updates by pull request and the module is useful today.

## D-089 -- four things Gordon noticed while testing  [DECISION, ruled]

**Status:** 2026-10-07. Two fixed here, one is a task already tracked, one is
his to decide.

### The examples encoded illuminance by hand, and said why in a comment that
### was no longer true

> The examples hard-code `illuminance` but the BTHome module now supports it

Correct. Upstream has `illuminance : e => b24(5, e, 100)` -- object `0x05`,
24-bit, hundredths of a lux, which is exactly what three of our examples were
packing themselves and pushing through the `raw` escape hatch.

**The comment beside it is the real finding.** It said *"The published BTHome
module has no `illuminance` type yet"*. False, and nobody here could see it:
`.module-cache/BTHome.js` had frozen a 90-line copy from before the type
existed, so every local build, every test and every reading of the code
agreed with the stale comment. A cache made the documentation lie.

`fetch_module` now prints the cache's age when it passes thirty days. It does
not refetch on its own -- a deployment should not need the network up -- but
a number on screen costs nothing and is what was missing.

The bytes on the air are unchanged (`05 a8 61 00`); only who packs them is.
The test that pinned the escape hatch now pins the opposite, and the fake
`BTHome` in the harness -- which had the same gap for the same reason -- was
taught the type.

### Both integrations were fighting over the device's name

> BTHome adds the MAC digits to the name ... bthome-writable doesn't

Real. Both contribute to one device, and both asserted `name`, so the card's
title was whichever integration wrote last: *"Puck.js c1c3 C1C3"* from core
BTHome, *"Puck.js c1c3"* from us.

Fixed with `default_name` instead of `name`, which Home Assistant applies
only when the device has no name yet. Core BTHome's name survives, and ours
still covers the one case core BTHome cannot name: a device that declares
writable entries and advertises no sensors at all. Matching their string
ourselves would have been the other option and is worse -- it is a copy of a
convention we do not own, and D-081 is a whole entry about what copies do.

### The icon is the brands submission

> does bthome-writable have an icon?

No, and that is `home-assistant/brands`: a pull request there, already
tracked as the reason the HACS `brands` check is ignored (D-085). His question
is the answer to ours -- it is worth filing.

### The module's name: recommend keeping it

He asked for *"a recommendation for a great(er) module name"*. The
recommendation is to keep `BTHomeWritable`, and the reason is not taste.

The name is load-bearing in places a rename would have to follow: the Home
Assistant domain `bthome_writable`, which is also what would be registered in
`home-assistant/brands` and what every existing config entry stores; the
repository and its published URLs; the specification; the dossier; the
discussion title; and two testers' running installations. Renaming is
cross-cutting rather than cosmetic, and the cost belongs in his hands rather
than being hidden from him.

If the length is what bothers him, `BTHomeWrite` costs least -- it keeps the
prefix that makes it sort beside `BTHome` in the module list, which is
probably the property that matters most for discovery.

## D-090 -- plaintext from a keyed device: examined, left to BTHome  [DECISION, ruled]

**Status:** 2026-10-07. @enaon, running twenty encrypted writable lights,
asked whether BTHome's own warning about encryption applies to this extension
too. The warning is that a receiver sees encrypted and unencrypted messages
alike, so full safety depends on the receiver checking what it is given --
counters against replay, and the mix itself.

A fair question, and the answer is **half yes**.

### What this receiver already does

The counter half is covered (D-082). A sealed advertisement whose counter has
not increased is skipped, with `bthome-ble`'s own thresholds including the
exemption below 100 for a device that has just restarted. That is the check
the warning asks for, borrowed rather than invented.

### What it does not do

`_plaintext` reads the device-information byte, and when the encrypted bit is
clear it parses the packet in the clear **even when a bindkey is configured**.
So an unencrypted packet spoofing the device's address is accepted.

What that buys an attacker, honestly:

- `advertises_encrypted` flips to false, and D-042 then refuses every write
  loudly -- one packet disables the device's controls until a real one
  arrives;
- the declaration is replaced, so entities change or vanish, and it is
  persisted;
- the settings revision can be moved at will, which makes this receiver open
  connections: link occupancy and battery.

What it does not buy: **a forged command.** The write path is sealed and
counter-protected independently of any of this, and that is the property an
actuator protocol exists to defend. Everything above is denial of service,
and radio proximity already offers cheaper ones -- jamming, or holding the
single connection slot these devices serve (D-043).

### Why it is not fixed here

The fix is three lines: with a key configured, ignore unencrypted advertising
from that device. It was written out and then not taken, for two reasons.

**It is not this layer's.** Core `bthome` behaves identically -- a plaintext
packet never reaches `_check_bind_key`, because that lives in the decrypt
path. The behaviour belongs in `bthome-ble`, where every BTHome device gains
it, rather than bolted onto one extension. Doing it here would also mean this
receiver rejecting packets a BTHome receiver accepts, in a project whose
argument is that it does what BTHome does (D-082 is an entry about aligning,
not diverging).

**And it has a cost.** A device whose key is legitimately removed would go
quiet with no explanation. That is answerable -- `async_step_reconfigure`
already clears a key and already refuses to while the device still advertises
encrypted, so the escape hatch exists -- but it needs the condition surfaced,
which means a repair issue rather than a log line if it is not to become the
silent failure this session has spent itself removing.

A toggle entity was considered and rejected outright: it would put the
defence behind a control any automation can flip, next to the lamp it
protects. An encryption key is configuration, not state.

### What is owed instead

Saying so. The dossier now carries it as a known limitation with its
reasoning, and @enaon has the same answer in the discussion. The distinction
worth preserving is between *examined and left upstream* and *nobody thought
of it* -- they look identical in code and are not the same thing.

If BTHome adopts the check, this receiver inherits it for free, because the
object table and the parsing it depends on already come from there.

## D-091 -- the prior art has not moved, and the submission cannot be written by an agent  [DECISION, ruled]

**Status:** 2026-10-07. The dossier's prior-art section was stamped
2026-09-17 and "re-run the search" was on the pre-submission list. Re-run
across `bthome-ble`, `home-assistant/bthome.io`, `home-assistant/core`,
`esphome`, GitHub-wide issue and repository search, the live format page and
the community forums.

### The answer is still no, and that is the useful part

**Nobody has proposed a downlink.** Everything new since September is
uplink or housekeeping: four requested sensor types (`bthome.io` #80), an
ESPHome button codec, a Renovate config, dependabot. `0xFF` is still
unassigned -- the highest assigned object ID anywhere is `0xF2`, and
`src/format.html` has not changed since 2026-04-30.

The two standing requests have not moved either: `bthome-ble` #146 (two-way
communication) last had a comment in March 2025, #287 (Shelly BLU control)
in October 2025. Ernst79's *"we will welcome contributions from others if
they want to add this somehow"* is still the last word.

One uncovered surface, stated rather than glossed: GitHub **code** search
needs authentication and could not be run. An implementation living only in
code, with nothing in any issue or repository description, would not have
been seen.

### A request we should have been citing

`bthome-ble` [#257](https://github.com/Bluetooth-Devices/bthome-ble/issues/257),
*"BTHome should define an Object Id for supported events"* (axa88,
2025-08-13, open, no comments): a device should be able to declare which
events it supports, rather than every receiver assuming all of them.

That is **our declaration, asked for independently and a year earlier**, for
a narrower case.

> **Corrected 2026-10-14.** It is not. The owner read the issue instead of its
> title and asked what the link actually was: axa88 wants an 8-bit mask of the
> *event types a device emits*, so that Home Assistant stops creating an entity
> for every possible button event. Uplink, a bitmask, no writing. What it shares
> with `0xFF` is the shape of the need -- a device declaring its own capability
> in advertising so a receiver stops assuming -- and that is all it may be cited
> for. Claiming more was a sentence the owner would have had to defend in front
> of the person who wrote the issue. It belongs in the dossier: it turns the proposal from *here
is a concept we invented* into *here is a general answer to something you
have already been asked for*. Added to section 1.

### The finding that changes how we submit

The Open Home Foundation **AI policy** has been in the specification
repository since 2026-07-20 and is nowhere in this project. Verbatim:

> We do not allow autonomous agents to be used for contributing to our
> projects. We will close any pull requests or issues that we believe were
> created autonomously, and may mark automated comments as spam.

> Do not use AI to generate answers to questions from maintainers. You
> should understand and be able to explain your own work.

Pull requests that look like unreviewed AI output are closed without review;
AI-derived context must be quoted, labelled and accompanied by the
contributor's own explanation, and long snippets are not welcome.

**It governs everything this project is aiming at on that side**: the `0xFF`
issue on `bthome.io`, the `home-assistant/brands` pull request, and any
eventual merge into core `bthome`. It does not govern the Espruino
discussion, which is Gordon's project under its own rules.

So the division of labour changes, and the honest version is worth stating:
**the owner writes the submission and answers the maintainers, in his own
words.** An agent can measure, verify a claim, find a contradiction and
prepare material to be read and understood -- it must not draft the issue,
the pull request, or the replies. Pasting long extracts of this file into a
submission is a closure risk by their own wording, and the dossier was
already *"not the submission itself"* for different reasons; now it is that
for this one too.

Recorded in `CLAUDE.md` as a rule rather than only here, because it binds
every future session and a decision entry is not read before acting.

### And a note on pace

`bthome.io` #80 has sat with no maintainer comment for over two weeks, and
#72 since March. An ID assignment is unlikely to be quick, which is an
argument for filing early rather than for waiting until everything else is
perfect.

## D-092 -- a second outside bench: a reboot kills the link, a proxy cries wolf, and a characteristic lies  [HW]

**Status:** 2026-10-08. @enaon, twenty encrypted writable lights on an RPi4b
with OpenWrt, Home Assistant in podman, six ESPHome proxies and local BlueZ.
The first external report of the *sealed* path -- the gap named in
espruino#8024 two days earlier, since every test until then had been
unencrypted.

Three faults, one of them already written down as a known limitation and
left unfixed, which is the uncomfortable part.

### Fault 1 -- the reboot that silences a device, and the cure that never ran

Verbatim: *"I then do an E.reboot() on espruino and call setup. This
results in a state where HA cannot connect anymore. I need to erase .bwctr
after E.reboot() and then call setup, then HA will connect again."*

This is **D-078 fault 1**, which §5.6 exists to answer. The arithmetic,
unchanged since: `noteWriteCounter()` persists `counter + CTR_STRIDE` and
`setup()` resumes *from the mark*, so a restart puts the device up to 64
counters ahead of the receiver; every write is then refused in silence,
because §4.2 acknowledges before validating. Erasing `.bwctr` works because
it drops the device to 0, far below a clock-seeded receiver (D-064).

**The cure was built and then wired to the wrong event.**
`async_sync_write_counter()` was only ever started from `async_setup_entry`,
so it ran when the *receiver* started -- never when the *device* restarted,
which is the case D-078 was about. `home-assistant-install.md` even said so:
*"a device that restarts while Home Assistant keeps running is not noticed"*,
with pressing the resynchronise button as the remedy. A limitation written
down in the troubleshooting section is still a limitation; it took someone
else's twenty lights to make that obvious.

**Fixed with the signal the device already sends.** `setup()` picks a random
settings revision at startup -- deliberately, so that a device whose values
went back to their defaults is re-read (§3.2). So a revision that *moves*
while we are watching is the restart signal, and it costs nothing new on the
air. On a change we arm a flag; the next write spends it, asking §5.6 before
drawing a counter. Chosen over the alternatives:

- **asking on every revision change, at once** -- a connection per
  `changed()` on a device nobody is commanding;
- **asking before every write** -- a connection per command, which doubles
  the cost of the thing the project measures itself on (1.7 s, D-050);
- **watching the advertising counter jump** -- a device resuming its
  advertising mark jumps by `ADV_STRIDE`, which would cover a write-only
  device too, but the threshold is a magic number and a receiver out of range
  for twenty minutes produces the same jump honestly.

`changed()` moves the revision as well, so it arms a resynchronisation
nothing needed: one connection before the next command, and the adoption
refuses to move the counter backwards (D-083 item 11), so a needless one
changes nothing. A device that does not offer §5.6 is remembered as such,
once, or every revision change would buy two connections and a dropped GATT
cache for ever.

**What is still open, named rather than glossed:** a sealed device with *no*
readable entry advertises no settings revision, so it has no restart signal
at all and still needs the button or a reload. That is the write-only sealed
device, which neither bench runs.

### Fault 2 -- sixteen warnings in a day, on a device doing nothing wrong

> `xxx: the new encryption counter (10060) is not larger than the previous
> value (10060). The data might be compromised. BLE advertisement will be
> skipped`

Equal, not smaller: **the same advertisement arriving twice.** Six ESPHome
proxies deliver one packet six times, and every repeat was announced as
possibly compromised data.

The check was copied from `bthome-ble` in D-082 and was faithful to the copy
that was read. **The rule has since moved upstream**: 3.22.1 -- the version
Home Assistant pins -- refuses a counter that is `<=` the last one; 3.24.0
refuses only one that is `<`. Nothing in the changelog says so, which is how
it was missed; the venvs on this bench hold both versions, and the guard now
reads the installed one.

We follow the newer reading. The invariant the test holds, whichever version
is installed, is that **this receiver never refuses a packet the library
would have shown the user** -- being stricter than core `bthome` is the one
thing a receiver arguing for BTHome compatibility cannot afford.

Accepting a duplicate is only safe because handling one twice is idempotent,
which is now asserted rather than assumed: same declaration, same revision,
no read, no value moved. Writing that test found the one place it is not
free -- a duplicate now reaches `_notice_revision`, which re-asks for a read
until one succeeds. Two existing guards already hold it (the `_reading` flag
from D-087 and the `READ_RETRY` backoff), and the test states the condition
they depend on.

### Fault 3 -- a characteristic holding the write instead of the value

Found while verifying his third complaint, not reported by him.

`handleWrite()` published the entry's new value from inside `onWrite`. **That
value is destroyed**: Espruino stores the bytes a central wrote into the
characteristic's own value *after* the handler returns. The hazard was known
-- `counterCharacteristic()` is built around it, with a `setTimeout` and a
comment naming it, after it cost a hardware session (D-077). The entry
characteristics were never given the same treatment.

So after any write, a readable entry held the write itself: on a sealed
device a write-direction ciphertext sitting where §4.3 promises the entry's
current value, and on any device the value the receiver asked for rather than
the one the device kept. It is invisible in plaintext whenever the two are
the same bytes, which is the usual case and is why nothing caught it.

**And the test fake could not have caught it**, which is the finding worth
keeping. `updateServices()` was `() => {}`: nothing the module published for
a central to read was ever looked at by any test. The fake now applies it,
and models a write the way the stack really does it -- handler first, written
bytes into the value afterwards. The regression test writes 90 to an entry
whose device clamps at 50 and reads the characteristic back: `[0x01, 90]`
before the fix, `[0x01, 50]` after.

### What was reported and is not a fault

*"the state changes in the UI, regardless of the errors"* -- when the device
silently refuses a write, the acknowledgement is all the receiver gets, and
§4.2 is the whole of the answer. The value is adopted because the write
succeeded as far as anything can tell. **Fault 1 removes the cause** rather
than detecting the effect, which is the only move available: reading the
characteristic back to check was ruled out in D-071, and §4.3 forbids it
normatively. The rest of the class stays with D-086, in the firmware, where
a write can be refused at the ATT layer.

The ON -> OFF -> ON flicker he also describes is not reproducible here: the
entity publishes the requested value while the write is in flight. His
checkout predates D-087 and D-088, which is worth confirming before looking
further.

### The pattern, since this is the fourth time

D-078, D-079, D-080, D-083 and now this: **a mechanism that is built,
tested, and wired to an event that never fires.** The counter report was
verified on hardware (D-078), turned on by default (D-080), guarded against
moving backwards (D-083 item 11) -- and started from the one event that is
not the device restarting. Every test it had asked it the question directly.

What would have caught it is a test that *does not name the mechanism*: a
device restarts, a command follows, the device must accept it. The three new
tests are written that way round.

## D-093 -- T4.2: the documented path did not work on the reference board  [HW]

**Status:** 2026-10-09, run by the owner on a Puck.js (2v27, CR2032) and the
bench Home Assistant. The acceptance test for the documentation, and the last
item on the pre-submission list. Full table in `docs/walkthrough.md`.

The bench was cleaned for it the evening before: the Puck's Storage emptied,
the two Home Assistant entries deleted with their stale entities, the pending
discoveries dismissed. The run was conducted as a stranger would -- the
owner's own words afterwards: *"j'ai joue a l'ignorant... Je n'ai pris aucun
raccourci."*

### The finding that matters: nothing a reader is told to paste fits a Puck.js

Step 1 of the quickstart says to paste `single-light-standalone.js` into the
Web IDE. It cannot work on this board, either way round:

| Where it goes | What happens |
|---|---|
| Flash (`Save on Send: direct to flash`) | `Compacting...` then `Uncaught Error: Unable to find or create file` -- 41 848 bytes written into 40 960 of Storage |
| RAM (the default, and what the document intends) | `OUT OF MEMORY at getAdvertisement`, then `New interpreter error: LOW_MEMORY,MEMORY`; `setup()` dies half-built and `bw.plan()` is null |

**And it is the whole shelf, not one file.** Every readable bundle is 40-42 kB
and every minified one 18-19 kB. `docs/try-it.md` -- the ten-minute
replication published on espruino#8024 for Gordon and @enaon -- offered
`light-loop-standalone.js` as its fallback, so the trap was live in the
document this project has been handing to other people.

**Why a year of hardware work never hit it.** Every path the bench exercises
avoids the one that is documented: `tools.espruino_upload` is driven with
`.min.js`, and `tools.espruino_deploy` puts the modules in Storage and sends a
small application. Pasting the readable bundle is something only a reader does.

Fixed in both documents, which now name the minified bundle and say why, and
say where the Web IDE's *Save on Send* setting lives. Guarded by
`tools/tests/test_pasteable_bundles.py`, which reads the documents rather than
the shelf: it extracts every bundle a reader is told to paste and fails if one
is larger than 32 kB -- a line drawn between a measured failure and a measured
success. It fails on both documents as they stood this morning.

### Two places the documents simply said nothing

**"Where will I see unavailable?"** Asked out loud at step 8. The documents
say an entity goes unavailable and never say where that is visible. Two
sentences now: greyed out on the device page, `unavailable` in developer
tools.

**How long that takes.** The step says *"power the board off, wait"*. It took
**8 minutes 35 seconds** from the last packet. Worth stating because it is
long enough to look like a fault -- and worth stating correctly: the recorder
shows our switch and core `bthome`'s battery sensor for the same board
flipping to unavailable **in the same second**, which settles whose timing it
is. This integration delegates to `bluetooth.async_track_unavailable`; every
Bluetooth integration waits exactly as long, and there is nothing here to
make quicker. Coming back took under a second.

### What passed, and is now evidence rather than assertion

- **Discovery and configuration.** The board was offered without being asked
  for (`source=bluetooth`), configured in one step, no bindkey asked -- notable
  because Home Assistant was holding a *stale encrypted* advertisement for that
  address, and the fresh plaintext one superseded it.
- **One card.** `switch...light` from this integration and
  `sensor...battery` from core `bthome`, on one device.
- **The closed loop from the interface**, both ways, at a delay the owner
  called *"conforme"* -- which is the question that row asks, not whether it
  works.
- **Step 2 by the independent path**: nRF Connect on a phone, `1E01` -> LED on,
  `1E00` -> off. No tool of ours in the loop. That is the strongest form of
  this step and it had never been run that way.
- **A power cycle costs the user no reconfiguration.**

### What the run could not test, stated for the dossier

**Installing through HACS.** It was already installed, and no document tells a
reader in that position what to do. So the install path has still never been
walked by anyone who did not write it. This is the honest gap to carry into
the submission -- and a good thing to ask of someone on the discussion rather
than to paper over.

**That a sketch is gone after a power cycle.** The run put the code in flash
after step 1 failed, so it survived by design. The documented claim -- it runs
from RAM, a power cut undoes it -- remains unverified by a third party.

### Two things the recorder gave for free

- **A toggle at 13:41:41 reads `off`, then `on` in the same second, then `off`
  three seconds later.** That is the shape @enaon reported and this bench could
  not reproduce (D-092). It is now in our own recorder, with current code, and
  is worth chasing on its own.
- **The battery reads 81 % during a write and 100 % again after.** The LED
  draws, the coin cell sags. Not a fault; a good illustration of what a command
  costs on a CR2032.

### The shape of it

Three defects, and not one of them is in the protocol or the code. They are a
file name, a missing sentence and a missing number -- the three things an
author cannot see, which is exactly why T4.2 was written to be run by someone
else and why it should not have waited this long.

## D-094 -- the switch that put an old value back, and the wrong explanation it got first  [HW]

**Status:** 2026-10-09. @enaon reported it on 2026-10-08:

> I can see the state going back and forth sometimes when everything is
> working ok, like: I toggle 'ON', it toggles back to 'OFF' by itself, then
> connects and toggles back to 'ON'.

D-092 could not reproduce it and said so, with a guess attached: his
checkout predates D-087 and D-088. **That guess was wrong**, and the
recorder on this bench had the proof the same day -- four clean instances of
it during the T4.2 run, which nobody had looked at.

### Caught live

Subscribed to `state_changed` and to this integration's own write event, and
asked the owner to press twice:

```
16:20:45.587  SERVICE turn_on     ->  STATE off -> on
16:20:52.359  SERVICE turn_off    ->  STATE on -> off
16:20:53.097  WRITE  entry 1  connect_ms 4891  write_ms 27  total 4919
16:20:53.098  STATE  off -> on                     <- the first write, landing
16:20:56.074  WRITE  entry 1  connect_ms 933  total 1677
16:20:56.075  STATE  on -> off
```

The first command took **4.9 seconds** to catch the device. The user pressed
off while it was still out there. When it finally landed, the entity treated
that completion as its own: it released the value it was showing and fell
back on what the coordinator held -- which that very write had just set to
`on`. Three seconds of a wrong state, corrected only when the second
command arrived.

### The fault, in one sentence

`_write_finished` fires **per entry, not per write**. An entity with a
command in flight cannot tell its own completion from an older one's, and
released the shown value on whichever arrived first.

Fixed by counting: `_writes_in_flight` goes up when a command is issued and
down when that `await` returns, and the shown value is dropped only at zero.
`_write_finished` keeps the half that was always right -- saying in the log
and the logbook that a command failed -- and no longer touches what is on
screen.

### What the test had to be changed to catch

The first version of the regression test asserted the state *after* both
commands and passed with the bug still in place: in a fake, both writes
finish in microseconds, so the wrong value is shown for no time at all. On
hardware it lasted three seconds because the second write needed a real
connection.

**So the test records every state the entity passes through** and asserts
that `on` never appears after the off press. With the fault restored it
reports `['on', 'off']`, which is the bench trace in miniature. A test that
looks only at where things end up cannot see a transient, and a transient is
exactly what a user reports.

### Worth keeping

This is the second time an external report was answered with a plausible
guess rather than a reproduction (the first: D-083's reversed MAC, where the
claim that we followed `bthome-ble` was simply not checked). Both times the
evidence was already on this bench. @enaon is owed the correction, and the
4891 ms connect in that trace is worth its own look -- the measured figure
for a first command is 1.7 s.

## D-095 -- AESCCM takes the firmware's own CCM where there is one  [HW]

**Status:** 2026-10-09, from @enaon's issue #1, opened 2026-10-07 and not
noticed here until today -- after we had told him issues on this repository
were welcome. Two of his were sitting unanswered.

### The case the module did not allow for

`AESCCM.js` said of itself: *"This gives the same thing on any build that has
AES at all."* It assumed two populations -- a firmware with the generic
`AES.encrypt`, which our construction needs, or one with `AES.ccmEncrypt`,
which needs nothing from us.

**His nice!nano is the third:** `AES.ccmEncrypt` present, `AES.encrypt`
absent. There the file cannot run at all, and it is the board he tests
encryption on. He had already written the replacement and attached it.

### What was done

One module, two paths: the firmware's CCM when `AES.ccmEncrypt` and
`AES.ccmDecrypt` are both there, the construction here otherwise. Asked per
call rather than once at load, because a module can be required before the
sketch that sets anything up and two `typeof` checks cost nothing beside an
AES. `exports.usingNative()` lets a device say which path it took rather
than be guessed about.

**It also answers a question that was open for Gordon.** The pending item
was whether to publish two modules to EspruinoDocs or ask Espruino for
`USE_AES_CCM` more widely. Neither: one module that prefers the native path
covers both kinds of board, and is far quicker on the boards that have it --
our own AES calls cost about 75 ms each (D-028).

### What could be tested here, and what could not

No board on this bench has `USE_AES_CCM`, so **the firmware's actual return
shape cannot be verified here**. @enaon's patch reads `{data, tag}`, written
with an assistant rather than from a board's documentation. So:

- both spellings are accepted, `tag` and `mic`;
- anything else throws with **what actually arrived** in the message, because
  the person who meets it has the board and we do not;
- OpenSSL's AES-CCM stands in for the firmware in the tests.

That last one pays for itself twice. It exercises the adapter, and it checks
`test-vectors.json` against a **second, independent CCM implementation** --
until now every vector was only ever confirmed by the construction that
produced it. One test asserts the two paths agree byte for byte on every
vector, since a device may run either and the air must not be able to tell.

**Still owed: a run on his board.** The contract exists already -- the shared
vectors -- and that is what to ask for rather than a yes.

## D-096 -- the modules are offered to EspruinoDocs, as two pull requests  [DECISION, ruled]

**Status:** 2026-10-10. Gordon asked twice for these to go into EspruinoDocs
*"so folks can start experimenting easily"*. Opened:

- **[EspruinoDocs#761](https://github.com/espruino/EspruinoDocs/pull/761)**
  -- `AESCCM.js` and its page;
- **[EspruinoDocs#762](https://github.com/espruino/EspruinoDocs/pull/762)**
  -- `BTHomeWritable.js` and its page.

### Two, not one, and the owner was right to insist

They were prepared as a single pull request. Splitting them is better for a
reason that only appears once you try: **AES-CCM owes nothing to BTHome.**
It is Bluetooth's and Zigbee's cipher, and `BANGLEJS2.py` builds `AES_CCM`
while building no generic `AES`, so anyone on a Bangle.js 2 needs that module
whatever BTHome decides about an object ID. Bundled with a module carrying a
provisional ID, it would have waited on a decision that cannot affect it.

The split immediately caught a defect the bundle had hidden: the generated
header told *every* module that BTHome had not assigned its object ID --
including the cipher, which has none. A reader of `AESCCM.js` would have gone
looking for a problem that could not reach them. The caveat is per-module
now, and tested in both directions.

### Why a generated copy rather than a hand-written one

Their median module is 2 477 bytes and their largest 19 027; ours was 38 040,
because this repository comments its reasoning where it happens. Right here,
wrong there -- in their tree the *why* lives on the `.md` page. So
`tools/build_espruino_module.py` keeps the first sentence of each block
comment and nothing else changes: 21 711 bytes, and the options table moved
to the page.

What makes that safe is one invariant, held by a test: **strip the comments
from the source and from the published copy and the bytes are identical.**
The published module is the tested module rather than something resembling
it. A JS test loads the generated files and builds the fixtures with them,
because a byte comparison cannot notice a file that no longer parses.

### What was checked before offering them

Their own `.eslintrc` over our files: ten errors. Their own modules fail it
sixteen times across four files, and the repository has **no CI at all**, so
it is a local tool rather than a gate. Two of the ten were worth taking
anyway -- a duplicated UUID suffix, and `/* global AES */`, which is the one
thing outside `AESCCM.js` that it needs. Of the four left, one
(`prefer-object-spread`) asks for syntax their own `ecmaVersion: 2015`
refuses to parse; checked, `{...a}` is a parsing error under that config.

### What this commits us to

- **`#762` says the owner is about to ask BTHome to reserve `0xFF`.** That
  is now a public statement with a clock on it, however soft. The owner has
  decided to take the time to do the BTHome submission properly rather than
  quickly, which is right -- but if Gordon asks about timing, the honest
  answer is days, not weeks.
- **If BTHome assigns a different ID**, the module changes a constant and the
  published copy has to be regenerated and re-offered. Both pages say so.
- **The pages are now a maintained surface**: the options table lives there
  and nowhere else, which is why `tools/tests/test_espruinodocs_page.py`
  holds the page to the code -- every option read must have a row, every
  duration must name milliseconds, every size must name bytes.

### Still ahead of the BTHome submission

1. A parser pull request to `bthome-ble`, which is the pattern both 2026-04
   assignments followed (each spec change linked one).
2. The submission itself, in the owner's own words (D-091, `CLAUDE.md`
   rule 7).

Nothing else is waiting on anybody. Both of @enaon's issues are answered and
closed, and the discussion has no open question.

## D-097 -- the AI policy line is authorship, not assistance  [DECISION, owner]

**Status:** 2026-10-14, ruled by the owner, overriding how D-091 had been
implemented.

### What happened

`CLAUDE.md` rule 7 said: never draft an issue, a pull request or a reply on
`home-assistant/*`. Asked to write the `format.html` section, I refused and
offered conventions, facts and a skeleton instead. The owner then tried to
write it and could not make it **short, clear, formal and consistent with the
rest of the page** in a second language, and said so:

> me laisser rediger le contenu moi-meme sans ton aide revient a se tirer une
> balle dans le pied car il est clair que ce sera rejete.

### Why he is right

Read the policy for what it says rather than for what it is afraid of. It
bans **autonomous** contribution -- *"pull requests or issues that we believe
were created autonomously"* -- and AI-written **answers to maintainers**. And it
requires: *"You should understand and be able to explain your own work."*

Its purpose is to keep maintainers from drowning in cheap generated pull
requests. This one is the opposite kind: weeks of work, three benches, two
outside testers, four faults found and fixed with tests, and two modules
already merged into Espruino's library. A refusal that makes the submission
arrive badly structured and in imperfect English serves nobody -- least of
all the maintainer who has to read it.

**And the rule was the owner's to change.** It was written at his instruction
after D-091; `CLAUDE.md` rule 1 says a `[DECISION]` is not the agent's to
make, which cuts both ways.

### Where the line is now

**Authorship, not assistance.**

| Mine | His |
|---|---|
| the structure, the order, what each paragraph has to achieve | the sentences that land |
| the substance and every fact, checked against this repository | the phrasing, the emphasis, the choices |
| correcting his English, with the reason for each correction | the final text, which he must defend unaided |
| their page's own conventions, counted rather than guessed | |

Still forbidden, and not because of timidity: finished prose for him to
paste, an answer to a maintainer's question written for him, and extracts of
this repository handed over to be pasted. A reply to a maintainer is his,
every time -- that one the policy names outright.

### The test to apply, each time

Not *"did I write this?"* but **"can he explain this sentence to Ernst79 next
week, without me?"** If the answer is no, it does not go, however true it is.
That is the policy's own standard, and it is stricter than the rule it
replaces in the way that matters.

## D-098 -- the submission is filed  [DECISION, ruled]

**Status:** 2026-10-14. What the whole project was for, since D-048 settled
the shape in September.

| | |
|---|---|
| [bthome.io#82](https://github.com/home-assistant/bthome.io/pull/82) | the object id. One file, `src/format.html`, +35/-0, mergeable clean |
| [bthome-ble#424](https://github.com/Bluetooth-Devices/bthome-ble/pull/424) | the parser. Three files, their suite 153 -> 157, none of theirs modified |
| [bthome-ble#146](https://github.com/Bluetooth-Devices/bthome-ble/issues/146) | a comment on the thread that asked for this in 2024, pointing at both |

All three written by the owner, in his words, under the arrangement of D-097.

### What it says, and what it deliberately does not

It asks for **one object id** and says in the same breath that the number is
theirs to pick -- `0xE0` became `0x3B` in April, so the concession is not
theoretical. It claims the declaration breaks nothing, which is true and is
the first thing a maintainer wants to know. It does not propose the GATT
profile, does not ask for anything to be built into core, and does not
mention a timeline.

Three claims carry it, and each was checked the day it was written: the
parser change takes their suite from 153 to 157 with nothing of theirs
touched; both ends are implemented, the device side merged into Espruino's
module library two days earlier; and it has run on three benches, two of
them other people's.

### What the iteration cost, and what it caught

Nine rounds on the `format.html` section and seven on the pull request body.
The agent held the structure, the facts and the English; the owner wrote
every sentence. What that process caught, none of it language:

- **`Byte 3..n` where the ids start at byte 2.** An off-by-one in the wire
  format, in the summary of a format proposal.
- **`0x1E` presented as a lamp.** Their own table reads *light detected* --
  a sensor. Changed to `0x10 power` and `0x1B garage door`, which are theirs.
- **"Today it skips the declaration"** -- the opposite of true, and it would
  have dissolved the argument for the parser pull request in one sentence.
- **"Writable objects are not advertised"** -- as written it denied the object
  the section was introducing. It is the *values* that are never advertised.
- **"Nothing in Home Assistant offers this"** -- falsifiable in one reply, since
  LED BLE controls BLE lights and BTHome's own Espruino page says so.

And one the owner caught in the agent, worth more than the rest: **#257 is
not our declaration.** It had been described that way since D-091, in the
brief he was about to speak from. He read the issue instead of its title.

### What happens now

Nothing, for a while, and that is expected: `bthome.io` #72 has been open
since March and #80 had no maintainer comment for two weeks. The two pull
requests of April 2026 merged in two days, but they were from a known
contributor adding an uplink object.

**Replies are the owner's**, by their policy and by D-097. The agent checks
facts and reads drafts; it does not answer Ernst79.

## D-099 -- "nothing new on the discussion" was said about a partial view

**Status:** 2026-10-14, found by the owner.

He quoted Gordon -- *"when you do submit it to BTHome, please let us know where,
so we can show some support"* -- and the sentence appeared in none of the
snapshots of the discussion taken since 2026-10-08. Asked where it came from,
he answered: **you have to expand the thread to see it.**

### What was wrong

GitHub collapses long discussions behind *"Show N previous replies"*, and the
replies are fetched only when a reader clicks. Counting the comment bodies in
the fetched HTML therefore undercounts, and the page says so in its own
header if anyone reads it:

| snapshot | header says | bodies in the HTML |
|---|---|---|
| 2026-10-08 | 6 comments, 22 replies = **28** | 23 |
| 2026-10-12 | 7 comments, 28 replies = **35** | 24 |
| 2026-10-14 | 8 comments, 28 replies = **36** | 25 |

On the 12th, *"24 comments, nothing new"* was reported to the owner. The
discussion held 35 items, and one of the ones not shown was a maintainer
asking to be told where the submission would land -- which is also the most
actionable thing anyone has said in that thread.

### Why no API saved us

`espruino#8024` is an **organization** discussion. `/repos/.../discussions`
does not reach it, and GraphQL answers that the organization has zero
discussions. Scraping was not laziness; it is the only route. What was lazy
was counting what the page chose to render and calling it the total.

### Fixed

`tools/watch_github.py` now reads **GitHub's own header count**, which
includes what the page will not show, and reports how many replies are
collapsed so a reader knows the bodies are incomplete. 36 items, 12 hidden.

Two bugs on the way to that, both worth naming because they are the same
species as the fault: the first version counted occurrences of a CSS class
rather than opening tags and found 34 comments where there were 25; the
second matched against HTML that had not been unescaped, so the separator in
*"8 comments &middot; 28 replies"* was eight characters where the pattern
expected one, and the thread read as unreadable. A scraper is only ever as
honest as its last assumption.

### The rule this leaves

**A count you computed is not a count the source published.** Where a source
states its own total, use that one, and say so when it cannot be had.
The previous readings were not wrong because the regex was wrong -- they were
wrong because nobody asked the page how many items it had.

## D-100 -- the repository was dressed for a reviewer, not for a user

**Status:** 2026-10-14, after Gordon Williams sent people to it.

He wrote on bthome-ble#146 that he had wanted this feature since 2023 and has
the integration running at home. That sentence brings visitors, and what they
found was a README opening on a directory table, the words *draft /
pre-release*, and the history of how protocol version 1 became version 2. The
GitHub description still read *"2-way version of bthome module, for Espruino"*
-- true of the module, wrong about the integration, and silent about Home
Assistant. No topics, no release, no tag.

### What decided the shape

`hacs.json` carries `render_readme: true`. **The README is therefore the page
HACS shows the person deciding whether to install this**, which settles the
argument about who it is written for. It now opens with what the thing does,
the `try-it.png` figure, a table from declared object to Home Assistant entity,
what you need, and four install steps. Everything that was there before is
still there, below a horizontal rule, under *For contributors*.

Two details that are not cosmetic:

- the figure is referenced by **absolute `raw.githubusercontent` URL**, because
  HACS renders the README outside the repository and a relative path resolves
  to nothing there;
- the release is **not** marked pre-release, because HACS hides those by
  default and the point of tagging was to be found. `0.1.0` says what needs
  saying, and the notes say the wire format is not frozen.

Espruino is named in two chosen places -- a *Devices* section and an
acknowledgement to Gordon Williams and @enaon -- and nowhere in the first
screen. The owner's instruction: mention it where it is not necessary, no; drop
it, also no, since it was the most solid thing to lean on.

### The guard fired, and that is the finding

Setting the topics made the `topics` exemption of D-085 undeserved, and the
step added there failed the build within the hour, naming the word to delete.
It was removed, along with its now-dead branch of shell.

D-085 argued that *"a note that says remove this when the brands PR lands is a
note that will be read once, by whoever wrote it"*. Eight days later the same
agent set the topics and did not think of the ignore list; CI did. **A guard
that has caught something is worth more than the argument that it would**, and
the remaining `brands` exemption now stands on evidence rather than on
intention.

### Still open

The screenshot. A person decides on an image of the Home Assistant device page
with its writable entities, and no such image exists -- not in the repository,
and not in the discussion either: the only attachment there is this project's
own `try-it.png`, byte-identical. It needs the bench, so it is the owner's
(reminder set for 2026-10-15 noon). Twelve replies on that thread are
collapsed and could not be read, so an attachment inside them would have been
missed -- and would be someone else's installation anyway.

## D-101 -- the objection that was answered by a line of specification

**Status:** 2026-10-15. `bthome-ble#146` took eight comments in a day, between
the owner, Gordon Williams and **@pvvx** -- who writes the custom firmware a
good part of the BTHome device population runs, so his is not a passing remark.

### What he objected to

1. **Energy.** A GATT attribute table is transferred on connection; on a
   CR2032, transactions every 12-20 ms sag the voltage faster than the cell
   recovers, so fewer characteristics is cheaper. One characteristic per
   writable entry is therefore the wrong shape.
2. **Instead**: a single characteristic, all commands written to it, object id
   in the payload, several commands per write. Extended advertising reaches
   1650 bytes on BT 5.4, so do not design around BT 4.2 -- *"forget about the
   outdated Bluez/Bleak"*.
3. **And later**: *"It is not very clear why record indices should be
   transmitted in a BLE beacon at all if you are establishing a connection."*

### What actually answered him

Not the energy argument. Gordon took that one -- seven years of selling
CR2032 devices, customers at 7.5 ms intervals with 30+ characteristics, no such
failure -- and asked what backed the claim.

What ended the design question was **one line of `PROTOCOL.md` §2.1**: *the same
object ID MAY appear several times*; `FF 02 1E 1E` is a device with two lamps,
and an entry is identified by its position in the list. A single characteristic
taking object-prefixed writes **cannot address the second lamp.** The write
payload already carries the object id, so that variant saves no format and
loses the addressing. It is also what version 1 did (D-048), which Gordon
remembered independently and said in the thread before the owner did.

The third objection was answered by turning it around: reading the declaration
over a connection means connecting to *every* BTHome device to learn whether it
has anything writable, and connecting again after each firmware change. In
advertising, a receiver with nothing to write never connects at all -- which
serves his own energy argument better than his proposal does.

### Where it ended

He answered that the behaviour described -- the table read once and then held
by the host -- *"is not observed when using standard BT adapters and operating
systems"*, only with custom adapter firmware, where the same transaction is
*"hundreds of times shorter"*. That is a claim about BlueZ, not about the
declaration: **the objection had moved off the thing being proposed.** The
owner's ruling was not to reply -- *"Je ne vais pas répondre, dans ce cas"* --
because answering would argue the quality of the host stack in front of the
people who maintain it, with Gordon better placed for it either way.

### Two things kept for next time

- **A number needs its conditions attached.** The 1.7 s connection of D-049 was
  quoted as a bench figure; it is through an **ESP32 Bluetooth proxy**, which
  adds a hop. It is not the floor of a local adapter, and quoting it as one
  invites exactly the answer it got.
- **The cache claim is refutable from this repository, and the card was not
  played.** BlueZ does hold the table: D-012 is a write vanishing silently
  because BlueZ kept a *stale* cache across restarts of Home Assistant. Held in
  reserve on purpose -- it rebuts a side claim at the cost of reopening a
  settled thread.

### The reusable part

An engineering objection was met by a *specification* fact, and that is why it
closed. Energy budgets are arguable, measurable both ways, and endless between
two people with different hardware. **An addressing impossibility is not
arguable**: either the second lamp has an address or it does not. When an
objection proposes an alternative, the cheapest refutation is a case the
alternative cannot express -- and it should be looked for before any
measurement is quoted.

## D-102 -- a refused write was left sitting where the value belongs  [VERIFY]

**Status:** 2026-10-15, found while building the screenshot device.

§4.3: *"A readable writable characteristic returns the entry's current value."*
It did not, after a refusal. On the nice!nano, entry 1 held `1e01ff02` -- the
payload that had just been rejected for trailing bytes -- while the device's
own state was `1e00`.

### Why it is the same bug as D-092, one branch over

Espruino stores what a central wrote into the characteristic's own value
**after** `onWrite` returns, so anything published from inside the handler is
destroyed. D-092 learned that and published the real value one turn of the
event loop later -- **on the accepted path only.** The `catch` that reports a
refusal to `onError` returned without publishing anything, so the refused bytes
stayed.

The fix is that same deferred publish in the rejection branch, four lines.

### What it was worth

On a plain device: a receiver that reads after a refused write is handed the
value it was refused, which is the one answer guaranteed to be wrong. On a
sealed device it is worse -- the bytes sitting there are a **write-direction**
ciphertext, where §4.3 promises a read-direction one, so a careful receiver
fails to authenticate and a careless one decrypts nonsense.

Neither is a breach: §4.2 means the device applied nothing, and the write
response already told the receiver it failed. §4.3 also forbids reading back
merely to confirm a write (D-071). So the window is narrow -- a receiver that
reads for its own reasons, shortly after a refusal.

### How it is caught from now on

`tools/reject_matrix.py` already wrote the four malformed payloads to a real
device and checked the state did not move. It now also **reads the
characteristic back after each one** and fails if the value changed. Before and
after, on `E4:E8:3E:B2:5D:D1`:

| | before | after |
|---|---|---|
| `1f01` wrong object id | read-back `1f01` | `1e00` |
| `1e` cut short | read-back `1e` | `1e00` |
| empty write | read-back **empty** | `1e00` |
| `1e01ff02` trailing bytes | read-back `1e01ff02` | `1e00` |

Four for four, both ways.

### Why no unit test

`handleWrite` is exported but needs the module's internal state and the radio,
so the pure suites cannot reach it; they cover `parseWrite` and `decodeValue`,
which were never wrong here. The defect lived in what happens *after* the
decision, which only a real device shows. This is the case the bench tools
exist for, and the guard belongs there rather than in a mock that would have
agreed with the bug.

### Still to do

The module published in **EspruinoDocs** carries the defect: `modules/
BTHomeWritable.js` there was merged on 2026-10-12, before this was found. A
pull request updating it is owed, and the regenerated build is already in
`espruino/dist/espruinodocs/`.

## D-103 -- §4.1 was read as a registry three times, so it now says it is not

**Status:** 2026-10-15. A reader of `bthome-ble#146` linked §4.1 and wrote
*"the current version proposes adding a thousand UUIDs"*, then *"dozens of
corresponding characteristic IDs"*, then *"to send a command to switch number
100, would it require 100 duplicate identifiers?"*

Three readings, one mistake: the numbering was taken for a shared allocation
rather than a per-device scheme. It is not. GATT is scoped to a connection, so
every device uses `2FAA0001-…` for its first writable entry and a hundred
devices never collide; a receiver reaches one by connecting to its address.

**The section did not say so.** It explained the base, the entry number, the
split of the second group and the size of the reserved range -- everything
except the scope, which it treated as too obvious to state. Three misreadings
by one competent reader is evidence that it is not obvious, so §4.1 now says
it in its own paragraph.

Nothing about the protocol changed. What changed is that the sentence a
reviewer needs is in the section a reviewer opens -- which is where the
misreading started, since the objection linked straight to it.

## D-104 -- extended advertising, as a lead rather than a finding  [VERIFY, not scheduled]

**Status:** 2026-10-15. Noted because it came from the one place nobody was
looking for good news: the objections on `bthome-ble#146`.

### The claim, and whose it is

@pvvx, arguing about scale, said in passing that his production Home Assistant
setup runs **about 130 BTHome devices** and that *"all PHY options are used,
including LE Long Range and extended BLE advertising"*. Earlier in the same
thread: extended advertising reaches 1650 bytes, in fragments of at most 254,
and *"BTHome reliably receives and processes packets of 254 bytes in size on a
BT5.0+ adapter"*.

Unverified here, and from an adversarial exchange. But it is a claim about his
own deployment, which is the part of his testimony that costs him nothing to
be honest about -- and it is the only part of the whole exchange that would
*help* this project.

### Why it would matter

The declaration shares a **31-byte** legacy advertising payload with everything
else the device says. That ceiling is not theoretical: `mixed-controls.js` had
to drop the device name from its packet to fit 13 bytes of service data, because
a nice!nano advertising its own name has room for 5 to 7 (D-046). Every entry
costs a byte, so a declaration of twenty entries is not reachable today.

If extended advertising carries BTHome service data through the receivers
people actually run, that ceiling moves by two orders of magnitude, and three
things change: a declaration can be long, the device can keep its name, and the
advertising budget stops shaping what a device may offer.

### What would have to be checked first, in this order

1. **The receiving end.** Does Home Assistant deliver extended-advertising
   BTHome service data -- through BlueZ on a BT5 adapter, and through an
   ESPHome Bluetooth proxy? The proxy is the likelier limit, and it is what
   this bench uses.
2. **The sending end.** Can Espruino advertise on the extended/coded PHY at
   all? Nothing in this repository touches it, `NRF.setAdvertising` is used
   with legacy options only, and the answer may be board and firmware
   dependent.
3. **The cost.** Extended advertising is not free on a coin cell, which is the
   argument its source was making in the first place.

Only then is it worth asking whether anything in §2.1 should change. **Nothing
does today**, and the proposal in front of BTHome deliberately fits in the
legacy payload -- which is part of why it asks for so little.

## D-105 -- the one fair objection, and what it is owed

**Status:** 2026-10-15. After a day of objections on `bthome-ble#146` that
were answered with facts, the last one was right.

Quoting §2.1 back at us: *"The same object ID MAY appear several times"* --
then `FF n 1E 1E 1E ...` thirty times over. A device with thirty identical
lights spends thirty bytes saying so, because an entry **is** its position.

### Conceded, and why the design still stands

Positional addressing buys a declaration with nothing to parse beyond a list
of ids, and an entry number that needs no derivation. Pairs of `<id><count>`
would compress it and cost both of those. The advertising payload runs out
first either way, so the packet, not the format, is the ceiling -- and a device
with thirty identical controls has an advertising problem before it has a
declaration problem.

**The first version of this paragraph said "around twenty-five entries", and
nobody had measured it.** §5 of `docs/measurements.md` has: 17 to 22 bytes of
service data accepted, depending on board and firmware. Take three for the
info byte and packet id, two for this object's id and count, two for the
settings revision when any entry is readable, and the real figure is **13 to
17**, against a theoretical 19. The number went into the specification and into
the owner's public reply before anyone checked it -- the exact failure D-099
and D-101 are about, committed in the act of writing them up.

If such devices turn out to exist, a compressed declaration wants **its own
object ID**, not a reinterpretation of this one: the same bytes meaning two
different things depending on a convention is how receivers break quietly.

§2.1 now says all of this, for the same reason §4.1 now says the numbering is
per device (D-103): the question was asked, so the section did not answer it.

### Worth recording about the exchange itself

Nine objections, one of them sound. Conceding that one plainly costs nothing
and is the difference between defending a design and having one. It is also
the note the thread now ends on, which is what a maintainer arriving late will
read first.

And the sound objection came after the unsound ones -- so the way to find it
was to keep answering on facts rather than to stop at the tone.

## D-106 -- the device rebuilds its advertisement once a second, and once per write  [VERIFY, his numbers are in]

**Status:** 2026-10-16, measured here; **2026-10-19, measured by @enaon from the
other end** -- current, not latency -- and his figures agree with these. What is
agreed to change, and what still is not, is at the end of this entry.

### What he said

On `espruino#8024`: *"I have noticed that the dimming action on my lamps is
struggling every one sec, so I will do some measurements and report."*

### What this bench found

nice!nano `E4:E8:3E:B2:5D:D1`, `mixed-controls.js`, three readable entries, no
bindkey. Measured over the console and by watching the BTHome packet id, which
advances once per rebuild:

| | |
|---|---|
| a burst of 250 writes, host side | median **15.0 ms**, no periodic pattern |
| rebuilds during 100 writes | **112** -- one per accepted write |
| rebuilds while idle | **17 in 17 s** -- one per advertising interval |
| `bw.update()`, a rebuild alone | **38 ms** |
| `bw.changed()`, rebuild plus three readable entries republished | **134 ms** |

So the device spends 38 ms of its single thread every second doing nothing but
rebuilding a packet whose contents have not changed, and another 38 ms for each
write it accepts. A host sending a dimming burst every 16 ms asks for more work
than the board can do, and the queue is the stutter.

**It is invisible from the host**, which is why no tool here had seen it:
Espruino acknowledges a GATT write *before* running `onWrite`, so every write
still returns in 15 ms while the work piles up behind it.

### Two separate causes, and only one is cheap to fix

1. **`goFast()` from `handleWrite()`** rebuilds on every accepted write, even
   when the device is already in fast mode and the interval therefore does not
   change. A burst of a hundred writes pays for a hundred rebuilds to achieve
   what the first one did.

   ```js
   if (st.advInterval === st.fastInterval) return;   // nothing to rebuild
   ```

   What is lost: a value that *is* advertised and that `set()` changed waits
   for the next periodic rebuild instead of going out at once. Acceptable --
   `bw.changed()` is already the documented way for a device to announce a
   change of its own, and a writable value is never advertised anyway.

2. **`setInterval(refreshAdvertising, st.interval)`** rebuilds once per
   advertising interval, forever, whether or not anything changed. With
   `interval: 1000` that is literally "every one sec". Spacing it out is the
   larger win and the one not to take alone: the BTHome packet id advances on
   each rebuild, and receivers use it to tell a new reading from a repeat. That
   is observable behaviour for every BTHome receiver, not just ours, so **rule
   2 applies and it goes through Gordon.**

### Scope, since it was asked

This is the Espruino device module and its published copy, and nothing else.
`bthome.io#82` asks for an object id and describes the declaration's format;
`bthome-ble#424` parses bytes rather than producing them; the Home Assistant
integration is the receiver. `PROTOCOL.md` prescribes no rebuild cadence and
says nothing about the packet id beyond reserving it.

### What could not be measured here

The sealed case, which is the one that matters most: a rebuild on a device with
a bindkey also re-seals with AES-CCM. This nice!nano has **no `AES` object at
all** -- an encrypted sketch dies with `Uncaught ReferenceError: "AES" is not
defined` -- and `AESCCM`'s fallback still needs `AES.encrypt`, since it covers
"AES without AES_CCM" (D-095) rather than "no AES". A Puck.js can answer this,
and it is worth answering: if a rebuild costs 38 ms in clear, it costs more
sealed, every second.

### @enaon's numbers, 2026-10-19

Two posts on `espruino#8024`. The first, 2026-10-15, is current drawn on a
nice!nano running his own lamp script -- a PIR and a touch button included,
which he says account for some 25 uA of each total:

| | |
|---|---|
| without this module, advertising interval 1.5 s | **~45 uA** |
| with it: bindkey and counter report, 1 s, battery plus one writable light | **~370 uA** |
| the same without a bindkey | **~235 uA** |

The second, 2026-10-19, profiles `refreshAdvertising()` with `getTime()`
checkpoints, one writable light and one battery entry at `readInterval`
300000, nothing connected:

| | |
|---|---|
| `buildServiceData` | 14 ms |
| `stableSortByObjectId` | 5 ms |
| `encodeDeclaration` | 3.5 ms |
| `NRF.setAdvertising` | 3.5 ms |
| **per rebuild** | **~26-29 ms** |

He confirms in passing that the read cache works: the battery value is re-read
every five minutes, so the ~22 ms of JavaScript re-assembles a byte array that
is **identical** to the one it built a second earlier.

**It reconciles with this bench.** 38 ms here for three entries against his
26-29 for two is the same measurement. And 29 ms/s at the ~3.5 mA an nRF52
draws with the CPU running is about **100 uA**, which is roughly half of the
+190 uA he measures unsealed -- the rest being a larger packet and a shorter
interval.

**It also answers what could not be measured here.** The bindkey adds +135 uA
over the same configuration, which is about 40 ms of CPU per second: on a board
without `AES_CCM`, re-sealing from JavaScript costs *more than the whole rest
of the rebuild*. The sealed case is the expensive one, as suspected, and now by
a measured factor rather than an assumption.

One caveat on his method, worth saying to him rather than about him: his
reference runs at a 1.5 s interval and the measurement at 1 s, so the
comparison moves two things at once. At equal intervals the gap would be
smaller.

### His two proposals, and where the second one breaks

He arrived independently at cause 2 above -- *"if nothing changed, do nothing.
Don't rebuild and don't advance the packet id"* -- and named the same reserve
unprompted: *"this changes the packet-id cadence, which every BTHome receiver
can observe -- that is the open question"*. So the blocker is not the
implementation, it is BTHome's own semantics, and **rule 2 still sends it to
Gordon**.

His second proposal is to keep the built service data and patch only the
packet-id byte before re-setting it: ~4.5 ms/s instead of ~29. In clear that
works, and the byte is easy to find -- our packet is `[info, 0x00, pid, ...]`,
so index 2.

**It cannot work on a sealed device, which is his own configuration.** The
packet id sits inside the ciphertext, the MIC covers it, and the nonce carries
the counter that has to advance: there is no byte to patch, the packet has to
be re-sealed. His proposal 2 therefore removes the 22 ms of JavaScript for
devices in clear and does **nothing** for his 370 uA. For a sealed device only
proposal 1 saves anything.

### The part that needs nobody's permission

Of his 26-29 ms, **8.5 ms recompute constants**:

- `encodeDeclaration(p.entryIds)` -- `entryIds` is fixed when the plan is made,
  so `FF n id...` is the same byte string every time, and the `FORBIDDEN` loop
  is re-run over it for nothing.
- `stableSortByObjectId` -- the multiset of object ids is identical on every
  call, so the order is too. It is an insertion sort, O(n^2), over a result
  known at plan time.

Precomputing both at `start()` changes **no advertised byte**, introduces **no
cache to invalidate** (the plan only changes at startup) and removes about a
third of the cost. That is strictly safer than his proposal 2, whose full form
-- caching the whole packet -- needs invalidating on `set()`, on `changed()`,
on a revision bump and on each elapsed `readInterval`.

### What his analysis does not see

Only the periodic rebuild. **Cause 1 -- `goFast()` rebuilding on every accepted
write, 112 rebuilds for 100 writes -- is absent from it**, and it is the one
that explains the symptom he reported first: a dimming burst pays a rebuild per
write, and the queue is the stutter.

### So, the plan

1. `goFast()`: the one-line guard. Nothing observable changes.
2. Precompute the declaration bytes and the object order at `start()`. Nothing
   observable changes.
3. The periodic rebuild, and with it the packet-id cadence: **BTHome's own
   specification already answers it, and in @enaon's favour** -- see below. It
   still goes past Gordon, since the module lives in his repository, but as a
   finding with a citation rather than an open question.

### What BTHome says about the packet id -- checked, 2026-10-19

The question looked like a semantic one for Gordon. It is not: it is settled on
<https://bthome.io/format/>, which is the normative page.

- *"The `packet id` is optional and can be used to filter duplicate data."*
- *"should be increased on every change in data"*
- *"BTHome receivers should only process the advertisement if the `packet id`
  is different compared to the previous one."*
- *"This allows you to send multiple advertisements that are exactly the
  same."*

So BTHome's rule is **change-driven, not interval-driven**, repeating an
identical advertisement is explicitly a thing a device may do, and the page
even calls the field *"often not needed"*. **Our per-interval advance is the
deviation**, and it defeats the deduplication the field exists for: a receiver
cannot tell a new reading from a repeat, because every repeat arrives with a
fresh number.

The reference implementation agrees. `bthome_ble/parser.py`,
`_skip_old_or_duplicated_advertisement`: a packet id equal to the last one is
discarded as a duplicate -- *unless* more than **4 seconds** have passed, in
which case it is processed anyway. That is the behaviour a repeating device
wants: its advertisements are deduplicated while they are repeats, and still
processed every few seconds. Home Assistant's availability tracking is not
affected either way, since it counts advertisements received, not payloads the
parser accepted.

**And the sealed case is safe.** `_check_encryption_counter` warns and skips
only on a *decreasing* counter (`new < last`, and only above 100). A repeated
sealed packet carries the *same* counter, which is not decreasing, so it is
decrypted and parsed as usual rather than treated as a replay.

`PROTOCOL.md` says nothing about any of this: `0x00` is reserved at §2.1 and
appears in the worked example at §5, and no cadence is prescribed. Nothing in
the protocol has to change -- this is the module's behaviour, not the wire
format's.

### Applied, 2026-10-19

All three, in `espruino/BTHomeWritable.js` and its generated copy.

**1. `goFast()` rebuilds only when the rate changes**, and returns whether it
did. `handleWrite()` calls `tick()` when it did not, so a write that moved an
advertised value still goes out at once and a write that moved nothing costs
nothing. The `force` re-read the first draft added was dropped: the behaviour
D-050 protects comes from that sensor having `interval: 0`, which the tick
honours anyway.

**2. The plan computes what the plan fixes.** `p.decl` holds the declaration's
bytes and `p.objs` the object list in final order -- with the sensors in it *as
themselves*, so a new reading lands in the object the packet is built from, and
with the packet id and the settings revision as two one-byte objects that are
overwritten per packet. `buildServiceData` now takes those declaration bytes
instead of the entry ids. A rebuild no longer sorts, re-encodes the declaration
or allocates an object per entry.

**3. `tick()` replaces `refreshAdvertising` on the interval timer.** It re-reads
the entries that are due, compares the *encoded bytes*, and rebuilds only if
one moved. `readSensor()` is where the comparison lives, which is also why it is
exported: two readings that encode the same are the same advertisement.

Tests: 246 pass (was 243). The two that stated the old contract were rewritten
-- a tick with nothing moved must now publish *nothing*, and a write republishes
only what it changed -- and the bundle harness gained mutable fake sensors,
because a test that cannot move a reading cannot reach the case. New: a burst of
twenty writes rebuilds once, the declaration and order are settled at plan time,
and a re-read reports movement rather than being assumed.

**The size guard caught the first draft**, which is the point of having it. The
published copy went from 21 761 to 23 489 bytes against a 22 000 budget. Nothing
was raised: the assembly was folded back into `buildServiceData`, the `force`
parameter went, and the long first sentences of eleven block comments were split
so the generator ships the short half -- which is what the guard's own message
asks for. 21 917 now, and only 83 bytes of headroom, so the next change here
pays this bill again.

### Measured, 2026-10-19, on the Puck

`docs/measurements.md` §8 has it all. The headlines, and the surprise:

| | before | after |
|---|---|---|
| 100 plaintext writes | 112 rebuilds | **2** |
| 50 sealed writes | ~56 rebuilds | **0** |
| 25 s idle, stable advertised value | 25 rebuilds | **0** |
| one rebuild, plaintext / sealed | 22 ms / **133-142 ms** | unchanged |

**The sealed rebuild is six times the plaintext one**, which nothing here could
measure before: the nice!nano has no `AES` at all, while this Puck.js has `AES`
without `AES_CCM` -- @enaon's configuration exactly, the `AESCCM` module's
JavaScript fallback over the hardware block cipher. At a 1 s interval a sealed
device was spending 13% of its one thread rebuilding an identical packet, and a
50-write burst queued 7.5 s of CPU behind 0.72 s of writes. That is his stutter,
and it never showed in write latency because Espruino acknowledges a write
before running `onWrite` (median 13.8 ms, sealed, unchanged by any of this).

**The saving depends on the advertised values being stable, and that deserves
saying out loud.** `E.getBattery()` on a CR2032 reads 61, 62, 61; at 1%
resolution that is a real change and therefore a real packet. `single-light.js`,
which gives its battery no interval, still rebuilt 11 times in 20 s -- correctly.
The examples that give the battery `interval: 300000` get the whole saving. So
the fix does not make an advertisement cheap; it stops paying for one that did
not change.

### Offered upstream, 2026-10-19

**[EspruinoDocs#765](https://github.com/espruino/EspruinoDocs/pull/765)** --
`modules/BTHomeWritable.js` and its page, one commit on
`yerpj:bthomewritable-rebuild-on-change` cut from upstream master. 72 additions,
34 deletions across two files.

@gfwilliams had already reached the same conclusion from the other side, and
named the cause before the measurement did: *"This may actually be a
misunderstanding of the original LLM - thinking that it needs to call
setAdvertising in order to advertise. In reality you only need to call it once
and it does the rest in the background."* He also gave the argument that the
packet id's cadence is not merely wasteful but wrong -- *"it might even hurt
(for instance in the case where we have an event we're broadcasting)"*: a
repeated event broadcast carrying a fresh packet id is a duplicate no receiver
can filter. That case is stronger than the current-draw one and is now in the
pull request body.

The diff carries one thing that is not the fix: eleven comment opening
sentences, shortened. The generator publishes the first sentence of each block
comment, so that is how the module stayed inside the 22 000-byte budget rather
than raising it. The body says so, in the paragraph before last, because a
reviewer meeting unexplained comment churn is a reviewer looking for a second
change.

### @enaon's PPK2 verdict, 2026-10-19 -- 235 uA to ~50

He measured the fix rather than taking it on trust, which is the whole reason
this was worth waiting for:

| | |
|---|---|
| before, bindkey and counter report, 1 s | **~235 uA** |
| option 1, do not rebuild when nothing changed | **~50 uA** |
| option 2, inject the counter into the stored payload | **~85 uA** |
| his own baseline, without this module at all | ~45 uA |

So the module now costs about **5 uA** at idle on his board, against 190. And
his conclusion is the one that matters for anyone reading the fix: *"for sure
the cost is not so much calling NRF.setAdvertiing, but the reconstruction of
the payload."*

That is exactly what his own profile had said -- `NRF.setAdvertising` was 3.5 ms
of 26-29 -- and it is why the fix has three parts rather than one: option 1
skips the reconstruction, and the precomputed declaration and object order make
the reconstruction cheaper when it does have to happen. His option 2 (keep the
bytes, patch the counter) is the one that cannot work sealed, and his own
numbers put it at 85 uA against 50 for not rebuilding at all.

He offered a fix of his own and held it back -- *"I do have a fx if you like,
but I think it is best to do it all with one llm"* -- then, an hour later:
*"Super, PPK2 test passed :)"*

### `getTime()` against `Date.now()`, measured on the Puck

His closing note: *"getTime() is faster than Date() (~13%)"*. Measured here,
2000 iterations, loop overhead subtracted:

| | per call |
|---|---|
| `Date.now()` | **240 us** |
| `getTime()` | **162 us** |

He is right, and by more than 13% once the interpreter's own 209 us of loop
overhead is taken out -- which is also why his figure was 13%: in a loop, the
loop dominates.

**Not changed, and not in #765.** The module now calls it once per tick and
once per rebuild, so 78 us per second is 0.008% of the thread: it would be
churn in an open pull request for something no instrument on this bench can
see. It is written down here for the next time that file is opened -- if Gordon
asks for changes to #765, it goes in then, as `getTime()*1000` at the three
call sites in the radio half (the pure half takes `now` as an argument, so the
tests are unaffected).

### Confirmed on @enaon's chip, over USB, 2026-10-19

The other nice!nano -- `CD:F5:77:3A:B2:16`, the one with the SSD1306, which the
owner offered for measurement -- has `AES` without `AES_CCM`, which is
@enaon's path, and a USB cable, which the first nice!nano's measurements did
not have. `docs/measurements.md` §8 has the table. What it adds:

- **a sealed rebuild is 90-91 ms on an nRF52840** against 20 ms plaintext, so
  AES-CCM from JavaScript is ~70 ms of it -- 3.5x the rest;
- **0 rebuilds in 30 s with nothing connected to the radio at all**, which the
  Puck could only approximate, since asking it anything meant connecting to it;
- **0 rebuilds for 100 writes arriving over the air** while the counter was
  read over the cable.

And a cross-check that matters more than any of them: @enaon measured 26-29 ms
per rebuild before the fix on this chip, attributing 8.5 ms to the declaration
and the sort. Both are now computed at `setup()`, and this board rebuilds in
**20 ms** -- which is 26-29 minus 8.5. His number and ours are the same number.

**A bench artifact, recorded so it is not rediscovered as a regression.**
Espruino moves its console to Bluetooth as soon as a central connects, so a
burst counted over USB needs `USB.setConsole(true)`. Pinned that way, the same
hundred writes took 400 ms each rather than 15: the link falls to a slower
connection interval when the console is not on it. It does not touch the
rebuild counts, but it invalidates any latency measured in that configuration
-- and it is worth following up, because a receiver writing several entries in
one connection is not an Espruino console either.

### Merged, 2026-10-20

**[EspruinoDocs#765](https://github.com/espruino/EspruinoDocs/pull/765) is
merged**, by @gfwilliams, at 08:02 UTC, as `4c7d712` -- one commit, two files,
the branch as offered. No review comment, no requested change, no question: the
body carried the diagnosis he had made himself and the numbers @enaon had
measured, so there was nothing left to ask. Sixteen hours from his comment to
the merge.

So `modules/BTHomeWritable.js` on espruino.com is now the corrected module, and
the published copy under `espruino/dist/espruinodocs/bthome-writable/` is byte
for byte what upstream holds -- the invariant
`tools/tests/test_espruinodocs_module.py` checks is also, now, a statement
about the live page.

**What this does to the deferred `getTime()` change.** The condition written
above -- *if Gordon asks for changes to #765, it goes in then* -- never
happened, so the micro-change is still unmade and now needs no coordination: it
rides on whatever next opens that file, and it will not get a pull request of
its own. 78 us per second does not justify asking a maintainer to read a diff.

## D-107 -- what to do about the timer and the rate switch  [DECISION]

**Status:** 2026-10-20, both proposals measured on hardware before being
written, neither implemented. `docs/measurements.md` SS9 has the figures. What
needs the owner is at the end.

### Where they come from

EspruinoDocs#765 merged at 08:02 on 2026-10-20, and @gfwilliams merged it while
saying he still did not like it:

> *"`interval` is 1000, so it still wakes up every 1000ms, just to run `tick`
> which does nothing 299 out of 300 times, because it checks lastRead against
> `battery.interval`? IMO the best thing to do would be to have
> `readAdvertised` return the minimum time until the next thing needs
> updating."*

@enaon agreed, from the position he has held throughout: *"This is what
deepseek implemented in my tests. But I did explain that I need it to save
every uA possible, because we are on a battery powered microcontroler."*

He is right about the arithmetic. `examples/oled-text.js` ships with
`interval: 1000` and a temperature entry at `interval: 30000`, so twenty-nine
wakes in thirty find nothing due.

### P1 -- schedule the next wake instead of polling

Replace `setInterval(tick, st.interval)` with a `setTimeout` that `tick()`
re-arms from the earliest `lastRead + readInterval`, and install none at all
when no advertised entry has anything to read. Three cases must survive:
`interval: 0` (a sensor mirroring a write, D-050) counts as `st.interval` for
scheduling but is still read at every wake, or its due time is zero and the
device spins; `inheritsInterval` stays as it is; and his *"maybe we actually
check for +100 here"* is worth having, so two entries due 80 ms apart cost one
wake rather than two.

His own sketch takes the maximum rather than the minimum and has the sign of
`(now - lastRead) - readInterval` inverted -- he labelled it *"Quick hacky
example"*, so this is a note to the implementer, not a remark to make to him.

**What it is worth: nothing measurable.** Forty empty wakes cost -0.3 ms
against no timer at all, which is this instrument's noise; an empty wake is
under ~10 us of CPU. And @enaon's own PPK2 bounds it from the other side -- the
fixed module idles at ~50 uA against ~45 with it not loaded, so the whole of
what P1 could recover lives inside that 5 uA.

It is still the right thing to do. A timer that wakes to decide it has nothing
to do is a timer that should not have been set, and on a board where something
else is also waking the chip, 1 Hz of avoidable wakes is 1 Hz of avoidable
interference. But it must not be offered as an efficiency fix, because no
instrument here can show the gain.

### P2 -- stop rebuilding the packet to change the advertising rate

`goFast()` and the expiry inside `goIdleAfterTimeout()` both call
`refreshAdvertising()`, which reads every due sensor, re-encodes, re-seals and
advances the packet id -- to change `opts.interval`. Keeping the bytes of the
last rebuild (`st.lastData`) and handing them back to `NRF.setAdvertising` with
the new options does the same job.

| | plaintext | sealed |
|---|---|---|
| a rebuild | 21.6 ms | **92.3 ms** |
| the same bytes published again | 2.3 ms | **3.0 ms** |
| one connect/disconnect cycle, today | 3 rebuilds | 2 rebuilds |

So a sealed device spends **184 ms of its one thread per connection** on this,
and P2 takes it to 6. It is legitimate under BTHome: republishing identical
bytes with the packet id and the counter unchanged is the case the format
explicitly allows (*"allows you to send multiple advertisements that are
exactly the same"*), and a counter that does not move cannot trip
`bthome-ble`'s `_check_encryption_counter`.

It also simplifies `handleWrite`: the `if (!goFast()) tick()` of D-106 exists
only because `goFast()` sometimes rebuilt. With P2 it becomes
`republishRate(); tick();`, and `tick()` rebuilds only if a reading moved.

**This is the one with a number.** It is also the one neither of them asked
for.

### P3 -- `interval: null`, so a device can poll nothing at all

Even with P1, an entry with no `interval` is read at the advertising rate. The
Espruino idiom is the opposite: wake on an event. `interval: null` would mean
*never poll this, I will call `bw.update()` myself* -- from a `setWatch`, an
accelerometer interrupt, a schedule -- and a device whose every entry is
declared that way would hold no timer at all.

### What needs the owner

1. **`interval: null` is a public API addition** (rule 1): three lines of code,
   a paragraph of page, and a wider surface for @gfwilliams to maintain. Not
   mine to add.
2. **The size budget.** The module is 21 917 bytes against the 22 000 this
   project set itself, so P1 and P2 together do not fit. The budget is ours,
   not Espruino's, and `docs/measurements.md` now has the argument for moving
   it: the reviewer reads 22 kB, the chip receives the minified ~14, and QOA --
   the next largest module -- receives 15.2. Recommendation: raise it to 24 000
   and rewrite the docstring's comparison, rather than cut a fourth round of
   comments out of a module whose comments are the only thing defending a
   provisional object ID to a reviewer.
3. **Order.** P2 first, alone, with the measurement; then P1 as tidiness, said
   plainly as tidiness; then P3 if it is wanted. The `getTime() * 1000` of
   D-106 rides on whichever opens the file first.

---

## D-108 — the size budget is raised, and P2 is built  [DECISION]

**Status:** 2026-10-20, ruled by the owner and implemented the same day. P1 and
P3 stay open and were deliberately not written. `docs/measurements.md` §10 has
the before-and-after figures.

### The ruling

D-107 put three proposals and a budget question to the owner. His answer, in
order: *"Adapte le budget de taille en conséquence. Ensuite implémente P2.
Qualifie et vérifie la non régression, mesure les gains. Ensuite on discutera de
P1 et P3."* So: budget first, P2 alone, measured; P1 and P3 discussed
afterwards, with nothing of either in this code.

He also asked, before deciding, whether the merged module already answers
@gfwilliams and @enaon. It does not, and that was said plainly: @gfwilliams
merged #765 while writing *"I still don't like this I'm afraid"*, and what he
wants is P1. @enaon's own PPK2 is the part that is answered — 235 µA to 50 — and
the 5 µA still between 50 and an unloaded board is the part P1 is aimed at and
cannot be promised, by §9's measurement.

### The budget: 22 000 → 24 000

Not trimmed a fourth time, raised, and the docstring in
`tools/build_espruino_module.py` now carries sizes rather than an impression.
Measured 2026-10-20 against the GitHub API and the live site:

* `EspruinoDocs/modules/`, where this module goes: **101** `.js` files, median
  **2 490** bytes, largest `QOA.js` at **19 027**. Ours is the largest of them.
* `EspruinoDocs/devices/`, published at the same `/modules/` URLs: **172**
  files, median **2 776**, largest `wiolte.js` at **40 601**, then `UG96.js`
  35 755, `MPU6050_DMP.js` 34 121, `CCS811_FW.js` 21 688, `VL53L1X.js` 20 918.

So **five module files Espruino already ships are bigger than this budget**, and
three of them are 34–41 kB. The premise of the old docstring — that 22 kB was
already stretching what a reviewer is shown — was wrong in the direction that
mattered.

**One correction to D-107.** It said the chip receives "the minified ~14" kB.
That was an estimate and this project cannot minify, so the figure is replaced
by two that are measured: `tools.espruino_deploy` writes **18 364 bytes** into
Storage, its own comment stripping being the whole of the difference, and the
site's minified twin of the next largest module, `QOA.min.js`, is **15 200**.
The honest claim is that the reviewer reads 22.5 kB and the device loads 18.4,
not that it loads 14.

The published module is **22 478 bytes** with P2 in it, against the raised
budget of 24 000. `tools/tests/test_espruinodocs_module.py` still guards it, and
its failure message now says the budget was raised once, with where to find the
sizes.

### P2, as built

`refreshAdvertising()` was one function doing three things. It is now three:

* `advOptions()` — the advertising options, everything fixed by `setup()`
  except the interval;
* `publish(sd)` — hands the radio a packet, keeps it in `st.lastSd`, and owns
  the fallback-to-a-tiny-packet net of D-022/D-088 (including, now, remembering
  the fallback: what is on air is what a later rate change must republish);
* `refreshAdvertising(cached)` — unchanged in meaning: bump the packet id,
  render, seal, publish.

And one new entry point, `republishRate()`, which hands `st.lastSd` back with
the current options, or rebuilds if nothing has been published yet.

Three callers stop rebuilding and start republishing: the fast window expiring,
`setAdvertisingInterval()`, and a connection. `goFast()` no longer publishes at
all — it moves the rate and says whether it moved — so the connect reaction
became `onConnect()`, and `handleWrite()` became:

```js
const faster = goFast();
if (!tick() && faster) republishRate();
```

`tick()` now says whether it published. That is what keeps a write to **one
advertisement in every case**: when a write moves an advertised reading, the
rebuild carries the new rate in its own options and no separate republication is
needed; when it does not, the republication is the only advertisement. The old
`if (!goFast()) tick()` could not do this, because `goFast()` published before
`tick()` could be asked.

`goFast()` still has to run first even when `tick()` publishes: it is also what
cancels the pending return to idle.

### Why this is legitimate, not a shortcut

BTHome's format says the packet id *"should be increased on every change in
data"* and that *"this allows you to send multiple advertisements that are
exactly the same"*. A rate change is not a change in data. So the packet id does
not move, and on a sealed device neither does the advertising counter — the
bytes being repeated are the sealed bytes, counter included. `bthome-ble`'s
`_check_encryption_counter` only refuses a counter that goes backwards, so an
unchanged one is never a problem. D-106 made the same argument for the timer;
this is the other half of it.

### The gains, measured before and after

Same board, same sketches, same wrapped `NRF.setAdvertising` as §9; the only
difference between the columns is which module is in Storage. The wrapper
compares each payload with the last, so "new packet" is observed, not inferred.

| | before | after |
|---|---|---|
| `bw.setAdvertisingInterval()`, plaintext | 28.0 ms | **12.5 ms** |
| `bw.setAdvertisingInterval()`, sealed | 98.2 ms | **14.1 ms** |
| new packets, out of five such calls | 5 | **0** |
| one connect+disconnect cycle, sealed | 2 advertisements, 2 new | 2 advertisements, **0 new** |

At 94.5–95.2 ms per sealed rebuild, measured in the same runs, **a sealed
connection spends about 7 ms of the single thread where it spent 189**; a
plaintext one 7 where it spent 47. What is left in `setAdvertisingInterval()` is
its own bookkeeping, not a packet: 3.4 ms of radio call and ~10 of walking the
entries and reinstalling the interval timer.

A rebuild itself did not get slower (94.45 → 95.18 ms sealed), which is the
other half of what a before-and-after is for.

### No regression

* **253 node tests** (246 before, seven new ones for this), **292 pytest**,
  `eslint` clean.
* One existing test changed meaning and was rewritten rather than deleted:
  *"a write republishes what it changed, and nothing else"*. On a device whose
  advertising mirrors the write it still asserts a new packet; on one whose
  advertising does not, the last publication is now the same bytes at the new
  rate, so it asserts equality. That is the behaviour change, stated as a test.
* The device-side suite: `tools.regression` against the baseline recorded on `7b9cb57`, with the new module deployed to both boards: **fourteen checks, seven per device, all ok, "no regression" on both**. The write itself did not move (Puck 35.8 → 35.9 ms, nano 43.5 → 42.9), and both first-command medians came in faster than the baseline (2.392 s against 3.222, 3.110 against 5.136).
* The bench is as it was found: the nano boots `examples/oled-text.js` from
  flash, the Puck `examples/light-loop.js`, both with the new module in Storage.

### The `getTime()` micro-change rode along, as D-106 said it would

`Date.now()` is gone from the module: `getTime() * 1000` in `refreshAdvertising`
and in `tick`, 240 µs a call down to 162. The linter's Espruino globals lost
`Date` and gained `getTime`; the test harness gained
`getTime: () => Date.now() / 1000`, since Node has no such builtin.

### Still open

**P1** (@gfwilliams') and **P3** (`interval: null`) are untouched, by the
owner's instruction, and D-107's description of both still stands. The one thing
worth carrying into that discussion: P1's case is correctness, and §9's
measurement says it is worth nothing on an instrument. It should be offered as
tidiness, which is also how it should be written — not as a power fix.

---

## D-109 — P1: the device wakes when something is due, or not at all  [DECISION]

**Status:** 2026-10-20, ruled by the owner (*"Fais P1"*) and implemented the
same day, after D-108 shipped P2. P3 is still open and untouched.
`docs/measurements.md` §11 has the figures, such as they are.

### What it replaces

`setInterval(tick, st.interval)`, installed by `setup()` and re-installed by
`setAdvertisingInterval()`, which was the module's only periodic consumer.
@gfwilliams' objection, written while merging #765:

> *"`interval` is 1000, so it still wakes up every 1000ms, just to run `tick`
> which does nothing 299 out of 300 times, because it checks lastRead against
> `battery.interval`? IMO the best thing to do would be to have
> `readAdvertised` return the minimum time until the next thing needs
> updating."*

### What was built

Two functions and a constant, in front of `tick()`:

* `nextDue(now)` — the milliseconds until the soonest advertised entry falls
  due, or **null** when no entry ever does. An entry with `interval: 0` is read
  at every wake (D-050), so for scheduling it counts as the advertising
  interval, which is the rate the old `setInterval` gave it.
* `schedule()` — clears any armed timer and arms `setTimeout(tick, wait +
  READ_SLACK)`, or arms nothing at all when `nextDue` is null.
* `READ_SLACK = 100` — @gfwilliams' number. A timer that fires a hair early
  finds nothing due, publishes nothing and arms itself again for a
  millisecond's time: two wakes where one would do.

`tick()` now ends with `schedule()`, which is what makes the chain
self-sustaining and also covers `handleWrite()`, which calls `tick()`. The
other four callers are `setup()`, `update()`, `changed()` and
`setAdvertisingInterval()` — every path that re-reads an entry or changes an
interval re-arms the wake, because `lastRead` has moved under it.

**The cost, stated plainly:** an advertised entry is re-read at its own interval
plus up to 100 ms. The page says so.

**Not copied from his sketch**, which he called hacky himself: it takes the
`max` of the waits where the earliest deadline is the `min`, and its
`(now - lastRead) - readInterval` has the sign the wrong way round. The idea is
his; these two are typos in a forum post and reproducing them would have been a
poor way to thank him.

### What P1 is worth, and what it is not

Nothing a current meter can see, and that is measured, not assumed: §9 weighed
40 empty wakes at **−0.3 ms** over 2 697 interpreted loop iterations, which puts
an empty wake under 10 µs, and @enaon's PPK2 bounds everything P1 could recover
inside the **5 µA** between the fixed module and an unloaded board.

So it ships as what it is: the right shape. A device with nothing to read now
holds no timer, a battery at five minutes is read at five minutes rather than
inspected three hundred times, and `readAdvertised` is no longer asked a
question whose answer was known before it was called. Offering it to @enaon as
a power fix would be offering a number this bench cannot produce — and he has
said twice what he needs, so the honest thing is to say which of the two
proposals had the number.

### A bug found on the way in

`setup()` never disarmed the previous run's timers. The line that looked like it
did — `if (st.timer !== undefined) clearInterval(st.timer)` — ran *after* `st`
had been replaced by the new state object, where `timer` is always `undefined`,
so it cleared nothing. A device whose `setup()` ran twice kept both timers, each
calling into whatever state was current; D-088 fixed exactly this for the
connect handlers and missed it here.

Both handles are now taken before the assignment, the pending return to idle
included — a timer belonging to a connection to a device that no longer exists.
Found by a new test that expected no timer and found one, which is the argument
for writing the test that should trivially pass.

### The cadence, on hardware

Watching `lastRead` on the nano for 75 s, with the die temperature at `interval: 30000` inside a 1000 ms advertising interval: **31 000 ms between reads before P1, 30 104 after**. The fixed tick was the less exact of the two, which nobody expected -- a 30 s deadline inspected once a second is only noticed at the first tick past it, so the quantisation was a whole advertising interval where P1's slack is a known 100 ms. Reads still happen, three in the window either way. `docs/measurements.md` §11.

### No regression

* **260 node tests** (253 before: six for P1, one for the timer leak), **292
  pytest**, `eslint` clean. The test harness now records a timeout's function
  name, which is how a test tells the read timer from the return to idle — the
  read timer used to be a `setInterval` and needed no telling apart.
* Two existing tests were rewritten rather than deleted: the parameterised
  *"the periodic tick rebuilds only when a reading moved"* now takes the armed
  wake instead of the interval handle and expects `interval + 100`, and *"it
  stays fast for a while after the receiver goes away"* now ignores the read
  timer when it counts pending timeouts.
* The published module is **23 353 bytes** against the 24 000 of D-108, which
  is why that budget was raised first.
* `eslint`'s Espruino globals lost `setInterval` and `clearInterval`: nothing in
  the module or the examples calls either any more.
* `tools.regression` on both boards against the `7b9cb57` baseline: **"no regression"** twice, thirteen of fourteen checks plain `ok`, the write itself 35.8 ms on the Puck and 43.3 on the nano. The exception is a *fast* outlier the tool flags on principle (nano first-command p90 4.176 s against 14.993) plus a 0.958 delivery rate on the nano, inside the 0.900 allowed.

### Still open

**P3** — `interval: null`, an entry the device polls itself. Unchanged from
D-107: a public API addition, three lines of code, a paragraph of page, and a
wider surface for @gfwilliams to maintain. Not mine to add.

---

## D-110 — P3 is Gordon's to rule on, not ours to write  [DECISION]

**Status:** 2026-10-20, ruled by the owner. **P3 is deferred, and it is deferred
to a conversation, not to a free slot.** Nothing of it is implemented, and
nothing should be until @gfwilliams has answered.

### The ruling, as given

> *"P3 doit être exposé à Gordon, il donnera son avis sur le principe et sur
> l'éventuel moyen d'implémentation. J'imagine qu'on pourrait aussi avoir un
> truc du genre `interval: 'onlyNow'` ou `interval: 'atAdvertisingRate'`, sur le
> principe, syntaxe à reformuler bien sûr. Laisse donc P3 pour une discussion
> ultérieure."*

Two things are being asked of him, and they are separate: **the principle** —
should an entry be able to say that it is never polled, that the device will
announce it? — and **the means**, which is where his own module's idioms decide
what the option should look like.

### Why it needs him rather than a flag

Rule 1 of CLAUDE.md puts `[DECISION]` items with the owner, and this one goes a
step further: it is a public API addition to a module @gfwilliams maintains and
has not agreed to. Every other change in D-106, D-108 and D-109 was behaviour
behind an existing option. P3 adds vocabulary, and vocabulary is the part of a
module a maintainer lives with.

### What the vocabulary question actually is

Today `interval` on an entry already carries three meanings, which is the
discussion's real subject:

| written | means |
|---|---|
| `interval: 30000` | read at most every 30 s |
| absent | inherit the advertising interval, and follow `setAdvertisingInterval()` |
| `interval: 0` | read at **every** wake, which is what D-050 needs for a sensor measuring the effect of a write |

P3 would add a fourth — *never poll me* — and `null` is the obvious spelling and
the worst one: it is what a forgotten variable looks like. The owner's own
suggestion is to say it in words instead, `'onlyNow'` or
`'atAdvertisingRate'`, and he says himself the wording wants rework. Noted here
for the discussion rather than settled: strings would also let `0`'s meaning be
spelled out instead of inferred, which is the part a reviewer trips on.

### What to carry into the thread

* the principle: event-driven entries, which is the Espruino idiom —
  `setWatch`, an accelerometer interrupt, a schedule — against this module's
  current assumption that everything advertised is polled;
* that a device whose every entry were declared that way would hold **no timer
  at all**, which is the end of the road D-109 started down;
* the cost side, honestly: P1 bought nothing on a current meter (§9), and
  there is no reason to expect P3 to buy more. It buys the right shape for a
  device that already wakes for its own reasons;
* the three existing meanings of `interval` above, because whatever is added
  has to live with them;
* and that the implementation is three lines, so the discussion is about the
  surface, not the work.

### Not now

No branch, no flag, no `[DECISION]` constant to be switched on later: a flagged
half-implementation of a public option is worse than none, because the next
person reads it as settled. D-107's P3 paragraph and this entry are the whole of
it until he replies.

---

## D-111 — the chain test: Home Assistant in the loop  [VERIFY]

**Status:** 2026-10-20, written and run on commit `06a3da0` at the owner's
request: *"Pour P1 et P2, je veux que tu établisse un scénario de test crédible
comprenant aussi HA, pour avoir toute la chaîne, qualifiée."*
`tools/chain_test.py`, `docs/chain-test.md`, `docs/measurements.md` §12.

### Why the device was not enough

D-108 and D-109 changed *when the module publishes* and *when it reads*. Half of
each claim belongs to the receiver:

* P2 republishes the bytes already on air for a rate change -- same packet id,
  same encryption counter. A receiver that read an unchanged counter as a replay
  would have broken encrypted devices only, and silently.
* P1 reads each entry on its own schedule. A device that woke correctly but
  stopped reading would look healthy on the console and go stale in Home
  Assistant.

`tools.regression` answers *does a command arrive, and when*. Neither of the
above is that question.

### The eight checks

| | asserts | catches |
|---|---|---|
| A | the integration is loaded, every entity of both devices exists and is not `unavailable` | a config entry that failed to return; zero-config broken |
| B | the `interval: 0` illuminance reaches HA at the advertising rate: >= 10 reports in 30 s, no gap over 5 s | P1 scheduling the fast entry wrongly, or not at all |
| C | the 300 s battery reaches HA once or twice in 320 s, 280-340 s apart if twice | P1 reading a slow entry far too often -- @gfwilliams' objection, at the far end of the chain |
| D | a command lands and is acknowledged on both boards | the write path, both kinds of entity |
| E | a write through HA moves what HA measures: the illuminance follows the light | the closed loop, through HA rather than a private BLE link |
| F | ten commands in a row all arrive and the tenth is what stands | @enaon's dimming burst, now that `handleWrite` publishes once |
| G | the fast window opening and closing is invisible | P2's republication mistaken for new or corrupt data |
| H | Home Assistant logged nothing about any of it | everything else, cheaply |

**B and C together are P1 seen from outside**: one self-arming timer serving a
one-second entry and a five-minute one, each at its own rate, on one device.

### The sealed half, where the bench cannot reach

The bench's Home Assistant has no encrypted device configured -- no config entry
carries a bindkey, and creating one needs the config flow -- so P2's sealed
claim is qualified in the suite instead, against the library Home Assistant
actually parses with (`tools/tests/test_bthome_ble_tolerance.py`):

* **the same sealed advertisement three times over** keeps verifying and keeps
  its values. `bthome-ble` accepts a repetition whose counter has not moved,
  which is what P2 depends on;
* **a counter that goes backwards** is what it does refuse, and it refuses by
  *skipping the advertisement and keeping the last good one* -- a warning and
  stale data, not an exception. Worth having written down: that is the failure
  P2 had to avoid, and it would have been invisible.

### The run

**Every check passed, first time, exit 0** -- `the chain is qualified`. The figures worth keeping: the `interval: 0` illuminance reported **11 times in 30 s** and **140 times** across the 320 s window; the 300 s battery **once** in that same window; ten commands in a row **10/10 delivered**, median 0.38 s; the closed loop **75 lx off against 540 lx on**, an uncovered Puck and still a factor of seven; **15 reports across the fast window closing**, nothing unavailable; and **nothing new in the log**. `docs/measurements.md` §12 has the output.

### Two things it found before it had finished

**1. `tools.ha_probe` was reporting an unread log as a clean one.** `/api/error_log`
is gone in Home Assistant 2026.7 and answers 404; `ha_probe` caught the
`HTTPError` and printed `nothing`, which reads as *the log is clean*. Every "Log
lines mentioning ... : nothing" this project has printed since that release
meant *nothing was read*. The chain test now reads `system_log/list` over the
WebSocket, and `ha_probe` says the endpoint is gone instead of implying a clean
log.

**2. Home Assistant had logged two malformed advertisements attributed to these
boards**, both having lost the `0xFF` declaration byte, which makes
`bthome-ble` read the rest as objects and warn that object ids are out of order:

```
Espruino b216 B216: ... payload: 000d0279ff009005
Puck.js f7b9 F7B9:  ... payload: 00e201530528d30001001e
```

What the boards actually advertise was captured at the same time and parses
cleanly, in ascending order, with the declaration last:

```
nano  400010026009ff0153      -> packet id 16, temperature 24.0, declaration [0x53]
puck  400041015305d4d200ff011e -> packet id 65, battery 83, illuminance 539.72, declaration [0x1e]
```

The Puck's logged payload differs from a real one in **exactly one byte** --
`ff` where the declaration starts, read as `01` -- and the nano's loses four.
The module cannot produce either: the declaration's bytes and its position are
computed once by `setup()` and never touched again (D-106), and both captures
show them intact.

A three-minute passive scan from this host counted **174 advertisements from the two boards and none malformed** (`tools.adv_health`, written for this). The same scan is worth keeping for another reason: the nano advertised **57 times with one single payload**, its die temperature not having moved, which is D-106 and D-109 seen from outside. The chain test's own run logged **no repeat** of the two warnings either.

So this is recorded as **a receive-path observation, not a module defect**, and
the chain test's check H is what will say whether it recurs. If H ever fails
with that warning, capture the advertisement before suspecting the module.

---

## D-112 — a tutorial page, because the reference page already exists  [DECISION]

**Status:** 2026-10-20, written at the owner's request and awaiting his review
before anything is offered to @gfwilliams.

### What was asked, and what was found

> *"Certains modules ont leur propre page explicative sur Espruino, avec lien
> vers le module js, petit exemple etc. Propose moi une page du genre, je
> voudrais la soumettre en même temps à Gordon."*

The page of that kind **already exists and is already merged**:
`espruino/espruinodocs/BTHomeWritable.md`, 11 kB, upstream since 12 October,
live at `/BTHomeWritable` once the site next rebuilds. It is a module reference
-- options, methods, the packet budget, the notes -- and it is the right shape
for `modules/`.

What EspruinoDocs keeps separately, and what this project did not have, is a
**tutorial**: `tutorials/*.md`, somebody being walked through building one
thing. Two BTHome tutorials are already there -- *BTHome Setup* (2 920 bytes)
and *BTHome Door Sensor* (2 693) -- and they set the family, the length and the
tone: second person, one job, the whole sketch in a single block, links out
rather than explanations in.

### What was written

`espruino/espruinodocs/tutorials/BTHome Light Switch.md`, 5.3 kB, for
`/BTHome+Light+Switch`: a Puck.js LED switched from Home Assistant, what the
console prints, what the device page looks like, then the same device offering
a setpoint and a line of text. One screenshot, in the sibling folder named
exactly as the page, which is what every illustrated page upstream does.

It is longer than the two BTHome tutorials for one reason worth keeping: it has
to say that the object id is a proposal and that receiving it needs the HACS
integration. Hiding that would make the page a trap.

**The code on it is not written for the page.** It is `examples/single-light.js`
with the repository's long comments traded for a reader's short ones, and
`espruino/test/tutorial.test.js` lifts the JS block straight out of the markdown
and runs it against the real module: setup advertises `4000010161ff011e`, the
console prints `writable entries: 30` exactly as the page promises, and a write
of `1E 01` lights LED1. A page's code is the easiest thing in this repository to
leave behind, because nothing imports it -- D-089 is the same lesson, about a
comment that described an upstream module as it had been months earlier.

The numbers on the page are this bench's: **36 ms** for the write itself on a
Puck.js, about **half a second** for a command when the device has just been
used and **one to five seconds** when it has been idle (§1, and the regression
baseline of 2026-10-20).

### For the owner

1. **The title and the slug.** *BTHome Light Switch* sits next to *BTHome Door
   Sensor* and *BTHome Setup* deliberately. If @gfwilliams would rather have
   *BTHome Writable* or something naming the module, that is his tree.
2. **The screenshot** shows a device with three controls -- light, setpoint,
   text -- taken from this bench on 15 October, under the *More than a switch*
   heading rather than next to the minimal sketch, so that what it shows is
   what the text beside it describes.
3. **When to offer it.** It can ride the next pull request with P1 and P2, or
   go on its own. Riding the same PR means one review of three files instead of
   two reviews; going alone means the module changes are not held up by a
   discussion about prose.

---

## D-113 — the tutorial page is set aside  [DECISION]

**Status:** 2026-10-20, the same evening it was written. The owner read it and
said so plainly: *"Je n'aime pas. Mets le travail de côté, en mentionnant que
lorsqu'on le reprendra il faudra clarifier le contenu."* D-112 is superseded on
that point: the page is **not** offered to @gfwilliams with the next pull
request.

**What that means in the tree.** The page and its folder stay where they are,
in `espruino/espruinodocs/tutorials/`, with `espruino/test/tutorial.test.js`
still running its code, so nothing has to be rebuilt from memory later. Two
things were undone:

* `TUTORIALS` in `tools/build_espruino_module.py` is now empty, so the pull
  request's folder stops carrying the page and its screenshot;
* the reference page's *References* section no longer links to
  `/BTHome+Light+Switch`. A link to a page nobody has submitted is a 404 on
  somebody else's site.

**When it is picked up again, the content is the first thing to settle**, not
the wording and not the images. The fault was not itemised, so the first move is
to ask what should be clearer rather than to redraft and hope. Worth putting to
him then, because they are the questions the draft answered by itself: who the
page is for (somebody who has already got BTHome working, or somebody starting
from nothing), what it must carry about the proposal's status without becoming
a page about the proposal, and whether it is one page or two — the switch, and
then everything else.

**One piece of its content is settled in advance.** *2026-10-25.* The
advertising interval is the largest effect on responsiveness a user can reach:
§16 measured a command landing in 0.7 to 3.4 s at 1000 ms and in 4.5 to 6.7 s at
3200 ms, which is a factor nothing in the integration can match. It was proposed
for the reference page, since that is the page a user of the module reads, and
the owner's call is that it belongs in the tutorial instead: *"On le
mentionnera dans le tutoriel."* So the reference page stays silent on it and the
tutorial owes it a paragraph, alongside the content questions above. It is said
in the open in espruino#8024 as of 2026-10-25, which is where a user looking for
it will find it until the page exists.

Nothing else changes: P1, P2, the budget and the chain test are unaffected.

---

## D-114 — what a neutral audit of the module found  [VERIFY]

**Status:** 2026-10-20. The owner asked for an independent pass over
`espruino/BTHomeWritable.js`: *"Demande à un agent neutre de rapidement auditer
le module pour voir si des bugs s'y trouveraient."* It was given the file, the
runtime's constraints and the protocol, and none of this session's conclusions.
It came back with ten findings. **All ten hold**; every mechanism below was
re-read in the source before being accepted.

### Two of them were introduced the same day, by D-109

**A wake that threw stopped the device reading for ever.** `setInterval` fired
again whatever `tick()` did; a `setTimeout` that re-arms itself from inside the
work does not, and `schedule()` is the last thing `tick()` runs. So any
exception on the way -- a sensor not ready, a `get()` of its own, a packet the
radio refuses, a text entry that outgrew the packet after boot -- left no timer
armed at all. Silently: `onError` was never told, and the radio went on
repeating the last packet, so a receiver saw a healthy device whose values never
moved again. Fixed with `wake()`, which is what the timer calls now: it reports
to `onError` and re-arms at the advertising interval, which is the rate the
fixed timer retried at. Not sooner, or a sensor that throws every time becomes
a busy loop, its `lastRead` never having moved.

**A `setup()` that threw disarmed the device that was running.** D-109 took the
old timers' handles before `st` was replaced, which was right, but did it
*before* building the new state -- and that state is built by `planPacket()`,
which refuses a packet that does not fit, an entry without a length, an interval
out of range. The old device then kept its plan and lost its timers: still
advertising, frozen, until some later `setup()` happened to succeed. The new
state is now built into a local first, and the swap happens only once it exists.

### One it made worse

**A clock that moves backwards** -- `setTime()`, an RTC resynchronising --
leaves `lastRead` in the future, where nothing is ever due. Under the fixed
timer that cost one interval of reads; under D-109 the wake is armed for the
length of the jump, measured at **910 100 ms** for a 900 s step. `nextDue()` now
treats a `lastRead` in the future as read now, so the next read is one interval
away rather than one jump.

### Three that were already there, and ship in the same PR

* **A `set()` that throws escaped into the Bluetooth stack.** The device's own
  handler was called outside `handleWrite`'s `try`, so a busy bus or an absent
  display took `goFast()` and the re-read with it, told `onError` nothing, and
  left the characteristic holding the bytes the central wrote: exactly the state
  D-092 exists to prevent, and on a sealed device a write-direction ciphertext
  where S4.3 promises the current value.
* **A refused first packet left a device that could be reached but not used.**
  `publish()`'s fallback keeps the device findable (D-022, D-029), but
  `setup()` threw before arming the timer or subscribing to the radio, so it
  would never read a sensor again nor react to a connection. Both now sit in a
  `finally`, and the error still reaches the caller.
* **`update()` did not re-read every sensor**, which is what its own
  documentation promises. `renderServiceData` skips an entry whose interval has
  not elapsed, so `update()` published a packet carrying values it had not read,
  under a *new packet id* -- which is precisely what tells a receiver the data
  is fresh. Worse than publishing nothing. It now clears `lastRead` first.

### Four left open, deliberately

They are older than this work and none of them is reachable by accident:

1. **A second `setup()` with no writable entry** leaves the previous run's
   characteristics and their `onWrite` in place, with a captured `w` that the
   new plan no longer has. A write then throws a `TypeError` in the error path
   itself (`w.readable`), which escapes. `handleWrite` is not robust to an
   absent `w`.
2. **`writableSpec` probes the encoder** with `enc(e,1)` and `enc(e,2)` and
   assumes "id plus scaled value". `{type:"dimmer_event"}` yields `scale: 258`
   and turns a write of `3c 02 05` into `set(4.97)`; `{type:"raw"}` yields
   `id: 0x01`, battery. Both are meant to be declared by `id`, and
   `button_event` says so by throwing, but these two pass.
3. **`toKey()` does not check the length of an array bindkey.** `[1,2,3]` is
   accepted, and every receiver then reports a key that is not at fault --
   the false diagnosis D-088 was written to remove.
4. **`advMark` is not kept inside 32 bits.** `noteAdvCounter` does
   `counter + ADV_STRIDE` without `>>> 0`, unlike the write counter, and each
   `setup()` claims a stride of 10^6. After about 4295 of them the mark passes
   2^32 while the counter on the wire wraps to a value it has already used:
   nonce reuse under the same key, and a counter that *decreases*, which
   `bthome-ble` refuses. 4295 boots is long for a product and not long for a
   board being developed on.

### What it cost in bytes, and what was paid

The six fixes took the published module to 24 705, over the 24 000 of D-108.
**474 bytes were recovered first** by shortening the sentences they publish:
the generator publishes the first sentence of each block comment, and three of
mine had grown into paragraphs. One redundant `clearTimeout` went too. The
budget was then raised to **25 000** for the 176 bytes that remain, which are
the fixes themselves. The guard fired, which is what it is for.

### How it was checked

Six tests, one per fix, in `espruino/test/bundle.test.js`, and the fake board
gained a clock a test can move backwards. 269 node tests, 294 pytest, lint and
format clean.

## D-115 — EspruinoDocs#766, and the sealed half of the audit tests

**[EspruinoDocs#766](https://github.com/espruino/EspruinoDocs/pull/766)** --
*BTHomeWritable: wake when something is due, repeat rather than rebuild* --
opened 2026-10-21 from `yerpj:bthomewritable-schedule-and-repeat` onto
`espruino:master`. Two files, `modules/BTHomeWritable.js` (24 125 bytes) and
`modules/BTHomeWritable.md`, +141/-33. It carries D-108 (publish the bytes
already on air for a rate change), D-109 (schedule from the next entry due),
`getTime()*1000` from D-106's note, and the six fixes of D-114. It does not
carry the tutorial (D-113) or P3 (D-110).

The commit mirrors #765's shape: no attribution trailers, authored as
`jipe_rey@hotmail.com`, which is how the previous two were merged. The body is
ASCII only -- #765's was published with mojibake where its em dashes had been.

### The audit tests in encrypted mode

The six tests of D-114 all ran in clear, which proved the shared paths and
nothing about the mode where a stopped device is hardest to notice: a sealed
device that froze repeats a packet under a counter the receiver has already
accepted, and there is no plaintext left for anyone downstream to find stale.
**Five of the six now run with a key as well.** The sixth, a user `set()` that
throws, is not reachable in that harness -- its stub cipher cannot open a write
by design -- and the sealed write path is held to the shared vectors in
`ccm.test.js` and `vectors.test.js` instead.

The capacity one is better in encrypted mode than in clear: the counter and the
MIC spend 8 of the bytes, so the same entry list that fits plaintext is refused
sealed, and the test asserts both directions.

**Each was checked against a mutant** of the module with its own fix reverted
and nothing else. That mattered: reverting to the whole pre-fix module made
four of the five fail for the wrong reason, because the read timer was renamed
`tick` to `wake` in D-114 and the harness looks it up by name.

It also caught a vacuous test. `renderServiceData` reads an entry whose
`readInterval` is `0` on every wake without asking whether it is due, which
stamps `lastRead` back into the present -- so an entry at `interval: 0` cannot
exercise the backwards-clock clamp at all. Only an entry with an interval of
its own can be skipped, and so be left with a `lastRead` in the future. The
test now sets one up.

### Two comments the published module was showing

Found while reading the pull request's own diff rather than the source. The
state swap's comment had stayed above the state literal when the `clearTimeout`
moved below it, so the published module introduced `const next = {` with a
sentence about disarming timers; its substance is now with the code that
disarms them. And two of the page's new paragraphs were hand-wrapped badly,
breaking a quotation from bthome.io across four short lines.

Reading the generated copy as a reviewer would is worth doing before every
pull request: the generator publishes the first sentence of each block comment,
so a comment that drifts from its code drifts in public.

### How it was checked

274 node tests, 294 pytest, ruff and eslint clean. No behaviour changed after
`207784e`, so the hardware measurements of §12 still stand.

## D-116 — @enaon's wrong-object reads, reproduced: a stale GATT table  [INCIDENT]

**Reproduced on this bench, 2026-10-21**, after seven conditions had failed to.
What was missing was not load and not encryption: it was a device whose **GATT
table changes while its declared object-id list does not**.

### The recipe

`espruino/bench/many-writables.js` with his entry list, sealed, then installed
again with `counterReport` turned off. The declaration is `[0x1E, 0x1E, 0x09]`
either way, so the entry list Home Assistant compares against has not moved;
the GATT table has, because the counter characteristic is gone. Home Assistant
kept its cached table, and the reads that followed landed on handles that no
longer mean what the cache says:

```
CD:F5:77:3A:B2:16: entry 2: read object 0x09, expected 0x1E
```

His line, in our own words: entry 2 is a `light` and `0x09` is entry 3's
`count`. Three occurrences in one run of ten presses, two more in the next, and
it does not heal: that is his 43 occurrences in 29 minutes.

**It authenticates.** A read's nonce binds the MAC, `0xFCD2`, the direction byte
and the counter, never the entry (PROTOCOL.md section 5). So another
characteristic's sealed value opens perfectly, and the object-id check in
`protocol.py` `decode_object` is the only thing between a stale handle and a
wrong value shown as state.

### The asymmetry, which is the defect

The write path already handles this, and says so in the log:

```
characteristic 2faa0001-...: not in the GATT table; the cached table has been
dropped, so the next write will rediscover it
```

`async_read_all` does not. A characteristic the cached table does not offer, or
offers without a `read` property, is skipped with `continue`, and the method
returns `not failed`, which is `True`. Nothing read, success reported, the
settings revision marked read, the log silent. Three runs earlier in the day
showed that face of it: 21 connections, 0 reads, 0 log lines, the entities at
`unknown` for ever, while writes kept working perfectly.

The cached table is dropped only when the **declared layout** changes
(`coordinator.py`, around line 230). Forcing that with `--resetup 2` made reads
resume on the next connection, which is how the cause was confirmed.

### What clears it

**A Home Assistant restart is enough**: 13 connections, 7 state writes, three
live entities, 0 wrong-object reads immediately after one. The device does not
have to be removed and added again. A failed *write* also clears it, which is
why a device in this state still takes commands -- and why the fault can sit
there unnoticed: the thing the user exercises is the thing that heals.

### What to change  [DECISION]

1. **The read path must not skip in silence.** A declared, readable entry whose
   characteristic is missing from the cached table is a reason to drop that
   table and retry, exactly as the write path does, and a reason to log.
2. **A wrong object is evidence of a stale table**, not only of a bad device:
   `decode_object` refusing an object id should drop the cache too.
3. Both are in `custom_components/bthome_writable`. The Espruino module did
   nothing wrong in any of the ten conditions run today.
4. Separately, and the owner's to decide with Gordon: **the read nonce does not
   bind the entry**, so a mixed-up read cannot be caught by the crypto. Binding
   the characteristic index into the nonce would make this class of fault
   impossible rather than merely detectable.

## D-117 -- a write through the ESP32 proxy is lost without a word  [INCIDENT]

**Found 2026-10-21, on the owner's own Puck.js**, the afternoon of D-116 and in
the same family: Home Assistant reports a write it did not deliver. This one
needs no stale cache to do it.

### The report

The owner could no longer switch the lamp off from the `bthome_writable`
control. Home Assistant's history shows four commands between 14:27 and 14:28,
state flipping each time, and **not one line in the log**: no write failure, no
warning, nothing.

### What the device said

The Puck answers every question itself, over its UART service, and its answers
clear its own code entirely.

| asked | answer |
|---|---|
| firmware, module | Puck.js 2v27, `BTHomeWritable` from the module cache |
| the sketch | `{ type: "light", set: function (v) { lamp.on = v; apply(); } }`, `apply()` being `digitalWrite(LED2, lamp.on)` |
| `1e 00`, `1e 01`, `1e 00` written to `2FAA0001` from this host | `lamp.on` and LED2 followed all three times, no `onError` |
| the real GATT table | one writable characteristic, `2faa0001` at handle 18, write only |

So the device, the module and the sketch are correct, and the same bytes on the
same characteristic work when they come from a different central.

Then Home Assistant was asked to do it, with `console.log` parked in an array
on the board for the duration -- the owner's `onError` prints to a Serial1
console nothing on this bench reads, which is why a refusal would have been
invisible to him. **The array stayed empty and `lamp.on` never moved**, while
Home Assistant answered HTTP 200 twice. Nothing arrived; it was not a refusal.

### Which radio, and that is the whole answer

A second `NRF.on("connect")` installed for the experiment named the central:

| path | the device saw | the lamp |
|---|---|---|
| proxy enabled | `connect a4:f0:0f:1f:10:22`, the ESP32 | unchanged |
| proxy disabled | `connect b8:27:eb:5f:dd:bf`, the Pi | **switched** |
| proxy enabled, after a Home Assistant restart | `connect a4:f0:0f:1f:10:22`, disconnect reason 40 | unchanged |

Writes to this device through the ESPHome Bluetooth proxy are acknowledged and
never land. Through the Pi's own adapter they land every time. **A restart does
not help**, which is what separates this from D-116: there is no stale table to
drop here, and `load()`ing the sketch afterwards rebuilt the table anyway.

The proxy should not have been chosen at all: over 40 s of listening it did not
hear this device once, while the Pi heard it 24 times at -76 dBm. It is 12 m and
two walls away. Why `async_ble_device_from_address(connectable=True)` returned
the far scanner is not established here and belongs to `habluetooth`.

### Why our side cannot tell  [DECISION]

`_write_characteristic` writes and takes the GATT acknowledgement as proof. Over
a local adapter that is nearly true. Over a proxy the acknowledgement is
produced on the far side of Wi-Fi by a device that is not the one being written
to, and §4.2's whole confirmation model rests on it.

1. **Prefer a source that currently hears the device.** The scanner list is
   available; choosing a connectable source that has not heard the device in a
   minute over one that hears it every second is a choice we can decline.
2. **A write that reports success must have evidence of it.** For a readable
   entry, the read-back we already perform elsewhere is that evidence. For a
   write-only entry there is none, and the honest form is to say so rather than
   to promise delivery.
3. This is the same defect class as D-116: ours is an interface that cannot
   fail. Both belong in `custom_components/bthome_writable`.

### For the record

Found while answering "why can I no longer switch the lamp off", and the trigger
was this agent re-enabling the proxy entry an hour earlier at the owner's
request -- an entry that had been left disabled by an unfinished run. The fault
was there all along; enabling the proxy is what revealed it.

Unrelated but seen: `E.getErrorFlags()` on that Puck returns `LOW_MEMORY`, with
1640 blocks free after a fresh `load()`.

## D-118 -- the read path, repaired, and what @enaon's edited reply changed

**2026-10-21, branch `fix/d116-stale-gatt-cache`.** D-116 items 1 and 2, with
one refinement the report itself forced, and the diagnostics that would have
made the report unnecessary.

### What changed

`protocol.py` gains `StaleEntry(ProtocolError)`, raised by `decode_object` for
one case only: an object id belonging to another entry. It is told apart from a
wrong length or trailing bytes because it alone has a remedy. The payload is not
the device's fault, and reading the same handle again would fail the same way.

`coordinator.py` gains `StaleTable` and splits `async_read_all` in two. A pass
is `_read_pass`, and it raises `StaleTable`, after dropping the cache, on either
piece of evidence that the table is wrong: a declared entry whose characteristic
is **absent**, or a read that answers **another entry's object**. `async_read_all`
then runs a second pass on the rediscovered table, and a second failure is
reported as a failure rather than retried for ever. The pattern is the one
`async_sync_write_counter` has used since D-080, for the same reason: the first
look is defeated by our own cache, so looking once is looking at the wrong thing.

### The refinement: a write-only entry is not a stale table

D-116 item 1 put "offers without a `read` property" alongside the missing
characteristic. It does not belong there. @enaon's lamp is exactly that: a
`light` entry with a `set` and no `get`, legal under section 4.3, whose
characteristic is present and not readable. Treating it as a fault would put
every write-only device into a permanent retry loop, one connection per
advertisement. It is now skipped as before, with a debug line, because from the
outside it looks exactly like a value Home Assistant refuses to refresh.

What stays unhandled, and is worth knowing: an entry that **gains** a getter
without the declared layout changing keeps its write-only cached characteristic
and is never read. Nothing in the declaration says which entries are readable,
so the receiver cannot see it. Only a layout change or a restart clears it.

### Every path that declines to connect now says so

The cause of the second half of this incident was not the wrong value, it was
the silence. A device that stops being refreshed looks the same from the outside
whatever the reason, so each of these is now a debug line: nothing declared
writable yet, no connectable source, a read already running, and a read that did
not complete, with how long nothing will be tried. Each read logs its entry, the
object id and whether the value moved.

### Tests

`ha/tests/test_stale_gatt_table.py`, five cases, four of which fail on the
previous code: the reported fault healed by rediscovery; a wrong object never
credited to the entry when rediscovery does not help; a missing characteristic
found on the second pass; a missing characteristic that is not a successful
read, which is what used to return `True`; and the write-only entry that must
not be caught by any of it. Suites: 186 pytest, 294 tools, 274 node, ruff clean.

### What @enaon's reply changed, and it was edited after posting

His answer to D-116 arrived, then grew a clarification block in the minutes
after. The corrected text separates **three** faults where the thread had been
treating one:

1. **Timing.** `changed()` called from inside the button handler: Home Assistant
   connects and the state does not update. `setTimeout(() => bw.changed(), 250)`
   removes it, and it has not returned since. This is D-116 seen from the user's
   side: a read that is dropped updates nothing.
2. **Stuck.** `changed()` and Home Assistant does not connect at all. Survived
   about ten restarts of both Home Assistant and the host, and ended only when
   he reconfigured the integration and changed the bindkey. Writes kept working.
   **This one is not D-116 and is not explained.** Its shape is a counter or a
   revision the two sides no longer agree on, which a new bindkey resets; the
   advertising replay check is already loud, so the silent paths above are where
   to look, and they now speak.
3. The BlueZ adapter wedged, holding a connection it did not have. It followed
   fault 2 and is probably derivative.

He also has no proxy running, so D-117 is not involved. Two of his figures moved
in the edit: ten restarts rather than twenty, and the 43 occurrences were his
own testing rather than a device misbehaving on its own.

### How this is delivered  [DECISION]

The owner's rule, from today: **a branch per topic, `main` only once validated,
and no pull request until there is evidence the change is solid.** The branch is
also what an external tester is pointed at, so @enaon retests this code rather
than `main`. Before he does, a clean slate is part of the test: the published
module and `AESCCM` from the same source, the integration up to date, the device
removed and added again so the stored counter restarts, Home Assistant
restarted, the proxy left off, and `E.getErrorFlags()` plus
`process.memory().free` read once on the board.

## D-119 -- the four defects D-114 left open, closed

**2026-10-21, branch `fix/d114-open-audit-defects`.** D-118, on its own branch,
is the read path of D-116; this is the module. The audit of D-114 left four
findings deliberately open because none is reachable by accident. Two of them
stopped being academic the same week: @enaon declares a dimmer, and his second
fault survives reboots, which is the shape of a counter mark that no longer
advances.

### A write to an entry the current plan does not have

`setup()` declares the GATT service only when the new plan has a writable
entry, so a run with none leaves the previous run's characteristics registered,
their `onWrite` still capturing an entry number. `handleWrite` then looked up
`st.plan.writable[k - 1]`, found nothing, and the **error path itself** threw a
`TypeError` on `w.readable`, inside the Bluetooth stack's own callback where
nothing catches it. It now reports `entry_not_declared` to `onError` and
refuses. Removing the stale characteristics is not possible from here:
`NRF.setServices` replaces the table, and calling it with an empty service to
clear one would disconnect every central and is not what a `setup()` without
writable entries asked for.

### A type the probe cannot read

`writableSpec` works out an unnamed type's encoding by probing the BTHome
module with 1 and 2 and reading "an id, then a scaled value" out of the
answers. That holds for every numeric and binary object and for nothing else.
`{type:"dimmer_event"}` came back with a scale of 258, so a write of `3c 02 05`
reached the device as `set(4.97)`; `{type:"raw"}` came back as battery, because
the first byte of a raw object's value is not an id. Both are now refused with
`writable_needs_id`, which is what `button_event` already did by throwing. The
module page said "declared by ID instead of by name" all along, so this is the
module enforcing its own documentation; the page now names the dimmer and the
error.

### A bindkey given as an array

`toKey` checked the length of the hex form and not of the array form, so
`[1,2,3]` was accepted and every receiver then reported a key that is not at
fault. That false diagnosis is what D-088 was written to remove. Checked on the
`Uint8Array` the function builds, which covers an array, a typed array and an
`ArrayBuffer` alike.

### The advertising mark, and why masking it is not enough

`noteAdvCounter` did `counter + ADV_STRIDE` without `>>> 0`, and compared with
`counter >= st.advMark`. Each `setup()` claims a stride of 10^6, so after about
4295 of them the mark passes 2^32 and the counter can never reach it again once
it has wrapped: nothing is persisted from then on, and **every boot resumes from
the same stale value, re-walking the same advertising counters under the same
key**. That is a keystream leak, not a replay-filtering nicety, and it is the
fault D-069 exists to prevent arriving by a different road.

Masking the mark alone swaps it for the opposite fault. A wrapped mark sits
*below* the counter it was computed from, which `>=` makes true on every packet:
one flash write per advertisement, up to a stride of them. So the comparison is
now circular, like `counterIsAhead`: `reachedMark(counter, mark, stride)` is
`((counter - mark) >>> 0) < stride`, true once per stride whatever has wrapped.
`loadMarks` masks what it reads as well, because a file written by earlier
firmware can hold a mark past 2^32 and resuming a counter from it would put the
device's nonces back where they have already been.

`noteWriteCounter` is left as it is: its stride is 64, so a wrapped write mark
costs at most 64 extra flash writes, and its own comment already says so.

### What it cost

**24 939 bytes published, 61 under the budget of 25 000.** Paid for by shortening
the sentences the four fixes publish: the generator keeps the first sentence of
each block comment, so each one now opens with a short line and keeps its
reasoning in the lines below, which are not published. The budget was not
raised, and 61 bytes of headroom is the thinnest this has been: the next change
to the module pays for itself first (D-108, D-114).

### How it was checked

Four tests, one per defect, each failing on the previous module: the refused
write in `bundle.test.js` with the characteristic a second `setup()` left
behind, the array bindkey beside it, the two unprobeable types in
`plan.test.js`, and `reachedMark` across the wrap in `codec.test.js`. 278 node,
294 tools, 181 pytest, eslint and ruff clean. Not merged and no pull request:
EspruinoDocs#766 is still open on Gordon's side, and nothing here is on the air
until the bench says so.

## D-120 -- the two of D-117, behind their own switches

**2026-10-21, branch `fix/d117-unverified-writes`.** D-117 left both of its
remedies marked `[DECISION]`, so both are implemented behind a named constant in
`const.py` and both are the owner's to keep or reverse. D-118 is the read path
of D-116 and D-119 the module's audit defects, each on its own branch.

### Choosing the radio ourselves

`PREFER_A_SOURCE_THAT_HEARS_THE_DEVICE`, default on.

The stack's own `async_ble_device_from_address` turned out to do no scoring at
all: `habluetooth`'s manager keeps one history entry per address and returns
`history.device`, the `BLEDevice` of whichever advertisement reached it last.
Its scorer, `BaseHaScanner._score_connection_paths`, exists and is used
elsewhere. That is how an ESP32 twelve metres and two walls away, which had not
heard the device once in forty seconds, was handed back as the path to it.

So the choice is made over `async_scanner_devices_by_address(connectable=True)`,
on the same signal the stack's scorer uses -- the advertisement's RSSI -- with
two additions: a scanner that is not scanning is not a path at all, and a
scanner that reports when it last heard *this* address, and reports something
older than `HEARD_RECENTLY` (30 s), goes behind every source still listening.

**Only remote scanners keep those timestamps.** `HaScanner`, the local adapter,
never fills `_previous_service_info`, so `discovered_device_timestamps` is empty
for it and it is neither rewarded nor penalised. The asymmetry happens to point
the right way: the deaf path in this incident was the remote one, and a local
adapter that has gone deaf is a bench with no radio rather than a bad choice
between two.

If the stack lists no connectable source, its own answer stands. A doubtful path
that fails visibly beats none at all, which fails as "not reachable by any
adapter or proxy".

### Checking the write against the device

`CONFIRM_WRITES_BY_READING_BACK`, default on.

An ATT write response cannot carry proof of delivery: ATT has no end-to-end
authentication, and over a proxy the response is produced on the far side of
Wi-Fi by something that is not the device. The only evidence available is the
device's own answer afterwards, and for a readable entry it is one read on a
link already open.

The verdict has three outcomes, and the middle one is why this is not simply
"read it back and compare":

| the device reports | what it means | what happens |
|---|---|---|
| what was written | the write landed | success |
| the value it had | the write did not reach it | `WriteFailed`, and the entity says so |
| something else | it clamped or quantised | success, and *its* value is kept |

A dimmer that stops at 100 and a setpoint quantised to half a degree are the
third row, and treating them as failures would break devices that work. What
separates them from a lost write is only this: whether anything moved at all.

Events are exempt from the verdict. A write that leaves no state behind has no
previous value to compare against, and writing the same button code twice would
read back as "nothing moved" every second time.

For a write-only entry there is no evidence to be had -- @enaon's lamp is one --
and the honest form is the `assumed_state` the entity already carries. The read
is skipped and a debug line says why.

**What it costs:** one GATT read per write on a readable entry, inside the same
connection. `docs/measurements.md` now says in its opening that every write
latency in it predates this, and nothing has been re-measured. That measurement
is the first thing the bench owes this branch.

### The fake had to become honest first

`FakeGattClient` acknowledged writes and never changed what it read back, which
is precisely the fault of D-117. One existing test failed the moment a write was
checked, and it was right to: a device that takes a write reports the new value
afterwards, which is §4.3 and what the module republishes for (D-092). The fake
now echoes a write into the readable value, and `echo_writes = False` is how a
test asks for the broken device instead. No sealed test needed it.

### How it was checked

Eight tests in `ha/tests/test_write_confirmation.py`, seven failing on the
previous code: the acknowledged write that changed nothing, the device that
keeps its own value, the write-only entry that is written without a read, and
five on the choice of source -- the loud deaf proxy against the quiet adapter,
the loudest of two that both hear it, a scanner that is not scanning, no source
listed at all, and a deaf source as the only one there is. 189 pytest, 294
tools, ruff clean. `test_stale_markers.py` now allows three bare markers in
`const.py` instead of one, which is the deliberate act that guard asks for.

## D-121 -- the three fixes on one branch, and where two of them meet

**2026-10-21, branch `candidate/enaon-retest`.** The owner's instruction: the
separate branches were not the point, not touching `main` before validation was.
So D-118, D-119 and D-120 are integrated here, and this is the branch @enaon
will be asked to retest. One thing to test, one thing to measure, one thing to
merge.

The decision log and the coordinator's four `_connectable_device()` call sites
merged mechanically. One interaction did not, and it is worth its own record.

### A read-back that answers with another entry's object

D-120 reads a written entry back in the same connection to prove the write
landed. D-118 makes a wrong object ID raise `StaleEntry` rather than merely log
it. Together, the write path can now meet the stale cached table of D-116 at a
moment D-116 never considered, and doing nothing about it would have let that
exception escape into `_write_now`, where nothing expects it.

What it means there is worse than an unconfirmed write: **the write was
addressed through the same stale table**, so it may have reached another
entry's characteristic. A lamp commanded on while the count moves instead is
exactly the fault D-116 describes, in the other direction and with no log line
to show it.

So `_read_back` drops the cached table and reports the command failed. The next
command rediscovers, the user sees a failure rather than a value that did not
take, and nothing is claimed about the entry. The alternative -- "sent,
unconfirmed" -- would be honest about the read and silent about the write, which
is how D-117 happened.

Tested in `ha/tests/test_write_confirmation.py`: the read-back answers entry 1's
object for entry 2, the service call raises, the cache is dropped exactly once,
and the state stays what the device last said.

### What is green, and what is still owed

195 pytest, 294 tools, 278 node, ruff and eslint clean, the module at 24 939
bytes. **None of it has been on a radio.** What this branch owes before it
reaches `main`: the D-116 recipe run at the bench and the wrong-object read
seen not to return, a write latency measured with the read-back in it, and
@enaon's retest from a clean slate.

## D-122 -- a read back cannot prove a write was lost  [INCIDENT]

**The bench, 2026-10-21, on branch `candidate/enaon-retest`.** The branch owed
two things before it could be offered to @enaon: the D-116 recipe run on a radio,
and a write latency measured with D-120's read back in it. Both were run. The
first passed. The second found a defect in D-120 itself, which is why the branch
was not pushed.

### D-116, cured

The recipe of D-116 exactly: @enaon's entry list, sealed, `counterReport` on,
Home Assistant left to read and cache the table; then installed again with
`counterReport` off, which takes one characteristic away while the declaration
stays `[0x1E, 0x1E, 0x09]`.

```
22:47:00  entry 1: read object 0x1E, 1 value bytes, new
22:47:02  entry 2: read object 0x09, expected 0x1E; the cached GATT table has been
          dropped and the device will be read again
22:47:08  entry 1: characteristic 2faa0001-... is declared but not in the cached GATT
          table, on a table just rediscovered; the device's entries are not where it
          declares them
22:47:08  the device was not read in full; no further attempt for 10 s
22:47:52  entry 1: read object 0x1E / entry 2: read object 0x1E / entry 3: read object 0x09
```

One occurrence, not 43. The second pass failed too -- the board had just reset
and BlueZ was rediscovering while `setServices` rebuilt -- and that is reported
as a failed read rather than a successful one: the revision is not marked read,
the retry is announced, and thirty seconds later all three entries come back
correct. On the old code the value was dropped, the table kept, success
reported, and nothing ever came back to it.

`_connectable_device()` of D-117 also showed itself working, on every
connection: `connecting through B8:27:EB:5F:DD:BF (score -63)`, the Pi's own
adapter, which is the one that hears this device.

### D-120, wrong

Ten commands on entry 1 of the same sketch. **Every `turn_off` was reported
undelivered and every `turn_on` confirmed**, four of each, while the board's own
console said the lamp had done as it was told:

```
LAMP {"isOn":true,"bri":0.6,"auto":false}     before
HA turn_off: HTTP Error 500: Internal Server Error
LAMP {"isOn":false,"bri":0,"auto":false}      after
```

The cause is structural, and it is in the protocol rather than in either
implementation. §4.3's getter is **published, not served on demand**:
`publishRead` seals the value and hands it to `NRF.updateServices`, and a GATT
read returns whatever was sealed when the device last published. The module
republishes on the tick after a write, so a device that applies a write
asynchronously -- a fade, a ramp, a debounce -- publishes before the effect
exists. The asymmetry is exactly when the application mutates its own state:
`fadeTo` sets `isOn` true on the way up, and clears it twelve 20 ms steps later
on the way down.

So "the device still reports the value it had" is not evidence that the write was
lost. On @enaon's own lamp it would have called a working command broken every
time he turned the light off, which is worse than the silence of D-117.

Measured cost, at the same time: the read back is a **median 832 ms** against
58 ms for the write itself, and it roughly doubles the receiver's own latency
(`docs/measurements.md` §13).

### What was done, and what is the owner's  [DECISION]

Done: `AN_UNCHANGED_ENTRY_FAILS_THE_WRITE = False`. The read back is kept for
what it does prove -- a device that clamps or quantises reports something else,
and that value is the device's and is adopted -- and the unchanged answer is
demoted to a warning, which is all D-117 asked for. Ten of ten commands then
succeeded on the bench and the lamp followed each one. Tested in
`ha/tests/test_write_confirmation.py`, including the old behaviour behind the
constant.

The owner's, because §4.2 says the write response is the confirmation: **the
write counter settles this and the value never will.** The device advances it
only on a write it accepted (`noteWriteCounter`, after the replay check of
§5.3), the counter report of §5.6 returns it sealed under the read direction, and
the receiver knows which counter it sent. One more read on the open link, about
the cost of the one being done now, and it owes nothing to application state or
to timing. Both sides already have the code, for the resync of D-075.

What that needs decided: whether confirmation moves from the value to the
counter, what a device without `counterReport` is then entitled to claim, and
whether the extra read goes on every write or only on the first after a quiet
period.

### What this branch still owes

@enaon's retest, from a clean slate. Nothing else: the two hardware debts of
D-121 are paid.

## D-123 -- what a neutral audit of the module found, and what was taken

**2026-10-22, branch `simplify/espruino-module`.** An audit of
`espruino/BTHomeWritable.js` was commissioned with one instruction: find
simplifications, change no byte of the protocol. It came back with ten, each
one measured by applying it rather than argued. Six were taken, three are the
owner's to decide, one was refused, and one latent defect came with them.

The published copy goes from **24 939 to 24 227 bytes**, so the margin under the
25 000 budget is 773 bytes rather than 61. 279 tests pass.

### Taken

1. **One write path in `handleWrite`.** The republish was written three times
   at the character, and the two `catch` arms did the same three things. A
   receiver that wrote the wrong object and a `set()` that threw are the same
   outcome: a write the device did not take, with the central's bytes left in
   the characteristic. One try, one `refused`, one republish, and the final
   try/catch becomes the `guarded()` that already exists for it.
2. **Four exports nobody reads**: `PACKET_ID_OBJECT_ID`,
   `SETTINGS_REVISION_OBJECT_ID`, `stableSortByObjectId`, `handleWrite`. The
   last sat under "the pure half, exported for the unit tests", which it is
   not: it touches `st` and the radio.
3. **One loop for the entries that are due.** `renderServiceData` and
   `readAdvertised` carried the same predicate, in double negation on one side
   and as a `continue` on the other, differing only in whether they returned
   `moved`. Now `readDue(p, enc, entries, now)`, above the divider and pure.
   Two things fell out with it: `if (now === undefined) now = 0;` was dead (no
   call site passes an encoder without a `now`, checked rather than assumed),
   and the `enc !== null` test leaves the loop condition, so it is one
   comparison per sensor per packet rather than one per iteration. `D-109`
   names `readAdvertised`, which is why this entry exists.
4. **`FORBIDDEN` checked once.** `planPacket` and `encodeDeclaration` both
   refused a forbidden id, with the same code and, since the entry numbering is
   the same in both, the same message. `encodeDeclaration` is the one that is
   exported and tested directly.
5. **`readUint` instead of four `Math.pow`** in `openWrite`, which is the hot
   receive path and already had the function it was reimplementing.
6. **Less state in `setup()`.** `marks` already holds `{w:0, a:0}` without a
   key, so three ternaries said twice what `loadMarks()` said once, and
   `st.counterReport` was a per-device field written and read in the same
   function. `advMark` without a key is now `ADV_STRIDE` rather than 0, which
   nothing can observe: it is read only by `noteAdvCounter`, called only from
   `seal()`, called only with a key.

A note worth keeping for the next time: the published copy keeps the **first
sentence of every block comment** and drops a `//` that starts its own line. So
moving an explanation from `/* */` to `//` keeps every word in the repository
and costs nothing published, and the first attempt at this work saved 10 bytes
instead of 712 by writing the explanations as blocks.

### Refused

Factoring the two `NRF.updateServices` call sites into a `publishValue()` costs
**+34 bytes**. A `fail()` helper for the ten `if (st.onError)` sites saves 13. A
`u32le()` shared by the three little-endian counter writes costs **+152**. The
reflex to extract helpers is wrong in a file with a published-size budget:
every function pays for its name, its braces and its published sentence. Worth
recording because it is the advice anyone would give, measured and false here.

### The latent defect that came with it, fixed

**A bindkey of 32 characters that are not all hexadecimal was accepted.**
`parseInt` stops at the first character it cannot read rather than failing, so
`"2z"` is 2 and one typo made the key silently a different key. After that every
receiver reports a key that is not at fault, which is exactly the false
diagnosis D-088 exists to remove and the reasoning D-114 already applied to the
array form. `toKey` now checks all 32 characters and throws `bindkey_not_hex`.
Tested, and the test fails on the previous module.

### The owner's, not taken  [DECISION]

1. **`nextDue(now)` folded into `schedule()`**, its only caller: 134 bytes. But
   D-109 names `nextDue(now)` as a piece of the design agreed with Gordon in
   espruino#8024, so this renames something the public discussion points at.
2. **`w.uuid` cached per writable entry** (`characteristicUuid` has two call
   sites): about 1 kB of RAM on twenty entries, but `plan.test.js` asserts
   `plan.writable[i].uuid`, so it is an observed shape of the plan.
3. **The two single-member tables** `TEXT_TYPES` and `COMMAND_IDS`: 19 bytes and
   two fewer objects alive for the module's life, against the extensibility of a
   second command id or a second length-prefixed type.

Two more the audit reported and could not settle, left open deliberately:
`setAdvertisingInterval()` does nothing when `interval === fastInterval`, which
is every device configured at 100 ms, because the fast window is inferred from
comparing the two rather than recorded; and a `get()` that throws during
`setup()` leaves the device with no read timer and no services reinstalled,
because the line that reads the initial value sits outside the `try/finally`
that D-114 put there for exactly this. Both were reproduced. Both change
behaviour in the case they fix, so both are the owner's.

---

## D-124 -- a burst of `changed()` calls is one rebuild, not one each

**2026-10-22, branch `candidate/enaon-retest`.** @enaon retested the branch and
closed the first of his three faults: the wrong reads did not come back. He had
been changing the configuration and adding and removing entities just before
they appeared, and his verdict is that the cached GATT table of D-116 plus the
module's own "worth knowing" account for all 43 of them. D-118's fix is
confirmed on a device that is not ours.

Then he produced something better than the fault we could not reproduce. He got
the Bluetooth stack stuck **by pressing the buttons on his lamp rapidly**, and
this time the device said what state it was in:

```
NRF.getSecurityStatus().connected
=true
```

with no connection open from Home Assistant, which was failing every attempt:

```
Failed to connect after 3 or 4 attempt(s): TimeoutError
Failed to connect after 4 attempt(s): [org.bluez.Error.InProgress] In Progress
```

`E.getErrorFlags()` came back `[ "LOW_MEMORY" ]`, and `process.memory()` showed
`free: 8523` of `total: 13000` with `gc: 363` collections counted. The adapter
was serving his other lamps at the same time, so the phantom connection was the
device's. `NRF.disconnect()` typed on its console put everything back.

That is fault 2, with a trigger, and fault 3 follows from it: these boards serve
one central at a time, so a connection the device still believes in locks its
receiver out, and BlueZ's `InProgress` is what that looks like from the Pi.

### Why it is ours

`changed()` is documented to be called from a `setWatch` handler -- the button
example on the module's own page does exactly that -- and it was the most
expensive thing in the module. Per call: a `get()` and an AES-CCM `seal()` for
every readable writable entry, a `NRF.updateServices()` for each, then a whole
packet rendered and re-sealed and handed to `NRF.setAdvertising`. 26 to 38 ms of
the one thread, measured in D-106, and the allocation behind 363 collections.
Ten presses in a second stacked ten of those on a thread already behind.

The chain from there to a phantom connection is plausible and not proven: we
have `LOW_MEMORY` set, a soft device being reconfigured from a saturated thread,
and a connection state left wrong. What is certain is that the module let a
user-facing callback drive its heaviest path at whatever rate a finger can
manage, and that @enaon had already wrapped `setTimeout(() => bw.changed(), 250)`
around his own calls and then written a rate limiter of his own. He concluded
"it is not really a problem with the module". It is: a module whose documented
usage needs the caller to protect it is the one with the defect.

### What it does now

`CHANGE_HOLD = 250` ms. A call arms the window and returns; calls arriving
inside it are dropped; the window ends in `publishChange()`, which does what
`changed()` used to do, once.

- **Trailing, not leading.** The values are read when the window ends, so what a
  receiver is told to re-read is where the burst left the device. A leading edge
  would publish the first press and drop the nine after it.
- **A rate limit, not a debounce.** The window is never extended, so a knob held
  for a minute publishes four times a second rather than nothing at all.
- **The throw stays on the caller's stack.** `not_readable` means the sketch has
  a bug, and the line that says so is worth more than an `onError` a quarter of
  a second later.
- **The handle is cleared before the work.** Clearing it after would leave a
  device whose packet was once refused unable to arm another window for good.
- `setup()` disarms a pending window, like the read timer and the return to idle
  before it (D-088).

250 ms because it is the number @enaon had already chosen, and because the
receiver is slower than that anyway: 832 ms median from write to read-back on
this bench (`docs/measurements.md` S13). At `CHANGE_HOLD = 0` the work still
defers to the next turn of the event loop, which is the part that keeps a watch
handler out of the radio.

Nothing in §3.2 moves. It requires the revision to change "whenever any writable
value changes other than by a write" and says nothing about when; one bump after
N changes still sends the receiver to read every characteristic, which is the
whole of what it would have learned from N bumps.

### Cost, and what paid for it

**24 227 to 24 659 bytes published**, so 341 bytes of margin under the 25 000
budget. It is D-123 that paid: `candidate/enaon-retest` was fast-forwarded onto
`simplify/espruino-module` first, because the 61 bytes the branch had left were
not enough to hold the fix. The margin D-123 earned was spent on the next
defect, which is what it was for. 285 node tests pass, 6 of them new, and 5 of
the 6 fail on the module as it was.

### Still open  [DECISION]

1. **`CHANGE_HOLD = 250`.** Ours by default; the owner's if a slower window is
   wanted for a sealed device on a coin cell, or a faster one for a knob.
2. **Should §3.2 say a device MAY coalesce?** A non-normative sentence would
   save the next implementer from discovering this the way we did, and it is a
   spec edit, so it is the owner's and Gordon's.
3. **Worth reporting upstream:** a soft device that keeps `connected === true`
   after its central is gone, reachable from a saturated thread under
   `LOW_MEMORY`. That is Espruino's, not ours, and @enaon has the reproduction.

### Of the five requests, what came back

Answered: `E.getErrorFlags()` and `process.memory()`, and the stuck state's own
diagnosis, which is better than the advertising-counter check that was asked
for. Outstanding: whether removing and re-adding the device restarted the write
counter cleanly, which version of `ew_m_btHwr` he is running, and the retest
without his own `setTimeout` -- he replaced it with a rate limiter rather than
removing it, so the receiver-side proof is still missing. The limiter is now
redundant, and that is the thing to tell him.

### Verified on hardware, 2026-10-22

The nice!nano, @enaon's sketch, `bench.loop(20, 50)`, with `NRF.setAdvertising`
wrapped on the console to count publications. The module from the commit before
the fix, then this one, on the same board in the same session:

| 20 presses in 950 ms | before | after |
|---|---|---|
| `bw.changed()` per call | **375 ms** (worst 397) | **2 ms** |
| publications | **20** | **3** |
| the application's own fade | never got a step in, `bri` 0.00 | ran, `bri` moved |
| error flags, free JsVars | none, 8055 | none, 8013 |

Seven and a half seconds of rebuilding for one second of pressing: the thread
was oversubscribed eight to one, which is the defect, measured. `LOW_MEMORY`
did not appear on this board either way -- 8 000 JsVars free at the worst of it,
against @enaon's lamp reporting it with 13 000 and 363 collections, and our
console on USB rather than on the BLE link. The saturation reproduces; his
exhaustion does not. The bench shows the cause, not his whole chain.

Conformance, watched from outside: with `SEALED = false` the settings revision
advanced by exactly one per window, 165 to 168 for three publications, the
declaration still last and the packet still twelve bytes. Home Assistant came
and re-read once per window, three times, every entry as the object it declares
(`entry 1: read object 0x1E`, `entry 2: 0x1E`, `entry 3: 0x09`). No wrong read
through a burst that would have been twenty rebuilds. The run also caught
`[org.bluez.Error.InProgress]` inside `async_clear_service_cache` while two
connection attempts overlapped -- @enaon's own BlueZ error, recovered here by
D-118's path, which dropped the cached table and read the device again.

Then the puck, nRF52832 rather than nRF52840, deployed with this module in
flash and its usual `light-loop` app, through `tools.regression --device puck`:
24 commands, all delivered, none retried, against the baseline of 2026-10-20.

```
ok  first command, median              baseline 3.222   now 3.036
ok  repeated command, median           baseline 0.328   now 0.371
ok  the write itself, median ms        baseline 35.800  now 36.000
ok  delivered / connected without a retry        1.000  now 1.000
```

`no regression`, which is the whole of what the guard says. The write path is
untouched by this change and now measured to be.

The bench was left as it was found with two exceptions, both deliberate: the
puck carries this branch's module in flash where the nano still carries the one
before D-123, because this host cannot open a GATT connection to the nano and
`espruino_deploy` needs one; and the ESP32 proxy and the OLED automation, which
an earlier campaign had left disabled, are back on.

### Ruled, 2026-10-22

**250 ms stands**, and §3.2 now says so. Of the three questions above, the first
two are settled by the owner: the number is kept, and the specification states
that a device MAY group changes that happen close together into one change of
`0x65`, provided the revision has changed once the last of them is in effect and
the readable characteristics then return the values it settled on. That is a
clarification of the existing requirement rather than a new one -- §3.2 already
asked that the revision end up changed, not that it change once per change -- but
it is a permission a device implementer needs in writing, since without it the
obvious reading is one bump per change and the obvious reading is what cost
@enaon his afternoon. `PROTOCOL.md` moves to **2.0-draft.8**, with `README.md`
and both generators; the fixtures and the vectors are regenerated and differ in
nothing but that string.

The reasons the number is 250 and not something else, recorded where the
constant lives: it is what @enaon had already wrapped around his own calls; it
is an order of magnitude inside the receiver's own cycle, 832 ms median from
write to read-back (§13), so the notice it delays is not notice anyone was
waiting on; and a local change still appears in a receiver at once rather than
after a count of two, which a second-long window would cost.

What 250 ms does **not** do, and the module now says so plainly: bound a
sustained burst. A sealed rebuild is 375 ms, longer than the window, so a knob
turned without pause still keeps the thread busy. It bounds the case that
actually happens, a handful of presses, from 7.5 s of rebuilding to 1.1 s.

Only the third question is still open: whether a soft device that keeps
`connected === true` after its central is gone is worth reporting to Gordon.
@enaon has the reproduction, and it is Espruino's, not ours.

Still to tell @enaon: his own rate limiter is now redundant.

---

## D-125 -- two changelogs, and a guard so they are kept

**2026-10-22, ruled by the owner.** Minor changes to `PROTOCOL.md` no longer
need to wait for a round with Gordon: at this stage the draft number itself
announces them. What they do need is a record, "selon les bonnes pratiques
logicielles", and the project had none.

Two files, because there are two version axes and conflating them would make
both useless:

- **`spec/CHANGELOG.md`**, one entry per `2.0-draft.N`, newest first, each
  naming the sections touched and the decision behind them. Reconstructed from
  the git history of `PROTOCOL.md` rather than from memory, which is how the two
  gaps below were found.
- **`CHANGELOG.md`** at the root, [Keep a Changelog](https://keepachangelog.com)
  with Added / Changed / Fixed, covering the Home Assistant integration
  (versioned in `manifest.json`, tagged `v0.1.0` on 2026-10-14) and the Espruino
  module, which EspruinoDocs serves by name and which therefore has no version
  of its own: it rides the repository's. Everything since the tag is under
  `[Unreleased]`, which is 55 commits.

### What writing it down found

**Two normative edits that never bumped the draft number.** §4.1's per-device
entry numbering (D-103) and §2.1's corrected entry count (D-105) were written on
2026-10-15 while the document went on claiming `2.0-draft.7`. They are recorded
under draft.8, which is the first number that carries them. D-074's "one
receiver per device" and D-084's "one command per connection" did the same
thing earlier, inside the drafts that shipped them.

So the failure the owner's rule guards against was already here, twice, and
invisible both times. Which is the argument for the guard rather than for the
file.

### The guard

`tools/tests/test_changelog.py`, four checks:

1. all **six** files that state the protocol version state the same one:
   `PROTOCOL.md`, `README.md`, both generators, and the two generated JSON
   contracts;
2. the current version has an entry in `spec/CHANGELOG.md`;
3. no draft number between 1 and the current one is missing from it;
4. `manifest.json`'s version has an entry in `CHANGELOG.md`, which also has an
   `[Unreleased]` section for work to land in as it happens.

Check 1 is the one with history: `gen_test_vectors.py` once wrote
`spec_version: 2.0-draft.6` into the shared contract while emitting a
declaration without the length byte §2.1 had gained two commits earlier, and
every test that opened the file passed because they all read the same wrong
bytes (D-079). Verified to bite: bumping `PROTOCOL.md` to a draft.9 that nothing
else knows about fails three of the four.

Rule 9 in `CLAUDE.md` is the instruction that keeps it maintained, and the
README points a reader at both files.

---

## D-126 -- the phantom connection is Espruino's, and we are not chasing it

**2026-10-22, ruled by the owner:** record it and move on. Our subject is
bthome-writable, not Espruino's Bluetooth stack. This entry exists so the facts
are in one place if it comes back; nobody here is to spend another afternoon on
it.

### What was seen, by @enaon, on his lamp

After pressing the lamp's buttons rapidly:

```
NRF.getSecurityStatus().connected
=true
```

with no connection open from Home Assistant, which failed every attempt with
`Failed to connect after 3 or 4 attempt(s): TimeoutError` and once with
`[org.bluez.Error.InProgress] In Progress`. `E.getErrorFlags()` held
`["LOW_MEMORY"]`; `process.memory()` showed `free: 8523` of `total: 13000` with
`gc: 363`. The Pi's adapter was serving his other lamps at the same time, so the
stale connection was the device's. `NRF.disconnect()` typed on its console
cleared it.

### Where the line falls

**Ours, and fixed:** the module drove its heaviest path from a `setWatch`
handler at whatever rate a finger can manage. That is D-124, measured at 375 ms
a call and twenty rebuilds for twenty presses, now three.

**Not ours:** a SoftDevice that keeps `connected === true` after its central is
gone, reached from a thread saturated under `LOW_MEMORY`. We cannot fix it, we
did not reproduce it -- our nano kept 8 000 JsVars free at the worst of the same
burst and never raised the flag -- and the only evidence lives on a board we do
not have. @enaon has the reproduction if Gordon ever wants it.

**Derivative:** `org.bluez.Error.InProgress`. These boards serve one central at
a time, so a connection the device still believes in locks the receiver out.
We saw the same error on this bench on 2026-10-22 from an ordinary overlap of
two connection attempts, and D-118's path recovered from it by itself, so the
error is a symptom of contention rather than a fault of its own.

### What to do if it returns

Ask for the two numbers that distinguish a stopped device from a stopped
receiver, which is what the message of 2026-10-21 already asked and did not get:
do advertisements still arrive, and does the packet counter in them still
advance. Then it is Espruino's to look at, through espruino#8024 or an issue of
its own, and the owner's to raise.

---

## D-127 -- a proxy that hears the device best and cannot write to it  [DECISION]

**2026-10-22, found while validating the sealed path for D-124.** The branch is
not at fault and nothing here is new code; what is new is that the ESP32 proxy
was switched back on, after an unfinished campaign had left it off, and the
defect it exposes has been sitting in `_connectable_device()` since D-117.

### What happened

At 14:17 the proxy came back. From 14:18 to 15:50, **92 writes to the nano
failed** with `Timeout waiting for BluetoothGATTReadResponse,
BluetoothGATTErrorResponse, BluetoothDeviceConnectionResponse after 30.0s`, one
a minute, which is the OLED automation writing text every 30 s. Of 162 source
choices logged for that device, **105 went to the proxy** `A4:F0:0F:1F:10:22`
and 57 to the Pi `B8:27:EB:5F:DD:BF`. The scores say why:

```
15:52:26  connecting through A4:F0:0F:1F:10:22 (score -36)
15:52:54  connecting through A4:F0:0F:1F:10:22 (score -39)
...        the Pi, in the same minutes, scored -63 and -64
```

The proxy hears that board **25 dB better** than the Pi does, so D-117's scorer
prefers it, correctly by its own rule, and then the connection does not
complete.

### Why the heuristic misses it

D-117 was written against the opposite case: a proxy that had not heard the
device for forty seconds and was chosen anyway, because
`async_ble_device_from_address` returns whoever advertised last with no scoring
at all. The cure was to score the sources on RSSI and to push a source that has
stopped *hearing* the device behind the ones still listening.

A source that hears the device best and cannot *reach* it is the same symptom
from the other side, and RSSI cannot predict it: the proxy's radio hears the
advertisement perfectly and its own connection slots, its uplink or its
firmware are what fail. `HEARD_RECENTLY` does not fire, because it is hearing
the device every second.

### What would fix it, and is not ours to choose

Remember the failures. A source whose connection attempt just failed is the one
piece of evidence that bears directly on whether it can connect, and we throw
it away: every attempt starts from the same scores and makes the same choice,
92 times in 90 minutes. A `FAILED_RECENTLY` window, mirroring `HEARD_RECENTLY`
and behind its own constant, would send the next attempt to the Pi and cost one
timeout rather than ninety-two.

Open questions for the owner, which is why this is a marker and not a commit:
how long a failure should count against a source; whether a failure on a read
should count against a write; and whether a source should be forgiven on a
success, which it must be, or the first bad minute would exile a good proxy for
good.

### Why it matters beyond this bench

**@enaon was asked on 2026-10-21 whether he runs an ESPHome Bluetooth proxy,
and this is the shape of his fault 2**: Home Assistant stopping connecting at
all, cured by a reconfigure and a new bindkey. Reloading a config entry
re-picks the source. That fits a wrongly chosen source better than it fits
`LOW_MEMORY`, which is a consequence D-124 already explains on the device side.
It is a hypothesis, not a finding: his answer about the proxy, and whether the
advertisements kept arriving, are what would separate the two.

### The bench, meanwhile

The proxy is **off again**. Normally it belongs on -- `tools/ha_bench.py` turns
it off for a measurement and back on afterwards -- but with it on, every write
to the nano fails every minute, which is a bench nobody can work on. Turning it
back on, this morning, was a restoration done without checking what it
restored.

### Corrected the same day: it does not explain @enaon's fault 2

He had already answered the question, twice, and the entry above was written
without reading him properly. On **2026-10-06** he described his bench as "RPI4b
with openwrt, latest HA image running on podman, **6 espHome proxies** and the
local bluez BT", working "both using local BT and the proxies". On
**2026-10-21**, asked about the proxies: "Not as a part of this issue, it is a
strange one so **disabled all but the bluez adapter**."

So the stuck state he reported on 2026-10-22 happened on `hci0` alone, with no
proxy in the path, and this defect cannot be its cause. What his report says
instead stands as D-124 and D-126 have it: the thread was saturated, and the
last step to a stack that still believes it is connected is not reproduced here.

What survives, and is worth more than the hypothesis it replaces: his 43 wrong
reads **did** happen with six proxies enabled, and a user with six proxies and a
local adapter is exactly who `_connectable_device()` has to choose well for. The
evidence from this bench is unaffected -- 92 failed writes in 90 minutes, 105 of
162 choices to a source that hears the device 25 dB better and cannot reach it --
and so are the three questions. The claim that it explained anything of his is
withdrawn.

### Measured 2026-10-22: the stack picks the same path, and it is the one that counts

`habluetooth.wrappers` at INFO, the proxy back on for the run so that two
sources existed, four writes to the puck. Each write logged both choices in the
same second:

```
17:03:09  ours:  connecting through A4:F0:0F:1F:10:22 (score -66)
17:03:09  stack: Found 2 connection path(s), preferred order:
          esp32-bluetooth-proxy-1f1020 (A4:F0:0F:1F:10:22) (RSSI=-66)
          (failures=0) (in_progress=0) (slots=3/3 free) (score=-66.0),
          hci0 (B8:27:EB:5F:DD:BF) (RSSI=-74)
```

**The same source and the same score, four times out of four**, and all four
writes landed (391 to 1938 ms). `HaBleakClientWrapper.connect()` re-picks the
path through `_async_get_best_available_backend_and_device`, so the `BLEDevice`
our scorer chose supplies an address and nothing else. We are not deciding
anything, and when we and the stack both compute a choice, we agree.

The stack's version is also the better one: it knows per-source connect
failures, how many connections that source has in flight and whether it has a
free slot, and it excludes a source with none. We can see none of that.

**So D-117's scoring goes.** Per the owner's direction of 2026-10-22, align with
what Home Assistant already does and carry nothing into a BTHome proposal beyond
the `0xFF` object and the module: `PREFER_A_SOURCE_THAT_HEARS_THE_DEVICE` to
`False`, then `_connectable_device()` and its three constants deleted, back to
`async_ble_device_from_address`.

Two things survive the removal, both upstream's and neither ours to fix: a
source that has stopped hearing the device is not penalised by
`_score_connection_paths`, which reads the last advertisement's RSSI and not its
age (D-117's original case); and a path that connects and then lets a GATT
operation time out is not penalised either, because `_finished_connecting` counts
the connection only (this bench's 92 failures). Both belong in a `habluetooth`
issue if the owner wants them raised.

### Removed the same day: the integration takes the stack's choice

`PREFER_A_SOURCE_THAT_HEARS_THE_DEVICE`, `HEARD_RECENTLY`, `NO_RSSI` and
`DEAF_SOURCE` are gone from `const.py`; `_connectable_device()` is gone from the
coordinator, and its four call sites ask
`bluetooth.async_ble_device_from_address(self.hass, self.address,
connectable=True)` directly, which is what every Bluetooth integration in Home
Assistant does. Ninety-one lines of shipping code net, and one behavioural
difference from the rest of the ecosystem, removed.

Five unit tests went with it, replaced by one: a write completes while
`async_scanner_devices_by_address` is patched to raise, which is the assertion
that nothing here scores sources any more. 193 pass in `ha/`, 298 in the spec
tooling, `ruff` clean. `tools/tests/test_stale_markers.py` allows three bare
`[DECISION]` markers in `const.py` instead of four: the plaintext downgrade, the
read back of D-117, and D-122's reading of an unchanged entry.

Two records were corrected rather than deleted. `docs/measurements.md` §15 said
the one failed write of the sealed run was "a defect in D-117's heuristic" and
a candidate explanation for @enaon's fault 2; it was neither, since the stack
would have chosen that proxy too and @enaon had no proxy in the path. The root
`CHANGELOG.md` loses the `Added` line that announced the adapter choice -- it
never reached a release -- and gains a `Changed` line that says the integration
takes Home Assistant's choice, and why ours went.

Deployed to the bench and measured, because this is the live write path:
`const.py` and `coordinator.py` to the share, Home Assistant restarted (back in
97 s), `tools.regression --device puck` run under the lock. **No regression**: 24
commands, all delivered, none needing a retry, the write itself 36.1 ms against
a 35.8 ms baseline, first command median 1.13 s against 3.22 s -- faster than
the baseline, which is where the advertisement fell and not a gain to claim. The
bench was left as found: the puck's LED written off and the illuminance back to
74 lux on the air, the OLED automation on, the proxy entry disabled, the lock
released.

## D-128 -- the slow first command is the advertising interval, not Home Assistant

**2026-10-23, asked by @enaon on espruino#8024**, after he had moved both sides
of his bench to `candidate/enaon-retest` and found the rest of it good:

> The first command I send over the the lights after a period of inactivity, say
> 3-5 minutes, takes a lot of time in my case. I tested the hci0 alone, the
> ESPproxy alone, and both. The first command can take anywhere from 5-10
> seconds. The next command is fast in the lasted versions, maybe 1-3 sec. This
> seems not light/Espruino BT sleep mode related [...] This looks like a HA
> assistant thing to me, is this the case in your bench too?

**Answered: yes, we see it, and it is neither Home Assistant's doing nor a
defect.** §1 of `docs/measurements.md` measured it on 2026-09-20 across seven
advertising intervals and 444 commands: a first command's cost is opening the
link, 2.0 to 3.2 times the idle interval on the Puck and 1.9 to 4.2 times on the
nice!nano, because a central scans with a duty cycle over three channels and
several advertising events go by before one is caught. A following command is
flat, 0.33 s and 0.40 s, because the device is still advertising fast.

What §1 did not answer is the part his question turns on, since it shortened the
fast window to 8 s to make a campaign of that size possible: whether waiting
*minutes* costs more than waiting just past the window. Measured today with the
real 30 s window, `docs/measurements.md` §16: five first commands at a 1000 ms
interval, three after 40 s of inactivity and two after 300 s, all in the same
0.7 to 3.4 s band with one of the two slowest from each group. **The minutes buy
nothing. The fast window closing is the threshold**, and any inactivity past it
pays the same wait.

At a 3200 ms interval the first command ran 4.5 and 6.7 s on two of three
samples, which is his 5 to 10 s. So his number says what his lights' idle
interval is -- around 3 s -- and the dials are both the device's:
`bw.setFastTimeout(ms)` and `bw.setAdvertisingInterval(ms)`, paid for in current
(§5, §6).

His own evidence already pointed away from the receiver, and it is worth saying
why: he saw the same delay on `hci0` alone, on the proxy alone and on both. A
Home Assistant effect would have to be present in all three paths and absent
from the second command on each of them, which is the device's two-speed
advertising and nothing else. His remaining doubt -- a command to a *different*
light arriving fast right afterwards -- is explained the same way if that light
was inside its own fast window, which a command to it a minute earlier would
have opened; he flagged that observation as unverified himself.

Nothing follows for the protocol or either implementation. Eight samples settle
no distribution, and the spread of a first command is wide by nature (D-060);
what the run establishes is the absence of a minutes-long effect on top of a
mechanism §1 had already measured properly.


## D-129 -- the counter question rides the command's own connection

**2026-10-23, from @enaon's correction on espruino#8024.** An hour after the
answer of D-128 went out, he corrected the premise it had been built on:

> I am at 1sec interval, but I was restarting HA, so it was doing counter sync
> (read write counter), two connections, sorry.

So his 5 to 10 s was not a slow advertising interval. It was **our** two
connections, and the measurement that explains it is already in this
repository: a first command at a 1000 ms interval costs 0.7 to 3.4 s of waiting
for an advertising event (`docs/measurements.md` §16), and he was paying that
twice -- once for the counter question of §5.6, once for the command behind it.
§16's own extrapolation, that his lights idle at around 3 s, is withdrawn there.

**What the receiver did.** `ALLOW_COUNTER_SYNC` is on (D-080), because §5.3 has
a device resume strictly above anything it accepted and nothing on the air tells
the receiver, so every reboot otherwise refuses every write in silence (D-078
fault 1, D-079). The question was asked over a connection of its own: one
started as a background task at setup, in `__init__.py`, and one before any
command whose device had moved its settings revision, in `_write_now` *before*
the connection semaphore. A restart of Home Assistant therefore put a
connection in front of the first command of every sealed device -- and a
restart is exactly when a user reaches for a switch.

**What changed.** The exchange is unchanged and it is now carried on the
connection the command itself makes. §5.6 specifies the exchange -- write a
fresh 8-byte challenge, read back `seal(challenge || counter)` -- and says
nothing about which connection carries it, so **this is receiver policy and not
a protocol change**: no version bump, no fixtures, no vectors.

- `FOLD_THE_COUNTER_QUESTION_INTO_A_WRITE`, on, reverts to the old shape when
  turned off.
- Setup no longer connects: it arms the question
  (`async_ask_the_counter_on_the_next_write`) and the first command carries it.
- `async_sync_write_counter` keeps its own connection for the standalone case
  and is now three pieces: `_counter_report` is the exchange over a connection
  in hand, `_ask_for_the_counter_here` is the folded form, `_adopt_counter` is
  the adoption and its guard.
- The sealing of a write **moved inside the connection**. This is the one thing
  the change could get wrong: `next_write_counter()` hands out a value and the
  adoption replaces it, so a payload sealed before the question would go out
  behind what the device has already accepted and be refused in silence, §4.2
  acknowledging before it validates. That is D-083 item 11 in the other
  direction, and the backwards guard it added is kept.
- The two looks of D-080 are spread over two commands rather than two
  connections. A device that has just gained the characteristic is a device
  whose GATT table changed, so the copy we hold cannot be trusted to say the
  characteristic is absent: the first look drops the table and stays armed, the
  second decides on a table the stack has rediscovered, and a device without
  the report is then left alone (D-092).
- `bthome_writable_write` carries `counter_ms`, so what the exchange costs
  inside the connection is visible rather than hidden in `total_ms`.

**What it is worth, and what it costs.** One connection, whenever the command
arrives before the question's own connection has finished -- which on this bench
is one to three seconds at a 1000 ms interval and more at a slower one. Nothing,
when the question would have finished long before the command: there the fold
*costs* the exchange, tens of milliseconds, inside the connection. Both rows are
in `docs/measurements.md` §17, and the second one is why this is behind a
constant.

**What is measured.** Five tests in `ha/tests/test_encryption.py`: one
connection where the old shape took two, the counter drawn after the adoption,
setup connecting to nobody, a failed question still writing on the counter we
hold, and a device without the report decided over two commands and then let
be. On hardware, the clear path through the regression guard, because the
sealing moved for every device and not only for sealed ones: no regression, 24
of 24 delivered, the write itself 43.5 ms against a 35.8 ms baseline, inside the
spread D-065 measured on an unchanged device.

**What is not measured.** `[HW]` The folded exchange has never run against a
real device: neither bench board is sealed today, both config entries hold no
bindkey, and without one no question is ever owed. The procedure, the tool
(`tools/counter_question_cost.py`) and the expected results are written out in
`docs/measurements.md` §17, and running it needs the Puck reflashed with
`espruino/examples/encrypted-light.js` and its configured device keyed -- a
bench write on a shared board, so the owner's call. Until that runs, the claim
stands on the connection count, which the tests settle, times the cost of a
connection, which §16 measured.


## D-130 -- a read the revision called for rides a command's connection

**2026-10-23, from the same thread as D-129, and from the measurement that
closed it.** @enaon asked why Home Assistant does not read every writable value
whenever it connects to write one:

> Say I have an on/off switch, and a dimmer value on a light, both writable. If
> I write either of them from HA, say switch state, I will then have to trigger
> a changed() on the light, so the HA can connect againg and get the dimmer
> value. Since changed() makes HA read all values, could write not do so as
> well?

**The answer to his question as asked is no, and his own case is the reason.**
§4.3's getter is *published*, not served on demand: the module keeps each
readable entry's characteristic current and republishes it when something moves,
250 ms after `changed()` at the earliest (D-124) and seconds after a fade. So a
read taken while the command's link is still open returns the value from before
the write landed, which is the trap D-122 cost two days to find. His dimmer in a
fade is exactly that. And reading everything on every command would spend one
sealed read per readable entry per command, 832 ms median on a sealed nice!nano
(§13), to adopt values nobody asked for.

**What is worth doing is the other order.** A device moves its settings revision
when one of its writable values changed *on the device* -- a knob, a button, a
schedule (§3.2) -- and the receiver answers with a read over a connection of its
own. When a command is going out anyway, that read can ride with it. Why it is
worth anything at all is the cost of a connection, which this day measured
twice: 0.7 to 3.4 s at a 1000 ms advertising interval on this bench (§16), and
**9.5 s on his**, through an ESPHome proxy that stopped scanning for 7.9 s of it
while it tried (§17, his log of 11:30).

**So, behind `FOLD_A_DUE_READ_INTO_A_WRITE`:**

- after the write is acknowledged and the entry's value settled, a command makes
  the read §3.2 already called for, on the link it holds;
- the entry just written is left alone. The write path has decided it, under
  rules the read loop does not have: what was asked for, what the device
  reported before it, and D-122's rule that an unchanged answer is not a lost
  write. The revision may still be marked read, because that entry *was* read,
  by the command's own read back;
- the caller is released the moment the device acknowledges, before the folded
  read. §4.2 makes the write response the confirmation, so the command's clock
  stops there; anything the link does afterwards is the integration's business
  and not the user's. `_flush_soon` passes the acknowledgement in, and a failure
  *after* it is logged rather than reported, since the device did take the
  command;
- `async_read_all` returns without connecting when the revision it would read
  has since been read. **This is what makes the fold bite**: a read waits for a
  connection slot, and the thing holding that slot may have been a command that
  carried the read. It is worth having on its own -- that read used to connect
  and re-read values it had just stored.

**The honest scope.** The fold reaches a command that follows a local change,
and a read inside its `READ_RETRY` backoff, which a command can now carry
instead of waiting the ten seconds out. It does **not** reach @enaon's own
sequence: write, then `changed()`, then read. Those are two connections because
the device learns the settled value after the command's link has closed, and no
receiver policy can change that. Said plainly in the thread, it is a smaller
claim than "your two connections become one".

**Measured, and where.** Eight tests in `ha/tests/test_folded_reads.py`, the
first of them the same script run twice against the constant: a command and a
due read cost **one connection folded, two separate**, with the same values
adopted and the same revision settled either way. The rest hold the invariants
the fold could have broken: the written entry keeps what the command decided
(D-122), the caller is released before the read begins, a failed folded read
leaves the revision owed and does not fail the command (D-083), a read already
in flight is left alone (D-087), and a read in backoff is carried early.

Nothing in those tests is a latency measurement and none of them needs a radio:
what they prove is an ordering.

**On hardware it came out differently, and better in one way than in the one
expected.** A third nice!nano was set up for this, because neither bench board
owes a read at all: `espruino/bench/revision-lamp.js`, two entries writable and
readable, plus `bench.knob()` to move one locally, and the board counts the
connections itself. Nine samples per arm, the same deployed code, the constant
flipped between them (`docs/measurements.md` §18):

| Nine samples each | folded | separate |
|---|---|---|
| Connections per sample | 1 eight times, 2 once | 1 seven times, 2 twice |
| The knob's value in Home Assistant within 20 s | **8 of 9** | **4 of 9** |
| Command, median | 2.8 s | 5.9 s |

**The connection count barely moved.** With the fold off the second connection
frequently never happens: the read is requested, it reaches for a device a
command is already reaching for, and it *fails* rather than queueing. So what
the fold buys on this bench is not a connection saved but a local change that
arrives, 8 of 9 against 4 of 9. The command's own latency says nothing: both
arms are bimodal, 1.5 to 2.1 s when nothing collides and 13 to 34 s when
something does, and nine samples settle no distribution.

The clear path also went through the regression guard, because the value
decision and the caller's release moved inside the connection for every device,
sealed or not.

**And §5.6's half of this day is still unmeasured.** D-129's folded counter
question needs a sealed device offering the report; this new board's firmware has
no crypto at all, so `AES` is not defined and a sealed sketch throws on its first
packet. It stays `[HW]`.


## D-131 -- two of our own connections, on a device that serves one central

**2026-10-23, found while measuring D-130, and it is not D-130's.** The bench's
new board is the first here that both takes commands and reports state, and it
made a hazard visible that the other two never could: commands to it took 1.5 to
2.1 s when nothing else was happening and **13 to 34 s** when a read was due at
the same moment, and in those cases the read itself often never arrived at all.

**The mechanism.** `DEFAULT_MAX_CONNECTIONS` is 2 and the semaphore is
process-wide, shared by every configured device (D-003): it protects the host's
adapters and proxies, which are a host resource. The serialisation a *device*
needs is a different thing, and nothing provides it: an Espruino serves one
central at a time, so our read and our command can hold the two host slots and
reach for the same device at once. One of them then waits on a link the other
holds, retries, and either arrives late or gives up and falls into its
`READ_RETRY` backoff. §13 and `const.py`'s own comment knew that a read "can
fail simply because a phone or the Web IDE" holds the link; what is new is that
**we are the other central**.

**This is in `main`, not on a branch.** It is as old as the connection cap, and
it was invisible because the Puck.js advertises no settings revision and the
nice!nano's text entry has no `get`, so neither device has ever had a read and a
command in flight together on this bench.

**The fold was not the fix.** D-130 removes the collision for the subset of
reads a command happens to carry, which is why its delivery figures improved,
and leaves it everywhere else -- a button pressed *before* the command, which is
the more ordinary order, is untouched by it.

**Ruled and done, on the owner's go-ahead the same day.** One `asyncio.Lock`
per coordinator, in `_link()`, which is now the single place that says what
connecting to a device requires: the device's own turn first, then a host slot
from D-003's cap. That order and never the other, because holding one of two
scarce host slots while waiting for a busy device makes one device's queue
everybody else's problem. All four paths that connect take it -- a command, the
standalone counter question, a read pass, forgetting the GATT table -- and the
folded paths take nothing, since they are handed a client rather than making
one. `asyncio.Lock` is not reentrant, so that distinction is load-bearing and is
written where it can be read.

**Measured, nine samples per arm on the same harness as D-130**
(`docs/measurements.md` §19): the worst command went from 17.2 s without either
change, and 33.6 s with the fold alone, to **6.6 s**; four of nine commands took
13 s or more in each of the first two arms and none did in the third; and the
knob's value reached Home Assistant **9 times out of 9**, against 4 of 9 before
either change. The median moved from 2.8 s to 3.1 s, which is the trade and is
the right way round: a command that would have collided now queues, and the
delay that was being paid in retries and lost reads is paid visibly in
`queued_ms`.

**What it does not do.** It serialises *us*. A phone, the Web IDE or the other
Espruino integration can still hold the link, which is what `READ_RETRY` and the
write path's error are for. And it does not touch the host cap, which keeps its
own job -- but it does remove the reason that cap could not be raised, since the
device's constraint is now expressed where it belongs (D-003's own list of
`[DECISION]` steps: per-device exclusion first, then the cap exposed).

---

## D-132 — One gate for the host, and an option that can reach it

**Status:** ruled and done 2026-10-23, on the owner's instruction, after D-131
removed the reason the cap could not be touched.

**The cap did not cap anything once two devices disagreed.** It lived in a
`dict[int, asyncio.Semaphore]` keyed by the limit, one gate created per distinct
value, so an entry asking for 2 and an entry asking for 3 opened five
connections between them on a host that had been told three. The dictionary was
harmless only because nothing could write `CONF_MAX_CONNECTIONS`: every entry
read the same default and the dictionary never held a second key. D-003's own
correction had already recorded that the option was unreachable. Exposing it is
exactly what would have made the bug real, which is why the order was this one
and not the other.

**One gate, in `slots.py`.** A counting gate of our own, first in first out,
with the host's requests registered against it by address and **the lowest
request in force**. That rule is the one defensible reading of a value that
answers a question about the host, how many connections its adapters and proxies
can afford: every entry's form edits the same host-wide meaning, so entries are
expected to agree, and when they do not, the most cautious of them means nothing
a user set is ever exceeded. The failure modes decide it. A cap set too low
costs a queue; a cap set too high costs a refused write, which is the owner's
own order of preference (D-131). The form says which value is in force, so a
user who lowers one device and sees nothing change can tell why.

**Why not a semaphore.** `asyncio.Semaphore` cannot be resized, and the gate has
to move while connections are open: the option then takes effect on the next
command instead of at the next restart, without reloading the entry, without
re-creating entities and without dropping a link. Raising the cap admits whoever
is already queued; lowering it never interrupts a slot already held, because an
open connection is already costing the adapter its slot and cutting it would
only turn a user's command into a failure. The class also leaves room for the
next step on D-003's list, a command going ahead of a background read, which a
semaphore's FIFO queue has no way to express.

**The options flow** is one integer field, 1 to 8, defaulting to what the entry
asks for now. Zero-config stands (CLAUDE.md rule 4): nobody is prompted and the
default works. It is for the two hosts the default is wrong for, one with
several adapters or proxies that can afford more, and one whose single adapter
is busy with other integrations and can afford less. Changing it fires the
entry's update listener, which re-registers the request and resizes the gate.
That listener deliberately does **not** reload: every update to the entry
arrives there, including the declaration and the write counter this integration
persists as it runs (D-069, D-063), so reloading from it would re-create every
entity each time a counter was saved.

**Tests.** `ha/tests/test_connection_cap.py`, nine of them: one gate whatever
each entry asks, a withdrawn request lifting the cap back, admission up to the
limit, a raise letting a waiter through, a lowering that drains instead of
cutting, a cancelled waiter leaving no slot behind, a slot granted to a caller
that vanishes being passed on, and the form itself saving a value that takes
effect without a reload. The gate is module state on purpose, so the suite
resets it around every test: a request left behind would cap the next test, and
a gate waited on in one event loop cannot be waited on in another.

**Still open on D-003's list:** the adaptive default from
`bluetooth.async_scanner_count`, which changes behaviour for everybody and is
the owner's to rule; commands ahead of background reads; and treating
`BleakOutOfConnectionSlotsError` as a wait rather than a failure.

---

## D-133 — A host out of connection slots is a wait, not a broken device

**Status:** ruled and done 2026-10-23, on the owner's instruction, as the fourth
step of D-003's list and the one that makes the third safe to take.

**What a refused slot costs today, measured by reading the library.** An
exhausted adapter is a *transient* error in `bleak_retry_connector`, so
`establish_connection` retries it up to nine times with
`BLEAK_OUT_OF_SLOTS_BACKOFF_TIME` of four seconds between attempts, and only
then raises `BleakOutOfConnectionSlotsError`. `max_attempts` does not bound it:
that counter is for timeouts and connect errors, and transient errors have their
own ceiling of nine. So a command can sit inside one call for over half a minute,
holding this device's turn (D-131) and one of the host's slots (D-003) while it
does, and then be reported to the user as a device that could not be reached.

**Three changes, none of them a retry.**

1. **One place connects.** `_connect()` replaces four copies of
   `establish_connection`, and it is where the host's answer is interpreted. No
   tenth attempt is added: nine have already been made, and the only thing left
   to decide is who hears about it.
2. **A host-wide hold-off.** The gate of D-132 stops admitting anyone for
   `SLOT_COOLDOWN`, four seconds, which is the library's own figure for the
   ESPHome race where a slot is reported free before it is. Whichever device
   found out says so on behalf of all of them, so the others wait instead of
   each spending their own nine attempts discovering the same wall. The
   connection already in flight is left alone: it has its slot.
3. **The error says what happened.** A command raises `WriteFailed` naming the
   slot and the remedy, because "could not be reached" sends the user to look at
   a device that is sitting there advertising. A background read says nothing new:
   whatever a read fails with, the caller already defers it to the next
   advertisement after `READ_RETRY`, which is the deferral this step is named
   after and which predates it.

**And a thing the bench found, which is why the bench was worth the hour**
(`docs/measurements.md` §20). Two nice!nanos commanded at the same instant, with
the cap moved to one through the new options form: one command waited nine
seconds behind the other device and took fifteen, and `queued_ms` reported **two
milliseconds**. Measured again after the fix, the same arm reports 3673 ms of
queueing and 357 ms of connecting where it had reported 2 ms and 4307 ms. `connect_started`
was being taken *before* the gate, so every wait for a device's turn or a host
slot was landing in `connect_ms`, among the radio's own wait, which is what
`connect_ms` exists to report. The claim made out loud when D-131 shipped -- that
the delay is paid visibly in `queued_ms` -- was not true as implemented. The
boundary is now taken inside the gate: `queued_ms` is everything before this
command was allowed to open a link, `connect_ms` is the link. A cap doing its job
is no longer indistinguishable from a slow radio.

**Tests.** Five more in `ha/tests/test_connection_cap.py`: a hold-off making the
next connection wait, a shorter hold-off not cutting a longer one short, a
command naming the slot it could not get, a read leaving the state alone while
telling the host, and the one that would have caught the measurement bug -- two
devices, one slot, and the wait reported as queueing. `fail_on_connect` on the
GATT fake is new, since nothing could refuse a connection before.

**What is still not done.** The exhaustion itself has never been provoked on this
bench: three devices and a three-slot proxy cannot fill it, so the path is
covered by tests and by reading the library, not by hardware. The adaptive
default of D-003's third step is now the safe one to take, since a cap set too
high lands on a wait rather than on a refused write -- but it is still the
owner's to rule.

---

## D-134 — A command does not queue behind our own housekeeping

**Status:** ruled and done 2026-10-23, on the owner's instruction. The last of
the steps D-003 was given, and the only one of them that was measured as a cost
before it was fixed.

**Measured first.** `docs/measurements.md` §20: at a cap of two, with four
writable devices configured on the bench, a command queued **2528 ms**. Nothing
distinguished it from a state read, so two reads could hold both of the host's
slots while a user waited for a switch to move. The cap was doing its job and
the wrong work was in front.

**Two queues, each still first in first out.** `ConnectionSlots.acquire` takes
`urgent`, and `_admit` drains the urgent queue before the ordinary one. Urgent
means somebody is waiting: a command, and the counter question of §5.6 when a
command is blocked on it. Ordinary is this integration's own housekeeping: a
read pass, a cached GATT table to forget, the counter sync that setup starts in
the background. Urgency is a class and not a scramble, so two commands cannot
overtake each other.

**`__aenter__` is gone from the gate**, replaced by `taken(urgent=...)`. A slot
is a thing one asks for on somebody's behalf, and `async with gate` hid that
question behind a default. Four call sites, four explicit answers.

**Starvation is accepted, and it is the right way round.** Nothing promises an
ordinary waiter a slot while commands keep arriving. A read that waits is
retried on the next advertisement after `READ_RETRY`, and the revision it was
going to read is still there to be read; a command that waits is a user watching
a switch that has not moved. The coalescing window of D-124 also bounds how fast
commands can arrive from one device.

**Tests.** Three in `ha/tests/test_connection_cap.py`: a command taken out of
turn ahead of queued housekeeping and the housekeeping still served afterwards,
two commands keeping their arrival order, and the case §20 measured -- one
device's read holding the host's only slot while another device's command waits
behind it, and overtakes it.

**Not measured on hardware.** Provoking it needs the same four-device contention
§20 found by accident, and the §20 sample is the measurement of the fault rather
than of the fix. What the bench can show is that nothing regressed, which the
campaign of §20 already covers for the paths it exercises.

**D-003's list is now done** apart from its third step, the adaptive default
from `bluetooth.async_scanner_count`, which changes behaviour for every
installation and stays the owner's to rule. It is the safer of the two
directions now: a cap set too high lands on a wait (D-133) rather than on a
refused write.

---

## D-135 — The hold-off did not reach the queue

**Status:** found and fixed 2026-10-24, by a neutral audit commissioned the
morning after D-133 shipped. The audit was asked for code quality and
simplifications; this came out of it instead, which is the argument for
commissioning them.

**What D-133 says.** *"The gate of D-132 stops admitting anyone for
`SLOT_COOLDOWN`, so the others wait instead of each spending their own nine
attempts discovering the same wall."*

**What the code did.** `acquire()` consulted `holding_off` before queueing, and
`_admit()` -- reached from `release()` and from `resize()` -- did not consult it
at all. So the hold-off reached exactly the callers who had not arrived yet, and
every caller already in the queue was admitted the instant a slot came back.

**The failure is the ordinary case, not a corner.** A host runs out of slots
because something filled it, and on this bench what fills it is this
integration's own connections. So the device that discovers the exhaustion is
holding a slot that others are queued for. Cap of 2, four writable devices: A
and B hold the slots, C and D are queued; A's connect finally raises
`BleakOutOfConnectionSlotsError` after its nine transient attempts, calls
`hold_off(4.0)` and releases; C is admitted in the same breath, walks into the
same exhausted adapter, spends its own nine attempts and about 36 s, refreshes
the hold-off, releases, and D goes in behind it. The host-wide stand-down, which
is the whole of D-133's second half, never happened once there was a queue.

**Proven before it was fixed**, at the gate: one holder, one queued waiter,
`hold_off(30)`, `release()` -- the waiter was admitted after 0.0 s with
`holding_off` still reporting 30.

**The fix.** `_admit()` returns early while `holding_off > 0`. That alone would
strand a queue, because `_admit` is otherwise only reached from `release()` and
the caller that found the host full may be the last slot holder: there would be
nobody left to release and the queue would wait for the next arrival instead of
for the cooldown. So `hold_off()` also arms a timer, `_resume`, which re-arms
itself if the hold-off was extended while it was pending. The `call_later` is
guarded for the case where there is no running loop, which cannot have a waiter
either.

**Tests.** Two in `ha/tests/test_connection_cap.py`: a hold-off that reaches
whoever is already queued, and a hold-off that lets the queue through when it
runs out. 229 in `ha/`.

**One thing to know before this is proposed upstream.** The timer leaves a
pending `call_later` of at most `SLOT_COOLDOWN` on the module-global gate. It
fires a no-op `_admit`, and this suite overrides the fixture that would notice,
but Home Assistant core's `verify_cleanup` would see a lingering timer.

**Still not provoked on hardware.** Three devices and a three-slot proxy cannot
fill the host (§20), which is why this was reachable at all: the only thing that
exercises the hold-off today is the tests, and the tests asserted the mechanism
one level too late.

---

## D-136 — What the audit of the integration found, and what is the owner's  [DECISION]

**2026-10-24, branch `fix/hold-off-reaches-the-queue`.** A neutral audit of
`custom_components/bthome_writable/` was commissioned with the instruction used
for the module in D-123: find simplifications, change no behaviour, and measure
every finding by applying it rather than arguing it. It returned one defect
(D-135), five simplifications, and four things that are not ours to settle.

### Taken, each applied with the suites green

1. **`_write_now`'s options are keyword-only.** `coalesce` was being passed
   positionally from the flush loop, so the call read as four anonymous values
   and the one that decides whether state is kept at all was the third. Adding
   the `*` failed 31 tests, which is how the single positional caller was
   located.
2. **`_Queued`, a named tuple for the pending write queue.** The coalescing
   pass and the shutdown path reached into the item by position, and `item[4]`
   was the caller's future.
3. **One `parse_bindkey`.** The discovery step and the reconfigure step each
   decided what a valid key is, in two different shapes. Note the order inside
   it: `bytes.fromhex` before the length test, because `fromhex` tolerates
   internal whitespace and both steps accept a key copied in with spaces.
4. **`_revision_is_read()`**, named once instead of the same four-line
   predicate in both halves of D-130's decision, where the comments explained
   the second occurrence rather than the condition.
5. Two one-line removals: a never-reassigned alias in the write path, and
   `self._urgent if self._urgent else self._ordinary`.

### The owner's, not taken

**A queued read cannot be carried by a command for the same device.**
`coordinator.py` says *"a read that has not connected yet is a read a command
can carry"*, and `_read_connected` exists to draw that line. But `_link()` takes
the device's turn first and queues for a host slot second (D-131), so a read
merely waiting for a slot is already holding the device's turn; a command for
that device then blocks on the device lock, never reaches the gate, and its
urgency (D-134) is never expressed. Measured with the project's own harness: cap
of 1 with the slot held elsewhere, a device whose revision has moved, read
requested and then a command -- **two connections**, the second being exactly
the one D-130 was written to remove. The obvious repair, making the device lock
a one-slot gate with the same priority, does not work: `urgent` reorders waiters
and the read is not waiting, it is holding. **The trade:** either take the host
slot before the device turn, uniformly, which is the deadlock D-131 chose this
order to avoid, or give the read path a cancellable wait and a stand-down, which
is machinery rather than a reordering. Against one extra connection per
occurrence, in a case that needs the cap already exhausted. Note
`ha/tests/test_one_central.py` asserts `_device.locked() is False`, which pins
it to being an `asyncio.Lock`.

**The cache-drop task outlives its config entry.** A layout change fires
`hass.async_create_task(self.async_clear_service_cache())`, so after an unload
or a reload it can still be queued for a device whose entry is gone.
`entry.async_create_background_task` would tie it to the entry. **The trade:**
the cache would then not be dropped when the layout change is the last thing
before a reload, and dropping it is what stops the next write meeting D-012's
stale table. Pre-existing, not from this week.

**`self._candidates[address]` is unguarded** in `config_flow.py`, reachable only
by entering the user step with input without having built the list in the same
flow instance, which the UI does not do. `.get()` plus an abort would make it a
clean refusal. **The trade:** one more abort reason to translate for a case
nothing reaches.

**Untried: `client: Any` to `BleakClientWithServiceCache`** in eight signatures
where the class is already imported, which is what rule 5 asks for. Neither
virtualenv has mypy, so it could not be type-checked, and the test double is
duck-typed rather than a subclass, so a checker pointed at the tests would
complain about the fake rather than the code.

### What the audit said was already sound

`const.py`, `__init__.py` and the five entity platforms. The three
`_remember_*` callbacks look duplicated and are not worth factoring: the
sharing costs their per-key comments and one of them needs a transform.

---

## D-137 — What the audit of the tests found  [DECISION]

**2026-10-24, same branch and same morning as D-136.** The second half of the
commission: 891 lines of tests had been written in three days and nobody had
read them. The instruction was not "review the tests" but something answerable:
**for each module, name a change to the production code these tests would fail
to catch, then make it and report whether the suite stayed green.**

**Fifteen mutations. Nine caught, six not, and five of the six in `slots.py`** --
the module `test_connection_cap.py` was written for. The suite had seventeen
tests about a gate and tested it one level too high.

### The six, in the order they matter

1. **`taken()` without its `try/finally`**, so a slot comes back only on a clean
   exit: **227 green**. Every path that connects leaves through an exception
   sooner or later, a refused write, a link that went away, a host with no slot,
   and each one would tighten the host cap by one until nothing can connect at
   all. Two existing tests pass through that exact path and neither looks at the
   slot.
2. **The two locks of D-131 swapped** in `_link()`: **227 green**.
   `test_one_central.py` proved the device lock exists, which is the half a
   refactor cannot break; the order is the half it can, since the two context
   managers look interchangeable.
3. **The hold-off moved after the queue instead of before it**: **227 green**.
   The comment in `slots.py` says why it is before -- the point is not to take a
   slot and sit on it -- and with the mutation a 4 s cooldown fills the cap with
   sleepers holding slots no connection is using.
4. **`_admit` without its cancelled-waiter guard**: **227 green**. The covered
   race was release-then-cancel; the other order, where the cancellation lands
   first and the dead future is still queued, raised `InvalidStateError` out of
   an unrelated `release()`.
5. **The options form's `vol.Range` dropped**: **227 green**. D-132 specifies one
   to eight and the form test only ever posted 4. A zero would be clamped to one
   by `register_request`, so the user would get something other than what they
   typed.
6. **`_read_due_here` not holding `_reading`**: **227 green**. It bites only when
   the folded read *fails*: a read loop started mid-fold then finds the revision
   still owed and connects again the moment the command lets go, which is the
   connection `READ_RETRY` exists to prevent.

Two further mutations passed and are deliberately left uncovered, which is the
right answer rather than a gap: `release()`'s floor at zero and `acquire()`'s
`not self.waiting`, both defensive, the second unreachable while `_admit` closes
its window on every release and resize.

**Six tests added**, each verified twice: green on the code as it is, and failing
on the matching mutation and on nothing else. `test_folded_reads.py` came out
the strongest of the three modules, with four separate mutations each failing
exactly one of its tests.

### Taken as well

* **One `let_the_others_run`**, in `conftest.py`, where it was written twice with
  different defaults and once inlined. Measured aside: every one of its call
  sites passes with a *single* yield, so the 5 and the 10 were slack and not a
  tuned number. Five kept as margin.
* **One `hold_the_first(gatt, read=n | write=True)`.** The "freeze one GATT call
  mid-connection, assert an ordering, release in a `finally`" block appeared five
  times, each re-deriving the characteristic UUID with its own copy of a helper
  `conftest.py` already had. It is the one piece of these tests a reader has to
  decode, and it was the same five times.
* **One device factory**, `a_lamp_and_a_dimmer`, for a device two modules built
  two ways under two names and a third built inline.
* **A duplicated test deleted** from `test_robustness.py`: it was the first half
  of a `test_connection_cap.py` test that also asserts the limit in force, which
  is the half that proves D-132. The commit that rewrote it should have deleted
  it.
* **One assertion dropped**: `_device.locked() is False` named the lock object,
  so swapping `asyncio.Lock` for anything else -- which is where D-003's
  remaining step leads -- would break a passing test for no behavioural reason.
  The test already proves the behaviour with a second command.

**The autouse fixture is load-bearing, and that was checked rather than
assumed.** Made non-autouse, exactly one test fails, with a `TimeoutError`,
because another test three earlier leaves `SLOT_COOLDOWN` of hold-off on the
module gate. A test could reset it explicitly, but the test that pays is not the
test that leaks, so it would not. One line inside it was redundant: either the
reset before the yield or the one after suffices, and the teardown one is kept,
because it cleans up after whichever test made the mess.

**No flakiness found**, and it was looked for properly: the three modules eight
times, the whole suite five times, the whole suite in reverse file order, and
five suites concurrently on the same machine as a clock stress for the two
real-time assertions. 227 every time, 11.7 s idle against 14.4 to 14.9 s under
load. Those two assertions hold for a structural reason rather than by luck:
each sits behind an `asyncio.sleep` that cannot return early, so load only
widens the margin.

### Counts, which this record supersedes elsewhere

`test_connection_cap.py` 23, `test_folded_reads.py` 10, `test_one_central.py` 4,
`test_robustness.py` 9, **234 in `ha/`**. The figures in D-130, D-133, D-134 and
D-135 are what was true the day each was written.

### The owner's

* **`test_connection_cap.py` is three modules in one**, and the audit is right
  that the seam is wrong: ten tests of `ConnectionSlots` as a data structure with
  no Home Assistant at all, three of the options flow, and four of the
  coordinator's use of the gate. The first group is the only HA-independent code
  in `ha/tests` and the least covered before today; the third belongs beside
  `test_one_central.py`, which is the same subject from the device's side. Not
  done, because `decisions.md` cites these modules by name and a rename is a
  documentation change in four records.
* **`settle(hass, 0.05)` is a fixed-time wait** that new modules have copied into
  their teardown without asking what it waits for. Three of the new tests follow
  it with `await command`, which is the real synchronisation, so the 50 ms buys
  nothing. Worth one pass replacing it with `hass.async_block_till_done()`
  wherever a task is awaited straight after.
* **`verify_cleanup` is overridden suite-wide** to a bare `yield`, for one
  `BluetoothManager` timer, which also stops it noticing a timer of ours. That
  now matters: D-135 adds one. Narrowing the waiver to "the only lingering timer
  is `_async_check_unavailable`" would keep the check for everything this
  integration schedules.

---

## D-138 — What the folded counter question is actually worth  [DECISION]

**Update, 2026-10-25: the 199 ms this decision was waiting on is measured, and
the recommendation changes.** It is the peripheral's connection interval, which
Espruino sets itself: `jswrap_bluetooth.c` documents 7.5 ms while active and
200 ms once the device has been idle for over a minute. Pinning it with
`NRF.setConnectionInterval(7.5)` and changing nothing else takes the same command
from a median of 5.2 s to 3.0 s and the counter exchange from 952 ms to 116 ms,
twelve samples per arm (§22). @enaon reproduced the grid the same day on another
board through two radios, with figures matching ours to the millisecond, so no
central is the cause.

**One half of the explanation did not survive its own test.** The idle minute the
firmware comment describes decides nothing here: a command after 130 s of quiet
and one issued seconds after the previous connection pay exactly the same grid.
The device is slow whenever its own adjustment is in charge.

**So the fold is not what makes a settled command slow**, and its own cost is the
counter exchange, which is 116 ms on a device whose interval is pinned, the order
§17 predicted. **Keep the fold on**: its gain in the case a user meets, the first
command after a quiet period, is measured and large, and the case against it was
mostly a cost every late operation pays. The fold stops being a trade at all if
D-141 is taken.


**2026-10-24, measured, not reasoned.** D-129 folded the §5.6 counter question
into the connection a command already makes. §17 wrote down what that should be
worth and could not test it: nothing on this bench was sealed, because no board
had a firmware with `crypto`. A nice!nano was reflashed today, two more arrived,
and all three agree with the shared CCM vectors, so the question could finally
be asked of a real device. Thirteen samples per case per arm, in
`docs/measurements.md` §21.

**The case the change was made for holds.** A command issued half a second after
a reload is **2.90 s faster folded**, 10.12 s against 13.02 s. The fold removes
5.0 s of queueing and pays 1.76 s back inside the connection. That is @enaon's
case, and it is the one a user feels.

**The case it costs was underestimated.** §17 expected the settled case to be
equal within the spread. It is **3.45 s worse folded**, and about 1.5 s of that
is the fold's own: 715 ms of counter exchange, and a write that goes from 42 ms
to about 800 ms when it carries the question. The remaining 1.9 s is not the
fold's fault but the comparison's: the separate arm connects for the question
40 s earlier and leaves the path warm, which an unsealed device never gets
either.

**One number looked like a defect in the fold, and it is not the fold's.** The
folded write is quantised at 797, 997 and 1197 ms where the separate arm's is 40
to 42 ms, and looked at per sample the quantisation covers every phase after the
counter exchange: the read-back is 401.8 ms in 18 of 26 samples and 601.7 ms in 5
more, two units of 199 ms and three. The separate arm has none of it, and the one
folded sample whose exchange was quick, 98 ms, is also the only write off the
grid. **A connection changes regime about half a second in**, and anything
running then pays whole 199 ms intervals. None of our code has such a number: one
`asyncio.sleep` in the integration, 100 and 250 ms in the module, and no console
pinned. §8 met the same regime from the other side a week ago, 400 ms per write
instead of 15, and called it a lead worth following. So **any second operation
late in a connection pays this**, including D-130's folded read, and of the 1.5 s
the fold appeared to add in the settled case about 750 ms is this rather than the
fold. Its own cost is the 715 ms exchange.

**The experiment was run the same night and half answers** (§21). Twelve ATT
reads in one connection, from this host: the step does not follow the operation
index, since twelve back-to-back reads stay at 15 ms while the one slow pass was
slow from its first read and stayed slow for 6 s. A regime a connection is in,
not a cost that accumulates, which is the shape of connection parameters. But it
could not be summoned again: a sweep of seven silences from 0 to 2 s found
nothing slower than 47 ms. This host's adapter keeps a link fast whatever its
age, and the production figures are the Pi's `hci0`, whose parameters are its
own. **What is left is one measurement on the Home Assistant side**, the live
link's connection interval early and late in a connection, which needs a shell on
HAOS this session does not have.

**The owner's, and it is a real choice:**

* **keep the fold unconditionally**, on the ground that the immediate case is the
  one a user feels and the settled case is housekeeping nobody is waiting for;
* **or make it conditional** on how long ago the question was armed, which turns
  one constant into a policy and needs a threshold nobody has measured;
* **or leave it until the 200 ms wait is understood**, which is the
  recommendation here: the measurement that would settle the choice is cheap once
  that number is explained, and a choice made now could be made on an artifact.

**Bench state after this.** The lamp is sealed and its entry holds the key, which
is a change to the shared bench: a receiver without that key sees an undecodable
BTHome device, not a plain one. `docs/shared-bench.md` says so. The deployed
`FOLD_THE_COUNTER_QUESTION_INTO_A_WRITE` is back to `True`, the lamp is written
off, and the lock is released.

---

## D-139 — The bench runs sealed by default

**2026-10-24, the owner, answering the open item at the end of D-138:** keep the
devices encrypted from now on, as far as the hardware allows. So sealed is the
default state of this bench and in clear is the exception that needs a reason,
which is the reverse of how it has run until today.

**Why it is the right default.** Every receiver path that only runs sealed was
until today exercised by tests and by one Python reference: the counter question
of §5.6, the replay check on the advertising counter, the bindkey prompt and the
Reconfigure step, the `counterReport` handshake, and the 8 bytes of every packet
that encryption spends. A bench in clear cannot fail any of them, so it cannot
report them either. D-138 is the first measurement this project has of a sealed
device at all, and it immediately found a write 20 times slower than its
counterpart in clear.

**What it means board by board**, because "as far as the hardware allows" is not
the same everywhere:

* **`lamp` (`F5:A8:93:67:CB:25`, COM6)** is sealed and stays sealed. Its entry
  holds the key.
* **`lamp2` (COM9) and `lamp3` (COM11)** are sealed when they are first flashed,
  which has not happened yet: they are deliberately dark until the saturation arm
  wants them (D-138). Their Home Assistant entries take the key at discovery,
  through the bindkey prompt the config flow already has, so no entry has to be
  made and then reconfigured.
* **`nano` (`CD:F5:77:3A:B2:16`, COM15)** has `crypto` and can be sealed, but it
  is the board §16 and §20 measured in clear. Sealing it changes what those
  numbers mean, so it happens at a campaign boundary and is recorded, not
  quietly between two runs.
* **`puck` (`C8:80:32:AD:F7:B9`)** is the exception. It runs from a CR2032 since
  2026-10-09, AES-CCM costs it about 135 µA (@enaon's figure, D-049), and it is
  power-cycled by hand. It stays in clear unless a measurement needs it sealed,
  and then it goes back.

**One key for the whole bench**, `231d39c1d7cc1ab1aee224cd096db932`, the one in
`test-vectors/test-vectors.json`. It is public on purpose: the twenty-two vectors
stay directly comparable with whatever a board computes, and nothing on this
bench is a secret worth protecting. A bench key that mattered would also have to
be kept out of the repository, which would put the one number every tool needs
somewhere no tool can read.

**The cost to keep in view.** Sealed, a device spends 8 of its service-data bytes
on the counter and the MIC. The bench lamp fits in 12 of 12 with nothing to
spare, so any entry added to it from now on throws `capacity_exceeded` at
`setup()` rather than silently truncating, which is the right failure but still a
failure. `docs/shared-bench.md` says so where someone adding an entry will read
it.

## D-140 — 0.2.0 is out, #767 is open, and both were verified from outside

**2026-10-25, branch `chore/watch-the-upstream-pr`.** Two things left this
repository yesterday and the owner finished both by hand, since this host has no
GitHub token: the release object a HACS install needs, and the pull request.
Checked from the public pages and the public API rather than taken on trust,
because a tag that is pushed and a release that exists are different objects and
only the second one HACS can see.

**`v0.2.0`.** Tag `v0.2.0` at `89cf6fcb` on `origin`, release *"v0.2.0 - fewer
connections"* published 2026-10-25 by @yerpj, marked latest, not a pre-release,
two assets, which are the source archives GitHub attaches on its own. That is
what a HACS install resolves. Our own CI is green on `0a8effb`, the commit the
tag names.

**[EspruinoDocs#767](https://github.com/espruino/EspruinoDocs/pull/767)** --
*BTHomeWritable: fold a burst of changed() calls, and three fixes* -- opened
2026-10-25 from `yerpj:bthomewritable-fold-changed-bursts` onto
`espruino:master`, one commit `c2c8fd4`, two files: `modules/BTHomeWritable.js`
+68/-56 and `modules/BTHomeWritable.md` +25/-5, which is the diff this repository
generated and nothing else. It carries D-124's fold, D-123's three fixes and the
six exports D-123 removed. `modules/AESCCM.md` is **deliberately not in it**: the
18 lines it is owed are a different subject and belong in their own pull request.
No review and no maintainer comment yet.

**#766 merged on 2026-10-21**, which nothing here had recorded: D-119 still says
it is open on Gordon's side, and that sentence was true the day it was written.
It is left as it stands, the way every record in this file is, and the current
state is where the current state belongs, which is the watchlist.

### The watcher was not watching the two that matter most

`tools/watch_github.py` tracked #761 to #765 and stopped, so the two pull
requests still in play were the two nobody could ask after by running the tool.
Both are on the watchlist now, and the reading it just saved is the first that
includes them.

It also could not run on a host whose credential helper has nothing to offer: it
asked, and raised `no GitHub credential; log in with git once`. Every item on
the watchlist is public, so there is no reason to require one. A run with no
credential, or with the new `--anonymous`, goes out unauthenticated, which
GitHub serves at 60 requests an hour against the dozen this makes, and a 403
without a token now says which limit was hit.

**What the saved reading moved**, beyond the two new rows: espruino#8024 has
gone from 71 comments to 80. @enaon reports D-124's fold as *"a lot faster, very
usable"* and *"maybe the most important improvement usability wise"*, and says
they had not realised that a `changed()` call made the next command ask for the
counter, which is the chain D-129 and D-130 shortened. One question of theirs is
arguably still open: whether the slow first command after a few minutes of
inactivity reproduces on this bench. §21 now answers it, and the answer is the
owner's to post.

## D-141 — Pin the peripheral's connection interval  [DECISION] [HW]

**2026-10-25, branch `bench/pin-the-connection-interval`, measured in §22.** One
line on the device, `NRF.setConnectionInterval(7.5)`, takes 2.2 s off a command
median of 5.2 s. It is larger than every change in 0.2.0 put together, it is on
the Espruino side rather than in Home Assistant, and it is the owner's call
because it changes a default in a module other people's devices run and it trades
power for latency.

**What the measurement says.** Twelve samples per arm on the sealed lamp, same
code, same radio, one variable: the counter exchange goes from 952.6 ms to
115.7 ms, the write from 797.5 to 87.8, the read back from 401.6 to 26.2, the
command from 5.2 s to 3.0 s, and the time to establish the link does not move at
all. In the default arm the write is a whole number of 199 ms intervals in 12
samples of 12; pinned, nothing is a multiple of anything.

**The finding is @enaon's.** He set `NRF.setConnectionInterval(7.5)` on his own
board in espruino#8024 hours before this run, measured both arms and posted them
(§22): his pinned counter exchange is 106.2 ms against our 115.7 and his read
back 17.2 against our 26.2. What this decision adds is a second board, the
control that connecting itself is unaffected, the refutation of the idle minute,
and the reliability datum below. He has asked @gfwilliams the firmware question
himself.

**Three ways to take it**, and only two of them differ:

1. **In the module's `setup()`**, unconditionally. Zero-config, which is this
   project's rule, and it also pins the interval for every other central that
   connects, a Web IDE session included. Simplest, and the bluntest.
2. **Only while a central is connected**, with `NRF.on('connect')` and
   `NRF.on('disconnect')` putting it back to `"auto"`. The cost is then bounded
   to the seconds a command takes, which is where the benefit is. Costs bytes
   from the module's budget, which has 256 free of 25 000.
3. **Documented and left to the user**, which is what the module page can do
   today and what nobody will read.

**The recommendation is 1, and @enaon is why.** He pointed out that setting it
once is enough, and he is right for the reason that decides this: a connection
interval only exists while a central is connected, so a pinned value costs
nothing at all between connections. 2 therefore buys nothing for a device that is
connected to only while a command is in flight, which is every device this
protocol is for, and it costs bytes from a budget with 256 free. 2 is worth
having only where something holds a link open, a Web IDE session or an Espruino
Hub, and that is also the only case where the power question has teeth: at 7.5 ms
the radio wakes 27 times more often than at 200 ms while connected. @enaon's PPK2
is the instrument, and the measurement to ask for is a command's connection, not
an idle device.

**The reliability objection is settled, and it was bad luck.** One command in 11
had failed pinned with *"[org.bluez.Error.Failed] Not connected"*, so the same
run was repeated at a hundred commands per arm: **100 of 100 delivered in both
arms**, median 4.95 s against 2.98 s, 99 of 100 commands over 4 s against 3 of
100, and the pinned arm's median and 90th centile 30 ms apart against 360 ms
(§22). One pinned sample took 23 s, 20.5 s of it opening the link, which is this
bench's ordinary tail and not something an interval governs: it is the only
sample in 200 whose connect exceeded 2 s, and the two arms' connect medians are
the same.

**The power arm is now the owner's own**, on his Otii Arc Pro rather than on
@enaon's PPK2, and it is arms F, G and H of §23 under D-142. That also widens
the question: the figure that settles this one is not a device's idle current but
the charge of one command, and the comparison that makes it readable is the fast
window the module already spends after every disconnect.

**2026-10-26: the power arm is measured, and pinning is not expensive**
(§23). Three recordings on the Puck.js under the Otii Arc Pro, 49 commands
driven from Home Assistant through the ESPHome proxy: two on the automatic
interval and one pinned. **A command's connection costs 1422 uC pinned
against a pooled 1810 uC automatic**, and the mechanism is the one §22
measured as latency: the link is held open 1.96 s instead of 2.34. The fast
window and the advertising are untouched.

**The 27x does not appear, and that is the answer the decision needed.** At
7.5 ms the radio wakes 27 times more often than at 200 ms *while connected*,
and it never cost anything here because the central had already chosen 7.5
ms with nothing asking it to: there was no slower interval to lose. For a
central that would negotiate something slow and then hold the link, the
arithmetic stands untouched, and this bench cannot produce that central.
`hold_link.py` auto against pinned is still the recording that would settle
it.

**The saving is real in direction and weak in size, and an earlier reading
of it was wrong.** Against the first automatic recording alone the whole 388
uC appeared to sit in the burst of unbroken radio a connection opens with,
190 ms automatic against 79 pinned, which pointed straight at the connection
parameter update procedure. The second automatic recording came back at 80
ms, so that burst is the same in both arms and 190 ms was the first
recording's own: there was an unlabelled second variable on the Home
Assistant side. The arms are also separated by less than the automatic arm's
own spread, 1330 to 2725 uC against 1390 to 2277. So what the power arm
establishes is that **option 1 costs nothing**; §22's 100 commands an arm is
what establishes that it gains 2.2 s.

**The recommendation is unchanged and now cheaper to defend: option 1,
unconditionally**, with the held-open link documented as the one case that
wants `"auto"` back. Holding the decision for a recording nobody is waiting
on buys less than taking it and writing down the exception.

**Why it is also a question for @gfwilliams.** The firmware comment says activity
raises the interval back to 7.5 ms after more than one BLE operation. A folded
command performs four to six and never leaves the grid, so either the raise is a
parameter update the central grants over more intervals than these connections
live, or ATT traffic is not what counts as activity. If the raise can be made to
work, no module needs to pin anything.

## D-142 — Current is a characterised quantity, and it belongs on the module page  [HW]

**2026-10-25, the owner, in espruino#8024.** He has committed to measuring
current on both boards, a Puck.js and a nice!nano, and he wants the result on
the module's documentation page rather than only in a measurements file:
*"ça aidera à convaincre les adopteurs"*. That is the decision, and it changes
what counts as finished here.

**The instrument is his Otii Arc Pro, one board at a time.** A source measure
unit rather than a shunt: it supplies the board and measures it, nanoamps to
5 A, current at up to 4 ksps. Two consequences are in §23 rather than here --
the nice!nano's 3.7 V rail is above the Arc's high-accuracy ceiling on USB power
and wants its DC adapter, and 250 us a sample means this rig measures charge
over windows rather than the peak of a single advertising event -- and one is a
decision: because only one board sits on the meter at a time, the floor arm is
part of each board's own sitting and no row of the published table compares the
two boards under one setup.

**2026-10-26, the owner: the nice!nano arm is off, one board is enough.**
The Puck.js campaign ran the same day and the table is complete, so the
second board's 45 minutes would have bought exactly one coefficient: three
of the four are the module's, the radio's and the central's, and only the
floor is the board's. His call, and the right one -- a reader can measure
their own floor with the meter and no sketch at all, which is better advice
than a table of two boards they do not own.

What goes on the page changes with it. The table is published as **a Puck.js
on 3.0 V with Espruino 2v29**, named as such, with the arithmetic for
substituting another floor beside it: `--floor <yours> --adv-charge 14.194
--command-charge 1810 --command-seconds 2.34 --life --capacity-mah 154`. §23 says which coefficient
travels and which does not. The three gaps that remain are not the second
board's -- a device whose advertised values move (`Qrebuild`), a link held
open, and any supply below 3.0 V -- and the first two were already deferred
for cause.

**2026-10-26, the campaign ran and the two checks earned their place.** Four
recordings on the Puck.js, 49 commands, and the whole table is measured
(§23). The one thing worth promoting out of the measurements file into this
log is what the checks did: the 7-by-7 table was **14% wrong in the cell
that carries its headline claim**, and nothing but a recorded cell could
have found it. The model billed the seconds a command spends connected to
the fast window as well as to the command, which is invisible at one command
a minute and is the whole error at four. `power_table` now carries a fourth
coefficient for it.

So the sentence in this decision that the checks are not optional was right,
and it is worth keeping for the second board: **a cell computed from
coefficients is not a measurement, and the cells to record are the ones
whose value an argument rests on.** The saturation moved from 2.00 to 1.855
commands a minute with the fix, which leaves the published advice intact and
with less margin than it looked to have.

**2026-10-26, the owner: the published life is 70% of the cell, and the
figure stops where the radio does.** Two changes to what gets published,
both his call, and the second of them found a mistake.

The days table is computed on **154 mAh**, 70% of a CR2032's nominal 220.
The rating runs down to 2.0 V, which is under Espruino's brown-out; the cell
loses about 1% a year to self-discharge; and its internal resistance climbs
as it empties, against the 5.6 mA peak of a transmit. None of the three is
modelled and every measurement was taken at a flat 3.000 V, so 0.7 is an
allowance rather than a result and §23 says so in as many words. **The
microamps stay as measured and only the days carry it**, which keeps the
judgement in one number a reader can change: `power_table --capacity-mah
154`.

And the module page gets **a figure as well as a table**,
`docs/figures/puck-battery-life.png`: days against the advertising interval
at 1, 10, 50, 100 and 200 commands a day, with the 2 s default marked. It
stops at 10 s because `checkInterval` refuses anything outside **20 ms to
10 s** for `interval` and `fastInterval` alike, which the table's own 10 s
row had never said out loud and which a draft of the figure had already
violated by drawing out to 30 s. The figure carries the one statement the
table cannot: **726 days is the ceiling of everything this module can be set
to do**, 1.99 years, so two years on a coin cell is out of reach whatever is
configured. That sharpens the published advice rather than changing it:
`fastTimeout` is the lever above about 105 commands a day at the 2 s
default, and below it the lever is `interval`, as far as the 10 s the radio
allows.

**What it fixes, and it is a real gap.** This project has quoted current figures
since §8 and it has never measured one. Every microamp in `docs/measurements.md`
is @enaon's PPK2 on his own board, at a 1 s advertising interval, as a difference
between two versions of the module: ~235 uA before the rebuild fix, ~50 uA after,
~45 uA with the module not loaded but his own lamp script still running (§8),
and P1's whole recoverable cost inside
5 uA (§9). Those answered whether a change was worth making. None of them
answers what a device running this module costs, which is the only power question
an adopter has, and three sentences on the module page currently read as if they
did -- *"over 100 uA of idle current for nothing"*, *"an empty wake measured
under 10 us"*, *"within about 5 uA"*. They are honest about being deltas; they
are also the only numbers there, so they get read as the device's bill.

**And the shape he wants is a reference table, which is lighter than the
matrix below.** Sealed throughout, the advertising interval swept from 200 ms to
10 s, the write rate from 1 to 6 a minute, *"ça donne un tableau de référence
que quiconque peut utiliser pour estimer son cas d'usage propre"*. It is also
49 cells, which is not 49 recordings: the terms add up, so three measured
coefficients give every cell and two recorded cells check them. §23 carries the
model, and `tools/power_table.py` is the arithmetic with its own tests --
including the structure it predicts, which is the finding to look for: a command
opens the fast window for `fastTimeout`, so at **two commands a minute the
window never closes**, every row collapses onto one number, and the advertising
interval stops showing in the current at all. If that holds, the advice on the
module page is that a device commanded often should shorten `fastTimeout` rather
than lengthen `interval`, which is not advice anyone has given before.

**The nine arms below are what that replaces**, and three of them stay worth
coming back to for cause: a board with no sketch if the fitted floor looks
wrong, forced rebuilds if the table is to cover devices advertising a value that
moves, and a link held open, which is the one case a per-command charge cannot
represent.

**Nine arms, and the procedure is §23.** The floor with no sketch at all, the
three advertising intervals, sealed against in clear, the timer's cost, a
rebuild as charge rather than as milliseconds, a command, a command with the
interval pinned, a link held open, and the fast window after a disconnect.
Prepared this session and ready to run: `espruino/bench/power-arms.js` selects an
arm with four constants and raises a marker pin for exactly the connection or
rebuild being measured; `tools/power_charge.py` integrates the marked windows out
of an exported trace into microcoulombs above the advertising floor, with tests;
`tools/hold_link.py` is the quiet central the held-open arm needs. The sketch
loads over the radio rather than the cable, because the board under the meter is
powered by the meter and a USB console would be both a supply and a connection.

**Three of the arms decide something, and the rest are context.** Arm I, the
fast window, prices `fastTimeout` for the first time: 30 s at ~90 uA after every
disconnect is ~2.6 mC, and if that is right it is more than a pinned command
costs, which settles D-141's power objection by showing the module already spends
more than that without anyone minding. Arms F and G are D-141 itself, a command
each way. Arm H is the exception that could still change it: at a 7.5 ms interval
a connected device draws something like 530 uA, so a link somebody leaves open
flattens a coin cell in weeks, and if that is a case this module supports then
pinning once in `setup()` needs a guard after all.

**The page section is the deliverable, not the data.** §23 holds the shape of it:
a table whose first row is the board with the module not loaded, because that is
what makes every other row attributable, and whose last two rows are the two
D-141 arms. It goes on the page with real figures in it and not before, which
means one more EspruinoDocs pull request after #767, not an edit to it.

**What stays the owner's.** The measurement itself, and @enaon's PPK2 figures
remain his: the page credits both. Nothing here is published before the numbers
exist.

**2026-10-26, @enaon: the floor we had been quoting was his whole
application.** He read the published table and corrected the one figure in it
that was not measured here. **~45 uA was never a floor**: it is his lamp script
entire, about 15 uA of PIR polled every 400 ms, 8 uA of touch button, 17 uA of
advertising and some 5 uA of floor, and he puts a bare nice!nano at **2 to
6 uA**. So this Puck.js at 7.35 uA is the *higher* of the two floors the
project has, not six times the lower, and the prediction that *"the firmware's
floor dominates"* failed at its premise rather than at its arithmetic. What
stings is that the caveat was already here, in his own 2026-10-15 figures
above: *"a PIR and a touch button included, which he says account for some
25 uA of each total"*. It was dropped in the copying, which is the one failure
mode a measurements file has. Corrected in four places in §23 and §8; the
public reply that used 45 as his floor is the owner's to correct, and it
understated his autonomy rather than ours.

**And he hands the campaign its first outside cross-check.** 14.19 uC an
advertising event is 14.2 uA at a 1 s interval; he measures ~17 uA for
advertising at 1 s, on a different board with a different instrument. Within
20%, which is exactly the *"within tens of per cent"* the coefficient table
claims for that row, and it is now cited there. A second figure worth keeping:
a nice!nano clone wants `D13.reset()` before any measurement, or its VCC
regulator adds some 50 uA.

**His one open objection stays open, and it is his to settle.** He argues that
on a coin cell the *peak* matters more than the average, because a pulse costs
a cell more than its charge. Nothing in §23 contradicts him: the coefficients
are charge per event, so the pulse is already integrated, and what pulses take
out of a cell is the capacity it can still deliver -- which is the whole reason
the days column runs on 154 mAh rather than 220. The measurement he proposes,
peak and duration for advertising against a connection at 200 ms and at 7.5 ms,
cannot be made on this bench: 250 us a sample resolves charge over a window,
not the peak of one advertising event (§23). His PPK2 at 100 kHz can, and the
question is worth the answer.

## D-143 — A Jolt.js refused both packets, and the module was inheriting the radio's state

**2026-10-26, @gfwilliams in espruino#8024.** He ran the page's own example on
a **Jolt.js with 2v29** and `setup()` threw
`Uncaught Error: ERR 0x10 (INVALID ADDR) (:2908)`, with the frame pointing at
the `refreshAdvertising()` call. His words: *"honestly I'm not sure why, or
where it's coming from!"*. The same module and the same example work on the
Puck.js he tested on 2026-10-07.

**Where it comes from.** `(:2908)` is a firmware line, and in RELEASE_2V29
`targets/nrf5x/bluetooth.c:2908` is the `jsble_check_error` on
`jsble_advertising_update()` inside `jsble_advertising_start()`, which on
SoftDevice 6 and up is `sd_ble_gap_adv_set_configure`. 0x10 is
`NRF_ERROR_INVALID_ADDR`, documented in the S140 headers as **"Invalid pointer
supplied"** -- a *Bluetooth* address that is malformed is a different code,
`BLE_ERROR_GAP_INVALID_BLE_ADDR`. So the radio refused to be configured
because a pointer it needed was missing, and the message names an address for
a reason that has nothing to do with BLE addressing.

**He reached the same function from the other end.** Later the same day:
*"Looks like it's from jsble_advertising_update - I'm not sure why though. I
guess it could be a generic issue rather than BTHome related."* It is generic:
nothing `sd_ble_gap_adv_set_configure` is handed there belongs to BTHome, and
all this module contributes is the combination of options that reaches the
branch below. What it can still be blamed for is how little its own error
said.

**One defect of that report is ours.** A raw firmware error can only have come
out of the *fallback* in `publish()`: the first refusal is caught and rethrown
as `advertising_rejected` naming the packet and the reason, so a raw error
means the small packet was refused too and its throw escaped alone, taking the
first error with it. That is why his `onError` printed nothing and why the
trace points at `setup()` rather than at a packet. Fixed here: the fallback has
its own net, one `advertising_rejected` names **both** refusals and their
sizes, and `lastSd` goes null so the next rate change rebuilds rather than
republishing bytes the radio never took.

**The likely cause of the refusal, which is not proven.** Espruino holds the
advertising flags in the stack rather than in the call: an option nobody passes
keeps whatever the last caller left there, and `phy:"coded"` or
`extended:true` *latches* `BLE_IS_NOT_SCANNABLE` with a warning and never
unlatches it. With scannable off and connectable on, `jsble_advertising_start`
picks `BLE_GAP_ADV_TYPE_CONNECTABLE_NONSCANNABLE_DIRECTED` and then sets
`adv_params.p_peer_addr = NULL` unconditionally: a directed advertising type
with no peer address, which is exactly a missing pointer. That branch exists
only on the SoftDevice 6 path, which is why an nRF52832 Puck cannot show it --
SDK12 sets data and parameters in two separate calls -- and Jolt.js is the
board whose own config carries
`NRF_SDH_BLE_GAP_EVENT_LENGTH=6  # Needed to allow coded phy connections`, so
a coded-phy experiment in that board's past is not a far-fetched history.

**What changed on our side, and what it costs.** `advOptions()` now names
every option, `scannable:true` included, so none of the module's advertising
state is inherited from whatever the board was doing before. On a device that
never turned scannable off this changes nothing at all: scannable is the
default, so no advertising behaviour and no power coefficient moves. The
published module is 24 971 bytes against the 25 000 budget, which leaves
**29 bytes of headroom** -- the next change to this file pays for itself in
first sentences before it pays for anything else.

**What stays open, and whose it is.** The firmware half is @gfwilliams', and
confirming the diagnosis needs a Jolt.js, which this bench does not have. Two
commands on his board discriminate: the module's own options on a hand-written
packet, which should reproduce `ERR 0x10` without the module involved, and the
same with `scannable:true` added, which should not. The owner posts; the draft
is his to send or to rewrite (D-091).

**Closed upstream 2026-11-05.** @gfwilliams merged `9745a6b7`, *"nRF52840: Fix
ERR 0x10 (INVALID ADDR) in NRF.setAdvertising with scannable:false (fix
#2772)"*, and closed
[#2772](https://github.com/espruino/Espruino/issues/2772) as completed. The fix
is in `jsble_advertising_start()` and it confirms the diagnosis of this entry by
its shape: for legacy advertising the CONNECTABLE_NONSCANNABLE_DIRECTED branch
is deleted outright, so the directed type with its NULL peer address can no
longer be selected at all. `scannable:false` with `connectable:true` now clears
`BLE_IS_NOT_SCANNABLE` and warns *"Connectable legacy advertisements can only
be used with scannable:true. Enabling scan response."* It throws nothing, which
is a behaviour change for any sketch that relied on the throw; this module never
could, since it passes `scannable:true` (`advOptions()`), and the comment above
that function now records that the error became a warning.

## D-144 — Two audits that could not see each other, and the prose held while the figures did not

**2026-10-27, on the owner's instruction.** Two agents were run with no
knowledge of each other. The first compared every document in the repository to
`spec/PROTOCOL.md`, the test vectors and the code, read-only, and was told which
defects were already known so it could not claim them. The second was given
`PROTOCOL.md`, the vectors, the fixtures, `PLATFORMS.md` and the three still
valid sections of the working document, and nothing else: `espruino/`,
`custom_components/`, `tools/`, `docs/` and `decisions.md` were closed to it,
and it implemented the device side in a scratchpad from the specification alone.
It passed the 22 vectors on both crypto paths and reproduced nine of the ten
fixtures byte for byte.

**The shape of the result is the finding.** The prose was sound: no stale
narrative outside its own banner, no invented option or error code, no broken
relative link, one protocol version across the six files that state it,
`hacs.json` and the manifest agreeing with the install guide. Everything wrong
was a number. Twenty-four findings, and the ones acted on are in `CHANGELOG.md`
under Unreleased.

**The worst of them was a correction that had not been swept.** On 2026-10-26
the claim that @enaon's board idles at ~45 uA was corrected in sections 8 and 23
of `docs/measurements.md`, because the 45 is his whole lamp script and not a
floor. It stayed wrong in section 9, in a paragraph that leans on it to bound
what P1 could recover. The bound itself survives, since both of @enaon's
readings carry that script and the difference between them is the module and
nothing else -- but the sentence published the thing we had just agreed was
false. **The habit this produces: a correction to a two thousand line document
is not done when the passage is fixed, it is done when the file has been
greped.**

### Two claims refused, and why

**The module page's "within about 5 uA" is right.** The first audit filed it as
a consequence of the section 9 error. It is not: the 5 uA is the fixed module
against the same board with the module not loaded, with the lamp script running
in both arms, which is exactly what the page says. Only the page's companion
figure was vague, "over 100 uA of idle current", and that was sharpened to the
measured delta rather than corrected: ~185 uA, 235 against 50.

**`PLATFORMS.md` does not contain the length rule the second agent found there.**
It reports the framing of the command object as living only in receiver
guidance, which would be bad enough. `PLATFORMS.md` carries no such formula and
declares that ids, lengths and formats are deliberately not repeated in it. The
gap is therefore wider than reported, and it is recorded below as the owner's.

### What the clean-room implementation says about ours

**It converged, and that is the result.** Both implementations reuse the
upstream BTHome module by encoding a one-object advertisement and taking the
bytes back out, both undo its `packetId` side effect for the same reason, and
both write AES-CCM in JavaScript because `boards/PUCKJS.py` enables `AES` and
not `AES_CCM`. Both keep a single counter advanced at resealing rather than per
packet, for the flash. Two independent readings of rule 3 produced the same
gestures, which is as close to a validation of the design as this project can
get without a third implementer.

**Two things worth taking.** It holds its per-entry state as four parallel
`Uint8Array`s plus a bitfield instead of an object per entry, and measures ~34
JsVars for one entry and ~89 for twelve; our published constraint is source size
and not RAM, so this is a gain on an axis nobody here is watching yet, and it
wants a measurement before a refactor. And it exposes a count of silent refusals
(`exports.rejects`), which answers a complaint ours shares: a write too long for
the MTU is refused and the loss leaves no trace an application can see.

**One place ours is right and it is not.** It leaves the ordering of
section 2.2 to the upstream module's own sort by object id, which is free
because `0xFF` is the largest byte. Our stable insertion sort exists for what
that cannot serve: several entries of the same type must keep declaration order,
because declaration order is characteristic order.

### What is the owner's, and goes to Gordon

Four spec items, none of them touched here beyond one cross-reference:

1. **Section 2.4 confuses two firmwares**: "the same board with `showName:false`
   takes 22" (line 142). Section 5 of the measurements says 20 for the 2v29.396,
   which takes 5 with its name, and 22 for the 2v29.242, which takes 7. The
   module's own header states it correctly.
2. **Section 2.1's entry count does not follow from its own arithmetic** (line
   84): "17 to 22 bytes ... so 13 to 17 entries". The measured range is 5 to 22,
   as section 2.4 of the same document writes; and 17 less 3 less 2 is 12, while
   22 less 3 less 2 less 2 is 15. Only the theoretical 19 checks out. The second
   agent reached the same spot from the other side and added what was missing:
   sealed, the packet loses eight more bytes, so about 13 entries.
3. **The framing of the command object `0x3B` is in no document.** The module
   reads `2 + (pl[1] & 0x1F)`, with the upper three bits reserved by BTHome and
   a separate `1 + pl[1]` for text and raw. Section 4.3 says only that "two of
   those bytes are its own framing". The second agent named this as the one
   place it would have implemented wrong from the normative text, and it is a
   sentence missing from section 4.2.
4. A write too long is refused with nothing to see, and the MTU is not
   negotiable from either side. Both agents arrived at it independently.

Corrected here because it is a cross-reference and not a claim: section 3.2 cited
`docs/measurements.md` section 14 for the 832 ms read cycle, which is section 13.

**Both reports are archived**, the audit at
`scratchpad/doc-audit-2026-10-27.md` and the clean-room module with its design
journal at `scratchpad/cleanroom/`, the journal's own list of fourteen spec
ambiguities included: the write counter's initial value, which only a vector
fixes; the `0xFE`/`0xFF` nonce bytes, likewise; the 250 ms grouping window,
which is a callout and not a rule; and the counter report before any write ever
happened.

## D-145 -- 2.0-draft.9: the arithmetic of §2.1, one firmware per sentence in §2.4, and a refusal the device can see

**2026-10-27, on the owner's instruction**, three of the four spec items D-144
handed back are settled and the fourth is deferred. What drove the split is not
which file a finding is in, it is whether an implementer behaves differently
once it is answered.

**§2.1's entry count, which its own arithmetic refuted.** The section said 17 to
22 bytes of service data give "13 to 17 entries". Take the device-information
byte, two bytes of packet id, two for the declaration's own id and count, and
two for the settings revision when any entry is readable, and 17 gives 12 while
22 gives 17: so **12 to 17, or 10 to 15 with a settings revision**. Sealed, the
counter and the MIC spend eight more, which leaves **4 to 9**. The section now
says that, and the theoretical 19 it is measured against still checks out (24
less the info byte, the packet id and the declaration's two). The wrong figure
came from D-105, where it replaced "around twenty-five entries", a figure nobody
had measured at all; D-105's own paragraph in this file keeps the arithmetic it
published, as the record of what was believed then. **The clean-room reader of
D-144 reached the same spot from the other side**, and the sealed line is its
contribution.

**§2.4 read one budget off two firmware builds.** "The low end is a nice!nano
advertising its name; the same board with `showName:false` takes 22" pairs one
build's 5 bytes with another's 22; on the build that takes 5, the name off takes
20, and the build that takes 22 takes 7 with its name. The sentence now gives
both ends as ranges, 5 to 7 with the name and 20 to 22 without, and **names no
build**: which build does which belongs to `docs/measurements.md` §5, where it
is measured and keyed to D-046 and D-049. The owner's call, and it is the right
one for a normative document: the protocol has no business tracking a patch
level. The module's own `maxServiceData` note lost the same detail, which paid
for part of what follows.

**A refusal the device can see (§7, new bullet).** §4.2 already said that a
platform acknowledging a write before application code runs cannot refuse it
with an ATT error, and that §3 is why. What it did not say is that the device
then owes its own user something. `onError` was optional in the module, so a
device deployed without one had **no trace at all** of a write it did not apply:
the central had its acknowledgement and nothing else did. §7 now asks for a
callback or a count, and the module answers with `exports.rejects()`, a count
per error code reached through one `reject()` helper on all six refusal paths
(the three in `openWrite`, the undeclared entry, a `set()` that threw, and a
mis-sized challenge to the counter report). Per code rather than a single total,
because a receiver holding a stale layout and a bindkey that does not match are
not the same problem.

**What it does not do, and the honest limit.** A write too long is refused by
the stack below the module: Espruino's own `maxLen` on the characteristic makes
the SoftDevice return an ATT error, so no JS handler runs and there is nothing
for `rejects()` to count. That refusal is the one notice the central gets, and
taking it into JS to count it would mean raising `maxLen` and acknowledging the
write first, which is strictly worse for the receiver. So the length case stays
as §4.4 leaves it: discovered by being refused, and documented rather than
negotiated. The item D-144 raised is answered for every refusal the device can
observe, and named as unobservable for the one it cannot.

**Deferred, on the owner's instruction: the framing of the command object
`0x3B`.** It is in no document, and the clean-room reader named it as the one
place it would have implemented wrong from the normative text. It is also the
only one of the four that would make a reader's code differ, which is exactly
why it is not being written in a hurry: the upper three bits are reserved by
BTHome and not by us, and the sentence should be checked against the upstream
format before it is written as a MUST. It stays on the list.

**Not raised with Gordon**, on the owner's instruction: the entry-count figure
is in his public reply from D-105 and stays there uncorrected. It is a count of
entries nobody has built a device to approach, and the exchange has better uses.

### What it cost, and the budget that did not move

The module grew 59 bytes of published source and was 83 over the 25 000-byte
budget at the first build. It was paid rather than raised, by the method D-114
established: the generator publishes the first sentence of every block comment,
and `CHANGE_HOLD`'s had grown to two clauses and 149 bytes. Shortened, with its
rationale moved one line down where it is still read in the source, it gave back
79. Published size is **24 951 bytes**, 49 under, and `BUDGET` is still 25 000
for a third release in a row.

## D-146 -- The two module fixes of draft.9, validated on hardware

**2026-10-27, on the owner's instruction**, the three module changes that went
to `main` with `2.0-draft.9` were run on a board rather than only under Node.
What was at stake: `rejects()` counts from inside the Bluetooth stack's own
`onWrite` callback, which is precisely where D-114 found a `TypeError` that
nothing catches, and `setAdvertisingInterval()`'s guard was fixed from a bug
found by a measurement and never re-measured.

**The board is the lamp**, `F5:A8:93:67:CB:25` on `COM6`, re-uploaded with
`espruino/dist/revision-lamp-standalone.min.js`: its own sketch, with the
module of this commit inlined. So the bench keeps the device
`docs/shared-bench.md` describes, the same two writable entries, the same
public bindkey and the same Home Assistant entities, and gains the fixes. RAM
only, as that board has always been.

### `rejects()`, five codes and two acceptances

Six writes over two connections from this host, to entry 1 (`2FAA0001`), all
six **acknowledged by the stack** before application code ran, which is §4.2's
point and the reason the count exists:

| Written | Counted |
|---|---|
| `1e01` plain, 2 bytes, shorter than the sealed framing | `truncated` |
| garbage ciphertext, counter 1000 ahead of the mark | `mic_mismatch` |
| garbage ciphertext, counter 1000 (behind the mark) | `counter_not_increasing` |
| garbage ciphertext again, counter ahead | `mic_mismatch`, now 2 |
| sealed `1e01` | nothing: applied |
| sealed `1e0102`, one byte too many | `trailing_bytes` |
| sealed `0901`, a count written to a light entry | `objectid_mismatch` |
| sealed `1e00` | nothing: applied, and the light is left off |

`bw.rejects()` came back `1/2/1/1/1` for the five codes in that order, with
`E.getErrorFlags()` empty throughout. The sealed payloads were built with
`tools/gen_test_vectors.py`'s own `seal()`, from the mark read out of the
board's `.bwctr` (`w: 1792873045`), four counters above it: Home Assistant's own
counter is the clock in seconds, so it was past them again within four seconds
and the device's counter was left where it would have been.

### The interval guard, in both directions, twice

Advertising events heard from this host, grouped into bursts because one packet
arrives on more than one channel:

| Interval asked for | Bursts |
|---|---|
| 1000 ms, as `setup()` left it | 0.15 /s |
| 100 ms | 1.35 /s |
| 1000 ms | 0.20 /s |
| 100 ms | 1.27 /s |
| 1000 ms | 0.20 /s |

The second and third rows are the bug: before this fix the guard compared the
rate being asked for against the *fast* interval rather than against the
interval itself, so once a device had been set to 100 ms every later call
updated the module's own idea of the rate and handed nothing to the radio. It
now changes back, repeatedly. The absolute rates are this host's reception and
not the device's output: it hears roughly one packet in seven from that board,
and the comparison is what the measurement is for.

### What the bench cost, and what it did not

**`lamp2` was the first attempt and is a poor target from this host.** It was
loaded with a purpose-built sketch over the radio (`espruino_deploy`, so its
Storage now holds `BTHomeWritable`, `BTHome` and `AESCCM`, and its `.bootcde`
was erased, which changes nothing for a board that has always run from RAM).
It advertised, `setup()` came up, `rejects()` answered `{}` -- and the host
then heard 3 advertisements in 20 s at -78 dBm, and a 45 s active scan found
nothing at all. It is a connection-slot board, reached through the proxies, not
a board to measure from here. It was reset and left dark.

**The Puck will not take a 21 kB bundle in RAM.** `espruino_ble --load` of
`encrypted-light-standalone.min.js` stopped at block 94 of 95 with
`Module "BTHome" not found`, which is the inlined module arriving after
something that wanted it, on a board whose variable memory had run out. The
Puck was rebooted with `E.reboot()`, came back on its own `.bootcde` at -52 dBm,
and Home Assistant reads its sealed packet again: battery 81, illuminance 144,
switch off. `docs/measurements.md`'s paste-limit note (D-093) is about flash and
about examples; this is the same wall from the other side, over the console.

Both lights are off, `lamp2` is dark, and the bench lock was released.

## D-147 -- The advertising latch, reproduced on a Jolt.js, and the fix validated on the board that failed

**2026-10-27.** The owner put a Jolt.js on `COM18` and left the bench open.
That board is the one thing this project never had: a firmware with the coded
phy, which is what @gfwilliams' report of 2026-10-26 turned on before the module
threw at him. `JOLTJS 2v28`, `fa:9c:55:a4:6a:0b`,
`MODULES=Flash,Storage,heatshrink,neopixel`, so no `AES` and nothing sealed runs
on it. Everything below is the USB console, nothing written to flash.

### The failure, in two calls

    NRF.setAdvertising({},{interval:1000,connectable:true,discoverable:true,whenConnected:true,showName:true})
    =undefined

    NRF.setAdvertising({},{phy:'coded'})
    WARNING: Extended/coded advertisements can only be used with scannable:false. Disabling scan response.
    =undefined

    NRF.setAdvertising({},{interval:1000,connectable:true,discoverable:true,whenConnected:true,showName:true})
    Uncaught Error: ERR 0x10 (INVALID ADDR) (:2902)

The same five options, before and after. **The warning is the whole bug**: it
announces that `scannable` has been turned off and does not say that it stays
off, so the next perfectly legal connectable call is a directed advertisement
whose peer address the firmware leaves NULL, and the SoftDevice refuses to be
configured at all. The frame the error is thrown in belongs to the caller, which
is why it reads as the caller's fault. Line 2902 here, 2908 in the 2v29 sources
read on 2026-10-26: the same `jsble_check_error` after
`sd_ble_gap_adv_set_configure`.

### Four more facts, each one call

1. **Naming `scannable:true` clears it**, and the call after that may leave the
   option out again and still work: the state is inherited in both directions.
2. **`scannable:false` with `connectable:true` throws identically**, and latches
   too: the call after it, without the key, throws as well. So the coded phy is
   not the cause, it is one of two ways to reach an impossible combination. This
   is the second writer of the flag that the 2v29 sources named, confirmed from
   the outside.
3. **`connectable:false` with `scannable:false` is accepted.** Non-connectable
   non-scannable is a legal type and needs no peer address, which is what
   isolates the fault to the connectable branch.
4. **A reset clears it.** After `poison(); E.reboot()` the five-option call
   returns `undefined` again, which is exactly the "upon trying now after a
   power cycle it works" of the report, and it is a RAM flag in `bleStatus`.

### The fix, on the board that failed

`espruino/bench/jolt-scannable.js` is the sketch this needed, bundled with the
module of this commit and run from RAM. Each line below is **one statement**, so
no advertising tick can run in between and repair the flag unseen, which is a
trap this measurement fell into once:

    poison();try{fiveOptions();...}      -> five options THREW ERR 0x10 (INVALID ADDR) (:2902)
    poison();try{bw.update();...}        -> the module: no error
    poison();try{bw.setAdvertisingInterval(2000);...} -> rate change: no error

So `c718aed` is validated where it matters, and there is a bonus: because the
module names the option, **its next publication repairs the board for whatever
runs after it**. A five-option call made after the module has advertised once
succeeds, which is how this measurement first fooled itself.

The device advertises a well-formed packet throughout, heard at -54 dBm:
`40 00 36 09 37 ff 01 1e`, BTHome v2 in clear, packet id, a count that moves
every packet, and a one-entry declaration of a light.

### What else the board taught

**A Jolt.js refuses 8 bytes of service data with its name on.** `setup()` threw
`advertising_rejected ... ERR 0x9 (INVALID_LENGTH)` on the first try, because
"Jolt.js fa0b" costs 14 of the 31 bytes and Espruino always adds its
manufacturer id. `showName:false` and the same packet goes out. That is the
module header's own advice, measured on a third board, and the error names the
size as `e0436d9` intended.

**`rejects()` holds in clear as well as sealed.** Five plain writes to entry 1
from this host: `1e01` applied, `1e0102` counted `trailing_bytes`, `0901`
counted `objectid_mismatch`, `1e` counted `truncated`, `1e00` applied and left
`lamp.on` false. `1/1/1` and no error flags. With D-146's sealed run on the
lamp, every refusal path in the module has now been counted on hardware.

### The board, and the bench

The Jolt is left running the bench sketch from RAM, so a power cycle leaves it
bare and silent. It is **not** in `tools/devices.py`: it has no Home Assistant
entry, and the tools that read that file assume one. It is described in
`docs/shared-bench.md` instead.

**The firmware half closed on 2026-11-05** with `9745a6b7` (D-143). What that
changes for this entry is the recipe, not the result: the two-command
discrimination run on the Jolt.js on 2026-10-27 reproduces `ERR 0x10` on 2v28
and on 2v29 builds older than that commit, and on a build that carries it the
second command prints the *"Enabling scan response"* warning instead of
throwing. The six options this module passes are unchanged and remain correct
on both.

## D-148 -- A write one byte too long does not get refused, it costs the connection

**2026-10-27, measured on the Jolt.js** (`FA:9C:55:A4:6A:0B`, 2v28, D-147's
board) from this host, over `bleak` on Windows, with the module's default
`maxWriteLength` of 128:

| Written to `2FAA0001` | Result |
|---|---|
| 128 bytes (`MTU - 3`, the MTU having negotiated to 131) | acknowledged, and the module counted it `objectid_mismatch`, so it reached JavaScript |
| 129 bytes | `BleakError: ... Unreachable`, **and the link is gone**: every later write in that session answered `Not connected` |
| 200 bytes | nothing to write to any more |

Reproduced immediately afterwards, identically. The device is unharmed: it goes
on advertising at -58 dBm with its packet id moving, `E.getErrorFlags()` empty,
and `rejects()` unmoved by the 129-byte attempt, which is the point below.

**So the item D-144 raised and D-145 answered by halves is now measured.** The
device cannot see an over-long write: Espruino's `maxLen` on the characteristic
makes the stack refuse it before any JavaScript runs, which is why `rejects()`
does not move. What D-145 did not know is that the receiver does not get a tidy
refusal either. Above `MTU - 3` the host stack queues a **long write** of its
own accord, the device refuses the first fragment, and WinRT answers
`Unreachable` and drops the connection. §4.4's "A receiver MUST NOT attempt a
queued (long) write" now has its reason recorded: on this platform a receiver
does not choose, it is enough to hand `write_gatt_char` one byte too many.

**What was done about it, and what was not.** The integration's `_check_mtu()`
has written a debug line since D-084 and refused nothing; its docstring claimed
the stack refuses such a write "rather than split into a long write", which is
the thing just disproved. It now logs a **warning** naming the payload size and
the MTU it does not fit, and still writes. It does not refuse, for D-084's
reason unchanged: `bleak` reports the 23-byte default on BlueZ until
`_acquire_mtu()` has run, nothing distinguishes a real 23 from an unread one,
and a refusal would fail writes the link would have carried. The stack's error
stays the honest one; the line makes it diagnosable, which is §7's argument
applied to the receiver instead of the device.

**That change came with two tests, the first this method has ever had**, and it
was held on `fix/a-write-that-cannot-fit-says-so` for a day because it is the
only pending change that touches `custom_components/`, which is what HACS
installs. By `CHANGELOG.md`'s own header that meant bumping the manifest and
opening a release section, since `test_changelog` requires a section for
whatever version the manifest states.

**2026-10-27, the owner: merged as it stands, and the header was the thing to
fix.** The manifest carries the version of the last tag cut and **a tag is what
moves it**; work lands under `[Unreleased]` whatever it touches. The old wording
read as if a merge could move the version, which would have made every change to
the integration cut a release on its way past, and cutting a release is the
owner's act and not a side effect. Three reasons it is the right reading: a HACS
user on releases sees nothing until the next tag either way; `[Unreleased]`
otherwise holds only module fixes, which travel through EspruinoDocs and not
through HACS, so 0.2.1 would have been a release about a log line; and the
decision to cut belongs to the person who cuts it. Merged in `c920948`.

**Still open, and now with a number against it:** the ceiling itself is not
discoverable. A receiver learns it by being refused, §4.4 says so, and the
refusal can cost a connection. A device could publish its own
`maxWriteLength` -- there is no BTHome object for it and no characteristic in
§4.1 that would carry it -- or the protocol could state a floor again, which
D-073 dropped because `bleak` cannot ask for an MTU on BlueZ. Neither is this
agent's to decide: it is a §4.4 question for the owner and Gordon.

## D-149 -- `default_name` is deprecated, and the obvious migration reinstates D-089

**2026-10-27, checked rather than assumed.** The open item said to replace
`DeviceInfo(default_name=...)` at `entity.py` and `button.py`. The facts:

- Home Assistant **does** deprecate `default_manufacturer`, `default_model` and
  `default_name` (core PR 179549, announced on the contributors' blog on
  2026-08-24). Core integrations already raise `RuntimeError`; **custom
  integrations keep them with a warning until 2027.9**.
- The advice in that post is "pass the plain `manufacturer`, `model` and `name`
  fields instead".
- **That advice reinstates D-089.** `name=` asserts a name on every update, and
  core `bthome` writes the same device: the card's title flickered between
  "Puck.js c1c3" and "Puck.js c1c3 C1C3" depending on load order, which is what
  @gfwilliams reported and what `default_name` was adopted to fix.
- The pinned test target, Home Assistant 2025.1.4, does not deprecate anything
  here: `device_registry.py:805` still implements `default_name` and the suite
  logs no warning. So nothing can be validated against the version that
  complains.

**Left alone, on purpose.** The migration that keeps D-089 fixed is to pass
`name` only when the registry holds no device for our connection yet, and the
lookup that answers that -- `DeviceRegistry.async_get_device()` -- is itself
deprecated in the same post, with a replacement that does not exist in 2025.1.4.
Writing this against a blog post and shipping it untested is how a fixed bug
comes back. The deadline is 2027.9; the right moment is a Home Assistant bump,
with the suite running against a version that warns.

## D-150 -- The current table and the figure are on the module page, and a test keeps the figure there

**2026-10-27**, executing D-142: the owner wanted the measured current on the
module's own documentation page and not only in a measurements file, because
*"ça aidera à convaincre les adopteurs"*. The page now has a section of its own
before the notes: the three measured coefficients, the days table on 154 mAh,
`docs/figures/puck-battery-life.png`, the three sentences the table supports,
and the `power_table` command line for substituting a floor of one's own. The
numbers were regenerated from `tools.power_table` rather than copied by hand, so
the page's rows are the tool's rows, byte for byte.

**What was dropped from the table on the way.** Seven advertising intervals
became five and six command rates became four: 500 ms and 3.2 s say nothing
that 1 s and 5 s do not, and the 3/min column sits between two that already
read the same. The table on the page is there to be read by somebody choosing an
interval, and `docs/measurements.md` §23 keeps the full one for somebody
checking the model.

**How a figure reaches an EspruinoDocs page.** Upstream keeps an illustrated
page's images in a folder named exactly as the page, which is what the tutorial
in this repository already does with its screenshot. `PAGE_IMAGES` in
`tools/build_espruino_module.py` copies them out of `docs/figures/`, where they
are generated from the same four coefficients as the table, so there is one PNG
in the tree and not two. The cost: the page under `espruino/espruinodocs/`
shows a broken image in a markdown previewer and the published copy under
`espruino/dist/espruinodocs/` does not.

**And a test, because nothing else would have noticed.** Every image link in a
published page has to resolve beside it in the pull-request folder. Checked by
removing the file: the test fails and names it. A figure added to a page and
forgotten in `PAGE_IMAGES` would otherwise reach a reviewer as a hole in the
page.

This closes the module-page half of D-142. The second EspruinoDocs pull request
still has to be opened, and that is the owner's: EspruinoDocs#767 is the module
and its page, and this is a change to a page already under review there.

## D-151 — `0x3B` is BTHome's uplink command, so this protocol excludes it

**2026-10-27, the owner**, asked what the missing §4.2 sentence about the
command object's framing should say: *"0x3B doit servir exclusivement à une
commande montante, on l'exclut de notre spec bthome-writable."* Decided rather
than drafted, and it closes the last open item of the two audits by removing the
thing they found missing instead of writing it down.

**The reason, in the specification's own words.** BTHome gives the command
object to a *device* announcing a command of its own, in its advertising, and
advises on bthome.io/format that such advertisements be encrypted so nobody can
spoof one. That direction is the uplink; this extension is the downlink. A
writable `0x3B` entry would make one object face both ways, and a receiver
writing `3B 00 00` and a device advertising the same three bytes would mean
opposite things by them.

**It also answers a question that had been open since 2026-10-01.** §4 of
`spec/for-gordon.md` put three ways out of `0x3B` having no no-op value:
forbid declaring it writable, give it a no-op outside the vocabulary, or let
§4.3 admit that some objects have none. The owner took the first, for a reason
the question had not reached: by the time it was answered, version 2's
one-entry write had already removed the harm the question described, and the
case against the object turned out to be direction rather than the missing
no-op. The section is marked answered and kept as the record.

### What this removes

**The framing rule, which is the point.** `2 + (length & 0x1F)`, with the upper
three bits reserved by BTHome, lived in `espruino/BTHomeWritable.js:171` and
`custom_components/bthome_writable/protocol.py:314` and in no document, which
is what the read-only audit and the clean-room implementer each found within a
day of the other (D-144, D-145) and what the clean-room reader named as the one
place it would have implemented wrong. It is BTHome's rule, it is published on
bthome.io/format, and it is no longer this specification's business.

Verified before deciding, because the owner's earlier instruction was to check
it rather than assume it: bthome.io/format says, verbatim, that "the high 3 bits
are reserved for future use (set to `0`), and the low 5 bits give the argument
length in bytes (0–31)", and its own examples agree with the arithmetic —
`3B0000` is `off` in three bytes, `3B010305` is "step up 5 steps" in four. The
upstream Espruino `BTHome` module does not implement `0x3B` at all, which is why
nobody had ever had cause to copy the rule into a document here.

**What changed, file by file.** `PROTOCOL.md` §2.1 lists `0x3B` beside `0x00`,
`0xFF`, `0xF0`–`0xF2` and `0x65`, with the direction argument; §4.2's "events
are writable" is button and dimmer only, and the sentence that introduced the
command object's exception now states the convention it was introducing, that
text and raw carry `1 + length` value bytes. `PLATFORMS.md` turns "`0x3B
command` is offered" into "is not offered", keeping what it cost as history.
The module drops `COMMAND_IDS`, the `command` codec, the `parseWrite` branch and
the `writableSpec` special case, adds `0x3B` to `FORBIDDEN`, and refuses a
declared `0x3B` at `setup()` with `forbidden_entry`: **124 bytes of published
source came back**, which leaves 173 under the budget. The integration adds
`COMMAND_OBJECT_ID` to `FORBIDDEN_ENTRIES`, so the entry is counted and never
offered, and `button.py` loses `STEPPED_COMMANDS` and the command branch of
`event_payload`.

**The fixture changed sides.** `writable-command` pinned the two write shapes a
command entry accepted; it is replaced by `command-entry-is-forbidden`, which
declares `[0x1E, 0x3B, 0x1E]` and is **invalid**, `violates: forbidden_entry`,
with `offered_entries: [1, 3]`. So the contract now pins the rule that matters:
a packet a device must never send is still read correctly, the excluded entry is
counted, and the light behind it keeps characteristic 3. The receiver suite was
reading only *valid* fixtures' declarations, which meant the existing
`forbidden-entry` fixture asserted nothing; it now reads that family too, and
both of them are checked.

### What this deliberately does **not** remove

**A receiver still has to walk past a command object.** `_value_length()` keeps
`2 + (payload[offset + 1] & 0x1F)`, and `tools/tests/test_library_floor.py`
still requires `bthome-ble` to know `0x3B`: a device may advertise a command of
its own — that is the whole point of the exclusion — and a receiver that could
not measure one would lose the declaration behind it. The exclusion is about
offering an entry, not about parsing a packet.

**Which leaves one question for the owner.** Nothing in `PROTOCOL.md` says that
a receiver walks the service data to find the declaration, so nothing says it
needs every object's length, `0x3B` included. The rule we just took out of §4.2
is not needed there any more; a sentence in §6 pointing at BTHome's format for
the walk might be. It is one sentence, it is his, and it is now the only thing
the audits' fourth item leaves open.

## D-152 -- The walk is in the specification, the measuring stays with BTHome

**2026-10-27, the owner**, asked what the sentence D-151 left open should say:
*"laisse à l'intégration bthome ce qu'elle est censée faire et complète
PROTOCOL.md pour ce que notre module doit faire."* Which is the division the
whole extension rests on, applied to the one place that had never stated it.

**What was missing, exactly.** §2.2 makes the declaration the last object of the
service data, and that rule only means something if the objects in front of it
can be walked. Nothing said a receiver walks them. So nothing said it has to be
able to measure each one, and the arithmetic that measures the variable-length
ones lived in two files of code and in no document -- which is what the
read-only audit and the clean-room implementer each found within a day of the
other (D-144, D-145), and what the clean-room reader named as the one place it
would have implemented wrong. Draft.10 then removed that arithmetic along with
the command object. The hole it left was not the rule, it was the reason: why a
receiver needs any such rule, and whose rule it is.

**The answer, in two halves.** §6 gains a *Finding the declaration* bullet: a
receiver walks the objects in front of the declaration rather than scanning for
`0xFF`, because a value byte can be `0xFF` too and a battery at 255 is not a
declaration; the widths, the length-prefixed formats and the variable length of
the command object are BTHome's to define and are published on bthome.io/format;
and a receiver **MUST take them from a BTHome parser rather than keep a table of
its own**, which would drift the first time BTHome assigns an object ID. What
this protocol adds is only the consequence: the parser MUST be able to measure
**every** object the device may advertise, `0x3B` included, because the first
object it cannot measure ends the walk and the declaration behind it is lost --
the device is discovered as an ordinary BTHome sensor and offers nothing, with
nothing logged anywhere to say why. A receiver SHOULD therefore state the parser
version it needs rather than accept any, which is what `manifest.json`'s floor
has been doing since D-083 without a section to point at.

§7 gains the device's half: every object in front of the declaration MUST be a
BTHome object in BTHome's own framing. A device that invents one makes its own
declaration unreachable, and no receiver can tell it so.

**What this deliberately does not do.** It does not restate `2 + (length &
0x1F)`, or any other width. That is the point: the rule two audits found missing
from this document does not belong in it. It is on bthome.io/format, it reaches
the reference receiver through `bthome_ble.const.MEAS_TYPES`, and what this
specification owes a reader is the sentence that sends them there.

**Where it landed.** `PROTOCOL.md` §6 and §7 (`2.0-draft.11`), with the entry in
`spec/CHANGELOG.md`; the version bumped in the six files that state it and the
fixtures and vectors regenerated. The code that implements the walk now cites
the section: `protocol.py`'s `split_objects` says why its widths come from
`_object_table()`, and `tools/tests/test_library_floor.py` says that its floor
is §6's requirement rather than a local precaution. No behaviour changed, so
`CHANGELOG.md` gains nothing: the integration and the module already did this.

**This closes the fourth and last item of the two audits of 2026-10-27.**

## D-153 -- #767 is merged, the firmware bug has an issue of its own, and the second pull request is ready

**2026-10-27**, a reading of `tools.watch_github` taken before preparing the
second EspruinoDocs pull request, which moved three things at once and one of
them was ours.

**EspruinoDocs#767 merged on 2026-10-26**, one maintainer comment. So
`espruino:master` carries the module and its page as of D-124's fold and
D-123's three fixes, nothing of ours is pending there, and the second pull
request goes onto master rather than onto a branch waiting for review. D-140's
record of it as open was true when written and stays as it is.

**espruino/Espruino#2772, opened by @gfwilliams on 2026-10-27**: *"nRF52840:
`ERR 0x10 (INVALID ADDR)` in NRF.setAdvertising"*, linking espruino#8024 and
carrying the two-call repro from D-147 verbatim, a `phy:"coded"` call followed
by an ordinary connectable one. He says in the thread that he reproduced it on a
Jolt.js on 2v29 running the documentation example and that he is *"not sure why,
or where it's coming from"*. @fanoush then put the cause and a candidate patch
in the issue: the connectable non-scannable path builds a *directed*
advertisement, which needs a peer address, and `targets/nrf5x/bluetooth.c`
around line 2867 already handles the opposite case, so the fix is to mirror it
and clear `BLE_IS_NOT_SCANNABLE` with a warning.

**That is the chain closing.** This bench found the latch on 2026-10-26
(D-143), reproduced it on the only board here that has the coded phy
(D-147), and the report has become an upstream issue with a diagnosis and a
patch proposal by somebody else, which is what a good bug report is for.
Nothing is asked of this project in either thread. `#2772` is on the watchlist
now, because the day it closes is the day `scannable:true` in `advOptions()`
stops being a workaround.

**espruino#8024 moved 36 comments**, and the parts that matter here: @MaBecker
asked which board to test with and was answered; @enaon reports sub-500 ms
responses after moving his solar lights to 300 ms advertising and calls the
automations usable; the owner has corrected the 45 uA figure after all
(D-142's *"message inutile"* applied to a separate correction, not to this one);
and @gfwilliams has asked for the advertising discussion to continue in #2772,
which the owner proposed to the two others in the thread.

### The second pull request, prepared and handed over

The folder `espruino/dist/espruinodocs/bthome-writable/` is the pull request:
`BTHomeWritable.js` (24 827 bytes, 173 under budget), `BTHomeWritable.md`, and
`BTHomeWritable/puck-battery-life.png`. Diffed against master rather than
assumed: **+24/-37 in the module and +70/-7 on the page**, and nothing upstream
has touched either file since #767, so there is nothing of Gordon's to preserve.

The module carries six changes: `scannable:true` named in `advOptions()`, the
double refusal reported instead of thrown raw (both `c718aed`), `rejects()`
(`7a53479`), the `setAdvertisingInterval` guard that compared the fast interval
(`d40e620`), `0x3B` forbidden (`1302e38`), and one comment shortened to pay for
them. The page carries the coin-cell section with its table and figure, the
exclusion of `0x3B`, the real advertising budget beside the arithmetic one, the
hexadecimal characteristic numbering, four new table rows and the corrected
185 uA rebuild figure.

**The figure's size was checked rather than assumed**, since the whole point of
the published module's byte budget is that a conspicuously unprecedented file is
what a reviewer refuses. `modules/` upstream holds three PNGs, none above
10 kB, which reads badly for a 200 kB plot; the repository as a whole holds 596
images with a median of 78 kB and 131 of them above 190 kB, and `tutorials/`
alone has 150 PNGs with a median of 63 kB and a 954 kB maximum. So the figure is
ordinary for the repository it is joining, and it stays as rendered.

`AESCCM.md`'s 18 lines stay out, as in #767: a different subject, its own pull
request, still owed.

The commands, the file-by-file reasoning and a 147-word body draft are in the
scratchpad at `espruinodocs-pr2.md`. **Opening it is the owner's** (D-091): the
account is his, and the sentences a maintainer reads should be too.

## D-154 -- The firmware patch exists, it is somebody else's, and it agrees with our one line

**2026-10-27 evening**, espruino/Espruino#2772 moved three times in six hours
and the bug this bench reported now has a patch written by @fanoush.

**20:19 UTC, in espruino#8024**, he answered @enaon's claim that
`NRF.sleep()` is needed to recover. Built upstream `2v29.494` for a nice!nano
with no patch, console over USB: `setAdvertising({},{phy:"coded"})` warns,
`reset()` prints `ERR 0x10 (INVALID ADDR) (:2806)` and advertising is dead,
*"I could not see it from my phone"* -- and then the next
`setAdvertising({},{phy:"coded"})` brings it back, a second call with
`{phy:"1mbps",scannable:"true"}` returns it to 1 Mbps and the Web IDE can
connect. *"no NRF.sleep()/wake() needed. Now let's make the fix."*

**That is our workaround, confirmed from outside.** Naming the options again is
the whole recovery, which is exactly what `advOptions()` does with
`scannable:true` since `c718aed`: a latched device recovers on the module's next
advertising call without anyone sleeping the radio. @enaon's `NRF.sleep()` was a
coincidence of ordering, and the detour it sent the thread on is closed.

**20:50 UTC, the patch**, in `jsble_advertising_start`: before the legacy
ternary, warn *"Connectable legacy advertisements can only be used with
scannable:true. Enabling scan response."*, clear `BLE_IS_NOT_SCANNABLE`, and
collapse the ternary so a connectable legacy advertisement is always
`CONNECTABLE_SCANNABLE_UNDIRECTED`. It mirrors the warning that already existed
for the opposite case, which is what he proposed at 13:54.

**Checked here before forming an opinion, because the patch deletes a branch.**
`BLE_GAP_ADV_TYPE_CONNECTABLE_NONSCANNABLE_DIRECTED` leaves the firmware with
it, and nothing reachable goes with it: `adv_params.p_peer_addr = NULL` is
unconditional twenty lines below, and no code in `bluetooth.c` ever sets a peer
address for advertising, so that branch could not have worked for any caller.
The extended path keeps `EXTENDED_CONNECTABLE_NONSCANNABLE_UNDIRECTED`, legal in
BLE 5, so the asymmetry the two warnings now describe is a real one rather than
a convention. @fanoush had also answered the power question at 15:31: a
connectable device listens after every advertisement anyway, so non-scannable
saves no listening, only the wasted scan request and empty response.

**@gfwilliams, 14:07 UTC**: *"I'm a bit busy the next week or so but I'll try
and get a fix in for this when I return."* So the firmware fix lands in about a
week, and `scannable:true` in `advOptions()` stays necessary for every build in
the field meanwhile, then becomes redundant rather than wrong. It stays.

**What this changes in the second pull request**: one half-sentence. The body
draft said the error *"is espruino/Espruino#2772"* and now adds that @fanoush
has a patch there, so a maintainer who has just read his own issue is not being
told about an open bug. 149 words, still the owner's to post.

A one-line comment for #2772 is drafted in the scratchpad
(`issue2772-comment.md`) and is **optional**: it says only what this bench can
add, which is the `p_peer_addr` check and that the patch and the module's
workaround agree. Nothing in either thread asks this project for anything.

## D-155 -- The second pull request is open as #768

2026-10-28 08:14 UTC, [EspruinoDocs#768](https://github.com/espruino/EspruinoDocs/pull/768),
opened by @yerpj onto `espruino:master`, title *"BTHomeWritable: name scannable,
count refusals, and price a coin cell"*. Three files, as prepared in D-153:
`modules/BTHomeWritable.js` +39/-42, `modules/BTHomeWritable.md` +74/-6,
`modules/BTHomeWritable/puck-battery-life.png` added. Fork commit `91c8593`.

**The three checks that gated the opening were re-run that morning, not taken
from the day before.**

1. `python -m tools.build_espruino_module` rebuilt the three files: 24 827 bytes
   of module (173 under the 25 000 budget), 16 764 of page, 199 939 of figure.
2. Diffed again against `raw.githubusercontent.com/espruino/EspruinoDocs/master`:
   upstream's last commit to either file is 2026-10-24, which is #767's own, so
   nothing of Gordon's was overwritten.
3. espruino/Espruino#2772 was still **open**, five comments, nothing after
   @fanoush's patch of 2026-10-27 20:50 UTC. That matters because the body
   presents `scannable:true` as the workaround for an open bug (D-154); the day
   the patch lands, the sentence becomes history rather than a warning.

**The fork had no clone on this machine.** #767 was opened from elsewhere, and
`C:\Users\JP\Documents\perso\` held no `EspruinoDocs`, so the first step was a
clone with `upstream` added as a second remote and the branch taken from
`upstream/master` rather than from the fork's own `master`, which still sat at
the #767 branch of 2026-10-24. Any third pull request starts the same way, from
`upstream/master`, since this fork is not kept in step.

**And the red CI is over.** Runs 197 (`3a9f84a`), 198 (`139f758`) and 199
(`d7f8189`, `main`) all succeeded, so the `global.poison` / `global.fiveOptions`
fix of `02b8977` closed the five failures that began at `e2c19d0`.

#768 joins the watchlist. The comment for #2772 stays optional and stays the
owner's.

**Merged 2026-10-29 13:38 UTC by @gfwilliams**, 113 additions and 48 deletions,
one commit, no change asked for first. His one comment, at 13:02, is a request
for a follow-up rather than an objection, and D-160 holds it.

## D-156 -- The AESCCM page fix is open as #769, and the module is not going away

2026-10-28 08:40 UTC, [EspruinoDocs#769](https://github.com/espruino/EspruinoDocs/pull/769),
opened by @yerpj, title *"AESCCM: what a sealed frame actually costs"*. One
file, `modules/AESCCM.md` +11/-7, and `modules/AESCCM.js` is byte-identical to
upstream, so no code is in it. It carries what `987d720` and `f4011fe` measured
on a Puck.js 2v27 on 2026-10-12, after @gfwilliams asked on #763 which parts are
expensive: a short packet seals in about 50 ms and a 30-byte one in about 90,
where the page had published 75 ms taken from a frame of another size, and the
cipher is under a tenth of that (`AES.encrypt` of 32 bytes, 2.1 ms in ECB and
2.4 in CBC, one call of each for a short frame). The paragraph is also split in
three, since it carried the frame cost, the reason for the 32-byte pieces and
the native path in one block. This was the pull request owed since #767.

**The owner asked first whether the module could be dropped instead**, on the
grounds that adapting the Espruino builds would make it disappear and that
EspruinoDocs should not be polluted with something temporary. It cannot, and the
answer is worth keeping because the question will come back:

1. `BTHomeWritable.js` has `require("AESCCM")` in `encrypt` and `decrypt`, so a
   device with a `bindkey` does not work without it. The page says so twice.
2. The module is not a substitute for the firmware, it is the adapter between
   two firmwares: `AES.ccmEncrypt` / `AES.ccmDecrypt` where the build has
   `AES_CCM`, CCM over `AES.encrypt` where it has only `AES`, and
   `usingNative()` to say which. Puck.js builds `AES` alone; Bangle.js 2 built
   `AES_CCM` alone from 2024 to October 2026, with no `AES.encrypt` at all.
   Erasing that asymmetry is the module's whole job.
3. Even when every build carries `AES_CCM`, what remains is the shape of the
   API: nonce and MIC lengths, `null` rather than a throw on a MIC that does not
   authenticate, and the choice of path made without configuration. It becomes
   thin, not useless. Nothing in espruino#8013 or #8024 announces such a
   uniformisation anyway.

And the module was already upstream, merged as #761 and live at
espruino.com/AESCCM, so the pollution at stake was never a new module: it was a
published measurement wrong by half, which is what #769 removes.

**Merged 2026-10-29 12:51 UTC by @gfwilliams**, one word of review: *"Thanks!"*

## D-157 -- The saturation arm has its four devices, and a deduplicated stream nearly sent the campaign the wrong way

2026-10-28. The campaign of D-133 and D-134 has never been run because three
devices and one three-slot proxy cannot fill a host. The bench now has what it
needs, and the preparation produced one measurement worth more than the setup
itself.

**The bench as it stands.** One island holds the Raspberry Pi's own adapter, one
ESP32 proxy (`A4:F0:0F:1F:10:22`, three connection slots) and four devices
within about 30 cm: `lamp` (`cb25`), `lamp2` (`b6ba`), `lamp3` (`5489`), all
three nice!nanos sealed with `revision-lamp.js`'s own bindkey, and the
**Jolt.js** (`6a0b`), which advertises in clear and offers one writable `light`
entry. `revision-lamp.js` was pushed into the RAM of `lamp2` and `lamp3`, each
reporting `writable entries: [30, 9]` and 12 service-data bytes of a 12-byte
budget. The Puck is alone in a second room with no receiver near it until a
second proxy exists; the bench's other proxy is not usable and the owner is
sourcing another ESP32. `b216` has left the bench, answering neither over USB
nor over the air.

**All four were added through the integration's own flow**, which asked for an
address picked from a list and, for the sealed three, a bindkey. Nothing was
typed that rule 4 forbids. Entities exist and were exercised once each:
`b6ba` 8.1 s then 4.8 s, `5489` 15.0 s then 2.9 s, `jolt` 3.3 s then 20.6 s,
and every switch was left off.

**The slot arithmetic that makes the campaign possible.** The Pi offers 5 slots
with one already held by `F6:B2:06:B8:90:9C`, a device belonging to nothing in
this project; the proxy offers 3. Disable the Pi's own entry, as every campaign
here does, and four devices face three slots, which is D-133's wall for the
first time on hardware.

**A command through the proxy costs more than through the Pi, which is the
opposite of what was assumed.** Three commands with the Pi's adapter disabled,
so the proxy was the only path: all three succeeded, in **12.1, 12.9 and
18.5 s**. The same command through the Pi an hour earlier: **2.5 and 6.5 s**.
D-054 credited the proxy with *faster* first commands because it reuses a recent
link, and that remains true of a warm link; a cold one pays the proxy's own
connect procedure. It also means the figures of §16 and §20, all taken with the
proxy disabled, are the Pi's numbers and do not compare with a proxy run. The
campaign must say which receiver served each arm.

**And the finding that nearly sent two diagnoses the wrong way.** Home
Assistant's advertisement stream, and the per-scanner RSSI in its Bluetooth
diagnostics, **drop an advertisement whose bytes have not changed**. Measured:
in 45 s, Home Assistant processed **38** advertisements from the Jolt, whose
packet id moves on every publish, and **exactly one** from each of `lamp`,
`lamp2`, `lamp3` and the Puck. So for a device that re-advertises identical
bytes -- which is what this module deliberately does while nothing moves
(D-106, D-109) -- the RSSI a scanner shows is one stale sample, and comparing
scanners on it is meaningless. Two conclusions were drawn from exactly that
before the mistake was caught.

**The instrument that does not lie** is the proxy's own log, with
`logger: level: VERBOSE` and `esp32_ble_tracker: VERBOSE` in its ESPHome
configuration: it prints `Queuing raw packet from <address>, length N. RSSI:
-NN dB` for every packet the radio actually received, with no deduplication
anywhere. On the island's proxy that is 1080 packets from 21 addresses in 80 s,
with `lamp` at -68 dB, `lamp2` at -61, `lamp3` at -67 and the Jolt at -62. Any
future question about what a proxy hears is answered there and not in the
diagnostics. The ESPHome configuration of the bench proxies is the owner's and
stays out of this repository (it carries a Wi-Fi password), so the two lines
above are the record of how to turn the instrument on.

**Still to settle before the run**: the host cap must be set above three through
the options form of D-132, or the integration throttles before the host does;
`connection_slots` on the proxy, between 1 and 9 with 3 by default, moves the
wall where it is wanted; and the third arm, the one asking whether D-133's
host-wide hold-off makes a device wait although its own scanner has free slots,
needs the second room to have a receiver.

## D-158 -- The campaign ran, and an ESPHome proxy refuses by disconnecting

**Status:** measured 2026-10-28, `docs/measurements.md` §24, runs in
`docs/data/slot-storm-arm-*.json`, tool in `tools/slot_storm.py`. One decision
is the owner's and is named at the end.

D-133 and D-134 shipped with their own admission: the exhaustion had never been
provoked, because three devices and a three-slot proxy cannot fill a host. With
`lamp`, `lamp2`, `lamp3` and the Jolt.js in one island, and one command per
device issued from a single `gather`, it has now been provoked three ways.

**1. The pool is every scanner.** Four devices against a three-slot proxy never
meet a wall while another proxy is up: Home Assistant fills the near proxy with
three and routes the fourth through the far one, which hears it at -87 dB and
charges 9.4 s of connecting for the privilege. Any future slot experiment has
to silence every other scanner, which `tools/slot_storm.py --without` does.

**2. A full pool is a wait, and `queued_ms` does not see it.** One three-slot
proxy, four devices, cap 6: all four succeed, `queued_ms` stays between 7 and
13 ms, and the cost sits in `connect_ms` at 2.5, 11.9, 15.1 and 16.4 s. D-133's
premise is confirmed -- a host out of slots is a wait -- but its instrument
reports only the wait *our own gate* imposes. A wait imposed by the host's slot
manager is still indistinguishable from a slow radio, which is the confusion
D-133 removed for our cap.

**3. A proxy with no free connection refuses by disconnecting, so D-133's
refusal path never opens.** One slot, four devices: two commands succeed and two
fail with `Failed to connect after 5 attempt(s): Disconnected`. **No
`BleakOutOfConnectionSlotsError` occurred in any run of the campaign.** That
error is what `bleak_retry_connector` raises after nine transient attempts and
what `_connect()` watches for; a disconnect is counted as a connect error under
`max_attempts` instead. So on a bench whose receivers are ESPHome proxies:
`SLOT_COOLDOWN`'s host-wide hold-off never fires, no device ever says so on
behalf of the others, and the error the user reads names no slot and offers no
remedy. The three changes of D-133 are correct for an adapter that reports
exhaustion the way BlueZ does, and inert for a proxy.

**4. Our own cap behaves exactly as claimed.** Cap 1, four simultaneous
commands: `queued_ms` of 12 ms, 16.1 s, 33.6 s and 38.1 s, each equal to the
previous command's completion, arrival order preserved, and never more than one
slot held. D-134's first in first out and D-133's moved boundary, measured with
four devices where §20 had two.

**5. The third arm cannot be answered here.** Whether the host-wide hold-off
makes a device wait although its own scanner has slots needs the hold-off to
fire, and it never does. It stays a property of `ha/tests/test_connection_cap.py`
until this bench has a receiver that reports exhaustion as such.

**Two by-products.** `F6:B2:06:B8:90:9C`, which has held one of the Pi's five
slots through every reading of this bench, is a `led_ble` device of this Home
Assistant and nothing to do with this project: the Pi offers four slots, not
five. And under the storm the sealed devices logged *"an advertisement did not
authenticate"* and *"entry 1: a read did not authenticate"*, and the Puck's
entry had to be reloaded before it came back: the counter state of §5.6 under
contention is worth its own session.

**~~[DECISION, owner]~~ Settled 2026-11-05: option c.** Finding 3 is a
behaviour question, not a bug to patch on my own initiative (rule 1). Three
options, with a recommendation:

* **a.** Leave it. The hold-off is for hosts that report exhaustion, and a proxy
  storm is already reported as an undelivered command.
* **b.** Treat a repeated `Disconnected` at connect time, on a device the host
  has just connected to successfully, as slot pressure: same hold-off, same
  message naming the slot. It is a heuristic, and it would misfire on a device
  that genuinely drops links.
* **c.** Say it in the message only: when several connections are in flight,
  add *"the host may be out of connection slots"* to `WriteFailed` without
  changing any timing. **Recommended**: it costs nothing, it is true, and it
  sends the user to the right place, which is what D-133's third change was for.

**Implemented as chosen**, on `feat/a-refused-connection-may-name-the-host`. A
`BleakError` from `_connect()` in the command path is re-raised as
`WriteFailed`, keeping the original words and adding what this integration knows
and the user does not: how many other connections of ours were open or queued at
that moment, that a proxy with no slot left refuses by disconnecting rather than
by saying so, and that a device which drops its links looks the same from here.
Nothing else changes: no hold-off, no retry, no interval, and
`BleakOutOfConnectionSlotsError` keeps its own clause above. The behaviour is
named `NAME_THE_HOST_WHEN_A_CONNECTION_IS_REFUSED` in `const.py`, and a quiet
host is the second test: one command, nothing else in flight, and the error
reaches the caller untouched, since the slots would explain nothing. Two tests
in `ha/tests/test_connection_cap.py`, suite at 239.

## D-159 -- A scan response of the sketch's own makes setup() throw, and it is a second ERR 0x10

**Status:** reproduced 2026-10-29 on two firmware lines, the page note is
written, the pull request is the owner's to open (D-091).

espruino/Espruino#2772 picked up a second fault on 2026-10-28. @enaon reported
`ERR 0x10 (INVALID ADDR)` from a sketch that has nothing to do with the coded
phy, and @fanoush diagnosed it at 16:25 UTC as a leftover
`NRF.setScanResponse([])`: its bytes stay visible as `BLE_RESP` in
`global['\xff']` and keep `NRF.setServices()` from putting its own data there.
This module calls `NRF.setServices()` exactly once, in `setup()`
(`espruino/BTHomeWritable.js:1049`), so the same error code arrives from our
side at the same place the advertising latch of D-143 does, and the
`scannable:true` that D-147 ships does nothing for it. One error, two causes,
two remedies.

**Reproduced here, RAM only, on both firmware lines of this bench** -- the
Jolt.js `JOLTJS 2v28` on `COM18` and the nice!nano `NICENANO 2v29.396` on
`COM9`:

* a reset board with nothing stored takes the `jolt-scannable` bundle and
  reports `ready fa:9c:55:a4:6a:0b [ 30 ]`, so the baseline holds;
* with a scan response stored, the same upload prints that same `ready` line
  and then `Uncaught Error: ERR 0x10 (INVALID ADDR)`. The minimal form is two
  calls: `NRF.setScanResponse([])`, then `NRF.setServices()` on the module's own
  service and characteristic;
* **it is not the empty array.** A valid `[3,9,65,66]`, a complete local name,
  throws exactly the same thing. The diagnosis in the thread blamed the empty
  array; any stored scan response does it. `NRF.setScanResponse([2,1,6])` is
  refused earlier and differently, with `ERR 0xa (INVALID_FLAGS)`, because
  flags do not belong in a scan response;
* **the order is the whole of it.** `setServices` and then `setScanResponse`
  both succeed; `setServices` called a second time afterwards throws;
* **`NRF.updateServices()` is unaffected**, and that is what the module uses
  for every value it publishes once `setup()` is past, so a device that got
  through `setup()` is in no danger;
* `NRF.setScanResponse()` with no argument clears the store, after which
  `setServices` works again.

**What was done.** One note at the end of the page's `Notes`: set your scan
response after `setup()`, or clear it before. Branch
`bthomewritable-a-scan-response-breaks-setup` in
`C:\Users\JP\Documents\perso\EspruinoDocs`, one file, +11 and nothing removed,
based on `upstream/master` rather than on #768's branch so that it merges
whatever happens to #768. The owner opens the pull request, and it joins
`tools/watch_github.py` when it has a number.

**Still owed to the thread, and the owner's to post:** the refinement above --
that it is any stored scan response and not only the empty one, that only
`setServices` is affected while `updateServices` is not, and that the order of
the two calls is what decides. The module needs no change for any of it.

**And the thread moved on 2026-10-29 afternoon, in a way that narrows the note
written above.** @fanoush opened
[espruino/Espruino#2773](https://github.com/espruino/Espruino/issues/2773) at
09:07 UTC, *"NRF.setScanResponse breaks next start of advertising"*, tested on
a 52840 with S140. @enaon then could not reproduce the advertising-restart half
of it: on `2v29.107` and `2v29.494` a stored `NRF.setScanResponse([])` survives
a connect and a disconnect, and only `NRF.setScanResponse(Uint8Array([0]))`
breaks that path, with `ERR 0x3200` at `:2806`. What he does reproduce is ours:
with `[]` stored, **`setServices` throws**. So the fault splits in two, and only
one half is firmware-wide:

* **any stored scan response breaks the next `setServices()`** -- seen here on
  2v28 and 2v29.396, seen by @enaon on 2v29.107 and 2v29.494;
* **a stored scan response breaking the next advertising start** depends on the
  board and the data: @fanoush sees it on 52840/S140, @enaon only with invalid
  bytes.

That second half is what the page note has to be careful about, because this
module restarts advertising on every interval change and after every
disconnect, so *"set your scan response after `setup()`"* is sound advice for
the `setServices` fault and no protection at all on a board where the restart
fault is real. The note is to be reworded before the pull request is opened:
either no custom scan response while the module advertises, or @fanoush's two
calls, `NRF.setScanResponse([]); NRF.setScanResponse();`.

**One upstream conclusion is in the process of being drawn from the wrong
premise, and that is what the refinement is for.** At 14:41 @gfwilliams sorted
the three call forms: `[]` *"appears to work"* and is the way to clear,
`Uint8Array([0])` is invalid data so failing late is acceptable, and
`setScanResponse()` should restore the default. That triage reads the fault as
a length-and-validity problem. Our `[3,9,65,66]` says it is not: a complete
local name, valid, breaks `setServices` exactly like the empty array does.
#2773 joins `tools/watch_github.py`.

**Posted 2026-11-02 10:17 UTC** on #2773 by the owner, verbatim as drafted:
the valid `[3,9,65,66]`, the `ERR 0xa` of `[2,1,6]`, the order, the immunity of
`updateServices()` and the clearing call. The page note is still unpushed and
still to be reworded.

**Settled on the bench 2026-11-02, and the note now says what the throw costs**
(`docs/measurements.md` §25). The call that throws in this module's path is
`NRF.setServices()` at `espruino/BTHomeWritable.js:1049`, the one place in
`setup()` that sits before the `try { refreshAdvertising(); } finally {
schedule(); ... }`. `E.dumpTimers()` after the throw reports **`No Timers
found.`**, which is the proof: `schedule()` lives in that `finally` and would
have armed had the exception come from `refreshAdvertising()`. So the device is
left with no GATT service, nothing of ours on air, no sensor schedule and no
connection handlers, and @fanoush's *"mostly harmless"* holds for a sketch that
only advertises, not for one that configures a service there.

**The `ready` line of 2026-10-29 was the console, not the module.** The
uploader sends a sketch statement by statement and an uncaught error in one
does not stop the next, so `bw.setup({...})` throws and the `console.log` below
it still prints. A sketch that died looks like one that started, which is worth
a sentence on the page by itself.

**And the second half of #2773 reproduced here, with valid bytes.** With a scan
response stored, `NRF.setAdvertising()` succeeds on the Jolt.js 2v28 and throws
`ERR 0x9 (INVALID_LENGTH)` at `:2806` on the nice!nano 2v29.396, with
`showName:false` so no name could overflow the packet. @enaon saw that line for
`Uint8Array([0])` on 2v29.494; it is not only invalid bytes. This is why the
note no longer advises *"set it after `setup()`"* on its own: this module
restarts advertising on every rate change and after every disconnect.

**Amended again 2026-11-02 after a second run** (`docs/measurements.md` §26),
which answers a question the first one raised: @fanoush found that
`_jswrap_ble_getScanResponse()` reads the stored scan response with
`jsvGetString()`, which renders a JS array as *text*, so the bytes that reach
the softdevice are the decimal digits of the ones that were asked for. Three
results, with a payload built so that both the real bytes and their rendering
are legal advertising data:

- **the corruption cannot be silent on legacy advertising.** The first byte of
  a rendering is the first character of a decimal number, so 45 to 57, so the
  structure it claims needs at least 46 bytes where a scan response allows 31.
  The rendering is therefore always refused, and the board then advertises
  **nothing at all** -- measured, twelve seconds of silence from an observing
  board, and recovery only after the store was cleared.
- **a `Uint8Array` is rendered the same way**, because
  `jsvHasCharacterData()` is false for an ArrayBuffer. On a master build no
  container keeps a custom scan response across a restart.
- **the release line is the one that fails silently.** On 2v28 a restart raises
  no error and the board advertises its *default* scan response, 75 packets out
  of 75 observed, while the store still holds the custom bytes.

**What it costs this project**: the page note's *"setting one after `setup()`
is enough on 2v28"* was wrong, and is replaced by *there is no safe window on
either line*. Nothing in `espruino/BTHomeWritable.js` changes: the module never
calls `NRF.setScanResponse()`, so a device only reaches this if its own sketch
stores one. Making `setup()` clear the store itself was considered and
rejected, since it would discard an advertisement the sketch may own on
purpose, against rule 3 (wrap, don't fork). A clearer exception from the module
when `global['\xff'].BLE_RESP` is set was opened as a `[DECISION, owner]`
and closed by the owner on 2026-11-05 with a no, at the end of this entry.

**Closed upstream 2026-11-05.** @gfwilliams merged `3cbd6b93`, *"Fix
NRF.setScanResponse causing problems at next start of advertising (fix
#2773)"*, crediting @fanoush for the patch, and closed the issue as completed.
Both halves of this entry are in that one commit: the surplus
`jswrap_ble_setScanResponse()` call in `jswrap_ble_reconfigure_softdevice()` is
now under `#ifndef NRF5X`, with the comment *"for NRF5X already done as part of
jswrap_ble_setAdvertising(v, o) above"*, so a stored response is reapplied when
advertising starts rather than before the services are set; and
`_jswrap_ble_getScanResponse()` reads it with `jsvIterateCallbackToBytes()`
instead of `jsvGetString()`, so the bytes handed to the softdevice are the bytes
that were stored, for a plain array and for a `Uint8Array` alike.

**The type guard was left out, and the reading posted from here was the one that
held.** fanoush's patch carried `if (v && !(jsvIsArray(v) ||
jsvIsArrayBuffer(v)))`; Gordon dropped it: *"I don't really see how we can even
get in that state so I don't believe the check is needed and have left it out -
jswrap_ble_setScanResponse will only set BLE_NAME_SCAN_RESPONSE_DATA if it's got
an array or arraybuffer."* That is what the owner posted on 2026-11-04 at 21:03,
after his `atob("AQID")` case was checked against `jswrap_atob` here and found
unreachable. fanoush's remaining objection, a sketch writing into `E.internal`
by hand, Gordon answered on principle: *"if they start fiddling with that then I
think it's fair that they would get an exception from jsvIterateCallbackToBytes.
There would be no crash or other problem - so it's probably better than silently
failing"*.

**What it leaves us.** The module page is rewritten: the throw and the lost scan
response are now stated as the behaviour of 2v28 and of 2v29 builds older than
2026-11-05, with a closing paragraph on the fix. The `[DECISION, owner]` above
narrows rather than closes -- on a fixed build there is nothing for the module to
detect, so a clearer exception would serve only the boards already in the field
-- and **the owner closed it on 2026-11-05: no**. The module gets no new check.
It would read `global['\xff']` on every `setup()` to warn about a firmware that
has been fixed, serving only the boards already in the field, and the sketch
that stored the scan response is the one place that already knows it did.

## D-160 -- #768 and #769 are merged, and Gordon asks for the radio back

**Status:** both merged 2026-10-29. One follow-up is owed and agreed in
principle: a `setAdvertising` interception point. The reply is the owner's to
post (D-091).

[EspruinoDocs#769](https://github.com/espruino/EspruinoDocs/pull/769) went in at
12:51 UTC with *"Thanks!"*, and
[#768](https://github.com/espruino/EspruinoDocs/pull/768) at 13:38 UTC, 113
additions and 48 deletions, nothing asked for first. The project's page and
module upstream are now what D-153 prepared, and the AESCCM measurement of
D-156 is corrected in place. Three pull requests of the four prepared so far
are merged; the fourth, D-159's, is not yet pushed.

**What @gfwilliams wrote at 13:02, before merging, is a request and not a
condition.** Three things, in his order:

1. perhaps do not specify options that are the defaults anyway, *"like
   scannable/discoverable/connectable"*;
2. it is a shame that the module took control of `setAdvertising`, which the
   `BTHome` module left to the caller: he wants to change the name the device
   advertises, and he cannot advertise more than one packet, which would make
   this hard to use on a Bangle.js;
3. rather than a pass-through for each option that will ever be added, a
   `setAdvertising` option, so the module does
   `(st.setAdvertising||NRF.setAdvertising)(...)` and a caller can intercept.

**Point 3 is the right shape and should be accepted.** `setAdvertising` is a
`"staticmethod"` in `jswrap_bluetooth.c`, so his idiom loses no `this`; the
array form of `NRF.setAdvertising` already rotates several packets, so the hook
is also what makes a Bangle.js possible, since today the module is the one
handing the radio a single object. Three things the implementation owes, and
they are the reason this is a decision and not a patch:

* the `0xFCD2` bytes pass through unchanged -- the packet id and the advertising
  counter live in them, and a caller that rebuilds the payload breaks D-029 and
  the replay window;
* exceptions pass through -- `publish()`
  (`espruino/BTHomeWritable.js:645-682`) uses the throw from an oversized
  packet to fall back to an 11-byte nameless one (D-022, D-029, D-046, D-088),
  so an interceptor that swallows errors silently disables the fallback;
* the interceptor is therefore called **twice** on that path, the second time
  with `showName:false`.

**Point 1 is half right, and the half matters.** Verified in both lines, master
(`jswrap_bluetooth.c`) and `RELEASE_2V29`:

| option | where the value lands | persists between calls? |
| --- | --- | --- |
| `interval` | `bleAdvertisingInterval`, global (master 1373, 2v29 1294) | yes |
| `connectable` | `bleStatus`, global (master 1383, 2v29 1304) | yes |
| `scannable` | `bleStatus`, global (master 1388, 2v29 1309) | yes |
| `whenConnected` | `bleStatus`, global (master 1394, 2v29 1315) | yes |
| `showName` | the packet being built (master 1087, 2v29 1007) | no |
| `discoverable` | the packet being built (master 1098, 2v29 1015) | no |

Every option is read only when the key is present, so the distinction is not
presence, it is **where the value goes**. The first four write to global state
that nothing resets, so an omitted option inherits whatever the last caller
left, which is the mechanism of D-143 and D-147 and of #2772 itself. The last
two are rebuilt per packet from a compiled-in default.

So **`discoverable:true` is indeed the default and goes**:
`BLE_GAP_ADV_FLAGS_LE_ONLY_GENERAL_DISC_MODE`, set in `jsble_setup_advdata`
(`targets/nrf5x/bluetooth.c:2712` on 2v29) and in `advFlagsValue`
(`jswrap_bluetooth.c:1068` on master). **`showName` stays**, not as a default
but as a pass-through: the user may set it `false`, and the fallback packet
must. **`connectable`, `scannable` and `whenConnected` stay** while they are
sticky; the day #2772's fix lands, `scannable:true` becomes redundant for the
connectable case and can go with it.

**And the documentation contradicts both implementations.** The options comment
says `discoverable: true/false // general discoverable, or limited - default is
limited` (master 1296, 2v29 1217) where both start from *general*. Worth one
line to Gordon, since the answer above rests on it.

**Posted 2026-11-02 10:24 UTC**, and the owner made two changes worth recording.
He turned the bare `#2772` into a full link, which was right: on an
EspruinoDocs thread that autolink points at `espruino/EspruinoDocs#2772`, which
does not exist. And **he dropped the paragraph above**, so the documentation
mismatch is not reported anywhere. It survives as a claim this project relies
on: the published comment at espruino.com still tells a reader that the default
is *limited* while both implementations start from *general*, and the day
`discoverable:true` is removed from the module, that page is the only thing a
reader has. It is a one-line fix in `libs/bluetooth/jswrap_bluetooth.c`, so it
belongs to `espruino/Espruino` and not to the docs repository. He closed with an
offer to discuss, so the hook is not to be written until @gfwilliams answers or
a week has passed without one.

**And merged is not published: espruino.com has not rebuilt.** Checked
2026-11-02, three days after both merges. `espruino.com/modules/BTHomeWritable.js`
serves 24 125 bytes with no occurrence of `scannable` and none of `rejects`,
where `master` and this repository's built copy are the same 24 827 bytes and
have both; `espruino.com/BTHomeWritable` has neither the battery figure nor the
coin-cell table; and `espruino.com/AESCCM` still prints the **75 ms** that #769
removed. So `require("BTHomeWritable")` currently fetches the pre-#768 module,
without the `scannable:true` of D-147. That matters for anything said to a user
in the next days: the module is not to be fetched from espruino.com until the
site catches up, but from
`raw.githubusercontent.com/espruino/EspruinoDocs/master/modules/BTHomeWritable.js`.
The site build is @gfwilliams', who was away, so this is expected to resolve
itself rather than something to report.

## D-161 -- The first end-user test arrives with a bench that cannot write

**Status:** [yerpj/bthome-writable#3](https://github.com/yerpj/bthome-writable/issues/3)
open since 2026-11-02 08:15 UTC. One `[DECISION, owner]` at the end.

@MaBecker opened *"Testing as enduser"*: no findings yet, an inventory only, so
it is a logbook he means to fill. It is the first test of this project by
someone who is not its author, and it comes from an Espruino regular. His
comment at 08:35, *"@yerpj like to add some Labels"*, is a permissions request
and nothing more: the repository carries GitHub's ten default labels, so what
he lacks is triage rights.

**His bench is not ours, and three differences will produce failures that are
not defects of this project.**

1. **His proxies cannot carry a write.** He lists *"some Shelly Plug S MRT as
   BLE Proxy"*. Home Assistant's remote-adapter matrix gives Shelly
   advertisement listening and bundling, with single and multiple active
   connections **not supported**, and Shelly's own documentation says Gen 2 and
   newer forward advertisement data and do not proxy GATT connections. Their
   `Active` scanner mode is active *scanning*, not a connection. So every write
   has to go through the dongle on the host, while every advertisement arrives
   through the Shellys: a device in range of a Shelly but not of the dongle
   **appears in Home Assistant and fails every write**. That is the D-158
   failure seen from the user's side, and it will read as our bug.
2. **His dongle is a Bluetooth 4.0 CSR8510A10** (Feasycom FSC-BP119, the one
   the Espruino shop sells). Its *"long range"* is class 1 transmit power,
   18.5 dBm into an SMA antenna, and **not** LE Coded PHY, which 4.0 cannot do.
   Nothing of D-143 or D-147 applies on his host, and a CSR 4.0 stack is the
   weakest connection platform of any we have measured on.
3. **Puck.js v1.0e and Pixl.js are boards we have never measured on.** Every
   number in `docs/measurements.md` is a Puck.js 2v27, a Jolt.js 2v28 or a
   nice!nano 2v29. The Pixl is the one to watch: nRF52832 driving an LCD, so
   the tightest RAM of the set, and its encrypted path is the AESCCM adapter
   case of D-156.

**And he is ten days behind.** He runs BTHome Writable **0.2.0**, the tag of
2026-10-24; `main` has since carried the protocol to `2.0-draft.11` and taken
the rejected-write message, D-148, D-151 and D-152. Part of what he reports may
already be fixed here, and neither of us can tell which part from a version
number. He also runs @gfwilliams' Espruino integration 1.0.3 alongside, which
is exactly the configuration that already produced one report addressed to the
wrong extension (`CLAUDE.md`).

**~~[DECISION, owner] Tag 0.3.0 before the reports start, or keep testing
against `main`?~~ Settled 2026-11-02: tag.** A HACS user cannot install `main`
without leaving the store, so the alternative asks an end user to do something
a zero-config project should not ask (rule 4), and every report against 0.2.0
costs a bisection against ten days of work.

**The owner answered #3 at 09:40 UTC** and the answer makes it public: *"I will
tag 0.3.0 shortly, so some of what you hit may already be fixed."* So 0.3.0 is
owed to an outside tester, not merely preferable. He hedged the Shelly
paragraph to *"I think they do not proxy GATT connections"*, which is fairer
than the draft: the matrix and Shelly's documentation both say it, but nothing
here has measured it. And he added that the new boards *"will likely be almost
identical"* to the measured ones, which holds for the Puck.js v1.0e (nRF52832,
as every Puck is) and is the open question on the Pixl.js, where an LCD shares
that same 64 kB.

**0.3.0 is cut and published.** `v0.3.0`, *"a refusal that leaves a trace"*,
merged as `8f181a0` with CI run 207 green and the three suites at 880 tests;
the tag was pushed and the owner published the GitHub release at 12:10 UTC,
not a draft and not a prerelease. That last step was his because `gh` is not
installed here and because HACS reads releases rather than tags: `hacs.json`
declares no `zip_release`, so HACS takes `custom_components/bthome_writable`
from the tag, where the manifest states `0.3.0`. The promise made on #3 is
therefore kept, and what the tester installs is what `main` holds.

## D-162 -- The counts are recounted against 3.25.0, and one row's values moved

**Why now.** The owner is about to ask @Ernst79 to reserve `0xFF`
(`Bluetooth-Devices/bthome-ble#424`), and that question sends a maintainer to
this repository's README, whose object counts carried the footnote *"against
`bthome-ble` 3.22.1"* while the library is at **3.25.0**, released 2026-10-27.
Three releases is the kind of detail a maintainer checks first.

**Recounted with `protocol.describe()` on 3.25.0**, the library installed in the
tools environment for the purpose: **28** binary, **59** numeric, **1** string
(`0x53`), **3** event (`0x3A`, `0x3B`, `0x3C`), **1** raw (`0x54`) and **3**
device-info (`0xF0`-`0xF2`), 95 objects in all. So every count the README and
`spec/PLATFORMS.md` quote is the same on 3.22.1 and on 3.25.0, and the earlier
92 against 3.22.1 differs only by those three device-info objects, which are
`meta` and are offered as nothing.

**What did move is values, not objects.** `BUTTON_EVENTS` gained `hold_release`
(`0x81`) in 3.25.0, from `Bluetooth-Devices/bthome-ble#430` -- @Bascht74's PR,
opened 2026-10-26 at 20:43, **approved by @Ernst79 at 21:18** and merged the next
morning, which is also the measurement that says our own PR was not refused but
unseen. A declared `0x3A` is therefore offered as **eight** buttons where it was
seven, and `0x3C` stays at two. Nothing changes in this repository for it: the
table is read at runtime (`_object_table`, rule in `PLATFORMS.md`), which is the
whole point of not keeping a copy.

**Which suite saw which library.** The tools suite ran green on 3.25.0, 360
tests, and that is where the recount was made. The Home Assistant suite still
resolves **3.22.1**, because its harness pins a Home Assistant release that holds
`habluetooth` and `cryptography` back, which is exactly why CI runs two jobs
rather than one (`.github/workflows/ci.yml`). So the newer library is exercised
by the tools side here, and by whatever CI's own resolution installs on each
side; the integration's runtime claim -- an object the library does not know is
not offered -- is tested on both.

**Changed:** the README footnote now says 3.25.0 and that the counts have not
moved since 3.22.1; `spec/PLATFORMS.md` records the recount, names the eight and
the two, and its version table reads 3.25.0 for the tools environment;
`requirements-dev.txt` raises its floor to the version the recount was made on.
`manifest.json` keeps `bthome-ble>=3.22.1`, because nothing here needs the newer
library -- an object the library does not know is simply not offered.

**Not done, and offered to the owner:** `spec/bthome-ble-parser/README.md` still
records the patch as *"applied and run before being offered"* against 3.24.0 and
their own suite. That is a true statement about a past run, and re-running it on
3.25.0 would make it current. It is only worth doing if the thread asks.

## D-163 -- The submission is relaunched, with one question, in one place

**Posted 2026-11-05 at 13:52 UTC by the owner** on
[`Bluetooth-Devices/bthome-ble#424`](https://github.com/Bluetooth-Devices/bthome-ble/pull/424),
addressed to @Ernst79 by name. The text is his, written from a French outline
and rewritten in his own English (rule 7, D-091, D-097); its substance: one
question, would he consider adding `0xFF` to the BTHome spec to support the
proposed bthome-writable integration; this PR is the parser-only slice, and the
reason it matters to BTHome itself, that an unknown object ID has no known
length so parsing stops there and everything after it is lost; that the thing
already exists on both sides, a Home Assistant integration installed through
HACS as a custom repository and an
[Espruino module](https://www.espruino.com/BTHomeWritable) running on hardware;
that the documentation half is ready in `home-assistant/bthome.io#82`; and that
a no is an acceptable answer, in which case both PRs get closed.

**Why #424 rather than #82, and why a name.** @Ernst79 maintains both, and
`bthome-ble#430` shows the order he practises: @Bascht74 opened a new button
event on 2026-10-26 at 20:43, @Ernst79 **approved it at 21:18** and merged it
the next morning, then asked in the thread *"Could you please add it to the
bthome documentation as well"*, and `bthome.io#83` followed. Parser first,
documentation after, which is the order this project already has. Against that,
`#424` sat from 2026-10-15 to 2026-11-05 with no review, no label, no assignee
and no reviewer requested: it was not refused, it was unseen. The owner cannot
request a reviewer on a repository he has no write access to, so a comment that
mentions him is the whole of the available mechanism.

**What was checked before it went out.** Both PRs `mergeable`, state `clean`,
unchanged since 15 and 14 October. The README the message points at was wrong by
three releases on one footnote and is corrected (D-162). The Espruino module
link resolves to the page EspruinoDocs serves. Gordon's name was left out of the
final text, the owner's call: the Espruino link carries the same fact without
putting a third party forward, and @gfwilliams had already commented on `#82`
anyway.

**As posted**, verbatim:

> Hi @Ernst79,
>
> Just one question. Would you consider adding 0xFF to the BTHome spec, to
> support the proposed [bthome-writable](https://github.com/yerpj/bthome-writable)
> integration?
>
> This PR is the parser-only slice of the project. Today an unknown object ID
> has no known length, so parsing stops there and everything after it is lost.
> This teaches the parser that 0xFF is length-prefixed, so it can read past it
> and expose what it read as device.writable_entries.
>
> It already exists on both sides: a Home Assistant integration, installed
> through HACS as a custom repository, and an
> [Espruino module](https://www.espruino.com/BTHomeWritable) published on
> espruino.com and running on real hardware.
>
> The documentation side is ready in
> [home-assistant/bthome.io#82](https://github.com/home-assistant/bthome.io/pull/82).
>
> If you disagree with the concept, no worries, just tell me and I will close
> both PRs.

**What is pending.** The answer, which is what the next entry records --
including a no, which closes both PRs and is the one outcome this project has
never planned for. Nothing had moved on either PR by the 15:43 sweep of
2026-11-05.

## D-164 -- How the module gets onto a device, and which of five routes to take  [DECISION]

**Asked by the owner** on 2026-11-20: can an end user use bthome-writable
without meeting the transport, given "beaucoup de modules, tailles grandes".
Measured in `docs/install-paths.md`; the numbers are not repeated here, the
ruling is.

**What the measurement changes about the question.** The install is already one
file: the documented path is a single minified bundle of about 21 kB and nothing
to resolve. The module is 11 956 bytes as espruino.com serves it, a fifth of the
57 878-byte source, and the three modules together are 15 471. So size is real
but small, and splitting the module buys less than a quarter of an upload for a
second module to keep in step, which is what rule 3 and D-084 exist to prevent.

What hurt on 2026-11-20 was not size. A 12 kB upload is 25 s of writing with no
flow control in either direction, 52 separate flash writes, and fixed sleeps
instead of acknowledgement; the link dropped twice at the same point on a board
with 400 kB of free Storage and no error flags. And the cost that shapes a
user's day is neither: the module is sent again at every edit, even when it is
already in Storage, because the Web IDE scans `require()` and fetches from
espruino.com. That last one is quoted from espruino.com's own page.

**The five routes** are set out in the document: (A) the pasteable bundle, as
today; (B) the module in Storage once, which D-023 verified on hardware, made
usable from the Web IDE by writing `require(("BTHomeWritable"))` so the scanner
does not re-fetch it; (C) a smaller module, where sealing is 17.1% of the
generated copy and `AESCCM` another 1 868 bytes on the wire; (D) the module
carried inside the firmware, which is the only route that removes the upload
entirely and is @gfwilliams' call, on espruino#8024; (E) flow control in
`tools/espruino_deploy.py`, waiting for the prompt rather than sleeping, and one
flash write rather than 52.

**Recommended order: E, then B documented, then D asked, and C only if D is
refused** -- and then only the AESCCM half of it, whose catch is that hiding
`require("AESCCM")` from the scanner breaks a sealed sketch exactly as D-084
recorded, unless the sealed path requires it explicitly.

**For the owner to settle**, because each item is a different kind of
commitment: whether E is worth doing now (ours, small, fixes what was seen);
whether B becomes the documented path for Web IDE users, which changes
`docs/espruino-quickstart.md`; whether D is asked of Gordon, which is a request
on a thread the owner drives and which would bind the module's version to a
firmware release; and whether C is ruled out for good, so the question stops
coming back.

**Not done here, deliberately.** No code changed: this entry is a study, and
rule 1 keeps the choice with the owner. The one free finding needs no decision:
espruino.com says a flash module name may be at most eight characters, which
`BTHomeWritable` at fourteen contradicts, verified on hardware in D-023. A user
who reads that sentence will not try route B at all, so it is worth a line to
EspruinoDocs whenever the next page change goes out.

---

## D-165 `[DECISION]` — The advertising budget does not count the device name

**Status:** measured on hardware 2026-11-21 and reproduced under Node; the
change it proposes is the owner's.

A sealed nRF52840 running two readable entries refused its own first packet:

```
Uncaught Error: the radio refused 17 bytes of service data: ERR 0x9 (INVALID_LENGTH)
    at setup (.bootcde:28:364)
```

**The arithmetic.** The service data is 17 bytes: 9 of objects, 4 of counter, 4
of MIC. With the flags (3) and the service-data header (4) that is 24 of the
advertising packet's 31, which fits. The device was named `gunble 83a8`, and an
eleven-character name is a thirteen-byte AD element, which takes the total to
37. The radio refuses the whole packet.

**Why the module did not catch it.** `BUDGET` is `31 - 3 - 4 = 24` and has no
term for the name, so 17 passes. `showName` is documented, defaults to true,
and its entry already says *"If your packet is refused, this is the first thing
to try"* -- but nothing says so before the refusal, and the refusal arrives as
a SoftDevice error code from inside `setup()`. `maxServiceData` is the existing
answer and has to be set by hand, which means knowing the number this entry
exists to explain.

**What was done.** Nothing to the module (the owner, 2026-11-21: *"Ne change
pas le module"*). The sketch that met it sets `showName : false` and was
reflashed; the packet is 24 of 31 and the device works through Home Assistant,
both entries written and read back. A Node harness with a radio stub that
enforces the 31 bytes reproduces the refusal word for word without the fix and
accepts the packet with it, so the diagnosis rests on a reproduction rather
than on the arithmetic alone.

**For the owner to settle:** whether `planPacket` should subtract the name's AD
cost from the default budget when `showName` is true, which would turn
`ERR 0x9` into `capacity_exceeded` naming the name. It is implementation rather
than protocol, so rule 2 does not bite, but it changes what a device does at
`setup()` -- a sketch that advertises today would start throwing a different,
earlier error -- so rule 1 does. The alternative is documentation only: say in
`docs/espruino-quickstart.md` what the name costs, and leave the radio to
refuse.

**Related.** D-030 and D-046 measured what the name costs on a Puck.js and a
nice!nano; D-049 is where `maxServiceData` came from; D-029 is why a throwing
`setup()` in `.bootcde` is dangerous, and why the fallback packet of D-022
mattered here: the device stayed connectable throughout and was fixed over the
air.

**Also recorded 2026-11-21:** espruino.com refreshed its published module
(`Last-Modified: Fri, 20 Nov 2026 16:44:37 GMT`). `BTHomeWritable.min.js` is
now 12 091 bytes and carries `scannable:true`, so D-155 has reached the module
server; `AESCCM.min.js` (1 868) and `BTHome.min.js` (1 647) are served too, and
the module's own `require()` calls are plain strings the Web IDE's scanner
follows. A user therefore installs nothing separately, which is what
`docs/espruino-quickstart.md` and `docs/install-paths.md` now say. Separately,
Home Assistant 2026.11 replaced HACS with a built-in Marketplace and blocks the
standalone HACS installer, so `docs/home-assistant-install.md` now gives both
menus -- @MaBecker raised this on #3 and was right.


## D-166 -- the counter report is the default, and the restart is the signal  [DECISION, ruled]

**Status:** 2026-11-24, ruled by the owner after the diagnosis below: *"applique
les corrections, teste, verifie le tout, met a jour la doc"*. Implemented the
same day. Module, receiver, tests, `PROTOCOL.md` §9 item 4 and **2.0-draft.12**.
**Verified on the owner's board on 2026-11-25**, after he asked for it: the
last section here has the numbers.

### What happened, on the owner's own board

The ventilation board `EB:FE:B5:03:83:A8`, sealed, two readable entries, flashed
by the owner that morning. Home Assistant showed the device, accepted every
command and showed each new value. Nothing moved on the device.

The device said why, and only the device could:

```
rejects: {"counter_not_increasing":4}
```

One write sent from Home Assistant took that counter from 3 to 4, so every
command had been refused, one by one. `.bwctr` held `{w:1795517978,a:10000000}`;
the receiver's own stored mark, in the config entry, held **the same**
1795517978. Both sides had persisted the same high-water mark. The board was
reflashed at 11:01 and resumed its floor *from* that mark, which is 64 above the
last counter it had actually accepted; Home Assistant had not restarted, so its
counter was still climbing from 1795517915. Every write landed under the floor.
It would have taken 64 commands to climb out.

**Two things made it invisible.** §4.2 acknowledges a write before validating
it, so the receiver sees success. And the owner's other evidence looked healthy
for the same reason: the Espruino console showing `-> Bluetooth` then
`<- Bluetooth` is the normal write cycle, a central connecting, writing and
leaving.

One press of the resynchronise button, `RESYNC_JUMP` of 100 000, and the next
four commands all landed: 42, 30, 55, 24, read back on the device, with the
packet id moving 1 to 2 and the settings revision 220 to 221.

**This is the third hardware reproduction of one failure.** D-078 fault 1 and
D-079 found it on the bench; this is the first time it was met on a device that
is not a bench example, written by its owner against the published
documentation.

### An instrumentation error of mine, recorded because it cost a reject code

`rejects()` also gained `{"error":3}` during the diagnosis, one per command. The
cause was mine: prints from the entry's `set` go to the Bluetooth console while
a central is connected, so to see them I replaced `print` with a capture that
pushed into an array, and the capture threw. `onWrite`'s catch has no code to
attach, so `reject()` counted it as `error`. The state was applied first, so
nothing was lost, but a bench reading is a measurement and a measurement I
disturbed has to say so. With `print` restored, a clean write leaves the
counters where they are.

### The ruling, and the two halves it has

**The device offers the report by default.** `counterReport` was off on both
sides in D-075 so that nothing normative changed, and D-080 moved the receiver's
half to on. The device's half stayed off, so a receiver asked a question a
device following the documentation could not answer. It now defaults to true
whenever a `bindkey` is set, never without one, since the report is sealed and a
device with no key has nothing to seal it with. `counterReport:false` takes the
characteristic away.

It costs no advertising: the option adds one entry to the GATT table and the
declaration stays `[0xFF, 2, 0x10, 0x09]`, the service data 17 bytes, the packet
24 of 31 on this board. It costs no upload either, `counterCharacteristic()`
being in the module whether it is called or not.

**The receiver asks when the device restarted, not when its revision moved.**
This is the half that makes the first one affordable, and it was found by
reading the receiver rather than on the bench. `_notice_revision` armed the
question on every change of settings revision. A device whose entries are
readable calls `changed()` on every write, so **every command armed the question
for the next one**, and §21 of `docs/measurements.md` measures that exchange at
715 ms inside the command's own connection, next to a write that inflates from
42 ms to about 800 ms. Turning the device's half on without touching this would
have traded a silent failure for about 1.5 s on every command for ever. The
ventilation board pays nothing today only because `_offers_counter_report` had
already been set to False.

The signal is the **advertising counter**, and the argument is not a heuristic
about reboots: a device that jumped its write counter is a device that jumped
its advertising counter, because §5.3 has both resumed from a persisted mark and
a device persists them together. In this module they are the two fields of one
file, `w` striding 64 and `a` striding a million. So `RESTART_COUNTER_JUMP` is
1000: three orders of magnitude above an ordinary step of one, three below the
module's own advertising stride. A counter that restarted near zero, which
`bthome-ble` exempts from its replay check below `COUNTER_RESTART_CEILING`,
arrives as a wrap and the modular subtraction reads it as the forward jump it
is.

It leans low deliberately. A false positive costs one question, whose adoption
refuses to move the counter backwards (D-083 item 11); a false negative costs
every command until the receiver catches up. A device that persists its two
counters by different schemes can still slip through, and for that the
resynchronise button of §5.3 remains.

### What this is not

Not a protocol change. §5.6 is `MAY` from end to end, a device that does not
offer the characteristic is still fully conformant, and a receiver must still
tolerate its absence; §9 item 4 now records that both reference implementations
ship it by default and that what moved is a device default. The draft number
moves because the document changed, which is the rule of 2026-10-22, and a
reader diffing draft.11 against draft.12 finds one status note.

Not a change to anything `bthome-ble` or bthome.io can see either, which matters
while #424 and #82 are waiting: the report is a GATT characteristic and never
appears in an advertisement, so the request to reserve object `0xFF` is
untouched by all of this.

### Tests

Espruino, 286 from 283: a sealed device offers the report without being asked,
`counterReport:false` takes it away, a device in clear never offers it, and the
ventilation board's own option set -- sealed, two readable entries,
`showName:false`, no `counterReport` of its own -- gets the characteristic while
its packet stays at 17 bytes of service data, the figure measured on the board.
Receiver, 241 from 239: a revision that moves without a restart asks nothing,
five commands with the revision moving on each and no question ever owed, which
is the ventilation board's own shape, and a counter that restarted near zero
asks. The two tests that had the revision as the signal were rewritten around
the counter jump; `test_a_device_without_the_report_is_not_asked_twice` was
asserting on a connection count that the fold of D-129 had already made
meaningless, and now asserts the state machine it was written for.

### Open, and the owner's to write

The 800 ms write inflation of §21 is still unexplained, quantised in steps of
200 ms where the same write on a bare link takes 42 ms. §21 called it *"the one
number here that looks like a defect rather than a cost"*, and with the exchange
now riding only the commands that follow a restart it is rarer but not gone.

espruino#8024 is where §5.6 belongs and where Gordon has never said whether it
belongs in the document. The reference device offering it by default is the
moment to ask, and this is the third reproduction to cite. @MaBecker's #3, which
is end-user testing, is the thread this would have saved. Rule 7: the messages
are the owner's.

### Verified on hardware, 2026-11-25

Both halves ran on the owner's ventilation board, in the exact situation that
produces the failure: the device restarted and the receiver did not. **Not one
refusal, across two restarts.** `bw.rejects()` stayed `{}` from the first
command to the last, where the same board a day earlier answered
`{"counter_not_increasing": 4}`.

The arithmetic is the proof, not the silence. After the reflash and the first
command, the device's mark was `{"w": 1795718200, "a": 18000000}` and the
receiver's stored `write_counter` was `1795718199`, while the wall clock stood
at `1795604194`. A receiver seeded from the epoch (D-080) and merely counting
would have been at about `1795618046`, which is where yesterday's button press
left it: `1795517978` plus one `RESYNC_JUMP` plus four commands. Today's figure
is **one further `RESYNC_JUMP` above that**, 100 000 in a single command, which
only the adoption path produces. The question was asked and the answer taken,
and nobody pressed anything.

The advertising counter is the signal and it behaved as §5.3 says: `a` went
`10000000` yesterday, `17000000`, then `18000000`, striding by exactly
1 000 000 per restart. `RESTART_COUNTER_JUMP` is 1000, so the signal arrives
three orders of magnitude clear of the threshold, which is the margin the
constant was chosen for.

The fan never moved. Every test write sent the value the device already had, so
`ventil.json` read `{"on": true, "speed": 21}` throughout: a verification that
costs the owner nothing is one that can be run on a device in service. It is
also a verification that cannot see past the protocol, which the last section
here is about.

Three things the deployment taught, none of them about the protocol:

- **The bench host cannot see this board over BLE.** `tools/espruino_deploy.py`
  scanned 180 s and never found `EB:FE:B5:03:83:A8`, so its route -- modules in
  Storage by name, the sketch in `.bootcde` -- was unavailable, and the bundle
  went over the USB console instead. This is D-138's duplicate coalescing: the
  board advertises a sealed payload that only changes when something changes.
  Giving that tool a `--port` is the fix; its transport touches the client in
  two places only.
- **`setup()` survives being called twice**, measured on the board before
  relying on it (`SECOND SETUP OK, ids [16, 9]`, and a central connected
  afterwards). It is needed at every boot of this board, not just after a
  `save()`: the sketch ends with both `E.on("init", start)` and
  `if (!bw.plan()) start();`, so booting `.bootcde` prints
  `BTHomeWritable ventilation ready` twice. The module documents no such
  guarantee and this is the only evidence for it.
- **`save()` refused, and the board was never running from an image.** The
  console answers `Uncaught Error: Cannot save: .bootcde file already exists.
  Please remove it first.`, and it answered that this morning too, which an
  earlier draft of this section recorded as a `save()` image shadowing
  `.bootcde`. There was no such image: `Storage.list()` reads
  `.bootcde,.bwctr,ventil.json` and no `.varimg` anywhere. The new module ran
  from RAM all day, and the boot path stayed the pre-D-166 bundle. D-023's
  convention was not optional, and the route that went around it simply did not
  take.

The receiver running all this is the integration at **0.4.0**, deployed the same
morning over the copy Home Assistant had been running, whose manifest still said
`0.1.0`.

### The pin the sketch did not have, 2026-11-25

The owner moved the `count` slider in Home Assistant and nothing happened. The
protocol was not at fault, and the measurements say so precisely:

* the board held `{"on": true, "speed": 42}` in RAM **and** in `ventil.json`,
  with `bw.rejects()` empty, so the command had arrived, been accepted and been
  persisted;
* `D31.getMode()` read `af_output`, `E.getErrorFlags()` was empty, and PWM0 was
  enabled with `COUNTERTOP` 16000 at prescaler 0, which is the 1 kHz the sketch
  asks for, and a compare value of 9280, which is the 42 % it asks for.

The board was doing exactly as told. `PSEL.OUT[0]` said where: **pin 31**. The
bundle that had been in service, still readable in `.bootcde`, sets
`PWM_PIN = D47; // P1.15`. The sketch on disk sets `D31; // P0.31`, and so does
its header. The fan is wired to P1.15, so the rebuild drove a pin that goes
nowhere, perfectly.

Two things the board also told us, once asked: `process.env.BOARD` is `GUNBLE`,
a custom nRF52840 and not the "Espruino nRF52840" in the sketch's header, and it
has `LED` but no `LED2` -- so the `LED2` in that same rebuild had silently
switched off the one witness that would have shown the output moving. A header
that disagreed with its own code is the whole fault: the header is what a
rebuild is read against.

**The lesson is about the verification above, not about the pin.** Writing only
values the device already had was the right call for the owner's fan and the
wrong call for the finding: a no-op write exercises the protocol end to end and
nothing downstream of it. One write that changes something the owner can see is
the cheapest thing that would have caught this, and it belongs in every hardware
verification from here on.

Repaired by restoring the three forms the bundle in service actually used --
`D47`, `LED`, and `pinMode` left commented out -- rebuilding, and writing the
bundle into `.bootcde` over the USB console with this repository's own
`write_statements` from `tools/espruino_deploy.py`, 91 statements of 384 bytes.
Flash read back 34 247 bytes at CRC32 `643728533`, the file's own value. `load()`
then proved the boot path, because `reset()` does not run the boot code and left
the fan stopped until it did. One real command from Home Assistant closed it:
`number.gunble_83a8_count` to 55 gave `duty 55%` on pin 47 with `ventil.json`
`{"on": true, "speed": 55}` and `rejects()` still `{}` -- across three restarts
since the receiver's previous command, `a` striding `18000000` to `21000000`, so
D-166's adoption path carried it. Set back to the owner's 42.

The board now has one boot path, which is what D-023 asked for all along, and
`--port` on `tools/espruino_deploy.py` is still the fix that would make this
route a command rather than a script.

### Upstream, 2026-11-26

[EspruinoDocs#779](https://github.com/espruino/EspruinoDocs/pull/779) is
merged, at 11:28 UTC, in `1d72d034`, three commits and two files, +52 -10.
Gordon's whole review was "Cool - thanks!", which is what a change carrying its
reasons in the diff earns on that project. So the default above is now the
module's default everywhere, not this repository's opinion of it, and
`counterReport : false` is the documented way back.

**It is not yet the published default**, and that distinction has a user on the
other end of it. `espruino.com/modules/BTHomeWritable.js` still serves
`91c85939` of 2026-10-28, which is #768's module, so a device that runs
`require("BTHomeWritable")` today still gets `counterReport === true` and the
opt-in behaviour this decision removed. The page at `espruino.com/BTHomeWritable`
likewise still prints `counterReport : true` and has never heard of the
Marketplace. D-160 recorded the same lag against #768 and it has since cleared,
so the wait is days and not a thing to work around -- but until it clears, the
answer to "I set no option and the counter report is not there" is the
publication date, not the code.

### The spelling check we did not run, 2026-11-30

The owner read *"Check documentation: All jobs have failed"* against EspruinoDocs
and asked what it was. It is ours, and it was ours within the hour of the merge
above.

`modules/BTHomeWritable.md:143` says "resynchronises", and
`bin/spelling-wordlist.txt` had never heard of it. The page's own checker is
`node bin/check_docs.js`, it runs on every push to `master`, and it reports an
unknown word as an error rather than a warning, so #779 turned upstream red the
moment it landed: the run on `1d72d034` failed at *Check spelling and internal
links*, and so did the two `dynamic` runs behind it. Gordon fixed it himself at
12:00 UTC, thirty-two minutes after merging, in `94c1e626` *"more fixing build
errors"*, one line added to the wordlist among six other pages he was repairing
at the same time. He never mentioned it. Upstream has been green since
`ca73a31d` and is green now at `f0f61438`.

**What the owner is seeing is our fork, parked on that commit.** `yerpj/EspruinoDocs`
holds `master` at `1d72d034`, where we left it after the merge, and the workflow
carries `schedule: "0 6 * * 1"`, which exists on that project to catch external
links that have died. So every Monday the fork re-runs a tree that was red when
we left it and is now also four days stale: the scheduled run of 2026-11-30
failed both at the spelling step, which is the error above, and at *Check
external links*, which is links upstream has since fixed in `1f35ec8f` and
`0084f856`. Fast-forwarding the fork to `f0f61438` clears both at once, and a
local clone fast-forwarded to it runs `npm run check:quick` clean: 837 files,
4903 links, zero problems.

**The gate existed and we did not run it.** Four days before all this, in
`5dd7d685` of 2026-11-26, that repository gained an `AGENTS.md` written for
exactly our case, *"Guidance for AI coding agents (and humans) adding to or
editing EspruinoDocs"*. Its last section is called "Checking your work" and it
asks for `npm run check:quick` before finishing, with the remark that real words
the spell checker does not know belong in `bin/spelling-wordlist.txt`. Both
halves of our fault are named in it. It also documents what we have been
reconstructing from existing pages for ten PRs: the six mandatory header lines,
`Module` as the first keyword, the 360x280 white-background thumbnail, and
`bin/thumbnail.js` to draw one. Read it before the next page.

So the rule, alongside our own gate: a PR to EspruinoDocs runs `npm run
check:quick` in that checkout before the push, and a real word the checker does
not know is added to the wordlist in the same PR, not left for the maintainer to
find. Our own CI cannot see any of this, because the page it validates lives in
their repository and not in ours.

One correction to the section above, now that four days have passed: the
publication lag has cleared. `espruino.com/modules/BTHomeWritable.js` serves the
same bytes as upstream `master` (md5 `c10733b8e40f044a0d8ff3e15cf109df`) and
carries `opts.counterReport !== false && key`, so a device calling
`require("BTHomeWritable")` today gets the default this decision asked for.
D-160's estimate of days rather than weeks holds for the second time.

### Recommended on Espruino's own Home Assistant page, 2026-12-08

Espruino now has a page called *Home Assistant*,
[`tutorials/Home Assistant.md`](https://www.espruino.com/Home+Assistant), written
by Gordon on 2026-12-08 in `392f03a7` and `02dee87f`, 191 lines and an SVG, live
on the site the same day. It lays out every route from an Espruino board to Home
Assistant: BTHome, this extension, `ble_led`, the HTTP REST API and MQTT. Three
of its sections are ours by implication and one is ours outright.

What it says about this project, in his words:

> `BTHome` only supports sending data *from* a Bluetooth device *to* Home
> Assistant, not the other way around.
>
> However there's a module and integration called BTHome Writable which extends
> BTHome, allowing your low power Bluetooth device to be writable from Home
> Assistant

and, closing the `ble_led` section that precedes it:

> This isn't as flexible and as of writing Home Assistant's LED library tries to
> stay connected to the LED lightbulb which may affect your device's battery
> life. If you're serious about controlling Bluetooth devices we'd recommend
> BTHome Writable

Three things are worth keeping out of that. **It is a recommendation, not a
mention**, and it is made against a working alternative on battery-life grounds,
which is the argument D-155's coin-cell measurements were made to support.
**It names the integration as well as the module**, so the half that lives in
this repository and has never been proposed to Home Assistant core is now cited
from espruino.com. **The example he wrote is the module's real API**, with
`onError` and a per-entry `interval`, so he read the code and not only the page.

The same week gave the project two more facts. `AGENTS.md`, which the section above
recorded four days ago, gained a rule on 2026-12-03 in `73f01265`: *"Modules that use
hardware (including Bluetooth and Wifi) must be tested on real hardware. If
they are not any PRs to the main EspruinoDocs repository are likely to be
rejected."* Every module change we have sent was measured on a board before it
went, so this costs us nothing; it does mean a `[HW]` item can no longer be
deferred past a PR. And `41bf67a0` changed how modules are minified, inlining
private `C.NAME` constants before Closure runs. This module keeps no such
object, its published bytes are unchanged at md5 `c10733b8e40f044a0d8ff3e15cf109df`,
and the default still reads `opts.counterReport !== false && key`.

One defect to offer back, in his section and not ours: the BTHome example above
ours is missing a closing parenthesis,

```
NRF.setAdvertising(require("BTHome").getAdvertisement([ ... ]);
```

which throws on paste. A one-character PR, and the owner's to send.

The two items that actually gate the object id have still not moved.
`bthome-ble#424` and `bthome.io#82` stand where D-163 left them, thirty-three
days after the owner asked, and this page is a good reason to ask again: an
upstream maintainer recommending the extension is the sort of fact a reservation
request is short of.
