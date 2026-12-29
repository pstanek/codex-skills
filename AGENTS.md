# Agent — marketplace `pstanek-skills`

To repozytorium jest katalogiem **wielokrotnego użytku**. Nie ma tu kontraktu żadnego produktu.

Podejście jak Open Mercato, bez ich pipeline’u:

| Warstwa | Gdzie |
| --- | --- |
| Craft | to repo (`plugins/`) |
| Kontrakt produktu | `AGENTS.md` (+ specy) w appie |
| Skill tylko tego appa | dopiero gdy powstanie — źródło w appie, instalacja do `.agents/skills` |
| Co skanują Cursor i Codex | `~/.agents/skills` (symlinki z `scripts/install-skills.sh`) oraz pluginy Codex |

## Co tu trzymać

Skill należy tutaj, jeśli jego treść jest prawdziwa w drugim projekcie bez zmiany słów.

- Craft: landing, copy, visual shortcuts, spec-first, warstwy danych, testy, Tailwind/shadcn.
- Nie: ścieżki jednego appa, `NB-SPEC`, coming soon, waitlista, Shopify, brandbook JSONB.
- Nie: cudze skille. Każdy obcy zestaw: `npx skills add … -g` albo `bunx skills add … -g`. Zawsze `-g`. Nie kopiuj do `plugins/`.

Kontrakt repo (deploy, schema, tenancy tego produktu) zostaje w `.agents/skills` albo `AGENTS.md` tamtego projektu.

## Katalog

| Plugin | Kiedy czytać `SKILL.md` |
| --- | --- |
| `landing-page-design` | landing, marketing UI, konwersja, system wizualny strony |
| `panel-copywritera` | polskie copy sprzedażowe |
| `visual-shortcuts` | skróty-prompty (`/blueprint`, `/hook10`, …) |
| `engineering-shortcuts` | 25 osobnych skilli, m.in. `$how`, `$why`, `$architect`, `$ketchup`. Czytaj tylko wskazane skille. |
| `spec-writing` | nowy moduł, architektura, plan bez kodu |
| `repository-writing` | serwis vs repozytorium, tenant, błędy integracji |
| `testing` | dobór unit/integration/E2E |
| `tailwind-ui` | shadcn, tokeny, powierzchnie UI |

Nie instaluj całego katalogu w każdej sesji. Włącz plugin, którego ten wątek używa.

## Autorstwo

Nowy plugin: `plugins/<plugin>/skills/<skill>/SKILL.md` + jeden wpis na plugin w `.agents/plugins/marketplace.json`. Walidacja: `validate_plugin.py`. Po zmianie: cachebuster i `codex plugin add <name>@pstanek-skills` w nowym wątku.

Źródłem skilli jest `plugins/`. Po edycji `engineering-shortcuts` odśwież krótkie nazwy przez `./scripts/install-skills.sh`. Katalog `.local-skills/` generuje instalator.
