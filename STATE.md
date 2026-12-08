# State
Updated: 2026-12-08 by Claude (Opus 5.5)

## Now

1.6.7 is released (PUC 6.0). `develop` carries the fleet "current and consistent" pass: the fleet exclusion list in `.distignore` and `.gitattributes` (this repo holds the fleet source for both), PHPStan at level 5 with a day-one baseline (41 errors), `config.platform.php` pinned to `Requires PHP` 8.1, and `mai-sites.json` gitignored.

## Next

- Patch re-release with the new exclusions (fleet plan decision 4B), when Mike approves it.

## Blocked / waiting on

Nothing.

## Verify

- `zsh ~/Plugins/.agents/audit.sh mai-accordion` prints only the plugin name.
- `composer install && composer stan` reports no errors.
- `php <deployable-guard v1>/bin/deployable-guard check --root=.` prints OK.

## Gotchas

- `.distignore` and `.gitattributes` here are the fleet source. Every other plugin's copy must be byte-identical; `~/Plugins/.agents/conventions.sh` checks against these.
- Paid plugin: pushing an annotated `X.Y.Z` tag creates the GitHub Release through `.github/workflows/release.yml`.
- A dev `composer install` writes dev packages into `vendor/composer/installed.json`. Run `composer install --no-dev && composer dump-autoload --no-dev` before committing vendor.
