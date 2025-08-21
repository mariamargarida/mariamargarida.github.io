## Components and Base Elements

Sources: `atoms/_base.scss`, `blocs/_header.scss`, `blocs/_footer.scss`

### Header

Semantic `header` element is styled to be non-selectable with spacing rules for nested links and containers. Responsive adjustments at `desktop`.

Recommended structure:

```html
<header class="flex dir-row wrap jus-between">
  <div class="w-100 flex dir-row wrap jus-between al-center">
    <a href="#"><h5 class="t-center DM greenish-blue">Brand</h5></a>
    <div class="flex dir-row">
      <a href="#"><h5 class="DM">Link</h5></a>
      <a href="#" class="ml-40"><h5 class="DM">Another</h5></a>
    </div>
  </div>
  <!-- nested div spacing handled by header styles -->
 </header>
```

### Footer

- `.footer-fix` → sticks footer to bottom when needed

```html
<footer class="max-width flex dir-column wrap jus-center pdt-100 pdb-75">
  <div class="w-100">
    <div class="pdt-10 flex dir-row jus-center">
      <a class="DM" href="#">Linkedin</a>
    </div>
  </div>
</footer>
```

### Separator

- `.separator` → short horizontal line using `$light`

```html
<div class="separator mt-20"></div>
```

### Base elements

- `html` background uses `$silver` and forces vertical scrollbar
- `main` is flex child: `flex: 1 0 auto`
- `b` (600), `strong` (800), `i` italic

