<p align="center"><img src="assets/icon.png" width="128" height="128" alt="Bellyflop"></p>

<h1 align="center">Bellyflop</h1>

<p align="center"><b>Computer use for any model, without paying for screenshots.</b><br>Skydive's clumsy cousin: it lands every time, just not gracefully.</p>

<p align="center">A tool of <a href="https://github.com/fatihacan1/dispatch-app">Dispatch</a> · Windows · Rust · MCP</p>

![An agent fills in an order form with Bellyflop, reading a short text list instead of screenshots](assets/demo.gif)

Bellyflop is a small MCP server (one 540 KB exe) that lets an agent use a Windows computer: open apps, click, type, read windows. Most computer-use agents send the model a screenshot at every step, and a 30-step job burns hundreds of thousands of tokens. Bellyflop reads the window in front through Windows UI Automation and gives the model a short numbered list instead:

```
Window "Calculator" (ApplicationFrameHost.exe) 336x541
 [165] button "One"
 [159] button "Multiply by"
 [139] text "Display is 12"
```

The model says `click 159`. Bellyflop clicks the exact element (no guessing pixels) and answers with only what changed (`~ [139] text "Display is 408"`). A whole task costs a few thousand tokens of text and no images, so models that cannot see images can use it too.

**Measured** (Claude Haiku, real desktop): writing a poem in Notepad, saving it and closing the tab took 11 tool calls for $0.008. Reading a window takes 20 to 40 ms.

## How it works

1. **Text first.** `look` lists the visible, usable elements of the window in front. Numbers stay the same between calls.
2. **Only what changed.** Every action answers with `+` new, `-` gone, `~` changed, or `(no visible change)`.
3. **Pictures only when needed.** `see` is for what the list cannot show (a game, a video, an icon without a name). In Dispatch, a cheap image model of your choice looks at the picture and the agent gets only its short text answer, with x,y to click.
4. **Cheap hands.** In Dispatch you can hand the steps to a helper agent on a cheaper model: an expensive agent sends the whole job once with `task` and reads a one-line report.

## Tools

| Tool | What it does |
|---|---|
| `look` | The window in front as a numbered list |
| `click` | Click an element by number (or x/y in the last screenshot) |
| `type` | Type text, optionally into a field; checks every character arrived |
| `key` | Keys and shortcuts: `ctrl+s`, `alt+f4`, `win+r`, `down` |
| `scroll`, `drag` | Scroll in an element, drag one onto another |
| `windows`, `focus` | List open windows, bring one forward |
| `open` | Programs, files, folders, URLs, `ms-settings:` pages; unknown names are searched in Start |
| `read` | Full text of a document or container |
| `see` | When the list is not enough: a question about the screen. With an image model chosen in Dispatch, that model looks and the agent gets only its text answer (with x,y to click); otherwise the agent gets the picture |
| `wait` | Wait, then report what changed |
| `task` | Hand a whole job to the helper agent (when chosen in Dispatch) and get its one-line report |

## Settings (in Dispatch)

Dispatch's Bellyflop page (left rail) writes `~/.dispatch/bellyflop.json`; Bellyflop rereads it before every step, so changes reach agents mid-task: image model (Claude or Codex on your own sign-in, or any custom AI provider that reads images; on Evren `qwen3.8-flash-next`), who sees pictures, whose pointer moves, pointer speed and typing pace. The image model's key stays in Dispatch: Bellyflop sends the picture to a 127.0.0.1 bridge in Dispatch (address in `~/.dispatch/bellyflop-bridge.json`), which asks the model.

**Who does the steps.** Each step is a model call, so a long job on an expensive model adds up. With "A helper agent" chosen on the Bellyflop page, the calling agent gets only `task`: Dispatch runs the helper on the provider and model you pick (Claude Haiku by default; Codex and custom providers work too) with its own Bellyflop (`BELLYFLOP_INNER=1`) and the pilot instructions, and returns its report. The other tools then answer that `task` is the way; with "The agent itself" chosen, `task` is refused. The setting is read on every call, so it applies mid-task.

## Safety and feel

- Bellyflop has its own pointer, an orange arrow with a name tag, that glides on a curved, eased path; your pointer stays where you left it and the real one only visits the target for the instant of a click. A frame marks the element in use, a label says what happens, and a ring shows each click. A chip at the top names the current step.
- Move the mouse, press a key, or press Esc during an action and Bellyflop stops at once and tells the model `STOPPED`.
- Before each click it checks that the point really lands on the element, not on a window covering it.
- The model is told to ask before anything that cannot be undone or reaches other people.

## Install

**In Dispatch:** nothing to do. Dispatch for Windows ships `bellyflop.exe`; turn on Bellyflop for an agent in Agent templates, under Tools, or use the built-in `pilot` template.

**With any MCP client** (Claude Code, Codex, Cursor, ...):

```
cargo build --release
claude mcp add bellyflop -- C:\path\to\bellyflop.exe mcp
```

Without Dispatch, `see` returns the picture to the agent and `task` is not available.

`bellyflop look [seconds]` prints the window in front, for testing. `BELLYFLOP_SNAP_DIR=<dir>` with `BELLYFLOP_SHOW_IN_CAPTURE=1` saves a picture at every click, overlay included, for demos.

## License

[PolyForm Noncommercial 1.0.0](LICENSE): free for personal and noncommercial use.
