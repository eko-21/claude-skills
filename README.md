# Claude Skills

Sammlung von Claude-Code-Skills. Jeder Skill liegt unter `.claude/skills/<name>/` und wird in jeder Claude-Code-Sitzung mit diesem Repository automatisch geladen.

| Skill | Quelle | Zweck |
|-------|--------|-------|
| `stop-slop` | [hardikpandya/stop-slop](https://github.com/hardikpandya/stop-slop) (MIT) | Entfernt typische KI-Schreibmuster aus Texten |
| `ui-ux-pro-max` | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) (MIT) | UI/UX-Wissensdatenbank: Stile, Farbpaletten, Schriftpaare, UX-Regeln, Design-Systeme |
| `design` | ebenda | Logo, Corporate Identity, Icons, Banner, Präsentationen (Logo-Generator braucht eigenen API-Key) |
| `design-system` | ebenda | Design-Tokens, Komponenten-Specs, Folien |
| `brand` | ebenda | Markenstimme, visuelle Identität, Styleguides |
| `ui-styling` | ebenda | shadcn/ui, Tailwind, Canvas-Designs |
| `banner-design` | ebenda | Banner für Social Media, Werbung, Web und Print |
| `slides` | ebenda | HTML-Präsentationen mit Chart.js |
| `task-observer` | [rebelytics/one-skill-to-rule-them-all](https://github.com/rebelytics/one-skill-to-rule-them-all) (CC BY 4.0, Eoghan Henn und Mitwirkende) | Beobachtet Arbeitssitzungen und schlägt Verbesserungen für bestehende und neue Skills vor |
| `find-skills` | [vercel-labs/skills](https://github.com/vercel-labs/skills) (MIT) | Sucht passende Skills auf skills.sh und hilft beim Installieren |
| `tiktok-autopost` | eigener Skill | Postet fertige Clips mit den gespeicherten Standard-Einstellungen auf TikTok (über den Videos-Connector) |
| `humanizer-de` | [bndkts/copycraft](https://github.com/bndkts/copycraft) (MIT, Benedikt Scheungraber) | Entfernt deutsche KI-Marker (Floskeln, Nominalstil, Behördenton) aus Texten |
| `texten-de` | ebenda | Schreibt deutsche Werbetexte von Grund auf (Überschriften, Nutzen, Handlungsaufrufe) |
| `du-sie-check` | ebenda | Prüft, ob du/Sie im ganzen Text einheitlich ist |
| `typografie-de` | ebenda | Deutsche Typografie: „Anführungszeichen“, Zahlen, Datum, Währung |
| `brand-voice` | ebenda | Legt die Markenstimme fest und erzeugt `brand-brief.md`, an der sich die Text-Skills orientieren |
| `logo-design` | [kaankiziltug/logo-design-skill](https://github.com/kaankiziltug/logo-design-skill) (MIT) | Logo-Design vom Briefing bis zu fertigen Dateien: Konzepte, saubere SVG-Logos, Tests (16 px, einfarbig), Präsentation, Export-Varianten |

Hinweis zu `ui-ux-pro-max`: Die Suchskripte brauchen Python 3 und werden vom Repo-Root aus aufgerufen (`.claude/skills/ui-ux-pro-max/scripts/search.py`).

Hinweis zu `find-skills`: Mit `npx skills add … -g` installierte Skills landen im Container und sind nach einer Cloud-Sitzung wieder weg. Damit ein Skill dauerhaft bleibt, gehört er in dieses Repo unter `.claude/skills/`.

Hinweis zu den deutschen Text-Skills: Sie stammen aus copycraft (Stand Commit 7d88d95). Die optionale gemeinsame Referenz liegt unter `shared/references/conversion-principles.md`.

Hinweis zu `logo-design`: Stand Commit e9eaddc. Die Skripte brauchen nur Python 3. Die Referenzbibliothek unter `assets/library/svg/` enthält 1.432 Logos fremder Marken; sie dienen nur zum Studieren und fallen nicht unter die MIT-Lizenz (siehe `.claude/skills/logo-design/TRADEMARKS.md`).
