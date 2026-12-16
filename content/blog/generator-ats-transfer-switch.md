---
title: "ATS Automatic Transfer Switch for Backup Generators: When Mains Fails the Set Does Not Switch Over, and the Site Checks to Make"
date: "2026-12-16"
excerpt: "The ATS cabinet is the link that hands your load from the mains to the backup generator. This guide explains how the automatic transfer chain works, how to tell a mains-sampling fault apart from an actuator fault, what controller settings and delays to check, and why the set may refuse to switch back after the utility returns."
image: "/images/blog/generator-ats-transfer-switch.jpg"
---

![Open-frame diesel generator set parked in a workshop, showing the engine, radiator, alternator and control panel](/images/blog/generator-ats-transfer-switch.jpg)

When a backup generator protects a building, factory or clinic, the customer usually notices only two things in an outage: the lights go out, and then the lights come back on. Behind that handover sits the ATS — the automatic transfer switch cabinet that moves the protected load from the utility mains to the generator set, and back again once the mains returns. A common after-sales question describes a frustrating failure: the generator starts and runs, yet the premises stay on dead mains, or the set never transfers over even though it is producing power.

This guide follows the ATS-side checks recorded in our export after-sales Q&A and commissioning practice at our Yangzhou factory. It focuses on the transfer cabinet and its control chain, separate from engine starting faults or alternator output faults. A set that will not crank at all is covered in the [won't-start troubleshooting guide](/blog/why-your-diesel-generator-won-t-start-7-common-causes-and-fixes/), while a set that runs but sends no voltage to the load is reviewed in the [starts but does not transfer power guide](/blog/diesel-generator-starts-but-does-not-transfer-power-ats-breaker-and-avr-checks/).

## 1. Where the ATS sits in the automatic supply chain

In an automatic standby installation the transfer happens in a fixed sequence:

- **Mains sensing:** the ATS controller monitors the incoming utility voltage and phase condition.
- **Mains failure detection:** once voltage falls outside the accepted range for the set delay, the controller sends a start command to the generator.
- **Generator settling:** the controller waits for engine speed and generator voltage to stabilize within the permitted window.
- **Transfer:** the ATS contacts or breaker open the mains path and close the generator path to the load.
- **Return after recovery:** when the mains has stayed stable for the recovery delay, the controller transfers the load back and lets the set cool down before shutting down.

The cabinet therefore performs two roles: it senses whether the utility is healthy, and it carries out the physical switching under electrical and mechanical interlock that prevents the two supplies from being connected together.

## 2. First separation: is it a signal fault or an actuator fault?

Before touching settings, the useful first step is to decide which side of the ATS has failed.

- **Confirm the mains is actually down:** verify the incoming supply at the ATS terminals with a meter or a separate indicator, rather than relying only on the building lights. A partial outage, one missing phase or a severely undervolted supply can confuse a controller that expects a clean mains signal.
- **Check the mains sampling circuit:** trace the mains sensing wiring for a broken conductor, loose terminal, blown fuse or opened phase that stops the controller from reading the real utility condition.
- **Watch what the controller does:** note whether the set receives a start command at all. If the engine starts but the contacts do not move, the sensing and start chain may be fine and the fault lies closer to the switching actuator. If the set never receives a start command, suspect the mains sensing circuit or the controller input first.

Splitting the problem this way keeps the inspection from drifting between the engine, the alternator and the cabinet when only one link has failed.

## 3. Controller settings and transfer delays to verify

Many apparent ATS failures are parameter or mode issues rather than broken hardware.

- **Automatic mode enabled:** the cabinet must be in automatic (remote) mode. A controller left in manual mode or a local selection switch will not react to mains failure even though the set is mechanically ready.
- **Start delay:** confirm the mains-failure delay is set for the installation; too short a delay can switch on a momentary dip, while an over-long delay delays the start command after a genuine outage.
- **Generator-ready delay:** check that the controller waits until voltage and frequency are steady before issuing the transfer command. If it tries to switch while the set is still building speed, the transfer may abort or drop the load.
- **Voltage and frequency limits:** verify the acceptable mains and generator thresholds match the protected loads; mismatched limits can refuse a valid transfer or accept a weak supply.

The controller manual for the fitted ATS model defines the correct parameter values, and these should follow the control panel supplied with the set rather than a generic table.

## 4. Actuator and control-power checks

Once the controller is issuing the right command, the physical switching side is the next place to look.

- **Switching actuator:** inspect the contactor or circuit-breaker motor and its coil for burn marks, open winding or mechanical jam; a coil that cannot pull in will not close the generator path even when commanded.
- **Control supply:** confirm the cabinet's control circuit has a healthy supply — control transformer, fuse, DC supply or battery backup as fitted. A control circuit that loses power can leave the switching device stuck in its last position.
- **Interlock and mechanism:** check the electrical and mechanical interlock that prevents mains and generator closing together, plus the linkage, contacts and auxiliary switches for wear, dirt or obstruction.
- **Auxiliary contact feedback:** verify the controller's position feedback from the auxiliary contacts matches the actual contact position; a misreported position can make the controller refuse the next move.

If the set drops power or trips only after the load comes on, capacity and motor-starting checks are reviewed separately in the [trips and power-loss guide](/blog/why-a-diesel-generator-trips-or-drops-power-under-load-capacity-fuel-supply-and-motor-starting-checks/). A weak starter battery that prevents a reliable engine start is covered in the [battery keeps going flat guide](/blog/why-does-a-diesel-generator-battery-keep-going-flat-starter-battery-and-charging-system-checks/).

## 5. Why the set may not switch back after the mains returns

A transfer failure runs in both directions. After the utility comes back, the load should return to the mains and the generator should cool down and stop. Common reasons this does not happen:

- **Mains detection fault:** the controller never recognizes that the utility voltage has recovered within its accepted band.
- **Recovery delay set incorrectly:** the mains must remain stable for the configured return delay before transfer back; a too-long delay keeps the set on load, while a short delay may cycle between supplies.
- **Reset or transfer program:** the controller's return logic may require a condition that is not being met, such as stable voltage, stable frequency or a minimum cooling period.
- **Return-path switching device:** the mains-side contact or breaker may fail to reclose after a long standby period.

These checks mirror the outbound transfer sequence, run in reverse.

## 6. Commissioning and factory-side verification

Our Yangzhou factory tests each exported set under load on a 2 MW digital load bank, checking voltage, frequency, oil pressure, coolant temperature and protection functions across the load range before shipment. The ATS interlocks, sensing thresholds and transfer delays are set to the agreed control scheme during factory test. On site, the commissioning engineer should verify a real mains-to-generator-to-mains transfer under load where site conditions allow, and confirm the controller records the sequence and any alarm correctly.

Routine monthly visits should glance at the ATS cabinet alongside the engine-side checks in our [maintenance checklist](/blog/generator-maintenance-checklist-12-tasks-every-site-should-do-monthly/): keep the cabinet clean and dry, check the control supply and fuses, listen for unusual contactor chatter, and confirm the controller shows the expected mains-healthy state between outages.

## Send us your transfer-switch observations

If your generator starts but the load does not transfer over, the set never switches back after the mains returns, or the controller raises an ATS or mains-failure alarm, send us the hour-meter reading, the controller model and its displayed message, the mains voltage measured at the ATS terminals, and whether the switching device moves when commanded. Our engineering team can help judge whether the issue sits in the mains sensing circuit, the controller settings, the switching actuator or the interlock, and confirm the correct configuration and replacement parts for your installation.

[Get a Quote](/contact)
