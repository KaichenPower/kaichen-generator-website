---
title: "Diesel Generator Starts but Does Not Transfer Power: ATS, Breaker and AVR Checks"
date: "2026-11-28"
excerpt: "Diesel generator starts but does not transfer power? Check the breaker, ATS transfer logic, excitation/AVR system and load-side wiring, with readings to record before calling service."
image: "/images/blog/blog-cummins-200kw-standard.jpg"
---

![A Cummins open-frame diesel generator set prepared for electrical inspection](/images/blog/blog-cummins-200kw-standard.jpg)

A diesel generator that starts but does not carry the load is a different fault from a no-start problem. The engine has already proven that it can crank, fire and run, yet the lights, motors or process equipment remain on mains power—or remain dark after the ATS should have transferred. At this point, checking the battery or fuel supply alone will not solve the issue.

This guide follows the sequence our service team uses on site: first confirm whether the alternator is producing voltage, then check the output breaker and protection, then the automatic transfer switch, and finally the load-side wiring and balance. Electrical measurements must be made by a qualified technician with lockout/tagout procedures, proper test leads and the site single-line diagram.

## 1. Separate “engine runs” from “power reaches the load”

A standby system has four stages that often fail independently:

1. The controller receives the mains-loss signal and starts the engine.
2. The alternator builds voltage after the engine reaches rated speed.
3. The output breaker closes and the protection system permits feeding the load.
4. The ATS transfers the building bus from mains to generator power.

If the engine runs but the building bus does not change, the problem can be in any stage after start-up. Do not assume the generator itself is faulty until you have checked the voltage at the alternator terminals, the generator-side breaker, the ATS input and the load-side terminals.

A useful diagnostic record is to note what the controller displays: fault alarm, transfer delay, breaker-open indication, under-voltage alarm, overcurrent trip, or phase-failure warning. Those messages narrow the search before any panel is opened.

## 2. Check alternator output: voltage, frequency and speed

Before looking at the ATS, verify whether the generator is actually producing electricity.

For a 50Hz set, rated engine speed is usually 1500 rpm; for a 60Hz set, it is usually 1800 rpm. Measure frequency at the controller or alternator terminals. If the frequency is low or unstable, the engine may not be reaching rated speed because of a fuel restriction, governor problem, air in the fuel system or overload condition. If frequency is stable but voltage is missing or fluctuating, the problem is more likely in the excitation system, AVR, brushes, field winding or residual magnetism.

On a brushless alternator that has stood idle for a long period, residual magnetism can be lost. The engine runs normally, but the alternator cannot build the initial voltage needed for excitation. This is commonly diagnosed by checking that speed and fuel supply are normal while output voltage remains near zero.

| Check point | What to measure | Typical finding when power is absent |
|---|---|---|
| Controller display | Frequency, voltage, alarm code | Speed normal but voltage at zero points to excitation or AVR |
| Alternator terminals | Phase-to-phase and phase-to-neutral voltage | No voltage here means the fault is before the breaker |
| Engine speed | 1500 rpm at 50Hz or 1800 rpm at 60Hz | Low or unstable speed points to engine fuel/governor side |
| Battery and control supply | 12V or 24V control voltage | Weak control power can prevent breaker close or ATS transfer |

## 3. Inspect the output breaker and protection lockout

If the alternator produces correct voltage but the load still has no generator power, the next stop is the generator-side circuit breaker.

Check whether the breaker has tripped to the open position. An overcurrent, short-circuit, earth-fault or protection lockout can leave the engine running while preventing the breaker from feeding the bus. Record the trip indication before resetting anything. Resetting a breaker without finding the cause can repeat the trip during an outage.

Also inspect:

- Breaker terminals for loose, burned or discolored connections.
- Control power to the breaker closing circuit.
- Undervoltage, overcurrent or earth-fault protection settings.
- Output cable size and terminations for excessive voltage drop.
- Three-phase balance once the load is restored.

A motor starting load can create a large inrush current. If the breaker trips only when motors start, review the starting method, cable sizing, controller setting and whether the generator capacity covers the motor starting kVA.

## 4. Test the ATS transfer logic and mains sensing

The ATS is the component that decides when to disconnect mains, close the generator contactor and return the bus after mains stability returns. A generator can be running perfectly while the ATS fails to transfer because of a sensing, control-power or contactor problem.

Check the following in order:

1. **Auto mode:** Confirm the controller and ATS are in automatic mode, not manual or test mode.
2. **Mains sensing:** Verify that the mains sampling circuit detects a real loss of supply. A broken sampling wire, missing phase or incorrect voltage transformer signal can make the ATS believe mains are still healthy.
3. **Control power:** The ATS control circuit needs stable auxiliary power. A weak battery, loose fuse or dead control supply can prevent the contactor from closing.
4. **Contactor or breaker coil:** Listen for the transfer contactor energizing. A coil that does not pull in may need replacement, while a coil that pulls in but the bus does not change points to contacts, interlock or mechanical linkage.
5. **Transfer delay and return delay:** Some controllers wait for engine warm-up, mains stability and a fixed off-delay before transferring or returning. Confirm the delay settings match the site design.
6. **Mechanical interlock:** The mains and generator contactors must not close together. A damaged or misadjusted interlock can block generator transfer for safety.

If mains returns but the generator does not stop, the ATS detection circuit or controller return-delay parameter should be checked separately.

## 5. Trace the load side after the ATS

When the ATS shows transferred but equipment still does not run, move downstream to the load bus.

Check whether the output breaker on the load side is closed, whether terminals are tight, and whether one phase has been lost. Severe three-phase imbalance, a loose neutral connection or an earth-leakage trip can leave some devices powered while others stop. For single-phase sockets, confirm the phase and neutral arrangement; for three-phase motors, confirm phase sequence and motor protection settings.

If voltage is present at the ATS output but not at a distribution panel, the open point is usually in a cable, terminal block, breaker or connection between those two points. Measure voltage at each accessible step instead of assuming the cable is good.

## 6. Distinguish voltage faults from engine faults

The pattern helps identify the side of the system:

- **Frequency and voltage both fluctuate:** Look at engine fuel supply, fuel filter, air restriction, governor, actuator and load changes.
- **Frequency stable, voltage fluctuates or drops under load:** Check the AVR, excitation winding, brushes on brushed alternators, loose excitation connections and three-phase balance.
- **Voltage normal at alternator, absent at ATS:** Focus on breaker, protection lockout, control wiring and ATS contacts.
- **ATS transferred but load panel dead:** Trace downstream breakers, terminals, phase continuity and neutral/earth protection.

## 7. What a healthy automatic transfer sequence should look like

Before diagnosing a fault, it helps to know the sequence the system is supposed to follow. When mains voltage drops below the controller threshold, the ATS or mains sensing relay sends a start signal to the generator controller. The engine cranks, starts and warms for a short programmable delay. Once frequency and voltage are within the acceptable band, the generator breaker closes. Only then does the ATS open the mains contactor, close the generator contactor and transfer the building bus.

When mains returns and remains stable for the configured return delay, the system transfers back to mains, runs the generator for a cool-down period, then stops it. If any step is missing, the controller display usually shows where the sequence stopped: start failure, under-voltage, breaker not closed, ATS contactor feedback missing, or return-delay active.

A common installation mistake is treating the ATS as a simple switch. It is part of a protection and interlocking system. The mains and generator contactors must never feed together, the control supply must remain live during a blackout, and the feedback contacts must tell the controller whether each contactor actually reached its position.

## 8. Expected readings and where they point

Readings are more useful than guesswork. Record them at each accessible point, starting from the alternator and moving toward the load.

| Measurement point | Expected condition | If the reading does not match |
|---|---|---|
| Battery or control supply | 12V system near 12.6–12.8V when charged; 24V system near 25.2–25.6V | Weak supply can prevent cranking, breaker close or ATS transfer |
| Engine speed / frequency | 1500 rpm at 50Hz or 1800 rpm at 60Hz | Low or unstable speed points to fuel, governor or load-side engine issues |
| Alternator voltage | Matches site nameplate, such as 400/230V three-phase 50Hz or 480/240V three-phase 60Hz | No voltage at rated speed points to excitation, AVR, residual magnetism or alternator winding |
| ATS input voltage | Same generator voltage measured at the ATS generator-side terminals | Missing voltage between alternator and ATS points to breaker, cables or terminals |
| ATS output voltage | Same voltage transferred to the building bus | Input normal but output missing points to ATS contacts, contactor coil, interlock or control logic |
| Load panel voltage | Stable phase-to-phase and phase-to-neutral voltage, with balanced phases | Missing phase, loose neutral, downstream breaker or earth-fault trip should be checked after the ATS |

If voltage is present at the alternator but disappears before the ATS, do not replace the AVR. The fault is between those two points. If the ATS output is normal but a distribution panel is dead, the alternator and ATS are usually not the source; trace the downstream breakers, terminals and wiring.

Motor loads deserve special attention. A motor can draw several times its running current during start-up. If the breaker holds steady at no load but trips when a motor starts, check motor starting method, cable size, voltage drop, controller protection setting and whether the generator capacity covers the starting kVA, not only the running kW.

## 9. Preventive checks that reduce transfer failures

Many no-transfer problems are found during a scheduled test, not during a real outage. The test should cover the complete electrical path, not only whether the engine starts.

- **Monthly no-load exercise:** Run the set for about 10–15 minutes to charge the battery, circulate fuel and oil, and check alarms. Record frequency, voltage, oil pressure and coolant temperature.
- **Quarterly loaded exercise:** Where site conditions allow, run for about one hour at at least 50% load to burn off combustion deposits and dry winding moisture. Avoid long operation below roughly 30% load, because low load can cause carbon buildup, oil consumption and wet stacking.
- **ATS transfer test:** Verify mains detection, start delay, generator breaker close, contactor transfer, load indication and return transfer. Confirm the interlock prevents parallel mains and generator supply.
- **Battery and control circuit:** Keep the battery on permanent float charge, clean terminals, check control fuses and verify the ATS auxiliary supply does not depend on the interrupted mains circuit alone.
- **Annual inspection:** Check excitation connections, AVR behavior, brushes where fitted, cable terminations, earth protection and three-phase balance. Review fuel and coolant condition according to the maintenance schedule.

These checks are especially important for standby sets that sit idle most of the year. A weekly or monthly exercise reveals a weak battery, blocked fuel filter, tired AVR or loose ATS contact long before a customer depends on the set in an outage.

## 10. What to prepare before calling a technician

A clear diagnostic package reduces repair time. Gather:

- Controller fault code and alarm history.
- Voltage at alternator terminals, ATS input, ATS output and affected panel.
- Frequency, engine speed and running hours.
- Battery or control supply voltage.
- Single-line diagram, ATS model and breaker settings.
- Photos of the controller display, ATS cabinet and cable terminations.
- Whether the fault happens on first start, after long idle, or only when motors start.

Our Yangzhou factory tests each exported set under load before shipment on a 2 MW digital load bank, checking voltage, frequency, oil pressure, coolant temperature and protection functions across the load range. Standard factory warranty covers one year or 1000 running hours, whichever comes first, with the engine, alternator and controller handled according to the purchase contract and warranty document. On site, however, wiring, ATS settings, cable sizing and load balance still need to match the project design.

## Related checks and next step

If your generator does not start at all, review the common causes in our [diesel generator troubleshooting guide](/blog/why-your-diesel-generator-won-t-start-7-common-causes-and-fixes/). For routine prevention, follow the [monthly generator maintenance checklist](/blog/generator-maintenance-checklist-12-tasks-every-site-should-do-monthly/). Open-frame sets such as the [Cummins 200–290kW open diesel generator](/products/cummins-200-290kw-open-diesel-generator/) are commonly used where the project room provides its own enclosure, ventilation and ATS switchgear.

Send us your load list, single-line diagram, controller fault code and the voltage readings you have measured. Our engineering team can help identify whether the issue is an alternator excitation fault, ATS transfer problem, protection trip or load-side wiring defect before you arrange site service.
