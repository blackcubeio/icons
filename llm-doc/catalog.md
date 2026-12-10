# icons — set catalog

## The 6 sets

| Set | Call | File | Icons | viewBox | Source |
|---|---|---|---|---|---|
| outline 24 | `Svg::heroicon()->outline($name)` | `src/resources/heroicons/normal/outline.php` | 324 | `0 0 24 24` | Heroicons 2.2.0 |
| solid 24 | `Svg::heroicon()->solid($name)` | `src/resources/heroicons/normal/solid.php` | 324 | `0 0 24 24` | Heroicons 2.2.0 |
| mini 20 | `Svg::heroicon()->mini($name)` | `src/resources/heroicons/mini/solid.php` | 324 | `0 0 20 20` | Heroicons 2.2.0 |
| micro 16 | `Svg::heroicon()->micro($name)` | `src/resources/heroicons/micro/solid.php` | 316 | `0 0 16 16` | Heroicons 2.2.0 |
| ui | `Svg::icon()->ui($name)` | `src/resources/customicons/ui/solid.php` | 3 | per icon | Blackcube |
| logo | `Svg::icon()->logo($name)` | `src/resources/customicons/logo/solid.php` | 2 | per icon | Blackcube and Blerp logos |

Licenses: the four Heroicons sets are MIT (Tailwind Labs, Inc.); the `ui` set is BSD-3-Clause like the code; the `blackcube` and `blerp` logos are proprietary.

## Heroicons names

- A name is the official Heroicons SVG file name without `.svg`, kebab-case: `arrow-up-tray`, `chevron-right`, `exclamation-circle`.
- outline, solid and mini contain exactly the same 324 names (measured).
- micro has 8 fewer: `arrow-left-on-rectangle`, `arrow-right-on-rectangle`, `arrow-small-down`, `arrow-small-left`, `arrow-small-right`, `arrow-small-up`, `minus-small`, `plus-small`. Requesting one of them in micro throws `SVG "<name>" not found in solid/micro`.

## Custom icons

| Name | Set | viewBox | Colour: who sets it | Real call |
|---|---|---|---|---|
| `checkbox` | ui | `0 0 14 14` | the `<path>` only carry `stroke-width`: the caller provides the stroke colour through a class; each stroke shows through `group-has-checked` / `group-has-indeterminate` (the parent must carry the `group` class) | `bleet/src/Field/Checkbox.php:210` |
| `dot` | ui | `0 0 6 6` | `<circle>` without colour and inherited `fill="none"`: the caller sets a `fill-*` class | `bleet/src/Widgets/Badge.php:130` (`fill-primary-500`…) |
| `navigation-separator` | ui | `0 0 22 80` | `stroke="currentcolor"` on the `<path>`: text colour | `bleet/src/Widgets/Views/breadcrumb.php:84`, with `->attribute('preserveAspectRatio', 'none')` |
| `blackcube` | logo | `0 0 128 127.98` | each of the seven `<path>` carries its own `fill` (`#FF4400`, `#00BBFF`, `#181B1E`), four of them an `opacity` (`0.25`, `0.15`): the caller sets no colour | `dboard/src/Widgets/Views/sidebar.php:123` |
| `blerp` | logo | `0 0 339 339` | `stroke="currentColor"` on the check mark and on the three left strokes: text colour; the four right strokes carry the Tailwind classes `stroke-neutral-700`…`stroke-neutral-400`, the first, second and fourth with a `dark:` variant (`dark:stroke-neutral-300`, `-400`, `-600`), the third (`stroke-neutral-500`) without (`src/resources/customicons/logo/solid.php:29`): the application's Tailwind must scan this package for them to exist | — |

## Check that a name exists

Never guess a name: read the key in the set file.

```bash
grep -n "'arrow-up-tray' =>" src/resources/heroicons/normal/outline.php
```

A missing name throws `SVG "<name>" not found in <type>/<size>` at `render()`.
