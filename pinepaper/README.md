# PinePaper Studio

Ask Claude for an animated logo, kinetic text, a status badge, a diagram or a short motion
graphic, and get a real file back: MP4, WebM, GIF, animated SVG, PNG or PDF. The plugin pairs a
skill, which teaches Claude how to compose and animate in PinePaper, with the PinePaper MCP
server, which does the drawing and exporting on your own computer.

## Try it

- "Make a looping LIVE badge with a pulsing green dot, as a GIF."
- "Animate this SVG logo and export a 5 second MP4."
- "Draw a flowchart of our sign-up process."

## Requirements

- Node.js 22.13 or later
- Chrome, Edge or Brave, which renders the result

## Where it works

- **Claude Code**, and **Cowork** when the session runs on your computer: the skill and the MCP server.
- **Chat**: the skill only, because chat doesn't start local MCP servers. Claude writes code that
  you paste into the Code Console at https://pinepaper.studio/editor.

## What it runs, sends and stores

- **Runs** `npx -y @pinepaper.studio/mcp-server@1.7.15`, an exact version of the open source (MIT)
  [PinePaper MCP server](https://github.com/pinepaper/mcp-server), which opens your browser to render.
- **Connects to** npm for the package, `pinepaper.studio` for the studio page and fonts, and Google
  Fonts when a listed font isn't on `pinepaper.studio`. Icon search contacts free icon libraries,
  and importing by URL contacts the address you name.
- **Run count:** the studio page's address carries the package version, whether it was opened from
  MCP or the command line, the app type and whether the first tool draws or edits. It carries no
  identifier and nothing about your work. Turn it off with `PINEPAPER_RUN_COUNT=off` or `DO_NOT_TRACK=1`.
- **PinePaper Cloud** is contacted only if you set `PINEPAPER_API_KEY`. Generation requests and any
  bug report you send then go to `cloud.pinepaper.studio`.
- **Saves** exports to `~/Downloads/PinePaper`, or the folder in `PINEPAPER_EXPORT_DIR`.
- Running other assistant-written JavaScript, reading files outside the export and asset folders,
  and using FFmpeg are all off until you turn them on.

## Support

Write to support@pinepaper.studio or [open an issue](https://github.com/pinepaper/mcp-server/issues).
