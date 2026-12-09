# Field test, 2026-12-08: first daylight run with an intact VE.Direct cable

The monitor read the MPPT correctly for about an hour of morning sun. Its Cerbo readings matched VictronConnect
and VRM. The test also captured the solar loop between the MPPT and the Nomadic D1 (see
[Solar loop](#solar-loop-with-the-nomadic-d1)).

Times are the phone's local time (PST). The Cerbo's clock shows UTC (18:11 = 10:11 PST).

## Setup

| Item | Detail |
| --- | --- |
| Vehicle | Grand Design LVT1 on Ford Transit |
| MPPT | Victron SmartSolar 150/45 (serial HQ2505HTCR6), TX port set to Normal communication |
| Cable | Intact (uncut) VE.Direct cable to the Cerbo's VE.Direct port 1, replacing the one-way cable |
| Driver | MPPT monitor, monitor only (kept out of DVCC); shows as "Generic source" on the Overview |
| 12 V battery | Two X2Power 12 V AGM chassis batteries in parallel, on the rear bus bar |
| Also running | Nomadic D1 monitor (shown as Alternator); D1 runs on its own built-in logic |
| Displays | VictronConnect (Bluetooth), VRM, Cerbo remote console on an Android tablet, Firefly panel |

## Step 1: error #67 "BMS Connection lost" (09:34 to 09:40)

The MPPT had stopped charging: 0 W, 0.0 A, solar at open-circuit voltage (31.6 V), Float, battery 13.38 V.
This is the "BMS controlled" setting left on from an earlier DVCC hookup (see PR #4). Setting **BMS controlled**
to **No** in VictronConnect cleared it.

![09:34 error #67](01-0934-error-67-bms-connection-lost.png)
![09:40 error #67, Float, 0 A](02-0940-error-67-float-0a.png)

## Step 2: charging after the reset (09:41)

The MPPT went straight to Bulk.

| Time | Solar | Battery | State |
| --- | --- | --- | --- |
| 09:41 | 28.49 V, 1.2 A, 35 W | 13.44 V, 2.40 A | Bulk |
| 09:41 | 17.66 V, 2.7 A, 47 W | 13.46 V, 3.40 A | Bulk |
| 09:41 | 24.03 V, 2.0 A, 48 W | 13.49 V, 3.80 A | Bulk |

![35 W](03-0941-after-reset-bulk-35w.png)
![47 W](04-0941-bulk-47w.png)
![48 W](05-0941-bulk-48w.png)

## Step 3: Cerbo readings compared (09:43 to 10:11)

| Time | VictronConnect | Cerbo / VRM (monitor) |
| --- | --- | --- |
| 09:43 | — | Generic source 47 W, 12.61 V, 3.7 A |
| 09:47 | — | MPPT battery 61 W, 13.34 V, 4.6 A; solar 62 W, 22.0 V; error None; max today 62 W; yield 0.02 kWh |
| 09:52 | 72 W; battery 12.66 V, 5.50 A, Bulk | — |
| 09:53 | 72 W; battery 12.63 V, 5.50 A, Bulk | — |
| 10:11 | — | Generic source 90 W, 13.48 V, 6.7 A |

Watts and amps from the monitor track VictronConnect, and the Control row shows "Monitor only".

![09:43 VRM, 47 W](06-0943-vrm-generic-source-47w-12v61.png)
![09:47 Cerbo MPPT card](07-0947-cerbo-mppt-card-monitor-only.png)
![09:47 MPPT battery card](08-0947-cerbo-mppt-battery-61w.png)
![09:47 Port check and solar card](09-0947-port-check-not-checked-solar-62w.png)
![09:52 VictronConnect](10-0952-bulk-72w-12v66.png)
![09:53 VictronConnect](11-0953-bulk-72w-12v63.png)
![10:11 VRM, 90 W](12-1011-vrm-generic-source-90w-13v48.png)

## Solar loop with the Nomadic D1

Expected before the test, and now seen in the data:

1. Solar raises the chassis batteries to about 13.5 V.
2. The D1 reads that as a charging voltage and starts boosting into the Lithionics. It cannot tell solar from
   the alternators.
3. The boost takes more power than the panel makes, so the AGMs supply the difference and their voltage drops.
4. The D1 stops, solar brings the voltage back up, and the cycle repeats.

At 09:43 (engine believed off) the D1 was boosting about 264 W while the MPPT made 47 W: roughly 18 to 20 A was
coming out of the AGMs, which had fallen to 12.61 V. By 10:11 the D1 was idle and solar had the AGMs back at
13.48 V. The Firefly panel showed "Solar charging 4 A" next to "+242 W" into the house battery, so most of that
"solar" charge actually came from the chassis batteries.

The engine was running for part of this run (the D1 tests were combined with it), so the 09:47 readings are
alternator charging, not the loop. Details are in the D1 monitor repo's field test for this date.

## Findings and follow-ups

- The intact cable works: the MPPT is identified and read normally on VE.Direct port 1.
- Reset **BMS controlled** to No after any DVCC hookup, or the MPPT stops with #67 (PR #4).
- [ ] Watch whether #67 comes back after a Cerbo restart.
- [ ] Port check card: shows "Not checked yet" on all ports when the MPPT is found normally. It should say
  "Not needed" or hide.
- [ ] Control row: "Monitor only (DVCC can't r…" is cut off on a phone; shorten the label.
- [ ] Repeat the loop test with the **engine off** for about an hour of good sun. Each time the D1 starts and
  stops boosting, note the time, chassis voltage and solar watts.
- [ ] Use those numbers for the solar-surplus boost mode in CKOCI13/Cerbo-Gx-to-Nomadic-D1-LVT1-74: limit
  boost to the MPPT's measured watts minus a margin, only boost above a minimum solar level, and stop if the
  chassis batteries fall below a set voltage.
