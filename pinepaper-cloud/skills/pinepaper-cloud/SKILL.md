---
name: pinepaper-cloud
description: >-
  Create animations, motion graphics, short films, animated logos and titles, product promos,
  charts, diagrams and posters with PinePaper Cloud, exported as MP4, GIF, WebM, animated SVG, PNG
  or PDF. Use when the user wants something that moves, or a designed graphic they can download,
  and hasn't asked for another tool or format.
---

# PinePaper Cloud

PinePaper Cloud records each tool call on a cloud canvas, then renders the canvas to a file. Nothing
is drawn until you render, and code that a tool returns doesn't need to be run or pasted anywhere.

If the PinePaper tools aren't available, ask the user to connect PinePaper Cloud and sign in. New
accounts join a waitlist at https://cloud.pinepaper.studio/waitlist. If they don't have access, say
so and offer another way to make it.

## Workflow

Most building calls cost $0.001 each, and renders cost more. Before the first paid call in a
conversation, tell the user that PinePaper Cloud uses their credits. `pinepaper_help`,
`pinepaper_estimate` and `pinepaper_render_status` are free.

1. **Start clean.** `pinepaper_agent_start_job` with a `canvasPreset` clears and sizes the canvas.
2. **Set the brand, if there is one.** Call `pinepaper_brand_kit` with `action: "set"` before
   making anything, because later items inherit it.
3. **Build with the highest-level tool that fits**, from the table below. Use basic shapes only to
   join things up.
4. **Render a draft.** `pinepaper_render` with `exportProfile: { format, resolution,
   durationSeconds, fps, quality: "draft" }` and `source: { model, prompt }`, which every render
   needs. Drafts are free for the first 20 a day. Without `exportProfile` you get a PNG still.
5. **Wait, then look.** Call `pinepaper_render_status` until it is done. For video, open the contact
   sheet and check that it moves, text is readable and nothing is cut off. Fix problems and draft again.
6. **Quote, then render the final.** `pinepaper_estimate` is free and gives the exact price. Tell the
   user the price and get their go-ahead before a render that spends credits, unless they already
   gave it. Then render without `quality` and give them the file's link.

## Choosing a tool

| The user wants | Use |
|---|---|
| A story with characters who act, or a film over about 30 seconds | `pinepaper_film`, then `pinepaper_film_status`, then `pinepaper_render` with its `turnId` |
| A story in several parts, from prose | `pinepaper_story` |
| A landscape or scene in an art style | `pinepaper_styled_scene` |
| A character with expressions, poses or walks | `pinepaper_character`, `pinepaper_rigging` |
| An app or product promo with interface parts | `pinepaper_ui_kit` |
| A crafted title or caption | `pinepaper_text_style`, `pinepaper_text_effect` |
| A poster, layout or collage | `pinepaper_compose` |
| A painted, stitched or cut-paper look | `pinepaper_design_medium` |
| An animated logo from an SVG | `pinepaper_import_svg`, then `pinepaper_keyframe_animate` |
| A chart | `pinepaper_create_chart` |
| A flowchart or diagram | `pinepaper_create_diagram_shape`, `pinepaper_connect`, `pinepaper_auto_layout` |
| Music or sound | `pinepaper_sound` |
| A camera move | `pinepaper_camera_director` |

For anything else, call `pinepaper_help` with the topic `choosing-a-tool`. It is free and current.

## Rules

- Render characters as MP4, WebM or GIF. Stills of characters are refused.
- Use MP4 when the user says "video", GIF for a quick loop, SVG for the web and PDF for print.
- An identical render is cached and free, so don't change a scene just to retry it.
- If a tool or render fails, report the actual error. If PinePaper can't do what was asked, say
  what is missing and let the user choose an alternative.
