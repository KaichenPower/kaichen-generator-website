---
title: "Why a Diesel Generator Speed or Frequency Fluctuates (Hunting): Fuel Supply, Governor and Actuator Checks"
date: "2026-12-18"
excerpt: "When the frequency needle swings up and down and the engine surges or hunts, the problem usually sits on the engine speed-control side rather than the alternator. This guide separates fuel-supply faults from governor and actuator faults, lists the checks in site order, and explains how unstable speed affects the connected load."
image: "/images/blog/generator-speed-frequency-hunting.jpg"
---

![Open-frame Cummins diesel generator set in a factory yard, showing the engine, radiator, alternator and control panel](/images/blog/generator-speed-frequency-hunting.jpg)

On a healthy standby generator the frequency holds steady at 50 Hz (1500 rpm for a four-pole set), and the voltage and current needles move calmly. A different picture appears when the frequency swings up and down, the engine surges, and the set starts hunting or cycling: the needle moves back and forth, exhaust smoke changes with the pulse, and contactors or relays may chatter under the fluctuation. This guide follows the after-sales Q&A and load-bank practice recorded at our Yangzhou factory. It focuses on the engine speed-control side, and separates fuel-supply faults from governor and actuator faults rather than treating the whole set as one unknown.

## 1. What unstable speed or frequency looks like

Speed instability shows up first on the controller's frequency display, then on the connected load.

- **Frequency oscillation:** the frequency needle sits above and below the setpoint repeatedly instead of holding 50 Hz. The corresponding engine speed hunts around 1500 rpm. On a 60 Hz set the reference speed is 1800 rpm.
- **Surge and smoke:** the engine pulses, exhaust colour shifts with each pulse, and the unit does not settle to a steady idle or load speed.
- **Load-side signs:** lights flicker, motors and contactors react to the fluctuation, and voltage and frequency move together when the engine is short of speed control.

It helps to split the two sides early. A voltage that sags or collapses under load points toward the alternator or the AVR, reviewed in the [starts but does not transfer power guide](/blog/diesel-generator-starts-but-does-not-transfer-power-ats-breaker-and-avr-checks/). A frequency that oscillates while voltage is roughly present points toward the engine speed-control side covered here. If the engine will not crank at all, the [won't-start troubleshooting guide](/blog/why-your-diesel-generator-won-t-start-7-common-causes-and-fixes/) is the separate starting-fault check.

## 2. First check: the fuel supply

An uneven fuel supply is a common starting point for hunting, because the engine can only hold a steady speed when fuel reaches the cylinders at a consistent rate.

- **Clogged fuel filter or water separator:** a restricted filter starves the engine intermittently, and a separator holding collected water lets fuel arrive unevenly. If the separator needs draining every day or the fuel shows water, the symptoms and cleaning steps are covered in the [water in diesel fuel guide](/blog/water-in-diesel-generator-fuel-symptoms-sources-and-how-to-keep-the-fuel-system-clean/).
- **Poor fuel quality:** off-spec fuel, contamination or mixed grades can cause irregular combustion and unstable speed.
- **Air or water in the fuel line:** an air bubble or trapped moisture makes the fuel delivery intermittent, so the speed loosens and tightens with each pulse.

Site checks in this order: replace the fuel filter, drain and inspect the water separator, bleed air from the line and trace any loose connector or seal, and confirm the fuel in use matches the engine specification.

## 3. Governor and speed-control checks

Once the fuel side is ruled out, the speed-control system is the next place to inspect.

- **Mechanical governor linkage:** on a mechanical control, a loose throttle rod, worn linkage or excess free play means the governor cannot follow the engine load quickly enough.
- **Electronic governor settings:** an electronic speed controller set incorrectly, drifted out of calibration or losing control can produce a rising-and-falling speed signal.
- **Actuator and connecting rod:** the throttle actuator may stick, and its connecting rod may be bent or worn, so the fuel rack does not move smoothly through its range.

Inspect the throttle rod and linkage for tightness and free play, verify the electronic governor parameters against the control scheme supplied with the set, and check that the actuator moves smoothly without a jam or a step in its travel.

## 4. Load-side influence on speed

The load also affects how the governor has to work.

- **Rapid load swings:** large motor starts and repeated load impacts pull the speed down and let it recover, forcing the governor to correct over and over. If the set trips or drops power only after the load comes on, capacity and motor-starting checks are reviewed in the [trips and power-loss guide](/blog/why-a-diesel-generator-trips-or-drops-power-under-load-capacity-fuel-supply-and-motor-starting-checks/).
- **Long-term low-load running:** carbon build-up and wet stacking from prolonged light loading can make combustion unstable, which shows up as rough running and uneven speed. The causes and load-bank practice are covered in the [underloading and wet-stacking guide](/blog/why-a-diesel-generator-should-not-run-on-very-low-load-underloading-wet-stacking-and-load-bank-practice/).

## 5. Recommended site check sequence

Working from the most common and easiest to reach toward the engine control:

1. **Record the observation:** note the frequency swing and speed range, whether the fault appears on load or at idle, and any controller alarm code shown on the display.
2. **Fuel supply:** change the fuel filter, drain the separator, bleed the line and check fuel quality.
3. **Mechanical linkage:** tighten and check the throttle rod and governor linkage for wear and free play.
4. **Governor and actuator:** verify electronic governor parameters and inspect the actuator for sticking, bent rod or uneven travel.
5. **Load and duty:** review the load profile and whether the set has been running too lightly for long periods.

## 6. Factory-side verification

Our Yangzhou factory tests each exported set under load on a 2 MW digital load bank, checking voltage, frequency, oil pressure, coolant temperature and protection functions across the load range before shipment. Governor parameters are set to the agreed control scheme during factory testing. On site, the commissioning engineer should verify steady-state frequency and the recovery after a load step where conditions allow, rather than judging the set by idle speed alone. Routine engine-side checks for each monthly visit are listed in our [maintenance checklist](/blog/generator-maintenance-checklist-12-tasks-every-site-should-do-monthly/).

## Send us your speed and frequency observations

If your generator's frequency swings up and down, the engine surges or hunts, or the controller raises a speed or frequency alarm, send us the hour-meter reading, the controller model and displayed message, the frequency and speed swing range, the condition of the fuel filter and separator, and whether the fault appears only under load. Our engineering team can help judge whether the issue sits in the fuel supply, the governor or the actuator, and confirm the correct settings and replacement parts for your installation.

[Get a Quote](/contact)
