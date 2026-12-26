---
title: "Generator Voltage Fluctuates or Drops Under Load: A Practical Diagnostic Order"
date: "2026-12-26"
excerpt: "Unsteady voltage on a diesel generator is usually blamed on the AVR, but the AVR is only one of seven possible causes. This guide sets out a fixed measurement order — right place to measure, frequency stamp, engine branch, excitation branch, load branch and waveform — with the tolerances that decide whether a set is actually faulty."
image: "/images/blog/generator-voltage-fluctuation.jpg"
---

![Open-type diesel generator set with engine, alternator and control cabinet on the base frame inside an assembly workshop](/images/blog/generator-voltage-fluctuation.jpg)

The complaint sounds the same every week, but it describes two different faults. Sometimes it is movement: the lamps in the workshop breathe up and down through the day, the panel meter needle never settles, and a voltage logger shows a slow wander between 388 V and 412 V on a set rated at 400 V. Sometimes it is a dip: the voltage sits perfectly at 400 V until a compressor or a welding set switches on, and then it falls for a second or two before climbing back. The first complaint is a regulation problem. The second is usually a load or an excitation reserve problem. They get confused because both are reported as "the voltage is not steady", and because both are often answered with a new AVR.

We replace fewer AVRs than customers expect. In after-sales reports from sets built at our Yangzhou factory, unsteady voltage most often ends in a loose sensing terminal, a worn brush, a fuel line taking air, an overloaded phase, or a cable run that was always too thin for the distance. An AVR swap fixes the symptom for a few days when the real fault is an intermittent terminal, which is why the same complaint comes back after the next wet season.

What follows is the order we use on site, in the sequence that removes the largest number of causes with the least work. It assumes a three-phase 400/230 V, 50 Hz set, but the logic holds for 380 V, 415 V and 60 Hz machines.

## What a healthy set actually looks like

Before anything is called a fault, it helps to agree on the numbers a healthy set produces. On a set with a working electronic governor and a working AVR:

- **Steady state, steady load:** line voltage within roughly ±1–2% of rated, and comfortably inside the ±5% that most supply contracts accept.
- **Frequency:** within ±0.5% of rated, so 49.75–50.25 Hz for a 50 Hz set. A mechanical governor may allow a little more on a step change but should settle in a few seconds.
- **Momentary dip on a direct-on-line motor start:** a fall of roughly 10–25% of rated voltage, recovering in one to two seconds. A dip in that range is normal physics, not a defect.
- **Balance between phases:** phase voltages within about 1–2% of each other at similar phase currents.

If the site cannot state these thresholds, the argument about whether the set is faulty never ends. A commissioning record with these four readings under a known load is worth more than any later opinion.

## Step 1 — Measure in two places, not one

The commonest wasted afternoon is spent testing a generator that was never the problem. Measure voltage at the generator terminals and again at the load, at the same moment and at the same load.

If the terminal voltage is steady and the load-end voltage sags, the generator is regulating correctly and the fault is in the delivery: cable cross-section against length, undersized terminal lugs, aluminium conductors on copper busbars without a bimetallic interface, or a long run at a high current where a two or three percent drop becomes a visible flicker. Voltage drop on the feeder should stay under about 3% at full load, and under 5% even on long runs. Measure the drop, do not estimate it, and measure it under real load rather than at no load.

If both readings move together, the generator or its excitation is involved, and the remaining steps apply.

## Step 2 — Use frequency to split the fault in two

A meter that shows voltage and frequency at the same time settles the next question quickly, and it is the question that decides whether a mechanic or an electrician should be called.

| What the meter shows | Where the fault almost always is |
|---|---|
| Voltage and frequency move together | Engine speed: fuel supply, governor, actuator |
| Frequency steady, voltage moving | Excitation: AVR, brushes, exciter, sensing wiring |
| Voltage drops only at the instant of load application | Starting current, cable, alternator reserve |
| One phase low, other two steady | Load distribution, winding, or a phase connection |
| Voltage high at no load, correct under load | Sensing or droop setting, sometimes a failing AVR |

Voltage and frequency are locked to engine speed, so if both are wandering the alternator is faithfully reporting a speed problem. If the frequency is rock steady while the voltmeter drifts, the engine is holding speed and the alternator is not being told what to do.

## Step 3 — The engine branch: hunting, air and fuel

A set that hunts at light load and settles under load is usually taking air into the fuel system. Work through the suction side: fuel lines, pre-filter housings, hand primer seals, and the filter head O-ring that was reused one time too many. A partially blocked filter behaves the same way at low flow and worse at high flow, so check both.

Beyond the fuel system, look at the governor. An electronic governor with a dirty speed pickup, a loose actuator linkage, or a gain set too high will hunt at light load and smooth out as load rises. On mechanical governors, check the linkage for play and the oil level in the governor housing. On paralleled sets, a droop setting that was never matched to the other machines shows up as a slow voltage and frequency exchange between sets that looks exactly like an AVR problem until the load share is watched.

## Step 4 — The excitation branch, in order of likelihood

When frequency is steady and voltage is not, the cause is in the excitation chain: sensing leads, AVR, brush gear, exciter, rotating rectifier, and finally the windings.

**Sensing wiring** is where we find more faults than anywhere else. The AVR senses alternator output on a pair of leads that are often run inside the terminal box, and one loose ferrule or a terminal screw that has been warm for two years produces exactly the symptom customers describe as a failing AVR: stable for hours, then a step, then stable again. Check the sensing leads at both ends, check that they are on the correct terminals for the voltage the set is wired for, and check for voltage drop along the sensing path itself.

**The AVR** is next. Its stability and droop trimmers do fail, and a trimmer that has drifted makes the voltage slow to settle after a load change. Substituting a known-good AVR is a legitimate test, but only after the sensing wiring and the brush gear have been checked, or the new unit will inherit the same fault.

**Brush gear**, on brushed alternators, is a wear item that behaves like a regulation fault. Brushes that have worn to half their original length, a spring that has lost tension, a slip ring with a patchy film, or a brush that is not seating across its full face all cause voltage that is correct at one load and wrong at another. Look at the rings with the set stopped, and look at the brush faces for chipping or a mirror finish in only one spot.

**The exciter and rotating rectifier** come next. A failing diode in the rotating rectifier typically shows as a voltage that is low and increasingly unstable as load rises, and it is found by testing the diodes rather than by replacing the regulator.

**The windings** are last because they are the least likely and the most expensive to condemn. An insulation resistance test with the set stopped, compared against the commissioning record, tells you whether damp has entered the machine. A winding that has absorbed moisture after a long shutdown regulates badly and can lose its residual magnetism altogether.

## Step 5 — No voltage at all after a long stop

This is a different fault with the same family name. A brushless alternator that has stood idle for months can lose its residual magnetism, and it then produces nothing at all when the engine starts, no matter what the AVR does. Confirm that the set is at rated speed, that the output breaker is closed, and that the AVR has supply; then flash the field according to the alternator manufacturer's procedure. Flashing restores the field, but if it has to be repeated every season, the real task is a drying procedure and a check of the machine's insulation, not another flash.

## Step 6 — Voltage that only falls when load arrives

A set that holds voltage perfectly at no load and sags under load, then recovers when the load is removed, is telling you about reserve rather than regulation.

Start with the load itself. A direct-on-line motor draws five to seven times its rated current for a fraction of a second, and a set sized only for running load will show that inrush as a deep dip. Soft starters, star-delta starting and variable frequency drives reduce the inrush and the dip with them, and they are usually cheaper than a larger alternator.

Then check the feeder, because a cable that is marginal at running current can be well outside its limits during a start. Then look at the machine: an alternator frame that was matched closely to the engine's kW will hold voltage under steady load and struggle on motor starting, simply because its short-circuit strength and subtransient reactance are sized for the running duty. A set built with a larger alternator frame than the engine strictly needs gives smoother starting for the same engine, which is why some buyers specify the alternator frame separately from the engine rating.

Finally, confirm the load against the rating. A 400 V set loaded beyond its prime rating sags because it is being asked to produce more than it was sold to produce. Clamp the current on all three phases, total the kW, and compare with the nameplate rather than with the number on the purchase order.

## Step 7 — Waveform, harmonics and the neutral

Modern loads distort voltage without the set being faulty. Variable frequency drives, UPS rectifiers, LED drivers and welding inverters draw current in short pulses, and the resulting flat-topping shows on an ordinary meter as a voltage that never quite reaches its peak. Use a true RMS meter, and if the waveform is visibly distorted, treat the reading as a symptom of the load rather than of the machine.

In a three-phase four-wire system, single-phase electronic loads can push the neutral current above what a casual check would expect. A neutral that is warm, a terminal that has discoloured, or a voltage that differs between phases only when the office equipment is running all point at distribution rather than generation. Rebalance the single-phase load across phases before touching the alternator.

## A record sheet that ends the argument

Every one of these branches is easier to settle with data taken at the same time. The sheet we ask customers to fill in has eight lines: date and run hours; load in kW and current per phase; voltage per phase at the terminals; voltage at the load end; frequency; whether the reading was taken at no load, part load or full load; ambient temperature; and any recent repair. Two sets of readings, one before and one after a change, turn a two-week discussion into a single visit.

## Repair, adjust or specify differently

The diagnosis ends in one of three answers. It is a fault, and a terminal, a brush, a filter or a diode is replaced. It is a setting, and the AVR stability, the governor gain or the droop is adjusted against a load bank. Or it is a specification that does not match the duty, and the honest answer is that the site needs a larger alternator frame, a shorter feeder or softer starting rather than another regulator.

We would rather tell a customer the third answer than sell a fourth AVR. Sets built at our Yangzhou factory are commissioned with a voltage, frequency and load record taken under a known load, and that record is what any later complaint is measured against. If your set is showing a voltage problem, send us the load at which it appears, the two readings — terminals and load end — and the frequency at the same moment, and we can usually tell you which branch of the sequence to work on before anyone travels to site. [Get a Quote](/contact)
