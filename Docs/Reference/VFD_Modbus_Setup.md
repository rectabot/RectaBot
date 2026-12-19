# RectaBot — VFD Spindle Control over Modbus (RS-485)

**Version:** 1.0 | **Hardware:** RectaBot v1.0 | **Firmware:** grblHAL

This guide covers **digital** spindle control: the controller talks to the VFD over
RS-485 / Modbus RTU, so speed, run/stop and direction travel as messages instead of
as an analog voltage and two dry contacts.

> For **analog** control (0-10 V on CN39 + enable/direction lines) see
> [VFD_Wiring_Guide.md](VFD_Wiring_Guide.md). Both methods work; this one is the
> better of the two where the VFD supports it — see below.

---

## Why Modbus instead of 0-10 V

| | 0-10 V analog | Modbus RS-485 |
|---|---|---|
| Speed accuracy | analog chain (PWM → filter → op-amp), a few % error | exact — a number, not a voltage |
| Feedback | none; the sender displays what it *asked for* | real spindle RPM, current, fault state |
| Wiring | 3 signal wires + GND | 2 wires (A/B) + GND |
| Noise immunity | analog line next to stepper cables | differential pair, far more robust |
| Diagnostics | none | VFD faults surface as `ALARM:19` |

The trade-off is setup: the VFD must be told to take its commands from the bus, and
its parameters must describe the motor honestly, because **grblHAL reads the RPM
range out of the VFD** (see the register table below).

> ### The reason that last row matters
> An analog spindle is commanded blind: the controller puts out a voltage and never
> learns whether anything acted on it. If the drive faults mid-cut — lost phase,
> overheat, overcurrent, a pulled wire — the spindle coasts to a stop while the
> machine keeps driving the cutter through the material.
>
> Over Modbus the controller is in a conversation, so a drive that stops answering
> raises `ALARM:19` and the program stops with it. Worth verifying once on your own
> machine: with the spindle idle, pull the VFD's mains and confirm the alarm appears.

---

## 1. Wiring

RS-485 lives on **UART1**, and the RectaBot board **already has the transceiver**
(SP3485, with TVS protection). You do **not** need a MAX485 module: connect the VFD
straight to connector **CN32**.

| CN32 pin | Signal | VFD terminal |
|---|---|---|
| 1 | GND | GND (or COM / ACM) |
| 2 | A+ | A+ (or 485+ / RS+ / D+) |
| 3 | B− | B− (or 485- / RS- / D-) |

For reference, the pins behind it (nothing to wire, listed for anyone building their
own board or probing one): TX `GP24`, RX `GP25`, DE/RE `GP26`.

The same thing as a picture, board to VFD:

```
A  ────────────► A+  (or 485+ / RS+ / D+)
B  ────────────► B−  (or 485- / RS- / D-)
GND ───────────► GND (or COM / ACM)   ← do NOT skip this
```

Three rules that account for most "it does not talk" cases:

1. **A/B are a pair, not interchangeable with a swap of convenience.** If nothing
   answers, swapping A and B is the first thing to try — it costs nothing.
2. **Share the ground.** A differential pair still needs a common reference. A
   missing GND gives intermittent, weather-dependent behaviour, which is worse
   than a clean failure.
3. **One twisted pair, away from motor cables.** If the run is long (> 10 m) or the
   bus has several devices, terminate the far end with 120 Ω.

---

## 2. Pick the driver in the firmware

The shipped firmware has all VFD protocols compiled in; you select one at runtime:

| Setting | Meaning |
|---|---|
| `$395` | Spindle type — pick the driver that matches your VFD |
| `$374` | Modbus baud rate: `0`=2400 `1`=4800 `2`=9600 `3`=19200 `4`=38400 `5`=115200. **Default `3` (19200).** Must equal the rate set in the VFD |
| `$476` | Modbus address of the VFD bound to spindle 1 (must match the address set in the VFD), default `1` |
| `$461` | RPM ↔ Hz factor (only used by drivers that need it) |

> ### ⚠️ Why `$476` and not `$460`
> Most grblHAL documentation names `$460` for the VFD's Modbus address, and on builds
> carrying a single spindle that is correct. The shipped RectaBot firmware compiles in
> every VFD protocol (`N_SPINDLE=8`), which puts grblHAL into its multi-spindle branch:
> `$460` stays registered but **hidden**, and the address you edit is **`$476`** —
> "Spindle 1 ModBus address" (`spindle/vfd/spindle.c`). Both write the same value, so
> `$460=…` still takes; it simply never shows up in `$ES` or in RectaControl's settings
> list, which reads like a broken firmware when it is not.
>
> If you ever run more than one VFD: `$477`, `$478`, `$479` address spindles 2, 3 and 4.
>
> `$476` **only appears once `$395` names a VFD driver and the board has been reset** —
> the setting is gated on the bound spindle actually being a VFD. Its absence before
> that point is expected, not a fault.

`$395` takes effect **after a board reset**. Two drivers cover the Huanyang family:

- **`Huanyang v1`** — the original HY protocol (HY01/HY02/HY03 series, `PD` parameters)
- **`Huanyang P2A`** — the newer P2A generation

Ask the board itself rather than trusting a table — **`$SPINDLESH`** enumerates what
this firmware actually carries, with the id `$395` expects. On the shipped build:

| `$395` | Driver |
|---|---|
| `0` | PWM (analog 0-10 V, the default) |
| `1` | Huanyang v1 |
| `2` | Huanyang P2A |
| `3` | Durapulse GS20 |
| `4` | Yalang YS620 (the drive is sold as YL620-A; the firmware spells it YS620) |
| `5` | MODVFD (generic Modbus) |
| `6` | H-100 |
| `7` | Nowforever |

In RectaControl: **Settings → Spindle & laser → Spindle type**, then reset the board.
`$I` lists every registered spindle, so you can confirm the driver came up.

---

## 3. The four registers grblHAL reads from the VFD

> **Huanyang v1 only.** The Yalang YL620-A and Durapulse GS20 drivers do not read
> the speed range from the drive; they convert with the setting `$461` instead, and
> the YL620-A takes its range from `$30`/`$31` — see §4a.

This is the part that surprises people. With the Huanyang v1 driver, the controller
**does not** take the speed range from its own settings — it interrogates the VFD at
startup (`spindle/vfd/huanyang.c`):

| Register | Read as | Used for |
|---|---|---|
| **PD144** | rated RPM at 50 Hz | converting every RPM command into Hz |
| **PD005** | max output frequency | the machine's maximum RPM |
| **PD011** | frequency lower limit | the machine's minimum RPM |
| **PD142** | rated motor current | spindle load calculation |

The conversion is `Hz × 10 = RPM × 5000 / PD144`.

> ### ⚠️ The PD144 trap
> If PD144 is left at its factory value (often `1440`, from a 4-pole industrial
> motor), **every commanded speed is wrong**. On a 24 000 RPM spindle, asking for
> 24 000 computes 833 Hz, PD005 clips that to 400 Hz, and the spindle simply runs
> flat out no matter what you command. If that happens, the sender is not at fault
> — PD144 is. (If the read fails entirely the driver falls back to 3000.)

---

## 4. Parameter set — worked example (Huanyang)

This section and §3 are for **Huanyang** drives (`$395=1`). For a Yalang YL620-A go
to §4a.

Machine used for this example: **Huanyang HY03D023B** VFD (3.0 kW, 230 V input)
driving a **2.2 kW / 8 A / 24 000 RPM / 400 Hz** spindle.

### Motor block — from the spindle's nameplate, not the VFD's rating

| Register | Value | Why |
|---|---|---|
| `PD141` | `220` | rated motor voltage |
| `PD142` | `8.0` | rated motor **current** |
| `PD143` | `2` | poles — 24 000 RPM ÷ 400 Hz × 60 → 2-pole |
| `PD144` | `3000` | RPM at 50 Hz = 24 000 ÷ 400 × 50 |

> **Oversized VFD?** Fine, and often sensible — a 3.0 kW drive on a 2.2 kW spindle
> runs cooler and has headroom. But `PD142` must be the **motor's** 8 A, never the
> drive's rating: that number is what protects the spindle from overload, and what
> the load display is scaled against.

### Frequency and voltage block

| Register | Value | Why |
|---|---|---|
| `PD004` | `400` | base frequency |
| `PD005` | `400` | max output frequency → 24 000 RPM |
| `PD011` | `100` | lower limit → 6 000 RPM (see note) |
| `PD008` | `220` | max output voltage |
| `PD014` | `10`–`15` | acceleration time, seconds |
| `PD015` | `10`–`15` | deceleration time, seconds |

> **Why a 6 000 RPM floor:** on an **air-cooled** spindle the fan sits on the shaft,
> so running at a few hundred RPM to "take it easy" leaves it with almost no cooling
> — the opposite of gentle. A **water-cooled** spindle (the `GDZ` families) is cooled
> by the pump regardless of speed, so the floor there is not about heat but about
> torque: a V/f drive with no vector control gets weak and stall-prone down low.
>
> Either way a floor is worth having — it stops a stray `S1000` in someone else's
> g-code from bogging the spindle down mid-cut. Set it in the VFD and grblHAL
> inherits it; `100` Hz (6 000 RPM here) suits general work, and going lower is
> reasonable only if you actually run large-diameter cutters.

### Communication block

| Register | Meaning |
|---|---|
| `PD001` | run command source → RS-485 |
| `PD002` | frequency source → RS-485 |
| `PD163` | slave address (match `$476`) |
| `PD164` | baud rate |
| `PD165` | data format (8N1, RTU) |

The numeric codes for `PD164`/`PD165` differ between Huanyang revisions and even
between manuals for the same model. **If you already run a working Huanyang on this
bus, read its values off the panel and copy them** — a proven set beats a table.
Otherwise follow the manual that came with your unit.

---

## 4a. Yalang YL620-A (`$395=4`, shown as YS620 in the firmware)

The drive's parameters are `Pnn.mm`, not `PDxxx`. The firmware source
(`spindle/vfd/yl620.c`) asks for these, set from the VFD's panel:

| Parameter | Value | Meaning |
|---|---|---|
| `P00.00` | `400.00` Hz | main frequency — the spindle's rated frequency |
| `P00.01` | `3` | command source = RS-485 |
| `P03.00` | `3` | RS-485 baud rate = 9600 |
| `P03.01` | `1` | slave address (match `$476`) |
| `P03.02` | `2` | RS-485 protocol (Modbus RTU) |
| `P03.08` | `100.0` Hz | frequency lower limit (see the note in §4 on a speed floor) |

On top of that, set the motor block (rated voltage, current, frequency, poles) from
the spindle's nameplate, as in §4.

**The baud rate must agree on both ends.** The board's default is 19200 and the value
above is 9600, so one of them has to change: either `$374=2` on the board (9600), or
the matching code in `P03.00`. The codes of `P03.00` are the manufacturer's; if the
manual that came with your drive disagrees with the table above, the manual wins.

**Speed is set by `$461`, not read from the drive.** Unlike Huanyang, the YL620
driver cannot ask the VFD for its range. Every `S` word becomes a frequency by

```
Hz = RPM / $461
```

so `$461` is the spindle's **RPM per Hz** (the default is `60`, right for a 2-pole,
24 000 RPM / 400 Hz spindle). Work it out from the nameplate: `$461 = rated RPM ÷
rated Hz`. A wrong value runs the spindle at the wrong speed, the same failure as the
PD144 trap in §3; and the RPM the sender displays is scaled by the same number, so
it will agree with the command and tell you nothing.
`$461` is shown only once `$395=4` is set and the board has been reset.

**The range is `$31`…`$30`, and the factory `$30` is 1000.** The driver does not lock
a range of its own, so the controller gives it the general spindle limits when it
starts: `$30` is the maximum RPM, `$31` the minimum. Left at the factory `$30=1000`,
`$SPINDLESH` reports `0.0,1000.0` and every `S` word above 1000 is cut down to 1000,
which goes out as about 17 Hz — and nothing reports an error. Set both from the
nameplate and restart the board:

```
$30=24000   ; spindle maximum RPM
$31=6000    ; minimum RPM — keep it in step with P03.08 (100 Hz × $461)
```

After the restart `$SPINDLESH` reads `6000.0,24000.0`. Measured on a 3-axis board
against a stand-in drive on CN32: `M3 S12000` goes out as `01 06 20 01 07 D0`
(200.0 Hz) and the reported speed settles at 12000.

---

## 5. Commissioning order

Do it in this order; each step is checkable on its own.

1. **Power off.** Wire A/B/GND. Leave the spindle unmounted or the collet empty.
2. Program the VFD: motor block → frequency block → communication block last.
   (Communication last, so you are not fighting a half-configured drive over a bus.)
3. Set `$395` to the matching driver, then **reset the board**. `$476` (the VFD's
   Modbus address) becomes visible only after that reset — set it then, unless the
   VFD is already on the default address `1`.
4. Send `$I` — the driver must be listed. No entry means `$395` did not take, or the
   board was not reset.
5. Send **`$SPINDLESH`** and read the trailing `rpm_min,rpm_max` field of the active
   spindle. If it reflects your spindle, the controller is talking to the VFD and
   reading its registers — that is the moment the bus is proven.

   > Do **not** look for this in `$$`. `$30`/`$31` are the PWM spindle's own settings
   > and stay whatever you typed; a VFD's range lands in the spindle HAL
   > (`grbl/spindle_control.c`), which only `$SPINDLESH` reports.
   >
   > **YL620-A is the exception.** Its range *is* `$31`…`$30` (§4a), so the field
   > proves nothing about the bus. What proves it there is the board coming up
   > without `ALARM:19` once `$395=4` is set: the driver writes to the drive at
   > start-up and raises that alarm when nothing answers.

6. Command a low speed (e.g. `M3 S6000`), watch the reported RPM settle at the
   commanded value, then `M5`. Only then fit a tool.
7. Set **`$340`** (spindle at-speed tolerance) to about `5` percent.

   > ### ⚠️ Why `$340=0` breaks the first cut
   > A Modbus VFD reports its real speed back, so grblHAL can wait for the spindle to
   > actually reach the commanded RPM before running the next block. That wait is
   > enabled **only** when `$340 > 0` (`spindle_control.c`: `at_speed_enabled =
   > at_speed_tolerance > 0.0f`). Left at the default `0`, `M3 S24000` returns
   > immediately and the machine starts cutting while the spindle is still spinning
   > up — which a VFD spindle can take several seconds to finish.
   >
   > `$394` (spindle on delay) solves the same problem with a fixed wait, but it waits
   > the same amount whether the spindle needs it or not. With a VFD, `$340` is the
   > better tool: it waits exactly as long as the drive says it needs.

### Doing steps 2-7 with no motor connected

Recommended, in fact — settle the parameters and the bus while nothing can spin.

Everything above works with the VFD's **U/V/W empty**: parameters are set from the
panel, and the RPM range grblHAL reads comes from the drive's own registers, not from
the motor. Even a brief `M3 S6000` is meaningful — the RPM the sender displays is the
drive's output frequency, so the whole command path is proven. Only the current
reading stays at zero.

Two things to respect:

- **Insulate the U/V/W leads** if they are already in the terminals. They carry full
  output voltage the moment the drive runs.
- **Before wiring the motor afterwards: kill mains and wait for the DC bus to
  discharge.** The bus capacitors hold a dangerous voltage after the drive is
  switched off — wait for the display to go dark, then several minutes more (if the
  unit has a DC-bus LED, wait for it to go out). This applies every time the spindle
  is rewired, not just during commissioning.

Some drives detect **output phase loss** and fault when run with no motor. On the
cheap V/f Huanyang units this is usually absent, but if a `PHL`/`OPL`-type code
appears, it is expected behaviour — skip the spin test and connect the motor.

If the panel refuses to accept a parameter edit, the drive's parameter lock is set;
check which register that is in the manual for your revision.

---

## 6. Troubleshooting

| Symptom | Cause worth checking first |
|---|---|
| `ALARM:19` (Modbus exception) | wiring: A/B swapped, no shared GND, VFD not powered; then address / baud mismatch (`$476`, `$374`) |
| Spindle always runs at max | Huanyang: `PD144` (see the trap above). YL620: `$461` |
| Reported RPM is a fixed multiple of the commanded one | Huanyang: `PD144` again — the ratio tells you the factor. YL620: `$461` |
| Driver not listed in `$I` | `$395` not set, or the board was not reset afterwards |
| Works, then drops out under load | ground/shielding: route the RS-485 pair away from motor cables, terminate 120 Ω |
| `M3` turns the spindle the wrong way | swap any two motor phases (see below) |
| Spindle will not go below some RPM | that is `PD011`, working as intended |

**Bus timing note:** Huanyang drives have been measured failing to answer when the
silent period between messages is under 6 ms. The firmware already applies longer
silence timeouts per baud rate for this family, so a Huanyang that does not respond
is a wiring or parameter problem, not a timing one.

### Spindle turns the wrong way

Swap **any two of the three motor phases** at the drive's `U`/`V`/`W` terminals; the
third stays put. That is the whole fix — a three-phase motor reverses on any swapped
pair. Then re-check that `M3` is clockwise seen from above and `M4` counter-clockwise.

There is no setting for this on a Modbus spindle. `$16` ("invert spindle signals")
acts on the **PWM** spindle's output pins (`settings.pwm_spindle.invert`), while a VFD
driver sends direction as a command on the bus — the Huanyang driver writes `0x11` for
CCW and `0x01` for CW, and nothing inverts it.

> Power down, wait for the display to go dark **and several minutes more**, and measure
> the DC bus at `P/+` and `N/−` before opening the terminal cover. See §5.

---

## 7. Safety

- **E-stop must cut the spindle in hardware.** A Modbus stop is a message; a message
  can be lost. The E-stop chain has to drop the VFD's own enable or its supply, not
  rely on the bus. This is not a redundancy nicety — it is the only stop that works
  when the software is the thing that failed.
- **Direction changes only at standstill.** Reversing a 24 000 RPM spindle through
  zero stresses bearings and the drive; command `M5`, let it coast down, then start
  the other way.
- The spindle's own cooling (air or water) must be running before you cut. A Modbus
  link tells you the VFD is happy, not that the water pump is.
