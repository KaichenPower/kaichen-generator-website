---
title: "Dieselgenerator startet, überträgt aber keine Last: Prüfungen an ATS, Schutzschalter und AVR"
date: "2026-11-28"
excerpt: "Wenn der Motor läuft, das Gebäude aber stromlos bleibt, liegt die Ursache meist am Ausgangsschalter, der ATS-Umschaltlogik, dem Erregungs-/AVR-System oder der Lastverkabelung. Diese Anleitung zeigt, wo zuerst gemessen wird und was dem Techniker zu melden ist."
image: "/images/blog/blog-cummins-200kw-standard.jpg"
---

![Offener Dieselgenerator für eine elektrische Prüfung vorbereitet](/images/blog/blog-cummins-200kw-standard.jpg)

Ein Generator, der anspringt, aber die Last nicht übernimmt, ist ein anderer Fehler als ein Gerät, das gar nicht startet. Der Motor hat bereits bewiesen, dass er drehen, zünden und laufen kann; Beleuchtung, Motoren oder Prozessanlagen bleiben jedoch am Netz oder bleiben spannungslos, obwohl der ATS das Gebäude hätte umschalten sollen. An dieser Stelle reicht eine reine Batterie- oder Kraftstoffprüfung nicht aus.

Diese Anleitung folgt der Abfolge unseres Serviceteams vor Ort: Zuerst prüfen, ob der Generator Spannung erzeugt, danach Ausgangsschalter und Schutz, dann die automatische Umschalteinrichtung und schließlich Verkabelung sowie Lastausgleich. Elektrische Messungen müssen von einer qualifizierten Elektrofachkraft mit Freischaltung, geeigneten Messspitzen und dem einpoligen Schaltplan ausgeführt werden.

## 1. „Motor läuft“ von „Strom erreicht die Last“ trennen

Ein Notstromsystem kann auf vier Stufen unabhängig ausfallen:

1. Der Controller empfängt den Netzausfall und startet den Motor.
2. Der Generator baut Spannung auf, nachdem der Motor Nenndrehzahl erreicht hat.
3. Der Ausgangsschalter schließt, und der Schutz gibt die Last frei.
4. Der ATS schaltet den Gebäudebus vom Netz auf den Generator um.

Läuft der Motor, ändert sich der Gebäudebus aber nicht, kann der Fehler auf jeder Stufe nach dem Start liegen. Halten Sie den Generator nicht für defekt, bevor Sie Spannung an Generatoranschlussklemmen, dem generatorseitigen Schalter, ATS-Eingang und Lastklemmen gemessen haben.

Notieren Sie, was der Controller zeigt: Alarm, Umschaltverzögerung, offener Schalter, Unterspannung, Überstrom oder Phasenausfall. Diese Meldungen grenzen die Suche ein, bevor ein Schaltschrank geöffnet wird.

## 2. Generatorausgang prüfen: Spannung, Frequenz und Drehzahl

Prüfen Sie vor dem ATS, ob der Generator überhaupt Strom erzeugt.

Bei 50 Hz beträgt die Nenndrehzahl meist 1500 U/min, bei 60 Hz 1800 U/min. Messen Sie die Frequenz am Controller oder an den Generatoranschlüssen. Ist die Frequenz niedrig oder instabil, erreicht der Motor die Nenndrehzahl möglicherweise wegen Kraftstoffrestriktion, Reglerproblem, Luft im Kraftstoffsystem oder Überlast nicht. Ist die Frequenz stabil, fehlt oder schwankt die Spannung aber, liegt der Fehler wahrscheinlicher in Erregung, AVR, Bürsten, Erregerwicklung oder Restmagnetismus.

Bei einer bürstenlosen Maschine mit langer Stillstandszeit kann der Restmagnetismus verloren gehen. Der Motor läuft normal, aber der Generator kann die Anfangsspannung für die Erregung nicht aufbauen. Das erkennt man daran, dass Drehzahl und Kraftstoff normal sind, die Ausgangsspannung aber nahe null bleibt.

| Prüfpunkt | Was gemessen wird | Typische Ursache fehlender Spannung |
|---|---|---|
| Controlleranzeige | Frequenz, Spannung, Alarmcode | Drehzahl normal, Spannung null: Erregung oder AVR |
| Generatoranschlüsse | Außenleiterspannung und Phase-Neutral-Spannung | Hier keine Spannung: Fehler vor dem Schalter |
| Motordrehzahl | 1500 U/min bei 50 Hz oder 1800 U/min bei 60 Hz | Niedrige oder instabile Drehzahl weist auf Kraftstoff/Regler hin |
| Batterie und Steuerstrom | 12 V oder 24 V | Schwacher Steuerstrom kann Schalterschluss oder ATS-Umschaltung verhindern |

## 3. Ausgangsschalter und Schutzsperre prüfen

Erzeugt der Generator korrekte Spannung, bleibt die Last aber stromlos, ist der nächste Punkt der generatorseitige Leistungsschalter.

Prüfen Sie, ob der Schalter in die offene Position ausgelöst hat. Überstrom, Kurzschluss, Erdfehler oder eine Schutzsperre können den Motor laufen lassen, während der Schalter den Bus nicht speisen darf. Notieren Sie die Auslöseanzeige vor einem Reset. Ein Reset ohne Ursachensuche kann den Ausfall während eines Stromausfalls wiederholen.

Kontrollieren Sie außerdem:

- Lockere, verbrannte oder verfärbte Schalterklemmen.
- Speisung des Schließkreises des Schalters.
- Schutzparameter für Unterspannung, Überstrom und Erdfehler.
- Querschnitt und Anschlüsse des Ausgangskabels bei übermäßigem Spannungsabfall.
- Dreiphasenausgleich nach Wiederherstellung der Last.

Motoranläufe erzeugen hohen Einschaltstrom. Löst der Schalter nur beim Anlaufen von Motoren aus, prüfen Sie Anlassverfahren, Kabelquerschnitt, Controller-Einstellung und ob die Generatorleistung die Anlauf-kVA abdeckt.

## 4. ATS-Umschaltlogik und Netzerkennung prüfen

Der ATS entscheidet, wann das Netz getrennt, der Generatorschütz geschlossen und der Bus nach stabiler Netzzurückkehr wieder zurückgeschaltet wird. Ein Generator kann einwandfrei laufen, ohne dass der ATS umschaltet; Ursache können Erkennung, Steuerstrom oder Schütz sein.

Prüfen Sie in dieser Reihenfolge:

1. **Automatikmodus:** Bestätigen Sie, dass Controller und ATS auf Automatik stehen, nicht auf Hand oder Test.
2. **Netzerkennung:** Prüfen Sie, ob die Netzmessschaltung einen echten Spannungsverlust erkennt. Eine gebrochene Messleitung, fehlende Phase oder falsches Wandlersignal kann den ATS glauben lassen, das Netz sei noch gesund.
3. **Steuerstrom:** Der Hilfsstromkreis des ATS braucht stabile Speisung. Schwache Batterie, lockere Sicherung oder fehlende Steuerspannung kann das Schütz am Schließen hindern.
4. **Schütz- oder Schalterspule:** Hören Sie, ob das Umschaltschütz anzieht. Zieht die Spule nicht, muss sie möglicherweise ersetzt werden; zieht sie an, ändert sich der Bus aber nicht, suchen Sie Kontakte, Verriegelung oder mechanischen Antrieb.
5. **Umschalt- und Rückkehrverzögerung:** Manche Controller warten Motorwärmlauf, Netzstabilität und feste Verzögerung vor Umschaltung oder Rückkehr. Stimmen die Einstellungen mit der Planung überein?
6. **Mechanische Verriegelung:** Netz- und Generatorschütze dürfen nicht gleichzeitig schließen. Eine beschädigte oder falsch eingestellte Verriegelung kann die Generatorumschaltung aus Sicherheitsgründen blockieren.

Kehrt das Netz zurück, der Generator stoppt aber nicht, sollten Netzerkennung des ATS und die Rückkehrverzögerung des Controllers separat geprüft werden.

## 5. Lastseite nach dem ATS verfolgen

Zeigt der ATS „umgeschaltet“, funktioniert die Ausrüstung aber nicht, gehen Sie zum Lastbus weiter.

Prüfen Sie, ob der lastseitige Schalter geschlossen ist, ob Klemmen angezogen sind und ob eine Phase fehlt. Starke dreiphasige Unbalance, lose Neutralverbindung oder Erdschlussauslösung können einzelne Geräte speisen und andere abschalten. Bestätigen Sie bei Einphasensteckern Phase und Neutralleiter; bei Drehstrommotoren Phasenfolge und Motorschutzeinstellungen.

Liegt Spannung am ATS-Ausgang, aber nicht in einem Verteilerschrank, liegt die offene Stelle meist in Kabel, Klemmenblock, Schalter oder Verbindung zwischen diesen Punkten. Messen Sie Spannung an jedem zugänglichen Schritt, statt das Kabel für gut zu halten.

## 6. Spannungsfehler von Motorfehlern trennen

Das Muster hilft, die Systemseite zu erkennen:

- **Frequenz und Spannung schwanken gemeinsam:** Kraftstoff, Filter, Luftansaugung, Regler, Stellglied und Laständerungen prüfen.
- **Frequenz stabil, Spannung schwankt oder bricht unter Last ein:** AVR, Erregerwicklung, Bürsten bei bürstenbehafteten Generatoren, lockere Erregerverbindungen und Phasenausgleich prüfen.
- **Spannung am Generator normal, am ATS fehlt:** Fokus auf Schalter, Schutzsperre, Steuerleitung und ATS-Kontakte.
- **ATS umgeschaltet, Lastschalter aber spannungslos:** nachgeschaltete Schalter, Klemmen, Phasenkontinuität und Neutral-/Erdschutz prüfen.

## 7. Vor dem Technikerbesuch vorbereiten

Ein klares Diagnosepaket verkürzt die Reparaturzeit. Sammeln Sie:

- Alarmcode und Alarmverlauf des Controllers.
- Spannung an Generatoranschlüssen, ATS-Eingang/-Ausgang und betroffenem Schrank.
- Frequenz, Motordrehzahl und Betriebsstunden.
- Batterie- oder Steuerstromspannung.
- Einpoligen Schaltplan, ATS-Modell und Schaltereinstellungen.
- Fotos von Controlleranzeige, ATS-Schrank und Kabelanschlüssen.
- Ob der Fehler beim ersten Start, nach langer Stillstandszeit oder nur beim Motoranlauf auftritt.

Unser Werk in Yangzhou prüft jedes Exportaggregat vor dem Versand auf einem 2-MW-Digitallastbank unter Last: Spannung, Frequenz, Öldruck, Kühlmitteltemperatur und Schutzfunktionen über den gesamten Lastbereich. Die Standardwerkgarantie gilt ein Jahr oder 1000 Betriebsstunden, je nachdem, was zuerst eintritt; Motor, Generator und Controller richten sich nach Kaufvertrag und Garantieunterlage. Vor Ort müssen Verkabelung, ATS-Einstellungen, Kabelquerschnitt und Lastausgleich den Projektunterlagen entsprechen.

## Zugehörige Prüfungen und nächster Schritt

Wenn der Generator gar nicht startet, lesen Sie die häufigen Ursachen in unserer [Fehleranleitung für Dieselgeneratoren](/blog/why-your-diesel-generator-won-t-start-7-common-causes-and-fixes/). Zur routinemäßigen Vorsorge folgen Sie der [monatlichen Generator-Wartungscheckliste](/blog/generator-maintenance-checklist-12-tasks-every-site-should-do-monthly/). Offene Anlagen wie der [offene Cummins-Dieselgenerator 200–290 kW](/products/cummins-200-290kw-open-diesel-generator/) werden oft dort eingesetzt, wo der Projektraum eigene Haube, Lüftung und ATS-Schaltanlage vorsieht.

Senden Sie uns Ihre Lastliste, den einpoligen Schaltplan, den Controller-Alarmcode und Ihre gemessenen Spannungswerte. Unser Ingenieursteam kann helfen, zwischen Generatorerregungsfehler, ATS-Umschaltproblem, Schutzauslösung oder Lastverkabelungsdefekt zu unterscheiden, bevor der Serviceeinsatz geplant wird.
