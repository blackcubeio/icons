# Installation

## Composer

```bash
composer require blackcube/icons
```

## Requirements

- PHP 8.2+
- `yiisoft/html ^4.3`

The package has no other dependency, Blackcube or otherwise.

## Wiring

There is nothing to register. The package ships no configuration file and no DI definition: `Svg` is created through
its static factories, `Svg::heroicon()` and `Svg::icon()`, and reads its icon sets from its own `src/resources/`
directory.

Each set file is loaded on first use and kept in a static cache for the rest of the process.

## Tailwind classes inside the icons

The widget adds no class, but some icons carry classes in their own markup:

| Icon | Classes in the markup |
|---|---|
| `ui` `checkbox` | `opacity-0`, `group-has-checked:opacity-100`, `group-has-indeterminate:opacity-100` |
| `logo` `blerp` | `stroke-neutral-700` to `stroke-neutral-400`, `dark:stroke-neutral-300`, `-400`, `-600` |

These classes exist in the application's CSS only if Tailwind scans the package files. With Tailwind v4, add the
package resources to the sources, for instance:

```css
@source "../vendor/blackcube/icons/src/resources";
```

The path is relative to the CSS file; adapt it to your layout. Applications that use none of these icons can skip
this step.

## Verifying the installation

```php
use Blackcube\Icons\Svg;

echo Svg::heroicon()->outline('check')->addClass('size-6');
```

The output is an `<svg>` element with `viewBox="0 0 24 24"`, `stroke="currentColor"` and `class="size-6"`.
