# LSX Tuning Lab
<p>
  <img src="main_screenshot.png?v=2" width="500" alt="Main View">
</p>

## About LSX Tuning Lab

LSX Tuning Lab is a free, independently developed ECU calibration editor featuring a modern, familiar tuning interface.

<br>

Supports any .xdf file and .bin combo, but primarily uses official cleaned definitions/os packages (.ctd) for various ECUs like the 

GM Gen3 P01/P59 platform. 
<details>
<summary>Goals</summary>
Our main goal was a simple:
a .bin 'tune' calibration editor and datalogger built for editing, comparing, our (non-encrypted) packaged file format `.ctd` tune files and logger `.lab` datalogs.
  
Our overall objective is to provide an accessible tuning platform supporting factory operating systems, enhanced factory-style operating systems, no licensing or 'credit costs', all 100% free as a community driven project to make more ecu's defined and compatible with our simple ecosystem and having never seen before features and systems like our standalone custom operating system, **ScorpionOS**.
</details>

## LSX Tuning Lab Features

<br><br>

<details>
<summary><strong>Click to view LSX Tuning Lab Feature List</strong></summary>

| Category | Feature | Details |
| :--- | :--- | :--- |
| **Table & Calibration Editor** | **Fast Table Editing & Hotkeys** | Multi-cell selection, keyboard shortcuts (`Ctrl+C`, `Ctrl+V`, `Ctrl+Z`, `S (Smooth)`, `F (Interpolate)`, plus quick math and smoothing), and right-click context menus with Paste Special (Add, Subtract, Multiply by %, Average) |
| | **2D & 3D Interactive Charts** | Docked side-by-side 2D line and 3D surface charts that update in real time as you edit cells |
| | **Axis & View Controls** | Toggle inverted table views, copy axis labels, and view parameter min/max limits directly in the editor |
| | **Calibration Presets** | Built-in dropdown presets with one-click Apply for quickly configuring common hardware setups |
| **Units & Tools** | **Global Unit Preferences** | Click any unit label to cycle units on the fly; preferred units are remembered globally across files while always saving back in native calibration units |
| | **Unit Converter & Unit Switcher** | Built-in standalone Unit Converter tool and a global Unit Switcher to update default display units across all tables and axes |
| | **Gear Ratio & Tire Size Tool** | Built-in tire height calculator with automatic ratio scaling and optional shift table rescaling |
| **Compare & Tune History** | **Side-by-Side File Compare** | Open any second `.ctd` file to highlight differences, view a read-only difference delta table, toggle between base and compare views, or right-click to copy values from the compare file |
| | **Built-In Tune History** | Tracks saved edits against the read-only base calibration and lets you load any historical save point directly as a compare file |
| **Logger & Overlay** | **OBD-II Datalogger (`.lab`)** | Connects to real J2534 or ELM327 USB interfaces with customizable channel presets, zoomable multi-trace charts, seek bar, real-time playback, and a raw serial console |
| | **Live & Playback Logger Overlay** | Displays a live tracking dot and trailing history path directly on top of open 2D/3D tables using either live data or the current playback cursor |
| **File & Workflow Support** | **XDF + BIN Importer** | Convert standard or password-protected `.xdf` definitions and `.bin` files directly into `.ctd` tune files with automatic category layout |
| | **Build-a-Tune Wizard** | Guided multi-step setup wizard for generating a baseline tune from common vehicle configurations (when supported by the loaded OS) |
| | **Dark & Light Themes** | Switchable Dark and Light UI themes, tabbed workspace continuity, recent file lists, and automatic checksum handling on binary export |

</details>

<br><br>
<br>

## Supported Operating Systems

### Factory Operating Systems

| OS ID | ECU | Availability |
|---|---|---|
| 12587603 | P59 | Included |

### Custom Operating Systems

| Operating System | ECU | Availability |
|---|---|---|
| ScorpionOS (990600xx) | P59 (Intel/AMD both supported) | Patreon |

Additional official operating systems are planned for future releases.
(gen3, gen4...etc)

## ScorpionOS

ScorpionOS is an independently developed GEN3 LS based custom ECU operating system designed to run on the GM P59 platform and unlock the potential of the hardware without the unnecessary complexity of traditional factory operating systems, inspired by aftermarket ecu's like Holley Terminator, Haltech, MS...etc
<br>

(`24x` crank / `1x` cam, compatible with both Intel `28F800B` and AMD `AM29F800BB` flash chips).
<br>

Built around performance, simplicity, and flexibility, ScorpionOS aims to deliver an extensive range of advanced features, including:

- 1–4 Bar Speed Density & Flex Fuel Support
- Dual Wideband Closed-Loop Control & VE Self-Learning
- CO₂ Boost Control, Boost-by-Time & Switchable Boost Presets
- 2-Step Launch Control, Boost Builder & Rolling Anti-Lag
- Advanced Engine Safeties & Fail-Safe Strategies
- 4L60E, 4L80E, Transbrake Bump & Air Shifter Control
- Fully Configurable Inputs, Outputs & Programmable PWM Control
- Custom 0–5V Sensor Inputs & Programmable Calibration Curves

### ...and so much more, full detailed feature list below: ###

<br>

<details>
<summary><strong>How to flash</strong></summary>

- Step 1. is __always backup__ your original non modified .bin file before doing anything!


- Step 2. Export as a .bin and use your preferred flashing software/tool like PcmHammer to flash.
or LSX Tuning Studio can download and use a 'headless' version of PcmHammer called PcmHammerCMD
This lets you do all the flashing and read from inside LSX Tuning Studio, and removes that 1 extra step.

- Step 3. With Custom OS always write entire "Full (Clone) Flash" (PcmHammer will check all segments and only write the needed segments)

(First write can take 4-5 minutes in with a 4x supported interface, following writes can take only 20 to 90 seconds)

Note: Writing a .bin can fail, its rare to brick a PCM usually you can just attempt again and it will write on the 2nd or 3rd attempt.
We are however not responsible if it does brick your PCM, follow the correct usage rules for PcmHammer, good power supply, a proven OBD interface
like the OBDX Pro (GT or VX).

- Step 4. _Start'er up and do a burnout! (or not, we are not responsible for any burnt rubber and or tire markings.)_

<br>

Note:
For the alpha and beta versions of LSX Tuning Studio I would recommend manually using PcmHammer to avoid problems during the flash process.
PcmHammerCMD is still experimental, so use this function at your own risk.

<br>

Our custom upgraded stock OS's have custom patches applied to no longer require 'segment' swaps to enable features.

Example on ScorpionOS:
4L80, EFAN, Flex Fuel...etc OS type features does not require convoluted segment swaps and headaches, just turn on the feature, flash, and it works.

You can replace any stock OS and flash ScorpionOS on any P59 and it will work, DBW should work with any TAC module, however the TAC module requires the correct model/year of pedal connected to it.
Is your P59 missing an IAC driver chip? 
but you want DBC? 
You can rewire your EVAP valve on your intake to softly stabilize idle without needing IAC.

</details>


<br><br>
(Note: ScorpionOS is actively under development. Access, development updates, and work-in-progress reports are available through Patreon support. Some listed features may be planned, not fully working or experimental.)
<br>

## ScorpionOS v0.1 (`990600xx`) Full Feature List

<details>
<summary><strong>Airflow, Fueling &amp; Ignition</strong></summary>

| Category | Feature | Details |
| :--- | :--- | :--- |
| **Airflow & Fueling** | **Multi-Bar Speed Density** | Selectable **1-Bar, 2-Bar, 3-Bar, or 4-Bar** high-resolution MAP table resolution with automatic active table switching |
| | **MAP Sensor Calibration** | Supports both **Linear / Offset** (25+ built-in GM, Bosch, Mopar, Holley & Lowdoller presets) and **0-5V custom curve** calibration |
| | **Target AFR & Power Enrichment (PE)** | Base Target AFR table arbitrated with PE (always selects the richer target when PE is active) |
| | **Closed-Loop Wideband & Self-Learn** | Single Shared or **Dual Independent** wideband control with separate WB1 / WB2 0-5V calibrations, warmup delay + 5s buffer, and persistent VE self-learning |
| | **Simple Stock O2 Closed-Loop** | Optional simplified front Bank 1 / Bank 2 narrowband O2 short-term fuel trim system with per-injector bank assignment (no rear O2s) |
| | **Flex Fuel (E85)** | Native GM ethanol content sensor support driving Stoich AFR, Spark, and Flex Boost |
| | **Injector Modeling & EOI** | Built-in injector presets (Gen 3, Gen 4, Flex Fuel, Bosch 210, etc.), Individual Cylinder Fuel Trim, and **Simple** or **Advanced 3D (RPM vs MAP)** EOI Boundary |
| | **DFCO & Enrichment** | Deceleration Fuel Cut-Off (with optional static DFCO Spark), Cranking, Warmup (WUE), Afterstart (ASE), and Accel Enrichment (AE) |
| **Ignition & Knock** | **Multi-Bar Spark Tables** | High-resolution Main Base Spark tables matched to the selected MAP Bar resolution, plus Individual Cylinder Spark Trim |
| | **Spark Retard & Shift Retard** | Dedicated Retard tables including **Transmission Shift Retard** with configurable Pre-Start RPM and After-Shift Stay-On Timer |
| | **Simple Knock Retard (KR)** | Dual knock-sensor monitoring with a **3D Sensitivity % (MAP vs RPM)** table for desensitizing under boost |

</details>

<details>
<summary><strong>Boost Control, Launch &amp; Engine Safeties</strong></summary>

| Category | Feature | Details |
| :--- | :--- | :--- |
| **Boost Control** | **1-Solenoid & 2-Solenoid Control** | Supports 3-port MAC (1-solenoid) or CO2 / Dual-Solenoid (Boost+ Fill / Boost- Vent) with dome pressure feedback and duty clamps |
| | **Boost vs. Time & Presets** | Boost Target vs. Time, **Switchable Boost Preset Tables** (1-5 presets cycled via digital input with Check Engine Light blink confirmation), and **Scramble Boost** |
| | **Launch / 2-Step Boost** | Dedicated Launch Boost Target PSI while on the 2-step |
| **Launch, Rev Limit & Safeties** | **Multi-Mode Rev Limiter** | Selectable **Fuel**, **Spark**, **Fuel + Spark**, or **Throttle (DBW)** rev limit control |
| | **2-Step Launch & Boost Builder** | Configurable 2-step cut strategy + **Boost Builder** (BB Launch Spark & Fuel Adder activating above a configurable Boost Builder Start PSI) |
| | **Rolling Anti-Lag** | Dedicated digital input for rolling anti-lag activation |
| | **Engine Safeties** | **Lean AFR**, **Overboost 1 & 2**, **Low Fuel Pressure**, **Low Oil Pressure**, and **Methanol Fail-Safe** - each with configurable trigger delay timer and selectable action (including *Revert to Wastegate* and *Force AUX2 Disabled*) |

</details>

<details>
<summary><strong>Throttle, Transmission, I/O &amp; Logging</strong></summary>

| Category | Feature | Details |
| :--- | :--- | :--- |
| **Throttle & Idle** | **DBW & DBC Support** | Full Drive-by-Wire (TAC) support and Drive-by-Cable (DBC) support |
| | **DBC Idle Control** | Supports both native 4-phase IAC stepper drivers and **[NO IAC CHIP]** P59s via PWM bypass valve (e.g., EVAP purge valve) |
| **Transmission** | **4L60E, 4L80E & Manual/TH400** | Built-in transmission type selection (4L80E mode drops 3-2 solenoid / ISS requirements), Desired Shift Time tables, and 2nd/3rd/4th TCC lockup |
| | **Trans Brake & Bump** | Dedicated Trans Brake input, **Trans Brake Bump** input with adjustable release duration (`0-1s`), and fast SSR or relay output pin selection |
| | **Air Shifter** | Manual / TH400 Air Shifter control (**WOT RPM** or **RPM + VSS**) with configurable solenoid activation time |
| **I/O, Sensors & System** | **Configurable Pinmap & Conflict Checks** | Assignable 0-5V analog inputs (WB1, WB2, Fuel, Oil, Dome Pressure), digital switch inputs (Direct GND or Class 2), and PWM/Relay outputs with live pin-conflict detection |
| | **AUX 1 & AUX 2 Outputs** | Programmable window switches (Min RPM/TPS) or **3D PWM Duty Cycle (RPM vs MAP)** tables when assigned to a PWM pin |
| | **Cooling Fans & Alternator** | Dual cooling fan control and configurable alternator charging management |
| | **VATS, VIN & Diagnostics** | VATS disable, in-app VIN editing, automatic disable of unused emissions DTCs, and custom OBD-II DTCs (e.g., wideband fault detection) |
| **Live OBD-II Logging** | **Custom Mode $22 PIDs** | Logs all standard SAE PIDs plus custom ScorpionOS channels: WB1/WB2 AFR, Fuel/Oil/Dome PSI, Boost PSI, and all custom **Inputs & Outputs (0-100%)** |

</details>


---------

**File Support**

LSX Tuning Lab supports the following file formats:

**.bin** - Import and Export factory or custom ECU binary files for calibration editing.

**.xdf** - Import existing TunerPro definition files, re-organize them and auto-convert them to a compatible .ctd package file.

**.ctd** - Native custom tuning definition package files, un-encrypted, can contain original .bin, modified .bin, all edit history, custom OS functions and patches..etc

**.lab** - Log file for the built in logger.

XDF import support allows users to leverage existing community-created or independently developed definitions while benefiting from LSX Tuning Lab's organized, familiar calibration interface for easier editing.

Compatibility and parameter accuracy may vary depending on the auto imported definition file and will most of the times require manual organization for a better experience.

## Downloads

The latest version of LSX Tuning Lab is available under the **Releases** section of this repository.

LSX Tuning Lab is completely free for personal and professional use. 
No tuning credits, subscriptions, or software activation required.

## More Screenshots

<br>

<details>
  <summary><strong>VIEW ALL SCREENSHOTS</strong></summary>
  <p>
  <img src="LSXTuningLab_screenshot0.png" width="800" alt="1D Table Example">
</p>
    <p>
  <img src="LSXTuningLab_screenshot1.png" width="800" alt="Presets">
</p>
    <p>
  <img src="LSXTuningLab_screenshot2.png" width="800" alt="Live Logger Overlay">
</p>
</p>
    <p>
  <img src="popup_dtc_screenshot.png" width="400" alt="DTC Auto Update">
</p>
<p>
  <img src="logger_screenshot.png" width="800" alt="Logger">
</p>
  
</details>
<br><br>

## License & Disclaimer

LSX Tuning Lab is proprietary, closed-source freeware. This repository is intended for software distribution, documentation, and release tracking.

For lawful off-road, competition, research, and development use only.

This project is not affiliated with General Motors, HP Tuners, Holley, TunerPro, EFILive, PCM Hammer, or OBDX Pro.

See the [LICENSE](LICENSE.md) for the complete terms of use.

---

**Developed by ToxicHax - FullOctaneLabs**

A MaxTunePerformance project. Proudly tuning since 2016 in Mexico.
