# Claude Skills

Sammlung von Claude-Code-Skills. Jeder Skill liegt unter `.claude/skills/<name>/` und wird in jeder Claude-Code-Sitzung mit diesem Repository automatisch geladen. Die Lizenz jedes übernommenen Skills liegt in seinem Ordner.

## Schreiben & Texte

| Skill | Quelle | Zweck |
|-------|--------|-------|
| `stop-slop` | [hardikpandya/stop-slop](https://github.com/hardikpandya/stop-slop) (MIT) | Entfernt typische KI-Schreibmuster |
| `humanizer` | [blader/humanizer](https://github.com/blader/humanizer) (MIT) | Schreibt KI-klingende Texte natürlich um (Englisch) |
| `humanizer-de` | [bndkts/copycraft](https://github.com/bndkts/copycraft) (MIT, Benedikt Scheungraber) | Entfernt deutsche KI-Marker (Floskeln, Nominalstil, Behördenton) aus Texten |
| `texten-de` | ebenda | Schreibt deutsche Werbetexte von Grund auf (Überschriften, Nutzen, Handlungsaufrufe) |
| `du-sie-check` | ebenda | Prüft, ob du/Sie im ganzen Text einheitlich ist |
| `typografie-de` | ebenda | Deutsche Typografie: „Anführungszeichen“, Zahlen, Datum, Währung |
| `brand-voice` | ebenda | Legt die Markenstimme fest und erzeugt `brand-brief.md`, an der sich die Text-Skills orientieren |

## Design & UI

| Skill | Quelle | Zweck |
|-------|--------|-------|
| `ui-ux-pro-max`, `design`, `design-system`, `brand`, `ui-styling`, `banner-design`, `slides` | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) (MIT) | UI/UX-Datenbank, Logos, Design-Systeme, Marken, Banner, Folien |
| `taste-skill` (Name: `design-taste-frontend`) | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) (MIT) | Professionelle Websites ohne generischen KI-Look |
| `logo-design` | [kaankiziltug/logo-design-skill](https://github.com/kaankiziltug/logo-design-skill) (MIT) | Logo-Design vom Briefing bis zu fertigen Dateien: Konzepte, saubere SVG-Logos, Tests (16 px, einfarbig), Präsentation, Export-Varianten |
| `impeccable` | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) (Apache 2.0) | Einheitliche Designsprache, Design-Kritik und Politur |
| `animate-expo`, `animate`, `animation-performance`, `animation-vocabulary`, `apple-design`, `ask-emil`, `ask-sonner`, `break-ui`, `choreograph`, `emil-design-eng`, `find-animation-opportunities`, `fix-layout-shift`, `gestures`, `improve-animations`, `interrupt-ui`, `learn-taste`, `mobile-native`, `pick-ui-library`, `prototype`, `remove-animations`, `review-animations`, `write-swift` | [emilkowalski/skill](https://github.com/emilkowalski/skill) (MIT) | UI-Details und Animationen nach Emil Kowalski |

## Video

| Skill | Quelle | Zweck |
|-------|--------|-------|
| `figma`, `hyperframes-cli`, `hyperframes-registry`, `hyperframes`, `media-use`, `remotion-to-hyperframes`, `reverse-any-video`, `slideshow`, `style-sampling` | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) (Apache 2.0) | Videos aus HTML bauen und rendern (braucht Node.js, nutzt `npx hyperframes`) |
| `tiktok-autopost` | eigener Skill | Postet fertige Clips mit den gespeicherten Einstellungen auf TikTok (Videos-Connector) |

## Entwicklung & Planung

| Skill | Quelle | Zweck |
|-------|--------|-------|
| `brainstorming`, `diagnosing-superpowers`, `dispatching-parallel-agents`, `executing-plans`, `finishing-a-development-branch`, `receiving-code-review`, `requesting-code-review`, `subagent-driven-development`, `systematic-debugging`, `test-driven-development`, `using-git-worktrees`, `using-superpowers`, `verification-before-completion`, `writing-plans`, `writing-skills` | [obra/superpowers](https://github.com/obra/superpowers) (MIT) | Planen vor dem Coden, TDD, Debugging, Code-Review |
| `graphify` | [safishamsi/graphify](https://github.com/safishamsi/graphify) (Apache 2.0) | Macht aus einem Projekt einen Wissensgraphen (braucht `pip install graphifyy`) |
| `cavecrew`, `caveman-commit`, `caveman-compress`, `caveman-discover`, `caveman-evidence-review`, `caveman-explore`, `caveman-help`, `caveman-learn`, `caveman-manage`, `caveman-optimize`, `caveman-review`, `caveman-setup`, `caveman-stats`, `caveman`, `investigate-first`, `lean-build`, `megacave`, `migration`, `safe-refactor`, `surgical-patch`, `ultracave`, `verify-and-stop` | [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) (MIT) | Knappe Antworten zum Token-Sparen, schlanke Code-Workflows; `caveman-*`-Cloud-Skills brauchen ein Caveman-Cloud-Konto |

## Recherche & Skills

| Skill | Quelle | Zweck |
|-------|--------|-------|
| `last30days` | [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) (MIT) | Was in den letzten 30 Tagen zu einem Thema gesagt wurde (Reddit, X, YouTube, HN …). Browser-Cookies nur nach ausdrücklicher Zustimmung |
| `find-skills` | [vercel-labs/skills](https://github.com/vercel-labs/skills) (MIT) | Sucht passende Skills auf skills.sh |
| `task-observer` | [rebelytics/one-skill-to-rule-them-all](https://github.com/rebelytics/one-skill-to-rule-them-all) (CC BY 4.0, Eoghan Henn und Mitwirkende) | Schlägt aus Arbeitssitzungen Verbesserungen für Skills vor |

## Hinweise

- `ui-ux-pro-max`: Die Suchskripte brauchen Python 3 und werden vom Repo-Root aus aufgerufen (`.claude/skills/ui-ux-pro-max/scripts/search.py`).
- `find-skills`: Mit `npx skills add … -g` installierte Skills landen im Container und sind nach einer Cloud-Sitzung wieder weg. Damit ein Skill dauerhaft bleibt, gehört er in dieses Repo.
- Übernommen wurden nur die Skills selbst, ohne die Hooks der Original-Plugins (Superpowers, Impeccable, last30days, Caveman). Bei `last30days` fehlen die Demo-Bilder aus `assets/`.
- Deutsche Text-Skills: Sie stammen aus copycraft (Stand Commit 7d88d95). Die optionale gemeinsame Referenz liegt unter `shared/references/conversion-principles.md`.
- `logo-design`: Stand Commit e9eaddc. Die Skripte brauchen nur Python 3. Die Referenzbibliothek unter `assets/library/svg/` enthält 1.432 Logos fremder Marken; sie dienen nur zum Studieren und fallen nicht unter die MIT-Lizenz (siehe `.claude/skills/logo-design/TRADEMARKS.md`).

## Agenten

`.claude/agents/` enthält 283 Subagenten aus [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents) (MIT), dieselbe Auswahl, die `./scripts/install.sh --tool claude-code` installiert: Marketing, Paid Media, Sales, Design, Produkt, Projektmanagement, Engineering, Testing, Security, Finanzen, Spieleentwicklung und weitere. Claude ruft sie über das Agent-Tool auf, zum Beispiel „lass den TikTok-Strategen drüberschauen“.

Hinweis: Claude lädt die Beschreibungen aller Agenten in jede Sitzung (rund 20.000 Tokens). Wer weniger Verbrauch will, löscht nicht benötigte Dateien aus `.claude/agents/`.
