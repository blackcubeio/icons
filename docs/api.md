# API

`Blackcube\Icons\Svg` is the only class of the package. An icon is built in three steps: a factory, a set selector
that gives the icon name, optional attribute setters. It is then rendered with `render()` or by casting it to string.

```php
use Blackcube\Icons\Svg;

echo Svg::heroicon()->outline('arrow-up-tray')->addClass('size-6', 'text-primary-600');
```

## Factories

| Method | Family | Icons read from |
|---|---|---|
| `Svg::heroicon(): static` | Heroicons | `src/resources/heroicons/` |
| `Svg::icon(): static` | Blackcube's own icons | `src/resources/customicons/` |

Both create a new instance. Called on a subclass, they return an instance of that subclass.

## Set selectors

A selector sets the icon name and the set it is looked up in.

| Method | Factory | Set | Default viewBox |
|---|---|---|---|
| `outline(string $name)` | `heroicon()` | Heroicons 24, outline | `0 0 24 24` |
| `solid(string $name)` | `heroicon()` | Heroicons 24, solid | `0 0 24 24` |
| `mini(string $name)` | `heroicon()` | Heroicons 20, solid | `0 0 20 20` |
| `micro(string $name)` | `heroicon()` | Heroicons 16, solid | `0 0 16 16` |
| `ui(string $name)` | `icon()` | interface icons | `0 0 24 24` |
| `logo(string $name)` | `icon()` | logos | `0 0 200 200` |

An icon may declare its own viewBox, which then replaces the default one. Every icon of the `ui` and `logo` sets does.

```php
echo Svg::heroicon()->outline('chevron-right');
echo Svg::heroicon()->solid('eye');
echo Svg::heroicon()->mini('exclamation-circle');
echo Svg::heroicon()->micro('check');

echo Svg::icon()->ui('checkbox');
echo Svg::icon()->logo('blackcube');
```

### Factory and selector go together

`ui()` and `logo()` switch the instance to the custom family, so `Svg::heroicon()->ui('dot')` renders the `dot` icon.

`outline()`, `solid()`, `mini()` and `micro()` keep the family chosen by the factory. On an instance created by
`Svg::icon()` they look for a custom set that does not exist: `Svg::icon()->solid('eye')` throws
`Icons file not found: solid/normal`. Create Heroicons with `heroicon()` and custom icons with `icon()`.

## Attribute setters

| Method | Effect |
|---|---|
| `id(string $id)` | Sets the `id` attribute. |
| `addClass(string ...$classes)` | Appends classes to the `class` attribute, separated by spaces. Successive calls add up. |
| `attribute(string $name, mixed $value)` | Sets one attribute, replacing any previous value. |
| `attributes(array $attributes)` | Merges an array of attributes; a key already set is replaced. |

```php
$icon = Svg::heroicon()->solid('eye')
    ->id('toggle-password')
    ->addClass('size-5')
    ->addClass('text-neutral-500', 'hover:text-neutral-700')
    ->attribute('data-role', 'decoration');
```

Attributes are rendered by `yiisoft/html`: a `null` value omits the attribute, `true` renders it without a value.

```php
// Remove aria-hidden and give the icon a role
echo Svg::heroicon()->micro('check')
    ->attribute('aria-hidden', null)
    ->attribute('role', 'img');
```

## Immutability

Every selector and setter works on a clone and returns it; the instance it is called on is left unchanged. A
partially configured instance can therefore be shared:

```php
$base = Svg::heroicon()->addClass('size-5');

echo $base->outline('pencil');
echo $base->outline('trash');
```

## Rendering

`render(): string` returns the `<svg>` element. `__toString()` calls `render()`, so `echo` or `<?= ?>` is enough in a
view:

```php
<?= Svg::heroicon()->mini('x-mark')->addClass('size-4') ?>
```

The icon content (`<path>`, `<circle>`, `<g>`…) is inserted without encoding, one element per line.

### Attributes produced

All sets get `xmlns="http://www.w3.org/2000/svg"`, `aria-hidden="true"` and `data-slot="icon"`, plus:

| Set | Own attributes |
|---|---|
| outline | `fill="none"`, `stroke="currentColor"`, `stroke-width="1.5"`, `viewBox="0 0 24 24"` |
| solid | `fill="currentColor"`, `viewBox="0 0 24 24"` |
| mini | `fill="currentColor"`, `viewBox="0 0 20 20"` |
| micro | `fill="currentColor"`, `viewBox="0 0 16 16"` |
| ui | `fill="none"`, `viewBox="0 0 24 24"` |
| logo | `fill="none"`, `viewBox="0 0 200 200"` |

The final attributes are merged in this order, each step overriding the previous one:

1. the attributes of the set, above;
2. the icon's own `viewBox`, if it declares one;
3. the attributes given by the caller.

The caller can therefore replace any of them, `viewBox`, `fill`, `stroke` or `aria-hidden` included. There is no
`class` attribute unless the caller adds one.

For example, `Svg::heroicon()->solid('eye')->addClass('size-6')->render()` produces:

```html
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true" data-slot="icon" class="size-6"><path d="…"/>
<path fill-rule="evenodd" d="…" clip-rule="evenodd"/></svg>
```

Outline and solid Heroicons take their colour from `currentColor`, so a text colour class (`text-…`) colours them. For
the custom icons, see [catalog.md](catalog.md).

## Exceptions

All errors are `InvalidArgumentException` thrown by `render()`; configuring an instance never throws.

| Cause | Message |
|---|---|
| No selector called | `SVG name is required. Use outline(), solid(), mini(), micro(), ui() or logo() first.` |
| Name not in the set | `SVG "<name>" not found in <type>/<size>`, for instance `SVG "plus-small" not found in solid/micro` |
| No set file for the factory and selector pair, e.g. `Svg::icon()->solid()` | `Icons file not found: solid/normal` |

## Constants

| Constant | Value |
|---|---|
| `SIZE_NORMAL` | `'normal'` |
| `SIZE_MINI` | `'mini'` |
| `SIZE_MICRO` | `'micro'` |
| `SIZE_UI` | `'ui'` |
| `SIZE_LOGO` | `'logo'` |
| `TYPE_OUTLINE` | `'outline'` |
| `TYPE_SOLID` | `'solid'` |

Size and type together name a set: the set file is `<family>/<size>/<type>.php` and error messages show
`<type>/<size>`. The outline type exists only for the normal size.
