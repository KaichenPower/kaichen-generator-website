---
title: "ATS-Notschalter für Ersatzstromaggregate: warum die Anlage bei Netzausfall nicht auf den Generator umschaltet und welche Prüfungen vor Ort nötig sind"
date: "2026-12-16"
excerpt: "Der ATS-Schaltschrank ist das Bindeglied, das Ihre Last vom öffentlichen Netz auf das Notstromaggregat umschaltet. Dieser Leitfaden erklärt, wie die automatische Umschaltkette funktioniert, wie sich ein Netz-Erkennungsfehler von einem Stellgliedfehler unterscheiden lässt, welche Controller-Einstellungen und Zeitverzögerungen zu prüfen sind und warum die Anlage nach der Netzrückkehr nicht wieder zurückschaltet."
image: "/images/blog/generator-ats-transfer-switch.jpg"
---

![Offen aufgebauter Dieselgenerator in einer Werkstatt: Motor, Kühler, Lichtmaschine und Bedienpanel sind sichtbar](/images/blog/generator-ats-transfer-switch.jpg)

Wenn ein Notstromaggregat ein Gebäude, eine Fabrik oder eine Klinik absichert, bemerkt der Kunde bei einem Ausfall meist nur zwei Dinge: Das Licht geht aus, und dann kommt das Licht wieder. Hinter dieser Umschaltung steht der ATS-Schaltschrank, der die geschützte Last vom öffentlichen Netz auf das Aggregat und nach Wiederherstellung der Netzversorgung wieder zurückführt. Eine häufige Nachfrage aus dem After-Sales beschreibt einen ärgerlichen Ausfall: Das Aggregat startet und läuft, doch die Räume bleiben ohne Strom, oder die Anlage schaltet nicht auf den Generator um, obwohl sie Strom erzeugt.

Diese Anleitung beschreibt die ATS-seitigen Prüfungen aus unseren After-Sales-Fragen für den Export und die Inbetriebnahme-Praxis in unserem Werk in Yangzhou. Sie konzentriert sich auf den Umschaltschrank und dessen Steuerkette, getrennt von Motorstartfehlern und Fehlern des Lichtmaschinenausgangs. Anlassfehler werden im [Leitfaden: warum der Generator nicht anspringt](/blog/why-your-diesel-generator-won-t-start-7-common-causes-and-fixes/) behandelt, und eine laufende Anlage, die keine Spannung an die Last abgibt, ist im [Leitfaden: startet, aber keine Leistungsübergabe](/blog/diesel-generator-starts-but-does-not-transfer-power-ats-breaker-and-avr-checks/) beschrieben.

## 1. Wo der ATS in der automatischen Versorgungskette steht

In einer automatischen Ersatzstromanlage läuft die Umschaltung in einer festen Reihenfolge ab:

- **Netzerkennung:** Der ATS-Controller überwacht die eingehende Netzspannung und den Phasenzustand.
- **Netzausfallerkennung:** Sobald die Spannung für die eingestellte Verzögerung außerhalb des zulässigen Bereichs liegt, sendet der Controller den Startbefehl an das Aggregat.
- **Generator-Stabilisierung:** Der Controller wartet, bis Motordrehzahl und Generatorspannung im erlaubten Bereich stabil sind.
- **Umschaltung:** Die Kontakte oder der ATS-Schalter öffnen den Netzweg und schließen den Generatorweg zur Last.
- **Rückschaltung nach Wiederherstellung:** Bleibt das Netz für die Rückschaltverzögerung stabil, führt der Controller die Last zurück ins Netz und lässt die Anlage vor dem Abschalten abkühlen.

Der Schaltschrank übernimmt damit zwei Aufgaben: Er erkennt, ob das Netz intakt ist, und er führt das physikalische Schalten unter elektrischer und mechanischer Verriegelung aus, die verhindert, dass beide Quellen miteinander verbunden werden.

## 2. Zuerst trennen: Signalfehler oder Stellgliedfehler?

Bevor Einstellungen geändert werden, ist der erste Schritt, festzustellen, welche ATS-Seite ausgefallen ist.

- **Prüfen Sie, dass das Netz wirklich ausgefallen ist:** Messen Sie die Zuleitung an den ATS-Anschlussklemmen mit einem Messgerät oder einer separaten Anzeige, statt sich nur auf die Beleuchtung im Raum zu verlassen. Ein Teilausfall, eine fehlende Phase oder stark unterspannte Versorgung können einen Controller verwirren, der ein sauberes Netzsignal erwartet.
- **Prüfen Sie den Netzerkennungs-Schaltkreis:** Verfolgen Sie die Messleitung auf einen gebrochenen Leiter, eine lockere Klemme, eine durchgebrannte Sicherung oder eine geöffnete Phase, die den Controller daran hindert, den wahren Netzzustand zu lesen.
- **Beobachten Sie das Verhalten des Controllers:** Notieren Sie, ob die Anlage überhaupt einen Startbefehl erhält. Springt der Motor an, bewegen sich die Kontakte aber nicht, kann die Erkennungs- und Startkette intakt sein und der Fehler näher am Schaltstellglied liegen. Erhält die Anlage nie einen Startbefehl, verdächtigen Sie zuerst den Netzerkennungs-Schaltkreis oder den Controllereingang.

Diese Trennung verhindert, dass Motor, Lichtmaschine und Schaltschrank geprüft werden, obwohl nur ein Glied ausgefallen ist.

## 3. Controller-Einstellungen und Verzögerungen, die zu prüfen sind

Viele scheinbare ATS-Ausfälle sind Parameter- oder Modusfragen, kein defektes Hardwareteil.

- **Automatikmodus aktiviert:** Der Schaltschrank muss sich im Automatik- (Fern-)Modus befinden. Ein im Handbetrieb belassener Controller oder ein lokaler Wahlschalter reagiert nicht auf den Netzausfall, auch wenn die Anlage mechanisch bereit ist.
- **Startverzögerung:** Prüfen Sie, ob die Netzausfall-Verzögerung passend zur Anlage eingestellt ist; eine zu kurze Verzögerung schaltet bei einem kurzen Einbruch um, eine zu lange Verzögerung verzögert den Startbefehl nach einem echten Ausfall.
- **Generator-Bereitschaftsverzögerung:** Prüfen Sie, dass der Controller wartet, bis Spannung und Frequenz stabil sind, bevor er den Umschaltbefehl gibt. Versucht er umzuschalten, während das Aggregat noch auf Drehzahl kommt, kann die Umschaltung abbrechen oder die Last wegfallen.
- **Spannungs- und Frequenzgrenzen:** Verifizieren Sie, dass die zulässigen Netz- und Generator-Schwellen zur geschützten Last passen; falsche Grenzen können eine gültige Umschaltung ablehnen oder eine schwache Versorgung akzeptieren.

Das Handbuch des Controllers für das eingebaute ATS-Modell legt die korrekten Parameterwerte fest; diese folgen dem mit der Anlage gelieferten Bedienpanel, nicht einer generischen Tabelle.

## 4. Prüfungen von Stellglied und Steuerstromversorgung

Wenn der Controller den richtigen Befehl gibt, ist die physikalische Schaltseite der nächste Prüfbereich.

- **Schaltstellglied:** Untersuchen Sie das Schütz oder den Schalterantrieb und seine Spule auf Brandspuren, offene Wicklung oder mechanischen Hänger; eine Spule, die nicht anziehen kann, schließt den Generatorweg auch auf Befehl nicht.
- **Steuerkreis-Versorgung:** Bestätigen Sie, dass der Steuerkreis des Schranks eine intakte Versorgung hat: Steuertransformator, Sicherung, Gleichstromversorgung oder Pufferbatterie je nach Ausstattung. Ein Steuerkreis ohne Versorgung kann das Schaltgerät in seiner letzten Position festlegen.
- **Verriegelung und Mechanik:** Prüfen Sie die elektrische und mechanische Verriegelung, die ein gleichzeitiges Schließen von Netz und Generator verhindert, sowie Gestänge, Kontakte und Hilfsschalter auf Verschleiß, Schmutz oder Hindernis.
- **Rückmeldung der Hilfskontakte:** Prüfen Sie, dass die Positionsrückmeldung über die Hilfskontakte mit der tatsächlichen Kontaktstellung übereinstimmt; eine falsch gemeldete Position kann den Controller daran hindern, die nächste Bewegung auszuführen.

Fällt die Last weg oder löst das Aggregat erst nach Lastaufnahme ab, werden Leistungs- und Motorstartprüfungen separat im [Leitfaden zu Abschaltungen und Leistungsverlust unter Last](/blog/why-a-diesel-generator-trips-or-drops-power-under-load-capacity-fuel-supply-and-motor-starting-checks/) behandelt. Eine schwache Starterbatterie, die einen zuverlässigen Start verhindert, ist im [Leitfaden: warum die Batterie ständig leer geht](/blog/why-does-a-diesel-generator-battery-keep-going-flat-starter-battery-and-charging-system-checks/) beschrieben.

## 5. Warum die Anlage nach der Netzwiederkehr nicht zurückschalten kann

Ein Umschaltfehler wirkt in beide Richtungen. Nachdem das Netz zurückkommt, muss die Last wieder ins Netz und das Aggregat abkühlen und abschalten. Häufige Gründe, warum das nicht geschieht:

- **Netzerkennungsfehler:** Der Controller erkennt nicht, dass die Netzspannung in seinen zulässigen Bereich zurückgekehrt ist.
- **Rückschaltverzögerung falsch eingestellt:** Das Netz muss für die eingestellte Rückschaltverzögerung stabil bleiben, bevor zurückgeschaltet wird; eine zu lange Verzögerung lässt die Anlage auf Last, eine zu kurze lässt zwischen beiden Quellen umschalten.
- **Rückschaltprogramm:** Die Rückschaltlogik des Controllers fordert möglicherweise eine nicht erfüllte Bedingung, wie stabile Spannung, stabile Frequenz oder eine Mindest-Abkühlzeit.
- **Netzseitiges Schaltgerät:** Kontakt oder Schalter auf der Netzseite schließen nach langer Bereitschaftszeit möglicherweise nicht wieder.

Diese Prüfungen wiederholen die ursprüngliche Umschaltsequenz in umgekehrter Reihenfolge.

## 6. Inbetriebnahme und werkseitige Prüfung

Unser Werk in Yangzhou prüft jede exportierte Anlage unter Last an einem 2-MW-Digitallastband und kontrolliert Spannung, Frequenz, Öldruck, Kühlmitteltemperatur und Schutzfunktionen über den gesamten Lastbereich vor dem Versand. ATS-Verriegelungen, Erkennungsschwellen und Umschaltverzögerungen werden nach dem vereinbarten Steuerkonzept im Werkstest eingestellt. Vor Ort sollte der Inbetriebnahmeingenieur eine echte Netz–Generator–Netz-Umschaltung unter Last verifizieren, wo es die Bedingungen zulassen, und bestätigen, dass der Controller die Sequenz und jeden Alarm korrekt aufzeichnet.

Bei routinemäßigen monatlichen Besuchen sollte der ATS-Schaltschrank neben den Motorprüfungen unserer [Wartungscheckliste](/blog/generator-maintenance-checklist-12-tasks-every-site-should-do-monthly/) mitgeprüft werden: Halten Sie den Schrank sauber und trocken, prüfen Sie Steuerversorgung und Sicherungen, achten Sie auf ungewöhnliches Schützrattern und bestätigen Sie, dass der Controller zwischen Ausfällen den erwarteten Netz-Intakt-Zustand zeigt.

## Senden Sie uns Ihre Beobachtungen zum Umschalter

Wenn Ihr Generator startet, aber die Last nicht umschaltet, die Anlage nach Netzwiederkehr nicht zurückschaltet oder der Controller einen ATS- oder Netzausfallalarm auslöst, senden Sie uns den Betriebsstundenzählerstand, Controllermodell und angezeigte Meldung, die an den ATS-Klemmen gemessene Netzspannung und ob sich das Schaltgerät auf Befehl bewegt. Unser Engineering-Team kann beurteilen, ob der Fehler im Netzerkennungs-Schaltkreis, in den Controller-Einstellungen, im Schaltstellglied oder in der Verriegelung liegt, und die korrekte Konfiguration und Ersatzteile für Ihre Anlage bestätigen.

[Angebot anfordern](/contact)
