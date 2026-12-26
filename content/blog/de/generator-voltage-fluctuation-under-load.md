---
title: "Dieselgenerator: Spannung schwankt oder bricht unter Last ein — eine praktische Diagnosereihenfolge"
date: "2026-12-26"
excerpt: "Eine unruhige Spannung am Dieselgenerator wird fast immer dem AVR angelastet, dabei ist der AVR nur eine von sieben möglichen Ursachen. Dieser Beitrag legt eine feste Messreihenfolge fest: die richtigen zwei Messpunkte, die „Frequenzprobe“, der Motorenzweig, der Erregerzweig, der Lastzweig und die Kurvenform — samt Toleranzen, nach denen entschieden wird, ob das Aggregat wirklich gestört ist."
image: "/images/blog/generator-voltage-fluctuation.jpg"
---

![Dieselaggregat in offener Ausführung mit Motor, Generator und Schaltschrank auf dem Grundrahmen in einer Montagehalle](/images/blog/generator-voltage-fluctuation.jpg)

Die Reklamation klingt jede Woche gleich, beschreibt aber zwei verschiedene Fehler. Manchmal ist es Bewegung: Die Lampen in der Werkstatt werden im Tagesverlauf heller und dunkler, die Zeigernadel des Spannungsmessers kommt nie zur Ruhe, und ein Spannungslogger zeigt ein langsames Wandern zwischen 388 und 412 V an einem Aggregat mit 400 V Nennspannung. Manchmal ist es ein Einbruch: Die Spannung steht exakt auf 400 V, bis ein Kompressor oder ein Schweißgerät einschaltet, dann fällt sie für ein bis zwei Sekunden ab und steigt wieder. Die erste Beschwerde ist ein Regelungsproblem. Die zweite ist meist ein Problem der Last oder der Erregungsreserve. Sie werden verwechselt, weil beide als „die Spannung ist nicht stabil“ gemeldet werden und weil auf beide oft mit einem neuen AVR geantwortet wird.

Wir tauschen weniger AVR aus, als Kunden erwarten. In den Serviceberichten von Aggregaten aus unserem Werk in Yangzhou endet unruhige Spannung am häufigsten an einer losen Messklemme, einer verschlissenen Kohlebürste, einer Luft ziehenden Kraftstoffleitung, einer überlasteten Phase oder einem Kabel, das für die Leitungslänge schon immer zu dünn war. Ein AVR-Tausch kaschiert das Symptom für ein paar Tage, wenn die echte Ursache eine intermittierende Klemme ist — deshalb kehrt dieselbe Beschwerde nach der nächsten Regenzeit zurück.

Was folgt, ist die Reihenfolge, mit der wir auf der Baustelle arbeiten, in der Abfolge, die die meisten Ursachen mit der geringsten Arbeit ausschließt. Sie setzt ein dreiphasiges Aggregat 400/230 V, 50 Hz voraus; die Logik gilt aber auch für 380 V, 415 V und 60 Hz.

## Wie sich ein gesundes Aggregat tatsächlich verhält

Bevor etwas als Störung bezeichnet wird, sollten die Werte eines gesunden Aggregats feststehen. Mit funktionierendem elektronischem Drehzahlregler und funktionierendem AVR gilt:

- **Beharrungszustand, gleichbleibende Last:** Leiterspannung etwa innerhalb ±1–2 % des Nennwerts und sicher innerhalb der ±5 %, die die meisten Lieferverträge zulassen.
- **Frequenz:** innerhalb ±0,5 % des Nennwerts, also 49,75–50,25 Hz bei einem 50-Hz-Aggregat. Ein mechanischer Regler darf bei einem Lastsprung etwas mehr zulassen, muss sich aber in wenigen Sekunden beruhigen.
- **Kurzzeitiger Einbruch beim Direktstart eines Motors:** ein Abfall um etwa 10–25 % der Nennspannung, der sich in ein bis zwei Sekunden erholt. Ein Einbruch in diesem Bereich ist normale Physik, kein Defekt.
- **Symmetrie zwischen den Phasen:** Phasenspannungen etwa 1–2 % auseinander bei ähnlichen Phasenströmen.

Kann die Anlage diese Schwellen nicht nennen, endet die Diskussion darüber, ob das Aggregat gestört ist, nie. Ein Inbetriebnahmeprotokoll mit diesen vier Messwerten unter bekannter Last ist mehr wert als jede spätere Meinung.

## Schritt 1 — An zwei Stellen messen, nicht an einer

Der häufigste verlorene Nachmittag wird mit der Prüfung eines Generators verbracht, der nie die Ursache war. Messen Sie die Spannung an den Generatorklemmen und noch einmal an der Last — zum gleichen Zeitpunkt und bei gleicher Last.

Ist die Klemmenspannung stabil und die Spannung an der Last niedrig, regelt der Generator korrekt, und der Fehler liegt in der Übertragung: Kabelquerschnitt gegenüber Länge, zu kleine Kabelschuhe, Aluminiumleiter auf Kupferschienen ohne bi-metallische Trennstelle oder eine lange Leitung bei hohem Strom, auf der ein Abfall von zwei bis drei Prozent als sichtbares Flackern erscheint. Der Spannungsabfall in der Zuleitung sollte bei Volllast unter etwa 3 % bleiben, auch auf langen Strecken unter 5 %. Messen Sie den Abfall, schätzen Sie ihn nicht, und messen Sie ihn unter echter Last statt im Leerlauf.

Bewegen sich beide Messwerte gemeinsam, sind der Generator oder seine Erregung beteiligt, und die weiteren Schritte gelten.

## Schritt 2 — Die Frequenz teilt den Fehler in zwei

Ein Messgerät, das Spannung und Frequenz gleichzeitig anzeigt, klärt die nächste Frage schnell — und es ist die Frage, die entscheidet, ob ein Mechaniker oder ein Elektriker gerufen wird.

| Was das Gerät zeigt | Wo der Fehler fast immer sitzt |
|---|---|
| Spannung und Frequenz bewegen sich gemeinsam | Motordrehzahl: Kraftstoffversorgung, Regler, Stellglied |
| Frequenz ruhig, Spannung wandert | Erregung: AVR, Kohlebürsten, Erreger, Messleitungen |
| Spannung bricht nur im Moment der Lasterhöhung ein | Anlaufstrom, Kabel, Generatorreserve |
| Eine Phase tief, die beiden anderen ruhig | Lastverteilung, Wicklung oder eine Phasenverbindung |
| Spannung hoch im Leerlauf, korrekt unter Last | Mess- oder Statikeinstellung, manchmal ein sterbender AVR |

Spannung und Frequenz hängen an der Motordrehzahl: Schwanken beide, meldet der Generator lediglich getreu ein Drehzahlproblem. Steht die Frequenz fest und der Spannungsmesser wandert, hält der Motor seine Drehzahl, und dem Generator wird schlicht nicht gesagt, was er tun soll.

## Schritt 3 — Der Motorenzweig: Pendeln, Luft und Kraftstoff

Ein Aggregat, das bei kleiner Last pendelt und unter Last ruhig wird, zieht meist Luft in die Kraftstoffanlage. Gehen Sie die Saugseite durch: Kraftstoffleitungen, Vorfiltergehäuse, Dichtungen der Handförderpumpe und den O-Ring am Filterkopf, der einmal zu oft wiederverwendet wurde. Ein teilweise verstopfter Filter verhält sich bei kleinem Durchfluss genauso und bei großem schlechter — prüfen Sie beide Betriebszustände.

Über die Kraftstoffanlage hinaus prüfen Sie den Regler. Ein elektronischer Regler mit verschmutztem Drehzahlaufnehmer, losem Stellgliedgestänge oder zu hoch eingestellter Verstärkung pendelt bei kleiner Last und wird mit steigender Last ruhiger. Bei mechanischen Reglern prüfen Sie das Spiel der Gestänge und den Ölstand im Reglergehäuse. Bei parallel laufenden Aggregaten zeigt sich eine Statik, die nie mit den anderen Maschinen abgeglichen wurde, als langsamer Austausch von Spannung und Frequenz zwischen den Aggregaten — genau das Bild eines AVR-Problems, bis man die Lastverteilung betrachtet.

## Schritt 4 — Der Erregerzweig, nach Wahrscheinlichkeit

Ist die Frequenz ruhig und die Spannung nicht, liegt die Ursache in der Erregerkette: Messleitungen, AVR, Bürstenapparat, Erreger, rotierender Gleichrichter und zuletzt die Wicklungen.

**Die Messleitungen** sind der Ort, an dem wir die meisten Fehler finden. Der AVR misst die Generatorausgangsspannung über zwei Leitungen, die oft im Klemmenkasten verlaufen, und eine schlecht verpresste Aderendhülse oder eine Schraube, die seit zwei Jahren warm wird, erzeugt genau das Symptom, das der Kunde „der AVR ist hin“ nennt: stundenlang stabil, dann ein Sprung, dann wieder stabil. Prüfen Sie die Messleitungen an beiden Enden, prüfen Sie, ob sie auf den Klemmen für die Spannung sitzen, für die das Aggregat verdrahtet ist, und prüfen Sie den Spannungsabfall im Messkreis selbst.

**Der AVR** kommt danach. Seine Trimmer für Stabilität und Statik fallen tatsächlich aus, und ein abgewichener Trimmer macht die Spannung nach einer Laständerung träge im Einregeln. Ein Tausch gegen ein nachweislich gutes Gerät ist eine zulässige Prüfung, aber erst nach Kontrolle von Messleitungen und Bürstenapparat — sonst erbt das neue Gerät denselben Fehler.

**Der Bürstenapparat** ist bei bürstenbehafteten Generatoren ein Verschleißteil, das sich wie ein Regelungsfehler verhält. Bürsten, die auf die Hälfte ihrer ursprünglichen Länge abgenutzt sind, eine Feder, die Spannung verloren hat, ein Schleifring mit fleckigem Film oder eine Bürste, die nicht über die ganze Fläche aufliegt, ergeben eine Spannung, die bei einer Last stimmt und bei einer anderen nicht. Sehen Sie sich die Ringe bei stehender Maschine an und die Bürstenstirnflächen — auf Ausbrüche oder spiegelnden Glanz an nur einer Stelle.

**Erreger und rotierender Gleichrichter** folgen. Eine sterbende Diode im rotierenden Gleichrichter zeigt sich typischerweise als Spannung, die niedrig ist und mit steigender Last zunehmend unruhig wird; gefunden wird sie durch Diodenprüfung, nicht durch Reglertausch.

**Die Wicklungen** stehen am Ende, weil sie am unwahrscheinlichsten und am teuersten zu verurteilen sind. Eine Isolationswiderstandsmessung bei stehender Maschine, verglichen mit dem Inbetriebnahmeprotokoll, zeigt, ob Feuchtigkeit in die Maschine gelangt ist. Eine Wicklung, die nach langer Standzeit Feuchtigkeit aufgenommen hat, regelt schlecht und kann ihren Restmagnetismus ganz verlieren.

## Schritt 5 — Gar keine Spannung nach langer Standzeit

Das ist ein anderer Fehler mit demselben Namen. Ein bürstenloser Generator, der monatelang stand, kann seinen Restmagnetismus verlieren und dann beim Motorstart gar nichts liefern, egal was der AVR tut. Bestätigen Sie, dass das Aggregat auf Nenndrehzahl läuft, der Ausgangsleistungsschalter geschlossen ist und der AVR Versorgung hat; dann magnetisieren Sie das Feld nach Vorgabe des Generatormaschinisten. Die Feldmagnetisierung stellt das Feld wieder her, aber wenn sie jede Saison wiederholt werden muss, ist die eigentliche Aufgabe ein Trocknungsverfahren und eine Prüfung der Maschinenisolation — nicht eine weitere Magnetisierung.

## Schritt 6 — Spannung fällt nur beim Auftreten von Last

Ein Aggregat, das die Spannung im Leerlauf perfekt hält, unter Last absackt und nach dem Abschalten der Last wieder hochkommt, spricht über Reserve und nicht über Regelung.

Beginnen Sie bei der Last. Ein Asynchronmotor im Direktstart nimmt für den Bruchteil einer Sekunde das Fünf- bis Siebenfache seines Nennstroms auf, und ein nur für die Betriebslast ausgelegtes Aggregat zeigt diesen Einschaltstrom als tiefen Einbruch. Sanftanlasser, Sterndreieck-Start und Frequenzumrichter senken den Einschaltstrom und mit ihm den Einbruch — und sie sind meist billiger als ein größerer Generator.

Dann prüfen Sie die Zuleitung, denn ein Kabel, das bei Betriebsstrom an der Grenze liegt, kann während eines Anlaufs weit außerhalb seiner Grenzen sein. Dann sehen Sie sich die Maschine an: Ein Generator, dessen Baugröße eng an die kW des Motors angepasst wurde, hält die Spannung unter gleichbleibender Last und kämpft beim Motoranlauf, einfach weil Kurzschlussleistung und Subtransientreaktanz für den Betriebsfall ausgelegt sind. Ein Aggregat mit einer größeren Generatorbaugröße als der Motor streng braucht, startet bei gleichem Motor weicher — deshalb geben manche Käufer die Generatorbaugröße getrennt von der Motorleistung vor.

Und schließlich prüfen Sie die Last gegen den Nennwert. Ein Aggregat mit 400 V, das über seine Hauptlast hinaus belastet wird, sackt ab, weil es mehr liefern soll, als verkauft wurde. Klemmen Sie den Strom auf allen drei Phasen, summieren Sie die kW und vergleichen Sie mit dem Typenschild, nicht mit der Zahl auf der Bestellung.

## Schritt 7 — Kurvenform, Oberschwingungen und Neutralleiter

Moderne Lasten verzerren die Spannung, ohne dass das Aggregat gestört ist. Frequenzumrichter, USV-Gleichrichter, LED-Treiber und Schweißinverter nehmen Strom in kurzen Impulsen auf, und die entstehende Abflachung erscheint auf einem gewöhnlichen Messgerät als Spannung, die nie ganz ihren Scheitelwert erreicht. Arbeiten Sie mit einem Echt-Effektivwert-Messgerät, und wenn die Kurve sichtbar verzerrt ist, behandeln Sie den Messwert als Symptom der Last und nicht der Maschine.

In einem Dreiphasen-Vierleitersystem können einphasige elektronische Lasten den Neutralleiterstrom über das hinaus treiben, was eine oberflächliche Prüfung erwartet. Ein warmer Neutralleiter, eine verfärbte Klemme oder eine Spannung, die sich zwischen den Phasen nur bei laufender Bürotechnik unterscheidet, deuten auf die Verteilung und nicht auf die Erzeugung. Verteilen Sie die einphasige Last neu über die Phasen, bevor Sie den Generator anfassen.

## Ein Aufnahmeblatt, das die Diskussion beendet

Jeder dieser Zweige lässt sich leichter mit gleichzeitig erhobenen Daten entscheiden. Das Blatt, um dessen Ausfüllen wir Kunden bitten, hat acht Zeilen: Datum und Betriebsstunden; Last in kW und Strom je Phase; Spannung je Phase an den Klemmen; Spannung am Lastende; Frequenz; ob im Leerlauf, bei Teillast oder Volllast gemessen wurde; Umgebungstemperatur; und jede kürzliche Reparatur. Zwei Messreihen, eine vor und eine nach einer Änderung, machen aus einer zweiwöchigen Diskussion einen einzigen Besuch.

## Reparieren, einstellen oder anders auslegen

Die Diagnose endet mit einer von drei Antworten. Es ist ein Fehler, und es wird eine Klemme, eine Bürste, ein Filter oder eine Diode getauscht. Es ist eine Einstellung, und AVR-Stabilität, Reglerverstärkung oder Statik werden an einer Lastbank angepasst. Oder es ist eine Auslegung, die nicht zur Aufgabe passt, und die ehrliche Antwort lautet, dass die Anlage eine größere Generatorbaugröße, eine kürzere Zuleitung oder einen weicheren Anlauf braucht statt eines weiteren Reglers.

Wir sagen einem Kunden lieber die dritte Antwort, als ihm einen vierten AVR zu verkaufen. Aggregate aus unserem Werk in Yangzhou werden mit einer Aufnahme von Spannung, Frequenz und Last unter bekannter Last in Betrieb genommen, und an dieser Aufnahme wird jede spätere Reklamation gemessen. Wenn Ihr Aggregat ein Spannungsproblem zeigt, senden Sie uns die Last, bei der es auftritt, die beiden Messwerte — Klemmen und Lastende — und die Frequenz im selben Moment; wir können Ihnen meist sagen, an welchem Zweig der Reihenfolge zu arbeiten ist, bevor jemand zur Anlage fährt. [Get a Quote](/contact)
