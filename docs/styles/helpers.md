## Helper Utilities

Source: `assets/stylesheets/resources/_helpers.scss`

### Display and layout

- `.block`, `.ib`, `.hide`
- `.fw` (100% width), `.fh` (100% height), `.fvw`/`.fvh` (viewport), `.fvw-80`
- Floats: `.left`, `.right`, `.center` (centers block), `.img-center` (centers images)
- `.relative`, `.visible`, `.clear:after`
- `.z-index` (100)

### Text utilities

- Alignment: `.t-left`, `.t-right`, `.t-center`, `.t-justify`
- Transform: `.upper`, `.lower`, `.cammel`, `.no-upper`
- Decoration: `.underline`, `.t-shadow`
- Line height: `.lh-100`, `.lh-150`
- Truncate: `.truncate`
- Selection: `.no-select`

### Spacing scale

- Margins: `.mt-0|5|10|15|20|30|35|40|50|75|100|120|150|200|250`, with `.mt--20`
- `.mr-*`, `.mb-*` (includes `.mb--20`), `.ml-*` with the same values
- Padding: `.pdt-*`, `.pdr-*`, `.pdb-*`, `.pdl-*` with values 5–100

Example:

```html
<div class="mt-50 mb-30 pdt-20 pdb-20">
  <p class="truncate">Long text that will be truncated…</p>
</div>
```

### Opacity

- `.o-10`, `.o-20`, …, `.o-90`, `.o-97`

### Draggable cursor

- `.drag` (uses `grab` and `grabbing` on active)

### Separator rule

- `.separate` → 90vw 1px rule using `$light`

