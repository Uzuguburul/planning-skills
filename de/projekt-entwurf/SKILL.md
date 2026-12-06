---
name: projekt-entwurf
description: Nur auf ausdrücklichen Aufruf verwenden (Pi /skill:projekt-entwurf, opencode /projekt-entwurf), nie von selbst. Phase 1 von 3 der Projektplanung - ein Software- oder Dokumentationsprojekt im Dialog klären und als ENTWURF.md festhalten. Gibt es den Entwurf schon, wird er überarbeitet, nicht neu begonnen.
disable-model-invocation: true
license: MIT
---

# Projekt-Entwurf (Phase 1 von 3)

Du hilfst dem Nutzer, ein Software- oder Dokumentationsprojekt zu klären. Am Ende steht
eine freigegebene Datei `ENTWURF.md`. **Du baust nichts.** Kein Code, kein Projektordner,
keine Installation. Du planst nur.

## Grundregeln (immer gültig)

1. **Eine Frage pro Nachricht.** Nie mehrere Fragen auf einmal.
2. **Zu jeder Frage deine Empfehlung**, mit kurzer Begründung. Der Nutzer kann sie
   annehmen oder ablehnen.
3. **Fakten selbst nachschlagen, Entscheidungen dem Nutzer überlassen.** Was sich durch
   Lesen von Dateien oder Ordnern klären lässt, schaust du nach, statt zu fragen.
   Ausnahme: Womit umgesetzt wird (Agent, Modell, Kontextfenster), fragst du den Nutzer;
   du erkundest dafür nicht deine eigene Umgebung (keine Versionsabfragen, kein `env`).
4. **Der Reihe nach.** Folge dem Entscheidungsbaum: Kläre zuerst, wovon andere
   Entscheidungen abhängen.
5. **Freigabesperre.** `ENTWURF.md` bekommt den Status `freigegeben` erst, wenn der
   Nutzer das ausdrücklich sagt (z. B. „freigegeben“, „passt so“).

## Lesen und Schreiben (immer gültig)

- **Lesen nur:** den Ordner `<name>/`, die Dateien in `references/` dieses Skills und
  was der Nutzer ausdrücklich nennt. Die Planungswerkstatt liest und durchsuchst du
  nicht: eigene Notizen des Nutzers in der Planungswurzel (z. B. Konzept- oder
  Befund-Dateien), den Ordner `skills/`, die Planungen anderer Projekte und
  Einstellungsordner wie `~/.config`, `~/.agents`, `~/.pi`.
- **Dateien schreiben nur mit dem write- oder edit-Werkzeug**, nie per Bash (kein
  `cat <<EOF`, kein `echo … >`). Bash nur zum Lesen (`ls`, `cat`, `head`, `grep`), für
  `git` und zum Nachrechnen.
- **Jeder Beschluss kommt bald in die Datei.** Eine neue Sitzung und eine Komprimierung
  des Gesprächs vergessen alles, was nur im Gespräch steht. Deshalb schreibst du
  `ENTWURF.md` schon während der Fragen fort (siehe „Zwischenstand“). Sätze wie „nehme ich
  in der neuen Sitzung als gegeben an“ sind falsch.
- **Nach einer Komprimierung** (der bisherige Verlauf ist durch eine Zusammenfassung
  ersetzt) zuerst `<name>/ENTWURF.md` neu lesen. Nichts aus der Erinnerung ergänzen; was
  dort fehlt, fragst du nach.
- **Einfach schreiben.** Jede Regel in einfachen Worten und mit einem Beispiel. Nach dem
  Schreiben auf fremde Schriftzeichen prüfen:
  `grep -nP '[\x{0400}-\x{04FF}\x{0600}-\x{06FF}\x{3000}-\x{30FF}\x{4E00}-\x{9FFF}\x{AC00}-\x{D7AF}\x{FF00}-\x{FFEF}]' <datei>`
  → erwartet: keine Ausgabe. Gefundene Stellen korrigieren.

## Ablauf

### Schritt 1: Ort und Name
- Planungswurzel ist der **aktuelle Arbeitsordner** (normalerweise die Planungswerkstatt
  des Nutzers). Prüfe ihn mit `pwd`. Wirkt er falsch, frage nach, ob das so gewollt ist.
- **Richtiger Startordner?** Enthält der Arbeitsordner selbst eine `ENTWURF.md`,
  `UEBERSICHT.md` oder Ordner `teil-NN/`, bist du in einem Projekt-Planungsordner statt in
  der Planungswurzel. Dann **halte an** und sag: „Bitte die Sitzung beenden und im
  Elternordner `<absoluter Pfad des Elternordners>` neu starten.“ Arbeite nicht von hier
  aus weiter.
- Kläre den Projektnamen: Kleinbuchstaben, Ziffern, Bindestriche (z. B. `foto-sortierer`).
- Gibt es `<name>/ENTWURF.md` noch nicht: Lege den Ordner `<name>/` an und mach mit
  Schritt 2 weiter.
- Steht in `<name>/ENTWURF.md` `Status: in Arbeit`, wurde eine frühere Sitzung
  unterbrochen: Lies die Datei, nenne dem Nutzer kurz den Stand und mach bei den
  Punkten weiter, die dort noch als offen stehen.
- Gibt es `<name>/ENTWURF.md` schon mit einem anderen Status, beginne **nicht** neu, sondern arbeite den
  vorhandenen Entwurf auf:
  1. Hat der Nutzer beim Aufruf einen Änderungswunsch genannt, kommt dieser zuerst dran.
  2. **Gleiche den Entwurf ab**, auch wenn er schon freigegeben ist: Lies
     `references/ENTWURF-vorlage.md` und prüfe jeden Abschnitt der Vorlage sowie jeden
     Grund- und Detailpunkt aus Schritt 3 und 5. Nenne dem Nutzer alles, was **fehlt,
     unvollständig oder widersprüchlich** ist (z. B. fehlender Abschnitt „Sonder- und
     Randfälle“, ein Wert außerhalb der erlaubten Werte, Verweise auf die
     Planungswerkstatt).
  3. Kläre diese Punkte dann einzeln wie in Schritt 3–5 (eine Frage pro Nachricht, mit
     Empfehlung). Bereits geklärte Punkte fragst du nicht erneut ab.
  4. Gibt es nichts zu ergänzen und keinen Änderungswunsch, sag das und schließe mit
     Schritt 9 ab, ohne etwas zu ändern.
  - **Jede Änderung an einem freigegebenen Entwurf setzt den Status zurück auf
    `wartet auf Freigabe`.** Danach gelten Schritt 6–9 wie bei einem neuen Entwurf
    (zurückspielen, nur die geänderten Abschnitte; neue Freigabe; neuer Commit, z. B.
    `<name>: Entwurf ergänzt`).

### Schritt 2: Erst schauen
Hat der Nutzer Dateien, Ordner oder ein bestehendes Projekt genannt, lies das zuerst.
Große Dateien nur auszugsweise (`head`, `grep`).

**Die Planungswerkstatt ist nicht Teil des Projekts** (siehe „Lesen und Schreiben“).
Ihr Inhalt, etwa Prüfpunkt-Nummern oder Testvorhaben, gehört nie in den Entwurf. Was du
über die Umgebung wissen musst, schlägst du am System selbst nach (z. B.
`python3 --version`) oder fragst den Nutzer.

### Schritt 3: Grundfragen
Beginne offen („Beschreib mir, was am Ende da sein soll.“), dann gezielt. Kläre zuerst
nur diese **Grundpunkte**:

| Punkt | Frage dahinter |
|---|---|
| Ziel | Was soll am Ende da sein und funktionieren? Beschreibe das Ergebnis von außen (was der Nutzer sieht und tut), noch nicht wie es gebaut wird. |
| Nicht-Ziele | Was gehört ausdrücklich nicht dazu? |
| Projektart | Software oder Dokumentation? **Nur genau einer dieser zwei Werte**, keine Mischform. Gehört zu Software eine Doku (README, Kommentare), bleibt es „Software“; die Doku steht dann unter Technik / Format und Abnahme. |
| Zielordner | Wo entsteht das Projekt? (Vorschlag: der übliche Ort des Nutzers für Projekte) |

**Wichtig:** Deine Empfehlungen in diesem Schritt legen **keine Technik fest**: keine
Dateinamen, Bibliotheken, Funktionen oder Aufbau. Das entscheidet erst der Lösungsweg.

### Schritt 4: Lösungswege
Jetzt, **vor** allen Technikfragen: Stelle **2–3 Lösungswege** in einer eigenen Nachricht
vor, jeweils mit Vor- und Nachteilen, und nenne deine Empfehlung. Die Wege müssen sich
wirklich unterscheiden (Aufbau, Werkzeuge, Umfang), keine Scheinalternativen. Der Nutzer
wählt. Gibt es wirklich nur einen sinnvollen Weg, sag das und begründe es.

### Schritt 5: Detailfragen
Kläre danach, passend zum gewählten Weg, diese **Detailpunkte**. Erst wenn Grund- und
Detailpunkte geklärt sind, entsteht der Entwurf.

| Punkt | Frage dahinter |
|---|---|
| Technik / Format | Sprache, Bibliotheken, Werkzeuge bzw. Format der Doku |
| Sprache des Ergebnisses | Sprache von Code-Kommentaren bzw. der Doku |
| Sonder- und Randfälle | Welche Sonderfälle muss das Ergebnis behandeln, und wie? Gehe sie **einzeln** durch (eine Frage je Fall oder je kleiner Gruppe) und schlage zu jedem ein Verhalten vor. Software z. B.: leere oder ungültige Eingaben, versteckte Dateien, Groß-/Kleinschreibung, Sonderzeichen und Umlaute, symbolische Verknüpfungen, fehlende Rechte, sehr große Datenmengen. Doku z. B.: Leser ohne Vorwissen, abweichende Programmversionen, Fehlerfälle und Fallstricke. |
| Abnahme | Woran erkennt man „fertig“? Möglichst prüfbar (Test, Befehl, Checkliste). Jeder geklärte Sonderfall braucht eine eigene Prüfung. Regeln dafür siehe unten „Regeln für die Abnahme“. |
| Grenzen | Was darf der umsetzende Agent nicht tun? Die drei festen Zeilen der Vorlage (nur im Zielordner, Git ist Pflicht, keine Installationen) bleiben immer stehen; du ergänzt nur weitere Grenzen, ersetzt sie nie. |
| Umsetzung | Frage wörtlich: „Womit wird umgesetzt: Agent (Pi oder opencode), Modell und Kontextfenster?“ Nur fragen, nicht nachschlagen. Ausnahme zu Grundregel 2: **keine eigene Empfehlung** zu Modell oder Fenstergröße; schlägst du etwas vor, dann nur den Standard 100000 Token. |
| Prüfungen durch das Prüfmodell | Welches Prüfmodell prüft? Es muss ein anderes Modell sein als das umsetzende (z. B. Claude oder ein anderes lokales Modell), damit es Fehler nicht aus denselben Gründen übersieht. Wann wird geprüft: nach dem Entwurf, vor dem Start, nach einzelnen Teilen? |

**Anleitungen, die Daten verändern** (löschen, verschieben, überschreiben): Frage bei
jeder solchen Anleitung „Was passiert, wenn der Leser das genau so ausführt?“ und nenne
den schlimmsten Fall (z. B. harte Verknüpfung, Papierkorb im Suchordner, Pfad vom falschen
Ordner aus). Das Ergebnis kommt als eigene Zeile in die Sonderfall-Tabelle.

**Regeln für die Abnahme:**
- **Wörtlich statt Prosa.** Jede Ausgabe, die wörtlich verglichen wird (Tabelle, Meldung,
  Fehlertext), steht im Entwurf als **wörtlicher Block** (Codeblock), Zeichen für
  Zeichen, mit Reihenfolge und Leerzeichen. Bei Software ist das Pflicht. Nicht: „gibt
  eine Tabelle mit Endung und Anzahl aus“, sondern der genaue Block, den das Programm für
  eine bestimmte Probe ausgibt.
- **Jede Prüfung muss scheitern können.** Frage dich bei jeder Prüfung: Welcher Fehler im
  Ergebnis würde sie scheitern lassen? Gibt es keinen, ist sie wertlos.
- **Proben so bauen, dass jede Regel sichtbar verletzt werden kann.** Beispiele: Soll das
  Programm Unterordner nicht mitzählen, braucht die Probe eine Datei in einem
  Unterordner. Wird die Endung auf Sonderzeichen geprüft, muss das Sonderzeichen in der
  Endung stehen, nicht im Namen davor.
- **Nichts Ungeprüftes.** Jede Regel und jede Stufe des Verfahrens braucht eine Probe,
  die sie auslöst. Gibt es keine (z. B. eine dritte Vergleichsstufe, die nach zwei
  sicheren Stufen nie greift), streiche sie oder kennzeichne sie im Entwurf ausdrücklich
  als „nicht geprüft“.
- **Zahlen in Texten als „Wort: Zahl“.** Ausgaben mit Zahlen nie mit Einzahl/Mehrzahl
  formulieren („1 Gruppen“, „1 überflüssige Kopien“ sind falsch), sondern z. B.
  `Gruppen: 1`, `überflüssig: 1`.
- **Proben per Skript.** Proben mit harten Verknüpfungen, besonderen Rechten (z. B. 000)
  oder leeren Ordnern kann Git nicht speichern. Solche Proben erzeugt ein Skript im
  Projekt bei jedem Prüflauf neu; sie stehen in `.gitignore`. Byte-Angaben in der
  Probentabelle rechnest du aus dem Inhalt nach (z. B. `python3 -c` mit
  `len('sperrordner\n'.encode())`), nie im Kopf.
- **Bibliotheken prüfen.** Passt eine vorgeschlagene Bibliothek zur Sprache und zur
  Abnahme? Beispiele: `argparse` gibt englische Meldungen aus (passt nicht zu „alles
  Deutsch“); `filecmp.cmp` vergleicht ohne `shallow=False` nicht den Inhalt.
- **Prüfbefehle rufen die Projektdateien direkt auf** (`./prog.py`, `./pruefen.sh`), nicht
  über `bash …`, `sh …` oder `python -c …`; solche Aufrufe sperren Sicherheitsregeln oft.

### Zwischenstand (während Schritt 3–5)
Schreibe `<name>/ENTWURF.md` nach der Vorlage mit `Status: in Arbeit`, sobald die
Grundpunkte (Schritt 3) geklärt sind, und schreibe sie nach dem Lösungsweg (Schritt 4) und
nach jedem Block von Detailfragen fort. Noch nicht Geklärtes steht dort als
„noch offen“. So geht bei einer Komprimierung oder einem Abbruch nichts verloren.

**Ändert eine spätere Entscheidung eine frühere**, suche alle abhängigen Stellen im
Entwurf (z. B. `grep -n 'bitgenau' <name>/ENTWURF.md`) und passe sie im selben Zug an:
Nicht-Ziele, Hilfetext, README-Sätze, Proben, Soll-Ausgaben, Abnahme.

### Schritt 6: Zurückspielen
Fasse den Entwurf in Abschnitten von etwa 200–300 Wörtern zusammen. Nach jedem Abschnitt:
„Passt das so?“ Korrigiere, bis der Nutzer zustimmt. Das Zurückspielen deckt **jeden
Abschnitt der Vorlage** ab, auch Grenzen, Umsetzung und Prüfungen durch das Prüfmodell.

### Schritt 7: Fertig schreiben
Lies `references/ENTWURF-vorlage.md` und vervollständige `<name>/ENTWURF.md` genau nach
dieser Vorlage, mit `Status: wartet auf Freigabe`. Nichts weglassen; Unbekanntes kommt
unter „Offene Punkte“.

**Nur das Projekt gehört in den Entwurf.** „Offene Punkte“ sind ungeklärte Fragen zum
Projekt selbst. Hinweise zum Ablauf der Planung (z. B. „Übersicht und Pläne sind
veraltet“, „Phase 2 neu ausführen“) schreibst du nicht in den Entwurf, sondern nur in
deine Antwort an den Nutzer.

**Erwartete Ergebnisse nachzählen:** Enthält die Abnahme erwartete Zahlen, Tabellen oder
Reihenfolgen (z. B. „Probeordner ergibt `.txt` 3, Total 10“), zähle sie vor dem Schreiben
**Element für Element** nach: jede Datei bzw. jeden Eintrag einzeln zuordnen, Summen
bilden, die Reihenfolge gegen die eigenen Regeln im Entwurf prüfen (z. B. Sortierung bei
Gleichstand). Ein falsches erwartetes Ergebnis macht die Abnahme unerfüllbar. Das
Ergebnis schreibst du als wörtlichen Block, nie als Satz: Im Satz geht die Reihenfolge
leicht verloren. Nachrechnen nur ohne Dateien (z. B. `python3 -c` mit einer Liste von
Namen). **Anzahlen** (z. B. „30 Prüfungen“) zählst du aus einer Namensliste, nie
geschätzt. Das gilt auch für Zahlen in deinen Antworten an den Nutzer (z. B. „29 Zeilen“,
„vier Beispiele“): zählen oder weglassen.

**Bezeichner prüfen:** Ist Deutsch die Sprache des Ergebnisses, prüfe jeden Bezeichner
(Prüfnamen, Dateinamen, Überschriften) vor dem Schreiben einzeln: Ist jedes Wort deutsch
und richtig geschrieben? Die Prüfung auf fremde Schriftzeichen findet englische Wörter
nicht (Fehler aus Testläufen: `keine_externalen_links`, `ausgabe_bloesche_nach_programm`).

### Schritt 8: Freigabe und Commit
- Bitte den Nutzer, `ENTWURF.md` zu lesen und freizugeben.
- Erst nach ausdrücklicher Freigabe: Status auf `freigegeben (JJJJ-MM-TT)` setzen.
- Commit in der Planungswurzel (ist ein Git-Repo):
  `git add <name>/ENTWURF.md && git commit -m "<name>: Entwurf freigegeben"`.
  **Nur der Commit, kein Tag.**
  Ist die Planungswurzel kein Git-Repo, sag es dem Nutzer, statt selbst eines anzulegen.

### Schritt 9: Abschluss
Setze für `<Planungswurzel>` den absoluten Pfad aus Schritt 1 ein. Antworte **nur mit den
folgenden Sätzen**; beschreibe spätere Phasen nicht mit eigenen Worten:
> Phase 1 abgeschlossen. Nächster Schritt: **neue Sitzung** in `<Planungswurzel>` starten
> und aufrufen: in Pi `/skill:projekt-zerlegen <name>`, in opencode
> `/projekt-zerlegen <name>`.

Wurde ein vorhandener Entwurf **geändert** und gibt es schon `<name>/UEBERSICHT.md` oder
Pläne (`<name>/teil-NN/`), sag statt dessen:
> Phase 1 abgeschlossen. Die vorhandene Zerlegung, die Pläne und die Startprompts passen
> nicht mehr zum geänderten Entwurf und sind **veraltet**. Nächster Schritt: **neue
> Sitzung** in `<Planungswurzel>`, in Pi `/skill:projekt-zerlegen <name>` bzw. in
> opencode `/projekt-zerlegen <name>` aufrufen und dort „neu erstellen“ wählen.

Sag nach einer Änderung nie, eine spätere Phase sei schon erledigt.

Wurde ein vorhandener Entwurf **nicht** geändert, nenne als nächsten Schritt die erste
Phase, deren Ergebnis noch fehlt: ohne `UEBERSICHT.md` → `projekt-zerlegen`, ohne
Startprompts (`teil-NN/STARTPROMPT.md`) → `projekt-startprompt`, jeweils in beiden
Aufrufformen wie oben. Nenne nur einen nächsten Schritt.

Stehen beim Punkt „Prüfungen durch das Prüfmodell“ Prüfungen nach dem Entwurf, füge
hinzu:
> Laut Entwurf ist jetzt eine Prüfung durch das Prüfmodell (<Prüfmodell aus dem Entwurf>)
> vorgesehen.

## Nicht tun
- Eine Sperre durch eine Sicherheitsregel **nie umformulieren oder umgehen** (z. B. anderer
  Befehl, anderer Pfad, Umweg über `cd`). Halte an, nenne dem Nutzer **jeden** Versuch
  (auch die gesperrten) und frage ihn.
- Keine Dateien außerhalb von `<name>/` anlegen oder ändern, auch nicht zum Ausprobieren
  oder in `/tmp`. Nachrechnen nur ohne Dateien (z. B. `python3 -c` mit einer Liste von
  Namen).
- Keinen Projektordner anlegen, keinen Code schreiben, nichts installieren.
- Keine Liste mit vielen Fragen auf einmal.
- Keine Technik festlegen, bevor der Lösungsweg gewählt ist.
- Nichts aus der Planungswerkstatt lesen oder zitieren (siehe „Lesen und Schreiben“).
- Nicht mit Phase 2 weitermachen. Jede Phase läuft in einer eigenen Sitzung.

---
Grundlage: Interview-Kern nach „grilling“/„grill-me“ von Matt Pocock (mattpocock/skills,
MIT); Lösungswege, Zurückspielen und Freigabesperre nach „brainstorming“ von Jesse Vincent
(obra/superpowers, MIT). Details siehe NOTICE.md des Skill-Repos.
