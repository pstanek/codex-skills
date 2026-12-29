# pstanek Codex skills

Personal Codex plugin marketplace. Reusable craft only. Product contracts stay in the app repo.

A skill belongs here if its text is still true in a second project without renaming the product.

Third-party skills stay out of this repo. Every foreign set: `npx skills add … -g` (or `bunx skills add … -g`). Always `-g`.

## Included plugins

- `landing-page-design` — landing-page strategy, conversion copy, SEO, and visual-system guidance.
- `panel-copywritera` — iterative improvement of Polish sales copy using five direct-response perspectives.
- `visual-shortcuts` — Polish slash-command shortcuts for visual and structured work.
- [`engineering-shortcuts`](plugins/engineering-shortcuts/skills) — 25 individually selectable skills for understanding code, designing changes, checking results, and catching up.
- `spec-writing` — implementation specs before a module or architecture change.
- `repository-writing` — service vs repository boundaries, tenant filters, typed integration errors.
- `testing` — unit/integration/E2E: layer boundaries, real test DB, behavior over JSX.
- `tailwind-ui` — shadcn-first UI, theme tokens as CSS variables, separate surfaces.

## Engineering shortcuts

One plugin contains 25 skills. In a new Codex task, type `$` and pick the skill you want. You can combine skills in one message.

| Purpose | Local names |
| --- | --- |
| Understand a change | `$how`, `$why`, `$teach`, `$in-your-own-words`, `$bro`, `$sharpen`, `$reframe` |
| Design and plan | `$architect`, `$spec`, `$arena`, `$swarm` |
| Check behavior | `$blast-radius`, `$interrogate`, `$debug`, `$tdd`, `$benchmark`, `$verify`, `$verification-writing` |
| Catch up | `$recall`, `$ketchup`, `$ketchup-video`, `$show-me-your-work` |
| Improve agent workflows | `$reflect`, `$correct`, `$automate-me` |

For short names such as `$why`, run `./scripts/install-skills.sh` after cloning or updating this checkout. Codex prefixes skills inside plugin directories with the plugin name, even through symlinks. The installer stages local copies under the ignored `.local-skills/` directory and links them into `~/.agents/skills`. Edit the sources under `plugins/engineering-shortcuts/skills/` and rerun the installer to refresh the copies.

```text
$how $why Jak działa ten limit i dlaczego go wprowadziliśmy?
$architect $spec Porównaj rozwiązania i przygotuj plan w rozmowie.
$blast-radius Co może zepsuć ta zmiana?
$ketchup
$recall Gdzie skończyliśmy pracę nad eksportem?
```

For a Git marketplace installation, run these commands after pushing and start a fresh task. The plugin provides names such as `$engineering-shortcuts:why`. If both installations are active, both names are available.

```bash
codex plugin marketplace upgrade pstanek-skills
codex plugin add engineering-shortcuts@pstanek-skills
```

## Add a skill

Add a directory at `plugins/<plugin-name>/skills/<skill-name>/SKILL.md`, then validate the plugin:

```bash
python3 /Users/pstanek/.codex/skills/.system/plugin-creator/scripts/validate_plugin.py plugins/<plugin-name>
```

## Use this marketplace locally

Cursor and Codex user-level discovery (symlinks into `~/.agents/skills`):

```bash
./scripts/install-skills.sh
```

Codex plugins (optional, same files, Codex UI):

```bash
codex plugin marketplace add "$PWD"
codex plugin add landing-page-design@pstanek-skills
```

After a plugin update, run the cachebuster helper, reinstall it, and start a new Codex task:

```bash
python3 /Users/pstanek/.codex/skills/.system/plugin-creator/scripts/update_plugin_cachebuster.py plugins/<plugin-name>
codex plugin add <plugin-name>@pstanek-skills
```
