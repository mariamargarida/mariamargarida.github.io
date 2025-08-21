## CSS System Documentation

This project provides a lightweight CSS/SCSS system composed of reset styles, responsive mixins, a small grid/flex utility set, typography helpers, color palette, and a few base components. Include `assets/stylesheets/application.css` to use it.

- Entry point: `assets/stylesheets/application.css`
- Source: `assets/stylesheets/**/*.scss`

### Getting started

1) Link the compiled CSS in your HTML head:

```html
<link rel="stylesheet" href="assets/stylesheets/application.css" />
```

2) Use utilities and components in your markup:

```html
<body class="flex dir-column al-center pdt-40 fvh">
  <header class="flex dir-row wrap jus-between">
    <div class="w-100 flex dir-row wrap jus-between al-center">
      <a href="#"><h5 class="t-center DM greenish-blue">Brand</h5></a>
      <div class="flex dir-row">
        <a href="#"><h5 class="DM">Link</h5></a>
      </div>
    </div>
  </header>
  <main class="max-width pdt-50 flex dir-column al-center jus-center">
    <h1 class="Frank">Hello</h1>
    <p class="subtitle-32 Frank">Subheading</p>
  </main>
  <footer class="max-width flex dir-row jus-center pdt-100 pdb-75">
    <a class="DM" href="#">Twitter</a>
  </footer>
 </body>
```

### Contents

- Mixins: `docs/styles/mixins.md`
- Palette: `docs/styles/palette.md`
- Grid & Flex: `docs/styles/grid.md`
- Helpers: `docs/styles/helpers.md`
- Typography: `docs/styles/typography.md`
- Components & Base: `docs/styles/components.md`

### Conventions

- Classes and mixins use hyphenated names; avoid IDs and `!important`.
- Mobile-first; media mixins `tablet`, `desktop`, `hd` control breakpoints.
- Favor generic utilities (e.g., `flex`, `w-50`, `pdt-20`).

