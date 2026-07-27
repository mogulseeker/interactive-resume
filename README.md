# Interactive Resume — Nate Anderson

A self-contained interactive resume: career timeline and skills, rebuilt from a
Tableau workbook as plain HTML. No build step, no dependencies, no external
requests — each file runs standalone.

| File | Purpose |
|---|---|
| `index.html` | Full page. The standalone version. |
| `embed.html` | Compact build (~30% shorter) for embedding in a fixed-height iframe. |

Both are the same data and interactions:

- Career timeline (Gantt) — filter by category, click a role to highlight the skills used there
- Skills grouped by software / soft skills / interests, sized by depth
- Hover and keyboard tooltips, table views for both charts, light & dark themes

## Embedding

```html
<iframe src="https://mogulseeker.github.io/interactive-resume/embed.html"
        style="width:100%;height:1650px;border:0" loading="lazy"
        title="Nate Anderson — interactive resume"></iframe>
```

In Google Sites: **Insert → Embed → By URL**, then drag the frame taller.

## Updating

Edit the `DATA` object inline in the HTML, or regenerate from the source workbook.
