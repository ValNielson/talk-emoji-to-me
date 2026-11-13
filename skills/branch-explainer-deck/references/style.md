# Visual style

## Canvas, palette, type

- 16:9, 1920×1080, 128px margins (1664×824 usable).
- Colors:
  - ink `#1c2230` (text, box borders, arrows, dark slides)
  - paper `#f6f3ec` (default slide background)
  - card `#fffdf8` (box fill)
  - orange `#e8833a` / orange tint `#fbe3cf` — "hot": the problem, the risk, the gate
  - blue `#3a6ea5` / blue tint `#dfeaf5` / mono text `#2c5a8a` — "good": the happy outcome
  - Never use orange text on paper (low contrast); orange is for borders and fills.
- Fonts: Space Grotesk (titles/labels), JetBrains Mono (verbs, paths, status codes, config values), system emoji font for emoji.
- Type scale: title 64px bold · box emoji 64px · box label 28px semibold · mono tag 24px · cover emoji 200px.

## Boxes

A box = emoji line + label line + optional mono tag line.

- Normal: card fill, 3px ink border, 20px radius.
- Hot: orange tint fill, 3px orange border. Use for: the bad outcome, the gate/decision, the thing that times out.
- Good: blue tint fill, 3px blue border. Use for: the happy end state.
- At most one hot and one good box per diagram, so they mean something.

Label rules:
- 1–4 words, ≤ 18 characters per line at 28px in a 340px box (≈17px per character). Two lines max.
- Carry branch words into labels: "Yes → DB refuses", "No → Held".
- Mono tags hold literal code only: `POST /renew`, `409`, `20s`, `DELETE /records`, `HoldLapseSeconds`.
- Status codes, HTTP verbs, config values and counts are the only "text-y" things allowed outside labels.

## Emoji vocabulary (reuse consistently within a deck)

people 👩‍💼🧑‍💼🙋 · start ▶️ · finish 🏁 · hold/lock 🔒 · release 🔓 · database 🗄️ · guard/index 🛡️ · key 🔑 · heartbeat 💓 · timer ⏱️ · repeat 🔁 · read 👀 · cut/remove ✂️ · list 📋 · printed 🖨️ · money 💵💸 · refused ⛔ · success ✅ · failure 💥 · logs 📝 · screen 🖥️ · hidden 🙈 · gone 👻 · new 🆕 · same-again ♻️ · question 🤔❓ · versus 🆚 · tests 🧪 · fake clock ⏩🕐 · browser 🌐 · config ⚙️ · cache 🧊 · queue 📬 · retry 🔂 · permission 🛂 · bug 🐛

One concept = one emoji for the whole deck. Two emojis per box max.

## Flowchart patterns

Pick the simplest pattern that tells the truth.

1. **Chain** — A → B → C → D in one row. Max 4 boxes of 340px with 64px arrows (4×340 + 3×64 + gaps ≈ 1650px). Longer? Wrap into two rows or merge steps.
2. **Two-lane** — two chains stacked, 64px apart. For "what A does / what B sees", "happy path / failure path", "before / after".
3. **Converge** — two boxes in column 1 (top and bottom) join into one box in column 2. For races, merges, two inputs.
4. **Split** — one box branches into two (top "Yes →", bottom "No →"), each continuing right. For decisions, success/failure, screen/logs.
5. **Hub** — a central state box with satellites above/below (two-way arrows: renew, read) and three exits to the right that merge into one end box. For lifecycles.

Grid geometry (for positioned diagrams, 1664×700 host): columns at x = 0, 448, 896, 1344 with 320px boxes (128px gutters); rows at y = 0, 260, 520 with 180px boxes, or y = 60 / 250 / 440 with 200px boxes for converge/split. Elbow lines turn in the middle of the gutter (x = 384, 832, 1280).

## Slide recipes

- **Cover / closing:** dark ink background, 3 giant emojis, feature name 88px, branch or PR in mono orange.
- **Problem:** converge or chain ending in a hot box ("Paid twice ❌", "Data lost ❌").
- **Numbers:** three cards (emoji 72px, number 96px bold, label 28px) + a row of pill chips (emoji + 2 words) for test kinds.
- **Decision:** orange background, two paper cards "X 🆚 Y" (emoji, big mono value, label naming its source: "Code: …", "Ticket: …"), then a 3-box chain showing the risky scenario ending in a "…?" box.

## Fit checks (do by arithmetic)

- Vertical: title ≈ 70px + 40px gap + content ≤ 824px.
- Text width ≈ 0.6 × font-size per character; an emoji ≈ 1.15 × font-size wide.
- A row of boxes fits if Σ(box widths) + Σ(arrow widths) + gaps ≤ 1664.
- Too much? Split into two slides. Never shrink labels below 24px.

## Speaker notes

2–5 sentences per slide, plain language, with the precise technical names (class names, config keys, index names) that the slide leaves out. Include the "why" and any gotcha. This is what makes the emoji slides safe to present.
