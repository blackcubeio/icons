# Documentation — blackcube/icons

SVG icon sets and the `Svg` widget that renders them, for Yii3.

## What this package gives you

One class, `Blackcube\Icons\Svg`, and six icon sets in two families:

```
┌──────────────────────────────────────────────────────────────┐
│  Svg::heroicon()            Heroicons (Tailwind Labs, MIT)   │
│    ->outline($name)         24 x 24, stroked                 │
│    ->solid($name)           24 x 24, filled                  │
│    ->mini($name)            20 x 20, filled                  │
│    ->micro($name)           16 x 16, filled                  │
├──────────────────────────────────────────────────────────────┤
│  Svg::icon()                Blackcube's own icons            │
│    ->ui($name)              interface icons                  │
│    ->logo($name)            Blackcube and Blerp logos        │
└──────────────────────────────────────────────────────────────┘
```

The widget returns an `<svg>` element. It sets no class: the size and the colour come from the classes the caller adds.

## Contents

| File | Topic |
|---|---|
| [installation.md](installation.md) | Composer install, requirements, what needs no wiring, Tailwind scanning |
| [api.md](api.md) | Factories, set selectors, attribute setters, rendering, exceptions |
| [catalog.md](catalog.md) | The six sets, icon names, the custom icons, how to check that a name exists |
| [extension.md](extension.md) | Application icons by inheritance, updating Heroicons, adding icons or sets to the package |

## When to use what

| You want… | Use |
|---|---|
| A stroked 24 x 24 icon | `Svg::heroicon()->outline($name)` |
| A filled 24 x 24 icon | `Svg::heroicon()->solid($name)` |
| A filled icon for small spaces (buttons, inputs) | `Svg::heroicon()->mini($name)` or `->micro($name)` |
| The checkbox mark, the badge dot or the breadcrumb separator | `Svg::icon()->ui($name)` |
| The Blackcube or Blerp logo | `Svg::icon()->logo($name)` |
| Icons of your own, rendered by the same widget | a subclass of `Svg`, see [extension.md](extension.md) |

## Conventions

- **Immutable object.** Every selector and setter returns a clone. A configured instance can be kept and derived without
  being modified.
- **Pair the factory with its selectors.** `heroicon()` goes with `outline()`, `solid()`, `mini()`, `micro()`;
  `icon()` goes with `ui()` and `logo()`. See [api.md](api.md) for what happens otherwise.
- **Errors at render time.** A missing or unknown name throws an `InvalidArgumentException` when the icon is rendered,
  not when it is configured.

## Licenses

- The code and the `ui` set: BSD-3-Clause, see `LICENSE.md`.
- The four Heroicons sets: MIT, Copyright (c) Tailwind Labs, Inc., see `LICENSE-heroicons.md`. The paths are
  repackaged as PHP arrays without change.
- The `blackcube` and `blerp` logos: proprietary. Neither license applies to them.
