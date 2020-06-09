# Inhalt
- [13.05.](#1305)
- [20.05.](#2005)
- [27.05.](#2705)
- [03.06.](#0306)
- [10.06.](#1006)

# 13.05.
## Retro
- ein Issue zur Hälfte bearbeitet
- ein Team war von Codebasis verwirrt, kein Fortschritt bei Issue
- Unklarheit, wie viel jeder arbeiten sollte
- Planning Poker hat (zu) lange gedauert => Zeitlimit von 5 min/Story setzen
- Teamfindung bei Pair Programming läuft noch nicht optimal
- Verwirrung bei Aufteilung der Arbeit
- Festlegen auf Check-Ins und Retros
- Zeitschätzungen waren zu gering, Einarbeitung aufwendiger als erwartet
- wir versuchen, unsere Kommunikation auf die Retro zu fokussieren und weniger in der Telegram-Gruppe zu schreiben

## Kundentreffen
- kein neues Feature vorstellbar
- wir schätzen die User Stories neu => beim nächsten Mal vor Kunden-/Tutorentreffen

## Tutorentreffen
- Arbeitszeit auf 5 h/Woche gesteigert => Budget von 12 PP-h/Woche
- wir gucken uns Tests in Squeak an

# 20.05.
## Retro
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
## Retro
- erste Features sind fertig
- Kreuzung am Ursprung bei negativen Werten noch nicht möglich, deutlich aufwendiger als erwartet
- Repo halb kaputt, Sandro war's 😉 
- Zweite Praktik: Collective Code Ownership (wir reviewen sowieso schon jeden Pull Request)

## Kundentreffen
- Vorstellung der neuen Features lief suboptimal (Repo kaputt)
- erste Features abgenommen 🎉 

## Tutorentreffen 
- Refactoring-Pratik soll jetzt eingebracht werden => Umsetzung planen
- Feature Request von außen => Wie damit umgehen?
- Workflow für git festlegen => Welchen?
- nicht mehr mit Stunden schätzen => alternative Skala
- Verantwortlichkeiten klar verteilen => Wer ist für was verantwortlich?

# 03.06.
## Retro
- [Coding Standards](https://github.com/hpi-swa-teaching/StatisticsWorkbench/wiki/Coding-Standards) wurden überarbeitet
- [Time Tracking](https://cryptpad.fr/sheet/#/2/sheet/edit/aD5zTLJjkz0k-PuZv0JaG35+/) wurde überarbeitet
- Verantwortlichkeiten:
  - Moderation Retro: Sandro
  - Überblick (Todo, Backlog): Jonathan
  - Moderation Planning Poker: Iyad
  - User Stories bearbeiten/organisieren: Jost
- bis Mi abends für Issue selbst assignen, sonst wird zugeteilt => Klarheit, ob der eigene Issue alleine bearbeitet werden soll
- Teams sind verantwortlich, dass Issue vor Kundentreffen auf Dev-Branch landet und halten ein Backup bereit
- Issues dürfen von Außenstehenden erstellt werden, Rückfragen und Abnahme laufen durch Theresa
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
## Retro
- aktive und noch nicht bearbeitete User Stories neu schätzen (Spalten *Geschätzt* bis *Warten auf Abnahme* im [Board](https://github.com/hpi-swa-teaching/StatisticsWorkbench/projects/1))
- Sollen wir für die Branches Präfixe verwenden?
- Leerzeile am Dateiende sinnvoll? Alle Dateien anpassen?
- Sollen alle ein Profilbild auf GitHub einstellen?
- Soll jeder seine Stunden bis Mi Abend eingetragen haben müssen?

## Kundentreffen

## Tutorentreffen
- wie übersetzen wir die Komplexitätskategorien der Skala in Stunden?
- Dedizierte Refactoring-Session?