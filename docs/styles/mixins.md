## Mixins

Source: `assets/stylesheets/resources/_mixins.scss`

### Responsive breakpoints

- `@include phablet { ... }` → min-width: 550px
- `@include tablet { ... }` → min-width: 750px
- `@include desktop { ... }` → min-width: 1200px
- `@include hd { ... }` → min-width: 1400px
- `@include resolution($r) { ... }` → custom min-width

Example:

```scss
.card { width: 100%; @include tablet { width: 70%; } @include desktop { width: 50%; } }
```

### Retina density

- `@include retina($dp)` → e.g., `@include retina(2) { font-size: 65%; }`

### Typography helper

- `@mixin sans_serif($w:300)` sets DM Sans stack and weight

```scss
h1 { @include sans_serif(700); }
```

### Interaction helpers

- `@include remove_tap_highlight()` removes tap highlight on webkit
- `@include no_select()` disables text selection
- `@include transition($duration:0.2)` adds ease-in-out transition
- `@include ease_out()` adds cubic-bezier transition
- `@include translate($x, $y)` applies transform translate

```scss
.btn { @include transition(0.3); &:hover { @include translate(0,-2px); } }
```

