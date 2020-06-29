# Inhalt
- [13.05.](#1305)
- [20.05.](#2005)
- [27.05.](#2705)
- [03.06.](#0306)
- [10.06.](#1006)
- [17.06.](#1706)
- [24.06.](#2406)
- [Konsultation](#Konsultation)
- [01.07.](#0107)

# 13.05.
## Team
- ein Team war von Codebasis verwirrt, kein Fortschritt bei Issue
- Unklarheit, wie viel jeder arbeiten sollte
- Planning Poker hat (zu) lange gedauert => Zeitlimit von 5 min/Story setzen
- Teamfindung bei Pair Programming läuft noch nicht optimal
- Verwirrung bei Aufteilung der Arbeit
- wir machen Check-Ins und Retros
- Zeitschätzungen waren zu gering, Einarbeitung aufwendiger als erwartet
- wir versuchen, unsere Kommunikation auf die Retro zu fokussieren und weniger in der Telegram-Gruppe zu schreiben

## Kunde
- kein neues Feature vorstellbar
- wir schätzen die User Stories neu => beim nächsten Mal vor Kunden-/Tutorentreffen

## Tutor
- Arbeitszeit auf 5 h/Woche gesteigert => Budget von 12 PP-h/Woche
- wir gucken uns Tests in Squeak an

# 20.05.
## Team
- einige berichten von Arbeitsüberlastung durch andere Vorlesungen, weshalb wenig an Issues gearbeitet wurde
- wir führen ab jetzt eine Historie über Entscheidungen in Form dieses [Backlogs](https://github.com/hpi-swa-teaching/StatisticsWorkbench/wiki/Backlog "Definition Rekursion: siehe Rekursion")
- wir übernehmen die [Coding Standards](https://github.com/hpi-swa-teaching/StatisticsWorkbench/wiki/Backlog) und passen sie ggf. an
- wir führen Statistik über unsere Arbeitszeit und die Genauigkeit unserer Schätzungen: [Time Tracking](https://github.com/hpi-swa-teaching/StatisticsWorkbench/wiki/Time-Tracking)
- einen geteilten Kalender halten nicht alle für notwendig, weshalb wir ihn nicht einführen
- für Pull Requests sind Reviews verpflichtend
  - Pair-Programming-Team teilt einen Reviewer zu
  - Reviewer arbeitet Änderungen durch und wendet sich bei Rückfragen ans Team
- wir treffen uns wöchentlich von 13:45 bis 14:15 für eine Retro und zum allgemeinen Teambuilding

# 27.05.
## Team
- erste Features sind fertig
- Kreuzung am Ursprung bei negativen Werten noch nicht möglich, deutlich aufwendiger als erwartet
- Repo halb kaputt, Sandro war's 😉 
- Zweite Praktik: Collective Code Ownership (wir reviewen sowieso schon jeden Pull Request)

## Kunde
- Vorstellung der neuen Features lief suboptimal (Repo kaputt)
- erste Features abgenommen 🎉 

## Tutor 
- Refactoring-Pratik soll jetzt eingebracht werden => Umsetzung planen
- Feature Request von außen => Wie damit umgehen?
- Workflow für git festlegen => Welchen?
- nicht mehr mit Stunden schätzen => alternative Skala
- Verantwortlichkeiten klar verteilen => Wer ist für was verantwortlich?

# 03.06.
## Team
- [Coding Standards](https://github.com/hpi-swa-teaching/StatisticsWorkbench/wiki/Coding-Standards) wurden überarbeitet
- [Time Tracking](https://cryptpad.fr/sheet/#/2/sheet/edit/aD5zTLJjkz0k-PuZv0JaG35+/) wurde überarbeitet
- Verantwortlichkeiten:
  - Moderation Retro: Sandro
  - Überblick (Todo, Backlog): Jonathan
  - Moderation Planning Poker: Iyad
  - User Stories bearbeiten/organisieren: Jost
- bis Mi abends für Issue selbst assignen, sonst wird zugeteilt => Klarheit, ob der eigene Issue alleine bearbeitet werden soll
- Teams sind verantwortlich, dass Issue vor Kundentreffen auf Dev-Branch landet und halten ein Backup bereit
- Issues dürfen von Außenstehenden erstellt werden, Rückfragen über Issue-Kommentare, Abnahme durch Kunde
- neue Skala zum Schätzen: Abitur, Bachelor, Master, Doktor, Professor => Issue-Tag
- Refactoring umsetzen
  - im Review ist das Refactoring integriert
  - **aktiv** beim Bearbeiten der User Stories, wenn uns Stellen im Code auffallen
- als Workflow legen wir uns auf GitHub Flow (leicht modifiziert) fest
- wir organisieren die Issues zusätzlich durch GitHub-Meilensteine => Issue-Tag
- Pull Requests
  - High-Level-Erklärung (Beispiel, Screenshots, ...) als Kommentar hinzufügen: Was war das Problem? Wie testen?
  - am besten *zusätzlich* ein Example schreiben
  - Reviewer zusätzlich per Telegram benachrichtigen

# 10.06.
## Team
- aktive und noch nicht bearbeitete User Stories im [Board](https://github.com/hpi-swa-teaching/StatisticsWorkbench/projects/1) neu geschätzt
- Branches ohne Initialien-Präfix und ohne `origin/`
- Leerzeile am Dateiende wird beibehalten
- jeder soll bis zum nächsten Treffen ein Profilbild auf GitHub einstellen
- jeder soll seine Stunden bis Mi abends im [CryptPad](https://cryptpad.fr/sheet/#/2/sheet/edit/aD5zTLJjkz0k-PuZv0JaG35+/) eingetragen haben

## Kunde
- Examples sind sehr hilfreich
- wenn vorher fertig: mit Kunde sprechen statt irgendeine User Story anzufangen
- neue User Stories aus Wünschen direkt erstellen und vorlegen

## Tutor
- neue Metriken
  - Stories pro Sprint
  - Komplexität richtig geschätzt?
  - Outlier notieren
- Refactoring
  - am elegantesten: in User Story einbauen
  - Budget für eine Woche ggf. reduzieren (dem Kunden erklären)
  - Regeln aufstellen
  - Vorlesung dazu angucken (Was sagt Kent dazu?)
- Coding Standards
  - Fehler direkt fixen, wenn wir sie sehen
  - Kosten <=> Nutzen abwägen

# 17.06.
## Team
- Skala wird beibehalten
- fertige User Stories bis Mi 12:00 an Sandro schicken (dann an Kunde) => Kundentreffen beschleunigen
- Vortrag
  - [Folien](https://cryptpad.fr/slide/#/2/slide/edit/UyCLPAQpFhVVFyuRqL2bTrLJ/)
  - Trennung von Folieninhalt und Rednernotizen beachten
  - Verantworlichkeit für Folien aufgeteilt => bis So ausarbeiten

# 24.06.
## Team
- alle Methoden entsprechen jetzt den Coding Standards
- neuer Coding Standard: Leerzeile vor `^`, wenn letzte Zeile
- neuer Check-In: Gelerntes, Probleme, nächster Schritt
- mehr Architektur: bei Coding und Reviews drauf Wert legen, mehr Refactorn, separates Treffen
- [Vortrag](https://cryptpad.fr/slide/#/2/slide/edit/UyCLPAQpFhVVFyuRqL2bTrLJ/) diesen Sa vorbereiten: roter Faden, Kohärenz, reflektieren, immer tiefgründig nach "Wieso" fragen?

## Kunde
- Budget für diesen Sprint auf Master, Master und Bachelor gesetzt

## Tutor
- Theresa guckt sich Vortrag nach unserem Treffen und vor der Konsultation an
- Kommentar an Code-Abgabe: alle Dateien angefasst, aber nur Schönheitskorrektur und nicht architektonisches Refactoring


# Konsultation
- Meeting mit Patrick Rein bezüglich Präsi
- Datum, Veranstaltung, Gruppennummer auf Titelseite
- visuelle Stories ggf. zusammenfassen für mehr Übersichtlichkeit
- Folie 6 Dokumentation gut aber besser formulieren, oberste Anforderung nicht so (nicht sicher ob funktional noch qunatifizierbar) -> aber tzrotzdem Fair, Mittlere ohne Umwege besser formulieren (z.B. direkt)
- Folie 7 API Teil ganz gut
- Folie 9 Klassendiagramm Rollennamen, Kardinalitäten, Zentralere Klassen zentraler machen
- Folie 10 Klammern weg, **ohne Data String machen sondern mit OrderedCollection**
- Folie 11 auf Aktivitätsbalken achten, Balken beginnt erst wenn Pfeil reinkommt, gilt allgemein für Sequenzdiagramme. Folie 12 nicht so spannend. UpdateRasterSize Context beachten und deswegen Balken verlängern.
- Folie 15ff Übersichtsansicht nutzen und Überschriften erweitern oder kurzer beschreibender Satz ganz oben
- 17 inkonsistenz bei Stories, **die selbe Story nehmen**, Screenshot vom aktuellen Stand
- 19 Trennfolie bei Refactoring
- 20 kalter einsteig, zu viel Details. Zu Beginn refactoring und unser verständins davon erklären. Vielleicht schon theorie dort erklären
- 21 dann wie umgesetzt zeigen. "Hier ein konkretes Beispiel und wie wir es gemacht haben". Von generisch zu konkret
- 32 Wie wir es gemacht haben
- 31 Highlighten was (für uns) wichtig
- 32 **Beispiel aus Projekt einbringen** zum Beispiel zu mein code perfekt.
- 35 SWALint kann diese Pyramide nicht rendern, kann aber alle metriken bestimmen. TestCoverage kann man bestimmen
- 36 dazuschreiben ob gemessen oder geschätzt, tiefer auf die Zahlen eingehen, was sind die Schlussfolgerungen daraus
- 37 Themen der Issues nicht klar, eher Themenblöcke wählen
- 38 nicht ironisch verwenden
- 40 Reflektieren, was wir gelernt haben. Was wollen wir beibehalten, was müssen wir grundlegend beibehalten. Was würden wir im BP anders machen? Was würde ich mir selbst für SWT raten? Digitales Semester nice. Warum war Team Arbeit geregelter? Konkret bleiben, da ghe tmehr. S.h. Beispielvorträge
- Allgemein: genug material da, refactoring ist interessant, auf flow achten und auf gute überleitungen achten. Zuhörer nicht verlieren. Übt den Vortrag in Zoom setting. Zeitgefühl ist anders.

# 01.07.
## Team
- Feedback aus Konsultation einarbeiten
- Vortragende bestimmen
- Folien finalisieren
- Architektur-Refacoring planen: Was?, Wann?, Wie?
