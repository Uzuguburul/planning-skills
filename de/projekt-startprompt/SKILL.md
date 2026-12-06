---
name: projekt-startprompt
description: Nur auf ausdrücklichen Aufruf verwenden (Pi /skill:projekt-startprompt, opencode /projekt-startprompt), nie von selbst. Phase 3 von 3 der Projektplanung - für jeden Teil eines zerlegten Projekts einen in sich geschlossenen Startprompt samt Startbefehl für Pi und opencode erzeugen. Arbeitet in Etappen; derselbe Aufruf setzt die Arbeit fort.
disable-model-invocation: true
license: MIT
---

# Projekt-Startprompt (Phase 3 von 3)

Für jeden Teil schreibst du eine Datei `STARTPROMPT.md`. Diese übergibt der Nutzer einem
**frisch gestarteten Agenten im Zielordner**. Der Agent kennt nichts außer diesem Prompt
und dem Inhalt des Zielordners. **Du baust nichts.**

## Lesen und Schreiben (immer gültig)

- **Lesen nur:** den Ordner `<name>/` und die Dateien in `references/` dieses Skills. Die
  Planungswerkstatt liest und durchsuchst du nicht: eigene Notizen des Nutzers in der
  Planungswurzel (z. B. Konzept- oder Befund-Dateien), den Ordner `skills/`, die
  Planungen anderer Projekte und Einstellungsordner wie `~/.config`, `~/.agents`, `~/.pi`.
- **Dateien schreiben nur mit dem write- oder edit-Werkzeug**, nie per Bash (kein
  `cat <<EOF`, kein `echo … >`, kein Skript). Das gilt auch, wenn dieselbe Korrektur in
  mehreren Dateien nötig ist: dann je Datei ein edit. Bash nur zum Lesen (`ls`, `cat`,
  `head`, `grep`), für `git` und für die Selbstprüfung.
- **Was eine spätere Sitzung braucht, steht in einer Datei**, nie nur in deiner Antwort.
- **Nach einer Komprimierung** (der bisherige Verlauf ist durch eine Zusammenfassung
  ersetzt) zuerst `UEBERSICHT.md` und die Dateien dieser Etappe neu lesen. Nichts aus der
  Erinnerung ergänzen.

## Etappen
Die Startprompts sind zusammen zu groß für eine Sitzung. Du schreibst deshalb **höchstens
vier Startprompts je Sitzung**, immer mit demselben Aufruf:
- Fehlen noch Startprompts: die nächsten (höchstens vier) schreiben, prüfen, committen,
  anhalten.
- Ist der letzte Startprompt geschrieben: in derselben Etappe die Startbefehle in
  `UEBERSICHT.md` eintragen (Schritt 3).
- Sind alle Startprompts und die Startbefehle da: fragen, ob etwas überarbeitet werden
  soll.

## Schritt 1: Voraussetzung prüfen
- Planungswurzel = aktueller Arbeitsordner. Ermittle den **absoluten Pfad** mit `pwd`,
  du brauchst ihn für die Startbefehle.
- **Richtiger Startordner?** Enthält der Arbeitsordner selbst eine `ENTWURF.md`,
  `UEBERSICHT.md` oder Ordner `teil-NN/`, bist du in einem Projekt-Planungsordner statt in
  der Planungswurzel. Dann **halte an** und sag: „Bitte die Sitzung beenden und im
  Elternordner `<absoluter Pfad des Elternordners>` neu starten.“ Arbeite nicht von hier
  aus weiter.
- Lies `<name>/UEBERSICHT.md`. Steht dort nicht `Planungsstand: geprüft`, brich ab und
  sag, dass Phase 2 noch nicht abgeschlossen ist (Pi `/skill:projekt-zerlegen <name>`,
  opencode `/projekt-zerlegen <name>`).
- Prüfe, dass es für jeden Teil der Übersicht eine `<name>/teil-NN/PLAN.md` gibt. Fehlt
  etwas, brich ab und nenne die Lücke.
- Stelle fest, welche `teil-NN/STARTPROMPT.md` es schon gibt, und nenne dem Nutzer, welche
  du in dieser Sitzung schreibst.
- Nur für den letzten Teil: Lies in `<name>/ENTWURF.md` den Abschnitt „Abnahme“.

## Schritt 2: Startprompts schreiben
Lies `references/STARTPROMPT-vorlage.md`. Schreibe je Teil `<name>/teil-NN/STARTPROMPT.md`:
- Fülle alle Platzhalter aus. Es darf **kein `<…>` übrig bleiben**.
- Füge den **vollständigen Inhalt** von `teil-NN/PLAN.md` an der markierten Stelle ein,
  wörtlich, nicht gekürzt. Der Agent soll für seinen Auftrag nichts außerhalb des
  Zielordners lesen müssen (Ausnahme: Prüfungen, die der Plan ausdrücklich verlangt).
- **Teil 01:** Der Abschnitt „Vorher“ enthält die Git-Einrichtung (siehe Vorlage).
- **Ab Teil 02:** Der Abschnitt „Vorher“ verlangt, zuerst
  `planung/UEBERGABE-teil-<NN-1>.md` zu lesen und zu prüfen, dass der Tag `teil-<NN-1>`
  existiert.
- **Letzter Teil:** Füge im Abschnitt „Ende des Teils“ die Gesamtabnahme aus dem Entwurf
  ein, so dass sie **ohne den Entwurf prüfbar** ist: jedes Kriterium ausgeschrieben, keine
  Verweise auf Abschnitte oder Tabellen von `ENTWURF.md` (der liegt nicht im
  Arbeitsordner).
- **Projektart Dokumentation:** Regel 8 der Arbeitsregeln einsetzen; bei Software die
  Markierung samt Regel 8 weglassen.
Prüfe und committe jeden Startprompt (Schritt 4), bevor du den nächsten schreibst.

## Schritt 3: Startbefehle in UEBERSICHT.md eintragen (letzte Etappe)
Ersetze den Abschnitt „Startbefehle“ in `<name>/UEBERSICHT.md` durch den folgenden Block,
mit dem absoluten Pfad aus Schritt 1 und dem Zielordner aus dem Entwurf. Für Teil 01:

````markdown
## Startbefehle

Jeder Befehl ist eine einzige Zeile: in die Zeile kopieren, Enter.

Teil 01, mit Pi:
```bash
mkdir -p <Zielordner> && cd <Zielordner> && pi @<Planungswurzel>/<name>/teil-01/STARTPROMPT.md
```
Teil 01, mit opencode:
```bash
mkdir -p <Zielordner> && cd <Zielordner> && opencode --prompt "$(cat <Planungswurzel>/<name>/teil-01/STARTPROMPT.md)"
```
````

Für jeden weiteren Teil dieselben zwei Befehle ohne `mkdir -p <Zielordner> && `. Davor
steht der Hinweis: „Erst starten, wenn Teil <NN-1> fertig ist (und, falls vorgesehen,
vom Prüfmodell geprüft).“ `cd` und Agent stehen bewusst in **einer** Zeile: So kann der
Agent nicht in einem anderen Ordner starten als dem Zielordner.

## Schritt 4: Selbstprüfung
Je Startprompt:
- Kein Platzhalter `<…>` aus der Vorlage mehr übrig?
- Enthält er den ganzen Plan seines Teils, Zeichen für Zeichen? Prüfe mit `grep -F`, dass
  die erste und die letzte Zeile von `teil-NN/PLAN.md` im Startprompt stehen.
- Keine fremden Schriftzeichen:
  `grep -nP '[\x{0400}-\x{04FF}\x{0600}-\x{06FF}\x{3000}-\x{30FF}\x{4E00}-\x{9FFF}\x{AC00}-\x{D7AF}\x{FF00}-\x{FFEF}]' <datei>`
  → erwartet: keine Ausgabe.
Für die Startbefehle (letzte Etappe):
- Prüfe je Teil mit `grep -c 'teil-NN/STARTPROMPT.md' <name>/UEBERSICHT.md` → `2`
  (eine Zeile für Pi, eine für opencode).
- Die Befehle **nicht** als ganze Zeile suchen (`grep -Fx '… pi @…'`) und nie mit Mustern
  über Programmnamen (`pi`, `opencode`, `bash`, `sh`): Sicherheitsregeln sperren
  Programmaufrufe auch als Text in einem Suchmuster. Die Ganzzeilen-Prüfung macht das
  Prüfmodell oder der Nutzer.
- Pfade absolut? Jeder Befehl eine einzige Zeile mit `cd <Zielordner> && `?

## Schritt 5: Commit und Abschluss jeder Etappe
`git add <name>/ && git commit -m "<name>: Startprompts NN–MM"` (in der letzten Etappe
`… und Startbefehle`). Kein Tag. Lies vor der Antwort `git log --oneline -5` und
`<name>/UEBERSICHT.md` (Zeile `Planungsstand:`) neu, auch wenn du dich zu erinnern glaubst,
und nenne nur, was dort steht. Antworte:
- wenn noch Startprompts fehlen:
  > Startprompts NN–MM geschrieben. Nächster Schritt: **neue Sitzung** in
  > `<Planungswurzel>` starten und **denselben Aufruf** wiederholen: in Pi
  > `/skill:projekt-startprompt <name>`, in opencode `/projekt-startprompt <name>`.
- nach der letzten Etappe:
  > Planung abgeschlossen. Teil 01 startest du in einem Terminal mit einer dieser Zeilen:
  > <beide Startbefehle für Teil 01 aus der Übersicht>
  > Die Startbefehle in `UEBERSICHT.md` sind nur per Teilnummer geprüft; die ganzen Zeilen
  > prüft das Prüfmodell oder du.

  Ist laut Entwurf vor dem Start eine Prüfung durch das Prüfmodell vorgesehen, füge hinzu:
  > Laut Entwurf prüft das Prüfmodell (<Prüfmodell aus dem Entwurf>) vor dem Start von
  > Teil 01.

## Nicht tun
- Eine Sperre durch eine Sicherheitsregel **nie umformulieren oder umgehen** (z. B. anderer
  Befehl, anderer Pfad, Umweg über `cd`). Halte an, nenne dem Nutzer **jeden** Versuch
  (auch die gesperrten) und frage ihn.
- Nie nach Programmnamen suchen (`bash`, `sh`, `pi`, `opencode`), auch nicht als Text in
  einem `grep`-Muster: Sicherheitsregeln sperren das wie einen Aufruf.
- Keine Dateien außerhalb von `<name>/` anlegen, auch nicht zum Ausprobieren oder in
  `/tmp`. Nachrechnen nur ohne Dateien (z. B. `python3 -c` mit einer Liste von Namen).
- Den Zielordner nicht anlegen und nichts darin ändern.
- Pläne nicht inhaltlich ändern. Fällt dir ein Fehler auf, melde ihn dem Nutzer.
- Keinen Teil selbst starten oder umsetzen.

---
Grundlage: Abbruchregeln und Fortschrittsprotokoll nach „executing-plans“ aus
obra/superpowers (MIT, Jesse Vincent). Details siehe NOTICE.md des Skill-Repos.
