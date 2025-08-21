## Typography

Sources: `atoms/_base.scss`, `resources/_fonts.scss`

### Headings

- `h1` 3.75rem, 700
- `h2` 3rem, 700
- `h3` 2rem, 700
- `h4` 1.5rem, 700
- `h5` 1.25rem, 700
- `h6` 1.125rem, 700

### Text styles

- `.subtitle-32` → 2rem/42px, 400
- `.subtitle-18` → 1.125rem/26px, 400
- `.body-16` → 1rem/24px, 400

### Font families

- `.Frank` → 'Frank Ruhl Libre', serif
- `.DM` → 'DM Sans', sans-serif
- `@mixin sans_serif($w:300)` to set DM Sans with weight

Example:

```html
<h1 class="Frank">Display</h1>
<p class="subtitle-32 Frank">Subheading</p>
<p class="body-16 DM">Body copy</p>
```

### Links

- Default color `$pink`, underline on hover at desktop via border-bottom

