---
title: "Dieselgenerator verbraucht plötzlich mehr Kraftstoff: von Litern pro Stunde rückwärts rechnen"
date: "2026-12-28"
excerpt: "Eine Kraftstoffrechnung, die um 15 oder 20 Prozent steigt, bedeutet selten einen verschlissenen Motor. Dieser Beitrag beginnt bei den Litern pro Stunde, die das Aggregat bei seiner tatsächlichen Last verbrauchen sollte, und geht dann Lastanteil, Leerlaufbetrieb, Ansaugwiderstand, Ladedruckverluste, Einspritzrücklauf, Kühlmitteltemperatur, Kraftstoffdichte und Leckagen durch — mit den Messungen, die eine normale Veränderung von einem echten Fehler trennen."
image: "/images/blog/diesel-generator-fuel-consumption-rising.jpg"
---

![Schallgedämmtes Dieselaggregat mit Schaltschrank an der Stirnseite auf dem gestrichenen Werkstattboden](/images/blog/diesel-generator-fuel-consumption-rising.jpg)

Die Reklamation kommt von fast jeder Baustelle in derselben Form: Der Tank wird häufiger gefüllt als im Vorjahr, das Kraftstoffbuch zeigt einen Sprung von 15, 20, manchmal 30 Prozent, und sonst startet das Aggregat und trägt seine Last wie immer. Danach nimmt das Gespräch einen von zwei Wegen — entweder wird der Motor für „müde" erklärt und eine Grundüberholung angeboten, oder jemand „dreht die Einspritzpumpe hoch", „damit es besser läuft": die einzige Einstellung, die den Verbrauch zuverlässig verschlechtert.

Wir sehen beide Extreme bei Aggregaten aus unserem Werk in Yangzhou, und die Mehrzahl der Verbrauchsbeschwerden endet bei etwas weit Billigerem: einer Last, die tatsächlich gewachsen ist, einem Betriebsstundenzähler, der still Leerlaufstunden mitgezählt hat, einem zugesetzten Luftfilter, einem gerissenen Ladedruckschlauch, einer Einspritzdüse, die das Dreifache ihres normalen Rücklaufs abgibt, oder einem Thermostat, das seit dem letzten Kühlmittelwechsel offen klemmt. Der Kraftstoffverbrauch ist eines der wenigen Generatorsymptome, die sich mit Rechnung klären lassen, bevor jemand einen Schraubenschlüssel anfasst.

## Beginnen Sie mit dem Wert, den das Aggregat liefern sollte

Jeder Dieselmotor hat einen spezifischen Kraftstoffverbrauch, meist in Gramm je Kilowattstunde bei Nennlast. Für Industriemotoren der Klasse, die in 50-bis-1000-kW-Aggregaten eingesetzt wird, ist ein realistisches Band etwa 200–215 g/kWh bei Volllast, steigend auf 230–260 g/kWh bei Viertellast, weil die festen Verluste — Kühlerventilator, Öl- und Wasserpumpe, Erregung — nicht mit der Last schrumpfen.

Rechnen Sie mit einer Dichte von etwa 0,84 kg/L in Liter um, was für Winterdiesel auf den meisten Märkten üblich ist:

| Last (% der Nennleistung) | Spezifischer Verbrauch (g/kWh) | Liter pro Stunde, 200-kW-Aggregat | Liter pro Stunde, 500-kW-Aggregat |
|---|---|---|---|
| 100 % | ~205 | ~49 | ~122 |
| 75 % | ~210 | ~38 | ~94 |
| 50 % | ~220 | ~26 | ~66 |
| 25 % | ~245 | ~15 | ~37 |
| Ohne Last | — | ~6–9 | ~12–18 |

Zwei Zeilen dieser Tabelle erklären die meisten „plötzlichen" Anstiege. Erstens: Ein Aggregat, das früher bei 80 Prozent Last lief und heute bei 40 Prozent läuft, verbraucht deutlich mehr je Kilowattstunde, obwohl die Liter pro Stunde sinken; viele Betreiber vergleichen Liter pro Stunde über Jahre mit veränderter Last und schließen daraus, der Motor sei durstig geworden. Zweitens: Leerlauf ist nicht kostenlos — ein 500-kW-Aggregat verbraucht in einer Stunde Leerlauf noch 12 bis 18 Liter, und ein Notstromaggregat, das wöchentlich ohne Last probeläuft, sammelt Hunderte Liter im Jahr, ohne Nutzarbeit zu leisten.

Wenn der Zähler für den letzten Monat 42 000 kWh zeigt und der Tank 9 800 Liter aufgenommen hat, sind das 233 g/kWh bei einer mittleren Last deutlich unter Nennlast — für ein leicht belastetes Aggregat völlig normal. Zeigt dasselbe Aggregat 260 g/kWh bei 70 Prozent mittlerer Last, stimmt etwas nicht, und der Rest dieses Beitrags gilt.

## Messen Sie den Kraftstoff, nicht die Tankanzeige

Die Tankanzeige der meisten Grundrahmentanks ist ein Schwimmer in einem flachen Behälter und kein Messgerät. Zwei Verfahren liefern belastbare Zahlen:

- **Füllung zwischen zwei Marken.** Bis zur gleichen Marke füllen, einen definierten Zeitraum laufen lassen — mindestens 30 bis 50 Betriebsstunden oder eine volle Woche in Dauerlast — dann an derselben Zapfsäule bis zur gleichen Marke nachfüllen und die Liter an der Säule ablesen, nicht am Tank. Betriebsstunden- und kWh-Zähler am Anfang und Ende notieren.
- **Kleiner Tagesbehälter oder kalibriertes Gefäß.** Wo der Haupttank mit anderen Geräten geteilt wird, ist ein 200-Liter-Tagesbehälter mit Peilstab verlässlicher als jeder Summierzähler.

Korrigieren Sie die Liter auf Temperatur, wenn der Unterschied zählt. Diesel dehnt sich um etwa 0,07–0,08 Prozent je Grad Celsius aus; 20 °C zwischen einer Nachtlieferung und einer Mittagsfüllung sind rund 1,5 Prozent des Volumens — genug, um einen echten Fehler von 5 Prozent zu verbergen, nicht genug, um 25 Prozent zu erklären.

## Prüfen Sie dann, was sich um den Motor herum geändert hat

Bevor Sie das Kraftstoffsystem anfassen, bestätigen Sie vier äußere Tatsachen. Jede kann das Kraftstoffbuch bei völlig gesundem Motor um 10 bis 20 Prozent verschieben.

### Die Last selbst

Vergleichen Sie den kWh-Zählerstand mit dem verbrauchten Kraftstoff und die heutige Anlagenlast mit der des Vorjahres. Neue Klimaanlagen, eine zusätzliche Produktionslinie, eine zweite Kühlkammer, ein größerer Kompressor oder ein von Gas auf Strom umgestellter Elektrokessel erhöhen die mittlere Last — und bei Teillast steigt der spezifische Verbrauch mit ihr. Eine Stromzange an jeder Phase zur gleichen Tageszeit, über eine Woche aufgezeichnet, ist mehr wert als jede Meinung darüber, ob die Anlage „geschäftiger wirkt".

Trennen Sie außerdem kW von kVA. Ein Aggregat mit 500 kVA bei Leistungsfaktor 0,8 liefert 400 kW. Ist der Leistungsfaktor der Anlage gesunken — mehr elektronische Lasten, leerlaufende Motoren, überdimensionierte Trafos — steigt der Strom für dieselbe Nutzarbeit, Kabel- und Generatorenverluste wachsen mit dem Quadrat des Stroms, und der Motor muss für dieselben kW mehr leisten. Eine Blindleistungskompensation rechnet sich auf Anlagen unter 0,85 oft schon über den Kraftstoff allein.

### Betriebsstunden und Leerlaufzeit

Halten Sie Betriebsstundenzähler gegen den kWh-Zähler. Sind die Stunden um 30 Prozent gestiegen, während die kWh nur um 5 Prozent zunahmen, verbrachte das Aggregat die Zusatzzeit bei leichter oder keiner Last, und der Verbrauch je kWh muss steigen. Wöchentliche Probeläufe, Abkühlphasen nach Lastabwurf und die Gewohnheit, das Aggregat „zur Sicherheit" eine Stunde vor der Last zu starten, gehören alle hierher.

### Umgebungstemperatur und Jahreszeit

Kalte Ansaugluft ist dichter und die Verbrennung etwas besser, aber kalter Kraftstoff ist zäher, kaltes Öl kostet mehr Pumpleistung, und Wintermischungen tragen weniger Heizwert je Liter als Sommerware. Eine saisonale Bewegung von 5 Prozent ist normal. Ein Anstieg von 20 Prozent, der in der ersten kalten Woche beginnt und nie zurückgeht, ist nicht saisonal.

### Was das Aggregat tatsächlich tut

Die Betriebsart zählt. Ein Notstromaggregat mit 200 Stunden im Jahr bei 60 Prozent Last und ein Dauerlastaggregat mit 6 000 Stunden bei 75 Prozent haben völlig unterschiedliche Verbrauchsprofile, und ein Aggregat, das wegen eines unzuverlässigen Netzes still von Notstrom auf Dauerlast gewechselt ist, zeigt einen großen Jahresanstieg ganz ohne Fehler.

## Die fünf motorseitigen Ursachen, die zu prüfen sind

Wenn die Rechnung auf den Motor und nicht auf die Anlage zeigt, beseitigt die folgende Reihenfolge zuerst das Billigste und Häufigste.

### 1. Ansaugwiderstand

Ein verschmutzter Luftfilter erhöht den Unterdruck in der Ansaugung, fettet das Gemisch an, hebt die Abgastemperatur und kostet Kraftstoff. Die meisten Motoren lassen etwa 6 kPa Unterdruck zu, und die Verschmutzungsanzeige existiert genau dafür. Tauschen Sie den Papierfilter, statt ihn wiederholt auszublasen: Nach zwei oder drei Reinigungen lässt das Medium Staub durch, und die Anzeige wird irreführend. Bei aufgeladenen Aggregaten prüfen Sie die Ansaugleitung zwischen Filter und Verdichter auf einen zusammengezogenen Schlauch oder einen bei der Wartung vergessenen Lappen — beides kommt häufiger vor als erwartet.

### 2. Ladedruckverluste und Abgasgegendruck

Ein gerissener Ladeluftschlauch, eine lose Schelle, ein undichter Ladeluftkühler oder eine gerissene Krümmerdichtung lassen Ladedruck entweichen, und der Motor läuft unter Last fett: schwarzer Rauch, höhere Abgastemperatur, mehr Kraftstoff für dieselben kW. Ein Abgasgegendruck über der Vorgabe des Herstellers — meist etwa 6,7 kPa — wirkt von der anderen Seite genauso und entsteht häufig durch einen für ein kleineres Aggregat ausgelegten Schalldämpfer, eine lange waagerechte Strecke oder eine geschlossen gebliebene Regenklappe.

### 3. Zustand der Einspritzdüsen und Rücklaufmenge

Verschlissene Düsenspitzen zerstäuben schlecht, und schlecht zerstäubter Kraftstoff verbrennt spät. Zwei Messungen klären es:

- **Rücklaufmessung.** Transparente Schläuche an die Rücklaufanschlüsse der Düsen anschließen und eine feste Zeit im Leerlauf und bei Nennlast laufen lassen. Eine verschlissene Düse gibt ein Mehrfaches des Volumens einer gesunden zurück, und dieser Überschuss ist bezahlter, aber nie verbranntter Kraftstoff.
- **Zylindergleichgewicht.** Abgaskrümmer-Temperaturen messen oder die Zylinderabschaltung des Steuergeräts nutzen: Ein schwacher Zylinder zeigt eine niedrigere Abgastemperatur und eine höhere Pumpeneinstellung.

Das Begleitsymptom ist Kraftstoffverdünnung im Öl: Steigt der Ölstand zwischen den Wechseln und riecht das Öl nach Diesel, lassen Düsen oder Förderpumpe Kraftstoff in die Ölwanne. Das ist zugleich Verbrauchs- und Verschleißfehler und muss vor dem nächsten Ölwechselintervall behoben werden.

### 4. Einspritzzeitpunkt und Reglereinstellungen

Ein später Förderbeginn hebt die Abgastemperatur, schwärzt den Rauch und kostet Kraftstoff; ein früher erhöht Zylinderdruck und Geräusch. Beides darf nicht nach Gefühl eingestellt werden. Wurde die Pumpe für einen Dichtungswechsel geöffnet oder die Antriebskupplung berührt, muss der Förderbeginn nach Herstellerverfahren geprüft werden. Ebenso kostet ein Regler, der die Frequenz auf Kosten eines fetten Gemischs hält, oder eine geänderte Statik „damit er schneller Last annimmt", fortlaufend Kraftstoff.

### 5. Kühltemperatur

Ein Motor unterhalb seines normalen Kühlmittelbands — typisch 75–90 °C — verbraucht mehr, verschleißt schneller und bildet Ablagerungen. Ein offen klemmendes Thermostat, ein „für die Tropen" entferntes Thermostat, ein überdimensionierter Kühler oder ein defekter Temperaturgeber halten den Motor kalt. Messen Sie die tatsächliche Kühlmitteltemperatur mit einem Infrarotthermometer am oberen Schlauch und vergleichen Sie mit der Anzeige; 15 °C Abweichung sind häufig und sagen, welcher Quelle zu trauen ist.

## Kraftstoffqualität, Dichte und das Leck, das man nicht sieht

Kraftstoff wird nach Volumen verkauft, arbeitet aber über die Masse. Eine Wintermischung, stark additivierter Diesel oder eine Charge mit mehr Wasser, als der Abscheider abtrennen kann, verändern die Liter für dieselben kWh. Wasser korrodiert zudem das Düseninnere und senkt die abgegebene Energie; wer gerade den Lieferanten gewechselt hat und einen Verbrauchsanstieg sieht, sollte eine Probe ziehen und Dichte, Wassergehalt und Schwefel prüfen lassen, bevor mechanisch gearbeitet wird.

Leckagen verdienen einen eigenen Absatz. Ein Schwitzen an einer Hohlschraube, ein nässender Filterablass, ein poröser Rücklaufschlauch oder eine undichte Tanknaht verlieren Liter, die nie in den Zylinder gelangen, und im schlimmsten Fall ist das eine Brandgefahr nahe einem heißen Krümmer. Gehen Sie die Kraftstoffstrecke nach einem Lastlauf mit der Lampe ab, suchen Sie feuchte Stellen und Dieselgeruch und prüfen Sie die Auffangwanne. Ein Leck, das sich als steigender Verbrauch zeigt, aber keine Pfütze hinterlässt, sitzt oft in der Rücklaufleitung: Dort geht der Kraftstoff in den Tank zurück, und der Füllstand sieht richtig aus.

## Kurze Diagnosetabelle

| Beobachtung | Was messen | Wahrscheinlichste Ursache |
|---|---|---|
| Liter pro Stunde steigen, kWh steigen im Verhältnis | kWh-Zähler, Lasterfassung | Last tatsächlich gewachsen — kein Fehler |
| Liter pro Stunde steigen, kWh flach, viele Stunden | Betriebsstunden gegen kWh | Leerlauf oder leichte Last |
| Schwarzer Rauch unter Last, heiße Abgase | Ladedruck, Ansaugwiderstand | Ladedruckverlust, schmutziger Filter, Abgasgegendruck |
| Unruhiger Leerlauf, ein Zylinder kalt, Ölstand steigt | Rücklaufmessung, Krümmertemperaturen | Düsenverschleiß oder Dichtung der Förderpumpe |
| Verbrauch hoch nach Pumpen- oder Kupplungsreparatur | Förderbeginn nach Herstellerangabe | Förderbeginn nicht wiederhergestellt |
| Kühlmittel erreicht nie 80 °C | Infrarotthermometer am oberen Schlauch | Thermostat offen oder Geber defekt |
| Verbrauch hoch nach Lieferantenwechsel | Probe: Dichte, Wasser, Schwefel | Kraftstoffqualität oder Wintermischung |
| Dieselgeruch, feuchte Anschlüsse, keine Pfütze | Rücklaufleitung und Tanknähte | Leck im Rücklaufweg |

## Erst die Sicherheit, dann die Prozente

Zwei Befunde stoppen die Diagnose sofort. Ein Kraftstoffleck an oder nahe einem heißen Abgasteil und ein nasser Tank an einer Naht sind Brandgefahr und vor jeder Effizienzarbeit zu beseitigen. Ein Motor mit steigendem Ölstand und Dieselverdünnung darf keine langen Lastzyklen fahren, bis die Düsen geprüft sind, denn verdünntes Öl beschleunigt den Lagerschleiß weit stärker, als der Kraftstoff kostet.

Alles andere lässt sich in der obigen Reihenfolge abarbeiten, und die meisten Anlagen finden, dass zwei Punkte — eine gewachsene Last und ein nie nach Plan getauschter Luftfilter — den gesamten Anstieg erklären. Ein einseitiges Buch mit Füllmenge, Betriebsstunden, kWh und mittlerer Last macht aus der Beschwerde des nächsten Jahres eine Fünf-Minuten-Prüfung. Den vorbeugenden Teil dieser Routine beschreibt unsere [monatliche Wartungsliste](/blog/generator-maintenance-checklist-12-tasks-every-site-should-do-monthly/), und die kraftstoffseitigen Ausfälle, die meist mit Wasser oder Luft in der Leitung beginnen, behandelt [Wasser im Diesel](/blog/water-in-diesel-generator-fuel-symptoms-sources-and-how-to-keep-the-fuel-system-clean/).
