# Catalogue

## The six sets

| Set | Call | File under `src/resources/` | Icons | viewBox |
|---|---|---|---|---|
| Heroicons 24, outline | `Svg::heroicon()->outline($name)` | `heroicons/normal/outline.php` | 324 | `0 0 24 24` |
| Heroicons 24, solid | `Svg::heroicon()->solid($name)` | `heroicons/normal/solid.php` | 324 | `0 0 24 24` |
| Heroicons 20 | `Svg::heroicon()->mini($name)` | `heroicons/mini/solid.php` | 324 | `0 0 20 20` |
| Heroicons 16 | `Svg::heroicon()->micro($name)` | `heroicons/micro/solid.php` | 316 | `0 0 16 16` |
| interface | `Svg::icon()->ui($name)` | `customicons/ui/solid.php` | 3 | per icon |
| logos | `Svg::icon()->logo($name)` | `customicons/logo/solid.php` | 2 | per icon |

Each set is a PHP file returning an array keyed by icon name. The value is the list of SVG elements of the icon, with
an optional `viewBox` entry.

## Heroicons

The four Heroicons sets are generated from Heroicons 2.2.0 by `bin/update-heroicons` (see
[extension.md](extension.md)). The version is written in the header of each generated file.

| Heroicons source | Set |
|---|---|
| `24/outline` | outline |
| `24/solid` | solid |
| `20/solid` | mini |
| `16/solid` | micro |

### Names

An icon name is the Heroicons file name without `.svg`, in kebab-case: `arrow-up-tray`, `chevron-right`,
`exclamation-circle`, `magnifying-glass`. The names shown on [heroicons.com](https://heroicons.com/) are the same.

The outline, solid and mini sets contain the same 324 names. The micro set has 316: these eight names exist in the
other three sets but not in micro:

- `arrow-left-on-rectangle`
- `arrow-right-on-rectangle`
- `arrow-small-down`
- `arrow-small-left`
- `arrow-small-right`
- `arrow-small-up`
- `minus-small`
- `plus-small`

`Svg::heroicon()->micro('plus-small')` throws `SVG "plus-small" not found in solid/micro`.

### Colour

Outline icons draw with `stroke="currentColor"`, the three solid sets fill with `fill="currentColor"`: the icon takes
the text colour of its context, or the one set by a `text-…` class.

## Custom icons

The `ui` and `logo` sets hold Blackcube's own icons. Each one declares its own viewBox.

### Interface icons

| Name | viewBox | Colour |
|---|---|---|
| `checkbox` | `0 0 14 14` | The two `<path>` carry only a stroke width: the caller sets the stroke colour with a class. |
| `dot` | `0 0 6 6` | A `<circle>` with no colour, under the inherited `fill="none"`: the caller sets a `fill-…` class. |
| `navigation-separator` | `0 0 22 80` | `stroke="currentcolor"` on the `<path>`: the text colour. |

`checkbox` contains two marks, a check and a dash, both hidden by `opacity-0`. The check shows with
`group-has-checked:opacity-100`, the dash with `group-has-indeterminate:opacity-100`: a parent element must carry the
`group` class and contain the checkbox input.

```php
echo Svg::icon()->ui('checkbox')->addClass('stroke-white');
echo Svg::icon()->ui('dot')->addClass('size-1.5', 'fill-primary-500');
echo Svg::icon()->ui('navigation-separator')
    ->attribute('preserveAspectRatio', 'none')
    ->addClass('h-full', 'w-6', 'text-neutral-200');
```

### Logos

| Name | viewBox | Colour |
|---|---|---|
| `blackcube` | `0 0 128 127.98` | Fixed. Each of the seven `<path>` carries its own `fill` (`#FF4400`, `#00BBFF`, `#181B1E`), four of them an `opacity` (`0.25`, `0.15`). |
| `blerp` | `0 0 339 339` | Mixed. The check mark and the left strokes use `stroke="currentColor"`. The four right strokes carry `stroke-neutral-*` classes, three of them with a `dark:` variant. |

The `blerp` classes require Tailwind to scan the package, see [installation.md](installation.md).

```php
echo Svg::icon()->logo('blackcube')->addClass('size-8');
echo Svg::icon()->logo('blerp')->addClass('size-8', 'text-neutral-900', 'dark:text-white');
```

Both logos are proprietary: neither the BSD-3-Clause License of the package nor the MIT License of Heroicons applies
to them.

## Checking that a name exists

A name that is not in the set throws at render time. To check a name before using it, look for its key in the set
file:

```bash
grep -n "'arrow-up-tray' =>" vendor/blackcube/icons/src/resources/heroicons/normal/outline.php
```

or list the names of a set from PHP:

```php
$names = array_keys(require 'vendor/blackcube/icons/src/resources/heroicons/micro/solid.php');
```
