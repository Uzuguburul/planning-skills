# Entwurf: <Projekttitel>

Status: in Arbeit | wartet auf Freigabe   (freigegeben nur nach ausdrücklicher Zustimmung)
Projektname: <name>
Projektart: Software | Dokumentation   (genau ein Wert, keine Mischform)
Zielordner: <Zielordner>
Sprache des Ergebnisses: <z. B. Deutsch>
Umsetzung mit: Pi | opencode
Modell: <z. B. ISTA-DASLab/Qwen3.8-Flash-Next-GSQ-RCO-GGUF, IQ3_XXS>
Kontextfenster: <z. B. 100000> Token
Erstellt: <JJJJ-MM-TT>

## Ziel
<2–5 Sätze: Was soll am Ende da sein und funktionieren?>

## Nicht-Ziele
- <was ausdrücklich nicht dazugehört>

## Gewählter Lösungsweg
<Beschreibung des gewählten Wegs>

### Verworfene Alternativen
- <Alternative> – verworfen, weil <Grund>

## Technik / Format
- Sprache / Format: …
- Bibliotheken / Werkzeuge: …
- Ordnerstruktur (grob): …

## Sonder- und Randfälle

| Fall | Gewünschtes Verhalten |
|---|---|
| <z. B. leerer Ordner> | <z. B. Hinweis „keine Dateien“, Exit-Code 0> |
| <…> | <…> |

## Abnahme („fertig“ heißt …)
- [ ] <prüfbares Kriterium, z. B. `pytest` läuft ohne Fehler>
- [ ] <je Sonderfall aus der Tabelle oben eine Prüfung, die bei einem Fehler scheitert>
- [ ] <…>

Erwartete Ausgaben, wörtlich (je Probe ein Block, Zeichen für Zeichen):

```
<genaue erwartete Ausgabe für Probe X>
```

## Grenzen für den umsetzenden Agenten
(Die ersten drei Zeilen sind fest und werden nur ergänzt, nie ersetzt.)
- Arbeitet nur im Zielordner.
- Git ist Pflicht: Commit nach jedem Schritt, Tag nach jedem Teil, kein `git push`.
- Keine Installationen ohne Rückfrage.
- <weitere Grenzen>

## Prüfungen durch das Prüfmodell
- Prüfmodell: <ein anderes Modell als das umsetzende, z. B. Claude oder ein anderes lokales Modell>
- Nach dem Entwurf: ja | nein
- Vor dem Start von Teil 01: ja | nein
- Nach einzelnen Teilen: <wird in UEBERSICHT.md je Teil festgelegt>

## Offene Punkte
- <noch Ungeklärtes zum Projekt selbst, sonst „keine“; keine Hinweise zum Planungsablauf>
