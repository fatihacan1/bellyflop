<p align="center"><img src="assets/icon.png" width="128" height="128" alt="Bellyflop"></p>

<h1 align="center">Bellyflop</h1>

<p align="center"><b>Computer use for any model, without paying for screenshots.<br>Fast, because it reads the screen with Windows, OCR and a model we trained ourselves.</b><br>Skydive's clumsy cousin: it lands every time, just not gracefully.</p>

<p align="center">A tool of <a href="https://github.com/fatihacan1/dispatch-app">Dispatch</a> · Windows · Rust · MCP</p>

[![Two spoken wishes: Bellyflop fills in an order form, then adds a monkey in Blender, where goggles finds the buttons](assets/demo.gif)](https://cdn.jsdelivr.net/gh/fatihacan1/bellyflop@899c42ca2261/assets/demo.mp4)

<p align="center"><b><a href="https://cdn.jsdelivr.net/gh/fatihacan1/bellyflop@899c42ca2261/assets/demo.mp4">Watch it with sound</a></b><br><sub>Say it, and it does it. The boxes in Blender are what goggles found. The clicking parts play at about twice the speed; the times on the left are the measured ones.</sub></p>

Bellyflop is a small MCP server (one 1 MB exe) that lets an agent use a Windows computer: open apps, click, type, read windows. Most computer-use agents send the model a screenshot at every step, and a 30-step job burns hundreds of thousands of tokens. Bellyflop reads the window in front through Windows UI Automation and gives the model a short numbered list instead:

```
Window "Calculator" (ApplicationFrameHost.exe) 336x541
 [165] button "One"
 [159] button "Multiply by"
 [139] text "Display is 12"
```

The model says `click 159`. Bellyflop clicks the exact element (no guessing pixels) and answers with only what changed (`~ [139] text "Display is 408"`). A whole task costs a few thousand tokens of text and no images, so models that cannot see images can use it too.

**Measured** (Claude Haiku, real desktop): writing a poem in Notepad, saving it and closing the tab took 11 tool calls for $0.008. Reading a window takes 20 to 40 ms.

## Why it is fast

Other computer-use agents send a picture of the screen to a large model at every step, then wait and pay for it. Bellyflop does the seeing on your computer. The model only gets a short list of text.

| What reads the screen | When | Time |
|---|---|---|
| **Windows UI Automation** | Normal apps and web pages | 20 to 40 ms |
| **OCR built into Windows** | Apps that draw their own interface: the names on the controls | about 0.1 s |
| **[goggles](https://github.com/fatihacan1/goggles), our own model** | The same apps: where the buttons, icons, fields and toggles are | about 0.2 s for a whole new screen, about 0.02 s when nothing changed |

Measured on an RTX 3070 Ti, windows of 1256x920 to 1936x1048. Without a graphics card goggles takes one to two seconds.

**Apps nobody else can list.** Blender, game engines, image editors and games draw their own buttons, so Windows knows nothing about them: in Blender it lists six things, all of them the window's frame. That is where agents fall back to paid screenshots. We trained goggles for exactly this. It finds the controls in the picture, OCR reads the words on them, and the agent clicks them by number like in any other app.

- **Trained by us.** RF-DETR Nano, fine-tuned on web pages, generated desktop screens and public desktop screenshots. On ScreenSpot-Pro (professional apps it never saw) it finds 79 to 85% of the targets, depending on how sure it must be. The [model](https://huggingface.co/fatihacan1/goggles) and the [training code](https://github.com/fatihacan1/goggles) are public, for noncommercial use.
- **Free and private.** It runs on your graphics card (any with DirectX 12) or processor. No picture leaves the computer.
- **Only the changed part is read again.** The screen is split into tiles, and a tile that looks the same keeps its answer.
- **You can just say it.** Live mode in Dispatch keeps a small strip at the top of the screen: it listens, shows your words, thinks, and names each step while it works. Say more while it runs, or say stop.
- **Several steps in one call.** `do` runs steps the agent already knows, without a model call in between.

Things goggles gets wrong: it can miss a control or name one badly, and it does not understand a 3D view or a drawing. For those there is `see`.

## How it works

1. **Text first.** `look` lists the visible, usable elements of the window in front, whether Windows, OCR or goggles found them. Numbers stay the same between calls.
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
| `do` | Several steps in one call, one answer at the end |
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

**goggles** is off until you turn it on. In Dispatch: Bellyflop page, Download (140 MB). Without Dispatch: put [`goggles-r6.onnx`](https://huggingface.co/fatihacan1/goggles) with `onnxruntime.dll` and `DirectML.dll` in a folder, then set `BELLYFLOP_GOGGLES_DIR` to it and `BELLYFLOP_GOGGLES=auto`. `bellyflop goggles <file.png>` prints what it finds in a picture.

`bellyflop look [seconds]` prints the window in front, for testing. `BELLYFLOP_SNAP_DIR=<dir>` with `BELLYFLOP_SHOW_IN_CAPTURE=1` saves a picture at every click, overlay included, for demos.

## License

[PolyForm Noncommercial 1.0.0](LICENSE): free for personal and noncommercial use.
