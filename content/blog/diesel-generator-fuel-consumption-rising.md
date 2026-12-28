---
title: "Diesel Generator Burning More Fuel Than Before: How to Work Back from Litres per Hour"
date: "2026-12-28"
excerpt: "A fuel bill that climbs by 15 or 20 percent rarely means the engine is worn out. This guide starts from the litres per hour the set should burn at its real load, then walks through load share, no-load running, intake restriction, boost leaks, injector return flow, cooling temperature, fuel density and leaks — with the measurements that separate a normal change from a real fault."
image: "/images/blog/diesel-generator-fuel-consumption-rising.jpg"
---

![Sound-attenuated diesel generator set with control panel on the left face, standing on a painted workshop floor](/images/blog/diesel-generator-fuel-consumption-rising.jpg)

The complaint arrives in the same form from almost every site: the tank is filled more often than last year, the fuel log shows a jump of 15, 20, sometimes 30 percent, and the set otherwise starts and carries load as it always did. From there the conversation usually goes one of two ways — either the engine is declared tired and a rebuild is quoted, or somebody turns the fuel pump up "to make it run better", which is the one adjustment that reliably makes consumption worse.

We see both extremes from sets built at our Yangzhou factory, and the majority of high-consumption complaints end in something much cheaper than either: a load that genuinely grew, an hour meter that quietly counted more no-load running, a clogged air filter, a boost hose with a split, an injector returning three times its normal leak-off, or a thermostat that has been stuck open since the last coolant change. Fuel consumption is one of the few generator symptoms that can be settled with arithmetic before anyone lifts a spanner.

## Start with the number the set is supposed to burn

Every diesel engine has a specific fuel consumption, normally quoted in grams of fuel per kilowatt-hour at rated load. For industrial generator engines of the class used in 50–1000 kW sets, a realistic band is about 200–215 g/kWh at full load, rising to 230–260 g/kWh at quarter load, because the fixed losses — cooling fan, oil pump, water pump, excitation — do not shrink with the load.

Convert that to litres with a density of about 0.84 kg/L, which is typical for winter-grade diesel in most markets:

| Load (% of rated kW) | Specific consumption (g/kWh) | Litres per hour, 200 kW set | Litres per hour, 500 kW set |
|---|---|---|---|
| 100% | ~205 | ~49 | ~122 |
| 75% | ~210 | ~38 | ~94 |
| 50% | ~220 | ~26 | ~66 |
| 25% | ~245 | ~15 | ~37 |
| No load | — | ~6–9 | ~12–18 |

Two things in that table explain most "sudden" increases. First, a set that used to run at 80 percent load and now runs at 40 percent burns noticeably more fuel per kilowatt-hour, even though the hourly litres fall. Sites often compare litres per hour across years in which the load changed, and conclude the engine got thirsty. Second, no-load running is not free: a 500 kW set left idling for an hour still burns 12 to 18 litres, and a standby set that is exercised weekly with no load can add hundreds of litres a year without doing any useful work.

If the meter says the set produced 42,000 kWh last month and the tank took 9,800 litres, that is 233 g/kWh at an average load well below rated — entirely normal for a lightly loaded set. If the same set shows 260 g/kWh at an average load of 70 percent, something is wrong and the rest of this article applies.

## Measure the fuel, not the fuel gauge

The fuel gauge on most generator base tanks is a float on a shallow tank and is not a measuring instrument. Two methods give trustworthy numbers:

- **Tank-to-tank fill.** Fill to the same mark, run a defined period — at least 30 to 50 running hours, or a full week of prime-power duty — then refill to the same mark at the same pump, and read the litres from the pump, not from the tank. Log the hour meter and the kWh meter at both ends.
- **A small day tank or a calibrated container.** On sites where the bulk tank is shared with other equipment, a 200-litre day tank with a dipstick is more reliable than any totaliser.

Correct the litres for temperature if the difference matters. Diesel expands by roughly 0.07–0.08 percent per degree Celsius, so a 20 °C swing between a night delivery and an afternoon fill is about 1.5 percent on the volume — enough to hide a real 5 percent fault, not enough to explain a 25 percent one.

## Then check what changed around the engine

Before touching the fuel system, confirm four external facts. Each of them can produce a 10–20 percent movement in the fuel log with a perfectly healthy engine.

### The load itself

Compare the kWh meter reading with the fuel used, and compare the current site load with last year's. New air conditioning, an added production line, a second cold room, a larger compressor, or an electric boiler moved from gas to electricity all raise the average load — and at part load the specific consumption rises with it. A clamp meter on each phase at the same time of day, recorded for a week, is worth more than any opinion about whether the site "feels" busier.

Also separate kW from kVA. A set rated 500 kVA at 0.8 power factor delivers 400 kW. If the site power factor has fallen — more electronic loads, idling motors, oversized transformers — the current rises for the same useful work, cable and alternator losses rise with the square of current, and the engine works harder to deliver the same kW. A power factor correction unit often pays for itself in fuel alone on sites running below 0.85.

### Running hours and no-load time

Pull the hour meter against the kWh meter. If hours rose 30 percent while kWh rose 5 percent, the set spent the extra time at light load or at no load, and the fuel per kWh must rise. Weekly exercise runs, cool-down periods after load drops, and the habit of starting the set "to be safe" an hour before the load arrives all belong in this bucket.

### Ambient temperature and season

Cold intake air is denser and combustion is slightly better, but cold fuel is more viscous, cold lubricant costs more to pump, and winter blends carry fewer calories per litre than summer grade. A 5 percent seasonal movement is normal. A 20 percent movement that starts in the first cold week and never comes back is not seasonal.

### What the set is actually doing

Duty matters. A standby set that runs 200 hours a year at 60 percent load and a prime-power set that runs 6,000 hours at 75 percent have completely different fuel profiles, and a set that has quietly moved from standby to prime duty because the grid became unreliable will show a large annual increase with no fault at all.

## The five engine-side causes worth testing

Once the arithmetic points at the engine rather than the site, the order below removes the cheapest and most common causes first.

### 1. Intake restriction

A dirty air filter raises intake depression, richens the mixture, raises exhaust temperature and costs fuel. Most engines specify a maximum restriction around 6 kPa, and the restriction indicator is there for exactly this. Replace rather than repeatedly blow out a paper element: after two or three cleanings the media passes dust and the restriction reading becomes misleading. On turbocharged sets, check the intake piping between filter and compressor for a collapsed hose or a rag left in during service — both are found more often than expected.

### 2. Boost leaks and exhaust back pressure

A split charge-air hose, a loose clamp, a leaking intercooler core or a cracked manifold gasket lets boost escape, so the engine runs rich under load: black smoke, higher exhaust temperature, higher fuel for the same kW. Exhaust back pressure above the engine maker's limit — usually around 6.7 kPa — has the same effect from the other end, and is commonly caused by a silencer sized for a smaller set, a long horizontal run, or a rain cap left closed.

### 3. Injector condition and return flow

Worn nozzle tips spray poorly, and poorly atomised fuel burns late. Two measurements settle it:

- **Leak-off test.** Connect transparent hoses to the injector return ports and run at idle and at rated load for a fixed time. A worn injector returns several times the volume of a healthy one, and the excess is fuel paid for and never burned.
- **Cylinder balance.** Measure exhaust port temperature or use the controller's cylinder cut-out function; a weak cylinder shows a lower exhaust temperature and a higher fuel setting on the pump.

Fuel dilution of the lube oil is the companion symptom: if the oil level climbs between changes and the oil smells of diesel, the injectors or the transfer pump are passing fuel into the sump. That is both a consumption fault and a wear fault, and it needs fixing before the next oil change interval.

### 4. Injection timing and governor settings

Retarded timing raises exhaust temperature, darkens the smoke and costs fuel; advanced timing raises cylinder pressure and noise. Neither should be adjusted by guesswork. If the pump has been opened for a seal replacement or the drive coupling has been disturbed, the timing must be checked with the maker's procedure. Similarly, a governor tuned to hold frequency at the expense of a rich setting, or a droop setting changed to "make it pick up load faster", will cost fuel continuously.

### 5. Cooling temperature

An engine running below its normal coolant band — typically 75–90 °C — burns more fuel, wears faster and forms deposits. A thermostat stuck open, a removed thermostat "for the tropics", an oversized radiator or a faulty temperature sender all keep the engine cold. Check the actual coolant temperature with an infrared thermometer at the top hose and compare with the gauge; a 15 °C disagreement between the two is common and tells you which one to trust.

## Fuel quality, density and the leak you cannot see

Fuel is sold by volume but does work by mass. A winter blend, a heavily additised fuel, or a batch with more water than the separator can handle all change the litres needed for the same kWh. Water in the fuel also corrodes injector internals and reduces the energy delivered; a site that has just changed supplier and seen consumption rise should take one sample and have it checked for density, water content and sulphur before any mechanical work.

Leaks deserve their own note. A seep at a banjo union, a weeping filter drain, a perished return hose or a leaking base tank weld can waste litres that never reach the cylinder, and in the worst case it is a fire risk near a hot manifold. Walk the fuel path with a torch after a loaded run, look for damp patches and diesel smell, and check the drip tray. A leak that shows as a rising consumption figure but leaves no puddle is often on the return line, where the fuel goes back to the tank and the level looks correct.

## A short diagnostic table

| What you observe | What to measure | Most likely cause |
|---|---|---|
| Litres per hour up, kWh per hour up in proportion | kWh meter, load survey | Load genuinely grew — no fault |
| Litres per hour up, kWh flat, many running hours | Hour meter against kWh meter | No-load or light-load running |
| Black smoke under load, exhaust temperature high | Boost pressure, intake restriction | Boost leak, dirty air filter, exhaust back pressure |
| Rough idle, one cylinder cold, oil level rising | Leak-off test, exhaust port temperatures | Injector wear or transfer pump seal |
| Consumption up after a pump or coupling repair | Injection timing per maker's procedure | Timing not restored |
| Coolant never reaches 80 °C | Infrared thermometer at top hose | Thermostat stuck open or sender faulty |
| Consumption up after a fuel supplier change | Fuel sample: density, water, sulphur | Fuel quality or winter blend |
| Diesel smell, damp unions, no visible puddle | Return line and tank welds | Leak on the return path |

## Fix the safety items before chasing the percentage

Two findings stop the diagnosis immediately. A fuel leak on or near a hot exhaust component, or a tank that is wet at a weld, is a fire risk and must be dealt with before any efficiency work. An engine with rising oil level and diesel dilution should not run a long duty cycle until the injectors are tested, because diluted oil accelerates bearing wear far faster than the fuel cost.

Everything else can be worked through in the order above, and most sites find that two items — a load that grew and an air filter that was never replaced on schedule — account for the whole increase. Keeping a one-page log with the fill litres, hour meter, kWh meter and average load turns next year's complaint into a five-minute check. The preventive side of that routine is set out in our [monthly maintenance checklist](/blog/generator-maintenance-checklist-12-tasks-every-site-should-do-monthly/), and the fuel-side failures that most often begin with water or air in the line are covered in [water in diesel generator fuel](/blog/water-in-diesel-generator-fuel-symptoms-sources-and-how-to-keep-the-fuel-system-clean/).
