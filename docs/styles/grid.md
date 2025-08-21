## Grid and Flex Utilities

Source: `assets/stylesheets/resources/_grid.scss`

### Columns

- `.half` → 50% at desktop
- `.third` → 33.333% at desktop
- `.two-thirds` → 66.666% at tablet+
- `.fifth` → 15% at tablet+
- `.four-fifths` → 80% at tablet+

### Container width

- `.max-width` → constrained responsive container (85% → 70% at tablet → 50% at desktop; max-width 1000px)

### Flexbox

- Display: `.flex`, `.wrap`
- Direction: `.dir-row`, `.dir-column`
- Justify: `.jus-center`, `.jus-around`, `.jus-between`, `.jus-start`, `.jus-end`
- Align: `.al-center`, `.al-around`, `.al-between`, `.al-start`, `.al-end`
- Self: `.self-center`, `.self-start`, `.self-end`

Example layout:

```html
<div class="max-width flex dir-row wrap jus-between al-center">
  <div class="third">A</div>
  <div class="third">B</div>
  <div class="third">C</div>
  <div class="two-thirds">Wide section</div>
  <div class="fifth">Narrow</div>
  <div class="four-fifths">Content</div>
</div>
```

