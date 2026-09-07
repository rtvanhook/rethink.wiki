ThinQ Model ID: `F3P2CYUBE__`
Consumer model: **LG WM4000HWA** — front-load washing machine (ThinQ2, deviceType 201, modelJson panel `TITAN27_BIG`, module firmware 2.10.119)
Platform: Thinq2

This is a washing machine. It communicates with the ["AABB" protocol](AABBProtocol). Decoder + control:
[`cloud/devices/F3P2CYUBE__.ts`](https://github.com/anszom/rethink/blob/master/cloud/devices/F3P2CYUBE__.ts).

Support level: **full local control** — every panel field decoded, start/pause/resume/power-off, a delay-start, and all
17 SmartCourse ("specialty cycle") downloads with a read-back of which one is loaded. It is the same AABB frame family as
the WM3900HBA (`F3L2CYU__`), but with a **longer 44-byte record** (the sibling's is 25 bytes), so every offset below is this
model's own.

Developed and deployed against the stock `ghcr.io/anszom/rethink:dev` image with a two-file overlay, no image rebuild —
see [Developing a device against the stock image](Developing-a-device-against-the-stock-image).

## Goal and method

**The goal was app-equivalence: do from Home Assistant — monitor *and* control — everything the ThinQ app can do, locally,
with LG's cloud out of the loop.** Not "some useful sensors": the whole surface. That single goal drove the method and
explains the exhaustiveness of what follows.

**Corollary: chase every corner of the app.** The work was driven by the app's own feature list, not by what happened to
be easy to find in the frames. Every field the app shows was located in the record; every button and write the app sends
was captured. If the app could do it, it had to be reproduced — or the reason it couldn't be was established and written
down (see "Observations").

**"The hook."** LG's lever for keeping an owner on the app is the SmartCourse library: the 17 specialty cycles are reachable
*only* through the app, downloaded into the machine's single "Downloaded" slot. Going local without reproducing that
download would mean losing 17 cycles — so it was never an extra; it was the last thing that had to work. That is why the
`WMDownload` channel was captured one course at a time and why the loaded course is read back.

**Method, concretely:**

- Run rethink in **bridge mode**, so the real LG app keeps working and can be driven as the stimulus.
- Record with **`rethink-capture --cloud`**: raw frames time-aligned with LG's *own* decoded `washerDryer` state — the cloud
  is the oracle for every read field. A byte that moves in the same second the cloud's field changes is that field.
- **One variable at a time** on the panel or in the app, then diff frames. Read bits were pinned this way (cold, turbo,
  pre-wash, steam, child lock, FreshCare, Signal, remote start, Add Item, AI DD, the dial sweep).
- **Every write is a captured packet** — the exact bytes the cloud sent while the app was driven, re-framed through
  `AABBDevice.send()` and checksum-matched against the capture. The config/start grammar came out of a sweep of all
  twelve dial courses started from the app, then field by field.
- **Synthetic injection where no natural stimulus exists** — steam has no factory course, so a modified download was
  injected and the status bit watched.
- **The modelJson `MonitoringValue` list is the inventory.** If a field is listed there it is in the frame somewhere; if
  it is not, don't hunt for it. It decided what to look for (`remoteStart`, `childLock`, `doorClose`, `AIDDLed`) and what
  to stop looking for (a door lock).
- **Never infer the protocol's shape from the app's behaviour — only the wire distinguishes.** A client that already
  knows the machine's state can emulate a stateful command perfectly: pressing Start in the app with a course dialled
  produces the same result whether it sent a bare verb or composed a full blob from what it knew. UI, machine and outcome
  are identical; only the bytes differ. When a model of the protocol and a captured packet disagree, the packet wins.
- **Negative results are results.** Absences are recorded as carefully as the fields that were found — and marked as
  absences, so nobody re-runs the search. Everything else here is simply how the machine behaves; only genuinely
  uncertain items are flagged as such.

Measured against the goal: read is everything the app displays; control is pause / resume / power-off / start / delay /
SmartCourse download. The one deliberate gap — per-cycle customisation at start time — is documented with its reasoning
under "Observations", along with the grammar needed to close it.

## Frames

**Outbound (device → cloud) there are at least three frame types** — the *state* frame, a *short* single-record variant,
and a *long* dump — and **inbound (cloud → device) at least two**: *control*, and the *SmartCourse download* push (both
under "Commands"). Every frame has `buf[0] == 0x20`; `buf[1]` discriminates the type:

| `buf[1]` | body | meaning |
|---|---|---|
| `0xEC` | 92 bytes | **status**: 3-byte header + 45-byte record A (*previous* state) + 44-byte record B (*current*). Read record B at `buf[48:]`. Record A is byte-identical to the previous frame's record B. |
| `0xEB` | 47 bytes | **single-record status**: 3-byte header + the same 44-byte record at `buf[3:]`. Seen at (re)connect. |
| `0xBD` / `0xCD` | ~405–410 bytes | the *long* frame: a full dump sent periodically while idle. Not analysed in depth — presumed to be telemetry/surveillance for LG (usage data); nothing in it is needed for control |
| `0x31`, `0x72`, `0xD8`, `0xE6`, `0x00` | — | serial number / heartbeats / misc — not decoded |

The module sends a status frame on a **state change**, and in standby alternates between state `0x00` (Off) and `0x01`
(Initial) about once a minute. It does **not** frame on things like the door — see "Not in the protocol".

## Status record (44 bytes, starts with `0x2B`)

Offsets are relative to the record's `0x2B` marker (`rec[0]`). Enum indices are the modelJson `MonitoringValue` indices
verbatim.

| offset | field | notes |
|---|---|---|
| `rec[2]` | soil | enum SOIL |
| `rec[3]` | temp | enum TEMP |
| `rec[4]` | rinse | `0x0E` + number of *extra* rinses (0…3). `0x0E` none … `0x11` +3 |
| `rec[5]` | spin | enum SPIN |
| `rec[6]` | course | dial position, enum COURSE. `0xFF` = the Downloaded slot |
| `rec[12:14]` | reserve | delay-wash minutes, 16-bit big-endian; 0 unless a delay is armed |
| `rec[14]`, `rec[15]` | remainTime | hours, minutes remaining |
| `rec[16]`, `rec[17]` | initialTime | hours, minutes — total cycle time (the pre-run estimate while selecting) |
| `rec[19]` | courseSpendPower | LG's name; tracks a cloud value, unit undocumented — published raw |
| `rec[22]` | state | enum STATE |
| `rec[23]` | previous state | enum STATE |
| `rec[24]` | **downloaded course** | the SmartCourse code currently in the `0xFF` slot — see "SmartCourse download". Factory default `0x69` (Small Load) |
| `rec[28]` | rinse count | *total* rinses incl. a course's built-in ones |
| `rec[29]` | cycles | count since the last Tub Clean; persists across power-off |
| `rec[30]` | bit `0x04` | Signal (end-of-cycle chime / button beeps) |
| `rec[35]` | bit `0x04` cold wash · `0x20` turbo wash · `0x40` pre-wash | base value `0x20` on Normal (see turbo note) |
| `rec[36]` | bit `0x10` steam · `0x20` Rinse+Spin | Rinse+Spin is a modifier on the selected course; while it is set, temp and soil read `0x00` |
| `rec[37]` | bit `0x40` FreshCare | |
| `rec[38]` | bit `0x10` remote start · `0x20` child lock · `0x40` door **open** · `0x80` Add Item | see the per-bit notes |
| `rec[40]` | bit `0x40` extra rinse · `0x80` delay armed | |
| `rec[41]` | bit `0x01` AI DD | LG's `AIDDLed`, seems course-linked (Normal & Bright Whites only) |

Examined and left unmapped (not user-facing): `rec[21]` single-frame transient; `rec[25]` phase-progress sub-byte,
redundant with state. While the machine is Off it keeps stale settings bytes, and the time fields are meaningless.

Per-bit notes:

- **Remote start `rec[38] 0x10`** is LG's `remoteStart`: ON.  Idiosyncratic--see below.
- **Door `rec[38] 0x40`** doesn't work.  See below.
- **Add Item `rec[38] 0x80`** (LG's `addGarment`): set for the whole Add-Item episode. Cleared on resume.
- **Child lock `rec[38] 0x20`** is in-frame on this model (unlike the sibling).

### Enumerations

STATE (`rec[22]`, `rec[23]`):

| code | state | code | state |
|---|---|---|---|
| `0x00` | Off | `0x0F` | Drying |
| `0x01` | Initial | `0x10` | End |
| `0x02` | Paused | `0x15` | Refreshing |
| `0x03` | Detecting | `0x17` | Error Auto Off |
| `0x05` | Add Drain | `0x1B` | Frozen Prevent Initial |
| `0x06` | Detergent Amount | `0x1C` | Frozen Prevent Pause |
| `0x07` | Reserved | `0x1D` | Frozen Prevent Running |
| `0x09` | Pre-wash | `0x22` | Audible Diagnosis |
| `0x0B` | Running | `0x23` | Auto DT Open Pause |
| `0x0C` | Rinsing | `0x24` | Confirm Start For Control |
| `0x0D` | Rinse Hold | | |
| `0x0E` | Spinning | | |

SOIL (`rec[2]`): 0 None · 1 Light · 2 Light-Normal · 3 Normal · 4 Normal-Heavy · 5 Heavy

TEMP (`rec[3]`): 0 None · 13 Tap Cold · 14 Cold · 15 Eco Warm · 16 Warm · 17 Warm Rinse · 18 Hot · 19 Extra Hot

SPIN (`rec[5]`): 0 None · 12 Drain Only · 13 Low · 14 Medium · 15 High · 16 Extra High

COURSE (`rec[6]`) 

| code | course | code | course |
|---|---|---|---|
| `0x00` | None (dial not read: power-on, standby) | `0x4A` | Speed Wash |
| `0x05` | Allergiene | `0x4E` | Spin Only (long-press Spin) |
| `0x0D` | Bedding | `0x54` | Towels |
| `0x16` | Delicates | `0x55` | Tub Clean |
| `0x23` | Heavy Duty | `0x5A` | Bright Whites |
| `0x2E` | Normal | `0xFF` | Downloaded Course (the SmartCourse slot) |
| `0x30` | Perm. Press | | |
| `0x3C` | Sanitary | | |

## Commands (cloud → device)

Inbound frames come in two kinds: **control** (this section) and the **SmartCourse download** push (next section). They
behave differently: control needs Remote Start; the download is accepted even with the machine Off.

The command opcode for this model is `F0 E5` (the sibling's `F0 24` / `F0 2A` do **not** apply). Packets are shown as
inner bytes; the `AA`/length/checksum/`BB` framing is per [AABBProtocol](AABBProtocol) — fully framed forms are given
where a real capture exists.

### One grammar for every inbound packet

Every command *and* the download follow a single shape — it fits all 75 inbound packets in the capture:

```
f0 e5 00 02 01 ff  [N]  { [id] [value] } × N
```

`N` is the **item count**. Each item is an id followed by its value — one byte, except the delay `7f`, whose value is two
bytes (minutes, big-endian). In a **control** packet the *last* item is a **verb**:

| verb item | meaning |
|---|---|
| `03 01` | **start** — run the cycle: as dialed at the panel if no course item is present, or as described by the items carried |
| `03 02` | **pause** |
| `03 03` | **resume / apply** — apply any items carried, then run (re-arms if a `7f` delay is carried) |
| `02 00` | **power off** |

Other item ids: course `0a` · delay `7f` (2-byte) · temp `1f` · soil `1e` · spin `21` · rinse `20` · pre-wash `34` ·
cold wash `38` · steam `3e` · FreshCare `44` (turbo `35` is refused in a start — it is course-determined). A **download**
is `N = 0x10` (16) items and carries **no verb** — it stores, it does not run, which is why the machine takes it while Off.

**All writes are gated by Remote Start** (`rec[38] 0x10`): with it off, the appliance beeps and ignores the command.
A running cycle enables it automatically unless it is switched off at the panel; an idle machine leaves it off unless armed.

| action | inner | observed effect |
|---|---|---|
| connection init (starts status streaming) | `f0ed1121010000001800` | — |
| start (stateful) | `f0e5000201ff010301` (`aa0df0e5000201ff010301c6bb`) | Runs cycle + options selected on panel. |
| pause | `f0e5000201ff010302` (`aa0df0e5000201ff010302c1bb`) | → `Paused` |
| resume | `f0e5000201ff0244000303` (`aa0ff0e5000201ff024400030389bb`) | `Paused` → `ConfirmStart` → `Detecting`. The app always carries the current FreshCare item (`44 00` / `44 01`) with it |
| resume/apply with a new delay | `f0e5000201ff0344007f00780303` | an armed (delayed) Delicates cycle, delay edited 6 h → 2 h in the app → `ConfirmStart` → `Reserved`, reserve = 120 min. Applied in place, no restart |
| power off (`WMOff`) | `f0e5000201ff010200` (`aa0df0e5000201ff010200c4bb`) | machine off |

**Notes**:
1.  Pause, resume, (stateful) start, and power-off are verbatim packet captures, replayed exactly as the LG cloud sent them.  They just work.
2.  Power-off pretty much knocks the machine offline without remote wake capability. This is why it's guarded with a two-step select instead of just a button.

### Two ways to start:

1. **Stateful Start** — No course, no options, no delay.

2. **Stateless Start** — The command frame describes the cycle, along with overrides and any delays.

Laid out (it is the grammar above with a course item and the `03 01` verb):

```
f0 e5 00 02 01 ff  [N]  0a [course]  { [id] [value] } × overrides   7f [delayHi] [delayLo]  03 01
```

- `[course]` is a COURSE code; `0xFF` runs whatever is in the Downloaded slot.
- no overrides → the course at its own defaults (`N = 3`: course, delay, verb). `N` grows by one per override.
- delay is minutes, 16-bit big-endian; `0x0000` = start now. The app's ceiling is 19 h.

Config field ids: temp `0x1f` · soil `0x1e` · spin `0x21` · rinse `0x20` · pre-wash `0x34` · cold wash `0x38` ·
steam `0x3e` · FreshCare `0x44`. **Turbo `0x35` is refused** in a config/start — it is course-determined (see the turbo note).

Captured examples (all Normal `0x2e` unless noted; the 1 h ones were sent with a delay so the tub didn't fill during testing):

| meaning | framed |
|---|---|
| Normal, defaults, start now | `aa12f0e5000201ff030a2e7f0000030104bb` |
| Heavy Duty, defaults, now | `aa12f0e5000201ff030a237f0000030113bb` |
| Downloaded slot (`0xFF`), now | `aa12f0e5000201ff030aff7f0000030177bb` |
| Normal, defaults, 1 h delay (`0x003c`) | `aa12f0e5000201ff030a2e7f003c0301d8bb` |
| Normal + temp Extra Hot (`1f 13`), 1 h | `aa14f0e5000201ff040a2e1f137f003c030197bb` |
| Normal + soil Heavy (`1e 05`), 1 h | `aa14f0e5000201ff040a2e1e057f003c0301e6bb` |
| Normal + spin Extra High (`21 10`), 1 h | `aa14f0e5000201ff040a2e21107f003c030194bb` |
| Normal + FreshCare (`44 01`), 1 h | `aa14f0e5000201ff040a2e44017f003c030180bb` |
| Normal + steam (`3e 01`), 2 h (`0x0078`) | `aa14f0e5000201ff040a2e3e017f007803015ebb` |

Note:  Overrides not implemented, as an acceptable UX is likely beyond rethink's capability/scope (i.e., needs staging of a variable-length override list prior to commit/transmit). If overrides are desired, go to the panel.

## SmartCourse download (`WMDownload`) — the "specialty cycles"

LG's app offers 17 SmartCourses (Baby Clothes, Denim, EconoWash, Overnight …) that are not dial positions. They work in
**two separate commands**: a **download** stores one SmartCourse into the machine's `0xFF` "Downloaded" slot; a **run**
is then an ordinary config/start on course `0xFF`. The machine reports which SmartCourse is loaded at **`rec[24]`**.

Download packet (44 bytes framed), sub-byte `0x10`, then the full option set:

```
f0 e5 00 02 01 ff  10  0b [code]  0a ff  0c [base course]
   1f [temp]  21 [spin]  1e [soil]  3d 00  20 [rinse]  22 00  10 00
   3e [steam]  34 [pre-wash]  38 [cold wash]  35 [turbo]  44 [FreshCare]
   7f 00 00
```

- `0b [code]` — the machine's own **SmartCourse code**. This is the value echoed back at `rec[24]`. It is **not** the modelJson's numeric SmartCourse `id` — the two disagree (modelJson calls EconoWash `id 106`, but its wire code is `0x78` = 120; wire code `0x6A` = 106 is *Overnight*). The wire code is the only authority.
- `0a ff` — the Downloaded slot; `0c [base]` — the dial course the SmartCourse rides on (three ride special bases `0x44`, `0x4F`, `0x22` that are not dial positions).
- The download channel is a **superset of the config channel**: same temp/spin/soil/rinse/FreshCare ids, plus **pre-wash `0x34`, cold wash `0x38`, turbo `0x35`, and steam `0x3e`** — options that the machine recognizes but the current app can't send.
- **The download is accepted--and reported--even when the machine is "Off".**  Unintuitive, given the inability to otherwise wake remotely.

All 17, captured one by one from the app. Decoded from the frame: base · temp · spin · soil · extra rinses · options.

| code | SmartCourse | base | temp | spin | soil | +rinse | options |
|---|---|---|---|---|---|---|---|
| `0x65` | Sweat Stains | Normal | Warm | High | Light | 0 | turbo |
| `0x67` | Swimwear | Delicates | Cold | Low | Light | 0 | |
| `0x68` | Baby Clothes | Normal | Hot | High | Normal | 1 | pre-wash |
| `0x69` | Small Load *(factory default in the slot)* | `0x44`* | Warm | High | Normal | 0 | |
| `0x6A` | Overnight | Normal | Warm | Low | Normal | 0 | FreshCare |
| `0x6B` | Single Garments | Speed Wash | Hot | High | Light | 0 | |
| `0x6D` | Rainy Day | Normal | Warm | Extra High | Normal | 0 | turbo |
| `0x6E` | Gym Clothes | `0x4F`* | Warm | Medium | Light | 0 | |
| `0x6F` | Color Care | Normal | Cold | Medium | Normal | 0 | turbo |
| `0x70` | Denim | Normal | Cold | Medium | Normal | 0 | turbo |
| `0x71` | Full Load | Normal | Warm | High | Heavy | 1 | |
| `0x73` | Beachwear | Delicates | Cold | Medium | Light | 0 | |
| `0x74` | New Clothes | Normal | Cold | Low | Light | 0 | turbo |
| `0x76` | Half Load | Normal | Warm | High | Normal | 0 | |
| `0x78` | EconoWash | Normal | Cold | High | Normal | 0 | cold wash |
| `0x79` | Delicate Dresses | Delicates | Cold | Low | Light | 0 | |
| `0xDD` | Hand Wash/Wool | `0x22`* | Warm | Low | Normal | 0 | |

The exact inner frames (frame them per AABBProtocol):

```
Sweat Stains      f0e5000201ff100b650aff0c2e1f10210f1e013d00200e220010003e0034003800350144007f0000
Swimwear          f0e5000201ff100b670aff0c161f0e210d1e013d00200e220010003e0034003800350044007f0000
Baby Clothes      f0e5000201ff100b680aff0c2e1f12210f1e033d00200f220010003e0034013800350044007f0000
Small Load        f0e5000201ff100b690aff0c441f10210f1e033d00200e220010003e0034003800350044007f0000
Overnight         f0e5000201ff100b6a0aff0c2e1f10210d1e033d00200e220010003e0034003800350044017f0000
Single Garments   f0e5000201ff100b6b0aff0c4a1f12210f1e013d00200e220010003e0034003800350044007f0000
Rainy Day         f0e5000201ff100b6d0aff0c2e1f1021101e033d00200e220010003e0034003800350144007f0000
Gym Clothes       f0e5000201ff100b6e0aff0c4f1f10210e1e013d00200e220010003e0034003800350044007f0000
Color Care        f0e5000201ff100b6f0aff0c2e1f0e210e1e033d00200e220010003e0034003800350144007f0000
Denim             f0e5000201ff100b700aff0c2e1f0e210e1e033d00200e220010003e0034003800350144007f0000
Full Load         f0e5000201ff100b710aff0c2e1f10210f1e053d00200f220010003e0034003800350044007f0000
Beachwear         f0e5000201ff100b730aff0c161f0e210e1e013d00200e220010003e0034003800350044007f0000
New Clothes       f0e5000201ff100b740aff0c2e1f0e210d1e013d00200e220010003e0034003800350144007f0000
Half Load         f0e5000201ff100b760aff0c2e1f10210f1e033d00200e220010003e0034003800350044007f0000
EconoWash         f0e5000201ff100b780aff0c2e1f0e210f1e033d00200e220010003e0034003801350044007f0000
Delicate Dresses  f0e5000201ff100b790aff0c161f0e210d1e013d00200e220010003e0034003800350044007f0000
Hand Wash/Wool    f0e5000201ff100bdd0aff0c221f10210d1e033d00200e220010003e0034003800350044007f0000
```

## Observations, negative results, and design decisions

These matter as much as the tables — a large share of the work went into establishing what the protocol does *not* do.

1.  "Remote start" is a state, not just a panel button, and it behaves nonintuitively.  As such, it is a red herring to be identified sooner than later.
2.  The "AI DD" LED appears to be nothing more than a function of the selected course (on for Normal and Bright Whites). Mirrored only because the cloud reports it.

3.  Door open and/or door lock just don't work. They should, and there are hints that they do. But they don't, and this can be quite frustrating.

4. "Rinse + Spin" is not a distinct cycle but a modifier bit (`rec[36] 0x20`) that nulls temp and soil.

5. FreshCare, alas, exists only as a cycle modifier.

6. `courseSpendPower` (`rec[19]`) tracks a unitless (and probably meaningless) cloud value; published raw.

7. Long `0xBD`/`0xCD` frames were not analysed and presumed to be telemetry.

8. Error codes were never observed.

9. Delayed start is your friend while testing in order to avoid affecting the machine.

10. The modelJson `MonitoringValue` list is the authoritative inventory of what is in the frame.

11. Sub-minute timing is invisible. The state frame is sent on a state change and otherwise about once a minute.

## Not in the protocol / out of scope

1. **Error codes** — not observed during capture.

2. **Cycle overrides** (see Commands).

## Home Assistant entities (via rethink)

Sensors: status, previous status, course (+ course code), downloaded course, remaining time, cycle time, delay-wash time,
soil, temp, spin, extra rinse (+ count), course energy, cycles since clean.
Binary: power, delay wash, cold wash, turbo wash, pre-wash, steam, Rinse+Spin, FreshCare, signal, remote start, child lock,
add item, AI DD.
Controls: **start (as dialed)** — the bare `03 01` verb; pause; resume; power off
(a guarded select); start course (13 courses at defaults); delay start (0–19 h, folded into the next config+start);
**specialty cycle** (select — downloads the chosen SmartCourse into the slot).
