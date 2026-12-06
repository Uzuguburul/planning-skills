# Planning skills for local LLMs / Planungs-Skills für lokale LLMs

Three small, explicitly invoked skills for coding agents (tested with Pi and opencode).
A software or documentation project is planned in a planning workshop folder, split into
parts that fit a limited context window, and handed to freshly started agents via
self-contained kickoff prompts.

Drei kleine, nur ausdrücklich aufgerufene Skills für Coding-Agenten (getestet mit Pi und
opencode). Ein Software- oder Dokuprojekt wird in einer Planungswerkstatt geplant, in
Teile zerlegt, die in ein begrenztes Kontextfenster passen, und über in sich geschlossene
Startprompts an frisch gestartete Agenten übergeben.

| Phase | English | Deutsch | Output / Ergebnis |
|---|---|---|---|
| 1 | `project-design` | `projekt-entwurf` | `DESIGN.md` / `ENTWURF.md` |
| 2 | `project-split` | `projekt-zerlegen` | `OVERVIEW.md`, `part-NN/PLAN.md` / `UEBERSICHT.md`, `teil-NN/PLAN.md` |
| 3 | `project-kickoff` | `projekt-startprompt` | `part-NN/KICKOFF.md` / `teil-NN/STARTPROMPT.md` |

## Why split? / Warum zerlegen?

Locally installed models often have a much smaller context window (KV cache) than cloud
models. A larger project then does not fit into a single session. `project-split`
therefore divides it into parts that each fit comfortably into the window. This makes
larger projects with local models possible in the first place, and it also lowers the
chance of errors: smaller, manageable tasks that are checked after every step go wrong
less often than one large task in a single run.

Lokal installierte Modelle haben oft ein deutlich kleineres Kontextfenster (KV-Cache) als
Cloud-Modelle. Ein größeres Projekt passt dann nicht in eine einzige Sitzung.
`projekt-zerlegen` teilt es deshalb in Teile, die jeweils gut in das Fenster passen. Das
macht größere Projekte mit lokalen Modellen überhaupt erst möglich und senkt zugleich die
Fehlerwahrscheinlichkeit: Kleinere, überschaubare Aufgaben, die nach jedem Schritt geprüft
werden, gehen seltener schief als eine große Aufgabe am Stück.

## Review model / Prüfmodell

The workflow plans reviews by a **review model**: a different model from the one that
implements, e.g. Claude or another local model. A second model does not overlook mistakes
for the same reasons as the first. For small projects a local model is usually enough.
Which model reviews, and when, is settled in phase 1.

Der Ablauf sieht Prüfungen durch ein **Prüfmodell** vor: ein anderes Modell als das
umsetzende, z. B. Claude oder ein anderes lokales Modell. Ein zweites Modell übersieht
Fehler nicht aus denselben Gründen wie das erste. Bei kleinen Projekten reicht meist ein
lokales Modell. Welches Modell wann prüft, wird in Phase 1 festgelegt.

## Install / Installation

Copy or symlink the folders of one language (or both) into `~/.agents/skills/`.
Ordner einer Sprache (oder beider) nach `~/.agents/skills/` kopieren oder verlinken.

```bash
ln -s "$PWD/en/project-design" ~/.agents/skills/project-design
# …
```

## Use / Verwendung

Start the agent in the planning workshop folder (a git repo), one new session per phase.
Phases 2 and 3 run in stages: repeat the same command in a new session until the skill
reports the phase as finished (this keeps each session well inside the context window).
Agent im Planungsordner (Git-Repo) starten, je Phase eine neue Sitzung. Phase 2 und 3
laufen in Etappen: denselben Aufruf in einer neuen Sitzung wiederholen, bis der Skill die
Phase als abgeschlossen meldet (so bleibt jede Sitzung deutlich im Kontextfenster).

| | Pi | opencode |
|---|---|---|
| Phase 1 | `/skill:project-design <idea>` | `/project-design <idea>` |
| Phase 2 | `/skill:project-split <name>` | `/project-split <name>` |
| Phase 3 | `/skill:project-kickoff <name>` | `/project-kickoff <name>` |
| Part / Teil | `pi @<path>/KICKOFF.md` | `opencode --prompt "$(cat <path>/KICKOFF.md)"` |

Note: opencode (1.19) ignores `disable-model-invocation`; the descriptions therefore say
"only on explicit invocation". / Hinweis: opencode (1.19) wertet
`disable-model-invocation` nicht aus; deshalb steht „nur auf ausdrücklichen Aufruf“ in der
Beschreibung.

## Credits

- **Matt Pocock** – the interview core of `project-design` / `projekt-entwurf` (one
  question at a time, a recommended answer for each question, walking the decision tree)
  is based on his skills [`grilling`](https://github.com/mattpocock/skills/tree/main/skills/productivity/grilling)
  and [`grill-me`](https://github.com/mattpocock/skills/tree/main/skills/productivity/grill-me)
  from [mattpocock/skills](https://github.com/mattpocock/skills) (MIT). /
  Der Interview-Kern von `project-design` / `projekt-entwurf` beruht auf seinen Skills
  `grilling` und `grill-me`.
- **Jesse Vincent** – approaches, play-back and approval gate (`brainstorming`), the plan
  structure (`writing-plans`) and the stop conditions and handover file
  (`executing-plans`) are based on [obra/superpowers](https://github.com/obra/superpowers)
  (MIT). / Lösungswege, Zurückspielen und Freigabesperre, der Planaufbau sowie
  Abbruchregeln und Übergabedatei beruhen auf obra/superpowers.

Details and license notices: `NOTICE.md`. / Details und Lizenzvermerke: `NOTICE.md`.

## License / Lizenz

MIT, see `LICENSE`. Sources and attribution: `NOTICE.md`.
