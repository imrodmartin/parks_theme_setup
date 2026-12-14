# Parks Theme Setup

A Drupal recipe for the **Acquia Drupal 12 Site Building** course. Applied by
trainees at the end of Learning Module 1.

It does six things:

1. Installs **Parks Theme** and makes it the default front-end theme
2. Enables **UI Patterns**, which is what makes the theme's seven Single
   Directory Components placeable in Layout Builder
3. Enables core's **Datetime Range**, which the Session dates field in Learning
   Module 2 needs
4. Places the theme's 11 default blocks
5. Downloads, **without enabling**, the contributed modules trainees turn on
   later: Pathauto (and Token), Redirect, Editoria11y and Devel
6. Downloads the **parks_demo_content** recipe applied in Learning Module 2

Drush cannot be installed on Drupal 12.0.0 (its dependencies need Symfony 6 or
7, and core ships Symfony 8), so every command below uses core's own
`vendor/bin/dr`.

## Before you start: allow pre-release modules

On Drupal 12.0.0, Redirect has only a development release and Devel only a
release candidate. Composer refuses both unless the site allows them, so run
these two commands once, before `composer require`. `prefer-stable` keeps every
other package on a stable release.

```bash
composer config minimum-stability dev
composer config prefer-stable true
```

Without them, `composer require imrodmartin/parks_theme_setup:^1.3` fails. With
the older `^1.0` constraint it quietly installs 1.2.0 instead, which downloads
none of the modules.

## Install and apply

Recipe paths given to `dr` are resolved from the webroot, so from the project
root use `../recipes/...`.

### DDEV

```bash
ddev composer config minimum-stability dev
ddev composer config prefer-stable true
ddev composer config repositories.parks_theme '{"type":"vcs","url":"https://github.com/imrodmartin/parks_theme","no-api":true}'
ddev composer config repositories.parks_demo_content '{"type":"vcs","url":"https://github.com/imrodmartin/parks_demo_content","no-api":true}'
ddev composer config repositories.parks_theme_setup '{"type":"vcs","url":"https://github.com/imrodmartin/parks_theme_setup","no-api":true}'
ddev composer require imrodmartin/parks_theme_setup:^1.3
ddev exec vendor/bin/dr cache:rebuild
ddev exec vendor/bin/dr recipe:apply ../recipes/parks_theme_setup
ddev exec vendor/bin/dr cache:rebuild
```

`"no-api": true` makes Composer clone these repositories over HTTPS instead of
calling the GitHub API. A classroom shares one IP address, hits GitHub's
anonymous API limit within minutes, and Composer then falls back to SSH, which
fails for anyone without a GitHub key.

### Acquia Cloud IDE or any other shell

Run the same commands without `ddev ` and without `exec`.

## Do not skip either cache rebuild

Rebuild the cache after applying the recipe as well. Without it, enabling Media
next fails with `Class "ui_patterns_field_formatters_field_formatter_info_alter"
does not exist`, and Media ends up enabled with no media types.

The first rebuild, before the recipe, is needed for a different reason.
Drupal caches its list of available modules and themes. Composer has just put a
new theme on disk, and until the cache is rebuilt Drupal does not know it
exists. Skip that step and the recipe fails with:

```
Validation errors were found in recipe.yml:
 - [install][4]: "parks_theme" is not a known module or theme.
```

That message means the cache is stale, not that the theme is missing.

## What to expect

`composer require` installs the theme to `themes/custom/parks_theme`, this recipe
to `recipes/parks_theme_setup`, the demo content recipe to
`recipes/parks_demo_content`, and UI Patterns, Pathauto, Token, Redirect,
Editoria11y and Devel to `modules/contrib`. Only UI Patterns is enabled.

Drupal then **unpacks** the recipe: its dependencies are hoisted into your root
`composer.json` and the recipe itself is removed from your requirements. The
recipe files stay in `recipes/` so they can be applied. This is normal, and it
is why `imrodmartin/parks_theme_setup` will not appear in your `composer.json`
afterwards.

## Verify

Core's `dr` has no `config:get` or `pm:list`, so check in the browser:

- **Appearance**: Parks Theme is the default theme.
- **Extend**: UI Patterns and Datetime Range are enabled; Pathauto, Redirect,
  Editoria11y and Devel are listed but not enabled.

Then visit **Structure > Block layout**. The Parks Theme tab should show blocks
already placed in Header, Primary menu, Breadcrumb, Content and Footer.

## Recipes cannot be un-applied

There is no uninstall and no rollback. Snapshot your database first if you want
a way back.

## Licence

GPL-2.0-or-later
