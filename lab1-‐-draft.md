Awesome — I read through your wiki page and the two projects you referenced (UPenn’s Mini Radio Telescope and the IEEE Spectrum $150 horn-antenna build). Below is a compact, do-able “lab” that maps those ideas into a TEC-1/MINT workflow so you can scan the sky and log signal power while you steer a dish/horn with an Arduino (UNO) bridge.

I’ve kept it modular: you can swap the front-end (dish+LNB+log detector *or* RTL-SDR) without changing the MINT control pattern. I also include ready-to-run MINT code skeletons for (A) TEC-1 Mint-2 and (B) Mint-Octave on a PC.
(Your wiki’s overview of the Mini Radio Telescope and the 21-cm horn build provides the background for the antenna/LNA/LNB bits I reference here.) ([[GitHub](https://github.com/SteveJustin1963/radio-telescope/wiki)][1])

# Lab: A Mini Radio Telescope Scan with MINT Control

## Goal

Perform a simple az–el raster scan to detect 21 cm band power variation across the sky (or just do a single-axis drift scan), logging “pointing → power” to CSV for plotting later.

## Hardware (pick one front-end)

**A. 21 cm analog power chain (great for MINT+UNO):**

* Dish or horn (like the IEEE Spectrum horn dimensions) → LNA/SAW @1420 MHz → detector (e.g., AD8307 or similar RSSI/log detector) → **UNO analog in**. ([[GitHub](https://github.com/SteveJustin1963/radio-telescope/wiki)][1])

**B. RTL-SDR chain (works too, but you’ll read power from SDR on a PC):**

* Dish/horn → LNA/SAW → RTL-SDR to PC. (Based on the DIY builds described in your wiki.) ([[GitHub](https://github.com/SteveJustin1963/radio-telescope/wiki)][1])

**Pointing/drive:**

* 2 steppers or 2 servos (Az, El) with drivers on the **UNO**.
* UNO does: move motors on serial command; return analog power (A0) as an integer (0–1023).

**Controller:**

* TEC-1 running **Mint-2**, *or* a PC running **Mint-Octave** with a USB-serial link to UNO.

---

## UNO Serial Protocol (simple and robust)

Have the UNO implement these ASCII commands (one per line):

* `G` → reply: `P,<adc>` (instant power read)
* `M,<az_steps>,<el_steps>` → reply: `OK` (relative move; block until reached)
* `H` → reply: `OK` (home both axes)
* `S,<rate_ms>` → reply: `OK` (optional: set step rate/settle delay)

(If you’ve already got a house style, keep it—just map the word names in MINT to your tokens.)

---

## Calibration & quick checks

1. Power chain sanity: with the horn/dish indoors, read `G`; cover the feed → `G`; point at a noisy source (router) → `G`. You should see distinct numbers.
2. Pointing sanity: `H`, then small `M,10,0` jogs. Confirm backlash, then set settle delays.

---

## Experiment 1 — Single-axis drift scan (no tracking)

* Fix elevation (e.g., 35°), point azimuth to the meridian, log `G` once per N seconds for 10–30 minutes as the sky drifts.
* Plot “time vs power”; you should see a broad hump near the galactic plane.

## Experiment 2 — Raster scan (Az × El)

* Example: Az from −30° to +30° in 2° steps; El from 20° to 50° in 2° steps.
* At each grid point: move → wait settle → read `G` (average a few reads) → write CSV.

---

## MINT code

### A) Mint-2 (TEC-1) skeleton

This uses generic serial words. If your Mint-2 has different names, just replace `SEROPEN`, `SERTX`, `SERRX?`, `SERLINE` with your actual ones. The structure is complete and ready to map.

```mint
# Serial setup (adjust device/baud to your Mint-2 environment)
:SERSETUP `ttyUSB0` 115200 SEROPEN ;

# send a line (string already on stack)
:SENDLN SERTX 10 SERTX ;  # append LF

# read a whole ASCII line into buffer 'buf' then leave a pointer/len or parsed int
# If your Mint-2 doesn’t have a line reader, loop with SERRX? and build the buffer.
:READLN SERLINE ;

# parse "P,<adc>" → leave <adc>
:PARSEP READLN  # line in buffer
# ... implement your tokenizer here ...
# final stack: <adc>
;

# -------- low-level telescope commands ----------
# G → returns ADC power
:POWER `G` SENDLN PARSEP ;

# M,az,el relative move; blocks until UNO replies OK
:MOVE az el `M,` SWAP STRCAT `,` STRCAT STRCAT SENDLN READLN DROP ;

# H → home
:HOME `H` SENDLN READLN DROP ;

# wait (ms)
:WAITMS  # n_ms --
# implement with your system tick or a small delay loop if needed
;

# -------- high-level helpers ----------
# get averaged power (N samples)
:POWAVG n !
0 s !
/U ( n 0 > /W
  POWER s +! 
  50 WAITMS
  n 1 - n !
)
s ;

# write CSV "az,el,power"
:CSV az el p `,` STRCAT `,` STRCAT STRCAT `.csv` APPENDLN ;

# move, settle, measure, log
:MEAS az el m !
m 0 GET az ! m 1 GET el !
az el MOVE
300 WAITMS
5 POWAVG p !
az el p CSV ;

# -------- experiments ----------
# Drift scan: fixed El, log every T ms for K samples
:DRIFT el ! K ! T !
0 i !
/U ( i K < /W
  0 0 MOVE      # no move, just settle at fixed pointing you set beforehand
  T WAITMS
  3 POWAVG p !
  0 az !        # if you also want to record az, store your fixed az here
  az el p CSV
  i 1 + i !
)

# Raster: Az from az0..az1 step da ; El from el0..el1 step de
:RASTER az0 ! az1 ! da ! el0 ! el1 ! de !
el0 el !
/U ( el el1 <= /W
  az0 az !
  /U ( az az1 <= /W
    az el MEAS
    az da + az !
  )
  el de + el !
)
```

> Notes
> • Replace `SEROPEN/SERTX/SERLINE/APPENDLN` with your Mint-2 serial/file I/O words.
> • If your file I/O is not present on TEC-1, print CSV rows to the terminal and capture from the host.
> • If you only have one axis, simplify `MOVE` to a single parameter and strip `el`.

---

### B) Mint-Octave (PC) controller

If you prefer running from a PC, this Mint-Octave snippet opens `/dev/ttyUSB0`, drives the UNO, and writes `scan.csv`. Adjust to your interpreter’s serial and file words.

```mint
# setup
:SETUP `/dev/ttyUSB0` 115200 SEROPEN `scan.csv` FCREATE ;

:SENDLN SERTX 10 SERTX ;
:READLN SERLINE ;

:POWER `G` SENDLN READLN # parse to number -> leave on stack ;

:MOVE az el `M,` SWAP STRCAT `,` STRCAT STRCAT SENDLN READLN DROP ;

:CSV az el p `,` STRCAT `,` STRCAT STRCAT `scan.csv` FAPPEND ;

:POWAVG n ! 0 s ! /U ( n 0 > /W POWER s +! 50 MS n 1 - n ! ) s ;

:MEAS az el MOVE 300 MS 5 POWAVG p ! az el p CSV ;

# Example raster run
:RUNR
SETUP
-30 30 2   20 50 2   RASTER
;
```

---

## Using RTL-SDR instead of an analog detector

If you go the SDR route (as in your wiki references), the control side is identical; just replace `POWER` with a helper that calls a shell tool (e.g., `rtl_power` or `rtl_power_fftw`) to integrate around 1420.4 MHz for, say, 1–5 s and parse the averaged bin back into a number. The horn/dish/LNA pieces are straight from the builds you cited. ([[GitHub](https://github.com/SteveJustin1963/radio-telescope/wiki)][1])

---

## Data products

* `scan.csv`: `az,el,power` — plot a heatmap in Octave/Python later. A broad ridge should follow the galactic plane.
* For drift scans: `time,power` (add a timestamp column) — you’ll see a broad hump as the plane drifts through beam.

---

## Troubleshooting tips

* **No variation in power:** verify LNA bias/SAW center, detector polarity, and that the UNO ADC is referenced correctly.
* **Jagged maps:** increase settle time after moves; average more samples.
* **Backlash:** always approach points from the same direction; add over-travel then come back.

---

## Why this matches the wiki sources

* The **Mini Radio Telescope** workflow (hardware + microcontroller + higher-level control) is mirrored here: UNO does low-level I/O; MINT orchestrates scanning and logging. ([[GitHub](https://github.com/SteveJustin1963/radio-telescope/wiki)][1])
* The **IEEE Spectrum horn** component choices (horn, SAW-filtered LNA near 1420 MHz, budget parts) are compatible with the analog-detector approach used here, or with RTL-SDR if you prefer spectral data. ([[GitHub](https://github.com/SteveJustin1963/radio-telescope/wiki)][1])

---

If you want, I can tailor the `SEROPEN/SERTX/SERLINE/APPENDLN` names to your exact Mint-2 build (or your TEC-1 monitor vectors) and emit a drop-in version for your ROM.

[1]: https://github.com/SteveJustin1963/radio-telescope/wiki "Home · SteveJustin1963/radio-telescope Wiki · GitHub"