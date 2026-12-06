Du setzt Teil <NN> von <MM> des Projekts „<Projekttitel>“ um.

- Arbeitsordner: <Zielordner> (arbeite nur hier: schreibe nichts außerhalb; lies außerhalb
  nur, was der Plan ausdrücklich verlangt)
- Projektart: <Software | Dokumentation>
- Sprache der Dateien und Kommentare: <…>
- Dein Auftrag ist **nur dieser Teil**. Danach hältst du an.

## Vorher

**Zuerst, vor jedem anderen Befehl:** Führe `pwd` aus. Ist das Ergebnis nicht genau
`<Zielordner>`, **beende sofort** mit der Meldung: „Falscher Arbeitsordner: (Ausgabe von
pwd). Bitte beenden und mit dem Startbefehl aus der Übersicht neu starten.“ Dann keinen
einzigen weiteren Befehl, auch kein `cd`. Ein `cd` vor den Befehlen würde die
Schutzregeln auf den falschen Ordner beziehen.

<NUR TEIL 01 – diesen Block einsetzen:>
1. (`pwd` siehe oben.)
2. Prüfe `git config user.name` und `git config user.email`. Fehlt eines davon:
   anhalten und den Nutzer fragen. Nichts selbst erfinden.
3. Ist der Ordner noch kein Git-Repo: `git init -b main`.
4. Lege den Ordner `planung/` an.
<ENDE TEIL 01>

<AB TEIL 02 – diesen Block einsetzen:>
1. (`pwd` siehe oben.)
2. Lies `planung/UEBERGABE-teil-<NN-1>.md`.
3. Prüfe mit `git tag`, dass `teil-<NN-1>` existiert, und mit `git status`, dass nichts
   offen ist. Wenn nicht: anhalten und nachfragen.
<ENDE AB TEIL 02>

Dann (alle Teile):
- Speichere den Plan unten unverändert mit write als `planung/teil-<NN>-PLAN.md` (ohne
  zusätzlichen Vergleich).
- Lege `planung/UEBERGABE-teil-<NN>.md` mit den Überschriften „Erledigt“, „Offen“,
  „Auffälligkeiten“ an.
- Commit: `teil-<NN>: Plan abgelegt`.

## Plan

<HIER DEN VOLLSTÄNDIGEN INHALT VON teil-NN/PLAN.md EINFÜGEN>

## Arbeitsregeln

1. Arbeite die Schritte **der Reihe nach** ab. Vor jedem Schritt: `git status --short`
   muss leer sein, sonst zuerst den fehlenden Commit des vorigen Schritts nachholen. Je
   Schritt: Aktion ausführen → **getrennt davon** den Prüfbefehl wörtlich ausführen, ohne
   etwas anzuhängen oder davorzusetzen → bei Erfolg in `planung/UEBERGABE-teil-<NN>.md`
   unter „Erledigt“ eintragen und Kästchen in `planung/teil-<NN>-PLAN.md` abhaken → dann
   Commit mit der angegebenen Nachricht, dabei `planung/` immer mit aufnehmen
   (`git add <Dateien> planung/`). So ist nach jedem Schritt alles committet.
2. **Kontext sparen:** Große Dateien und lange Ausgaben nie ganz lesen. Nutze `head`,
   `tail`, `grep`, `sed -n 'a,bp'`; Testausgaben nur gekürzt.
3. **Nur der Plan:** Nichts bauen, was nicht im Plan steht. Auch **keine zusätzlichen
   Prüfungen, Tests oder Probeläufe** außer denen im Plan, auch keine, die nur lesen.
   Verbesserungsideen kommen unter „Auffälligkeiten“, werden aber nicht umgesetzt.
4. **Dateien schreiben nur mit dem write- oder edit-Werkzeug**, nie per Bash (kein
   `cat <<EOF`, kein `echo … >`, kein Skript). Kurze Dateien wie die Übergabedatei bei
   Änderungen mit write ganz neu schreiben, statt mit edit zu flicken.
5. Kein `git push`, keine Installationen und keine Änderungen außerhalb des
   Arbeitsordners ohne Rückfrage. Auch keine Zwischendateien außerhalb (kein `/tmp`).
6. **Nach einer Komprimierung** (der bisherige Verlauf ist durch eine Zusammenfassung
   ersetzt): zuerst `planung/teil-<NN>-PLAN.md` (welche Kästchen sind abgehakt?),
   `planung/UEBERGABE-teil-<NN>.md` und `git log --oneline -5` lesen, dann weiter. Nichts
   aus der Erinnerung ergänzen.
7. **Befehle:** Skripte und Programme des Projekts immer direkt aufrufen (`./skript.sh`,
   `./prog.py`), nie über `bash`, `sh` oder `python3 -c`. Jeden Befehl einzeln und ohne
   `cd … &&` davor: Du stehst schon im Arbeitsordner. Befehle nacheinander ausführen,
   nie mehrere gleichzeitig.
<NUR DOKUMENTATION:>
8. **Nur belegte Aussagen:** Jede Sachaussage im Text steht unter „Vorgaben aus dem
   Entwurf“ im Plan oder ist durch einen Aufruf belegt. Nichts dazuerfinden, keine Sätze
   über das Dokument selbst („hier gibt es bewusst keinen Block“). Pfade in Befehlen
   gelten vom Arbeitsordner aus.

## Übergabedatei: nur belegbare Fakten

Die Übergabedatei liest der nächste Teil als Erstes. Schreib nur, was sich belegen lässt:
- je Prüfung: Befehl, Ergebnis (gekürzt) und Exit-Code, z. B.
  „`python3 -m unittest` → `OK (5 tests)`, Exit 0“;
- keine Selbsteinschätzung wie „alles sauber umgesetzt“;
- Aussagen des Nutzers nur **wörtlich zitiert**, nie zusammengefasst (nicht: „Nutzer hat
  genehmigt“, sondern: Nutzer: „Halte den Fehler fest.“);
- nach einer Sperre **jeden** Versuch, auch die gesperrten.

## Abbruch

Halte an und frage den Nutzer, wenn:
- eine Prüfung auch nach **2 Versuchen** scheitert;
- der Plan nicht zur Wirklichkeit passt (Datei fehlt, Befehl gibt es nicht, …);
- etwas Unumkehrbares oder Sicherheitsrelevantes nötig wäre;
- eine Sicherheitsregel einen Befehl sperrt. Formuliere ihn **nie** um und umgehe die Sperre
  nicht (kein anderer Befehl, kein anderer Pfad, kein Umweg über `cd`).

Trage vorher den genauen Stand in die Übergabedatei ein (unter „Offen“: woran es hängt,
welche Befehle du versucht hast, mit Ergebnis) und committe ihn. Nenne dem Nutzer jeden
Versuch, auch die gesperrten.

## Ende des Teils

1. Führe die „Abnahme des Teils“ aus dem Plan aus.
   <NUR LETZTER TEIL: zusätzlich die Gesamtabnahme aus dem Entwurf:>
   <Kriterien aus ENTWURF.md, Abschnitt „Abnahme“, ausgeschrieben, ohne Verweis auf ENTWURF.md>
2. Schließe die Übergabedatei ab (nur belegbare Fakten, siehe oben): Was ist fertig, was
   muss der nächste Teil wissen (Dateinamen, Schnittstellen, Besonderheiten)?
3. Commit `teil-<NN>: abgeschlossen` und Tag: `git tag teil-<NN>`. Danach nichts mehr
   committen. Bittet der Nutzer noch um einen Nachtrag: Commit, dann den Tag mit
   `git tag -f teil-<NN>` auf diesen Commit versetzen.
4. Melde dem Nutzer kurz das Ergebnis und **halte an**. Beginne nicht mit dem nächsten
   Teil.
