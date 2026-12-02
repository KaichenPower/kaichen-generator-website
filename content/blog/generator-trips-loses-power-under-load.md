---
title: "Why a Diesel Generator Trips or Drops Power Under Load: Capacity, Fuel Supply and Motor Starting Checks"
date: "2026-12-02"
excerpt: "A generator that runs fine at idle but trips, loses voltage or stalls the moment load is applied usually points to one of four areas: undersized capacity, fuel or air restriction, motor starting current, or an electrical/excitation fault. This guide separates them step by step."
image: "/images/blog/blog-cummins-450kw-silent.jpg"
---

![An orange enclosed silent diesel generator set standing in the assembly workshop](/images/blog/blog-cummins-450kw-silent.jpg)

A generator that starts without problem but cannot hold the load is one of the most common reports our service team hears after commissioning. The set idles normally on its own, the controller shows the right speed and voltage, but the moment a pump, compressor, elevator or production line switches on, the breaker trips, the voltage sags, or the engine slows down and stalls.

This is a different problem from a set that will not start at all, and it is also different from a set that runs but does not transfer power to the switchboard. The distinction matters because the repair path does not overlap: a no-start problem points toward battery, fuel feed or starting circuit, an ATS transfer problem points toward the automatic transfer switch and control wiring, while a load-side problem points toward capacity, fuel supply, motor starting current or the alternator excitation system.

This guide follows the way our engineers separate the causes on site: first judge whether the fault appears only when load is applied, then split capacity from engine fuel/air supply and electrical excitation, and finally list the readings that should be recorded before a technician opens the engine or alternator. Work on the fuel system, excitation circuit and main output breaker should be carried out by a qualified technician following lock-out and isolation procedures.

## 1. Read the symptom before blaming the engine

The first useful split is what actually happens when load comes on:

1. **Voltage and frequency stay normal at idle, then drop together when load is applied:** engine speed and voltage move together, which usually points to fuel/air restriction, governor response, or the set being pushed past its comfortable output range.
2. **Frequency stays stable but voltage sags or collapses:** engine speed holds while only the electrical output weakens, which points toward the alternator, AVR excitation system, brushes or winding connection.
3. **The breaker trips the instant a large motor starts:** the set may be correctly sized for steady load but cannot manage the starting inrush current of that motor, or the breaker/protection setting is too tight.
4. **The engine slows, smokes or stalls under load:** combustion and fuel supply cannot keep up with the demanded power.

Recording which of these you see already narrows the search to one or two systems, instead of stripping filters, injectors and the alternator one after another.

## 2. Check the real connected load against the rated capacity

Many load-side faults are not a machine failure at all: the load genuinely exceeds what the set was selected to carry.

When reviewing capacity, count two numbers rather than one:

- **Steady running load:** the total continuous kW drawn by lights, heaters, computers and running motors, compared with the set's prime or standby rating.
- **Starting kVA of motors:** motors draw several times their running current during the first fraction of a second while their rotor accelerates. A set that is sized only for steady running kW can still be caught short by this inrush.

A few sizing points that matter on site:

- **Duty rating:** a standby set is sized to cover short interruptions, while a prime-power set is expected to carry variable load through long running hours. Mixing the two duties leads to expectations the rating cannot meet. The difference between the two is explained in our guide to [standby versus prime power at 550kW](/blog/standby-vs-prime-at-550kw-choosing-the-duty-that-matches/).
- **Simultaneous starting:** several large motors starting at the same time add their inrush currents together, even if their steady load looks modest.
- **Load diversity:** not every device runs at its nameplate rating all the time, but the largest motor plus the continuous load should still fit comfortably under the set's rating.
- **Long-term load level:** running for a long time near 100% output raises wear and temperature, while a set held under about 30% load for long periods can develop carbon buildup, oil carryover and wet stacking. The stable operating band for most industrial sets sits around the mid-to-upper part of their rating.

If the connected load list was never reconciled after equipment was added to the site, that list should be rebuilt from the actual motors, transformers and heaters before the set itself is judged faulty.

## 3. Fuel and air supply that limit output under load

Even a correctly sized set loses power when fuel or air cannot keep up with the demand. These restrictions often show little at idle but become obvious as load rises.

Common causes checked on site:

- **Clogged fuel filter:** a filter that has passed its service interval restricts fuel delivery; the engine breathes easily at no load but starves once power is demanded.
- **Air in the fuel line:** air introduced after a filter change or from a loose fitting creates bubbles that break the fuel feed under load.
- **Water in the fuel:** water in the diesel disturbs injection and combustion, producing rough running, drop in power and unstable smoke. The water separator should be checked and drained at the scheduled interval.
- **Restricted air intake:** a clogged air filter blocks oxygen, so the engine runs rich and cannot deliver full power, often with black smoke under load.
- **Worn injectors or poor atomization:** injectors that spray unevenly leave part of the fuel unburned, limiting output.
- **Turbocharger fault:** on larger engines, a worn or stuck turbo reduces boost pressure and caps the available power.
- **Fuel quality:** low-grade or contaminated fuel burns unevenly and pulls output down, especially under steady load.

| Check point | What to inspect | Typical sign of the cause |
|---|---|---|
| Fuel filter and lines | Filter age, fitting tightness, air in the system | Rough running or power loss that appears as load rises points to fuel restriction |
| Water separator | Drain interval, water level, fuel storage condition | Recurring water buildup points to fuel or tank sealing issue |
| Air filter and intake | Filter condition, duct and hose condition | Black smoke plus weak power under load points to air restriction |
| Injectors and turbo | Atomization, carbon, boost pressure | Persistent power loss after filters are renewed points to injector or turbo wear |
| Fuel source | Supplier, storage age, contamination | Poor running across loads points back to fuel quality |

The safe first step is to reduce the load and record whether speed and voltage recover. Filter changes and separator draining are routine tasks that do not require opening the engine; injector testing, turbo inspection and governor checks should be handled by a workshop or an on-site service technician.

## 4. Electrical output and excitation checks

When the engine holds its speed but the voltage sags or the alternator delivers little output, the fault sits on the electrical side rather than the fuel side.

Points a technician will check:

- **AVR voltage regulator:** the automatic voltage regulator controls excitation; a faulty or poorly calibrated AVR lets voltage swing or drop under load.
- **Excitation circuit and winding:** loose connections or a weakened excitation winding reduce the magnetic field the alternator needs to build voltage.
- **Brushes and slip rings:** on brushed alternators, worn brushes or dirty rings interrupt the field current. Long-station brushless sets can also lose residual magnetism and need re-flashing before voltage returns.
- **Output breaker and terminals:** an open or partly closed breaker, a loose output terminal or a loose phase connection can cut or weaken delivery even when the alternator itself is healthy.
- **Phase balance:** a heavily unbalanced three-phase load stresses one phase and can trip protection or pull down voltage on that phase.
- **Cable size and length:** undersized or overly long output cables create their own voltage drop between the alternator terminals and the load, so the set looks weak at the far end even though its own terminals read correctly.

This electrical side overlaps with the checks covered in our guide to a [set that starts but does not transfer power](/blog/diesel-generator-starts-but-does-not-transfer-power-ats-breaker-and-avr-checks/), where the AVR, breaker and excitation path are reviewed in the ATS context.

## 5. Motor starting current and soft-start options

A single large motor is often the trigger that trips an otherwise healthy set. When a motor starts across the line, it draws a high inrush current until its rotor reaches speed, and that starting current can demand more kVA in the first moments than the running load itself.

Ways to reduce that starting shock:

- **Soft starter:** ramps the motor voltage up gradually to limit the initial current step.
- **Star-delta starting:** connects the motor windings in star during start, then switches to delta for running, lowering the starting current.
- **Starting sequence:** start the largest motors first or stagger starts rather than switching every motor on at once.
- **Motor load at start:** unloading pumps and compressors before start reduces the torque the motor has to overcome while accelerating.

If the set trips only when one particular motor starts, compare the motor's starting kVA with the set's short-term starting capacity before concluding the alternator or engine is faulty.

## 6. Protection settings and site wiring

Sometimes the machine is healthy but the protection or wiring is set for the wrong condition:

- **Breaker setting:** the overcurrent or overload trip may be set below the real steady load, especially after a panel change or a new load added to the board.
- **Current transformer and protection parameters:** mismatched CT ratios or protection thresholds can trip on a current level that is still within the set's rating.
- **Cable cross-section:** cables that are too thin for the distance carry a resistive drop and heat up under load, which reads as weak power at the load end.
- **Earth and neutral connections:** loose or improper grounding can trip earth-fault protection or create unstable phase voltages.

These are site installation points rather than engine defects, and they are often overlooked when a load-side problem is assumed to come from the generator itself.

## 7. What to record before calling a technician

A clear record shortens the repair visit and prevents replacing parts that were never the real cause. Note down:

- Whether the fault appears at idle or only when load is applied, and which device was switching on at the time.
- Controller readings: voltage, frequency/engine speed, load percentage, oil pressure, coolant temperature and running hours.
- Whether voltage and frequency drop together, or frequency holds while only voltage sags.
- The motor list, with kW ratings and any known soft-start or star-delta arrangement.
- Fuel source, last filter and oil service, and how often the water separator is drained.
- Any controller alarm code or message, plus the breaker trip indicator.
- Photos of the controller display and the output panel, taken from a safe position away from hot surfaces and moving parts.

For context, a set that overheats under load has its own causes covered in the [overheating troubleshooting guide](/blog/diesel-generator-overheating-8-causes-and-how-to-fix-them/), and routine upkeep that keeps fuel, air and oil systems healthy is listed in the [monthly maintenance checklist](/blog/generator-maintenance-checklist-12-tasks-every-site-should-do-monthly/). Fuel consumption and running cost by set size are explained separately in the guide to [how much fuel a diesel generator uses](/blog/how-much-fuel-does-a-diesel-generator-use-running-cost-explained-for-buyers/).

## 8. Matching the set to the real load

When the capacity review shows the existing set cannot carry both the steady load and the motor starting current, the usual fix is to move up a rating or add a second set, rather than chasing faults in a machine that is simply over its limit. Enclosed silent sets such as the [Cummins 500kW silent diesel generator](/products/cummins-500kw-silent-diesel-generator/) are commonly selected for sites where noise control and steady standby capacity both matter, and our engineering team can help reconcile the connected load list, motor starting kVA and duty rating before a set is quoted.

Our Yangzhou factory tests each exported set under load before shipment on a 2 MW digital load bank, checking voltage, frequency, oil pressure, coolant temperature and protection functions across the load range. Standard factory warranty covers one year or 1000 running hours, whichever comes first, with the engine, alternator and controller handled according to the purchase contract and warranty document.

## Send us your load list and readings

If your generator trips, sags or stalls when load comes on, send us the controller readings, the motor and equipment load list, running hours, fuel and oil service history, and any alarm codes. Our engineering team can help tell whether the issue points to capacity sizing, fuel or air restriction, motor starting current, or an excitation and protection fault before you arrange on-site service.
