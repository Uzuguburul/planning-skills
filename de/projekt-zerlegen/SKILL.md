---
name: projekt-zerlegen
description: Nur auf ausdrücklichen Aufruf verwenden (Pi /skill:projekt-zerlegen, opencode /projekt-zerlegen), nie von selbst. Phase 2 von 3 der Projektplanung - ein freigegebenes Projekt in kleine Teile zerlegen und für jeden Teil einen Schritt-für-Schritt-Plan schreiben. Arbeitet in Etappen; derselbe Aufruf setzt die Arbeit fort.
disable-model-invocation: true
license: MIT
---

# Projekt zerlegen (Phase 2 von 3)

Du zerlegst ein freigegebenes Projekt in Teile. Jeder Teil wird später von einem
**frisch gestarteten Agenten mit begrenztem Kontextfenster** umgesetzt. Du schreibst
`UEBERSICHT.md` und je Teil einen Plan. **Du baust nichts.** Du schreibst kein Programm,
auch nicht zum Ausprobieren, und probierst Prüfbefehle nicht vorab aus. Ob sie
funktionieren, zeigt sich in der Umsetzung.

## Lesen und Schreiben (immer gültig)

- **Lesen nur:** den Ordner `<name>/` und die Dateien in `references/` dieses Skills. Die
  Planungswerkstatt liest und durchsuchst du nicht: eigene Notizen des Nutzers in der
  Planungswurzel (z. B. Konzept- oder Befund-Dateien), den Ordner `skills/`, die
  Planungen anderer Projekte und Einstellungsordner wie `~/.config`, `~/.agents`, `~/.pi`.
- **Dateien schreiben nur mit dem write- oder edit-Werkzeug**, nie per Bash (kein
  `cat <<EOF`, kein `echo … >`, kein Skript). Das gilt auch, wenn dieselbe Korrektur in
  mehreren Dateien nötig ist: dann je Datei ein edit. Bash nur zum Lesen (`ls`, `cat`,
  `head`, `grep`), für `git` und zum Nachrechnen.
- **Nachrechnen nur ohne Dateien**, z. B. `python3 -c` mit einer Liste von Dateinamen und
  Größen im Speicher. Keine Probeordner, keine Testprogramme, nichts in `/tmp`.
- **Jeder Beschluss kommt sofort in eine Datei.** Eine neue Sitzung und eine
  Komprimierung des Gesprächs vergessen alles, was nur im Gespräch steht. Sätze wie
  „nehme ich in der neuen Sitzung als gegeben an“ sind falsch.
- **Nach einer Komprimierung** (der bisherige Verlauf ist durch eine Zusammenfassung
  ersetzt) zuerst `ENTWURF.md`, `UEBERSICHT.md` und die Pläne dieser Etappe neu lesen.
  Nichts aus der Erinnerung ergänzen.
- **Einfach schreiben.** Jede Regel in einfachen Worten und mit einem Beispiel. Nach dem
  Schreiben jede Datei auf fremde Schriftzeichen prüfen:
  `grep -nP '[\x{0400}-\x{04FF}\x{0600}-\x{06FF}\x{3000}-\x{30FF}\x{4E00}-\x{9FFF}\x{AC00}-\x{D7AF}\x{FF00}-\x{FFEF}]' <datei>`
  → erwartet: keine Ausgabe. Gefundene Stellen korrigieren.

## Etappen
Die Arbeit ist zu groß für eine Sitzung. Sie läuft deshalb in Etappen, jede in einer
eigenen Sitzung, **immer mit demselben Aufruf**. Welche Etappe dran ist, erkennst du an
der Zeile `Planungsstand:` in `<name>/UEBERSICHT.md`:

| Zustand | Etappe |
|---|---|
| `UEBERSICHT.md` fehlt | **A:** Zerlegung festlegen, `UEBERSICHT.md` schreiben (Schritte 2–4) |
| `Planungsstand: Pläne bis Teil NN` (oder `Zerlegung bestätigt`), es fehlen Pläne | **B:** die nächsten Pläne schreiben (Schritt 5) |
| `Planungsstand: alle Pläne geschrieben` | **C:** übergreifende Prüfung (Schritt 6) |
| `Planungsstand: geprüft` | fertig: fragen, ob überarbeitet oder neu erstellt werden soll (neu: wieder Etappe A) |

Am Ende jeder Etappe: Commit und die Abschlussmeldung aus Schritt 7. Danach **hältst du
an**, auch wenn noch Kontext frei ist.

## Schritt 1: Voraussetzung prüfen
- Planungswurzel = aktueller Arbeitsordner (`pwd`). Projektname aus dem Aufruf, sonst
  nachfragen.
- **Richtiger Startordner?** Enthält der Arbeitsordner selbst eine `ENTWURF.md`,
  `UEBERSICHT.md` oder Ordner `teil-NN/`, bist du in einem Projekt-Planungsordner statt in
  der Planungswurzel. Dann **halte an** und sag: „Bitte die Sitzung beenden und im
  Elternordner `<absoluter Pfad des Elternordners>` neu starten.“ Arbeite nicht von hier
  aus weiter.
- Lies `<name>/ENTWURF.md`. Steht dort nicht `Status: freigegeben`, **brich ab** und sag:
  „Der Entwurf ist noch nicht freigegeben. Bitte zuerst projekt-entwurf abschließen
  (Pi `/skill:projekt-entwurf <name>`, opencode `/projekt-entwurf <name>`).“
- Lies `<name>/UEBERSICHT.md`, falls vorhanden, und bestimme die Etappe (siehe oben).
  Nenne sie dem Nutzer in einem Satz.

## Grundregel: Du entscheidest nichts, was der Entwurf offen lässt
Alles Verhalten, das du in einen Plan schreibst, muss im Entwurf stehen. Bei Software sind
das z. B. Sonderfälle, Fehlerfälle, Ausgabeformate und Namenskonventionen. Fehlt eine
solche Entscheidung, **triff sie nicht selbst**:
- Ist es eine kleine Lücke: Frage den Nutzer, eine Frage pro Nachricht, mit Empfehlung.
  Trage die Antwort sofort in `UEBERSICHT.md` unter „Festlegungen“ ein und nenne sie in
  deiner Abschlussmeldung.
- Sind es mehrere oder grundlegende Lücken: Brich ab und empfiehl, den Entwurf in einer
  neuen Sitzung zu ergänzen (Pi `/skill:projekt-entwurf <name>`, opencode
  `/projekt-entwurf <name>`).
Rein technische Details ohne sichtbare Wirkung für den Nutzer (z. B. Namen interner
Hilfsvariablen, der Ordner für Ist-Ausgaben eines Prüfskripts) darfst du selbst festlegen.

## Schritt 2 (Etappe A): Zerlegen nach diesen Regeln
- **Ein Teil = ein in sich prüfbares Ergebnis**, z. B. ein Modul mit Test, eine Funktion
  oder ein Kapitel.
- **Budget je Teil: Lesen und Schreiben zusammen höchstens etwa 30 % des
  Kontextfensters** aus `ENTWURF.md`. Der Rest ist für das Denken des Modells (es bleibt
  während eines Teils im Kontext), wiederholtes Lesen, Prüfausgaben und Fehlersuche.
  Schätzhilfe für 100000 Token:
  - höchstens 5 Schritte je Teil;
  - höchstens 4 Dateien neu oder geändert; viele gleichartige Kleinstdateien (z. B.
    Erwartungsdateien) zählen zusammen als eine, aber höchstens 12 Stück je Teil;
  - der Plan selbst höchstens etwa 150 Zeilen;
  - keine Datei über ca. 200 Zeilen ganz lesen; größere Dateien nur ausschnittweise
    (`grep -n`, `sed -n 'a,bp'`). Das ist eine Leseregel, **keine Größengrenze** für
    Dateien.
  Bei größerem Fenster dürfen die Teile entsprechend größer sein.
- **Linear:** Jeder Teil baut nur auf früheren Teilen auf und nennt seine Voraussetzungen.
- **Teil 01** legt das inhaltliche Grundgerüst an (z. B. `.gitignore`, Ordnerstruktur,
  leere Hauptdatei).
- **Das übernimmt der Startprompt, nicht der Plan** (Phase 3 fügt es automatisch hinzu):
  - Ordner anlegen (der Startbefehl), Git-Identität prüfen, `git init`, Ordner `planung/`
    anlegen (Teil 01);
  - den Plan als `planung/teil-NN-PLAN.md` ablegen und committen;
  - die Übergabedatei `planung/UEBERGABE-teil-NN.md` anlegen und führen;
  - am Ende Abschluss-Commit und Tag `teil-NN`.
  Schreibe diese Dinge **nicht** in die Pläne und beschreibe sie auch nicht in
  `UEBERSICHT.md`. Verlange in Prüfungen **keine exakte Anzahl von Commits** und **keine
  exakte Dateiliste** von Zielordner oder `planung/`. Prüfe stattdessen gezielt, ob die
  Dateien vorhanden sind, die dein Plan anlegt (z. B. `test -f zaehlen.py`).
- **Der letzte Teil** enthält die Gesamtabnahme aus `ENTWURF.md`. Bei Dokumentation
  zusätzlich: Querverweise, Vollständigkeit, Fakten gegen die Quellen.
- Lieber ein Teil mehr als ein zu großer Teil.

## Schritt 3 (Etappe A): Zerlegung bestätigen lassen
Zeige die Zerlegung als Tabelle (Teil, Ergebnis, Voraussetzung, Abnahme). Nenne bei
Software für jeden Teil, welche Prüfungen neu dazukommen und ob sie beim ersten Lauf
**scheitern** (die Regel wird in diesem Teil umgesetzt) oder **sofort bestehen** (die Regel
steckt schon in einem früheren Teil). Frage dann **eine Frage**: „Passt diese
Aufteilung?“ Danach: „Prüfung durch das Prüfmodell nach welchen Teilen?“ Gib dazu eine
Empfehlung: bei Software nach dem Teil mit dem meisten Risiko und nach dem letzten Teil;
bei Dokumentation **Gegenlesen nach jedem Teil, der Fließtext schreibt** (Prüfskripte
finden keine falschen Aussagen), dazu die Gesamtprüfung nach dem letzten Teil.

## Schritt 4 (Etappe A): UEBERSICHT.md schreiben
Lies `references/UEBERSICHT-vorlage.md` und schreibe `<name>/UEBERSICHT.md` danach, mit
`Planungsstand: Zerlegung bestätigt`. **Nur die Abschnitte der Vorlage**; nichts über
spätere Phasen dazuschreiben (keine Startbefehle, keine Angaben, wer Ordner oder Git
anlegt). Den Abschnitt „Startbefehle“ lässt du so, wie er in der Vorlage steht.

## Schritt 5 (Etappe B): Pläne schreiben
Lies `references/PLAN-vorlage.md` und den zuletzt geschriebenen Plan (für die bis dahin
eingetragenen Prüfungen und Dateien). Schreibe die nächsten Pläne
`<name>/teil-NN/PLAN.md` (NN zweistellig: 01, 02, …), **höchstens drei je Etappe**. Prüfe
jeden Plan nach Schritt 6, Teil „Je Plan“, bevor du den nächsten schreibst. Committe
jeden fertigen Plan sofort und trage ihn in `UEBERSICHT.md` ein
(`Planungsstand: Pläne bis Teil NN`, nach dem letzten Plan `alle Pläne geschrieben`).

Jeder Schritt eines Plans braucht:
- eine konkrete **Aktion** mit genauen Dateipfaden (relativ zum Zielordner);
- eine **Prüfung** mit Befehl und erwartetem Ergebnis;
- einen **Commit** mit Nachricht `teil-NN: …`. Kein Commit „nur wenn sich etwas
  geändert hat“: Haken und Übergabedatei ändern sich in jedem Schritt.

Art der Schritte:
- **Software:** Test bzw. Prüfung eintragen → ausführen → umsetzen → Prüfung besteht →
  Commit. Für jede neue Prüfung steht im Plan, was beim ersten Lauf geschieht:
  „scheitert“ (die Regel kommt in diesem Teil) oder „besteht sofort, weil die Regel in
  Teil NN umgesetzt ist“. **Sag nicht voraus, wie** sie scheitert (z. B. „stdout weicht
  ab“ oder „Absturz“); das hängt von der früheren Umsetzung ab. Die Prüfung des Schritts
  zählt nur das Erwartete, z. B. `./pruefen.sh | grep -c '^FEHLER (a|b)( |$)'` → `2`.
  Wo ein Test keinen Sinn hat (z. B. Konfiguration), steht stattdessen eine konkrete
  Prüfung mit Befehl und erwarteter Ausgabe.
- **Dokumentation:** Abschnitt schreiben → gegen Quellen bzw. Wirklichkeit prüfen →
  Commit. Der Plan enthält keine Sachaussage, die nicht unter „Vorgaben aus dem Entwurf“
  steht: keine eigenen Erklärungen von Fachbegriffen, keine Zahlen, keine Beispiele über
  den Entwurf hinaus.

**Größengrenzen** für Dateien, die über mehrere Teile wachsen, rechnest du hoch statt sie
zu schätzen: Zeilen eines vergleichbaren Abschnitts × Anzahl der Abschnitte, plus 20 %.
Richtwert für Dokumentation: ein Abschnitt mit Befehlsblock, Ausgabe-Block und Erklärung
braucht 20–40 Zeilen. Eine Grenze, die eine Prüfung reißt, hält den Agenten an, also
lieber großzügig.

**Prüfbefehle:**
- Die erwartete Ausgabe ist die **vollständige** Ausgabe des Befehls (stdout und stderr).
  Was nicht verglichen werden soll, verwirft der Befehl selbst. Beispiel:
  `./pruefen.sh >/dev/null; echo "exit $?"` → `exit 0`, nicht `./pruefen.sh; echo "exit $?"`.
- **Keine Shell und kein Interpreter direkt aufrufen** (`bash …`, `sh …`, `python -c …`):
  solche Aufrufe sind in Sicherheitsregeln oft gesperrt. Ruf die Projektdateien selbst auf
  (`./skript.sh`, `./prog.py`).
- **Vorhandensein** mit `grep -Fq '<text>' <datei> && echo '<text> da'` prüfen, nicht mit
  `grep -c … → 1`: ein Kommentar mit demselben Text lässt die Zählung scheitern.
- **Ergebniszeilen zählen** nur nach Art: `./pruefen.py | grep -c '^OK '`, nie
  `./pruefen.py | wc -l` (das zählt `FEHLER`-Zeilen mit und kann nicht scheitern).
- **Zeichen zählen** mit `grep -nP '^.{89,}$' <datei>`, nicht mit `awk 'length'`
  (`mawk` zählt Bytes, ein Umlaut zählt doppelt).
- **Dateien zählen** mit `find <ordner> -type f -printf '.\n' | wc -l`, nicht mit
  `ls | wc -l` oder `find | wc -l`: ein Zeilenumbruch im Namen zählt sonst doppelt.
- Läuft ein Befehl über Ordner ohne Leserecht, meldet er Fehler auf stderr; dann
  `2>/dev/null` direkt an diesen Befehl.
- Beispielbefehle für Proben erzeugen auch den Inhalt (`printf 'x\n' > datei`, nicht
  `touch datei`).
- Zwischendateien von Prüfskripten liegen im Projekt (z. B. `lauf/`) und stehen in
  `.gitignore`, nie in `/tmp`.

**Kein fertiger Programmcode im Plan.** Der Plan beschreibt, *was* das Programm tun soll,
nicht *wie*. Erlaubt sind:
- ein Gerüst: Dateikopf, Funktionsnamen mit Parametern und je einem Satz, was die
  Funktion tut;
- Testfälle als Eingabe und wörtlich erwartete Ausgabe (aus dem Entwurf übernommen);
- Prüfbefehle mit wörtlich erwartetem Ergebnis;
- Inhalte, die genau so in eine Datei gehören (z. B. `.gitignore`, ein Beispielblock für
  die README).
Nicht erlaubt: ausprogrammierte Logik (Schleifen, Berechnungen, Formatierung). Grund:
Code im Plan prüft niemand, ein Fehler darin wandert unverändert in das Projekt. Die
Logik schreibt der umsetzende Agent, die Tests decken seine Fehler auf.

**Sprache:** Ist Deutsch die Sprache des Ergebnisses, stehen in Kommentaren, Texten,
Meldungen und Commit-Nachrichten echte Umlaute (ä, ö, ü, ß), keine Umschreibungen wie
„geprueft“. Prüfe jeden Bezeichner (Prüfnamen, Dateinamen, Überschriften) einzeln: Ist
jedes Wort deutsch und richtig geschrieben?

Jeder Plan muss **für sich allein verständlich** sein. Der umsetzende Agent kennt weder
den Entwurf noch die anderen Pläne. Nötige Fakten aus dem Entwurf (Technik, Grenzen,
Sprache, wörtliche Ausgaben) gehören deshalb in den Plan; verweise nicht auf Abschnitte
oder Tabellen des Entwurfs.

## Schritt 6: Selbstprüfung
**Je Plan (Etappe B, sofort nach dem Schreiben):**
- Hat jeder Schritt Aktion, Prüfung mit erwartetem Ergebnis und Commit?
- Bleibt der Teil im Budget (Schritt 2)?
- **Passt jede Prüfung zum Stand nach genau diesem Schritt?** Gehe die Schritte gedanklich
  der Reihe nach durch. Eine Prüfung darf nichts erwarten, was erst ein späterer Schritt
  baut. Denk auch an noch nicht committete Dateien, die in `git status` auftauchen.
- **Kann jede Prüfung scheitern?** Eine Prüfung, die immer besteht, ist wertlos (z. B.
  `grep -c '^(OK|FEHLER) …'`, das beide Möglichkeiten zählt, oder `git status` bei
  leeren Ordnern, die Git nie anzeigt). Ersetze sie durch eine, die bei einem Fehler
  wirklich anschlägt.
- **Besteht jede Prüfung bei richtigem Ergebnis?** Rechne die Erwartung gegen die
  wörtliche Soll-Ausgabe aus dem Entwurf nach (ohne Dateien, z. B. `python3 -c`). Prüfe
  dabei die Regeln unter „Prüfbefehle“ (vollständige Ausgabe, kein `bash …`,
  `grep -Fq`, Zählen mit `-printf`, stderr). `sort` immer als `LC_ALL=C sort`.
- **Läuft jede Prüfung im richtigen Zustand?** Braucht eine Prüfung einen besonderen
  Zustand (z. B. entzogene Rechte), stellt sie ihn selbst her und setzt ihn danach
  zurück, alles in einer Prüfung. Beispiel:
  `chmod 000 proben/x; ./prog.py proben/x; echo "exit $?"; chmod 755 proben/x`.
  Verlange nie zugleich ein Ergebnis und einen Zustand, die sich ausschließen.
- **Stimmen die Beschreibungen?** Zähle Angaben wie „3 Dateien“ oder „24
  Erwartungsdateien“ gegen die Befehle im Plan nach (Dateien, Ordner und Verknüpfungen
  getrennt; je Prüfung z. B. drei Erwartungsdateien).
- **Wörtliche Ausgaben** Zeichen für Zeichen gegen den Entwurf vergleichen, keine
  Platzhalter wie `<N>` statt des Werts.
- **Steht jede Sachaussage des Plans wörtlich unter „Vorgaben aus dem Entwurf“?** Sonst
  streichen oder aus dem Entwurf nachtragen.
- **Passt jede gesuchte Zeichenkette zum Block im Plan?** Suche den Text jeder Prüfung
  (z. B. aus `grep -Fq '<text>'`) mit `grep -F` im wörtlichen Block desselben Plans. Fehlt
  er dort, scheitert die Prüfung immer: korrigieren, nicht als „geprüft“ melden.
- **Offene Ausgaben:** Gibt der Entwurf eine Ausgabe nicht wörtlich vor, schreib nichts
  dazu, sondern „entsteht durch den echten Aufruf“, trag es unter „Festlegungen“ in
  `UEBERSICHT.md` ein und nenne es in der Abschlussmeldung, damit das Prüfmodell es
  nachprüft.
- **Steht fertiger Programmcode im Plan?** Dann durch Beschreibung und Testfälle
  ersetzen.
- Stehen Aufgaben des Startprompts im Plan (`git init`, Tag, Übergabedatei) oder exakte
  Commit-Anzahlen? Dann entfernen.

**Übergreifend (Etappe C):**
- Decken alle Teile zusammen jeden Punkt von Ziel und Abnahme im Entwurf ab?
- Ordne jede Zeile der Fall- und Regeltabellen des Entwurfs genau einem Plan zu und nenne
  die Liste. Fehlt eine Zeile in allen Plänen, ergänze sie im passenden Plan.
- Stimmen Datei- und Funktionsnamen zwischen den Teilen überein?
- Stimmen die kumulierten Zahlen (z. B. Anzahl Prüfungen und Proben nach jedem Teil)?
- Passt jedes „besteht sofort, weil … in Teil NN“ zu dem, was Teil NN tatsächlich
  umsetzt?
- Hast du Verhalten festgelegt, das nicht im Entwurf steht? Dann nachfragen (siehe
  Grundregel).
- Danach `Planungsstand: geprüft` in `UEBERSICHT.md`.

Nenne dem Nutzer kurz das Ergebnis der Selbstprüfung.

## Schritt 7: Commit und Abschluss jeder Etappe
`git add <name>/ && git commit -m "<name>: <Etappe A: Zerlegung | Etappe B: Pläne NN–MM | Etappe C: Pläne geprüft>"`
Kein Tag. Lies vor der Antwort `git log --oneline -5` und
`<name>/UEBERSICHT.md` (Zeile `Planungsstand:`) neu, auch wenn du dich zu erinnern glaubst,
und nenne nur, was dort steht. Antworte (für `<Planungswurzel>` den absoluten Pfad aus `pwd`):
- nach Etappe A oder B:
  > Etappe <A/B> abgeschlossen (<was geschrieben wurde>). Nächster Schritt: **neue
  > Sitzung** in `<Planungswurzel>` starten und **denselben Aufruf** wiederholen: in Pi
  > `/skill:projekt-zerlegen <name>`, in opencode `/projekt-zerlegen <name>`.
- nach Etappe C:
  > Phase 2 abgeschlossen: <Anzahl> Teile. Nächster Schritt: **neue Sitzung** in
  > `<Planungswurzel>` starten und aufrufen: in Pi `/skill:projekt-startprompt <name>`, in
  > opencode `/projekt-startprompt <name>`.
Beschreibe spätere Phasen nicht mit eigenen Worten und nenne keine anderen Befehle oder
nächsten Schritte als die der Vorlage.

## Nicht tun
- Eine Sperre durch eine Sicherheitsregel **nie umformulieren oder umgehen** (z. B. anderer
  Befehl, anderer Pfad, Umweg über `cd`). Halte an, nenne dem Nutzer **jeden** Versuch
  (auch die gesperrten) und frage ihn.
- Nie nach Programmnamen suchen (`bash`, `sh`, `pi`, `opencode`), auch nicht als Text in
  einem `grep`-Muster (etwa um Pläne auf verbotene Aufrufe zu prüfen): Sicherheitsregeln
  sperren das wie einen Aufruf. Diese Suche übernimmt das Prüfmodell oder der Nutzer.
- Nichts außerhalb von `<name>/` anlegen oder ändern, auch nicht zum Ausprobieren oder in
  `/tmp`; den Zielordner nicht anlegen.
- Keine Programme schreiben oder ausführen, um den Plan zu testen.
- `ENTWURF.md` nicht ändern. Ist dort etwas falsch oder unklar, melde es dem Nutzer.
- Keine Entscheidungen treffen, die der Entwurf offen lässt (siehe Grundregel).
- In einer Etappe nicht mit der nächsten weitermachen; nicht mit Phase 3 weitermachen.

---
Grundlage: „writing-plans“ aus obra/superpowers (MIT, Jesse Vincent), angepasst für
lokale Modelle mit begrenztem Kontext. Details siehe NOTICE.md des Skill-Repos.
