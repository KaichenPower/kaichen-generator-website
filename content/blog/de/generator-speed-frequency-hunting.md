---
title: "Warum schwankt Drehzahl oder Frequenz eines Dieselgenerators (Regeljagd): Prüfungen von Kraftstoffversorgung, Regler und Stellglied"
date: "2026-12-18"
excerpt: "Wenn der Frequenzzeiger auf und ab geht und der Motor pendelt oder jagt, liegt das Problem meist auf der Drehzahlregelseite des Motors, nicht am Generator. Dieser Ratgeber trennt Kraftstoffversorgungs-Fehler von Regler- und Stellglied-Fehlern, listet die Prüfungen in Reihenfolge auf und erklärt, wie sich instabile Drehzahl auf die angeschlossene Last auswirkt."
image: "/images/blog/generator-speed-frequency-hunting.jpg"
---

![Offener Cummins-Dieselgenerator auf einem Werksgelände: Motor, Kühler, Lichtmaschine und Schalttafel sind sichtbar](/images/blog/generator-speed-frequency-hunting.jpg)

Bei einem gesunden Notstromgenerator hält die Frequenz stabil 50 Hz (1500 U/min für einen vierpoligen Satz), und die Spannungs- und Stromzeiger bewegen sich ruhig. Ein anderes Bild zeigt sich, wenn die Frequenz auf und ab geht, der Motor pulsierend arbeitet und der Satz zu jagen oder zu cyclen beginnt: Der Zeiger geht hin und her, die Abgasfarbe wechselt mit dem Puls, und Schütze oder Relais können unter dem Pendeln klappern. Dieser Ratgeber folgt den After-Sales-Fragen und der Lastbank-Praxis aus unserem Werk in Yangzhou. Er konzentriert sich auf die Drehzahlregelseite des Motors und trennt Kraftstoffversorgungs-Fehler von Regler- und Stellglied-Fehlern, statt den ganzen Satz als unbekanntes Ganzes zu behandeln.

## 1. Wie sich instabile Drehzahl oder Frequenz zeigt

Drehzahlinstabilität zeigt sich zuerst auf dem Frequenzanzeiger des Controllers und dann an der angeschlossenen Last.

- **Frequenzschwingung:** Der Frequenzzeiger steht wiederholt oberhalb und unterhalb des Sollwerts, statt 50 Hz zu halten. Die zugehörige Motordrehzahl pendelt um 1500 U/min. Bei einem 60-Hz-Satz beträgt die Referenzdrehzahl 1800 U/min.
- **Jagen und Rauch:** Der Motor pulsiert, die Abgasfarbe wechselt mit jedem Impuls, und der Satz findet keine stabile Leerlauf- oder Lastdrehzahl.
- **Lastseitige Anzeichen:** Lampen flackern, Motoren und Schütze reagieren auf das Schwanzeln, und Spannung und Frequenz bewegen sich gemeinsam, wenn dem Motor die Drehzahlregelung fehlt.

Es hilft, die beiden Seiten früh zu trennen. Eine Spannung, die unter Last einbricht oder zusammenfällt, deutet auf die Lichtmaschine oder den AVR, besprochen im Ratgeber [läuft, überträgt aber keine Leistung](/blog/diesel-generator-starts-but-does-not-transfer-power-ats-breaker-and-avr-checks/). Eine Frequenz, die oszilliert, während die Spannung ungefähr vorhanden ist, deutet auf die hier behandelte Drehzahlregelseite. Wenn der Motor gar nicht dreht, steht die separate Anlass-Fehlerprüfung im Ratgeber [springt nicht an](/blog/why-your-diesel-generator-won-t-start-7-common-causes-and-fixes/).

## 2. Erste Prüfung: die Kraftstoffversorgung

Eine unregelmäßige Kraftstoffversorgung ist ein häufiger Ausgangspunkt für das Jagen, denn der Motor kann eine stabile Drehzahl nur halten, wenn der Kraftstoff gleichmäßig in die Zylinder gelangt.

- **Verstopfter Kraftstofffilter oder Wasserabscheider:** Ein enger Filter hungert den Motor zeitweise aus, und ein Wasserabscheider mit gesammeltem Wasser lässt den Kraftstoff ungleichmäßig ankommen. Wenn der Abscheider täglich entleert werden muss oder Wasser im Kraftstoff sichtbar ist, sind Symptome und Reinigungsschritte im Ratgeber [Wasser im Dieselkraftstoff](/blog/water-in-diesel-generator-fuel-symptoms-sources-and-how-to-keep-the-fuel-system-clean/) behandelt.
- **Schlechte Kraftstoffqualität:** Kraftstoff außerhalb der Spezifikation, Verunreinigung oder gemischte Sorten verursachen unregelmäßige Verbrennung und instabile Drehzahl.
- **Luft oder Wasser in der Kraftstoffleitung:** Eine Luftblase oder eingeschlossene Feuchtigkeit macht die Versorgung intermittierend, sodass die Drehzahl mit jedem Puls lockert und spannt.

Prüfungen in dieser Reihenfolge: Kraftstofffilter ersetzen, Wasserabscheider ablassen und prüfen, Leitung entlüften und jede lose Steckverbindung oder Dichtung verfolgen, und bestätigen, dass der verwendete Kraftstoff der Motorspezifikation entspricht.

## 3. Prüfungen des Reglers und des Drehzahlregelsystems

Nachdem die Kraftstoffseite ausgeschlossen ist, ist das Drehzahlregelsystem der nächste Prüfort.

- **Mechanische Reglergestänge:** Bei mechanischer Steuerung bedeuten eine lockere Gasstange, verschlissene Lenkerstange oder zu großes Spiel, dass der Regler der Motorlast nicht schnell genug folgen kann.
- **Einstellungen des elektronischen Reglers:** Ein elektronischer Drehzahlcontroller, der falsch eingestellt, aus der Kalibrierung gelaufen oder außer Kontrolle ist, kann ein auf- und absteigendes Drehzahlsignal erzeugen.
- **Stellglied und Verbindungsstange:** Das Gasstellglied kann klemmen, seine Stange verbogen oder verschlissen sein, sodass der Kraftstoffregler nicht gleichmäßig über seinen Hub läuft.

Prüfen Sie Gasstange und Lenkerstange auf festen Sitz und Spiel, vergleichen Sie die Parameter des elektronischen Reglers mit dem mitgelieferten Steuerungsschema und kontrollieren Sie, dass das Stellglied ohne Klemmen oder Sprung im Hub gleichmäßig läuft.

## 4. Einfluss der Last auf die Drehzahl

Auch die Last bestimmt, wie der Regler arbeiten muss.

- **Rasch schwankende Last:** Große Motoranläufe und wiederholte Laststöße senken die Drehzahl und lassen sie wieder steigen, sodass der Regler immer wieder korrigieren muss. Wenn der Satz erst nach dem Zuschalten der Last auslöst oder Leistung verliert, sind Kapazitäts- und Motorstart-Prüfungen im Ratgeber [Abschaltungen und Leistungsverlust](/blog/why-a-diesel-generator-trips-or-drops-power-under-load-capacity-fuel-supply-and-motor-starting-checks/) besprochen.
- **Dauerbetrieb bei niedriger Last:** Rußaufbau und Nassablagerung durch langandauernde Leichtlast können die Verbrennung instabil machen, was sich als rauer Lauf und ungleichmäßige Drehzahl zeigt. Ursachen und Lastbank-Praxis sind im Ratgeber [Unterlast und Nassablagerung](/blog/why-a-diesel-generator-should-not-run-on-very-low-load-underloading-wet-stacking-and-load-bank-practice/) behandelt.

## 5. Empfohlene Prüfreihenfolge vor Ort

Von den häufigsten und leicht erreichbaren zur Motorsteuerung:

1. **Beobachtung festhalten:** Frequenz- und Drehzahlschwingbereich notieren, ob der Fehler unter Last oder im Leerlauf auftritt, und einen angezeigten Alarmcode des Controllers.
2. **Kraftstoffversorgung:** Filter wechseln, Abscheider entleeren, Leitung entlüften und Kraftstoffqualität prüfen.
3. **Mechanisches Gestänge:** Gasstange und Reglergestänge auf Verschleiß und Spiel festziehen und prüfen.
4. **Regler und Stellglied:** Elektronische Reglerparameter prüfen und Stellglied auf Klemmer, verbogene Stange oder ungleichmäßigen Hub inspizieren.
5. **Last und Betriebsart:** Lastprofil prüfen und ob der Satz zu lange zu leicht läuft.

## 6. Prüfung auf Werksseite

Unser Werk in Yangzhou prüft jeden Export-Satz unter Last auf einem 2-MW-Digital-Lastbank und kontrolliert Spannung, Frequenz, Öldruck, Kühlmitteltemperatur und Schutzfunktionen über den gesamten Lastbereich vor dem Versand. Die Reglerparameter werden nach dem vereinbarten Steuerungsschema im Werkstest eingestellt. Vor Ort sollte der Inbetriebnahmeingenieur die stationäre Frequenz und die Erholung nach einem Lastschritt prüfen, wo es die Bedingungen erlauben, statt den Satz nur nach der Leerlaufdrehzahl zu beurteilen. Routine-Motorprüfungen für jeden Monatsbesuch stehen in unserer [Wartungscheckliste](/blog/generator-maintenance-checklist-12-tasks-every-site-should-do-monthly/).

## Senden Sie uns Ihre Drehzahl- und Frequenzbeobachtungen

Wenn die Frequenz Ihres Generators auf und ab geht, der Motor pulsiert oder jagt oder der Controller einen Drehzahl- oder Frequenzalarm meldet, senden Sie uns die Stundenmeteranzeige, Controller-Modell und angezeigte Meldung, Frequenz- und Drehzahlschwingbereich, Zustand von Kraftstofffilter und Abscheider sowie ob der Fehler nur unter Last auftritt. Unser Ingenieursteam kann einschätzen, ob das Problem in der Kraftstoffversorgung, dem Regler oder dem Stellglied liegt, und die richtigen Einstellungen und Ersatzteile für Ihre Anlage bestätigen.

[Angebot anfordern](/contact)
