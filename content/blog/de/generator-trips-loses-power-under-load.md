---
title: "Warum ein Dieselgenerator unter Last abschaltet oder Leistung verliert: Dimensionierung, Kraftstoffversorgung und Motoranlauf"
date: "2026-12-02"
excerpt: "Ein Generator, der im Leerlauf gut läuft, aber beim Lastaufschlag auslöst, an Spannung verliert oder abstirbt, deutet meist auf einen von vier Bereichen: zu kleine Dimensionierung, Kraftstoff- oder Luftrestriktion, Anlaufstrom der Motoren oder einen Erregerfehler. Diese Anleitung trennt die Ursachen Schritt für Schritt."
image: "/images/blog/blog-cummins-450kw-silent.jpg"
---

![Ein oranger, geschlossener schallgedämmter Dieselgenerator im Montagewerk](/images/blog/blog-cummins-450kw-silent.jpg)

Ein Generator, der problemlos anspringt, die Last aber nicht halten kann, gehört zu den häufigsten Rückmeldungen, die unser Service-Team nach der Inbetriebnahme erhält. Das Aggregat läuft allein problemlos, der Controller zeigt Drehzahl und Spannung korrekt an, aber sobald eine Pumpe, ein Kompressor, ein Aufzug oder eine Produktionslinie zuschaltet, löst der Schutzschalter aus, die Spannung bricht ein oder der Motor verlangsamt sich und stirbt ab.

Dies ist ein anderes Problem als ein Aggregat, das gar nicht erst anspringt, und es unterscheidet sich auch von einem Aggregat, das läuft, aber keine Spannung auf die Schalttafel überträgt. Die Unterscheidung ist wichtig, weil sich die Reparaturwege nicht überschneiden: Ein Anlassausfall deutet auf Batterie, Kraftstoffzufuhr oder Anlasskreis, ein ATS-Übertragungsfehler auf den Netzumschalter und die Steuerverkabelung, während ein Fehler auf der Lastseite auf Dimensionierung, Kraftstoffversorgung, Motoranlaufstrom oder das Erregersystem des Generators verweist.

Diese Anleitung folgt der Vorgehensweise unserer Ingenieure vor Ort: Zuerst wird geklärt, ob der Fehler erst unter Last auftritt, dann werden Dimensionierung von Kraftstoff-/Luftrestriktion und elektrischer Erregung getrennt, und schließlich werden die Messwerte aufgelistet, die aufgezeichnet werden sollten, bevor ein Techniker Motor oder Generator öffnet. Arbeiten an der Kraftstoffanlage, dem Erregerkreis und dem Hauptausgangsschalter müssen von einer qualifizierten Fachkraft nach den Sperr- und Freischaltverfahren ausgeführt werden.

## 1. Symptom lesen, bevor der Motor beschuldigt wird

Die erste nützliche Trennung ist, was tatsächlich passiert, wenn die Last kommt:

1. **Spannung und Frequenz im Leerlauf normal, brechen unter Last gemeinsam ein:** Motordrehzahl und Spannung bewegen sich synchron, was meist auf Kraftstoff-/Luftrestriktion, das Reglerverhalten oder einen außerhalb des stabilen Leistungsbereichs betriebenen Generator deutet.
2. **Frequenz stabil, aber Spannung bricht ein:** Die Motordrehzahl hält, nur die elektrische Leistung schwächt sich ab, was auf Generator, Spannungsregler (AVR), Bürsten oder Wicklung verweist.
3. **Der Schutzschalter löst im Moment des Motoranlaufs eines großen Motors aus:** Das Aggregat mag für die Dauerlast richtig dimensioniert sein, verträgt aber den Anlaufstrom dieses Motors nicht, oder die Schutzschalter-Einstellung ist zu eng gewählt.
4. **Der Motor verlangsamt sich, raucht oder stirbt unter Last ab:** Verbrennung und Kraftstoffversorgung können die geforderte Leistung nicht halten.

Wer bereits festhält, welcher der vier Fälle vorliegt, grenzt die Suche auf ein oder zwei Systeme ein, statt Filter, Einspritzdüsen und Generator nacheinander auszubauen.

## 2. Tatsächliche Anschlusslast mit der Nennleistung abgleichen

Viele Fehler auf der Lastseite sind kein Maschinenausfall: Die Last übersteigt schlicht das, was das gewählte Aggregat tragen kann.

Bei der Dimensionierung zählen zwei Größen, nicht eine:

- **Dauerlast:** Die gesamte kontinuierlich aufgenommene Leistung in kW von Beleuchtung, Heizungen, Rechnern und laufenden Motoren, verglichen mit dem Prime- oder Standby-Nennwert des Aggregats.
- **Anlauf-kVA der Motoren:** Motoren ziehen in der ersten Bruchsekunde bis zum Erreichen der Nenndrehzahl ein Mehrfaches ihres Betriebsstroms. Ein Generator, der nur auf die Dauer-kW ausgelegt ist, kann von diesem Stromstoß überfordert sein.

Einige vor Ort wichtige Auslegungspunkte:

- **Leistungsart:** Ein Standby-Aggregat ist für kurze Unterbrechungen ausgelegt, ein Prime-Aggregat soll über lange Betriebsstunden eine variable Last tragen. Die beiden Betriebsarten zu vermischen führt zu Erwartungen, die der Nennwert nicht erfüllen kann. Der Unterschied wird in unserer Anleitung zu [Standby- und Prime-Leistung bei 550 kW](/blog/standby-vs-prime-at-550kw-choosing-the-duty-that-matches/) erklärt.
- **Gleichzeitiger Anlauf:** Mehrere große Motoren, die gleichzeitig starten, addieren ihre Anlaufströme, auch wenn ihre Dauerlast bescheiden erscheint.
- **Lastdiversität:** Nicht jedes Gerät läuft ständig auf Nennlast, aber der größte Motor plus die Dauerlast sollten den Nennwert des Aggregats dennoch mit Reserve einhalten.
- **Langanhaltender Lastpegel:** Dauernder Betrieb nahe 100 % der Leistung erhöht Verschleiß und Temperatur, während ein über lange Zeit unter etwa 30 % Last gehaltenes Aggregat Rußablagerungen, Ölmitriss und feuchte Abgase entwickeln kann. Der stabile Betriebsbereich der meisten Industrieaggregate liegt im mittleren oberen Teil ihres Nennwerts.

Wenn die Liste der angeschlossenen Lasten nach dem Hinzufügen neuer Geräte vor Ort nie abgeglichen wurde, sollte diese Liste anhand der tatsächlichen Motoren, Transformatoren und Heizgeräte neu aufgebaut werden, bevor das Aggregat als defekt beurteilt wird.

## 3. Kraftstoff und Luft, die die Leistung unter Last begrenzen

Auch ein richtig dimensioniertes Aggregat verliert Leistung, wenn Kraftstoff oder Luft der Nachfrage nicht folgen können. Diese Restriktionen fallen im Leerlauf kaum auf, werden aber mit steigender Last deutlich.

Häufige, vor Ort geprüfte Ursachen:

- **Verstopfter Kraftstofffilter:** Ein Filter über dem Wartungsintervall begrenzt die Kraftstoffzufuhr; der Motor atmet ohne Last leicht, hungert aber, sobald Leistung gefordert wird.
- **Luft in der Kraftstoffleitung:** Luft, die nach einem Filterwechsel oder durch eine lockere Verschraubung eingedrungen ist, bildet Blasen, die die Zufuhr unter Last unterbrechen.
- **Wasser im Kraftstoff:** Wasser im Diesel stört Einspritzung und Verbrennung und führt zu unruhigem Lauf, Leistungsverlust und instabilem Rauch. Der Wasserabscheider sollte im vorgesehenen Intervall geprüft und entleert werden.
- **Eingeschränkte Luftzufuhr:** Ein verstopfter Luftfilter blockiert den Sauerstoff, der Motor läuft fetter und kann die volle Leistung nicht abgeben, oft mit schwarzem Rauch unter Last.
- **Verschlissene Düsen oder schlechte Zerstäubung:** Ungleichmäßig sprühende Düsen lassen einen Teil des Kraftstoffs unverbrannt und begrenzen die Leistung.
- **Turbolader-Fehler:** Bei großen Motoren reduziert ein verschlissener oder klemmender Turbo den Ladedruck und deckelt die verfügbare Leistung.
- **Kraftstoffqualität:** Minderwertiger oder verunreinigter Kraftstoff verbrennt ungleichmäßig und zieht die Leistung nach unten, besonders bei Dauerlast.

| Prüfpunkt | Was zu prüfen ist | Typisches Zeichen der Ursache |
|---|---|---|
| Kraftstofffilter und Leitungen | Filteralter, Dichtheit der Verschraubungen, Luft im System | Unruhiger Lauf oder Leistungsverlust mit steigender Last deutet auf Kraftstoffrestriktion |
| Wasserabscheider | Entleerungsintervall, Wasserstand, Lagerzustand des Kraftstoffs | Wiederkehrende Wasseransammlung deutet auf Kraftstoff oder Tankdichtung hin |
| Luftfilter und Ansaugung | Filterzustand, Luftkanal und Schlauch | Schwarzer Rauch plus schwache Leistung unter Last deutet auf Luftrestriktion |
| Düsen und Turbo | Zerstäubung, Ruß, Ladedruck | Anhaltender Leistungsverlust nach Filterwechsel deutet auf Düsen- oder Turboverschleiß hin |
| Kraftstoffquelle | Lieferant, Lageralter, Verunreinigung | Schlechter Lauf in allen Betriebsarten führt zurück zur Kraftstoffqualität |

Der sichere erste Schritt ist, die Last zu reduzieren und festzuhalten, ob Drehzahl und Spannung sich erholen. Filterwechsel und Abscheiderentleerung sind Routineaufgaben ohne Motoröffnung; Düsenprüfung, Turbobesichtigung und Drehzahlregler-Einstellung gehören in die Werkstatt oder zum Service-Techniker vor Ort.

## 4. Prüfung der elektrischen Ausgabe und Erregung

Wenn der Motor seine Drehzahl hält, aber die Spannung einbricht oder der Generator wenig Leistung abgibt, liegt der Fehler auf der elektrischen Seite, nicht auf der Kraftstoffseite.

Punkte, die ein Techniker prüft:

- **Spannungsregler (AVR):** Der automatische Regler steuert die Erregung; ein defekter oder falsch kalibrierter AVR lässt die Spannung unter Last schwingen oder einbrechen.
- **Erregerkreis und Wicklung:** Lose Verbindungen oder eine geschwächte Erregerwicklung verringern das Magnetfeld, das der Generator zum Spannungsaufbau braucht.
- **Bürsten und Schleifringe:** Bei Generatoren mit Bürsten unterbrechen verschlissene Bürsten oder verschmutzte Ringe den Erregerstrom. Bürstenlose Generatoren mit langer Stillstandszeit können zudem den Remanenzmagnetismus verlieren und brauchen eine Wiedererregung, bevor die Spannung zurückkehrt.
- **Ausgangsschalter und Klemmen:** Ein offener oder halb geschlossener Schalter, eine lockere Ausgangsklemme oder eine lose Phasenverbindung können die Lieferung unterbrechen oder schwächen, selbst wenn der Generator gesund ist.
- **Phasenausgleich:** Eine stark unausgeglichene Dreiphasenlast belastet eine Phase und kann den Schutz auslösen oder die Spannung auf dieser Phase senken.
- **Kabelquerschnitt und -länge:** Ein zu dünnes oder zu langes Ausgangskabel erzeugt einen eigenen Spannungsabfall zwischen Generatoranschluss und Last, sodass das Aggregat am fernen Ende schwach wirkt, obwohl seine Klemmen korrekte Werte zeigen.

Diese elektrische Seite überschneidet sich mit den Prüfungen in der Anleitung zum [Aggregat, das anspringt, aber keine Leistung überträgt](/blog/diesel-generator-starts-but-does-not-transfer-power-ats-breaker-and-avr-checks/), wo AVR, Schalter und Erregerpfad im ATS-Kontext betrachtet werden.

## 5. Motoranlaufstrom und Sanftanlauf-Optionen

Ein einzelner großer Motor ist oft der Auslöser, der ein ansonsten gesundes Aggregat abschaltet. Startet ein Motor direkt online, zieht er bis zum Erreichen der Drehzahl einen hohen Anlaufstrom, und dieser Strom kann in den ersten Momenten mehr kVA fordern als die Betriebslast selbst.

Möglichkeiten, den Anlaufstoß zu reduzieren:

- **Sanftanlasser:** Er hebt die Motorspannung stufenweise an und begrenzt den ersten Stromsprung.
- **Stern-Dreieck-Anlauf:** Die Motorwicklungen werden beim Start in Stern geschaltet und im Betrieb auf Dreieck umgeschaltet, wodurch der Anlaufstrom sinkt.
- **Startreihenfolge:** Die größten Motoren zuerst starten oder die Anläufe staffeln, statt alle gleichzeitig einzuschalten.
- **Motorlast beim Anlauf:** Pumpen und Kompressoren vor dem Start entlasten, um das Drehmoment zu senken, das der Motor beim Beschleunigen überwinden muss.

Löst das Aggregat nur beim Start eines bestimmten Motors aus, sollte dessen Anlauf-kVA mit der kurzfristigen Anlaufleistung des Aggregats verglichen werden, bevor ein Defekt von Generator oder Motor angenommen wird.

## 6. Schutz-Einstellungen und Verkabelung vor Ort

Manchmal ist die Maschine gesund, aber Schutz oder Verkabelung sind auf eine falsche Bedingung eingestellt:

- **Schalter-Einstellung:** Der Überstrom- oder Überlastauslöser kann unterhalb der tatsächlichen Dauerlast festgelegt sein, besonders nach einem Schalttafelwechsel oder dem Hinzufügen einer neuen Last.
- **Stromwandler und Schutzparameter:** Falsche Wandlerverhältnisse oder Schutzschwellen können bei einem Strom auslösen, der noch innerhalb des Nennwerts des Aggregats liegt.
- **Kabelquerschnitt:** Kabel, die für die Strecke zu dünn sind, tragen einen Widerstandsabfall und erwärmen sich unter Last, was am Lastende als schwache Leistung gelesen wird.
- **Erdung und Neutralleiter:** Lose oder fachgerecht ausgeführte Erdungen können den Erdschlussschutz auslösen oder instabile Phasenspannungen erzeugen.

Dies sind Installationspunkte vor Ort, keine Motorfehler, und sie werden oft übersehen, wenn ein Lastseiten-Fehler dem Generator selbst zugeschrieben wird.

## 7. Was vor dem Techniker-Anruf festgehalten werden sollte

Eine klare Aufzeichnung verkürzt den Reparaturbesuch und verhindert den Austausch von Teilen, die nie die eigentliche Ursache waren. Notieren Sie:

- Ob der Fehler im Leerlauf oder erst unter Last auftritt und welches Gerät zu diesem Moment zugeschaltet wurde.
- Controller-Messwerte: Spannung, Frequenz/Motordrehzahl, Lastprozent, Öldruck, Kühlmitteltemperatur und Betriebsstunden.
- Ob Spannung und Frequenz gemeinsam einbrechen oder die Frequenz hält und nur die Spannung fällt.
- Die Motorliste mit kW-Leistung und bekanntem Sanftanlasser beziehungsweise Stern-Dreieck-Schaltung.
- Kraftstoffquelle, letzte Filter- und Ölwartung sowie Entleerungsintervall des Wasserabscheiders.
- Jeglichen Alarmcode oder Alarmtext des Controllers sowie den Auslöseanzeiger des Schalters.
- Fotos vom Controller-Display und der Ausgangstafel, aufgenommen aus sicherer Entfernung zu heißen Oberflächen und beweglichen Teilen.

Als Hintergrund: Ein Aggregat, das unter Last überhitzt, hat eigene Ursachen in der [Anleitung zur Überhitzungsdiagnose](/blog/diesel-generator-overheating-8-causes-and-how-to-fix-them/), und die Routinewartung, die Kraftstoff-, Luft- und Ölsysteme gesund hält, steht in der [monatlichen Checkliste](/blog/generator-maintenance-checklist-12-tasks-every-site-should-do-monthly/). Kraftstoffverbrauch und Betriebskosten nach Leistung werden separat in der Anleitung erklärt, [wie viel Kraftstoff ein Dieselgenerator verbraucht](/blog/how-much-fuel-does-a-diesel-generator-use-running-cost-explained-for-buyers/).

## 8. Das Aggregat an die reale Last anpassen

Wenn die Dimensionierungsprüfung zeigt, dass das bestehende Aggregat weder die Dauerlast noch den Motoranlaufstrom tragen kann, besteht die übliche Lösung darin, eine größere Leistung zu wählen oder ein zweites Aggregat zu ergänzen, statt Fehler in einer Maschine zu suchen, die einfach über ihrem Limit liegt. Geschlossene, schallgedämmte Aggregate wie der [Cummins 500 kW schalldichte Dieselgenerator](/products/cummins-500kw-silent-diesel-generator/) werden häufig für Standorte gewählt, bei denen sowohl Schallschutz als auch stabile Standby-Kapazität wichtig sind; unser Ingenieurteam kann helfen, Anschlusslastliste, Motoranlauf-kVA und Leistungsart vor der Angebotserstellung abzugleichen.

Unser Werk in Yangzhou prüft jedes Exportaggregat vor dem Versand unter Last an einem 2-MW-Digitallastband und kontrolliert dabei Spannung, Frequenz, Öldruck, Kühlmitteltemperatur und Schutzfunktionen über den gesamten Lastbereich. Die werksseitige Standardgarantie deckt ein Jahr oder 1000 Betriebsstunden, je nachdem, was zuerst eintritt; Motor, Generator und Controller richten sich nach Kaufvertrag und Garantieunterlage.

## Senden Sie uns Ihre Lastliste und Messwerte

Wenn Ihr Generator bei Lastaufschlag auslöst, einbricht oder abstirbt, senden Sie uns die Controller-Messwerte, die Motor- und Geräte-lastliste, Betriebsstunden, Wartungshistorie für Kraftstoff und Öl sowie vorhandene Alarmcodes. Unser Ingenieurteam kann helfen zu unterscheiden, ob das Problem auf die Dimensionierung, eine Kraftstoff- oder Luftrestriktion, den Motoranlaufstrom oder einen Erreger- und Schutzfehler verweist, bevor der Service vor Ort organisiert wird.
