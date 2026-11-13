# Building the deck with a "Slides" artifact type

Use this when the `Artifact` tool lists a Slides type. The type ships its own instructions (create the deck, write `project/deck.json` and one `project/slides/<id>.html` per slide, publish in batches). Follow those for files and calls; this page only maps the house style onto its slide format.

## Section and title

```html
<section id="race" data-transition="fade" style="background:#f6f3ec;color:#1c2230;font-family:'Space Grotesk', Arial, sans-serif;padding:128px;display:flex;flex-direction:column;gap:40px">
<h2 style="font-size:64px;font-weight:700;line-height:1.1">⚡ Two fans, same instant</h2>
  …diagram…
<aside>Speaker notes…</aside>
</section>
```

`deck.json` faces: Space Grotesk and JetBrains Mono via `https://fonts.googleapis.com/css2?family=…` links.

## Style strings

```
BOX  = display:flex;flex-direction:column;align-items:center;justify-content:center;gap:8px;background:#fffdf8;border:3px solid #1c2230;border-radius:20px
HOT  = same, background:#fbe3cf;border:3px solid #e8833a
GOOD = same, background:#dfeaf5;border:3px solid #3a6ea5
EMOJI = font-size:64px;line-height:1.1;text-align:center
LABEL = font-size:28px;font-weight:600;line-height:1.2;text-align:center
MONO  = font-family:'JetBrains Mono', monospace;font-size:24px;color:#2c5a8a;text-align:center
LINE  = color:#1c2230;border-width:4px
```

## Chain / two-lane (flow layout)

Row: `<div style="display:flex;align-items:center;justify-content:center;gap:16px">`, boxes `width:340px;padding:24px 16px;` + BOX, and between them
`<x-connector style="width:64px;height:0px;align-self:center;color:#1c2230;border-width:4px"></x-connector>`.
Two-lane: two such rows inside `<div style="flex:1;display:flex;flex-direction:column;justify-content:center;gap:64px">`.

## Converge / split / hub (pinned host)

Host: `<div style="position:relative;width:1664px;height:700px">` (max 24 pinned children: boxes + connectors). Boxes are pinned with `position:absolute;left;top;width;height` + BOX. Connectors use host coordinates and run edge-midpoint to edge-midpoint:

Converge (A 0,60 · B 0,440 · C 448,250, all 320×200):
```html
<x-connector x1="320" y1="160" x2="384" y2="160" head="none" style="LINE"></x-connector>
<x-connector x1="384" y1="160" x2="384" y2="350" head="none" style="LINE"></x-connector>
<x-connector x1="320" y1="540" x2="384" y2="540" head="none" style="LINE"></x-connector>
<x-connector x1="384" y1="540" x2="384" y2="350" head="none" style="LINE"></x-connector>
<x-connector x1="384" y1="350" x2="448" y2="350" style="LINE"></x-connector>
```
Split (C 448,250 → D 896,60 and E 896,440):
```html
<x-connector x1="768" y1="350" x2="832" y2="350" head="none" …>
<x-connector x1="832" y1="350" x2="832" y2="160" head="none" …>
<x-connector x1="832" y1="160" x2="896" y2="160" …>
<x-connector x1="832" y1="350" x2="832" y2="540" head="none" …>
<x-connector x1="832" y1="540" x2="896" y2="540" …>
```
Straight right: `x1 = left+width`, `x2 = next left`, same y (box top + height/2).
Two-way vertical (hub satellites, rows 0/260/520 × 180px): `x1=608 y1=180 x2=608 y2=260 head="both"`.

Only the last segment of a chained line has a head; segment ends must match exactly. Lines turn only in gutters (x = 384 / 832 / 1280), never along or through a box.

## Other slide pieces

- Chips: `<p style="background:#fffdf8;border:2px solid #e2dccf;border-radius:40px;padding:12px 28px;font-size:32px;font-weight:600">🧪 Unit tests</p>`
- Accent decision slide: section `background:#e8833a`, cards `background:#f6f3ec;border-radius:28px;padding:32px 56px`.
- Notes: one `<aside>` as the section's last child.
