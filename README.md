# 4IM3-SCRIPT 2.3.0

4IM3-SCRIPT is a small language hosted by a single OBS Lua script. A program can control OBS scene sources, draw into an engine-owned pixel renderer or GPU 3D renderer, read input, run animations, and schedule work. You write **4IM3-SCRIPT commands**, not Lua, for ordinary programs. The engine file is [`4IM3-SCRIPT-2.3.0.lua`](4IM3-SCRIPT-2.3.0.lua).

This single-file reference explains the language syntax, commands, values, units, and runtime behavior. Start with the tutorial, then use the [command reference](#command-reference) and [units](#units-and-coordinate-systems) while writing programs.

## Contents

- [Install and run](#install-and-run)
- [First program](#first-program)
- [Engine super commands](#engine-super-commands)
- [Language syntax](#language-syntax)
  - [Assigning command results](#assigning-command-results)
- [Values, expressions, and tables](#values-expressions-and-tables)
- [Control flow and functions](#control-flow-and-functions)
  - [Conditions and loops](#inline-conditions-and-loops)
  - [Functions](#functions)
- [Units and coordinate systems](#units-and-coordinate-systems)
- [Drawing and animation](#drawing-and-animation)
- [UI controls](#ui-controls)
  - [Renderer fields](#renderer-creation-fields)
  - [Canvas fields and drawing](#pixel-canvas)
  - [Packed data and sprites](#packed-data-and-sprites)
  - [Sprite animations](#sprite-animations)
  - [3D objects, imports, and animation](#real-3d-renderer)
  - [View blocks and object properties](#view-blocks-and-object-properties)
  - [Camera-view textures and clipping planes](#camera-view-textures-and-clipping-planes)
  - [Shaders](#shader-renderer)
- [Input and timing](#input-and-timing)
- [Runtime diagnostics](#runtime-diagnostics)
- [Event handlers](#event-handlers)
- [3D physics](#3d-physics)
- [Sources and OBS](#sources-and-obs)
- [Tasks and workers](#tasks-and-workers)
- [Connection messaging](#connection-messaging)
- [TCP networking](#tcp-networking)
- [Command reference](#command-reference)
- [Advanced syntax and compatibility](#advanced-syntax-and-compatibility)
- [Less obvious behavior](#less-obvious-behavior)
- [Troubleshooting](#troubleshooting)

## Install and run

1. In OBS, open **Tools → Scripts**, add `4IM3-SCRIPT-2.3.0.lua`, and leave it loaded. OBS must have Lua scripting available. The engine registers three source types: **4IM3 Pixel Renderer**, **4IM3 Shader Renderer**, and **4IM3 3D Renderer**.
2. Choose **OUTPUT: FILE** and select a UTF-8 `.txt` or `.4im3` program, or choose **OUTPUT: TEXT** and paste commands. **OUTPUT: INPUT** is a one-line input. Press **Execute** to compile and start the program. Loading the engine by itself does not execute the program field.
3. Look at the active OBS scene for graphics. Use **Help → Log Files → View Current Log** for `!log`, validation errors, and stack traces.
4. Set **Script work budget per tick (ms)** between 1 and 20 if needed; the default is 6. This is a cap on script work per OBS tick, **not** a game FPS setting. A program that needs a new picture each frame should use `!wait | frame |+|`.

Pressing **Execute** again resets program variables, tasks, functions, sprite definitions, and canvas buffers. `!save` values stored in OBS settings can be loaded on a later run. Relative resource paths follow the selected output mode:

| Output mode | Base folder for relative paths |
| --- | --- |
| **FILE** | The folder containing the selected entry program, such as `main.txt`. |
| **TEXT / INPUT** | The folder containing the engine Lua file. |

This applies to model import, texture, model save/load/export, shader, module,
and top-level include paths. Absolute paths are unchanged. Nested includes are
relative to the included file that contains them; referenced model buffers and
textures remain relative to the model file. The base folder is captured when
you press Execute and stays fixed until the next Execute. For example,
`path:"models/object.glb"` in File mode refers to a `models` folder beside the
selected entry program.

### Check Script

In the OBS script settings, choose a file or enter a script, then press **Check
Script**. Read the result in the OBS log. The checker compiles the script and
its includes without executing commands or stopping the current program.
It reports the file and line for compiler errors, checks canvas and renderer
arguments, literal wait units, explicit label targets, and calls to declared functions.
The engine validates values that depend on live state when the command runs.
`!!engine | run` checks its destination before handing off.

A successful check reports elapsed time in milliseconds for setup, compilation,
and validation. It also shows the file with the most time spent compiling
statements and the slowest statement with its file and line. File loading and
include expansion are part of the overall check. These measurements describe
checking the script. Runtime command timings appear in the diagnostics below.

With `!!engine | diagnostics | on |+|`, an engine tick that exceeds twice
its work budget and lasts over 12 ms can log the slowest measured command
with its file, line, and duration. The warning is limited to once every
five seconds.

### Switching OBS scenes

Without a header, leaving the scene where Execute started the program
**stops execution**, including cooperative tasks and handlers. Returning does
not restart it; press Execute.

Add a super command near the start of the entry program to choose another behavior:

```text
!!engine | on_scene_change | pause |+|
```

This pauses command execution, cooperative tasks, input/UI callbacks, collisions,
and automatic model animations when you leave the scene where Execute started
the program. Returning to that scene resumes the same program state. Scene UUIDs
identify it, so a rename does not count as switching to a different scene.

```text
!!engine | on_scene_change | reset |+|
```

`on_scene_change | clear/refresh` are equivalent reset options. The original
`change | pause/clear/refresh` syntax also remains supported.

This stops the program on leaving its scene: it cancels tasks and workers,
closes connections, releases sound/UI/pixel buffers, clears 3D objects and
animations, and clears program variables/functions. Returning does **not**
restart it; press Execute to start again. Pre-existing OBS sources remain in
place.

The selected rule lasts until Execute/restart; the last executed rule wins.
`on_scene_change | continue` deliberately keeps execution running across scenes.
The programmer must manage which sources exist in each scene; missing renderers
are not automatically created. `on_scene_change | stop` selects the default
stop behavior explicitly.

With the `pause` rule:

Frame deltas, numeric waits, timed script effects, emitters, and lifetime tasks
exclude the paused interval. Input history and UI pointer capture reset on
return; keys already held must be released before they can trigger again.
Owned sounds that were playing pause and resume as well. Rendering retains
the last published frame while script execution is paused.

Native calculations and external processes already launched can finish while
paused; their script-side results are handled after returning. Connection
transport maintenance continues, but game message handlers are paused. Remote
players and real network/process timeouts keep using real time; switching
scenes does not pause another computer or an external media source.

### Engine super commands

`!!engine` controls the current program. These are engine rules and actions,
not event handlers with a `{ ... }` body. They do not affect other OBS scripts
or grant operating-system permissions. Use literal control words; preload paths
can be quoted strings or string variables. Unknown
super commands/arguments raise errors; they never fall through to functions,
widgets or source methods. Native workers cannot execute super commands.
`!engine` is not an alias for `!!engine`.

```text
!!engine | on_scene_change | pause |+|
!!engine | on_focus_loss | pause |+|
!!engine | on_error | reset |+|
!!engine | budget | 6ms |+|
!!engine | diagnostics | on |+|
```

| Command | Behavior |
| --- | --- |
| `!!engine \| on_scene_change \| pause/reset/continue/stop` | Choose scene-change behavior. Default: `stop`. See [switching scenes](#switching-obs-scenes). |
| `!!engine \| on_focus_loss \| pause` | Pause when the supported OBS window or Preview Projector loses focus; resume when focus returns. `continue` disables this rule. Normal input focus rules still apply. |
| `!!engine \| on_error \| reset` | Report a fatal script error, retain its console stack trace, then reset the program. `stop` stops the whole program while retaining variables. Neither retries the failed command nor restarts automatically. |
| `!!engine \| budget \| 6ms` | Set the work budget for subsequent ticks within the existing 1–20 ms range. Bare numbers mean milliseconds; `0.006s` also means 6 ms. Expressions and variables are not accepted. |
| `!!engine \| diagnostics \| on` | Collect detailed command timings. `off` stops measuring but retains the records. Execute/restart clears them. |
| `!!engine \| preload \| models \| "model.glb"` | Prepare explicitly listed models in memory for later imports. See [model preloading](#model-preloading). |
| `!!engine \| run \| file:"games/main.txt"` | Load another program and start it in the current scene with fresh variables, tasks, workers, and handlers. |
| `!!engine \| restart` | Reset, reload and execute the current program. File mode rereads the executed entry file and includes. Text/Input mode reuses the text originally executed, even if the UI field changed. |
| `!!engine \| stop` | Stop the whole program, including tasks, handlers and automatic model animation scheduling. Wait for Execute; scene/focus changes do not resume it. |
| `!!engine \| quit` | Close the standalone game window after cleanup. In OBS, reset the current program and release its resources. Press Execute to run it again. |

`change`, `focus`, and `error` remain aliases for `on_scene_change`,
`on_focus_loss`, and `on_error`. Scene `clear/refresh` mean reset-and-wait;
`error | clear` means `on_error | reset`. They never clear the OBS console.
Scene refresh does not reload the engine Lua file or restart automatically.

Execute/restart resets these rules and restores the budget from the engine UI;
headers can apply them again. Without a focus rule, execution continues after
losing focus. Without an error rule, a fatal error stops the whole program,
including callers, tasks, handlers, sounds, model playback and GPU emitters. OBS reports
the error and stack trace in its log; it does not replace the scene with an
error screen. Studio and Player abort the playtest and show a black error
screen with the diagnostic. They do not resume on keyboard/mouse input.
Normal failure records such as `{ok:0,error:...}` and worker `error` states are
data, not fatal script errors.

Scene and focus pauses compose: all enabled pause conditions must clear before
execution resumes. They preserve waits, task lifetimes, frame timing and input
release behavior as described above. On Linux, focus detection requires X11.
On macOS, enable the input permissions described in [macOS input](#macos-input).
Unavailable focus detection reports an error.

Reset, restart, and stop prevent subsequent commands from executing. Saved
values remain in OBS settings, and pre-existing scene sources remain in place.
Restart uses the original program location and scene dimensions. Press Execute
after changing scene resolution to use the new dimensions.

#### Run another program

```text
!!engine | run | file:"games/main.txt" |+|
```

The path is relative to the running entry file, or the engine folder in Text
and Input modes. You can pass a string variable to `file:`. The engine reads
and compiles the destination and its includes before switching. If preparation
fails, it logs the error and the current program continues. Commands that
depend on live state are checked when the destination runs.

On success, the current program ends after the command and releases its
resources. The destination begins on the next tick in the same scene.
Its entry file becomes the base for relative paths and subsequent restarts.

Attach handlers to a handoff by adding their names and blocks.

```text
!!engine | run | file:"game/main.txt"
    | failed | { !log | event.error |+| }
    | ready | { !log | "Game is ready" |+| }
    | changed | level == 2 | {
        !!engine | run | file:"levels/level2.txt" |+|
    }
    | finished | { !log | event.result.score |+| }
|+|
```

| Handler | When it runs | Event fields |
| --- | --- | --- |
| `failed` | Preparation fails. The handler runs in the caller's scope and the caller continues. | `event.file`, `event.error` |
| `changed` | The destination's condition first evaluates to true or a nonzero number. The engine checks it each tick. | `event.file`, `event.condition`, `event.value` |
| `ready` | The destination executes `!!engine \| ready \|+\|`. | `event.file` |
| `finished` | The destination executes `!!engine \| finished \|+\|`, with optional `result:value`. | `event.file`, `event.result` if supplied |

Each handler runs once. A run can have several `changed` conditions and one of
each other handler. Destination handlers read variables from the new program.
Relative paths in their commands resolve beside the destination file. In the
example, `levels/level2.txt` is relative to `game/main.txt`.

In the destination, signal readiness after initialization and send a result
when the player completes the game.

```text
!!engine | ready |+|
!!engine | finished | result:{score:score} |+|
```

`finished` signals completion while the destination keeps running. Its handler
can call `!!engine | run | file:"../main.txt" |+|` to start the menu again.

#### Model preloading

Preloading is optional and starts when execution reaches the command. Put it
before gameplay to prepare known model files during startup. It creates no
scene objects and needs no renderer.

```text
!!engine | preload | models | "assets/fox.glb" | "assets/vehicle.obj" |+|
!var | chosen_model | "assets/fox.glb" |+|
-- Create a 3D renderer before importing.
!renderer | create | name:World,kind:3d,width:screen.width,height:screen.height |+|
!world3d | import | name:Player,path:chosen_model | -> | loaded |+|
!runtime | preload | -> | prepared |+|
```

Supported formats are OBJ, glTF and GLB. In File mode, relative paths use the
entry script's folder, just like ordinary model imports. A preload path may
also be a string variable; its current value is read when that command runs.
Listing possible files does not freeze the variable used by a later import.
Unlisted models load normally, and ordinary imports do not automatically add
models to the preload cache.

Preloaded imports have independent transforms, names, animation playback, and
editable geometry. Editing or animating one instance does not change another.
`get` and `snapshot` return independent copies that scripts can modify safely.
Import results include `preloaded:1` for a preloaded model or `preloaded:0` for
a normal file load, alongside `ok`, `error`, and `names`. Check `ok` before
using the imported objects.

```text
!!engine | preload | reload | "assets/fox.glb" |+|
!!engine | preload | release | "assets/vehicle.obj" |+|
!!engine | preload | clear |+|
```

Repeating `models` reuses an existing template; `model` is an alias for `models`.
`reload` rereads and replaces the listed templates. `release` drops selected
templates, while `clear` drops all of them and resets preload statistics.
Neither removes models already displayed. A multi-file preload/reload publishes
its templates only after every requested file parses successfully.

Templates are explicit snapshots. The engine does not check the files again on
each cache read. After changing a model or its parsed dependencies, use `reload`
or release and preload it again. Execute, restart, reset, whole-program stop and
engine unload also release the cache.

Preloading applies only to the explicitly listed assets. It prepares the
model's default pose; starting or seeking an animation selects its pose later.
Clearing or reloading preloaded assets leaves displayed instances valid.

Preloading uses startup time and memory to reduce repeated model-loading work.
It does not create visible objects or preload decoded external texture images.
Large files can delay execution, and importing a preloaded model still takes time.

`!runtime | preload | -> | prepared` returns detached metadata:

| Field | Meaning |
| --- | --- |
| `models` | Number of retained templates. |
| `parses` | Successfully committed file parses, including reloads. |
| `hits` | Cached instances served to imports; a subsequent import validation failure can still count an instance. |
| `prepare_ms`, `copy_ms` | Cumulative model preparation time and instance setup time, in milliseconds. |
| `root_bytes` | Total root-file bytes for retained templates, excluding dependent files and parsed memory overhead. |
| `assets` | Records sorted by path, containing `path`, `format`, `parts`, `vertices`, `triangles`, `root_bytes` and `prepare_ms`. |

#### Detailed command timings

```text
!!engine | diagnostics | on |+|
-- Execute the work to measure here.
!runtime | diagnostics | -> | report |+|
!!engine | diagnostics | off |+|
```

The detached result has `enabled` (0/1), `command_count`, `calls`, `total_ms`,
and `commands`, sorted by descending total time. Each command record contains
`command`, `line`, `calls`, `total_ms`, `mean_ms`, `max_ms`, `main_calls`,
`task_calls`, and `errors`. Groups use command text, line and main/task category;
repeated task instances accumulate without retaining their closures. Identical
text at the same relative line in different bodies may share a group. Snapshots
include completed invocations; the query itself appears in a later snapshot.

These measure elapsed CPU-side interpreter work, not GPU time or background
worker computation. A `wait` measures its checks, not the interval between
ticks. A worker call includes launch/transfer work; its own metrics describe
background computation. Detailed timing adds overhead and emits no per-command
console messages. Normal `!runtime | timings` works without enabling it.

## First program

Paste this into **OUTPUT: TEXT** and press **Execute**. It creates its own renderer source in the current scene, draws one frame, and writes a message to the OBS log:

```text
!renderer | create | name:HelloView | kind:pixel | width:640 | height:360 |+|
!canvas | create | name:HelloView,width:320,height:180 | -> | picture |+|
!picture | fill | red:8 | green:16 | blue:35 |+|
!picture | circle | x:160 | y:90 | radius:34 | red:255 | green:210 | blue:35 |+|
!picture | text | text:"HELLO" | x:142 | y:133 | scale:2 | red:255 | green:255 | blue:255 |+|
!picture | update |+|
!log | "HelloView is ready" |+|
```

`!renderer | create` adds or configures a direct scene source of the requested kind. `!canvas | create` makes a pixel buffer and stores its reference in `picture`. Draw with `!picture` and call `!picture | update` to publish the frame. The engine draws into a buffer 320 pixels wide and 180 pixels high, then enlarges it to the renderer's 640-by-360-pixel output. This doubles the image's width and height; it does not add drawing detail.

`!renderer | create` also accepts `locked:true` or `locked:false` to set the OBS scene item's lock. Omit it to keep the current lock state; locking helps when a script uses mouse drags over OBS's main preview.

To animate, run a frame loop. `tick` is the elapsed **seconds** since the previous `!wait | frame` resume:

```text
!renderer | create | name:MovingView | kind:pixel | width:640 | height:360 |+|
!canvas | create | name:MovingView,width:320,height:180 | -> | picture |+|
!var | number x | 0 |+|
!label | frame |+|
!picture | fill | red:0 | green:0 | blue:0 |+|
!picture | circle | x:x | y:90 | radius:10 | red:255 | green:220 | blue:0 |+|
!picture | update |+|
!wait | frame |+|
!x | = (x + 80 * tick) % 320 |+|
!jump | frame |+|
```

### Learn by changing the first program

- Change `width` and `height` on `!canvas | create` to change the drawing resolution.
- Change `x` and `y` to move a shape in **buffer pixels**.
- Change `red`, `green`, and `blue` from 0 to 255.
- Add another `!picture` drawing command before `update` to draw on top of the earlier shapes.
- Add `!input | key | A | -> | left |+|` inside the loop to read input. Focus OBS's main window when testing on Windows or Linux/X11.

## Language syntax

Lines beginning with `--` are comments. Studio may place
`-- @studio-object` comments before renderer declarations for the editor's
hierarchy. Runtime placement comes from the renderer declarations and
`!world3d | parent` commands.

 
The normal statement shape is:

```text
!command | argument | argument |+|
```

`!` begins a command, `|` separates its fields, and `|+|` ends it. A statement can span several lines; multiple statements may share a line. Spaces around separators are optional. Commands run in source order unless a branch, wait, or task changes the flow. Text after `--` is a comment outside quotes.

```text
-- A comment
!var | number score | 0 |+|  -- trailing comment
!log | score |+|
```

Quoted strings may use `'single'` or `"double"` quotes. Quotes protect separators and commas inside a string. Use quotes for literal text that might otherwise be mistaken for a variable or expression. The parser is purpose-built, so do not assume arbitrary Lua syntax or Lua libraries are accepted.

Value arguments read variables directly; parentheses are not needed simply to
read a variable. This includes resource names in renderer, canvas, 3D, sprite,
animation, UI, media and connection commands, OBS source selection, and input
key arguments. Numeric and table inputs retain their usual expression rules.

```text
!var | view_name | "GameView" |+|
!renderer | create | name:view_name,kind:pixel,width:640,height:360 |+|
!canvas | create | name:view_name,width:640,height:360 |+|
!use_sources | view_name |+|
!var | caption | "Continue" |+|
!var | button_name | "play_button" |+|
!ui | create |+|
!ui | button | play_button | text:caption |+|
!ui | hide | button_name |+|
```

Known variables take priority over legacy bare text in value fields. For
example, `name:view_name` reads the renderer name from `view_name`, while
`name:"view_name"` uses the literal text. Undeclared bare values remain literal
for compatibility with older scripts.

Widget declarations introduce identifiers: `!ui | button | play_button` defines
the widget `play_button`. Use `!play_button | text:caption` to change it directly.
Existing widget identifiers take priority in generic forms such as
`!ui | hide | play_button`, even if a counter variable also uses `play_button`.
No quotes are needed to address a widget. A generic selector without a matching
widget ID may read a string alias: `!ui | hide | button_name` targets
`play_button` when `button_name` contains `"play_button"`.
Values are read when a command runs, rather than cached at compilation. Event
selectors are read when the listener is registered; changing the selector
variable later does not move an existing listener to another widget/key.

Syntax is distinct from values: command/action words (`create`, `hide`, `set`),
attribute keys, function parameters, label declarations, widget/style declarations, variable declarations,
UI `bind`, and output destinations (`into:result`, `-> | result`) remain names
or control words. Reading the destination's existing value would prevent an
assignment from updating it. Worker and connection event selectors may also
refer to their resource records by ID.

**Named fields** are supported by `!renderer | create`, the drawing `!canvas` commands, `!array | unpack`, `!sprite`, and `!animation`. In a named call, field order can vary and comma groups can replace some pipes. Do not mix positional and named values in one call. For named `!canvas` calls, the action itself may appear anywhere among fields:

```text
!canvas | text | text:"READY" | x:10 | y:20 | scale:2 | red:255 | green:125 | blue:255 |+|
!canvas | x:10,y:20 | text | text:'READY' | r:255,g:125,b:255,scale:2 |+|
```

This flexibility is **not** a blanket rule for every command. For example, `!move`, `!path`, `!pin`, and source methods accept comma-separated `key:value` pairs within a particular dictionary argument; their other arguments still have fixed positions. The [graphics guide](#drawing-and-animation) lists every named drawing field and short alias.

### Assigning command results

Commands that produce data can write it to a variable using this optional
suffix:

```text
!command | arguments | -> | result |+|
```

`result` is a destination name or table path, not a quoted string. Its root
starts with a letter or underscore and contains letters, digits, and underscores.
Examples include `result`, `player.score`, and `results[index]`. Index expressions
are evaluated in the caller's scope when the result is assigned. The engine
creates a missing destination or updates its owning scope. Declared types are
checked; invalid indexes such as nil/NaN report errors.

Persistent native-job and independent-task names still require simple identifiers:
`!worker | (value*2) | -> | job |+|` names the job. To copy an existing job's status
into a table field, use `!worker | read | job | -> | results.job |+|`. The arrow and destination must be the last
two fields before `|+|`.

For commands with an existing output field, the arrow replaces that field:

```text
-- These two calls produce the same result table:
!world3d | list | into:parts |+|
!world3d | list | -> | parts |+|

-- These two calls produce the same numeric value:
!media_time | Music | playhead |+|
!media_time | Music | -> | playhead |+|

!connection | addresses | -> | interfaces |+|
!clipboard | paste | -> | clipboard_result |+|
!array | unpack | type:u8,encoding:hex,data:"0102" | -> | values |+|
!array.copy | values | -> | copied_values |+|
!array.pop | values | -> | last_value |+|
```

Use either the arrow or the original destination for one command. Combining
them, repeating the arrow, or adding an arrow to an unsupported command reports
a result-assignment error. Existing `into:`, `name:` and positional output
forms continue to work.

| Command or action | Result assigned by `->` |
| --- | --- |
| `!connection`, `!websocket`, `!network`: `name:...` | A reference to an existing connection. |
| `!sprite`, `!animation`: `create` or `name:...` | A reference to a drawing definition. |
| `!worker`: `name:...` | A reference to an existing job. |
| `!connection`, `!websocket`, `!network`: `addresses`, `invite`, `decode`, `send`, `receive`, `status` | The same value as `into:`: interface data, a private code string, decoded endpoint details, a send result, an event, or connection status. |
| `!clipboard`: `copy`, `paste` | `{ok,text,error}`, as with `into:`. |
| `!canvas`: `create`, `use` | A canvas reference. Call its variable as a command to draw into that buffer. |
| `!world3d`: `name:...` | A reference to an existing object in the selected world. Call the variable as a command to work with that object. |
| `!world3d`: `list`, `stats`, `get`, `bounds`, `snapshot`, `pick`, `camera`, `view`, `spotlight`, `background`, `mesh`, `instances` | The same table as `into:`. Camera, view, light and background commands can update supplied fields before returning their current values. Async meshes and instance batches return a live build-status record. |
| `!physics`: `step` | A new physics-state table; the input state remains unchanged. Accepts `into:` or `->`. |
| `!world3d`: `import`, `save`, `load`, `export` | An operation result with `ok` and `error`; import also includes `names` and `preloaded` (0/1). Check `ok` before using imported data. |
| `!world3d`: `animate` with `mode:list` or `mode:status` | A clip-name list or playback-status table. Other animation modes do not return a result. |
| `!input`: `snapshot`, `keys` | The usual input table. Put requested keys after the action and before the arrow; omit the original table destination. |
| `!input`: `key`, `mouse` | A table with numeric `down`, `pressed`, and `released` fields. The original separate output variables remain supported. |
| `!input`: `action`, `bindings` | An action-state record, or an array of its normalized key names. See [named input actions](#named-input-actions-and-rebinding). |
| `!input`: `pointer` | A table with `x`, `y`, `mouse_inside`, and `focused`. The last two fields are numeric 0 or 1. |
| `!input`: `recenter` | A table with `supported`, `warped` (numeric 0/1), and source coordinates `x`, `y`. |
| `!input`: `focus`, `text`, `wheel`, `status` | A numeric focus flag, typed UTF-8 text, wheel delta, or backend diagnostic record. |
| `!array` with `unpack`, or `!array.unpack` | A decoded table; omit `name:` when using the arrow. |
| `!array.copy` | A deep copy of the source table. Supply only the source before the arrow. |
| `!array.pop` | The removed last entry. An empty array leaves the destination unchanged. |
| `!media_time` | The current media playhead in milliseconds. |
| `!fetch` | The downloaded string, or decoded JSON when parsing succeeds, after the fetch completes. |
| `!load` | The saved value or supplied fallback. The name before the arrow still selects the saved key; only the assignment destination changes. No saved value and no fallback leaves the destination unchanged. |
| `!worker` expression, block, or computation label | The live job result table. Assignment does not wait for completion; check `state` before reading `value`. |
| `!worker`: `read` or `get_result` | A nonblocking snapshot of the named worker job. |
| `!function_name` or `!call` | The value passed to `!return`, using the existing function/label return behavior. |
| `!start_independent_task` or `!spawn` | The task name, using the existing task-handle syntax. This is not the task's computed result. |
| `!@function(...)` | The first returned value from an engine expression function. |
| Selected source getter, such as `!width` or `!pos` | Its returned property value. Select exactly one source and pass no setter arguments. |

Multiple input outputs fit into one table:

```text
!input | key | W | -> | key_state |+|
!if | key_state.pressed == 1 { !log | "W pressed" |+| } |+|
!input | pointer | -> | pointer |+|
!input | snapshot | W | A | S | D | MOUSE_LEFT | -> | keys |+|
```

Other result examples:

```text
!load | number best | 0 | -> | saved_best |+|
!worker | (2 + 3) | -> | calculation |+|
!worker | read | calculation | -> | calculation_status |+|
!@dist(0,0,3,4) | -> | distance |+|
!use_sources | Title |+|
!width | -> | current_width |+|
```

Workers continue publishing into their assigned result table after the start
command returns. A completed fetch assigns its result when its waiting command
finishes. Ordinary queries assign immediately. Zero and `false` are valid
results. `!then` / `!execute_command` forward the arrow to the invoked command.
Commands such as `!wait`, canvas drawing, and connection `close` do not return
data; their internal completion flags are not values for arrow assignment.

`!include | path |+|` inserts another text file at compile time. In File mode, relative paths start beside the selected main program; Text/Input mode starts beside the engine Lua file. Nested includes are relative to the file that contains them. Missing files and circular includes produce an error. The compiler accepts full-line `--` comments in included files.

```text
!include | definitions.txt |+|
!include | drawing/shapes.txt |+|
```

`-skip-` and `-end-` delimit skipped text at compile time. Functions and inline blocks provide explicit control over reusable code and conditional execution.

## Values, expressions, and tables

### Variables and scope

```text
!var | score | 0 |+|
!var | number speed | 80 |+|
!var | string title | "READY" |+|
!var | bool enabled | true |+|
!var | table player | {x:20, y:40} |+|
!var | player.x | player.x + speed * tick |+|
!var | local number temporary | 3 |+|
```

`!var` assigns a value. The optional type is `string`, `number`, `bool`, or `table`; an explicit type validates later writes. `local` creates a name in the current call/task scope. Without `local`, writing an existing name updates the scope that owns it; a new name is created in the active scope. Access fields with `player.x` and list elements with `list[1]`. `screen`, `pi`, and `huge` are initialized when a program starts; `screen.width` and `screen.height` are the OBS canvas dimensions. `tick` is supplied after `!wait | frame`.

Type declarations belong to the scope that owns the variable. A local variable
can have a different type from a same-named caller variable without changing
the caller's declaration. Execute/restart clears the previous program's types.
A rejected declaration does not install a type, and assigning an incompatible
function return value reports a type error.

For a numeric update, `!var | score | ++10 |+|`, `--2`, and `**3` mean add, subtract, and multiply the existing value. The same relative-value notation works in compatible source/movement fields. `--` at the start of a value can be mistaken for a comment if separated incorrectly; put the value after its `|` and prefer an ordinary expression when in doubt.

Use numeric literals, quoted strings, `true`/`false`, variables, and supported expressions in value positions. Examples include `x + speed * tick`, `(score + 1)`, `math.min(a,b)`, comparisons, `and`, and `or`. The engine validates expressions rather than evaluating arbitrary Lua source. A bare unquoted word can be treated as a variable or source name depending on the command; quote display text.

Concatenate strings and numbers with `..`: `"SCORE "..score.." POINTS"`.
Spaces around `..` are optional. An escaped quote inside a string remains part
of that literal; a quoted fragment followed by `..` is an expression.

Update an existing variable or table field with `=`, `+=`, `-=`, `*=`, or
`/=`. The operator and value can share a field or use separate fields.

```text
!var | number score | 0 |+|
!score | += 10 |+|
!score | = | 0 |+|
!var | player | {x:4} |+|
!player.x | *= 2 |+|
```

The shorthand updates the value visible in the current scope and applies
the usual `!var` type rules. Arithmetic assignments require numbers.
Declare variables and add new fields with `!var`. Built-in commands,
functions, widgets, references, and selected source methods keep priority.
Use `!var` to update a variable when its name also resolves to a command.

### Tables and arrays

```text
!var | table speeds | [0.11, 0.09, 0.07] |+|
!var | table player | {x:20, y:40, lives:3} |+|
!var | table pellets | [{x:2, y:4}, {x:3, y:4}] |+|
!log | speeds[1] |+|
!log | pellets[2].y |+|
```

`[...]` is a **1-based dense list**. `{key:value,...}` is a record. Entries can be nested or span lines. A literal allows up to 4,096 entries at each level and 16 nesting levels. A packed `!array | unpack` is better for very large static numeric data.

A complete lookup keeps the value's type, including a table, string, or `false`.
Arithmetic inside its brackets calculates the index; it does not turn the
returned record into a number:

```text
!var | next_index | 1 |+|
!var | chosen | pellets[next_index+1] |+|
!var | same_record | (pellets[next_index+1]) |+|
```

These assignments reference the same selected table in the current program;
use `!array.copy` for a deep copy. Existing intermediate-index variables still
work. Adding arithmetic or comparisons **outside** a lookup remains an ordinary
expression, for example `pellets[next_index+1].x + 10`.

To append a record, first declare it with `!var`, then pass its variable name to
`!array.push`. For an appended calculation, use parentheses, for example
`!array.push | positions | (x+1) |+|`.

| Command | Purpose |
| --- | --- |
| `!array.push \| list \| value \|+\|` | Append a value; creates the list if absent. |
| `!array.pop \| list \| destination \|+\|` | Remove the last value and optionally store it. |
| `!array.remove \| list \| value \|+\|` | Remove the last matching value. |
| `!array.clear \| list \|+\|` | Replace the list with an empty table. |
| `!array.copy \| destination \| source \|+\|` | Deep-copy a table. |
| `!array.shift \| list \| first \| last \|+\|` | Shift entries right by one into the inclusive destination range. |
| `!array \| unpack \| name:bytes \| type:u8 \| encoding:hex \| data:"00FF" \|+\|` | Decode packed numeric data into a 1-based table. |

`!array.unpack` is an alias for `!array | unpack`. Unpack supports `u8` or little-endian `u16`, `hex` or `base64`, and optional `count` validation. See [packed graphics](#packed-data-and-sprites).

### Persistence

```text
!load | number best | 0 |+|
!var | best | best + 10 |+|
!save | best |+|
```

`!save` stores one **string, number, or boolean** in OBS script settings; `!load` reads it or uses the fallback. Tables are not persisted. File-based programs have a storage namespace derived from their file path; text/input output uses a shared `global` namespace. Renaming or moving a file therefore changes which saved values it sees.

## Control flow and functions

### Inline conditions and loops

```text
!if | score > best {
    !var | best | score |+|
    !save | best |+|
} |+|
!else {
    !log | "No new record" |+|
} |+|

!for | item in pellets {
    !log | item.x |+|
} |+|
!for | i from 3 to 1 {
    !log | i |+|
} |+|
```

The optional `!else` must immediately follow its `!if`. `!if | condition | { ... } |+|` and `!else | { ... } |+|` also work. Numeric `0` and boolean `false` are false; nonzero numbers and `true` are true. Other strings are not general truthy values. `!for` accepts a list or an inclusive whole-number range, including descending ranges. Bounds and list are captured at loop start. Its iterator's previous value is restored at loop end. Commands inside inline blocks count toward the work budget and can span OBS ticks.

List loops visit indexes `1` through `#list`; use a dense list without missing
entries. Blocks can contain nested `!if` and `!for` commands. Invalid condition
expressions report an error. Put `!wait | frame |+|` inside a loop or block when
each iteration should advance one visible frame.

### Functions

```text
!fn | add_points | amount, bonus:0 | {
    !var | score | score + amount + bonus |+|
    !return | score |+|
} |+|

!var | number score | 0 |+|
!add_points | 10 | -> | latest_score |+|
!add_points | amount:5, bonus:2 | -> | latest_score |+|
```

The brace body is required and is registered without running it. Parameters are optional. Declare positional parameters in the definition; `name:default` supplies omitted values. Calls can also pass named fields, separated by `|` or grouped by commas. In the body, parameter names are local and `args` contains their named and positional values. `!return | value |+|` exits and optionally writes to `-> | destination`. Calls can nest up to 128 levels. Built-in command names cannot be redefined.

A function without a parameter list can receive named values. Reaching the
closing brace returns without a value. Functions can call other functions,
including functions defined later in the program.

**Global labels are forbidden inside functions.** A `!label | <name> |+|`
declaration anywhere in a function body reports a compile error, including
inside nested conditions, loops, task/worker blocks, nested function definitions,
and included code. The rule applies even if that branch or function never runs.
Quoted text and comments are not label declarations. Code compiled later from
a function context inherits the same restriction.

Ordinary labels such as `!label | retry |+|` remain local to their function's
compiled body. Use `!jump | retry |+|` within that body. Enter a function through
`!function_name`, which sets up its arguments, local scope, and return point;
`!jump` and `!call` cannot enter it by its function name.

### Labels and older control flow

```text
!label | frame |+|
!log | "one frame" |+|
!wait | frame |+|
!jump | frame |+|
```

`!label` marks a location; it **does not skip the following commands**. To keep a helper label from running on initial pass, jump around it, put it after a terminating flow, or use `!fn` instead. `!jump | label` branches; `!call | label | optional_name:value | -> | result` enters a label with a return point; `!return` returns. `!if | condition | label | ret |+|` conditionally calls a label, while the form without `ret` jumps. Labels and functions are separate: `!call` and `!jump` do not invoke `!fn` definitions. `!label | <name> |+|` declares a global label usable from compatible contexts.

Declare global labels outside function and event-handler bodies. A jump to a label runs the commands that follow it.

`!loop | count | label_or_{block} |+|` and `!foreach | table | item_name | label |+|` are older forms. For new frame loops, prefer `!for` where possible and place `!wait | frame` deliberately. A tight `!jump` loop with no yield eventually triggers the runaway-script guard.

## Units and coordinate systems

| Value | Unit / range | Used by |
| --- | --- | --- |
| `10`, `500ms`, `1.5s`, `2mi`, `1hr` | Unqualified durations are **milliseconds**; `mi` means minutes | `!wait`, `!move`, `!fade`, `!path`, `!transition`, `!despawn`, and other duration fields that call the time parser. |
| `tick` | Seconds since the preceding frame resume | Frame-rate-independent game movement. |
| `!media_time` result | Milliseconds on the OBS media playhead | Music cues and hit windows. |
| `!animation` `duration` and `time` | Seconds | Choosing sprite frames. `250ms` and `0.25s` both mean a quarter second. |
| Renderer `width`, `height` | Output source pixels, 1–8192 each | `!renderer \| create`. |
| Canvas `width`, `height`, `x`, `y`, `radius` | Buffer pixels; buffer dimensions 1–8192, up to 16 million total pixels | `!canvas`, `!sprite`, `!animation`. The origin is at the top left; x increases rightward, y downward. |
| OBS source `pos`, `size`, `width`, `height` | OBS scene canvas pixels | Source methods and movement commands. These can differ from buffer pixels. |
| 3D `x`, `y`, `z`, box `width`, `height`, `depth`, mesh vertices | World units; positive x is right, positive y is up, and **negative z is in front of the default camera** | `!world3d`. These are not OBS or canvas pixels. |
| 3D `yaw`, `pitch`, `roll`, camera `fov` | Degrees | `!world3d`; `fov` is vertical field of view. |
| `red`, `green`, `blue` (`r`, `g`, `b`) | Integer channel intensity, 0–255 | Canvas colors and source color effects. |
| `interpolation` (`alpha`) | 0–1 | `!canvas \| rectangles` old/current-position blending. |
| `scale` on renderer | Scene-item multiplier, above 0 through 32 | `!renderer \| create`. |
| `scale` on canvas text | Whole font-pixel multiplier, 1–8 | `!canvas \| text`. |
| `rot` | Degrees | OBS source rotation. |

Duration fields accept explicit `ms`, `s`, `mi`, and `hr` suffixes. Bare numbers keep the units listed above. Physics step durations and toast durations default to seconds. Connection timeouts and work budgets default to milliseconds. Use explicit units for readability. OBS's own FPS counter and a program's animation rate are different: the scene can still render at 60 FPS while a script updates its picture only a few times per second.

`!wait` accepts either a duration or the special word `frame`:

```text
!wait | 100 |+|     -- 100 milliseconds
!wait | 500ms |+|   -- 500 milliseconds
!wait | 2s |+|      -- 2 seconds
!wait | frame |+|   -- resume on the next OBS video tick
```

At 60 FPS, one frame is roughly 16.7 ms; at 30 FPS, roughly 33.3 ms. The exact interval can vary. `frame` also updates `tick` with the elapsed **seconds** since the previous frame resume, making `speed * tick` useful for smooth movement. A numeric wait is a duration and does not serve as that explicit frame boundary.

## Drawing and animation

### Renderer creation fields

| Command | Named attributes | Meaning |
| --- | --- | --- |
| `!renderer \| create` | `name`, `kind`, `width`, `height`, optional `scale`, `locked` | Create or configure a direct renderer source in the active OBS scene. `kind` is `pixel`, `shader`, or `3d`. Width and height are source pixels (whole numbers from 1 to 8192). `scale` is the OBS scene item size multiplier, above 0 and at most 32; it defaults to 1. |

`!renderer | create` checks the existing source's type if the name is already
used. It reports a collision instead of silently selecting another source.

`locked:true` or `locked:false` sets the scene item lock. If omitted, the
existing lock state is kept. Named fields accept expressions; use one style
per call rather than mixing positional and named arguments.

### Pixel canvas

```text
!renderer | create | name:View,kind:pixel,width:640,height:360 |+|
!canvas | create | name:View,width:320,height:180 | -> | ctx |+|
!ctx | clear |+|
!ctx | rectangle | x:20,y:20,width:70,height:12,red:20,green:80,blue:255 |+|
!ctx | circle | x:80,y:80,radius:10,red:255,green:220,blue:0 |+|
!ctx | text | text:"SCORE",x:8,y:8,scale:2,red:255,green:255,blue:255 |+|
!ctx | update |+|
```

Add `-> | ctx` to `!canvas | create` or `!canvas | use` to store a canvas
reference. Call the variable as a command to draw, snapshot, restore, or update
that canvas. A reference targets its original buffer regardless of which canvas
is selected. You can pass it to a function and call the parameter the same way.
If you recreate the canvas, acquire a new reference.

`!ctx | clear |+|` clears the drawing to transparent. Use `fill` with color
attributes for a solid background. The same actions are available through
`!canvas`, which uses the current canvas selection.

`!canvas | update` publishes the current drawing for the next OBS render.
The preview and projectors show the last published image until the next update.
Draw the complete frame before calling `update`. Use `!canvas | use | name:View |+|`
to select an existing buffer without clearing it. `snapshot` saves the selected
buffer's drawing and `restore` brings it back for reuse as a static background.
Canvas dimensions are 1–8192 pixels per side, with a 16-million-pixel total limit.
`present` is an alias for `update`.

Drawing inside a function that has not selected its own canvas inherits the
nearest caller's selection. This also applies to `!sprite | draw` and
`!animation | draw`, so a reusable drawing helper can serve several canvases.
An explicit `!canvas | use` in the helper overrides inheritance. Async calls use
their task's call stack when finding the caller's canvas. `create` and `use`
make the selected OBS source visible; hide it again when drawing background UI
that should remain hidden.

| Command | Named attributes | Meaning |
| --- | --- | --- |
| `!canvas \| create` | `name`, `width`, `height` | Create a blank pixel buffer for a direct pixel renderer. Dimensions must be whole numbers from 1 to 8192, with at most 16 million pixels total. This also selects the buffer used by the following drawing commands. |
| `!canvas \| use` | `name` | Use a previously created buffer without clearing it. |
| `!canvas \| clear` | None | Clear the selected buffer to transparent. With color arguments, `clear` is an alias for `fill`. |
| `!canvas \| fill` | `red`, `green`, `blue`, optional `opacity` | Fill the selected buffer with one color. `opacity:0` makes it transparent; the default is 255. |
| `!canvas \| rectangle` | `x`, `y`, `width`, `height`, `red`, `green`, `blue` | Draw a filled rectangle. `x,y` is its top-left corner. |
| `!canvas \| circle` | `x`, `y`, `radius`, `red`, `green`, `blue` | Draw a filled circle centered at `x,y`. Radius is in buffer pixels and must be 0 to 2048. |
| `!canvas \| text` | `text`, `x`, `y`, `red`, `green`, `blue`; optional `scale`, `font` | Draw text at its top-left position. `font:classic` (default) uses a 3 × 5 bitmap; `font:readable` uses a clearer 5 × 7 bitmap. `scale` magnifies each font pixel; it defaults to 1 and must be a whole number from 1 to 8. |
| `!canvas \| rectangles` | See below | Draw many filled rectangles from coordinate tables in one command. |
| `!canvas \| update` | None | Send the finished buffer to the OBS renderer on its next render. Call this after drawing a frame. Repeating it with no pixel changes does not upload a new frame. |
| `!canvas \| snapshot` / `restore` | None | Remember or restore the selected buffer pixels. |

In named renderer/canvas calls, `w`/`h` mean `width`/`height`, `r`/`g`/`b` mean full color names, `renderer`/`source` mean `name`, and renderer `type` means `kind`. Canvas text also accepts `message` or `content` for `text`. Unknown, repeated, missing, or mixed positional/named fields are errors. Positional calls keep the documented action-first order.

Both built-in canvas fonts contain uppercase `A`–`Z`, digits, spaces, and common punctuation for values and paths. For a menu, use `!canvas | text | font:readable | text:"SETTINGS" | x:10,y:20,scale:2,red:255,green:255,blue:255 |+|`. `font:classic` keeps existing scripts' text layout. For typography beyond these bitmap faces, use an OBS text source or a packed sprite. Circle radius is limited to 0–2048 buffer pixels.

#### Drawing many rectangles

```text
!canvas | rectangles |
    x_table:positions_x | y_table:positions_y | first:1 | last:count |
    origin_x:16 | origin_y:28 | stride_x:12 | stride_y:12 |
    inset_x:1 | inset_y:1 | width:10 | height:10 |
    red:162 | green:247 | blue:92 |+|
```

`x_table` and `y_table` are table variable names. `first` and `last` are
**1-based** inclusive cell indexes; a call may cover at most 4096 entries.
Each rectangle is drawn at:

```text
x = origin_x + x_table[index] * stride_x + inset_x
y = origin_y + y_table[index] * stride_y + inset_y
```

The origins, strides, insets, width, and height are in buffer pixels. To blend
between previous and current positions, add all three optional attributes:
`previous_x`, `previous_y`, and `interpolation`. The previous attributes name
the old coordinate tables. `interpolation` is **0 to 1**: 0 uses the previous
position, 1 uses the current position.

#### Drawing field aliases

| Short name | Full name | Commands |
| --- | --- | --- |
| `renderer` or `source` | `name` | Renderer create, canvas create/use |
| `type` | `kind` | Renderer create |
| `message` or `content` | `text` | Canvas text |
| `xs`, `ys` | `x_table`, `y_table` | Canvas rectangles |
| `old_x`, `old_y` | `previous_x`, `previous_y` | Canvas rectangles |
| `alpha` | `interpolation` | Canvas rectangles |

Named commands report missing, repeated, or unknown attributes and reject a
mix of named and positional values. Existing action names (`ensure`, `init`,
`select`, `clear`, `rect`, `rects`, and `present`) and positional values remain valid. `!canvas | update |+|`
replaces `!canvas | present |+|` in new examples; both perform the same update.


### Packed data and sprites

Packed data stays inside the 4IM3-SCRIPT file. It is decoded when the command
runs, then used like an ordinary table or reusable sprite. No image file,
module, or native library is needed.

```text
!array | unpack | name:points | type:u16 | encoding:base64 | count:2 | data:"AQACAA==" |+|
!sprite | create | name:dot | width:2 | height:1 | palette:"transparent,#FF0000" | pixels:"AAE=" |+|
!sprite | draw | name:dot | x:20 | y:30 |+|
!canvas | update |+|
```

`!array | unpack` accepts `type:u8` or `type:u16` and `encoding:base64` or
`encoding:hex`. `u16` values use little-endian byte order. `count` is optional;
when present, it checks the number of decoded values. The resulting table is
1-based and works with `!array.copy`, `!canvas | rectangles`, and normal table
access. `!array.unpack` is an alias that takes the same attributes without the
`unpack` action.

`!sprite | create` takes a name, width, height, a comma-separated palette, and
base64 pixel bytes. Each pixel byte indexes the palette starting at zero.
`transparent` leaves the current canvas pixel untouched; other entries are
`#RRGGBB` colors. The number of pixel bytes must equal width × height. A sprite
can have at most 256 palette entries and 65536 pixels.

`!sprite | draw` paints the stored sprite at the specified top-left `x,y` on
the **currently selected canvas**. Coordinates can be expressions. Switch
buffers with `!canvas | use | name:... |+|`; finish the frame with
`!canvas | update |+|`. Definitions are cleared when a script is executed
again. Both commands accept positional arguments or named attributes in any
order, including comma-grouped attributes. Generate packed strings from an
image or data source at build time rather than typing them manually.

### Sprite and animation references

Use `-> | variable` when creating a sprite or animation. For an existing
definition, supply its `name:` followed by `-> | variable`. The reference
draws into the currently selected canvas.

```text
!sprite | name:Dot | -> | dot |+|
!animation | name:Flash | -> | referenced |+|
!dot | draw | x:20,y:30 |+|
!referenced | draw | time:elapsed,x:50,y:30 |+|
```

`referenced` is the variable name chosen after `->`. Call the animation
through that variable by writing `!referenced`. If you store the reference
in `flash` instead, call it with `!flash`. The same syntax works when
`!animation | create` returns the reference directly.

After replacing a definition, acquire a new reference. To draw using a name
directly, use `!sprite | draw` or `!animation | draw`.

### Sprite animations

`!animation | create` defines a timed sequence. `!animation | draw` chooses
its frame from a time value and draws it into the selected canvas. Define an
animation once, then draw it as often as needed.

#### Sequence of existing sprites

```text
!sprite | create | name:red | width:2,height:1 |
    palette:"transparent,#FF0000,#0000FF" | pixels:"AQE=" |+|
!sprite | create | name:blue | width:2,height:1 |
    palette:"transparent,#FF0000,#0000FF" | pixels:"AgI=" |+|
!animation | create | name:flash | frames:[red,blue] | duration:1,loop:true |+|
```

Every name in `frames` must refer to an existing sprite. The list order is
the playback order.

#### Packed frames with one palette

The same two frames can be stored together:

```text
!animation | create | name:flash | width:2,height:1,count:2 |
    palette:"transparent,#FF0000,#0000FF" | pixels:"AQECAg==" |
    duration:1,loop:true |+|
```

Each decoded byte is a zero-based palette index. Frames are consecutive;
each frame contains `width * height` bytes in row order, left to right and top
to bottom. This example contains four bytes: `1,1,2,2`. Palette entry `0` is
transparent, `1` is red, and `2` is blue.

#### Draw and advance time

After either definition above:

```text
!renderer | create | name:View,kind:pixel,width:320,height:180 |+|
!canvas | create | name:View,width:160,height:90 |+|
!var | elapsed | 0 |+|
!label | frame |+|
!canvas | fill | red:0,green:0,blue:0 |+|
!animation | draw | name:flash | time:elapsed,x:20,y:30 |+|
!canvas | update |+|
!wait | frame |+|
!var | elapsed | elapsed + tick |+|
!jump | frame |+|
```

`duration` is the entire sequence length in seconds, not the duration of each
frame. `loop:true` repeats; `loop:false` is the default and holds the final
frame. `time` is supplied by the script: leave it unchanged to pause, set it
to `0` to restart, or assign another seconds value to seek. Draw coordinates
use canvas buffer pixels.

Named fields can appear in any order and can be grouped with commas or
separated by `|`. Definitions reset when the program is executed again.

#### Animation fields and limits

| Action | Required fields | Optional fields |
| --- | --- | --- |
| `!animation \| create` with sprites | `name`, `frames`, `duration` | `loop` |
| `!animation \| create` with packed frames | `name`, `width`, `height`, `count`, `palette`, `pixels`, `duration` | `loop` |
| `!animation \| draw` | `name`, `time`, `x`, `y` | None |

Packed frames contain `width * height * count` decoded bytes, with up to
256 frames, 256 palette entries, and 65,536 total pixel bytes. `duration` must
be greater than zero and at most 3,600 seconds. Negative time selects the first
frame. A transparent pixel leaves the existing canvas pixel untouched.
Referenced sprites remain available for individual `!sprite | draw` calls.
The packed definition is decoded once at creation, not on every draw.

### View blocks and object properties

`!view` creates or selects a 3D world. Inside its body, constructors and selected
properties use short commands. Existing `!world3d` commands remain supported.

```text
!view | create | name:World,width:960,height:540 | -> | world | {
    !background | "#142030" |+|
    !camera | { !y | 2 |+| !z | 4 |+| !pitch | -12 |+| } |+|

    !light | name:Sun,type:directional,pitch:-50 | {
        !color | "#FFE6BF" |+|
        !intensity | 0.8 |+|
        !cast_shadows | true |+|
    } |+|

    !box | name:Crate,x:1,z:-5 | -> | crate | {
        !position | { !y | 0.5 |+| } |+|
        !material | {
            !color | "#55C8E8" |+|
            !roughness | 0.6 |+|
        } |+|
    } |+|

    !#Crate | {
        !x | ++ |+|
        !y | += 0.5 |+|
        !yaw | += | 15 |+|
        !name | "SupplyCrate" |+|
    } |+|
} |+|

!crate | x:3,y:1 |+|
!crate | get | -> | crate_info |+|
!world | camera | z:6 |+|
```

`!view { ... } |+|` uses the currently selected world. To select a named world,
write `!view | name:"World" | { ... } |+|` or `!view | use | name:"World" |+|`.
Creation and explicit `use` select the default world. Commands inside a block
keep the world identified by that block, including inside inline `!if` and
`!for` bodies. Function bodies can declare their own view blocks.

| Command inside a view | Purpose and creation fields |
| --- | --- |
| `!box` | Box; `name` and optional transform/material fields. |
| `!mesh` | Custom mesh; `name`, `vertices`, `triangles`; optional UVs, textures, normal maps and material fields. |
| `!model` | OBJ, glTF or GLB import; `name`, `path`; optional transform/material fields. |
| `!sphere` | Generated mesh; optional `radius`, `segments` (default 24), `rings` (default 12). |
| `!cylinder` | Capped mesh; optional `radius`, `height`, `segments` (default 24). |
| `!plane` | Horizontal mesh; optional `width`, `depth`. |
| `!light` / `!spotlight` | Named light; `type:directional`, `point` or `spot`; position, angles, color, intensity, range and shadow options. New lights are enabled by default. |
| `!camera` | Configure the world's active camera: position, yaw/pitch/roll, FOV and near/far planes. |
| `!camera_view` | Named camera-view texture; `name`, camera fields and optional resolution/clipping fields. |
| `!particles` | GPU emitter; `name`, count, lifetime, size, spread, velocity, gravity, loop and transform/color fields. |
| `!instances` | Repeated mesh placements; `name`, `mesh`, `transforms`, optional `async`. |
| `!navmesh` | Navigation surface; `name`, `surfaces`, optional `slope`. |
| `!agent` | Navigation controller for an existing object; `name`, `mesh`, `goal`, optional speed/radius/avoidance fields. |
| `!background`, `!environment`, `!blur` | Configure world appearance. These do not create an object. |

Supply required creation fields in the constructor header. `!model` preserves
imported animation clips. For example:

```text
!view {
    !model | name:Actor,path:"models/actor.glb" | -> | actor | {
        !animation | {
            !clip | "Walk" |+|
            !mode | "play" |+|
            !loop | true |+|
            !speed | 1.2 |+|
        } |+|
    } |+|
} |+|
!actor | animate | mode:pause |+|
!actor | parts | -> | part_names |+|
```

`!#Crate` selects the literal resource name `Crate`. It never resolves a variable
with that name. For an ambiguous name shared by an object and a light, specify
`!#Crate | kind:object | { ... } |+|` or `kind:light`. Other selection kinds are
`model`, `camera_view`, `navmesh`, and `agent`.
Use `-> | variable` to retain a reference. Within a view, `!actor | { ... } |+|`
opens an existing view reference. Inside a model block,
`!part | name:"exact_imported_part_name" | { ... } |+|` selects a member; use
`parts` to obtain its exact name. Model transforms update their imported parts.

Selected properties accept `!x | 3`, `!x | = 3`, `!x | += 2`,
`!x | += | 2`, `!x | ++` and `!x | --`, each followed by `|+|`.
Values may be variables or expressions. `color` accepts quoted `#RRGGBB` or a
string variable. Boolean flags accept `true`/`false` or `1`/`0`.
`position`, `rotation`, `dimensions`, `material` and `animation` group related
`!property | value` entries. `scale` on a selected object sets its three dimension
multipliers together; `width`, `height`, and `depth` set them independently.
Import-header `scale` retains the importer's existing size behavior.

References support attributes, scalar properties and applicable actions such as
`get`, `pose`, `bounds`, `animate`, `parent`, `unparent`, `duplicate`, and `delete`.
For example, `!crate | duplicate | as:"Copy" | -> | copy |+|` returns an independent
object reference. `!sparks | stop |+|` and `!sparks | start |+|` control an emitter.
Changing emitter generation settings restarts that emitter. `!name` renames an
individual object while its view references remain valid; imported model groups
retain their part names. Deleting/recreating a resource or replacing its world
expires its old references rather than redirecting them to the replacement.

All existing world actions also have a compact spelling outside blocks:
`!view | box | name:Cube |+|`, `!view | model | name:Actor,path:"actor.glb" |+|`,
and `!view | get | name:Cube | -> | info |+|`. Their fields follow the `!world3d`
reference below; `model` means `import`, and `camera_view` means `world3d view`.
Asynchronous meshes/instances use this form without a constructor body. Select
them after their build status reports publication. Creation arrows in block
constructors return references; ordinary action arrows return their action's
data or build status.

Run [the view-blocks example](examples/view-blocks/main.txt) to try primitives,
lights, a camera-view texture, an imported animation, references and input.

### Real 3D renderer

GLB imports require a binary glTF 2.0 container; renaming script/JSON/download
text to `.glb` does not convert it into a model. Use `.gltf` for JSON glTF
documents. Invalid GLB signatures report a model-header error before parsing.

The `3d` renderer draws GPU triangles with a perspective camera and a depth buffer. Boxes and custom meshes can rotate in all three axes and correctly cover objects behind them. Create it with `!renderer | create | kind:3d`; no separate shader definition is needed.

```text
!renderer | create | name:World | kind:3d | width:960 | height:540 |+|
!world3d | camera | x:0,y:0,z:0 | fov:70 |+|
!world3d | box | name:Front | x:-0.3,y:0,z:-3 | red:255,green:90,blue:80 |+|
!world3d | box | name:Back | x:0.5,y:0,z:-5 | red:60,green:140,blue:255 |+|
!world3d | box | name:Front | yaw:45 |+|
```

`!renderer | create` also selects that world. A later `!world3d | box` or `!world3d | mesh` with the **same name updates that object**; fields you omit keep their previous values. `!world3d | set` updates an existing box, mesh, or all parts of an animated import without specifying its shape type. Draw changes appear on the next OBS render. Use `!world3d | update` when several transforms and the camera must change together. For a running animation, change `yaw`, `pitch`, `roll`, or position in a frame loop using `tick`.

If you delete the selected 3D renderer source in OBS while its program is running, the engine stops that program on the next tick and logs a short notice. Press **Execute** to create the source again.

| `!world3d` action | Named fields | Effect |
| --- | --- | --- |
| `use` | `name` | Select an existing 3D renderer when a program has more than one. `!world3d \| use \| World \|+\|` also works. |
| `camera` | Optional `x`, `y`, `z`, `yaw`, `pitch`, `roll`, `fov`, `near`, `far`, `into` | Move/turn/bank the camera and set its perspective. Defaults: position and angles 0, `fov:70`, `near:0.1`, `far:1000`. `near` must be less than `far`. `into:camera_info` copies the current camera fields. |
| `view` | Required `name`; optional camera fields, `width`, `height`, `enabled`, `offcenter`, `left`, `right`, `top`, `bottom`, `clip_enabled`, `clip_x`, `clip_y`, `clip_z`, `clip_d`, `delete`, `into` | Define or update a camera that renders the selected world into a live mesh texture. Supports an asymmetric frustum and one world-space clipping plane. See camera-view textures below. |
| `light`, `spotlight` | Optional `type`, `enabled`, `x`, `y`, `z`, `yaw`, `pitch`, `angle`, `range`, `intensity`, `ambient`, `red`, `green`, `blue`, `into` | Configure the renderer's light. Use `type:spot` for a cone, `type:point` for light from a point, and `type:directional` for parallel light across the scene. `angle` is the full cone width in degrees, `range` is world units, and `ambient` keeps unlit areas visible. `into:light_info` copies its fields. |
| `blur` | `amount` from `0` to `8` | Blur this renderer's final image by the given pixel radius. `amount:0` turns it off. The effect is built into the Lua engine and is useful behind menus or pause screens. |
| `background` | Optional `red`, `green`, `blue`, `into` | Set the clear color. Defaults: `8,12,26`. `into:background_info` copies its fields. |
| `box` | Required `name`; optional `x`, `y`, `z`, `width`, `height`, `depth`, `yaw`, `pitch`, `roll`, `red`, `green`, `blue`, `visible` | Create or update a solid box. Defaults: `x:0,y:0,z:-4`, size `1,1,1`, angles `0`, color `255,190,70`, visible. |
| `set` | Required `name`; optional transform, color, and `visible` fields | Update an existing box or mesh without replacing its shape or geometry. An animated import's name updates all its parts. `visible:0` hides it from drawing and picking; `visible:1` shows it. |
| `update` | Optional `objects`, `camera`; at least one required | Apply a table of object transform records and/or a camera record together. All fields and targets are validated before changes are applied. |
| `mesh` | Required `name`, `vertices`, `triangles` when creating or replacing geometry; optional `uvs`, `texture`, `image`, `mime`, `view`, `unlit`, `async`, `into`, and box transform/color fields | Create a custom triangle mesh, optionally textured. `view` binds a live camera-view texture. `async:true` prepares geometry across ticks and uploads it in packets. Default `async:false` retains the synchronous behavior. Async calls require both geometry fields. |
| `instances` | Required `name`, `mesh`, `transforms`; optional `async`, `into` | Create or replace one batched mesh from repeated placements of an existing mesh's local geometry. Defaults to `async:true`. See the batching example below. |
| `cancel` | `name` | Cancel an unfinished mesh/batch build or upload and keep the previous complete object. Does nothing if no build is pending. Mesh edit transactions use `edit` with `mode:cancel` instead. |
| `import` | `path`, `name`; optional `x`, `y`, `z`, `scale`, `yaw`, `pitch`, `roll`, `red`, `green`, `blue`, `into` | Import an OBJ, glTF 2.0 (`.gltf`), or binary glTF (`.glb`) model. Rotation and supplied color channels apply to each imported part. Omitted channels use the asset's colors. glTF animation clips are retained. Multiple material groups or mesh primitives become `name_1`, `name_2`, etc. `into:result` supplies `result.ok`, `result.error`, `result.names`, and `result.preloaded` (0/1; see [model preloading](#model-preloading)). Import validates all parts before changing the world. |
| `animate` | `name`; optional `mode`, `clip`, `time`, `loop`, `speed`, `blend`, `to`, `weight`, `phase`, `into` | Control clips of an imported glTF/GLB model. `mode:play` starts or restarts, `resume` continues after pause, `pause` holds the pose, `stop` restores the original pose, `seek` sets a time in seconds, and `mix` blends two sampled poses. `list \| into:clips` returns clip names; `status \| into:state` returns clip, time, playing, loop, speed, pose_time, and pending. |
| `list` | `into` | Put the selected world's object names into a 1-based table. |
| `stats` | `into` or `->` | Copy statistics from the last completed render: `backend`, `instance_draws`, `instanced_objects`, `native_available`, `view_count`, and `view_ms`. See native instancing and camera-view textures below. |
| `name:... \| -> \| variable` | Object name and destination | Get a reference to an existing object. |
| `get` | `name`, `into` | Copy an object's kind, transform, color, and (for meshes) `vertices` and `triangles` into a table. Mesh triangles are 1-based triples. |
| `bounds` | `name`, `into` | Project a visible object's vertices into renderer pixels, returning `found`, `x`, `y`, `width`, and `height` for selection outlines. Hidden or offscreen objects return `found:0`. |
| `snapshot`, `restore` | `into` for snapshot; `from` for restore | Copy a complete world into a table, then restore it. The current renderer dimensions are kept. |
| `duplicate`, `rename` | `name`, `as` | Copy an object under another name (offset 0.5 world units on x), or change its name while preserving scene order. |
| `vertex` | `name`, `index`, optional `x`, `y`, `z` or `delete:true` | Change one mesh vertex. `index:append` creates one; deletion requires removing faces that use it first. |
| `triangle` | `name`, `index`, `a`, `b`, `c` or `delete:true` | Change one mesh face. `a`, `b`, and `c` are 1-based vertex indices; `index:append` creates a face. |
| `edit` | `name`, `mode:begin/commit/cancel` | Stage several vertex and face changes, then validate and rebuild the mesh once on `commit`. `cancel` discards staged changes. |
| `pick` | `x`, `y`, `into` | Cast a ray through a renderer pixel and return the frontmost hit object, triangle, and nearest vertex of that triangle. |
| `save`, `load` | `path`; optional `into` | Write or load a complete 3D world (camera, camera views, background, objects, mesh geometry) in the engine's versioned model format. `load` replaces the selected world after validation. `into:result` returns `result.ok` (1/0) and `result.error` instead of stopping on a file error. |
| `export` | `path`; optional `into` | Write a runnable 4IM3 script that recreates the world and its renderer source. The optional result field works as above. |
| `remove` | `name` | Remove one box or mesh from the selected world. |
| `clear` | None | Remove all objects; keep the camera, spotlight, and background. |

For example, `!world3d | spotlight | enabled:1 | x:0,y:4,z:0 | pitch:-40 | angle:60,range:20,intensity:2,ambient:0.3 |+|` shines a cone into the scene. Omitting `name` edits the renderer's primary light. Add named lights to illuminate the same scene from multiple directions or positions. Use the same name to edit a light and `enabled:0` to disable it. Names are scoped to the current renderer. Saved models and exported scripts retain them.

`!world3d | light | type:point,enabled:1,x:3,y:4,z:-8,range:15,ambient:0.35 | -> | light_info |+|`
sets a point light. A point light uses position and range to calculate falloff.

`!world3d | light | type:directional,enabled:1,yaw:25,pitch:-55,intensity:0.8,ambient:0.25 |+|`
lights faces from the same direction across the scene. Set `yaw` and `pitch`
in degrees to point the light rays. Directional lights have uniform strength
with distance.

### Shadows and materials

Use `shadow:1` on a directional, point, or spot light. Point and spot
shadows check casters between the surface and the light. Set `cast_shadow:1` on a box, mesh,
or imported model to cast onto lit surfaces. Meshes cast from their
triangles, including their current animated pose. `softness` controls the
light's angular spread from 0 to 45 degrees. The default `0` gives a hard
edge. Shadow cost grows with the number of caster triangles and samples.

Enable the metallic-roughness material on a box, mesh, or import using
`pbr:1`. `metallic` and `roughness` range from 0 to 1. Roughness controls
the spread of the reflected highlight. `emission` adds light in the
base-color tint. It defaults to 0 and accepts nonnegative values.
Use `!world3d | set` to change these properties or `pbr:0` to switch to
ordinary shading. With an opt-in glTF import, omitted `metallic` and
`roughness` values come from the material's scalar factors.

```text
!world3d | light | name:Sun,type:directional,enabled:1,shadow:1,softness:3,yaw:35,pitch:-50 |+|
!world3d | light | name:Lantern,type:point,enabled:1,x:2,y:3,z:-5,range:12,intensity:1.2,ambient:0 |+|
!world3d | box | name:Crate,z:-5,cast_shadow:1 |+|
!world3d | set | name:Crate,pbr:1,metallic:0.35,roughness:0.28,emission:0.03 |+|
```

Set `normal:"images/stone-normal.png"` on a mesh with UVs to use a
tangent-space normal map under the scene light. Use `normal_scale` to
adjust its strength, with `1` as the default and `0` to turn it off.
`normal_image` accepts a base64 PNG or JPEG with an optional `normal_mime`
of `"image/png"` (default) or `"image/jpeg"`. glTF imports use normal
textures that reference `TEXCOORD_0`, with `normal_scale` available as an
import override.

```text
!world3d | mesh | name:Wall,normal:"images/stone-normal.png",normal_scale:0.7 |+|
```

This example assigns a map to an existing mesh named `Wall` with UVs.

Use `opacity` on `box`, `mesh`, `import`, or `set` to enable alpha blending.
`0` hides the surface, and `1` preserves the texture's original alpha.
glTF imports support `OPAQUE`, `MASK` with `alphaCutoff`, and `BLEND`.
`MASK` discards pixels below the cutoff and draws the rest as opaque.
OBJ materials with `d` set opacity on import. Blended objects draw
back to front using their transformed mesh bounds centers and do not
cast solid shadows. Intersecting transparent meshes can still show sorting
artifacts.

On glTF imports, `pbr:1` uses the blue channel for metallic and the green
channel for roughness, multiplied by the material factors. The occlusion
map's red channel modulates ambient light. Emissive textures, color factors,
and `KHR_materials_emissive_strength` work with or without `pbr:1`.
These maps use `TEXCOORD_0`. The `.im3model` format preserves the new
material data. Keep the original glTF or GLB when recreating it from source.

Use `environment` for a sky and ground color that shade upward- and
downward-facing surfaces. Color channels are 0–255 and `intensity` is 0–1.

```text
!world3d | set | name:"Glass",opacity:0.45 |+|
!world3d | environment | intensity:0.6,sky_red:130,sky_green:180,sky_blue:255 |
    ground_red:98,ground_green:72,ground_blue:47 |+|
```

Assign an equirectangular image to `texture:` for image-based reflections.
`reflectivity` ranges from 0 to 1 and defaults to 1. `rotation` turns the
image around the world Y axis in degrees. Metallic materials reflect more of
the image, and roughness broadens the reflection. The image does not replace
the background color. PNG and JPEG panoramas work in OBS and standalone play.

```text
!world3d | environment | texture:"images/studio-panorama.jpg",reflectivity:.75,rotation:45 |+|
!world3d | set | name:"Metal",pbr:1,metallic:.9,roughness:.25 |+|
!world3d | environment | clear_texture:true |+|
```

To move an animated import, use its import name in `set`; use an individual
returned mesh name to change just that part. Group updates assign the same
absolute fields to each part; they do not add offsets. A static import without
animation data still uses its returned part names.

For a following camera, separate commands can land on different OBS ticks when
the script exhausts its budget. Publish the object and camera together instead:

```text
!var | actor_pose | {name:"Actor",x:player_x,y:0,z:player_z,yaw:player_yaw} |+|
!var | poses | [actor_pose] |+|
!var | view | {x:camera_x,y:camera_y,z:camera_z,yaw:camera_yaw,pitch:-30} |+|
!world3d | update | objects:poses | camera:view |+|
```

`objects` is a dense 1-based list of records. Each record requires `name` and
accepts the numeric transform, color, and `visible` fields of `set`. `camera` is
a record of numeric camera fields from the table above. Values inside these
records are evaluated when the records are created. Either attribute may be
omitted. Invalid fields, missing objects, or an invalid near/far pair leave the
entire batch unchanged. This updates existing objects; it does not create meshes
or change their geometry. All changes become available to the next render at once.

`vertices` is a quoted list of local `x,y,z` points separated by semicolons. `triangles` (alias `faces`) is a quoted list of **1-based** vertex index triples. For example, `vertices:"-1,-1,0;1,-1,0;0,1,0" | triangles:"1,2,3"` defines one triangle. You may store either list in a string variable and use its variable name. Each triangle must have area; there is no preset vertex or triangle count cap per mesh. To change geometry, provide **both** fields again; changing only position or rotation does not rebuild the GPU buffer. A mesh's `width`, `height`, and `depth` multiply its local vertex coordinates along each axis. A box and mesh cannot share the same name unless you remove the old object first.

Geometry fields also accept **numeric tables**, either flat lists or lists of
rows. `vertices` uses groups of three numbers, `triangles` uses three integer
indices, and `uvs` uses two numbers per vertex. Both forms use dense, 1-based
lists; do not mix flat numbers and rows in one field. The engine validates and
copies the geometry. Changing your original table later does not change the
mesh; submit it again to rebuild. Empty geometry is rejected; remove or hide an
object when it has no surfaces. String geometry remains supported.

```text
!var | points | [[-1,0,0],[1,0,0],[0,1,0]] |+|
!var | faces | [1,2,3] |+|
!var | texcoords | [[0,1],[1,1],[0.5,0]] |+|
!world3d | mesh | name:Triangle | vertices:points | triangles:faces |
    uvs:texcoords | texture:"images/surface.png" |+|
```

This also lets the main script submit geometry prepared by a native worker:
pass the returned table fields directly to `vertices`, `triangles`, and `uvs`.
Mesh validation and drawing stay on the main/graphics side. The synchronous
form completes geometry validation inside one command; use `async:true` to
spread validation, copying, and vertex packing across OBS ticks.

### Navigation meshes

Build a navigation mesh from the upward-facing triangles of named meshes
or the top faces of boxes. `slope` is the maximum walkable angle in degrees
and defaults to `45`. Adjacent triangles must share the two ends of an edge.
To route around obstacles, use surfaces that exclude their footprints.

```text
!world3d | navmesh | name:Walkable | surfaces:["Floor","Ramp"] | slope:40 |+|
!world3d | navigate | name:Walkable | start:{x:0,y:0,z:-4} |
    goal:{x:6,y:2,z:-4} | -> | waypoints |+|
!world3d | navmesh | name:Walkable,delete:true |+|
```

The result is a 1-based list of `{x,y,z}` waypoints in world space.
Points are projected vertically onto the closest walkable surface. An
empty list means either endpoint is outside the surface or no route joins
them. Rebuild after moving or replacing the source geometry. Navigation
meshes are rebuilt by script at runtime.

Use `steer` to compute a horizontal avoidance velocity toward the next
waypoint. Give each agent a world-space position and optional `radius`.
Neighbors can include `vx` and `vz` so the query can anticipate moving
obstacles. `speed` is the maximum speed and `horizon` is the time in
seconds to look ahead. Apply the returned `x` and `z` as velocities.
`avoiding` is `1` when a nearby object influenced the result.

```text
!world3d | steer | agent:player | target:waypoint | neighbors:nearby |
    speed:4,horizon:0.6 | -> | velocity |+|
```

Steering can be used with navmesh routes. Physics still resolves actual
contacts and the caller controls how to select neighbors and apply movement.

Use `agent` to let the engine control an object's movement. Set its navmesh
and goal, then call `agents` once per frame with elapsed seconds. Agents keep
their feet on the selected surfaces, avoid one another, and replan when the
goal or the walkable geometry changes. Set `radius` for horizontal clearance
and `offset` for the height of the object's origin above its feet, both in
world units. `speed` is world units per second. An optional `names:` array on
`agents` advances just those objects. Give each agent one position controller
when using navigation with physics.

```text
!world3d | agent | name:Guard,mesh:Walkable,speed:3,radius:.4,offset:.5 |
    goal:{x:6,y:0,z:-4} |+|
!world3d | agents | seconds:tick |+|
!world3d | agent | name:Guard,mode:status | -> | progress |+|
!world3d | agent | name:Guard,mode:stop |+|
```

Use the `agents` line in the frame update. Set a new `goal` with another
`agent` call. `mode:remove` unregisters the agent. A status record contains
`state`, `waypoint`, and `plans`. States include `planning`, `waiting`,
`moving`, `blocked`, `arrived`, and `stopped`.

### GPU particles

Create a 3D emitter with `!world3d | particles`. Creation starts playback.
Use `mode:start` to restart it and `mode:stop` to hide its particles and
stop advancing it. Use `!world3d | set` to move the emitter or `remove`
to release it.

```text
!world3d | particles | name:Sparks,x:0,y:1,z:-6 | count:128,lifetime:1.4 |
    size:0.12,velocity:4,spread:3,gravity:-9.8 | red:255,green:180,blue:70,loop:1 |+|
!world3d | particles | name:Sparks,mode:stop |+|
```

`lifetime` is seconds and `size` is the starting world-space scale.
`velocity` is upward speed, `spread` sets horizontal speed, and `gravity`
is vertical acceleration. `loop` defaults to `0` for a one-shot burst.
Particles start at staggered times and shrink over their lifetime. The
GPU advances their motion, while `set` or a parent transform moves the
emitter as a whole.

### 3D object references

After creating an object, look it up once and use the result variable as a
command. For example, with a box named `Piece` in the selected world:

```text
!world3d | name:Piece | -> | piece |+|
!piece | x:4,y:2,yaw:45 |+|
!piece | get | -> | pose |+|
!piece | bounds | -> | screen_bounds |+|
!piece | remove |+|
```

Attribute updates use the same fields as `!world3d | set`. You can also write
`!piece | set | x:4 |+|`. A reference targets one object in its original
world, even after you select another renderer, and can be passed to a function.
For an imported model with multiple parts, look up an individual part by name.
Acquire a fresh reference after renaming, removing, or replacing the object.
Use `!world3d | update` to apply several transforms together.

`!world3d | pose | name:Piece | -> | transform |+|` retrieves only the
transform and color fields, without copying mesh data. Check
`transform.exists` before using the pose. Imported group names return
the first surviving part's pose.

### Incremental meshes and camera roll

```text
!world3d | camera | yaw:20,pitch:-10,roll:15 |+|
!world3d | mesh | name:Landscape | vertices:points,triangles:faces,async:true | -> | build |+|
-- Continue handling input and drawing in your normal frame loop.
!await | build.state!="running" |+|
!if | build.state=="done" {
    !world3d | set | name:Landscape | x:10 |+|
} |+|
```

`roll` banks the camera around its local viewing axis, in degrees. It works
with `camera`, camera records passed to `update`, screen bounds, and picking.
Snapshots, saved worlds, and exported scripts retain it. Older saved worlds
without camera roll load with `roll:0`.

An async mesh/batch returns this **live status table**, using either `into:`
or `->`:

| Field | Meaning |
| --- | --- |
| `name` | Target object name. |
| `state` | `running`, `done`, `error`, or `cancelled`. `done` means CPU geometry is ready and installed in the world. |
| `stage` | `preparing`, `packing`, `queued`, `uploaded`, `error`, or `cancelled`. |
| `uploaded` | `0` until all GPU packets are ready, then `1`. |
| `error` | Error text when preparation or a GPU allocation fails. |
| `prepare_ms`, `prepare_peak_ms` | Total mesh preparation time and longest preparation step, in milliseconds. Updated while preparation runs. |
| `upload_ms`, `upload_peak_ms` | Accumulated time submitting GPU buffers/publishing the replacement, and the longest individual packet step, in milliseconds. Includes old-buffer cleanup at publication. These measure main/graphics-thread calls, not GPU execution time. |
| `packets`, `packets_uploaded` | Total upload parts and completed upload parts. The total may change during upload; both values agree when uploading completes. |
| `buffers_reused` | Uploaded packets that updated a matching idle dynamic GPU buffer instead of allocating a new one. Starts at `0`. |
| `elapsed_ms` | Wall time from submission to the latest preparation update, then to complete upload or cancellation; includes waiting between callbacks. |

While preparation runs, the old object stays unchanged. After preparation,
queries and saving use the new geometry, but rendering keeps the complete old
mesh until **all** replacement packets upload. A new object is not drawn until
its upload finishes. If you need rendering and picking to agree exactly, wait
for `uploaded:1` before enabling interaction with the replacement. Uploads
advance only when OBS renders that source; a hidden source can stay `queued`.
An upload failure sets `state:"error"` and restores the previous object.

Keep input geometry/UV/placement tables unchanged while `state` is `running`.
The engine borrows these tables to avoid an initial blocking deep copy, then
owns its validated geometry. You may modify or discard your inputs after
preparation finishes. Numeric transform expressions are captured at submission.
Starting another geometry build with the same name cancels the previous one.
Removing/renaming/editing that object, clearing/replacing the world, stopping
the program, reloading the script, or destroying the renderer cancels pending
work. A playing imported animation's next pose also supersedes a pending
manual build for its mesh. Cancelled work never publishes later.

There is no fixed total mesh-size limit; available memory and graphics resources
still constrain what can be displayed. `async:true` spreads preparation and
upload work across frames, but does not guarantee a particular frame time.
Use `async:false`, or omit `async`, for synchronous preparation. The synchronous
form returns an object copy when `into:` or `->` is supplied.

### Repeated mesh placements

```text
!world3d | mesh | name:Triangle | vertices:"-1,0,0;1,0,0;0,2,0" |
    triangles:"1,2,3" | visible:0 | red:80,green:190,blue:100 |+|
!var | placements | [
    {x:-3,y:0,z:-12},
    {x:0,y:0,z:-12,yaw:45,scale:1.5},
    {x:3,y:0,z:-12,width:0.5,height:2,depth:1}
] |+|
!world3d | instances | name:Group | mesh:Triangle | transforms:placements | -> | build |+|
```

Each placement accepts `x`, `y`, `z`, `yaw`, `pitch`, `roll`, `scale`, `width`,
`height`, and `depth`. Position/angles default to `0`; scale and sizes default
to `1`. Explicit axis sizes override the uniform `scale`. Sizes must be
positive. `transforms` must be a nonempty dense list of records. The source
must be an existing mesh, and the batch must have a different name.

Placements use the source's **local geometry**, UVs, diffuse texture, and color;
they ignore its object position, rotation, size, and visibility. Hide the
source if it is only a template. A batch is one normal mesh object: use `set`
to transform/color/hide the whole batch, `remove` to delete it, or submit
`instances` again to replace its placements. There is no per-placement picking,
animation, or automatic synchronization with later changes to the source.
Save/export preserve the resulting baked geometry.

`instances` produces one mesh containing all placements. Use `duplicate` when
each copy needs its own transform or picking identity.

For repeated copies with independent transforms or picking, `duplicate` shares
the original mesh's immutable vertices, triangles, UVs, and GPU buffers within
the same renderer. Position, rotation, size, visibility, color, and texture
remain independent. For example:

```text
!world3d | duplicate | name:Triangle | as:SecondTriangle |+|
!world3d | set | name:SecondTriangle | x:4,y:0,z:-12 |+|
```

Editing a duplicate's vertices, triangles, UVs, or animation pose does not
change the other copies. Snapshots and saves contain independent object data.

### Automatic native instancing

On 64-bit Windows with OBS's Direct3D 11 backend, consecutive visible mesh
copies created by `duplicate` can be drawn with true hardware instancing.
They share one geometry buffer while each keeps its own position, rotation,
size, color, and picking identity. This requires no different script syntax:

```text
!world3d | duplicate | name:Triangle | as:TriangleTwo |+|
!world3d | set | name:TriangleTwo | x:3,y:1,z:-12,yaw:35 |+|
!world3d | stats | -> | rendering |+|
```

Native instancing can group consecutive visible duplicates that share geometry
and a diffuse texture. Copies can have different transforms and tints. Editing
a copy's geometry can take it out of the group. Other platforms draw the same
objects individually.

`stats` returns the last completed render's statistics, so its values can lag
script changes until OBS renders that source. `backend` is `"pending"` before
the first completed render, `"portable"` when that render made no instanced
draws, or `"d3d11_instancing"` when it used native instancing.
`instance_draws` counts actual instanced draws (including separate mesh packets),
and `instanced_objects` counts objects drawn through them. `native_available`
is `1` when native instancing is ready. A value of `0` before the first draw
does not by itself indicate unsupported hardware. These fields describe the
last redraw, not a cumulative FPS counter.
As with other GPU transform paths, floating-point rounding can change a few
edge pixels or depth ties between overlapping coplanar surfaces; avoid relying
on such depth ties for layering.

For a textured mesh, `uvs:"0,0;1,0;0,1"` supplies one `u,v` pair per vertex. Use `texture:"images/diffuse.png"` for a PNG/JPEG file, or `image:"...base64..." | mime:"image/png"` for image data embedded in the script. `texture` paths use the selected main program's folder in File mode, or the engine Lua file's folder in Text/Input mode. Embedded images need no separate image file in the distributed project. New vertex geometry without new UVs clears the old UVs and texture.

### Camera-view textures and clipping planes

A named `view` is another camera into the **same selected world**. Bind it to
a mesh with UV coordinates to create a live screen, window, or portal surface.
It does not create another OBS source.

```text
!renderer | create | name:World | kind:3d | width:960,height:540 |+|
!world3d | box | name:Subject | x:10,y:0,z:-5 |+|
!world3d | view | name:Remote | x:10,y:0,z:0 | width:512,height:512 |+|
!world3d | mesh | name:Screen | z:-4 |
    vertices:"-1,-1,0;1,-1,0;1,1,0;-1,1,0" |
    triangles:"1,2,3;1,3,4" | uvs:"0,1;1,1;1,0;0,0" |
    view:Remote | red:255,green:255,blue:255 |+|
!world3d | view | name:Remote | yaw:15 | -> | view_info |+|
```

The view must exist before it is bound. `view:none` detaches it. A mesh can
use a camera view or an asset texture; a new binding replaces the previous
one. Geometry replacement still requires new UVs. Camera surfaces default to
`unlit:1`: their live image keeps its colors and is multiplied by the mesh's
red/green/blue tint. Use white `255,255,255` to show the unchanged image.
`unlit:0` applies the normal face shading and spotlight. This flag controls
camera surfaces; ordinary asset materials keep their existing lighting.

| View attributes | Defaults and units |
| --- | --- |
| `x`, `y`, `z`, `yaw`, `pitch`, `roll` | Position in world units and angles in degrees; all default to `0`. Same camera axes as the main camera. |
| `fov`, `near`, `far` | Vertical field of view `70` degrees, near plane `0.05`, far plane `1000`. Require `0<fov<180` and `0<near<far`. |
| `width`, `height` | Render texture size, default `512,512`; whole pixels from `1` to `8192`, subject to the graphics device's allocation limits. Independent of the main renderer's resolution. |
| `enabled` | `1` renders the view; `0` disables it and releases its render resources on the next source render. A disabled or unavailable view leaves the mesh with its ordinary untextured appearance. |
| `offcenter` | `0` uses `fov` and texture aspect ratio. `1` uses `left`, `right`, `top`, and `bottom` instead. |
| `left`, `right`, `top`, `bottom` | Bounds of an asymmetric camera frustum **at the near plane**, in camera-space world units. Defaults `-0.05,0.05,0.05,-0.05`. Require `left<right` and `bottom<top`. Right and up are positive. |
| `clip_enabled` | `0` by default; `1` enables the world-space clipping plane below. |
| `clip_x`, `clip_y`, `clip_z`, `clip_d` | Plane coefficients, default `0,0,1,0`. The normal must be nonzero when enabled. |
| `into` or `->` | Return an independent copy of the current view fields after applying any updates. |
| `delete:true` | Remove this view and detach meshes bound to it. Other cameras and objects remain. |

Clipping keeps pixels whose world position satisfies
`clip_x*x + clip_y*y + clip_z*z + clip_d >= 0`. For example:

```text
-- Keep the side y >= 2; hide surfaces below that plane in Remote only.
!world3d | view | name:Remote | clip_enabled:1 |
    clip_x:0,clip_y:1,clip_z:0,clip_d:-2 |+|
-- Restore the ordinary field-of-view projection and remove clipping.
!world3d | view | name:Remote | offcenter:0,clip_enabled:0 |+|
```

The plane is evaluated per visible pixel; it does not cut mesh data or create
faces to fill the cut. Off-center projection lets scripts align a view with
a window's corners as the observer moves. Portal placement, paired camera
transforms, collision openings, and traversal remain script logic.

Each enabled view renders the world once before the main view. **Meshes bound
to camera views are omitted from all camera-view passes**, preventing recursive
feedback; this provides one level of live views. Lower texture resolution or
disable unused views to reduce cost. Views use the previous complete mesh
while a replacement upload is pending. Parent and child render resources are
owned and released by the engine when views or renderers are removed or worlds
are replaced. `snapshot`, `restore`, `save`, `load`, and `export` preserve view
definitions and mesh bindings, not captured pixels or GPU resources.

`!world3d | stats | -> | rendering |+|` also returns `view_count` (enabled
views rendered during the most recent source render) and `view_ms` (time in
milliseconds spent submitting those view passes). It measures graphics-thread
call time, including resource setup; it is not GPU execution time. The native
instancing counters describe the main view separately.

Replace model paths below with your own OBJ, glTF, or GLB assets.

```text
!renderer | create | name:ModelView | kind:3d | width:960 | height:540 |+|
!world3d | import | path:"models/object.obj" | name:Object | x:0,y:0,z:-5 | into:loaded |+|
```

OBJ imports positions and polygon faces, including negative indices and UV seams; an adjacent `.mtl` supplies `Kd` colors and `map_Kd` diffuse textures. glTF/GLB imports the selected scene's nodes, transforms, triangle primitives, base color factors, and base color textures (external or embedded PNG/JPEG). Referenced `.bin` and image files are resolved beside the model; binary GLB and data URIs can keep assets in one file. Each imported glTF mesh instance or OBJ material group gets a GPU buffer. There is no preset vertex/triangle split or model file size, accessor count, or imported part-count cap. Import time, available memory, and graphics hardware determine what a machine can handle. Unsupported required glTF extensions and nontriangle primitives report errors.

glTF clips can animate node translation, rotation, scale, skeletal joints, and position morph targets. `STEP`, `LINEAR` (quaternion rotation uses spherical interpolation), and `CUBICSPLINE` keyframes are supported. Skinned primitives need `JOINTS_0` and `WEIGHTS_0`; up to four weights per vertex are used. Geometry is deformed on the CPU and its GPU buffer is refreshed for each new pose. Large animated models can therefore lower FPS. With the optional scene light, material settings can include scalar roughness, metallic and emission as well as base color and normal textures. Sparse accessors and required glTF extensions are rejected.

```text
!world3d | import | path:"models/actor.glb" | name:Actor | z:-5 |+|
!world3d | animate | name:Actor | mode:list | into:clips |+|
!world3d | animate | name:Actor | clip:Wave | mode:play | loop:true | speed:1 |+|
!world3d | animate | name:Actor | mode:pause |+|
!world3d | animate | name:Actor | mode:seek | time:500ms |+|
!world3d | animate | name:Actor | mode:resume |+|
!world3d | animate | name:Actor | mode:stop |+|
```

The `name` in `animate` is the **import name**, even when that import created several numbered mesh objects. `clip` defaults to the first clip in the file; `mode` defaults to `play`; `loop` defaults to `true`; `speed` defaults to `1`. Time is in seconds. Clip playback advances on OBS ticks while the 4IM3 program is running. Replace `Wave` with a clip name returned by `mode:list`. Node transforms, skeletal skinning, and position morph targets are supported. The `.im3model` save and script export store the **current mesh pose**, not the glTF animation tracks; keep the original `.gltf`/`.glb` asset to play its clips after loading.

`loop` accepts `true`/`false`, `1`/`0`, or a variable/expression resolving to one
of those values. For example, `loop:repeat_clip` can use a boolean variable.
Set `blend:250ms` on `mode:play` to blend from the last displayed pose to the
new clip over 250 milliseconds. Use `mode:status` to read `blending`, which is
`1` during the transition and `0` after it finishes.

Use `mode:mix` to sample two clips at the same normalized phase and hold their
combined pose. `phase:0.5` samples each clip halfway through its own duration.
`weight:0` gives `clip`, `weight:1` gives `to`, and values between 0 and 1
interpolate translation, rotation, scale, and morph weights. The default
phase is 0 and the default weight is 0.5. Advance phase from your frame loop
to drive the blend over time.

```text
!world3d | animate | name:Actor,mode:mix,clip:"Walk",to:"Run",weight:0.4,phase:0.25 |+|
```

`mode:seek` applies a pose immediately and keeps the previous playing/paused
state. To drive clips with a script-owned clock, pause first, then seek each
frame using `time:clip_seconds`. Automatic playback reserves up to one quarter
of the configured tick work budget for CPU deformation, checking time between
small batches of vertices and nodes. Unfinished poses resume on later ticks;
models receive turns in rotation. All parts of a completed pose are published
together, while the previous complete pose remains visible during computation.
These time checks are cooperative, so one batch can slightly exceed its slice.

Playback time continues to advance with OBS ticks. Under load, the displayed
pose can trail that clock and refresh less often. In `mode:status`, `time` is
the playback clock, `pose_time` is the last completed pose's clip time, and
`pending:1` means pose computation is in progress (`0` otherwise). Pause or seek
discards unfinished automatic work so it cannot overwrite the requested pose.
A seek command remains immediate CPU work and cannot yield partway through
one pose. GPU uploads and drawing also cost time; scheduling does not guarantee
a particular frame rate.

Object names accept variables directly (`name:selected_part`), including table paths (`name:selection.name` or `name:names[index]`). An unquoted name uses the current variable value when that variable exists; otherwise it remains a literal such as `name:Wheel`. Quoted names are always literal, so use `name:"Wheel"` if a variable named `Wheel` also exists. Variable values must be nonempty text or numbers; other types report errors. Table paths follow normal expression rules, including returning 0 for a missing table field. Parenthesized expressions such as `name:("Part"..index)` and existing `name:(selected_part)` calls still work. OBS source selection also accepts direct variables; widget identifiers follow the separate identity rule described above. For example:

```text
!world3d | list | into:parts |+|
!world3d | get | name:(selected_part) | into:part |+|
!world3d | edit | name:(selected_part) | mode:begin |+|
!world3d | vertex | name:(selected_part) | index:2 | x:0.5,y:1,z:0 |+|
!world3d | triangle | name:(selected_part) | index:append | a:1,b:2,c:4 |+|
!world3d | edit | name:(selected_part) | mode:commit |+|
!world3d | pick | x:(mouse_x) | y:(mouse_y) | into:hit |+|
```

`parts[1]` is the first name. `part.name`, `part.kind`, and `part.x` are examples of fields returned by `get`; mesh data is in `part.vertices[1][1]` (first point's x) and `part.triangles[1][1]` (first face's first vertex index). Mesh results also include `part.vertex_count` and `part.triangle_count`. `hit.found` is `1` or `0`; when found, `hit.name`, `hit.kind`, `hit.distance`, `hit.x/y/z`, `hit.triangle`, and `hit.vertex` are available. A box returns triangle and vertex `0`. `pick` expects pixels inside the selected renderer's buffer, starting at `0,0` in the top left; if the source is scaled in OBS, convert pointer coordinates before picking. An immediate `vertex` or `triangle` change must leave the entire mesh valid. Use `edit` when adding points and faces in several steps. The staged geometry does not appear until `commit`.

```text
!world3d | save | path:"C:/Models/my-car.im3model" |+|
!world3d | load | path:"C:/Models/my-car.im3model" |+|
!world3d | export | path:"C:/Models/my-car.txt" |+|
```

The script chooses each path. A string variable also works as `path`. Relative paths use the selected main program's folder in File mode, or the engine Lua file's folder in Text/Input mode. `save` and `export` overwrite the chosen file. `load` checks the file before replacing the current world and keeps the renderer's current dimensions. Exported script names that contain punctuation or spaces are assigned safe aliases such as `ExportPart1`; `save` preserves the exact names. The engine's model format preserves imported UVs and embedded images. External images must travel with the model. Relative image paths stored inside an `.im3model` resolve from that model file's directory.

3D positions and box sizes use **world units**. At zero camera rotation, x points right, y points up, and objects with negative z are in front of the camera. Angles and `fov` use degrees; colors use channel values from 0 to 255. `fov` must be 1–179 degrees, `near` must be positive and smaller than `far`, and dimensions must be positive. Coordinates, sizes, import scale, and clipping distances have no arbitrary ±1,000,000/10,000 caps; finite numbers and meaningful validation still apply. The GPU uses 32-bit floating point, so very large coordinates lose precision; a floating render origin is useful for large worlds. Named fields can be reordered and grouped with commas, as with canvas commands. Multiple worlds have independent cameras and objects. The renderer supports opaque colored or diffuse-textured triangles with simple face shading and uses OBS's graphics API.

### Shader renderer

```text
!renderer | create | name:EffectView | kind:shader | width:640 | height:360 |+|
!shader | select | EffectView | path/to/my.effect | optional_texture.png |+|
```

The programmer explicitly chooses a `.effect` file with `!shader | select`. Paths can be absolute or relative to the selected main program in File mode (the engine Lua file in Text/Input mode). The texture is optional. Shader programs are external assets by choice; the pixel renderer and canvas do not need them. **These two commands alone do not display a shader:** the shader render callback also needs a world record (and any changing uniforms/overlay) supplied through an optional module. There is no core `!shader | uniform` command.

### World3D parenting

`parent` links existing objects in the current renderer and keeps their
current world-space poses. `unparent` removes the link and keeps the pose.

```text
!world3d | parent | name:Child,parent:Root |+|
!world3d | set | name:Root,x:4,yaw:30 |+|
!world3d | unparent | name:Child |+|
```

- Move, rotate, or resize the parent with `set` or `update` to transform
  its descendants. World3D pose fields remain world-space values. Within one
  `update`, an explicitly supplied child pose field takes precedence over
  the inherited value for that field.
- A hidden parent hides its descendants without changing their own
  `visible` fields. Visibility affects rendering and picking. It does
  not remove physics bodies.
- A multipart import name represents all its parts when used as a child or
  when passed to `set` or `update`. When used as a parent, the first
  part is its anchor. You can also address an individual part by its name.
- Cycle checks reject links before changing the graph. If a parent update
  would shear a descendant, the update fails before applying its values.
  Use uniform scaling for groups with differently rotated children.
- Renaming a runtime object preserves its links. Removing one detaches its
  direct children and preserves their world poses. Snapshots, model
  save/load, and script export retain concrete parent links. Hierarchical
  model files require a version of the engine that understands parent rows.
- Physics steps return independent world poses. If a collider should move
  with a driven parent, update the physics body as well as its renderer
  pose. Renderer links alone do not move a static collider in the solver.

For a rotating parent and two descendants, run
`examples/world3d-parenting.txt`.

## 3D physics

`!physics` calculates collisions and rigid-body motion from copied tables.
It supports oriented boxes, spheres, capsules, and compounds of those shapes.

```text
!var | state | {
    gravity:-9.81,
    bodies:[
        {id:1,name:"Crate",shape:"box",x:0,y:5,z:-5,width:1,height:1,depth:1,mass:2},
        {id:2,name:"Ball",shape:"sphere",x:2,y:4,z:-5,radius:0.5,mass:1}
    ],
    joints:[]
} |+|
!physics | step | state:state | seconds:(1/60) | -> | next_state |+|
```

`state:`, `seconds:`, and a result destination are required. Named fields may
be grouped or reordered. `seconds` is finite and nonnegative. `seconds:0`
validates and normalizes the data and produces poses without advancing time.
Invalid input reports a `Physics Error` and leaves the input unchanged. Each
result is independent data; subsequent edits do not modify previous states.
Fields beginning with `_` are reserved for internal work and are not retained.

### Physics state and units

Use consistent length, mass, and second units. With metres and kilograms,
the default gravity is metres per second squared, forces are newtons, and
torques are newton-metres. There is no fixed body-count capacity guarantee.

| State field | Meaning / default |
| --- | --- |
| `bodies` | Required dense list of body records. An empty list is allowed. |
| `joints` | Dense list of constraints; defaults to `[]`. |
| `gravity` | Vertical acceleration on dynamic bodies; default `-9.81`. |
| `ground` | Height of an infinite horizontal collision plane; default `0`. |
| `terrains` | Optional list of axis-aligned heightfields. Set `columns`, `rows`, and a flat row-major `heights` list. Optional `x`, `y`, `z` set the origin. `dx`, `dz` set the grid spacing, and `scale` scales the heights. Each defaults to `1`. |
| `ground_friction`, `ground_bounce` | Ground material; defaults `0.75`, `0.08`. Friction is nonnegative; bounce is from `0` to `1`. |
| `substep` | Maximum integration step in seconds; default `1/120`. Must be positive. The requested duration is divided into equal steps no longer than this value. |
| `iterations` | Positive whole number of contact/constraint solver passes per substep; default `10`. More passes cost more work. |
| `damping` | Nonnegative linear/angular drag rate; default `0.06`. |
| `sleep`, `sleep_after` | `sleep:0` disables sleeping; otherwise supported, quiet bodies may sleep after `0.8` seconds by default. `sleep_after` is nonnegative. |
| `time`, `step_count` | Simulation seconds and completed integration substeps; defaults `0`. Returned with accumulated values. |
| `cache` | Opaque contact warm-start data returned by the solver. Pass it into the next step, or use `{}` after manually changing topology/transforms. |

| Body field | Meaning / default |
| --- | --- |
| `id` | Unique positive whole number. Defaults to the body's initial list index; explicit stable IDs are preferable when adding/removing bodies. |
| `name` | Optional renderer-object name used in the returned `poses`. Does not create or look up an OBS object. |
| `shape` | `"box"` (default), `"sphere"`, `"capsule"`, or `"compound"`. |
| `x`, `y`, `z` | World-space **centre**, default `0,0,0`. |
| `width`, `height`, `depth` | Positive box dimensions, default `1,1,1`. For spheres, these are returned as the diameter. |
| `radius` | Positive sphere or capsule radius. Defaults to `0.5`. Capsule `height` includes both end caps and must be at least twice the radius. |
| `colliders` | Nonempty list for a compound body. Each part has a `shape`, local `x/y/z`, local `pitch/yaw/roll`, and dimensions or radius. All parts share the body's mass and collision filtering. |
| `offset_x`, `offset_y`, `offset_z` | Offset of the collider in the body's local axes. Defaults to zero. |
| `layer`, `mask` | Layer number from `1` to `32` and a 32-bit bitmask of accepted layers. Bit `0` selects layer `1`. Defaults to layer `1` with every layer accepted. Both bodies must accept the other's layer. |
| `trigger` | `1` reports overlaps without contact forces. Default `0`. |
| `mass` | Positive mass for a dynamic body; `0` creates a static body. Default `1`. |
| `kinematic` | `1` applies the body's velocity and angular velocity without gravity or collision impulses. The body can push dynamic bodies. Default `0`. |
| `vx`, `vy`, `vz` | World-space linear velocity in length units per second; default `0`. |
| `wx`, `wy`, `wz` | World-space angular velocity in **radians per second**; default `0`. |
| `qx`, `qy`, `qz`, `qw` | Unit orientation quaternion. Nonzero quaternions are normalized. If `qw` is absent, the initial orientation comes from `pitch`, `yaw`, `roll`, in **degrees**, using the renderer's rotation order. |
| `pitch`, `yaw`, `roll` | Returned renderer angles in degrees. After initialization the quaternion is authoritative; changing only Euler fields on an existing quaternion does not turn the body. |
| `fx`, `fy`, `fz` | World-space force, default `0`. Persists until changed; set it to zero to stop applying it. |
| `torque_x`, `torque_y`, `torque_z` | World-space torque, default `0`. Persists until changed. |
| `friction`, `bounce` | Nonnegative friction and bounce from `0` to `1`; defaults `0.65`, `0.08`. |
| `ccd` | Spheres use swept collision checks unless `ccd:0`; `1` explicitly enables them. |
| `sleeping`, `sleep_time`, `sleep_support` | Sleeping state (`0`/`1`), accumulated quiet time, and support body ID (`0` for ground). Preserve returned values for the next step. Clear sleeping/time after manually editing a body. Applied force, moving contacts, or removal/waking of a recorded support can wake it. |
| `impact` | Greatest incoming contact speed during this call, in length units per second; reset for each step call. |

Additional copied data fields are retained, allowing scripts to attach their
own material, lifespan, or gameplay metadata. These fields do not acquire any
built-in behavior. Removing a body also requires removing its joint records.

Use `watch_contacts:1` in the state for collision events. Triggers enable overlap
reporting automatically. `events` contains `a` and `b` body IDs, `kind`
(`"collision"` or `"trigger"`), `phase` (`"enter"` or `"exit"`), and the `substep`
within the call. Pass the returned state to the next step to carry active
`overlaps` forward. Ground uses body ID `0` and accepts `ground_layer` and
`ground_mask` in the state. Swept checks use a moving sphere as the source.
Other moving shapes use substeps. Compound bodies use a box inertia estimate
based on the enclosing dimensions and test collisions against each part.

### Joint records

Every joint requires `a` and `b`, which are body **IDs**, not list positions.
Use `b:0` to anchor the joint to the stationary world. `ax,ay,az` and
`bx,by,bz` are anchor offsets in each body's local space; for body `0`, the
second anchor is an absolute world position. All anchor components default to
`0`.

| Joint field | Meaning / default |
| --- | --- |
| `kind` | `"ball"` holds the anchors together and allows rotation. `"hinge"` also aligns the two hinge axes. `"distance"` maintains `length`. `"rope"` limits the maximum distance and can go slack. Default `"ball"`. |
| `length` | Nonnegative target/maximum distance for distance/rope joints; default `1`. |
| `axis_x`, `axis_y`, `axis_z` | First body's local hinge axis; defaults `0,0,1`. Must be nonzero. |
| `other_x`, `other_y`, `other_z` | Second body's local hinge axis, or a world axis when `b:0`; defaults to the first axis. |
| `break_force` | Positive linear reaction-force threshold; default `1e30`. Exceeding it sets `broken:1`. |
| `broken` | `1` disables the joint. A broken joint stays in the returned list. |
| `collide` | Connected bodies do not collide with each other unless `collide:1`. |

```text
!var | rope | {a:2,b:0,kind:"rope",bx:2,by:8,bz:-5,length:4} |+|
!array.push | state.joints | rope |+|
```

### Worker execution and rendering

Physics is an indivisible calculation on its caller's thread. Use a native
worker for larger worlds; the same `step` syntax is supported inside a worker
block or computation label. The computation checks worker cancellation during
substeps, broad-phase processing, and solver passes. It cannot call OBS.

```text
!worker | {
    !physics | step | state:state,seconds:(1/60) | -> | advanced |+|
    !return | advanced |+|
} | -> | simulation_job |+|
-- Keep input/camera handling in the ordinary frame loop while it runs.
!await | (simulation_job.state!="running") |+|
!if | simulation_job.state=="done" {
    !var | state | simulation_job.value |+|
    -- Create the named renderer objects separately before applying poses.
    !world3d | update | objects:state.poses |+|
} |+|
!worker | release | simulation_job |+|
```

Returned fields:

| Field | Meaning |
| --- | --- |
| `bodies`, `joints` | Advanced, normalized records. Static bodies are included. |
| `index` | Maps body ID to its current 1-based position in `bodies`. |
| `poses` | Object transforms for bodies that supplied `name`: position, Euler angles, and dimensions. Can be passed to `!world3d \| update`. No objects are created automatically. |
| `hits` | Records `{id,speed}` for bodies with incoming contact speeds above `0.8`. This is reporting data; the engine does not apply damage or fracture. |
| `stats` | `bodies`, `awake`, `sleeping`, `pairs`, `contacts`, `ccd_hits`, `substeps`, and `solve_ms`. Pair/contact/swept-hit counts accumulate across this call's substeps. `solve_ms` measures kernel wall time, including validation and copying, using the host's monotonic clock when available (Lua clock fallback); it is not rendering FPS or GPU time. |

Physics is approximate: deep initial overlaps, extreme size/mass ratios,
long joint chains, and large steps can cause drift or instability. Swept tests
currently cover **moving spheres** against boxes/spheres. Target translation is
included; target rotation is approximated within each substep. Fast boxes and
arbitrarily rotating shapes do not have full continuous collision detection.
There are no mesh/convex-hull colliders, cloth, fluids, joint motors, or arbitrary
constraint graphs with guaranteed stability. Smaller substeps can improve
stability at the cost of more computation.

## UI controls

`!ui` creates persistent controls with automatic drawing, hit testing, hover,
focus, text editing, and event listeners. A UI owns a transparent pixel canvas
above the scene; it does not clear an existing game canvas or 3D renderer. No
browser, CSS library, external font package, or manual frame loop is required.
Existing `!canvas` drawing and input polling continue to work.

### First UI

This is a complete program. Attributes can be grouped with commas or separated
with `|`, in any order after the action and control name:

```text
!var | player_name | "Explorer" |+|
!ui | create | name:Menu,width:640,height:360 |+|

!ui | frame | form | x:20,y:20,width:600,height:300 | {
    !ui | label | title | text:"PLAYER",x:12,y:12,width:550 |+|
    !ui | input | name | x:20,y:72,width:540,bind:player_name,placeholder:"Your name" |+|
    !ui | button | play | text:"Play",x:20,y:140,width:240 |+|
    !ui | label | message | text:"Ready",x:20,y:210,width:540 |+|
    !play | click | {
        !message | text:("Hello "..player_name) |+|
    } |+|
} |+|
```

The controls remain active after the final statement. The engine samples input
on OBS ticks and republishes the UI only when its appearance changes.

### Responsive layout

Omit `width` and `height` on `!ui | create` to use the scene dimensions
at Execute. Explicit canvas dimensions create a fixed logical coordinate
space that OBS scales to the scene. After a live OBS canvas resize, pointer
input follows the displayed UI. Execute the program again to recalculate the
layout using the new canvas dimensions.

```text
!ui | create | name:Menu |+|
!ui | frame | menu | anchor:center,width:90%,max_width:640,height:200,inset:16,layout:column,gap:10,align:stretch | {
    !ui | label | title | text:"PAUSED",width:100%,height:36 |+|
    !ui | frame | actions | width:100%,height:100,layout:row,wrap:true,gap:8 | {
        !ui | button | resume | text:"Resume",width:140,height:42,grow:1 |+|
        !ui | button | options | text:"Options",width:140,height:42,grow:1 |+|
    } |+|
} |+|
```

| Attributes | How they work |
|---|---|
| `x`, `y`, `width`, `height` | Pixels or an unquoted percentage such as `width:80%`. Horizontal values use the parent content width and vertical values use its height. At the root, values use the UI canvas. |
| `anchor` | `top_left`, `top`, `top_right`, `left`, `center`, `right`, `bottom_left`, `bottom`, or `bottom_right`. The default is top-left placement. Positive offsets on the right and bottom edges move inward. On a centered axis, offsets move right or down. |
| `min_width`, `max_width`, `min_height`, `max_height` | Pixel bounds applied to the resolved size. |
| `inset` | Frame padding in pixels on all four sides. Children are placed and clipped inside this content area. The existing `padding` attribute controls spacing inside widget content, such as a button caption. |
| `layout` | Frame layout. `absolute` keeps coordinate placement. `row` and `column` arrange direct children in creation order. |
| `gap`, `wrap` | Frame spacing in pixels between widgets and wrapped lines. With `wrap:true`, a row starts a new row when its next item won't fit. A column starts a new column. Hidden widgets leave the flow. |
| `align` | Cross-axis alignment in a flow frame. Use `start`, `center`, `end`, or `stretch`. Stretch uses the frame's cross-axis space or the size of the current wrapped line, respecting each widget's maximum. |
| `justify` | Placement of leftover space along a row or column. Use `start`, `center`, `end`, or `space_between`. |
| `grow` | Shares remaining space in a flow line after base sizes and gaps. The default is `0`. Two children with `grow:1` receive equal shares until a size maximum is reached. Use percentage sizes or wrapping when space is tight. |
| `position:absolute` | Removes a child from its parent's flow so it can use its own anchor and offsets. In flow, `x`, `y`, and `anchor` are ignored. |
| `min_view_width`, `max_view_width` | Inclusive visibility breakpoints in logical UI canvas pixels. Hidden controls leave the layout and stop receiving pointer events. |

Set these attributes on creation or through the widget's command. For example,
`!menu | width:75%,max_width:560 |+|` reflows its children immediately.
`!ui | get | resume | -> | bounds |+|` returns the resolved canvas-space rectangle in
`bounds.x`, `bounds.y`, `bounds.width`, and `bounds.height`. The same
layout drives pointer hit testing in the OBS preview and projector.

### Address a widget by its name

After creating a control, its exact name can be used as a command. Attribute
fields change the control directly; no `set` keyword is needed:

```text
!ui | button | my_button | text:"Play",x:20,y:20 |+|
!my_button | text:"Continue",background:"#166781",enabled:true |+|
!my_button | click | {
    !my_button | text:"Clicked" |+|
} |+|
```

Use the same name in creation and later commands: `my_button` is addressed as
`!my_button`. No extra registration or variable is needed. Properties retain
the same grouped/ungrouped syntax, expressions, validation, and style behavior.

```text
!my_button | css:"color:#FFFFFF; border-radius:10px" |+|
!my_button | mouse_enter | { !log | "Pointer entered" |+| } |+|
!my_button | on | click | { !log | "Clicked" |+| } |+|
!my_button | get | -> | button_info |+|
!my_button | -> | same_info |+|           -- omit get for a state record
!my_button | hide |+|
!my_button | show |+|
!my_button | remove | click |+|    -- remove one event listener
!my_button | clear |+|             -- clear this widget's listeners
!my_button | delete |+|            -- delete the widget
```

Widget names are local to their declaration scope. A widget declared in a
frame block is accessible by name inside that frame and its nested frames.
Widgets declared inside a function are local to that call. A listener can
use the widgets visible where you register it. The `parent:` attribute places
a widget inside a frame without changing its declaration scope.

Use `!ui | get` to look up a widget by name from another scope. Use the result
variable as a widget command or pass it to an explicit `!ui` action.

```text
!ui | get | play | -> | play_ref |+|
!play_ref | text:"Continue" |+|
!ui | hide | play_ref |+|
```

The returned fields describe the widget at lookup time. To read fresh state,
call `get` again. A reference expires when its widget is deleted or the UI is
cleared. Creating a new widget with the same name requires a fresh lookup.
Widget names must be unique within the program.

All widget types use the same named form.
Inputs also support `!field | value | -> | entered`, `!field | value:"New text"`,
`!field | focus`, `!field | blur`, `!field | paste`, and `!field | copy`.
A widget's `blur` only clears focus if that widget owns it.

The explicit forms follow the same scope rules: `!ui | set | my_button | text:"Continue"`
and `!ui | click | my_button | { ... }` still work. Listener replacement and
removal work across both forms because they address the same control/binding.
`off` remains a compatibility alias for removing listeners. The older
`!my_button | remove |+|` (without an event name) still deletes that widget;
use `delete` in new scripts to make the intent explicit.
Surface creation, named style definitions, and program-wide UI state/cleanup
continue to use `!ui`.

For named commands, use an identifier such as `my_button` (letters, digits, and
underscores; start with a letter or underscore) that does not conflict with an
engine command or a function. Existing built-ins, module commands, and functions
keep their meaning. A conflicting or non-identifier control name remains usable
through explicit `!ui` forms. Widget commands belong to the running program;
removing/clearing its controls leaves no registered global commands behind.

### Surfaces, frames, and tabs

Create each named UI canvas once, before a repeating frame loop. A second
`!ui | create` for that canvas in the same execution is an error. Use widget
commands to update its content, or `!ui | use` to select an existing canvas.

`!ui | create` adds/configures a locked pixel renderer named `name` (default
`UI`). Its output fills the scene dimensions captured by the program's `screen`
record. `width` and `height` specify the UI drawing resolution and default to
`screen.width` and `screen.height`, or 960×540 when unavailable. Coordinates are
in UI canvas pixels, with the origin at the top left. Preview/projector input
follows the renderer's current OBS scene-item position, scale, alignment,
rotation, flip, and crop. Moving or
resizing the UI source does not require changing button coordinates or event
listeners. Hidden sources and cropped-out areas cannot receive pointer hits.
OBS Interact coordinates are already source-local and are mapped directly to
the UI canvas. UI creation keeps the previously selected drawing canvas intact.

Keep UI renderers as direct items in the scene where they were created. Moving
an item into a group/another scene disables its preview/projector pointer hits;
group/nested-scene remapping is not currently enabled. Overlapping UI surfaces
use UI creation order for input priority. The UI tick reads retained item
references; it does not enumerate or lock OBS scenes while processing input.

Controls have program-wide unique names. Create another surface with a distinct
name and use `!ui | use | Menu |+|` to select where new controls are added. Later
surfaces appear above earlier ones. Existing renderer names must refer to a
compatible pixel renderer; do not reuse a game canvas name for a UI surface.

`frame`, `box`, and `panel` create the same container. A block automatically
parents the controls declared inside it. Frames can nest; children are clipped
to the frame and use coordinates relative to its top-left corner. Moving,
hiding, disabling, or removing a frame affects its descendants. A frame block
is a layout grouping, not a new variable scope. Declare controls directly, or
inside inline `!if`/`!for` blocks. Controls created later by a function or event
can name their container explicitly with `parent:frame_name`.

```text
!ui | frame | settings | x:20,y:20,width:500,height:260 | {
    !ui | button | apply | text:"Apply",x:12,y:12 |+|
} |+|
!ui | set | settings | x:80,y:40 |+|
!ui | hide | settings |+|
!ui | show | settings |+|
```

Tabs automatically show their matching content frames; switching pages does not
destroy controls or lose their values. Tab indices start at 1:

```text
!ui | tabs | pages | x:20,y:20,width:600,items:["General","Audio"] |+|
!ui | frame | general | x:20,y:80,width:600,height:240,tabs:pages,tab:1 | {
    !ui | label | greeting | text:"General settings",width:580 |+|
} |+|
!ui | frame | audio | x:20,y:80,width:600,height:240,tabs:pages,tab:2 | {
    !ui | checkbox | sound | text:"Sound enabled",width:300,checked:true |+|
} |+|
!ui | set | pages | value:2 |+|
```

Create the tabs control before linking content. `items` accepts a nonempty
dense list of text captions, either a table literal or a table variable. Link
content with `tabs:name,tab:index`; a hidden page cannot receive clicks or focus.
Caption lists and container links are set at creation. To replace them, remove
and recreate the relevant controls. Removing a tabs control also removes its
linked content frames and their descendants.

### Control attributes

| Control | Specific fields | Value |
| --- | --- | --- |
| `frame`, `panel`, `box` | Optional `{ ... }` content block | Container; no value. |
| `label` | `text` | Drawn text; no value. |
| `button` | `text` | Click/focus state; no value. |
| `input` | `value`, `placeholder`, `password`, `max_length`, `bind` | Text string. `value:""`, `password:false`, and `max_length:256` by default. |
| `checkbox` | `text`, `checked`, `bind` | Numeric 1/0 when read or bound. `checked:false` by default. |
| `slider` | `value`, `min`, `max`, `step`, `bind` | Number snapped to `step` and clamped to the range. Defaults: `min:0,max:100,step:1,value:0`. |
| `tabs` | `items`, `value`, `bind` | Selected 1-based index; default 1. Listener `event.text` is the selected caption. |

All controls accept `x`, `y`, `width`, `height`, `visible`, `enabled`, `parent`,
`style`, the appearance fields below, and optional `tabs`/`tab` page links.
Defaults are `x:0,y:0,width:200,height:44,visible:true,enabled:true`. Dimensions
must be positive finite numbers. A parent must be an already-created frame on
the same surface. Hidden controls are neither drawn nor interactive; disabled
controls remain visible but cannot be focused or activated. A disabled control
blocks clicks from passing through to controls beneath it.

`bind:name` connects an input, checkbox, slider, or tabs control to a simple
variable in the scope where the control was created. If the variable exists,
its value initializes the control; otherwise the control initializes the
variable. User edits update it immediately. Later valid variable changes update
the control. Input strings are single-line and `max_length` counts UTF-8 code
points. Bindings and parent links are fixed at creation.

```text
!var | volume | 50 |+|
!ui | slider | volume_control | x:20,y:20,width:400,min:0,max:100,step:5,bind:volume |+|
!ui | change | volume_control | { !log | event.value |+| } |+|
!var | volume | 75 |+|  -- updates the control automatically
```

### Styling and CSS-style declarations

Use appearance attributes directly or define a reusable named style:

```text
!ui | style | primary | background:"#166781",color:"#FFFFFF",hover_color:"#2085A5",radius:8 |+|
!ui | button | save | text:"Save",style:primary,x:20,y:20 |+|
!ui | button | cancel | text:"Cancel",style:primary,color:"#FFD080",x:240,y:20 |+|
!ui | style | primary | background:"#234D70" |+|  -- updates both controls
```

Appearance resolves in this order: engine defaults, parent appearance, named
style, per-control overrides. Styles must exist before use. Updating a style
keeps its other properties and updates existing controls; an explicit control
override continues to win. `!ui | set` can change appearance at runtime.

| Attribute | Meaning / default |
| --- | --- |
| `background` / `background_color` | Normal background, `"#172334"`. |
| `text_color` / `color` | Text color, `"#EDF4FF"`. |
| `hover_color` / `hover` | Interactive control background under the pointer, `"#294259"`. Frames keep their normal background. |
| `pressed_color` / `pressed` | Pressed background, selection fill, selected tab, `"#375874"`. |
| `accent` | Focus border, selected checkbox, slider fill, tab underline, `"#55C8E8"`. |
| `disabled_color` | Disabled text, placeholder text, slider track, `"#566174"`. |
| `border_color` | Normal border, `"#34485F"`. |
| `border_width` | Border thickness in UI pixels, default 1. Focus has at least a 2-pixel accent border. |
| `radius` / `border_radius` | Corner radius in UI pixels, default 6. |
| `padding` | Text/control inset in UI pixels, default 10. |
| `font` / `font_family` | `readable` (5×7 glyphs, default) or `pixel` (3×5 glyphs). |
| `scale` / `font_scale` | Whole glyph scale from 1 to 16, default 2. |
| `font_size` | Pixel size from 1 to 112, rounded to the nearest available 7-pixel-based glyph scale. Prefer `scale` for exact bitmap sizing. |

Colors are quoted `"#RRGGBB"` strings or string variables. Borders, radius, and
padding cannot be negative. Fonts use the engine's built-in canvas glyphs:
display is predominantly uppercase and does not provide full Unicode shaping
or IME composition, although text values and editing preserve UTF-8 code points.

`css:` accepts a declaration string using the same supported properties.
Hyphenated names and numeric `px` suffixes work:

```text
!ui | style | card | css:"background:#111D2E; color:#EDF4FF; border-color:#3B536D; border-width:2px; border-radius:12px; padding:14px; font-size:14px" |+|
!ui | frame | options | style:card,x:20,y:20,width:500,height:300 | {
    !ui | label | heading | text:"Options",width:460 |+|
} |+|
```

This is an engine declaration subset, not a browser CSS implementation. It has
no selectors, external stylesheets, browser flex/grid layout, CSS animations,
font downloads, or CSS shorthand such as `border:1px solid red`. Unknown or
duplicate properties report an error. Inline `css:` can also specify normal
control fields such as `width:240px;height:44px`; named styles contain only the
appearance properties in the table above. Control names and words such as
`font:readable` are literal; `text`, `value`, and colors can use expressions.

### Scroll, selection, and feedback widgets

| Widget | Main attributes and behavior |
| --- | --- |
| `scroll` | A frame with an automatically sized vertical scroll area. Use a child block or `parent:`, and optionally `layout:column`, `gap`, and `inset`. `offset` sets the vertical position in pixels. Children outside the viewport are clipped and cannot be clicked. |
| `list` | A scrollable list with `items:["Torch","Key","Map"]`, `row_height`, and `value`. The value is the selected 1-based index. |
| `tree` | A list with a parallel `depths` array. `depths:[0,1,1,0]` describes two roots and two children under the first root. Click the branch indicator or use Left/Right to collapse and expand the focused row. The selected index refers to the original `items` array. |
| `dropdown` | A compact choice control with `items`, `value`, `row_height`, and `max_rows` (default 6). The popup opens above or below the control. Click outside or press Escape to dismiss it. |
| `radio` | A vertical group of mutually exclusive options. It uses the same `items`, `value`, and `row_height` fields as a list. |
| `number` | A numeric field with `min`, `max`, `step`, and `value`. Click minus/plus or use arrow keys to step. Type a value and press Enter to commit it. Escape discards the draft. |
| `progress` | A read-only bar with `min`, `max`, and `value`. Update it with a named command or `bind:`. |
| `keybind` | A single-key picker with optional `text` and initial `value`, such as `value:"SPACE"`. Activate it and press a key. Escape cancels. A successful pick emits `submit` with `event.key`. Use the event to update a named input action. |
| `image`, `icon` | Display a PNG/JPEG using `file:"assets/image.png"` or an existing packed sprite using `sprite:SpriteName`. Standard images support partial alpha, tint, filtering, scaling and slice borders. Packed sprites retain their aspect-fit display. |
| `modal` | A root-level frame that starts hidden. `open` displays it over the UI and limits widget input to that dialog. `close` or Escape dismisses it. A program can read `!ui | state` to gate its own gameplay input. |
| `toast` | A temporary message with `text` and `duration` in seconds (default 2.5). It starts hidden. `show` or `open` starts the timer. Showing it again restarts the timer. |
| `separator` | A horizontal divider colored by `border_color`. |
| `toggle` | An alias for `checkbox`, with `checked`, `text`, and optional `bind`. |

Use `tooltip:"Explanation"` on a widget to show a short hint after the pointer
rests on it. Lists, trees, dropdowns, and radio groups accept item arrays from
variables. Replace them with `!widget | items:new_items |+|`. An empty array
has selection `0`. If replacing a tree with a differently shaped hierarchy,
provide its new `depths` in the same command.

Click a scroll frame or focus it with Tab to scroll using Up/Down or Home/End.
Lists and radio groups use those keys to move selection. Scrollbars support
track clicks and thumb dragging. Mouse-wheel input uses the Windows OBS wheel
backend. Scrollbars and keyboard navigation are available with supported pointer
and key input on other platforms.

```text
!ui | scroll | options | width:420,height:220,inset:10,layout:column,gap:8,align:stretch | {
    !ui | dropdown | quality | height:36,items:["Low","High"] |+|
    !ui | keybind | jump_key | height:36,text:"Jump",value:"SPACE" |+|
} |+|
!jump_key | submit | {
    !input | bind | jump | (event.key) |+|
} |+|
!quality | change | {
    !log | ("Selected "..event.text) |+|
} |+|
```

### Full-color UI images

```text
!ui | create | name:HUD,width:960,height:540 |+|
!ui | image | logo | file:"assets/logo.png",x:24,y:24,width:280,height:160,display:fit,filter:bilinear,tint:"#ffffff",opacity:1 |+|
!logo | reload |+|
```

Standard images currently use the Windows PNG/JPEG decoder in OBS and
standalone. `file:` accepts a quoted path or string variable relative to the
program's asset base. A nonempty file takes precedence over `sprite:`;
assigning a new `sprite:` clears the current file selection.

| Attribute | Values | Behavior |
| --- | --- | --- |
| `display` | `fit`, `fill`, `stretch`, `original` | Fit (default) centers with preserved aspect ratio; Fill crops to the widget; Stretch fills both axes; Original centers at source pixel size and clips. |
| `filter` | `bilinear`, `nearest` | Bilinear is the default; nearest preserves pixel edges. |
| `tint` | Quoted `#RRGGBB` | Multiplies image color; default white. |
| `opacity` | 0–1 | Multiplies image alpha; default 1. Disabled images additionally use 45% alpha. |
| `slice_left`, `slice_right`, `slice_top`, `slice_bottom` | Nonnegative integers | Source-pixel borders for nine-slice scaling; default zero. Opposing borders must fit the source. Borders shrink proportionally for smaller destinations. |

`!ui | reload | logo |+|` and `!logo | reload |+|` reload the standard image,
including other widgets sharing the file. A failed reload retains the current
image. Images obey nested frame/scroll clipping and responsive widget sizing.
PNG alpha uses source-over composition; transparent edges remain transparent
when bilinear filtering scales them.

Encoded files are limited to 64 MiB, dimensions to 8192 per side and 16
megapixels, and decoded resources to 128 MiB per program. Removing the last
widget releases its resource. UI/program cleanup releases all image resources.
Existing packed sprites remain supported on their existing platforms.

### Widget event listeners

Every control can have listeners. These forms are equivalent:

```text
!save_button | click | { !log | "Save clicked" |+| } |+|
!save_button | on | click | { !log | "Save clicked" |+| } |+|
-- Explicit forms, for a control named save_button:
!ui | on | save_button | click | { !log | "Save clicked" |+| } |+|
!ui | click | save_button | { !log | "Save clicked" |+| } |+|
```

| Event | When it runs |
| --- | --- |
| `mouse_enter`, `mouse_leave` | The pointer enters or leaves the topmost target. Labels can listen too; a label without pointer listeners allows pointer hits to pass through. |
| `press` | Left mouse button goes down on the control. |
| `release` | A captured left press is released, including outside the control. Losing OBS focus cancels capture. |
| `click` | Press and release finish on the same active control. Buttons/checkboxes also activate with Enter or Space. |
| `focus`, `blur` | Keyboard focus is gained or lost. Interactive controls and scroll frames can take focus. |
| `change` | The user changes a widget value. |
| `submit` | Enter confirms a text or number field, or a key picker captures a key. |
| `open`, `close` | A dropdown popup, modal, or toast opens or closes. |
| `scroll` | The user moves a scrollable widget. The event includes `offset` and `old_offset` in pixels. |
| `expand`, `collapse` | A tree branch changes state. The event includes its original `index` and caption as `text`. |
| `expired` | A toast reaches the end of its duration. |

`event` supplies `kind`, `name`, `value`, `text`, `checked` (1/0), pointer `x/y`
in the control's UI canvas coordinates, and `dt`. `change` also has `old_value`.
Text inputs and key pickers return strings. Checkboxes return 1/0, number fields,
sliders, and progress bars return numbers, and choice widgets return selection
indices. The choice caption is available as `event.text`. Callback
bodies share the normal script budget, can call functions and yield, and use
the scope captured when registered. Keep them short. One binding exists per
control/event; registering again replaces it. Busy callbacks coalesce pending
events to the latest record. Global labels are forbidden inside callback bodies.

Programmatic `set`, bound-variable changes, and style changes do not emit
`change`, which avoids feedback loops. The explicit `paste` action is an edit
and does emit `change`. Focus operations may emit `focus`/`blur`.

```text
!save_button | remove | click |+|  -- remove one listener, keep the widget
!save_button | clear |+|           -- clear this widget's listeners
!ui | remove | save_button | click |+| -- equivalent explicit form
!ui | clear | save_button |+|      -- equivalent explicit form
!events | clear | ui |+|           -- clear all UI listeners, keep controls
```

`clear` accepts an optional event name; use `remove | event_name` to remove a
particular listener. Both accept `all` to clear every listener on that widget.
They cancel matching active/pending callbacks as well as future
notifications. Unknown event names report an error without deleting a widget.
`!save_button | delete |+|` (or `!ui | delete | save_button |+|`) deletes the
control. `!ui | clear |+|` without a widget name clears the complete UI.

### Text editing, navigation, and reading state

Inputs provide click/drag selection, Shift+click/arrow selection, Home/End,
Backspace/Delete, Ctrl+A, Ctrl+C/X/V, a visible caret, and horizontal scrolling.
Editing/navigation keys repeat while held; button activation does not repeat.
Tab/Shift+Tab visit visible enabled controls in creation order. Focused tabs and
sliders accept Left/Right and Home/End. Password inputs display `*` and prevent
copy/cut; the actual string remains in the program's variable and getters.
Passwords are masked display, not encrypted application storage.

```text
!ui | focus | name |+|
!ui | paste | name |+|              -- uses the existing clipboard backend
!ui | copy | name |+|               -- copies the whole non-password field
!ui | blur |+|                      -- release keyboard focus
!ui | value | name | -> | entered |+|
!ui | get | name | -> | field_info |+|
!ui | state | -> | ui_info |+|
!ui | use | "OtherCanvas" |+|    -- select an existing UI canvas for new widgets
```

`value` returns only the control value. `get` returns a fresh record containing
`name`, `kind`, `text`, `value` where applicable, `checked`, absolute UI `x/y`,
`width`, `height`, effective `visible` and `enabled`, `focused`, and `hovered`.
Boolean state fields are numeric 1/0. `state` returns the focused/hovered control
names (or empty strings), `pointer_captured`, `keyboard_captured`, `error`, and the selected canvas `surface`, `width`, and `height`
(the latest clipboard error, or empty). Clipboard availability follows the
existing OS backend; failure retains the field value and is available in `error`.
All three getters also accept `into:variable` instead of the final arrow.

UI input shares the existing platform backends and preview/projector focus
rules. It does not open Interact automatically. Existing gameplay input handlers
and polling are not suppressed: use `ui_info.keyboard_captured` or
`pointer_captured` to gate gameplay controls while interacting with menus.
The engine samples on OBS ticks; a complete tap between samples can be missed.
IME support and clipboard availability are unchanged from the input/clipboard
backends.

### Updating and cleanup

```text
!play | text:"Continue",enabled:true |+|
!form | hide |+|
!form | show |+|
!form | delete |+|                  -- deletes descendants and their listeners
!ui | update |+|                    -- optional immediate drawing/publication
!ui | clear |+|                     -- remove all UI surfaces/controls/listeners
```

Rendering normally happens automatically at the end of an OBS script tick.
Direct attribute updates (and legacy `set`) accept the control's editable fields; `bind`, `parent`, `tabs`, `tab`,
and `items` are creation-only. Stop-all, Execute/restart, fatal main-program
errors, script unload, and OBS scripting shutdown release UI controls, listeners,
captures, and owned pixel buffers. Renderer sources follow the existing engine
source lifecycle; UI cleanup does not remove unrelated scene sources.

## Input and timing

The engine can poll keyboard, mouse buttons, pointer position, and focus directly. A key's `down`, `pressed`, and `released` values are numeric `1` or `0`; `pressed` is a one-poll edge, so poll every frame when you need it.

```text
!label | frame |+|
!input | key | W | w_down | w_pressed | w_released |+|
!input | mouse | left | left_down | left_pressed |+|
!input | pointer | mouse_x | mouse_y | inside |+|
!input | wheel | wheel_steps |+|
!input | focus | focused |+|
!wait | frame |+|
!jump | frame |+|
```

Use `!input | snapshot | controls | W | A | S | D | UP | MOUSE_LEFT |+|` to get one table with `focused`, `mouse_inside`, `x`, `y`, `interaction_source`, and each requested key's `KEY`, `KEY_pressed`, and `KEY_released` fields. `!input | viewport | View |+|` binds native pointer polling to that renderer: `x` and `y` then account for scaling and padding in its Interact preview, and `interaction_source` names `View` while the pointer is inside. Without a viewport binding, the Windows fallback reports main OBS window client coordinates. `!input | keys | controls | W | A | S | D |+|` samples keyboard and focus without a pointer check. Key names are normalized (for example `W`, `UP`, `ENTER`, `MOUSE_LEFT`); unknown names raise an error. A freshly focused key that was already held is blocked until released, so it does not cause a surprise press.

After a mouse button is first requested, the engine samples that button on each
OBS tick while the program is active. A press/release observed between script
snapshots is retained until that button is read, even if script work spans several
ticks. A snapshot can therefore return `MOUSE_LEFT:0`, `MOUSE_LEFT_pressed:1` and
`MOUSE_LEFT_released:1` together for a completed click. Continuous button state
keeps its existing meaning. This coalesces at most one press and one release per
button; it is not a complete OS event queue and cannot recover taps entirely
between OBS samples. Keyboard polling is unchanged.

Mouse snapshot entries also include `MOUSE_LEFT_pressed_inside`,
`MOUSE_LEFT_pressed_x`, and `MOUSE_LEFT_pressed_y` (and the corresponding names
for other requested mouse buttons). When `pressed_inside` is `1`, these are the
original canvas coordinates of the press; otherwise coordinates are `-1`.
Use them for button hit testing if the pointer could move before the script
handles a click; `x/y` remain the current pointer position for hover. Pending
clicks are discarded on focus loss or replacement of their target window, and
on Stop/Execute. On Windows, a fresh mouse click that focuses the preview or
projector is accepted when the button was previously observed up. A button
already held outside remains blocked until released.

### Named input actions and rebinding

Give a gameplay action a name, then use that name instead of repeating its
physical keys in game logic. Existing key polling and key listeners still work.

On Windows, add XInput controller buttons and digital stick directions to the
same bindings. `!input | bind | jump | SPACE | PAD_A |+|` accepts either control.
Use `PAD_DPAD_UP`, `PAD_LY_UP`, `PAD_RT` and the other matching button, stick,
and trigger names. `PAD2_`, `PAD3_`, and `PAD4_` select the other controller slots.

```text
!var | jumps | 0 |+|
!input | bind | jump | SPACE | W |+|
!input | action | jump | press | {
    !var | jumps | jumps+1 |+|
} |+|
!input | action | jump | release | { !log | "Jump released" |+| } |+|
!input | action | jump | hold | { !log | event.dt |+| } |+|

-- Replace the keys; the same listeners now respond to J or Numpad 1.
!input | bind | jump | J | NUMPAD1 |+|
```

| Form | Meaning |
| --- | --- |
| `!input \| bind \| jump \| SPACE \| W` | Create or replace `jump` with one or more alternative keys. Key aliases are normalized and duplicates removed. |
| `!input \| action \| jump \| press/release/hold \| { ... }` | Register one listener for that action/event. Choose one event word. The usual `pressed`, `released`, and `held` aliases also work. |
| `!input \| action \| jump \| -> \| state` | Poll a detached record with `action`, `key`, `down`, `pressed`, `released`, and `focused`. The positional form `action \| jump \| state` also works. |
| `!input \| bindings \| jump \| -> \| keys` | Read a detached, 1-based array of normalized key names. `bindings \| jump \| keys` also works. |
| `!input \| action \| jump \| remove \| press` | Remove only this action's press listener and its active/pending invocation. Omit the final event word to remove all listeners for this action. Keep its key bindings. |
| `!input \| unbind \| jump` | Remove this action's definition, listeners, and active/pending callbacks. Other actions and raw key listeners remain. |

End each form with `|+|`. The definition's name introduces an identifier:
letters, digits, underscores, and hyphens, starting with a letter or underscore.
Names are case-sensitive; `all` is reserved. An existing action identifier wins
over a same-named variable when selecting the action. Otherwise selectors and
key arguments may read string variables, or use quoted literals. Define an
action before registering its listeners or polling it. Definitions belong to
the running program, including definitions made inside a function.

Alternative keys mean **OR**, not a key chord: the action presses when its first
eligible key goes down and releases when its last eligible key goes up. Pressing
or releasing another bound key while one remains down does not repeat these
edges. Hold runs once per OBS tick, not once per key. Keyboard and mouse-button
keys, including numpad keys, are supported; controller axes and modifier chords
are not part of this action API.

Action callbacks receive the usual input-event fields plus `event.action`.
`event.key` identifies the first active key in binding order, or the most
recent active key on release. Callback `event.dt`, yielding, coalescing, scope,
and execution-budget rules match ordinary key listeners. Action listeners share
the tick's physical input sample with ordinary listeners; registering several
listeners for one action does not poll its keys separately for each listener.

Polling has an independent per-action history. It does not consume listener
edges or raw key polling edges. Poll each frame when edges matter; keyboard taps
between samples can still be missed. Mouse actions require the pointer inside
the current input preview/viewport, using the existing coordinate and focus
rules. Actions do not consume UI clicks or prevent another listener from using
the same key. Bind game actions appropriately when text fields or menus are active.

A key already held when binding, registering the first listener, or regaining
focus is blocked until released. Blocked keys do not count toward action `down`
or generate action releases. Focus loss releases an active action once.
Rebinding validates the full key list before replacing it, cancels that action's
active/pending callbacks, resets its polling/listener states, and does not emit a
synthetic release. Listeners remain registered with their original captured
scope. Release any held new keys before testing the replacement.

`!input | clear | all` and `!events | clear | input` remove both raw-key and
action listeners, retaining definitions for later use. `!events | clear | all`
also retains definitions. Stop All, Execute/restart, and unload discard the
action definitions as well. Without action listeners there is no background
action polling; a direct action read samples its own keys on demand.

### Input event handlers

Register a handler once to respond to a key without writing a frame loop.
Existing polling commands and `!onpress` remain available.

```text
!var | jumps | 0 |+|
!var | position_x | 0 |+|

!input | press | SPACE | {
    !var | jumps | jumps+1 |+|
    !log | "Jump pressed" |+|
} |+|

!input | release | SPACE | {
    !log | "Jump released" |+|
} |+|

!input | hold | D | {
    !var | position_x | position_x+180*event.dt |+|
} |+|
```

The program can end after registration: handlers stay active until removed,
`!stop | all`, Execute/restart, or script unload. No label, jump, wait, OBS hotkey
binding, additional library, or manual frame loop is required for registration.
Handler bodies require `{ ... }`. They may call ordinary `!function_name`
functions, use conditionals, update existing variables, draw, and return early
with `!return`. Global labels are forbidden inside handlers, including nested
bodies; an external jump cannot enter a handler.

| Action | When the body runs |
| --- | --- |
| `press` | Once on a released-to-held transition |
| `release` | Once on a held-to-released transition, including loss of input focus |
| `hold` | Each OBS tick while held, subject to the shared execution budget |

`pressed`, `released`, and `held` are aliases. All supported input key names work,
including `W`, `ENTER`, `NUMPAD1`, and `MOUSE_LEFT`. Mouse-button handlers use the
existing preview/viewport pointer bounds and require the pointer to be inside.
Handlers retain access to the variables and selected sources at registration;
new `local` variables belong to that callback invocation. Declare shared state
before registering if callbacks should update it.

Each callback has its own `event` record:

| Field | Value |
| --- | --- |
| `key`, `kind` | Normalized key and `press`, `release`, or `hold` |
| `dt` | Elapsed OBS tick seconds; pending hold updates accumulate this time |
| `down`, `pressed`, `released`, `focused` | Numeric `1` or `0` |
| `x`, `y`, `mouse_inside` | Pointer coordinates and inside flag for mouse-button handlers; keyboard-only handlers skip pointer sampling |

The callback's `tick` also equals `event.dt`. These are cooperative callbacks on
the main thread, so rendering/source commands are allowed. They share the normal
script budget and may yield with `!wait`. Each key/action has one active body
and at most one pending invocation; repeated triggers while busy are coalesced
into that pending invocation. A released key cancels an unstarted pending hold.
Keep handlers short for prompt input. Different handlers may interleave when
they yield; the language does not guarantee a cross-handler execution order.

Registering the same normalized key/action again replaces its previous handler
and cancels its active/pending callback. Other key/actions keep their handlers.

```text
!input | remove | SPACE | press |+| -- remove only Space's press handler
!input | remove | SPACE |+|         -- remove all Space handlers
!input | clear | all |+|            -- clear this program's input handlers
```

`off` does not unregister `!onpress` hotkeys or disable polling. A fatal callback
error reports its body line and aborts the program, including its other input
handlers and tasks. This is the same fatal policy as the main program.

Events use the same platform input backends and focus rules as polling. The
engine samples once per OBS tick; this is not an operating-system keyboard hook,
and a complete press/release between samples may be missed. A key already held
when registered or when focus returns cannot trigger press/hold until released.
Polling and events keep independent histories, so sampling with `!input | key`
or `snapshot` does not consume the handler's press/release transition.

### Pointer, wheel, text, and focus events

These block forms are available alongside their polling forms:

```text
!input | move | {
    !log | ("Pointer: "..event.x..", "..event.y) |+|
} |+|
!input | wheel | {
    !var | zoom | zoom+event.delta |+|
} |+|
!input | text | {
    !var | player_name | player_name..event.text |+|
} |+|
!input | focus | gained | { !log | "Focus gained" |+| } |+|
!input | focus | lost | { !log | "Focus lost" |+| } |+|
```

Declare `zoom` and `player_name` before these handlers. `move` also accepts
`pointer_move` and `mouse_move`. It supplies `x,y,dx,dy` in the same coordinate
system as pointer polling, and fires only while focused and inside. The first
sample after registration, focus regain, or pointer re-entry establishes a
baseline and produces no jump. Wheel events supply signed `delta`; text events
supply `text`, including `\b` for Backspace where supported. The script still
owns text-field focus and editing. Focus accepts `gain/gained` and `lose/lost`.
Each event also has `kind`, `key`, `dt`, `focused`, and `mouse_inside`.

Pending pointer updates combine movement deltas, wheel updates add deltas,
and text updates concatenate text. Other input events keep the latest pending
invocation. Polling and handlers can both read wheel/text in the same tick;
the optional legacy copy is discarded on the next event tick if unread, so an
event-only program does not accumulate unused polling data. Continue reading
polling streams once per frame when combining the forms. Existing platform
limitations for wheel and text input still apply.

Use `!input | remove | move/wheel/text |+|` (choose one action), or
`!input | remove | focus | lost |+|` to remove one focus direction.
`!input | clear | all |+|` removes input handlers only; worker, connection, and
other registered event handlers remain active.

### Pointer control and platform support

`!input | recenter | -> | cursor |+|` moves the pointer once to the center of
the focused, bound preview or viewport on Windows or macOS. The positional output form
`!input | recenter | cursor |+|` and the form without an output are also valid.
The returned record contains `supported` (0/1), `warped` (0/1), and `x,y` in
source pixels. `warped:1` means those coordinates are the new center; otherwise
they are the sampled pointer coordinates. No warp occurs when OBS is unfocused,
the pointer is outside the preview, or no preview/viewport is bound. Native
recentering is unavailable on Linux and in renderer Interact callbacks;
check `warped` and provide a fallback. This does not hide the system pointer.

For a centered mouse-look mode, sample input, calculate movement from the last
center to the sampled pointer, call `recenter`, then remember its returned center
for the next sample. Skip the initial movement after activating/focusing the view.
Only call it while gameplay has control. Each call moves the cursor once;
stopping the calls leaves the cursor free.

On Windows or macOS, `!input | preview |+|` maps the pointer to the OBS main
scene preview or focused **Preview Projector**. Its `x` and `y` are scene canvas
coordinates, and `interaction_source` is `ScenePreview` while inside. Window,
Canvas, Output, and manual preview scaling, scrolling, and projector letterboxing
are detected automatically. UI widgets use the same mapping.

Input can briefly read zero after startup or resizing while the view becomes
ready. Use `!input | status` to check readiness and errors. On older Windows OBS
versions, **Scale to Window** provides fallback mapping. `preview` and
`viewport` replace each other when called again.

On Windows, use `!input | preview | focus |+|` to bind the preview and request keyboard focus for it on OBS's UI thread. This is useful at game startup or after a click inside the game: otherwise a previously selected zoom dropdown or source list can still react to the game's arrow keys. The request is asynchronous and does not bring OBS in front of another application. A focused Preview Projector keeps its focus. This does not disable OBS shortcuts or consume keys; keep game renderer scene items locked if arrow keys should not nudge them in OBS.

`!projector | fullscreen | monitor:0 |+|` opens OBS's current Preview Projector fullscreen on monitor index 0. The monitor attribute is optional and defaults to 0; use `monitor:1` for the next display. The projector follows OBS's current preview scene. Esc closes the projector window and returns to the main OBS preview; OBS stays open. To bind a key in a frame loop, include `F` in an input snapshot, then call `!if | keys.F_pressed == 1 { !projector | fullscreen | monitor:0 |+| } |+|`. On Windows and macOS, the command queues the request for OBS's UI thread and returns immediately; the window appears when that thread processes it. It also binds focused keyboard and scene-relative mouse input to the Preview Projector, so movement and mouse controls continue there without a separate `!input | preview` call. A Preview Projector opened through OBS's own menu is bound automatically when it gains focus. Pressing F while that projector already has focus does not open another.

To keep Esc for a game's pause/menu action, opt in to projector key controls:

```text
!var | leave_fullscreen | "F11" |+|
!projector | controls | escape:game,exit_key:leave_fullscreen |+|
!input | press | F | { !projector | fullscreen | monitor:0 |+| } |+|
!input | press | ESCAPE | { !log | "Esc reached the game" |+| } |+|
```

On **Windows OBS**, `escape:game` prevents Preview Projectors from closing on
Esc; the engine can still poll Esc or deliver its input handler. `exit_key:F11`
closes the projector instead. The key can be a literal keyboard key or a variable
containing its name. Defaults for `controls` are `escape:game,exit_key:F11`.
`escape:default` restores OBS's Esc behavior; `exit_key:none` removes the custom
exit key. Use both to return to the original controls:

```text
!projector | controls | escape:default,exit_key:none |+|
```

`!projector | close |+|` queues closure of the **focused Preview Projector**; it
does nothing when another window has focus. It never closes OBS or its main
preview. Programmers can call it from their own input handlers. Projector key
controls are independent of `!input | preview_menu`, affect only this OBS
instance's Preview Projectors while the program runs, and restore on program
completion, Stop, Execute, engine reload, and shutdown. Main-preview keyboard
behavior remains unchanged. No extra file is installed. `controls` and `close`
currently report an unsupported error on macOS/Linux; `fullscreen` retains its
existing behavior there.

To run script logic before closing, set `exit_key:none` and bind your own input
handler instead, for example `!input | press | F10 | { !projector | close |+| } |+|`.

For games that use right-button drag over OBS's preview or a **Preview Projector**, call `!input | preview_menu | block |+|` after `!input | preview |+|`. On Windows, it temporarily prevents those views' right-click menus while direct mouse polling remains available. `!input | preview_menu | allow |+|` restores the original behavior. The engine also restores it when the program stops, when Execute starts a new program, and when the engine reloads. The main preview uses OBS's bundled Qt 6 widget library; Preview Projector uses a temporary Windows window subclass because OBS opens its menu directly on right-button press. Other OBS controls and non-preview projectors retain their menus. No additional file is installed. Other operating systems report an unsupported input error for `block`.

`!input | wheel | wheel_steps |+|` reads relative mouse-wheel movement while OBS has focus and the pointer is inside its main scene preview or focused Preview Projector after `!input | preview |+|`. Positive values mean wheel up; negative values mean wheel down; `0` means no new movement. Fractional values are possible on high-resolution wheels. Read it once per frame: each read consumes the accumulated movement. Wheel polling is not yet implemented on Linux or macOS, where this command returns `0`.

Direct input requires a focused OBS window. Windows and macOS support the main
preview and Preview Projector; Linux direct polling requires X11.
`!input | viewport | View |+|` can bind an existing source Interact window.
`!onpress | HotkeyName | pressed_label | optional_released_label |+|` registers
an OBS hotkey that the user assigns in **OBS Settings → Hotkeys**.

### macOS input

Enable **OBS** under **System Settings → Privacy & Security → Input Monitoring**
when permission is denied, then restart OBS if macOS requests it. The engine
checks permission without automatically opening a permission dialog. See
[Apple's Input Monitoring instructions](https://support.apple.com/en-ca/guide/mac-help/mchl4cedafb6/mac).
Accessibility and Screen Recording access are not requested by this backend.

```text
!input | preview |+|
!input | status | -> | diagnostic |+|
!log | ("Backend: "..diagnostic.backend..", permission: "..diagnostic.permission..", error: "..diagnostic.error) |+|
```

`status` returns `platform`, `backend` (`quartz`, `win32`, `x11`, `interact`, or
`unsupported`), `available` (0/1), `permission` (`granted`, `denied`, or
`not_required`), `ready` (0/1), and `error`. On macOS, `available` describes the
input availability; `ready` indicates whether pointer mapping is ready.
A value of `ready:0` during startup is normal. Keys may work even when preview
pointer mapping is unavailable; inspect `error`.

The main preview requires OBS with Qt 6 metadata support. Window/Canvas/Output
and manual zoom, scroll position, Retina backing scale, negative monitor
coordinates, and Preview Projector letterboxing are accounted for. Input stops
when another application or an unrelated OBS dialog has focus. During focus
changes, input may briefly read zero.

macOS keyboard polling includes both Shift/Control/Option/Command keys, the
number pad, and both Enter keys. `ALT` means Option; `META`, `CMD`, and `COMMAND`
mean Command. Text fallback uses a US key layout, one character per key press;
it does not provide international layout translation, key repeat, or IME
composition. Wheel polling, preview-menu suppression, projector key overrides,
and automatic preview focus remain unavailable on macOS.

| Input action | Fields after action | Output |
| --- | --- | --- |
| `key` | `key_name \| down_var \| [pressed_var] \| [released_var]` | Numeric key state. |
| `mouse` | `left/right/middle/x1/x2 \| down_var \| [pressed_var] \| [released_var]` | Numeric button state. |
| `pointer` | `x_var \| y_var \| inside_var` | Renderer-local pointer position and inside flag; outside positions are `-1`. |
| `wheel` | `steps_var` | Relative wheel steps on Windows while the pointer is inside the main scene preview or focused Preview Projector. |
| `focus` | `focused_var` | Numeric focus flag. |
| `status` | `output_var` or `->` output | Platform/backend availability, permission state, geometry readiness, and diagnostic error. |
| `snapshot` | `table_var \| key_name...` | One table with focus, pointer, and requested key/button states. |
| `keys` | `table_var \| key_name...` | Focus and keyboard states without pointer polling. Mouse keys are rejected. |
| `viewport` | `renderer_source_name` | Map native mouse coordinates in that source's Interact preview to renderer pixels. |
| `preview` | optional `focus` | On Windows/macOS, map mouse coordinates in the main scene preview or focused Preview Projector to scene pixels. The optional `focus` request requires Windows; click the preview on macOS. |
| `recenter` | optional output variable, or `->` output | One focused pointer movement to the bound preview/viewport center; returns `supported`, `warped`, `x`, `y`. |
| `preview_menu` | `block` or `allow` | On Windows, suppress or restore right-click menus in the main preview and Preview Projector for a running game. |
| `text` | `output_var` | Text typed since the previous read; backspace is returned as `\b`. Empty string means no new text. |

Accepted key names are `A`–`Z`, `0`–`9`, `NUMPAD0`–`NUMPAD9`, `NUMPAD_DECIMAL`, `NUMPAD_ADD`, `NUMPAD_SUBTRACT`, `NUMPAD_MULTIPLY`, `NUMPAD_DIVIDE`, `NUMPAD_SEPARATOR`, `F1`–`F12`, `UP`, `DOWN`, `LEFT`, `RIGHT`, `HOME`, `END`, `DELETE`, `ENTER`, `SPACE`, `ESCAPE`, `TAB`, `BACKSPACE`, `SHIFT`, `CTRL`, `ALT`, `META`, `MOUSE_LEFT`, `MOUSE_RIGHT`, `MOUSE_MIDDLE`, `MOUSE_X1`, and `MOUSE_X2`. Aliases include `RETURN`, `ESC`, `CONTROL`, `CMD`/`COMMAND` (for `META`), `DEL` (for `DELETE`), `MOUSE1`–`MOUSE3`, `KP_0`–`KP_9`, and `NUMPAD_0`–`NUMPAD_9`. `ENTER` accepts either Enter key; `KP_ENTER` and `NUMPAD_ENTER` are aliases for it. Number-row keys and named keypad digits remain separate when polling.

```text
!input | keys | controls | NUMPAD1 | NUMPAD_DECIMAL | ENTER |+|
!if | controls.NUMPAD1_pressed == 1 { !log | "Keypad 1 pressed" |+| } |+|
!input | text | typed |+|
```

Text input accepts keypad digits, decimal point, and `+ - * /` (plus a keypad separator where provided). On Windows, turn **Num Lock on** to type digits; Num Lock off retains the operating system's navigation behavior. The Linux X11 fallback uses XKB to distinguish numeric text from keypad navigation with Num Lock/Shift. Keypad Enter submits through `ENTER` rather than inserting a character. These mappings follow [Windows virtual-key codes](https://learn.microsoft.com/en-us/windows/win32/inputdev/virtual-key-codes) and [X11 keyboard symbol lookup](https://www.x.org/releases/current/doc/libX11/XKB/xkblib.html).

For naming parts or files, call `!input | text | typed |+|` once per frame and append `typed` to your editor's own text field. The command returns printable UTF-8 from OBS interaction events where available. Its Windows, Linux/X11, and macOS polling fallback supports US keyboard letters, numbers, spaces, common punctuation, Shift, and Backspace, one character per key press; it does not implement key repeat or full IME text composition. Control/Alt combinations are ignored, as are Command combinations on macOS. The script decides how to handle `\b`, Enter, and on-screen focus. On Linux/X11 and macOS, keep the supported OBS window focused; other Linux sessions still require a working Interact event path.

Standalone game windows also deliver printable UTF-8 text and committed IME text.
Text updates are consumed once per input context; held text keys can repeat.
Control/Alt/Meta shortcuts are excluded, while Backspace is available as `\b`
for scripts that manage their own text fields. UI input widgets manage their own
focus and editing behavior.

For music timing, `!media | Music | restart |+|` starts a media source, `!media_wait | Music | 12.5s |+|` waits until an **absolute** playhead position, and `!media_time | Music | playhead_ms |+|` reads the current position. Absolute cues avoid drift from chains of relative waits. `!wait | frame` yields until the next OBS tick and updates `tick`; `!wait | 500ms` waits for an elapsed wall-clock duration. Numeric milliseconds and existing time suffixes remain supported. Drawing code should normally use `frame`, then multiply speed by `tick`.

## Runtime diagnostics

```text
!runtime | stats | -> | usage |+|
!log | ("Running workers: "..usage.workers_running) |+|
```

The equivalent named form is `!runtime | stats | into:usage |+|`. This takes
a read-only snapshot and does not force garbage collection or release resources.
Sample periodically, rather than on every drawing command: object counting
visits the current object tables.

| Field | Meaning |
| --- | --- |
| `lua_kib` | Memory reported by Lua's collector in KiB for the current Lua VM. Includes scripts, tables and uncollected Lua allocations in that VM; excludes GPU memory, native worker Lua states, socket/kernel buffers and total OBS process memory. It is not per-program ownership or proof of a memory leak. |
| `workers_running` | This program's native jobs in starting/running phases, including work awaiting result delivery. |
| `workers_retained` | All native job records still owned by this program, including completed or cancelling records pending release. Not a cumulative completion counter. |
| `tasks`, `handlers` | Current cooperative tasks and registered block event handlers for this program. Legacy label watchers and OBS hotkeys are not counted as block handlers. |
| `worlds`, `objects` | All retained 3D worlds and their object records in this engine instance. Imported mesh parts are individual objects. Does not count GPU allocations or pixel canvas buffers. |
| `connections`, `peers` | Retained nonclosed connection endpoints and their current peer records in this program, across connection/network transports. Pending connections and failed endpoints can be included. |

Compare samples under similar conditions after warm-up. Lua memory may rise
between collections, and caches can grow initially before reaching steady use.
Combine these counters with worker/mesh stage timings and actual frame intervals.

### Completed tick timings

```text
!runtime | timings | -> | performance |+|
!log | ("Main commands: "..performance.main_ms.." ms") |+|
!runtime | timings | into : diagnostics.performance |+|
```

The query returns a detached snapshot of the **last completed active engine tick**,
so a command running mid-tick cannot mix unfinished and previous measurements.
Before the first completed tick, `ready` is 0 and the stage durations are zero.
The query does not start workers, force collection, or change the budget.
All `*_ms` values are elapsed wall time measured around CPU-side work, including
any waiting inside those calls. They are not OS process CPU usage or hardware
GPU execution time. Single commands/native uploads still cannot yield midway.

| Field | Meaning |
| --- | --- |
| `ready`, `ticks` | Numeric readiness flag and completed active tick count since Execute. |
| `tick_ms`, `budget_ms`, `budget_percent` | Measured tick duration, its configured budget, and duration/budget × 100. Percent can exceed 100. |
| `events_ms` | Input sampling, networking, observers, and event scheduling, excluding animation. |
| `animation_ms`, `async_ms`, `main_ms` | Automatic animation, cooperative tasks, and main commands. |
| `collision_ms`, `ui_ms`, `background_ms`, `cleanup_ms` | Collision work, UI rendering, deferred work, and end-of-program connection/input cleanup. |
| `worker_poll_ms`, `mesh_prepare_ms` | Detail **inside** `background_ms`; do not add them again to the tick total. Mesh publication/driver work can also occur in renderer callbacks outside this tick. |
| `mean_ms`, `min_ms`, `peak_ms` | Tick duration statistics since Execute. Hiding a diagnostic view does not reset them. |
| `interval_ms`, `obs_tick_fps` | OBS-provided tick interval and its reciprocal. This is **not** game animation or rendered FPS. |
| `job_count`, `jobs` | Current retained native jobs and copied records containing `name`, `state`, and their existing timing/byte metrics. These are not cumulative launch counters. |
| `mesh_count`, `meshes` | Pending mesh jobs across retained engine worlds, with `world`, `name`, and copied status fields. Completed jobs leave this list. |

The main stage durations (events, animation, async, main, collision, UI,
background, cleanup) divide the timed work. Instrumentation gaps and timer
rounding can prevent an exact sum matching `tick_ms`. Job/mesh records describe each
job's lifetime and can overlap these stages; do not add their totals to a tick.
Worker `launch_ms`, `startup_ms`, and `capture_ms` can overlap each other.
Upload timings measure CPU-side preparation/driver calls, not GPU execution.
Execute resets timing history. `!runtime | stats` additionally reports
`ui_surfaces` and `ui_surface` (the selected UI canvas name or an empty string).

A diagnostic UI can query `timings` every 250 ms and put its values into ordinary
labels. Update only its own controls. When creating an additional UI canvas,
remember `stats.ui_surface` and restore it with `!ui | use | canvas_name |+|`
so subsequent application controls stay on the intended canvas. Hiding a UI
retains its bounded canvas storage for reuse; Stop/Execute/unload release the
normal engine-owned UI resources. Measurements include the diagnostic UI's own
work.

## Event handlers

In addition to input, workers, connections, animation, mesh publication, variable
changes, and OBS-source collisions accept `{ ... }` callbacks. Registration
does not execute the body. The engine schedules callbacks on OBS ticks, without
a user frame loop. Existing polling commands, label callbacks, and `!await`
remain available.

Callbacks run cooperatively on the main thread under the shared script budget.
State observers sample on OBS ticks; several changes between samples can be
coalesced into one observed change.
OBS source changes and drawing are allowed; a callback does not create a native
thread. Variables and selected sources from registration remain accessible.
Declare shared variables first. `event` is local to each invocation, `event.dt`
and `tick` contain elapsed tick seconds, and `!return` exits that invocation.
Bodies may call user functions and yield. Keep them short for prompt delivery.
Global labels are forbidden inside event bodies, including nested bodies.
Errors report the body line and disable the failing binding.

### Worker results

```text
!var | total | 0 |+|
!worker | done | calculation | {
    !var | total | event.value |+|
} |+|
!worker | error | calculation | { !log | event.error |+| } |+|
!worker | cancelled | calculation | { !log | "Cancelled" |+| } |+|
!worker | (21*2) | -> | calculation |+|
```

Register before or after starting a job. The selector is its result variable
or legacy job name; field paths such as `jobs.terrain` also work for result
records. `done`, `error`, and `cancelled` match their terminal states;
`finished` matches any terminal state. The event has `name`, `state`, `value`,
`error`, and `status` (the result record). A finished job fires once per binding;
starting another job into the same variable rearms the handler. This does not
automatically release the job; the existing ownership/cleanup rules still apply.
For legacy job-name selectors, keep the job until its callback has observed the
result. Releasing a legacy job first removes the record that would be observed.

### Connection events

```text
!connection | connected | name:game | { !log | "Opponent joined" |+| } |+|
!connection | message | name:game | {
    !log | event.text |+|
    -- Structured messages are available in event.data.
} |+|
!connection | disconnected | name:game | { !log | "Opponent left" |+| } |+|
!connection | error | name:game | { !log | event.text |+| } |+|
```

Register before or after `host/join`. `connected` and `disconnected` are readable
aliases for the inbox's authenticated `join` and normal `leave` events. Connection
failures are `error` events. The callback receives the existing packet fields
`available,event,peer,address,text,data`, plus `kind,name,dt`. `!network` supports
the same forms for its endpoints; `!websocket` remains an alias of `!connection`.
`!connection` handlers only accept events from WebSocket endpoints.

Handlers and `receive` share one inbox: each packet goes to one consumer.
Messages for a binding stay queued while its previous callback runs. Unhandled
event types remain available to `receive`, and their relative order is preserved.
Do not also manually receive the same message type if its handler should process
every packet. Existing queue, admission, byte/rate, and transport security checks
still apply. Malformed structured data becomes an error event when read and is
never run as code. Unmatched queued messages are not decoded merely to look for
other event types. Registering handlers alone opens no socket.

### Mesh readiness and animation completion

```text
!world3d | prepared | terrain_mesh | { !log | "Mesh prepared" |+| } |+|
!world3d | ready | terrain_mesh | { !log | "Mesh uploaded to GPU" |+| } |+|
!world3d | error | terrain_mesh | { !log | event.error |+| } |+|
!world3d | cancelled | terrain_mesh | { !log | "Mesh cancelled" |+| } |+|
-- Start mesh/instances with async:true and into:terrain_mesh.

!animation | done | name:flash | { !log | "Sprite animation finished" |+| } |+|
!world3d | animation_done | name:Actor | { !log | event.clip |+| } |+|
```

Mesh selectors reference the `into` status record. `prepared` means CPU
preparation finished and publication was queued. `ready` additionally requires
`uploaded:1` after actual GPU upload; preparation alone never fires it. A hidden
or undrawn renderer may therefore delay `ready`. Events have `name,state,status`
and `error`; a fresh status record rearms the binding. Cancellation does not
produce a ready event.

Animation selectors are animation/model names. Sprite `done` fires when a
non-looping `draw` reaches its duration; the script still supplies draw time.
Drawing the final frame again does not repeat it. Drawing an earlier time rearms
it. Looping sequences do not fire `done`.
For imported 3D animation, `animation_done` fires after natural non-looping
completion **and publication of the final complete pose**. Pause, stop, and loop
wrapping do not count as completion. These events contain `name,clip,time,sequence`.
The selected 3D renderer is captured at registration. Completion handlers can
observe an already completed sequence once; register before playback to observe
only subsequent completions.

### Variable changes and collision blocks

```text
!var | health | 100 |+|
!change | health | {
    !log | ("Health: "..event.old_value.." -> "..event.value) |+|
} |+|
!change | health | < | 20 | { !log | "Low health" |+| } |+|

!collision | PlayerSource | WallSource | {
    !log | ("Hit "..event.other_name) |+|
} |+|
```

Change events fire when the selected value changes, not at registration. Optional
comparisons are checked after a change, using the new value. Supported operators
are `==`, `!=`, `~=`, `<`, `>`, `<=`, `>=`. The event contains `name,old_value,
new_value,value`; `new_value` and `value` are the same. Watch a specific field
such as `player.health` to observe table contents; watching a table itself
detects replacement, not every mutation. Different conditions on one variable
can coexist. Pending updates retain the earliest old value and newest new value.

Collision blocks use the existing **2D OBS-source bounds** collision system,
including its source/template groups. They do not subscribe to `!physics`'s 3D
contact list. The event contains `source,other,source_name,other_name,pair`;
`_collider` and `_collided_with` are also available. The colliding source is
selected for source commands in the callback. Persistent overlap fires once,
then rearms when the pair separates. Distinct contact pairs are queued in order;
repeated pending enters for one pair are coalesced while its callback is busy.
Existing label-based `!change` and `!collision` forms continue to work.

### Handler replacement and cleanup

One binding is kept for each family/selector/event (and each variable condition).
Registering that binding again replaces it and cancels its active/pending work.
Most non-network events keep one active and one coalesced pending callback.
Connection packets stay in their bounded inbox until their binding can run;
collision pairs have separate pending entries. Different callbacks may interleave
when they yield; no cross-handler execution order is guaranteed.

```text
!events | remove | worker | calculation | done |+|
!events | remove | connection | game | message |+|
!events | remove | world3d | terrain_mesh |+|
!events | remove | change | health |+|
!events | remove | collision | PlayerSource | WallSource |+|
!events | clear | collision |+|
!events | clear | all |+|
```

Families are `input`, `worker`, `connection`, `world3d`, `animation`, `change`,
`collision`, and `ui`. The selector and event kind are optional. Use normalized keys
and kinds in this general cleanup form (`join/leave` for connection aliases).
For a specific collision binding, supply its two source selectors instead.
`!input | remove` is a shortcut for removing input handlers. `!events | clear` removes
block handlers only, leaving older label listeners and OBS hotkeys unchanged.
`clear` and `remove` are equivalent cleanup actions here; the older `off` action
remains supported by both `!input` and `!events`.
Stopping all script work, Execute/restart, fatal main-program failure, and unload
clear all block handlers. Registered handlers keep the program alive after its
main statements end, including its open connections.

## Sources and OBS

`!use_sources` selects one or more **direct items in the active scene** by exact name. Subsequent source methods and movement/effect commands apply to that selection. Missing names produce an error containing the active scene name. An empty `!use_sources |+|` restores the original source selection. `!source` is the older alias.

```text
!use_sources | Player |+|
!pos | x:100,y:200 |+|
!rot | 15 |+|
!show |+|
!move | x:400,y:200 | 500ms | quad_out |+|
```

Source methods include `!pos`, `!scale`, `!rot`, `!align`, `!bounds`, `!size`, `!width`, `!height`, `!crop`, `!order`, `!top`, `!up`, `!down`, `!ground`, `!show`, `!hide`, `!text`, `!opacity`, `!style.color`, `!style.bg_color`, `!style.size`, `!style.face`, and `!rename`. These are methods of the selected OBS source, so not every method is meaningful for every source type. `!pos | x:...,y:... |+|` and similar dictionary calls allow comma-grouped fields. OBS scene coordinates can be much larger than pixel-buffer coordinates. For text sources, `!text | "HELLO" |+|` edits the OBS text source; `!canvas | text` draws the engine's small bitmap font instead.

| Source method group | What it changes |
| --- | --- |
| `pos`, `scale`, `rot`, `align`, `bounds`, `size`, `width`, `height`, `crop`, `transform` | Scene-item transform, dimensions, or crop. `pos`/`scale` use `x,y`; `size` accepts `width,height`; `crop` uses `left,right,top,bottom`. |
| `order`, `top`, `up`, `down`, `ground` | Layer order in the scene. |
| `show`, `hide`, `isHidden`, `bounding` | Visibility and bounds-related methods. Despite its name, the current `isHidden` wrapper returns OBS's **visible** flag; check it accordingly. |
| `text`, `rename` | OBS source text or name. |
| `opacity`, `style.color`, `style.bg_color`, `style.bg_opacity`, `style.opacity`, `style.size`, `style.face` | Color-filter or text-source styling. |
| `style.grad.enable`, `style.grad.disable`, `style.grad.dir`, `style.grad.color`, `style.grad.opacity` | Text-source gradient settings. |

Some styling methods rely on source-specific OBS settings and may have no visible effect on other source types. For animations across several scene items, select several names with one `!use_sources` call; a compatible method is then applied to each.

`!renderer | create` is the exception to manual source setup for graphics: it creates a named direct renderer item if absent and checks its type if present. Other OBS sources used by name must already exist unless a script explicitly clones/creates them through supported operations.

### Creating and playing sounds

Create a reusable OBS media source from an audio file, then play it by name:

```text
!sound | create | name:ClickSound,file:"audio/click.wav",volume:0.5,monitor:true |+|
!sound | ClickSound | play |+|
!sound | ClickSound | volume | 0.25 |+|
!sound | ClickSound | stop |+|
!sound | delete | ClickSound |+|
```

Creation accepts `name`, `file`, optional `volume` (0–1, default 0.5),
`monitor` (boolean, default false), and `loop` (boolean, default false), grouped
or separated by pipes. Relative
file paths follow the main program directory in File output mode and the engine
directory in Text/Input mode. The file must exist. OBS's bundled media source
decodes the audio; no additional library is installed.

Use `!sound | SoundName | resume |+|` after pausing. Configure looping for an
engine-created sound with `!sound | SoundName | loop | true |+|`.

The Windows standalone player supports mono and stereo PCM or 32-bit float
WAVs. It also accepts `pitch` from `0.25` to `4` on creation and as an action.
For spatial volume and stereo position, pass a listener-relative position.

```text
!sound | create | name:Bell,file:"audio/bell.wav",volume:0.6,pitch:1.2 |+|
!sound | Bell | spatial | {x:-3,y:0,z:1,range:20} |+|
!sound | Bell | play |+|
!sound | Bell | pitch | 0.9 |+|
```

`spatial` also accepts `source:"ObjectName"`. It measures the object's
position relative to the 3D camera. Supply `listener:"ObjectName"` to use
another object's position and orientation. Call the command again as the
source or listener moves. The optional `near` distance keeps the sound at
full volume until attenuation starts. `range` is the distance at which
the sound becomes silent. OBS playback applies stereo balance and volume to
a sound created by the running program. Standalone applies stereo panning
and gain to its WAV voice.

```text
!sound | Bell | spatial | {source:"BellModel",near:1,range:20} |+|
```

`monitor:true` sends sound to OBS's configured monitoring device **and** stream/
recording output. Configure that device in OBS audio settings. `monitor:false`
sends it to output without local monitoring. Avoid capturing the monitoring
device again through Desktop Audio if that would duplicate the sound.

Creation adds an audio media-source item to the active scene, initially stopped.
`play` restarts the clip; replaying the same source interrupts its previous clip.
Separate sources can overlap. Repeating creation with the same name and audio
file reuses the source; a different type or file is rejected. Saved media
sources already in the scene are borrowed without replacing their settings or
scene items. Playback volume and monitoring are temporarily applied and restored
on cleanup. `delete` releases this program's sound record, removing only scene
items it created. Stop All, Execute, and engine unload stop sounds and release
their scene-item and source references. Existing sound-source
play/pause/stop/volume calls remain supported.

## Tasks and workers

Two kinds of concurrent-looking work are available:

| Kind | Syntax | What runs where |
| --- | --- | --- |
| Cooperative task | `!start_task \| label_or_{block} \|+\|` or `!start_independent_task \| label_or_{block} \| -> \| task_name \|+\|` | Commands are scheduled across OBS ticks on the script/main thread. They may read or change OBS sources. The independent form starts with a new context and no selected source. |
| Native worker | `!worker \| (expression) \| result_name \|+\|`, `!worker \| { ... } \| result_name \|+\|`, or `!worker \| computation_label \| result_name \|+\|` | A computation runs on a separate native thread. It gets copied data and cannot manipulate OBS sources. |

`!await | task_name |+|` waits for a cooperative task; `!await | (condition) |+|` waits for a condition. `!stop | task_name |+|` cancels matching tasks; `!stop | all |+|` stops script work and native workers. The older `!run` and `!spawn` are aliases for the two cooperative forms. `!attach` starts a task bound to a source. These are **not** native threads.

A native worker writes a result table to `result_name`; check `result_name.state` for `running`, `done`, `error`, or cancellation before using its value. Work is bounded and its input is copied. `!worker | read | job | result_table |+|` takes a nonblocking snapshot of a legacy `start` job. Use `cancel`, `release`, or the scoped cleanup commands below to manage jobs. Built-in legacy computations include `sum` and grid `path`. OBS operations belong on the main thread.

### Returning copied data from workers

The script form's `!return` accepts a finite number, string, boolean, or table.
Tables may contain nested lists and records with string or integer keys and
these same value types. Define a table with `!var`, fill it with worker commands,
then return its variable name. `job.value` contains the copied result after
`job.state` becomes `"done"`.

```text
!var | samples | [2,3,4] |+|
!worker | {
    !var | table result | [] |+|
    !var | i | 1 |+|
    !label | next_sample |+|
    !array.push | result | samples[i]*samples[i] |+|
    !var | i | i+1 |+|
    !if | i<=3 | next_sample |+|
    !return | result |+|
} | -> | squares |+|
!await | (squares.state!="running") |+|
!if | squares.state=="done" {
    !var | squared_values | squares.value |+|
} |+|
!worker | release | squares |+|
```

Inputs are copied at launch; only root variables referenced by the reachable
worker expressions are included. Unrelated large scene tables are not copied.
The worker cannot call main-script functions or read later changes to its inputs.
Returned data is copied back as values, never executed as commands.
Changing a returned table cannot alter the worker's former input or another job.

Workers can also write fields and indexed entries in their **copied tables**:

```text
!var | objects | [{x:2,y:0},{x:4,y:0}] |+|
!worker | {
    !var | index | 2 |+|
    !var | objects[index].x | objects[index].x+10 |+|
    !var | result | {} |+|
    !var | result.objects | objects |+|
    !var | result.count | 2 |+|
    !return | result |+|
} | -> | movement |+|
!await | (movement.state!="running") |+|
!if | movement.state=="done" {
    !var | objects | movement.value.objects |+|
} |+|
!worker | release | movement |+|
```

`!var | record.field | value`, `!var | list[index] | value`, and nested paths
such as `objects[indices[i]].x` work inside worker blocks and computation labels.
`!array.push` also accepts nested destinations:

```text
!var | units | [{orders:[]}] |+|
!worker | {
    !array.push | units[1].orders | 42 |+|
    !return | units |+|
} | -> | queued |+|
```

Every intermediate table must already exist; create one with `!var | name | {}`
or `!var | record.child | {}` before writing its children. Dot fields use literal
field names. Bracket keys use the worker's arithmetic expressions and must return
a string or finite integer. Paths allow up to 16 levels. An existing table used
only as a nested assignment or append destination is still copied at launch.
These writes affect only that
worker's isolated data; they never change the caller's variables automatically.
The worker's built-in `math` table is read-only, including through aliases.
Missing intermediate tables or invalid runtime keys fail the job with
`state:"error"`; inspect `job.error`. Existing worker arithmetic, command,
instruction and copied-data limits still apply.

Inputs allow at most 6 nested table levels, 524288 inspected values/keys, and
4 MiB of serialized worker payload. Large inputs can delay the launch command.
Each launch reads fresh values from the visible scope.

Results permit at most 16 nested table levels and 4 MiB of encoded data per
script job. Cycles, functions, unsupported keys, and non-finite numbers fail the
job with `state:"error"`; inspect `job.error`. Cancellation is checked during
computation and large result encoding. Large results also take main-thread time
to decode, so divide work into manageable jobs when responsiveness matters.

Workers receive copied inputs from the scope visible when they start. Changes
to the caller's variables after launch do not change a running job's inputs.
A later launch reads the current values again. Each job has independent local
variables and results.

Large inputs and returned tables take time to transfer. Divide work into
manageable jobs and use `!await` or `!wait | frame` while waiting. Results are
available only when their complete value has been delivered; check `state`
before reading them.

### Worker job references

Use a worker's result variable to act on that job.

```text
!worker | (6 * 7) | -> | job |+|
!job | read | -> | report |+|
!job | cancel |+|
!job | release |+|
```

`read` returns the current status, so check its `state` before using the
result. For an existing named job, use `!worker | name:job_name | -> | job`.
A reference expires when the job is released or replaced. The result table
retains any values already delivered to it.

### Repeating a worker start

Reaching the same worker start command again, such as through `!jump`, uses
the job name to decide what to do:

| Existing job with that name | Behavior |
| --- | --- |
| Running, including cancellation still in progress | Skip the repeated start without an error or a wait. Keep the original job, copied inputs, and live result table. The short form binds that same result table in the current caller's scope. |
| Done, failed, or cancelled | Start a fresh computation with the current inputs. The short form assigns a new result table with `state:"running"`. |
| No job, or previously released | Start a new job. |

This applies to expression, block, and computation-label forms, with either
positional or `->` destinations, and to `!worker | start`. It does not queue
another run. New inputs supplied during an active job are ignored; reach the
start command after completion to use updated inputs. Completion is recognized
when the engine polls the worker; a repeat before that poll is still skipped.
Different job names remain independent, subject to the worker limits.

`read`, `cancel`, `release`, and `clear` retain their normal behavior. To inspect
a result without starting another computation:

```text
!worker | read | calculation | -> | result |+|
```

### Worker ownership and cleanup

Each newly launched job belongs to the execution scope that created it:

- Each function invocation has a separate owner, including recursive or repeated
  calls to the same function.
- Each cooperative task has its own owner. A function called by that task has
  a separate invocation owner.
- Synchronous loop blocks inherit their caller's owner; a function invoked
  inside such a block gets its own owner.
- Commands in the main program belong to the main execution scope.

```text
!worker | clear | scope |+|    -- stop and remove this owner's jobs
!worker | clear | program |+|  -- stop and remove every job in this program
!worker | release | calculation |+| -- cancel/discard one named job
```

`clear | scope` affects only directly owned jobs, including finished results
retained for that owner. It does not affect a parent, child function, sibling
invocation, or separate task. `clear | program` affects every owner in the
current program. `clear | all` and `stop_all` remain program-wide compatibility
forms; use `scope` or `program` to make new code's intent explicit.

Cleanup cancels and releases the selected jobs. Results already finished remain finished; jobs that process cancellation
report `state:"cancelled"`. Retained result-table references are updated before
the jobs are removed, so they do not remain stuck at `state:"running"`.
Cleanup does not wait for unrelated owners' jobs. `cancel | name` requests
cancellation without removing the job; `release | name` discards that named job
when it is safe. `cancel | all` and `release | all` remain program-wide.

Job names remain unique within the program; ownership does not create a new
name namespace. If another scope reaches a start with the same running name,
it borrows the existing result table without taking ownership. Its own
`clear | scope` therefore cannot remove the creator's job. Once that job has
finished, a new start replaces it and belongs to the new creator.

```text
!fn | square_async | n | {
    !worker | (n * n) | -> | square_job |+|
    !return | square_job |+|
} |+|

!square_async | 3 | -> | first |+|
!square_async | 4 | -> | second |+|
```

When the second call happens while `square_job` is running, `first` and `second`
refer to the same live result table. The second call does not change its copied
input or restart it. If the first job has already been completed and polled,
the second call starts a new job instead.

Returning from a function or finishing a cooperative task does not automatically
cancel its workers. Returned result tables can continue receiving updates while
the program runs. To clean up before returning, call `clear | scope` inside
that invocation. To release a returned job later, use its original job name, or
use `clear | program` for a complete reset. Keep the program running with a
frame loop or wait while asynchronous results are needed. Stop, reload,
program completion and shutdown clean up all program workers.

Within a worker block/label, the supported commands are `!var`, `!array.push`, `!if` (label form), `!jump`, `!label`, and a required reachable `!return`. Pure worker expressions are bounded arithmetic/comparisons, not arbitrary Lua. A worker label may contain at most 1,024 reachable commands and execute at most 1,000,000 interpreted steps per run. The engine allows up to four running and eight retained jobs; copied input has a 4 MiB budget (up to 524,288 inspected values, six nested table levels, and 64 KiB per string). Result states are `running`, `done`, `error`, and `cancelled` (double **l**). Release finished jobs when you no longer need them.

Large inputs or results can delay worker launch or result delivery. The job
stays `running` until its complete result is ready; scripts never receive a
partial `value`. Cancelling a job discards any unfinished result.

Worker result/status records also expose these numeric profiling fields. They
do not change the worker's returned `value`:

| Field | Meaning |
| --- | --- |
| `launch_ms` | Main-thread duration of the launch command, including program preparation, input capture/encoding and native startup. Available immediately on automatic-result records. |
| `startup_ms` | Native launch/setup portion of `launch_ms`. |
| `capture_ms` | Input validation/encoding and payload construction portion of `launch_ms`; zero for built-in numeric/path jobs. |
| `decode_ms`, `decode_peak_ms` | Accumulated main-thread result decoding time and longest individual decoding step. Updated while a large automatic result is decoded. |
| `elapsed_ms` | Wall time from launch command to result delivery or cancellation, including worker execution, scheduling, and decoding. This is not isolated worker CPU time. |
| `input_bytes`, `output_bytes` | Encoded input payload/map bytes and binary result bytes. Built-in numeric/path results do not use the binary table format. |
| `result_capacity_bytes` | Final native result-buffer capacity; `0` for numeric scalar results. Available on the delivered result, including errors/cancellation. |
| `runtime_reused` | `1` when the launch reused a prepared worker execution context; otherwise `0`. Inputs and results remain independent for every job. |

Finished records returned by `read` contain these fields too. Timings use the
engine's monotonic clock where available, with its existing process-clock
fallback. A peak step is not the sum of all work performed in one video frame.
For example:

```text
!var | amount | 10 |+|
!worker | (amount*2) | -> | job |+|
!await | job.state!="running" |+|
!var | launch_cost | job.launch_ms |+|
!var | decode_cost | job.decode_ms |+|
!worker | release | job |+|
```

<a id="dedicated-websocket-messaging"></a>

## Connection messaging

`!connection` creates a dedicated encrypted game messaging channel. It does not
connect to OBS's remote-control WebSocket service, use its password, or expose
scene/streaming controls. Received messages are data; they are not executed as
commands.

`!websocket` remains an alias for existing scripts. `!network` remains available
for TCP connections. Use `!connection` with the commands below. 

### Host and join with one private code

```text
-- Host computer:
!connection | addresses | into:lan |+|
!if | lan.ok == 0 { !log | lan.error |+| !stop | all |+| } |+|
!connection | host | name:game,port:7779 |+|
!connection | invite | name:game,address:lan.address,into:private_code |+|
!clipboard | copy | text:private_code,into:copied |+|

-- Guest computer: use these instead of the host lines.
-- !clipboard | paste | into:pasted |+|
-- !connection | join | name:game,invite:pasted.text |+|

!label | messages |+|
!connection | receive | name:game,into:packet |+|
!if | packet.event == "join" {
    !connection | send | name:game,text:"Welcome!" |+|
} |+|
!wait | frame |+|
!jump | messages |+|
```

Share the host's code privately with the intended guest. Complete codes begin
with `IM3WSS1-` and contain at most 152 characters. The guest supplies the code
to `join` without separate address or port fields. Closing and recreating the
host invalidates its old invitation.

Keep a frame loop or registered event handler alive: socket work runs on OBS
ticks, and `receive` pops one queued event without waiting. Program completion
(no remaining main work, tasks, or block handlers) closes its connections.

### Connection references

After hosting or joining, look up the endpoint once and use its reference.

```text
!connection | name:game | -> | match |+|
!match | send | text:"Ready" |+|
!match | receive | -> | packet |+|
!match | status | -> | status_info |+|
!match | close |+|
```

A host reference also supports `invite` with the usual fields and a result
destination. Use `!network | name:game | -> | match` for a TCP endpoint. If you replace an
endpoint under the same name, look up the new endpoint before using it.

### Connection commands

Put the action first. Named attributes accept variables/expressions and can be
grouped with commas or separated by `|`, in any order.

| Action | Attributes | Behavior |
| --- | --- | --- |
| `addresses` | required `into` | Detect active local IPv4 interfaces; returns `{ok,address,count,candidates,error}`. |
| `host` | required `name`, `port`; optional `address` and protection settings | Listen on all IPv4 interfaces by default. Port `0` requests a free port. Creates fresh pinned TLS credentials. |
| `invite` | required `name`, `into`; optional `address` | With an address, return a complete private code using the actual listening port. Without one, return the underlying TLS token; complete codes are recommended. Never prints it. |
| `decode` | required `invite`, `into` | Inspect a complete code without connecting. Returns `{ok,address,port,transport,error}`, without the secret. Older TCP codes are rejected. |
| `join` | required `name`, `invite`; optional `timeout` and protection settings | Start a nonblocking connection. A complete code supplies the endpoint internally. Connect timeout defaults to `10000` ms. |
| `send` | required `name` and exactly one of `text` / `data`; optional `peer`, `into` | Queue a string or JSON-compatible value. Host broadcasts unless a peer is specified. Optional result reports `{ok,error,recipients}`; success means queued, not acknowledged. |
| `receive` | required `name`, `into` | Pop one event/message using the same event tables as `!network`. |
| `status` | required `name`, `into` | Read state, peers, errors and counters. `transport` is `"websocket"`; status never reveals the invitation. |
| `close` | required `name`; optional `peer` | Immediately close an endpoint or one peer. `name:all` closes this program's WebSocket endpoints. Does not wait for delivery. |
| `configure` | optional `budget` | Shared socket work slice per OBS tick in milliseconds; default `1`. Also respects the script deadline. |

Examples of application messages:

```text
!connection | send | name:game,data:{kind:"move",square:12} |+|
!connection | send | name:game,text:"hello",into:sent |+|
!connection | status | name:game,into:connection |+|
!connection | close | name:game |+|
```

Names identify endpoints within one program; close an active name before reuse.
Addresses accept numeric IPv4 or `localhost`, not DNS names or IPv6. The
[networking attributes and protection settings](#commands-and-attributes)
below are shared, including message, buffer, queue, admission, rate and timeout
limits. WebSocket requires TLS; `security:plain` is rejected. Its per-peer
`buffer_limit` must be `0` (disabled) or at least 1024 bytes. HTTP upgrade headers
are limited to 8192 bytes, or the smaller configured buffer limit.

Peer phases are `tcp`, `tls`, `websocket`, `invitation`, then `connected`.
The initial TCP connection has its own timeout; the handshake deadline starts
after it connects and covers TLS, WebSocket upgrade, and invitation verification.
Incomplete messages have a read deadline. Buffer accounting includes fragments
and their metadata; control frames are also subject to rate protection.

### Connection requirements

Connections are encrypted and authenticated using private invitations.
They do not use or share the OBS WebSocket password. Keep invitation codes
private. Scripts define the messages they send and how received data is used.

On Linux/macOS, encrypted connections require an installed compatible
OpenSSL 1.1.1 or 3 library. If encryption is unavailable, joining or hosting
reports an error rather than using an unencrypted connection.

The guest must be able to reach the host through the network and firewall.
A private code supplies connection details but does not provide a relay,
internet lobby, router configuration, or automatic reconnection.

`!connection` uses the engine's WebSocket messaging format; a generic browser
WebSocket connection is not a substitute for `!connection | join`.
`!network` provides the separate TCP commands below.

## TCP networking

`!network` provides TCP host/client connections. Connections use encrypted,
invitation-authenticated TLS by default. It is separate from OBS's remote-control
WebSocket service.

On Linux/macOS, encryption requires an installed compatible OpenSSL 1.1.1 or 3
library. If encryption is unavailable, the connection reports an error and
stays closed rather than silently using plaintext.

### Host, invite, join

```text
-- On the host computer:
!network | addresses | into:lan |+|
!if | lan.ok == 0 { !log | lan.error |+| !stop | all |+| } |+|
!network | host | name:game,address:"0.0.0.0",port:7777 |+|
!network | invite | name:game,address:lan.address,into:invitation |+|
!clipboard | copy | text:invitation,into:copied |+|

-- On the guest computer instead of the host lines:
-- !clipboard | paste | into:pasted |+|
-- !network | join | name:game,invite:pasted.text |+|

!label | frame |+|
!network | receive | name:game,into:packet |+|
!if | packet.event == "join" {
    !network | send | name:game,peer:packet.peer,text:"Welcome!" |+|
} |+|
!if | packet.event == "message" { !log | packet.text |+| } |+|
!if | packet.event == "error" { !log | packet.text |+| } |+|
!wait | frame |+|
!jump | frame |+|
```

Share the host's **private invitation** with the intended guest. With
`address`, `invite` returns a complete code beginning with `IM3JOIN1-` and
containing at most 153 characters. The guest supplies `name` and `invite`.
Without `address`, `invite` returns a 137-character `IM3TLS1.` token. Joining
with that token also requires the host's `address` and `port`.
The host reports a `join` event after authentication succeeds.

`status` never returns the invitation. Only an explicit `invite` command retrieves
it from a listening TLS host. A new host endpoint generates a new invitation;
closing/restarting it invalidates the previous invitation. Rematches on the same
endpoint can reuse it. Keep invitations out of broadcasts, public logs, source
repositories, and screenshots. Error traces redact recognizable invitation
strings; this is not a substitute for keeping credentials private.

Keep a frame loop alive: socket work runs on OBS ticks, and `receive` pops one
queued event without waiting. Program completion closes its connections. Busy
games can consume several events per frame in a bounded `!for` loop.

### Commands and attributes

Put the action first. Named attributes can appear in any order, separated by
commas, `|`, or both. Attributes accept variables/expressions; connection names
and addresses can also be literal strings. Ports, rates, counts, and byte limits
are whole numbers. Timeouts and work budgets use **milliseconds**.

| Action | Attributes | Behavior |
| --- | --- | --- |
| `addresses` | required `into` | Read active local IPv4 interfaces into `{ok,address,count,candidates,error}`. No connection name or socket is needed. See LAN detection below. |
| `host` | required `name`, `port`; optional `address`, `security`, and protection settings below | Listen for clients. Address defaults to `"0.0.0.0"` (all IPv4 interfaces). Port `0` asks the OS for a free port; read it with `status`. Generates a fresh invitation for TLS. |
| `invite` | required `name`, `into`; optional `address` | With `address`, create a complete private connection code using that IPv4/localhost and the actual listening port. Without it, retrieve the original TLS token. Never prints either. `0.0.0.0` cannot be shared as a connection address. |
| `decode` | required `invite`, `into` | Validate a complete code without connecting. Returns `{ok,address,port,transport,error}`, with no authentication secret. Missing/invalid code returns `ok:0`; malformed command attributes are errors. |
| `join` | required `name`, plus `invite` for TLS; `port` required unless supplied by a complete code; optional `address`, `security`, `timeout`, protection settings | Start a nonblocking connection and authentication. Complete codes supply address/port internally; contradictory explicit fields are rejected. Older tokens default to `"127.0.0.1"` if no address is supplied. Connect timeout defaults to `10000` ms (`0` disables it). |
| `send` | required `name` and exactly one of `text` / `data`; optional `peer`, `into` | Queue a complete message to authenticated recipients. Host broadcasts by default; `peer:id` targets one client. A client sends to host peer `1`. Optional `into` gets `{ok:1,error:"",recipients:n}` or `{ok:0,error:"reason",recipients:0}`. Success means queued, not acknowledged. |
| `receive` | required `name`, `into` | Pop one event/message into a table; returns immediately. |
| `status` | required `name`, `into` | Read connection state, peers, errors, counters, and queue usage. |
| `close` | required `name`; optional `peer` | Close an endpoint or one peer. `name:all` closes every endpoint owned by the program. Does not wait for outgoing messages. |
| `configure` | optional `budget` | Total socket work slice per OBS tick; default `1` ms. Also respects the script deadline. Must be positive; this is not a latency/FPS setting. |

Addresses accept **numeric IPv4** or `localhost`; DNS hostnames and IPv6 are not
implemented. Ports are 1-65535, except host's port `0`. Names identify endpoints
inside one program; `all` is reserved. Close an active name before reusing it.
A name in `closed`/`error` state can be hosted/joined again.

### Automatic LAN address detection

```text
!network | addresses | into:lan |+|
!if | lan.ok == 1 {
    !var | share_address | lan.address .. ":7777" |+|
    !network | host | name:game,address:"0.0.0.0",port:7777 |+|
} |+|
!else { !log | lan.error |+| } |+|
```

`addresses` returns IPv4 addresses assigned to active local network interfaces.
It does not generate a new IP address, discover a public router address, or
change network/firewall settings.

Result fields:

| Field | Meaning |
| --- | --- |
| `ok` | `1` when at least one usable local IPv4 address was found; otherwise `0`. |
| `address` | Recommended address, or `""` on failure. This is an interface address, not a discovered public router address. |
| `count` | Number of unique candidate addresses. |
| `candidates` | Ordered 1-based list of `{address,name,kind,private,link_local,metric,recommended}` records. |
| `error` | Empty on success; explanatory text on failure or no active address. Enumeration failure is returned here without stopping the script. Invalid command attributes still produce command errors. |

`name` is the adapter/interface name. `kind` is `wifi`, `ethernet`, `virtual`,
or `other`, inferred from native metadata and adapter names. macOS `en*` names
alone do not identify Wi-Fi versus Ethernet, so they may be `other`.
`private` identifies RFC 1918 addresses; `link_local` identifies `169.254.*.*`.
These and `recommended` use `1`/`0`. `metric` is the Windows interface IPv4
metric, or `0` where unavailable.

Loopback, disconnected, unspecified, multicast, and invalid addresses are
excluded. Active physical Wi-Fi/Ethernet and private addresses are preferred;
recognizable VPN/virtual adapters and link-local addresses remain available
as lower-ranked alternatives. Windows interface metrics break ties. This is
a recommendation, not proof that another PC can reach that interface. Provide
a selector when `count > 1`. The first candidate has `recommended:1`.

Read again when starting a new host or after a network change; the command
returns a snapshot, not a background monitor. An empty result never silently
substitutes localhost. Share the selected address and the actual listening
port; `0.0.0.0` is a listen address, not an address for a guest to join.
TLS authentication remains required; include the selected address with `invite`
to put all connection information in one private code. This command
does not discover other hosted games or bypass network isolation/firewalls.

**Existing raw TCP programs:** `security:plain` explicitly selects unencrypted,
unauthenticated legacy framing on both host and guest. It accepts no invitation.
Old clients do not interoperate with the new default TLS endpoint. Plain mode is
an explicit compatibility choice and removes the TLS/authentication protections.

```text
!var | position | {kind:"position",x:120,y:80} |+|
!network | send | name:game,data:position,into:sent |+|
!network | send | name:game,data:{kind:"score",value:25} |+|
!network | send | name:game,text:"Hello" |+|
!network | status | name:game,into:connection |+|
!network | close | name:game,peer:2 |+|
!network | close | name:all |+|
```

`data` copies numbers, strings, booleans, nested plain tables, and dense 1-based
arrays as JSON. Tables need string keys or dense array indices. Cycles,
metatables, sparse/mixed-key tables, non-finite numbers, and more than 60 nested
table levels are rejected. Inline `{key:value}` / `[value,value]` use existing
table-literal validation. Empty tables travel as `{}`. Received data is never
executed as script code. Scripts must still validate message schemas and rules.

### Protection settings

These optional `host`/`join` attributes guard storage and work. All have defaults;
a small game can use tighter values. `0` disables the corresponding guard and
weakens protection. They do not change graphics/model limits.

| Attribute | Default | Meaning |
| --- | --- | --- |
| `message_limit` | `1048576` bytes | Maximum encoded frame payload, including format byte. TLS requires at least `64`, or `0` to disable the limit. |
| `buffer_limit` | `8388608` bytes | Per-peer outgoing queue and incoming payload/inbox buffering. TLS needs at least `64` or `0`. |
| `queue_limit` | `33554432` bytes | Aggregate engine buffering per endpoint, including event metadata, frame queues, and TLS I/O buffers. Must be `0` or at least `1024`. Not a measure of all native-library/kernel memory. |
| `event_limit` | `1024` | Queued events, including joins, leaves, errors, and messages. |
| `max_peers` | `64` | Total accepted open sockets per host, including pending authentication. |
| `max_pending` | `8` | Host sockets still completing TLS/invitation authentication. |
| `max_clients` | `0` | Authenticated clients per host; `0` disables this additional cap. |
| `connection_rate` | `30` / second | Host admission token bucket, initial burst `max(8,rate)`. |
| `address_rate` | `4` / second | Per-source-IPv4 admission bucket, burst `max(8,rate*2)`. Address bookkeeping is bounded to 256 entries. |
| `message_rate` | `120` / second | Incoming messages per peer, burst `max(16,rate*2)`. Also bounds encrypted record processing. |
| `byte_rate` | `1048576` / second | Incoming wire bytes per peer, burst `max(65536,rate*2)`; includes TLS handshakes/records. |
| `handshake_timeout` | `5000` ms | Combined TLS/invitation authentication time, starting only after TCP connects or is accepted. TCP connection attempts use the separate join `timeout` setting. |
| `read_timeout` | `5000` ms | Maximum duration of an unfinished frame or encrypted record. Sending tiny fragments does not restart it. Completed messages can be followed by long idle periods without triggering this timeout. |

Admission checks run before allocating a peer's TLS context. Unauthenticated
failures count toward `rejected` without creating application join/error events
on the host. Oversized frames, protocol failures, rate excesses, and stalled
frames drop the offending peer. Incoming payload reads pause when the inbox is
full; sends return `ok:0` if their queue is full. Event-count or aggregate overflow
while enqueuing an event closes the endpoint and retains one error event, so the
program cannot silently lose connection state or accumulate endless errors.
Broadcast enqueue is all-or-nothing if one recipient's outgoing queue is full.

These guards reduce resource abuse; they do not prevent an attacker from
saturating your internet connection or prove the absence of vulnerabilities.
Network data has no remote-control/file/script execution command in this API.
An application's choice to execute received content would be unsafe.

### Events and status

Every receive result has `available`, `event`, `peer`, `address`, `text`, and
`data`. `available` is numeric 1 or 0. With no event, it is `0`, `event`/`text`
are empty, `peer` is `0`, and `data` is an empty table.

| `packet.event` | Meaning |
| --- | --- |
| `join` | TLS and invitation authentication completed; in explicit plain mode, TCP connected. |
| `message` | Complete message; read `text` or `data`. The unused field is empty. |
| `leave` | Peer disconnected or was explicitly closed. |
| `error` | Connection/protocol/decoding failure; `text` contains the reason. Malformed JSON reports an error without executing it. |

Peer IDs start at `1` and increase without reuse during the endpoint's lifetime.
A client calls its host peer `1`. IDs are connection identities, not accounts.

Status contains `state` (`hosting`, `connecting`, `connected`, `closed`, `error`),
`mode`, `address`, `port`, `error`, `connections`, `peers`, `messages`,
`queued_bytes`, `last_send_error`, `security` (`tls`/`plain`), `authenticated`,
`rejected`, `buffered_bytes`, and `phase`. Each peer has
`{id,address,state,authenticated,phase,tls_sent_bytes,tls_received_bytes}`.
Pending phases are `tcp`, `tls`, and `invitation`; authenticated peers report
`connected`. A listening host reports `listening` at the top level; inspect
its peer phases for pending handshakes. A failed client retains its failure
phase. The TLS byte counters contain only byte counts, not credentials/data.
Connection timeout before TCP completes is reported as **Connection timed out
before reaching host**. TLS and invitation timeouts are reported separately;
the handshake clock never runs against a pending TCP connection. Neither
connection progress nor received fragments reset their configured deadline.
`connections` includes pending sockets; use peer state/authentication to distinguish
them. Top-level `authenticated` is `1` only for a connected TLS client.
`messages` counts all queued events; `queued_bytes` counts application bytes not
yet submitted to TLS/socket output; `buffered_bytes` includes engine TLS buffers
and event metadata too. Invalid syntax raises an engine error. Busy ports,
unavailable TLS, refused connections, and handshake failures become status/error
events. Check `into`/`last_send_error` when sending before authentication.
Sending to a peer that has disconnected reports `ok:0` with `No connected recipients`
and sets `last_send_error`; it does not stop the program. Invalid command arguments
still report errors.

### Clipboard access

```text
!clipboard | copy | text:invitation,into:copied |+|
!clipboard | paste | into:pasted |+|
```

These explicit local commands currently use Windows native Unicode clipboard
APIs. Results are `{ok:1,text:"...",error:""}` or `{ok:0,text:"",error:"reason"}`;
copy success has empty `text`. Both require `into`; copy also requires `text`.
Text is limited to 1 MiB. Busy/unavailable clipboard returns an error result.
Other platforms report unsupported; a programmer can pass the invitation as a
string variable instead. A network message never automatically accesses the
clipboard. Copying replaces clipboard text, and OS clipboard history/sync may
retain it: treat invitations as private credentials.

### Connection lifetime

Stop, Execute, program completion, shutdown, and engine unload close the
program's connections and discard pending queues. Connections do not reconnect
automatically. A client can rejoin with the same invitation while the host
endpoint remains open.

Scripts define message formats, authority, synchronization, and interpolation.
LAN and internet use the same commands when the host is reachable; the engine
does not configure firewalls or routers.

## Fetching data and optional Lua modules

```text
!fetch | "https://example.test/data.json" | -> | response |+|
!module | load | "helpers.lua" |+|
```

`!fetch` accepts HTTP/HTTPS URLs and uses the host's existing `curl` executable.
It waits cooperatively, checks HTTPS certificates, restricts redirects to
HTTP/HTTPS, and limits each request to 20 seconds. A request failure or timeout
reports an error instead of assigning an empty successful response. The
positional destination form `!fetch | url | response |+|` also works. A decoded
JSON object/array is returned when parsing succeeds; otherwise the response is
text.

Module paths may be bare or quoted; quote paths containing spaces. Relative paths follow the entry program directory. An optional Lua module returns an installer function. Its command registrations
are published together only after installation succeeds:

```lua
return function(api)
    api.register_command("greet", function(ctx, state, args)
        api.obslua.script_log(api.obslua.LOG_INFO, tostring(args[1]))
        return true
    end, false)
end
```

The last argument to `register_command` selects raw arguments (`true`) or
evaluated arguments (`false`); the choice belongs to that program's registration.
Loading another module cannot change it. Use `api.register_command` for
extensions. Lua modules run inside OBS; load only modules you trust.

## Command reference

This index covers the engine's public command families. `[…]` means optional; `name`/`label` are programmer-chosen identifiers. `|+|` ends each statement, even when omitted from a compact signature below. A module may register additional commands, but those are not part of the core language.

### State, flow, and diagnostics

| Command | Form / effect |
| --- | --- |
| `!!engine` | `on_scene_change`, `on_focus_loss`, `on_error`, `budget`, `diagnostics`, `preload`, `run`, `restart`, `stop`. See [engine super commands](#engine-super-commands). |
| `!var` | `name_or_type_name \| value`; assignment, including fields such as `player.x`. Add `local` for a local name. |
| `!save`, `!load` | `name`; `name \| fallback`. OBS-settings persistence for scalar values. |
| `!log` | `message_or_expression`; write to OBS log. Literal messages can interpolate `(variable)` in fallback text. |
| `!label`, `!jump` | `label`; mark or branch to a label. |
| `!call`, `!return` | `label \| [name:value] \| [-> \| result]`; call a label. `!return \| [value]` returns from a label/function. |
| `!fn`, `!function_name` | `name \| [param, optional:default \|] { body }`; call with positional or named values and optional `-> \| result`. |
| `!if`, `!else` | `condition { body }`, optional following `!else { body }`; older `!if \| condition \| label \| [ret]` works. |
| `!for` | `item in list { body }` or `i from first to last { body }`; inclusive queued loop. |
| `!loop`, `!foreach` | `count \| label_or_block`; `table \| item_name \| label`; older loop forms. |
| `!wait`, `!await` | `duration_or_frame`; `task_name_or_condition`. Both yield while pending. |
| `!then` | `command_name \| command_arguments...`; execute a named command; `!execute_command` is its alias. |
| `!change` | `variable \| label_or_{body}` or `variable \| operator \| value \| label_or_{body}`; register a change watcher. |
| `!easing` | `easing_name`; set the default movement easing. |

### OBS scene, source, media, and animation

| Command | Form / effect |
| --- | --- |
| `!use_sources` | `source_name \| [more_names...]`; select exact direct source(s), or no names to restore. Older `!source` works. |
| `!renderer` | `create \| name \| pixel_or_shader_or_3d \| width \| height \| [scale]` positionally, or `create \| name:... \| kind:pixel_or_shader_or_3d \| width:... \| height:...`; create/configure a direct renderer. Older `ensure` works. |
| `!switch`, `!transition` | `scene_name`; `scene_name \| [transition_name] \| [duration]`; switch OBS scenes. |
| `!media`, `!media_wait`, `!media_time` | `source \| play/pause/restart/stop/seek \| [time]`; `source \| absolute_time`; `source \| destination_ms`. |
| `!sound` | `create \| name:...,file:...,volume:...,monitor:...`; `delete \| owned_name`; `source \| play/pause/stop`; `source \| volume \| value \| [duration]`. See [sound creation](#creating-and-playing-sounds). |
| `!move`, `!path`, `!spiral`, `!fade` | `key:value,... \| duration \| [easing]`; `control_x:y \| end_x:y \| duration \| [easing]`; `center_x:y \| radius \| rotations \| duration \| [easing]`; `opacity \| duration \| [easing]`. Apply to selected source(s). |
| `!shake`, `!camera_shake`, `!glitch` | `intensity \| duration`; shake/jitter the selected item, then restore it. |
| `!rainbow`, `!breathing`, `!dvd`, `!sway` | `speed \| duration`; procedural selected-source effects. Zero duration means they keep running. |
| `!filter` | `source \| filter_name \| setting_name \| number \| [duration]`; set or interpolate a numeric OBS filter setting. |
| `!add_color` | `red \| green \| blue`; add/update a color-add filter on selected source(s). Older `!foreground` works. |
| `!shader` | `select \| renderer_name \| effect_path \| [texture_path]`; explicitly choose a shader file. |
| `!world3d` | `use`, `camera`, `spotlight`, `blur`, `background`, `box`, `mesh`, `import`, `animate`, `set`, `update`, `list`, `get`, `vertex`, `triangle`, `edit`, `pick`, `save`, `load`, `export`, `remove`, `clear`; also `prepared/ready/error/cancelled \| job \| { ... }` and `animation_done \| name:model \| { ... }`. See [real 3D renderer](#real-3d-renderer) and [events](#event-handlers). |
| `!physics` | `step`: advance a copied state with box/sphere rigid bodies and joints, returning the next state with `->` or `into:`. Also supported in native workers. See [3D physics](#3d-physics). |

### Graphics and data

| Command | Form / effect |
| --- | --- |
| `!canvas` | `create`, `use`, `clear`, `fill`, `rectangle`, `rectangles`, `circle`, `text`, `snapshot`, `restore`, `update`. `create` and `use` accept `-> \| variable` to return a canvas reference. See [full field table](#pixel-canvas). |
| `!array` / `!array.unpack` | `unpack \| name \| type \| encoding \| data \| [count]` positionally, or named fields in any order; decode a packed numeric table. |
| `!array.push`, `!array.pop`, `!array.remove`, `!array.clear`, `!array.copy`, `!array.shift` | List/table operations described [above](#tables-and-arrays). |
| `!sprite` | `create \| name \| width \| height \| palette \| pixels`; `draw \| name \| x \| y`; `name:... \| -> \| variable`. |
| `!animation` | `create` with `frames` or packed `pixels`; `draw \| name \| time \| x \| y`; `done \| name:animation \| { ... }`; `name:... \| -> \| variable`. |
| `!reference_name` | Call a command through a reference stored with `->`, such as `!referenced \| draw \| time:elapsed,x:50,y:30`. See [sprite and animation references](#sprite-and-animation-references). |

### Input, tasks, objects, and extensions

| Command | Form / effect |
| --- | --- |
| `!ui` | Persistent `frame`/`panel`/`box`, `label`, `button`, `input`, `checkbox`, `slider`, `tabs`; named styles/CSS declarations, bindings, listeners, getters, and cleanup. `use \| canvas_name` selects an existing UI canvas. See [UI controls](#ui-controls). |
| `!input` | `press/release/hold \| key \| { ... }`, `remove \| key`, `clear \| all`; named actions: `bind`, `action`, `bindings`, `unbind`; also `key`, `mouse`, `pointer`, `recenter`, `wheel`, `focus`, `status`, `snapshot`, `keys`, `text`, `preview`, `preview_menu`, `viewport`. Older `off` works. See [input](#input-and-timing). |
| `!runtime` | `stats`, `timings`, `diagnostics`, or `preload`, followed by `-> \| variable` or `into:variable`; read resource counts, completed tick/job timings, command profiles, or preload metadata. See [runtime diagnostics](#runtime-diagnostics) and [model preloading](#model-preloading). |
| `!events` | `clear \| all`, or `remove \| family \| [selector] \| [event_kind]`; remove block handlers. Older `off` works. See [event handlers](#event-handlers). |
| `!projector` | `fullscreen \| [monitor:index]`; Windows `controls \| escape:game/default,exit_key:F11` and `close`; configurable game/projector keys and focused-projector closure. |
| `!onpress` | `hotkey_name \| press_label \| [release_label]`; register an OBS hotkey and callbacks. |
| `!start_task`, `!start_independent_task` | `label_or_block`; the independent form also accepts `-> \| task_name`. Cooperative tasks. Older `!run`/`!spawn` work. |
| `!worker` | `expression/block/label \| result_name` or `expression/block/label \| -> \| result_name`; isolated native computation. `done/error/cancelled/finished \| job \| { ... }` register callbacks. `name:... \| -> \| variable` looks up a job. `read`, `cancel`, `release`, and `clear \| scope/program` manage jobs. Older aliases remain compatible. |
| `!connection` (`!websocket` alias) | `addresses`, `host`, `invite`, `decode`, `join`, `send`, `receive`, `status`, `close`, `configure`; dedicated encrypted game messaging with private codes, independent of OBS remote control. See [connection messaging](#connection-messaging). |
| `!network` | `addresses`, `host`, `invite`, `decode`, `join`, `send`, `receive`, `status`, `close`, `configure`; local LAN interface detection and generic TCP with private connection codes, TLS authentication and named attributes. See [networking](#tcp-networking). |
| `!clipboard` | `copy` with `text` / `paste`, both with `into`; explicit local Windows clipboard access. See [clipboard access](#clipboard-access). |
| `!attach`, `!stop`, `!detach` | `source \| label`; `task/source/all`; `collision/spawn/pin/onpress/...`; start or remove scheduled behaviors. |
| `!collision` | `source_a \| source_b \| callback_label_or_{body}`; register a 2D source-bounds collision callback. The named items must exist. |
| `!template`, `!clones`, `!delete` | `template_name`; `remove`, `clone_name_or_index \| remove`, or `template_source \| remove_orphans`; remove selected scene item(s). |
| `!spawn_repeatedly`, `!remove_after` | `source \| max_count \| interval \| callback_label`; `duration`; clone emission and scheduled removal. Older `!emitter`/`!despawn` work. |
| `!pin` | `parent_source \| x:offset,y:offset` or `none`; follow a parent. |
| `!fetch` | `url \| destination_variable`; fetch external data, using a `curl` helper on the host. Not needed for local programs. |
| `!module` | `load \| path/to/module.lua`; optional Lua extension that can register commands. Core canvas, animation, input, and worker syntax does not require it. |

Selected OBS source methods such as `!pos` and `!text` are resolved after built-in commands. The engine also exposes script functions through `@name(...)` and math functions, for example `math.min(a,b)`; these are distinct from `!fn` declarations.

## Advanced syntax and compatibility

### Source methods versus built-in commands

After a `!use_sources` selection, an unknown built-in name is checked as a method on each selected source. Methods such as `!pos | x:120,y:90 |+|`, `!scale | x:2,y:2 |+|`, and `!crop | left:4,top:4 |+|` receive a dictionary. `!rot | 30 |+|`, `!width | 100 |+|`, and `!text | "READY" |+|` receive a scalar. An omitted value often reads the current property for expression use, but a standalone method call does not automatically store a return value. Most methods apply to each selected item. A method called with no selection reports an unknown-command/no-source error.

The engine's predefined expression functions include `@dist(x1,y1,x2,y2)`, `@mass(...)`, `@mouse()`, `@source(name)`, `@clone(...)`, and wrappers for Lua math functions, also exposed as `math.*`. `@mouse()` returns a screen-pointer record where available; `!input | pointer` is the renderer-focused game input. `@clone(...)` duplicates the currently selected OBS source into the active scene, and clone cleanup is handled with `!clones`.

### Swept circle collision query

`@math.sweep_circles(first,second,plane)` checks both circles over a complete
movement step, including fast crossings between their starting and ending
positions. It returns a fresh record and does not modify either input.

```text
!var | first | {old_x:-10,old_y:0,x:10,y:0,radius:1} |+|
!var | second | {old_x:10,old_y:0,x:-10,y:0,radius:1} |+|
!var | contact | @math.sweep_circles(first,second) |+|
!@math.sweep_circles(first,second) | -> | contact |+|
```

| Input | Meaning |
| --- | --- |
| `x`, `y`, `radius` | End position and positive circle radius. Values must be finite numbers. |
| `old_x`, `old_y` | Start position; each omitted coordinate defaults to its end coordinate. |
| `plane` | Optional `"xy"` (default) or `"xz"`. In `"xz"`, use `z` and `old_z` in place of `y` and `old_y`. |

| Returned field | Meaning |
| --- | --- |
| `hit` | `1` if the swept circles overlap or touch, otherwise `0`. |
| `time` | First contact as a fraction of the step (`0`–`1`); `0` when already touching/overlapping, `1` on a miss. |
| `normal_x`, `normal_y`, `normal_z` | Contact unit normal pointing from the second circle towards the first. Unused axes are zero; coincident centres use positive X. Zero on a miss. |
| `penetration` | Nonnegative separation needed along the contact normal to keep the end positions on their original sides. It can stay positive after a complete crossing, or be zero for a tangent or circles already separating. |
| `correction_x`, `correction_y`, `correction_z` | Half that overlap along the normal. For equal sharing, add this vector to the first circle and subtract it from the second. Zero on a miss. |

The query measures a selected plane. A script can check height separately for
ground-level collisions. It does not apply movement, damage, or velocity changes.

`@fps()` returns OBS's measured active video frame rate.
It returns `0` when OBS cannot supply a valid positive reading. This is the OBS
video rate, not the rate at which a script finishes a logical frame or a worker
updates simulation data. A script may take several OBS ticks to reach its next
`!wait | frame` when its work exceeds the tick budget.

```text
!var | video_fps | @fps() |+|
!var | game_fps | 1 / math.max(tick, 0.000001) |+|
```

For the second value, sample `tick` once per logical frame after `!wait | frame`.
Average readings over time for a stable display.

### Easing names

`!easing | name |+|` sets the current default for movement. A movement command's explicit easing argument overrides it. Names implemented in this engine are `linear`, `quad_in`, `quad_out`, `quad_inout`, `sine_inout`, `back_out`, `elastic_out`, and `bounce_out`. Unknown names fall back to `linear` in the movement handlers.

### Older spellings that still work

| Current spelling | Alias | Purpose |
| --- | --- | --- |
| `!renderer \| create` | `!renderer \| ensure` | Create or configure a named renderer source. |
| `!canvas \| create` | `!canvas \| init` | Create and select a blank pixel buffer; replaces an existing buffer. |
| `!canvas \| use` | `!canvas \| select` | Switch buffers without clearing pixels. |
| `!canvas \| fill` | `!canvas \| clear` | Fill the selected buffer with a color. |
| `!canvas \| rectangle` | `!canvas \| rect` | Draw one filled rectangle. |
| `!canvas \| rectangles` | `!canvas \| rects` | Draw rectangles from coordinate tables. |
| `!canvas \| update` | `!canvas \| present` | Publish changed pixels for the next OBS render. |
| `!use_sources` | `!source` | Select scene sources for following commands. |
| `!add_color` | `!foreground` | Add a color filter to the selected sources. |
| `!start_task` | `!run` | Start a cooperative task with the current source and context. |
| `!start_independent_task` | `!spawn` | Start a cooperative task in a new context without source selection. |
| `!spawn_repeatedly` | `!emitter` | Clone sources at a timed interval and run a callback for each. |
| `!remove_after` | `!despawn` | Schedule selected sources for removal after a duration. |
| `!then` | `!execute_command` | Execute the command named by the first argument. |
| `!worker \| read` | `!worker \| get_result` | Read a worker result without waiting. |
| `!worker \| release` | `!worker \| remove` | Cancel or discard a worker job and release it when safe. |
| `!worker \| clear \| all` | `!worker \| stop_all` | Cancel and remove all worker jobs; `stop_all` takes no second argument. |
| `!array \| unpack` | `!array.unpack` | Decode packed numeric data. |
| `!connection` | `!websocket` | Open encrypted message connections. `!network` is a separate TCP API. |

Older positional forms still run. The named graphics form exists to make units and intent visible; it does not change the drawing result.

### Specialized prefixes and compile markers

The parser also recognizes `[[variable1,variable2]] [label] !command...` to watch variables while that command is pending and request an interrupt label when one changes. `<<material>> !command...` tags the selected item as an active collider for the duration of a pending command. These are specialized animation/physics features; their placement before `!` matters. `-skip-` and `-end-` delimit skipped text at compile time. Prefer explicit `!if`, `!for`, and `!fn` for new general-purpose code.

`!detach | change |+|` removes all variable-change watchers, or add variable/label names to narrow removal. `!detach | onpress |+|` removes all script hotkeys, or add callback labels to narrow removal. For selected sources, `!detach` can remove `collision`, `spawn`/`thread`/`loop`, `pin`, `emitter`, or `despawn` behaviors; omitting the type removes their associated behaviors together. `!clones | remove |+|` clears clones made in this execution in small batches, while `!clones | TemplateSource | remove_orphans |+|` finds older clones of a named template in the current scene.

## Less obvious behavior

- **A renderer is an OBS source; a canvas is an in-memory pixel buffer.** `!renderer | create` handles the scene item. `!canvas | create` handles drawing data. `!canvas | update` connects a finished frame to that source. Several canvas buffers can coexist and `use` switches without clearing.
- **A command that waits remains the current command.** `!wait`, an animation over time, `!await`, and similar commands return to OBS and resume on later ticks. `!wait | frame` is the explicit frame boundary for games.
- **The budget is shared work, not an animation delay.** Raising it can allow more game logic in one tick, but can also make OBS less responsive. Use `!wait | frame` in long-running loops to yield between updates.
- **`!canvas | snapshot`/`restore` can avoid redrawing a static map.** Draw the map once, snapshot it, then restore and draw moving objects each frame. Call `update` after the completed frame.
- **Packed art is decoded once when defined.** Reuse `!sprite | draw` or `!animation | draw` each frame rather than rebuilding the definition. `transparent` palette entries preserve pixels already on the canvas.
- **An animation does not keep its own clock.** Pass a seconds value to `time`; increment it with `tick`, or set it directly to pause, replay, or seek.
- **Native workers have a copied scope.** They are for computation. Read results on the main script side, then change OBS sources there. Cooperative tasks are the right tool for timed OBS actions.
- **Input focus is part of the design.** Focus the OBS main window for direct input on Windows or Linux/X11. `pressed` means an edge observed by polling; calling it only sporadically can miss a short key press.
- **`!use_sources` searches the active scene and uses exact names.** A source inside a nested scene/group may not match a direct scene item. Use `!renderer | create` for an engine renderer if it does not yet exist.
- **Not every family uses named arguments.** A comma-separated `x:...,y:...` dictionary inside `!move` is one positional argument. `!canvas` field order flexibility applies to its named form specifically.
- **External files are optional features.** A program can be one text file plus the engine. `!shader`, `!module`, `!include`, and `!fetch` intentionally read or contact things outside that file.

## Troubleshooting

Unknown commands can include a `did you mean !command?` hint. Hints do not
redirect execution: built-ins, functions, widgets, modules, and selected-source
methods keep their existing resolution rules. Compatibility aliases remain
supported; error messages prefer the documented names (`read`, `release`,
`remove`/`clear`, `update`, and `connection`). Positional input outputs and arrow result records both report type mismatches.

| Symptom | Check |
| --- | --- |
| Nothing appears | Press **Execute**; check the active scene for the renderer name, then ensure the program calls `!canvas \| create` and `!canvas \| update`. The renderer name and buffer name must match. |
| A source command fails | Match its name exactly and make it a direct item in the active scene. Missing names are logged with the scene name. |
| Input is always zero | Focus OBS's main window on Windows or Linux/X11 and poll inside a frame loop. Check `focused` from `!input \| focus` or a snapshot. On macOS, enable OBS Input Monitoring permission and check `!input \| status \| -> \| diagnostic \|+\|`; the UI snapshot may need a few ticks to become ready. |
| Game animation looks slow while OBS FPS is fine | Check how often the program reaches `!canvas \| update` and `!wait \| frame`. Avoid redrawing a large static background pixel by pixel each frame. |
| A loop stops with a runaway error | Add a deliberate `!wait \| frame` or make the loop terminate. A large command budget is not a substitute for yielding. |
| A function seems to run immediately | `!fn` bodies are registered only. A `!label` body, however, lies in normal flow unless you jump around it. |
| A sprite is blank or the wrong color | Check palette order, zero-based pixel indexes, decoded byte count, and the selected canvas. |
| A worker result is missing | Check its `state`, keep OBS calls outside the worker, and wait/poll until completion. |
| An effect or module file is missing | Use an absolute path or a path relative to the selected program in File mode; Text/Input mode uses the engine folder. |
