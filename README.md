# 8HP E-Series XDF (ZB 8646496)

TunerPro definition for the ZF **8HP** transmission calibration used in **native 8HP swaps on E-series cars** (E8x / E9x / E6x). It is built around the E70 8HP calibration, **ZB 8646496**.

**Current version: `8hpe_cali_v4.xdf`**

## What's in it

- **1,084 tables in plain groups**, each with a readable name and a short description when you hover over it.
- **3 optional patches:** Start in 2nd, True manual and Disable auto-park.
- **Wheel circumference** as a normal editable value, which the TCU needs to learn the right axle ratio ([see below](#wheel-circumference-radumfang)).
- **A list of the maps stage 3 touches**, so you can find them and tune them yourself. It shows *which* maps, not what a tune changes in them.

| Group | Tables | What you find there |
|---|---|---|
| Patches | 3 patches | One-click changes, see below |
| Maps stage 3 touches | 55 | Shortcuts to tables that are also in the groups below |
| Vehicle and display | 4 | Wheel circumference, gear display |
| Shift points (comfort, sport, load and warm-up, not used in stock) | 92 | When it shifts, by pedal and output-shaft rpm |
| Shift strategy, RPM limits, Shift class and type | 48 | Rules and limits around the shift points |
| Upshift torque cut, fallback set and torque increase | 176 | Engine torque requests during upshifts |
| Downshift blip and torque cut | 278 | Engine torque requests during downshifts |
| Shift timing, Shift pressure | 330 | How the shift itself is carried out |
| Gear engagement | 63 | Engaging a gear from P or N, and similar |
| Adaptation | 14 | When and how fast the TCU learns |
| Torque converter clutch, Converter and torque model | 79 | Lockup schedule, slip, converter data |

The entries in "Maps stage 3 touches" have the same names as the normal tables and edit the same bytes. Change one and the other changes too.

Most of these maps come from reading the code and have **not** been tried on a car one by one. Change a little at a time.

## Requirements

- **Exactly this calibration:** ZB **8646496**, program `7641033A`, data `A8646497`, HW `7641033` (E70 8HP). Do not use the XDF on any other ZB.
- **A full 2 MB image.** The calibration sits at `0x180200`. The program area before it may read back as `FF` (blank), and that is fine. A calibration-only file (about 512 KB) will not line up.
- **TunerPro**, to open and edit the bin.
- **A flash tool.** Suggested: [8HPe Transmission Quickflash](https://www.bimmertuningtools.com/product/8hpe-transmission-quickflash/). It reads and writes exactly this 2 MB image and **corrects the checksums automatically**. With any other tool, checksums are up to you: the XDF does not correct them.
- **A backup.** Keep a known-good stock calibration ready to flash back.

## Usage

1. Open your 2 MB image in TunerPro and select the XDF.
2. Apply any patches you want **first**. Start in 2nd overwrites the 1>2 and 2>1 shift points.
3. Set the wheel circumference for your tyres.
4. Edit the maps you want to change.
5. Save as a new file, so your original read stays untouched, and flash it.
6. If you changed the wheel circumference or the diff, [reset the learned value](#after-flashing-reset-the-learned-value).

## Patches

- **Start in 2nd gear** - pulls away in 2nd and holds it at standstill. 1st can still be selected in manual mode.
- **True manual (no forced upshift)** - manual mode holds the gear to the limiter. The engine's rev limiter is then the only protection.
- **Disable auto-park when driver leaves** - for swaps where the car does not send the door message the TCU expects, which causes a door sensor fault (CF65) and an unwanted P. P at engine off is meant to stay. **Not confirmed on a car yet.** **Safety: the car can roll away if you get out without selecting P.**

TunerPro can't undo Start in 2nd or True manual, because the XDF does not store the original values for them. To go back, use your original file.

## Wheel circumference (Radumfang)

The TCU turns its output-shaft speed into vehicle speed using two numbers: the **wheel circumference** and the axle ratio. It **learns** the axle ratio while driving, by comparing its own output-shaft speed with the wheel speeds from the ABS/DSC. If the programmed circumference doesn't match the car, **the learned axle ratio comes out wrong**. That shows up as poor stop/creep behaviour and odd shift decisions. The speedometer still looks fine, so it is easy to miss.

This calibration is shared across several platforms and comes with 2249 mm, an 18" SUV size. **If your learned axle ratio does not match your real diff ratio, check this first.**

**Check it** (Tool32, SGBD `gsb233.prg`):

- `status_radumfang` → `STAT_RADUMFANG_WERT`: the programmed circumference in mm.
- `status_lernfkt` → `STAT_HA_WERT` (learned rear-axle value) and `STAT_HA_LERNFLAG`, plus the 11 measurement samples.

**Fix it:** open **Wheel circumference (Radumfang)** in the **Vehicle and display** group and enter your tyre's **rolling** circumference, *not* the geometric one:

- use the calculator: **https://theonerokutis.github.io/8hpe-xdf/**
- or the tyre maker's published dynamic rolling circumference
- or the formula: `pi x (rim_inch x 25.4 + 2 x width_mm x profile_% / 100) x 0.97`

The TCU only accepts the closest value from its fixed ratio list, so the number only needs to be within roughly -1 % / +2.5 % of the reference:

`2.00 2.35 2.47 2.56 2.65 2.81 2.93 3.08 3.15 3.23 3.38 3.46 3.64 3.73 3.91 4.10 4.27`

Do **not** use this setting to correct the speedometer. That is ABS/DSC coding, not the transmission.

## After flashing: reset the learned value

A new wheel circumference or diff ratio only takes effect once the TCU learns again. Without the reset it keeps the old value.

1. In Tool32 (`gsb233.prg`) run **`steuern_lernfkt_ruecksetzen`** with argument **`0`**. This clears the learned rear-axle value and its samples.
2. Drive above about 24 km/h for a minute or two. The TCU samples about once per second, up to 11 samples.
3. Read `status_lernfkt` again: `STAT_HA_WERT` should match your real diff ratio and `STAT_HA_LERNFLAG` should read *eingelernt*. `status_radumfang` should show the value you entered.
4. If the learned value is one step off (e.g. 3.91 instead of 3.73), multiply the circumference you entered by (real ratio ÷ learned value) and repeat.

## Found something wrong?

Open an issue with the table name and what you saw. Results from a car are the most useful, including "I changed this and nothing happened".

## Community & Support

For questions, help and general discussion about native 8HP swaps, join the Discord:

[Join the 8HP Native Swap Discord](https://discord.gg/Pj3zseKPWk)

**All information regarding the native 8HP swap is completely free. If you know someone being charged money just for this information, tell them to join the Discord instead.**

## Disclaimer

These files modify a transmission control unit's calibration. Flashing a modified calibration carries risk, up to leaving the TCU inoperable. Use them only on hardware you own or are authorized to modify. Always keep an unmodified backup of the original read, make sure checksums are correct before flashing, and have a way to flash back to stock. You are solely responsible for any use. Provided as-is, without warranty of any kind.

This is an independent project. It is not affiliated with or endorsed by BMW, ZF, TunerPro or any tuning company.

## License

[GNU GPLv3](LICENSE)
