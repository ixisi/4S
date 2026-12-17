# 4IM3 Studio

Studio edits 4IM3 game scripts visually and as text. Unzip the Windows distribution into a writable folder, keep Studio and Player together and launch **4IM3 Studio.exe**. Source installation is under [Run or build from source](#run-or-build-from-source).

## Start here

- [Create and test a project](#quick-start)
- [Create a 2D game](#create-a-2d-game)
- [Edit scenes and scripts](#scene-and-script-views)
- [Build a Windows game](#build-a-windows-game)
- [Build Studio from source](#run-or-build-from-source)
- [Workspace reference](UI-SPEC.md) and [technical guide](SPEC-README.md)

Use **Create a 2D Game** or **Create a 3D Game** to open the project wizard with a playable starter selected. **Try an unsaved example** opens a temporary script. A scene is the level you edit, a layer is an object in 2D, and a collider defines where objects make contact. Use **Play** to test your game.

The toolbar house button and **File → Home / Project Manager** preserve the workspace. **Return to Editor** restores it. **File → Close Project** checks unsaved work, stops the preview and returns Home. Closing a script closes just that tab.

Hover over a Script token for brief help. Right-click and select **View Documentation** to search the language guide. **Settings → Editor → Show hover documentation** controls the tooltips.

## Quick start

1. Choose **New Project** and a fresh folder. For a first game try [2D Star Collector](#create-a-2d-game). Select the Player, change Speed, then press Play and move with the arrow keys. Stop, save with Ctrl+S and reopen the entry file.
2. For a first 3D scene choose **3D Game**. Select the cube in Scene, focus it with F and move it above the floor. In the Inspector add a dynamic rigid body with a box collider and give the floor a static collider. Play to check that the cube lands. See [Scene authoring](#scene-authoring) and [Physics](#physics).
3. For a game interface open UI, add a frame, then add a label inside it. Give the label some text and contrasting colors. Choose **Show in Game** and check the startup layout in Play. See [Visual game creation](#visual-game-creation).
4. Save the entry file and its includes. Choose **File → Build Windows Game**, review dependencies and run the exported game from its output folder. Send the whole folder. See [Build a Windows game](#build-a-windows-game).

## Finding tools and troubleshooting

Right-click a command in Script and choose **Open in Visual Editor** for a recognized 2D, 3D or UI declaration. Right-clicking a generated layer variable also selects and frames that layer. The output label describes the current line. Double-click a file and line to open its source.

Use [editing modes](#choose-an-editing-mode) to switch between visual and script work. **Help → Visual Game Tutorials** covers game creation. For advanced work see [Prefabs](#prefabs), [asset safety](PROJECT-SAFETY.md), the [workspace reference](UI-SPEC.md) and [technical guide](SPEC-README.md).

If input stops, focus the game window. If a launch fails, inspect the first error and open its source before restarting. For missing artwork relink the file, check project dependencies and rebuild with the matching Player. If visual editing is blocked, save a copy before reviewing the proposed restoration. Restoring replaces unsupported edits inside the marked region. Undo reverses that change.

## Create a 2D game

Select **2D Game** under **Try an unsaved example** on Home or **File → New Unsaved 2D Scene** for a playable
Star Collector script. **3D Game** opens a cube and floor scene. Studio shows
only the matching scene tab. Use **Home** to see both choices. Press
**Play** and use WASD or the arrow keys to collect all three stars. For a new
project folder, choose **2D Star Collector**, **Top-Down Adventure**,
**Basic 2D Platformer**, **Arcade Survival**, **Puzzle Game** or **Blank 2D Scene** in New Project.

Open **2D** (Ctrl+Alt+6), then use **+ Add** to place shapes, text or imported
sprites. Drag layers to move them. Set one layer to **Player** and give each
collectible the **Pickup** role. **Static** layers are decoration. Save the
script with Ctrl+S. **Collider** creates a solid rectangle for the player.
Choose **Platformer** for gravity and Space to jump. The book button on the
2D toolbar opens the beginner guide.

Use **Packed sprite** to embed small artwork in the script or **Linked PNG /
JPEG** for full color, partial alpha and filtering. Keep linked files available
until export. The updated Windows Player is required for linked images.
Search Layers, double-click to rename, drag to reorder and use checkboxes for
visibility. Right-click for alignment, framing and picking locks.

Ctrl-click layers to move them together. Use **Select** for corner resizing,
**Move** for translation, **Scale** for uniform scaling and **Rotate** to turn
around the pivot. Use the Inspector for independent scales. **Follow parent**
moves a static decoration with its parent. **Pin to screen** keeps a static
layer in view when the Player camera follows. Enable **Bounds** to see collision boxes and the camera frame. In Camera, adjust offsets and follow lag, then enable **Limit to world** to set a boundary, including a negative origin. Child rotation and scale stay local by default. Select a Static child, choose **Follow parent**, then enable **Inherit rotation and scale** to follow the parent pivot, including skew from combining unequal scales and rotations. For nested groups enable it on each link. Use the matching Player or OBS engine for this option.

Set **Points** on each Pickup. Collect all pickups to reach the combined target. For an Enemy choose **Ignore**, **Stop** or **Reverse** under Obstacles. For a simple event open **Events**, select an empty event and use **Configure action** to call a function, set or add a variable, or play or stop a sound.

**Arcade Survival** gives the player three health points. Collect every star
while dodging patrolling enemies. Press R after defeat to retry. In **Puzzle
Game**, walk over each colored pad to remove its matching barrier. To make a
pad, give a layer the Trigger role and select a Collider in **Open gate**.

In Script, change integer values on `!var | layer2d_…` declarations or replace
`-- empty` between an `@event` and `@end-event` pair with a single function
call like `!celebrate |+|`. Restore `-- empty` to disconnect. Studio checks
the complete block before editing. Other changes within the region suspend
visual editing. Preserve your changes separately and undo those edits to resume. Keep zero-argument functions outside the marked region. For example,
put this above the first marker and enter `celebrate` in a Pickup's **On pickup**
field. The Player's **On start** field works the same way.

```text
!fn | celebrate | {
    !log | "Collected a star" |+|
} |+|
```

Existing hand-written games stay available in Script. See
[2D verification](2D-WORKSPACE-VERIFICATION.md) for tested capabilities and limits.

## Visual game creation

Use Scene → Add Component to attach Player Movement, Camera Follow, Rotate,
Collectible, Trigger Zone or Health. Configure dependencies explicitly and
author hook actions visually. See [Gameplay behaviors](GAMEPLAY-BEHAVIORS.md).

Help → Visual Game Tutorials offers collectible-game, full-color-menu and
playtest/debugging tracks. Each step opens existing controls or writes ordinary
source through existing operations; it remains skippable and undoable.

Choose Play in Viewport for the dedicated Game workspace. Script and Console
remain accessible without restarting the playtest. Returning to Scene or UI
ends it and restores authored editing. F11 toggles Game fullscreen; Esc stays
available to gameplay. Preview sizes change presentation; scripts still own
render resolution. Timing labels presentation FPS rather than simulation FPS.

Image widgets can reference full-color PNG/JPEG files directly, with alpha,
scaling, tint, filters and nine-slice borders. The explicit packed-sprite path
remains available. See [UI image resources](UI-IMAGE-RESOURCES.md).

Tools contains Project Health, Source Revisions, Review Recovery and Review
External Changes. Settings→Projects controls revision retention. Asset menus
expose known references and relinking. See [Project safety](PROJECT-SAFETY.md).

Try `examples/studio-collectibles/main.txt` and
`examples/ui-image-resources/main.txt`. [UI24 verification](UI24-VERIFICATION.md)
records tested behavior, staging/installation status and remaining limits.

Open **4IM3 Studio.exe** in `release/3d-widget-editor`. Keep **4IM3 Player.exe**
beside it to build portable games. These executables include their Windows
runtime dependencies. See the [UI reference](UI-SPEC.md) for interface behavior
and the [system specification](SPEC-README.md) for technical details.
The latest [model safety and workspace reuse notes](MODEL-ASSET-SAFETY.md)
describe asset-save protection and preview retention.

Studio generates `!view` syntax for 3D authoring. Add Box and model import create
declarations inside view blocks; lighting, animation, terrain, navigation,
particles, physics presentation updates and transform copying use compact view
actions. Existing `!world3d` files remain editable and playable.
The Scene workspace reads literal constructors and nested property groups,
including generated sphere/cylinder/plane meshes. Inspector edits target the
original property values; adding a missing property inserts it into the
constructor header. Comments and Studio object IDs remain in the source.
Runtime code continues to control properties it updates during gameplay.
Try `examples/view-blocks/main.txt` in the repository for the complete syntax.

## Scene and UI authoring tools

Switching Scene/Script/UI reuses an unchanged design scene or completed UI
layout. One hidden 3D preview can retain memory/GPU buffers for instant return;
changing projects, replacing/closing that scene or closing Studio releases it.
Real source/asset changes still refresh. UI preview helpers close on leaving UI.

**Scene + → 3D Objects → Imported Model** opens the model picker directly,
even before saving a new scene. Script saves cannot overwrite binary assets
such as `.glb`, images or audio. Invalid GLB files are rejected before adding
a model declaration. Use model export for asset output and Save As for scripts.

Use **Tools → Clear Preview Cache** to discard generated thumbnails and
waveforms. The action runs in the background, preserves project files and
rebuilds previews when needed. It is disabled until the clear finishes.

In Script, hover a command or widget attribute for language-guide/schema help.
**Tools → Script Assistance → Search Snippets…** finds tasks such as movement,
audio and model loading, previews their source and inserts with the current
indentation as one Undo operation. Replace example asset paths and identifiers
with your project's values. Ctrl+Shift+Space shows help at the caret.

Use the Hierarchy filter and its eye/lock columns to find objects, change
literal visibility or protect editor picking. The more menu reveals, frames,
or opens the selected object's script. The viewport's XYZ gizmo aligns the
design camera; its Persp/Ortho button stays synchronized with the toolbar.
The dropdown beside Snap adjusts position, rotation and scale increments.
Optional presentation statistics and camera/light guides are in viewport settings.

Resource fields open a shared visual picker with compatible files, previews,
folders, search and recent selections. Compatible Assets files can be dropped
onto resource fields. Model and prefab import use the same picker. UI images
support full-color PNG/JPEG resources as well as explicit packed sprites.

In UI Designer, the palette icon toggles a searchable dock. Select a frame to
insert children, or drag a widget into a compatible container. The Anchor popup
uses the engine's nine existing positions. Arrange groups alignment and ordering.
Responsive preview options provide custom/aspect sizes, Fit/Actual Size and
real widget-state previews. These options do not change authored dimensions.
Shared UI Styles edits ordinary style declarations. New Reusable Layout creates
an ordinary tab; save it and use Show in Game to connect its startup include.

Select a widget, open Inspector Events, choose an event and click Visual Actions
to build an ordered handler. Generated actions remain normal editable 4IM3.
If a handler contains custom or modified code, visual editing protects it;
use Edit Handler or Script mode for that code.

Tools → Script Assistance contains completion, definitions, references, outline,
project search, tested snippets and optional inline compile checks. Ctrl+Space
completes, F12 opens definitions and Shift+F12 finds references. Compile checks
do not run gameplay or establish that runtime-only names are valid.

See [UI contracts](UI-SPEC.md), [2.3 verification](UI23-VERIFICATION.md), and
[image evaluation](UI23-IMAGE-RESEARCH.md) for exact controls and current limits.

New UI layouts and widget event registrations are inserted before the game's
repeating frame loop. This works with both `!label | frame` / `!jump | frame`
and explicitly global `<frame>` labels. Canvas creation precedes its widgets;
updates to existing widgets belong in the frame loop.

A fatal playtest error stops execution and audio, hides the 3D view and previous
HUD image, and displays the diagnostic on a black screen. The error includes
its source location when available. Close the error window (or press Esc), fix
the script, then Play again. Failed playtests do not resume from input.
OBS instead aborts the script and writes its error/stack trace to the OBS log.

## Create or open a project

The house button opens Home and the project hub. Use **Return to Editor** to get
back to your work. **Home** has quick starts for 2D and 3D games. **Projects**
searches names and folder paths. Sort by name or recorded opening date.
Use the three dots to open a folder, copy its path or remove an entry without
deleting files. Set or remove a cover from the same menu. The cover is
optional editor metadata. The menu beside the sort control removes confirmed
missing entries. Wait for availability checks before trying to open a row.

**Learn** opens the first-game tutorial, editor walkthrough and scripting
guide. **Templates** opens **New Project** with your choice preselected.
Choose Empty 3D Scene, Basic Platformer, First-Person Scene, Third-Person
Scene, UI Application, 2D Star Collector, Top-Down Adventure, Basic 2D
Platformer, Arcade Survival, Puzzle Game or Blank 2D Scene.
New Project asks for a project name, parent folder and template.
It creates a new folder with `Assets`, `Scenes`, `Scripts`, and `main.txt`.
Existing project folders are never overwritten.
Valid prefilled details enable **Next** immediately. **Back** becomes available
from step 2; the last page uses **Create Project**. Invalid names or locations
show feedback below the fields. See the [wizard property and state tables](UI-SPEC.md#new-project-window-and-page-properties)
for exact defaults, validation, navigation, and creation behavior.

**Help → Create Your First Game** walks through building a ground/player,
adding physics, movement/jumping, playtesting, saving, and exporting. The guide
is skippable and restartable. **Help → Studio Walkthrough** explains navigation
and settings. Use [the live checklist](UI-LIVE-TEST.md) to verify your installation.

Open Project loads a folder's `main.txt`, or lets you select another entry.
**File → Open in 3D View** opens an existing game in the design workspace.
Switching projects protects unsaved script/timeline work with Save/Discard/Cancel
and stops the previous playtest. **File → Open Folder** adds a browsable project
without replacing your scene. File → Project contains list/folder management.
Removing a project list entry and recycling its directory are separate actions.

## Add more scenes to a project

Open a project and use **+** beside **Project Scenes** in the Scene Hierarchy or 2D Layers panel. Choose a 2D or 3D scene and enter a name. You can also use **File → New Project Scene**. Studio creates an editable 4IM3 script in the project's `Scenes` folder and opens it. The original `main.txt` is still available in the list.

Double-click a scene or select it and press Enter. Each scene retains its own source tab and unsaved edits while you switch. **Play** runs the active scene. Use `!!engine | scene | name:"Lobby" |+|` in the game script to switch to `Scenes/Lobby.txt`. Use `name:"Main"` to return to the project entry. Windows builds include scenes reached by these commands and their dependencies. For a script outside the Scenes folder, use `!!engine | run | file:… |+|`.

## Choose an editing mode

- **Scene** edits the 3D world, Hierarchy, and Inspector without running gameplay.
  The viewport toolbar contains transform, snapping, local axes, and view controls.
  Projection, orientation, Grid and viewport settings share that single row.
  Navigation help is an optional overlay; hide it with its close button or
  Viewport settings → Navigation hints.
  Completed gizmo edits keep their final pose while the source view synchronizes.
- **Script** edits source files in tabs with highlighting and indentation folding.
- **UI Designer** edits authored widgets with a searchable palette, nested tree,
  drag/resize, guides, responsive preview sizes, zoom, and event editing.
  Visual edits update through a reused preview helper; the first preview includes
  startup preparation. Later edits retain the last image until the new one is ready.

In UI Designer, select a frame before **Add Widget** to place its content inside
that frame. Frames can contain other frames. Select a child to edit its typed
properties in the Inspector; **Parent** moves it to another container and
**Name** changes its widget ID. Images/icons offer **Import Image / Icon…** or
an existing sprite selection. Events remain in the event editor.

Use **Show in Game…** to choose the game startup script (usually `main.txt`),
give the UI canvas a unique name, and enable **Show this UI when the game
starts**. **Apply** saves the layout and its ordinary startup include. Press
**Play** to test the connected game. Uncheck the option and Apply to disconnect
a Studio-created link. Cancel leaves source unchanged. See the
[UI authoring reference](UI-SPEC.md#ui-startup-connection-and-widget-authoring)
for exact properties and source behavior.

Ctrl+Alt+1, Ctrl+Alt+2, and Ctrl+Alt+4 select these modes. Ctrl+Alt+3 retains the
Scene/Script toggle. Docks can move, float, and resize; layouts are remembered
per mode. **Window → Reset Layout** restores their arrangement.

The Hierarchy **+** searches objects or widgets for the current mode. Select an
object to edit its literal properties and inline components. Middle-drag a
number to adjust it, or type a value. Mixed numeric values support one undoable
edit across a selection. A computed field stays read-only and displays its
expression with **Open in Script**. Add Component remains below attached cards;
complex joints and animation tools keep dedicated editors.

## Inspector 2.2

The Inspector uses one compact section design for 3D objects and UI widgets.
Its header shows the selected name, type, visibility, picking lock and an **…**
actions menu. A 3D name edits the Hierarchy display label, preserving its runtime
identifier and references. A widget name continues to rename its authored ID
and known same-file references. Parent selection remains available for widgets.

Use **Search properties…** to find a field or component. Matching collapsed
sections open temporarily; clearing search restores their prior state. Section
expansion is remembered by component/widget type in the Studio session.

- **Transform** keeps its vector rows. Scalars have compact inputs; Up/Down and
  middle-drag work, with step buttons appearing on hover/focus.
- **Mesh Renderer** puts Base Color, Opacity and Cast Shadows first. Advanced
  Materials contains RGB, Physically Based, Metallic, Roughness, Emission and
  applicable texture/normal tools. Dragging the opacity slider commits on release.
- **Light** has Enabled in its header and friendly Type, Intensity and Color
  controls. Advanced Range appears for point/spot lights; Angle only for spot.
- UI widgets use **Content**, **Transform**, applicable container/page settings,
  **Responsive Constraints**, **Appearance** and **Events**. Icons have a sprite
  preview and compact folder import button. Events use friendly names such as
  **On Click**, with Add/Edit and Remove actions.

Add objects/widgets from Hierarchy or the workspace toolbar. General Delete,
Rename, source navigation and supported export actions live in context menus.
Transform Reset is in its section menu. The single **+ Add Component** button
remains below the 3D component cards. Source expressions stay protected, and
linked components can be inspected before opening their owning script to edit.

Inspector 2.2 is included in the updated **4IM3 Studio.exe** in the existing
`release/3d-widget-editor` folder (2026-12-06). To run directly from source, use
`python editor/main.py` with the editor's existing dependencies.
On Windows, `./editor/Launch-Studio.ps1` also uses an existing
editor virtual environment or the workspace's existing dependency directory;
`-Check` verifies imports without opening a window. It does not install packages
or build an executable. See [the Inspector specification](UI-SPEC.md#inspector-22)
and [verification record](UI-INSPECTOR22-VERIFICATION.md).

Assets provides a folder tree, breadcrumbs, Grid/List, current-folder search,
sorting, asynchronous image/model thumbnails, and PCM WAV waveform previews.
OBJ/glTF/GLB thumbnails use an isolated CPU helper with basic materials/textures.
Large assets can take longer; imports and the main viewport keep their existing
renderer. Select a WAV for Play/Pause/Stop, duration/progress, and per-preview
volume controls. Other audio formats display an unsupported-preview explanation. Double-click an OBJ/glTF/GLB to add it to Scene; use
right-click for file operations. Known source references follow supported moves.

## Settings and commands

Press **Ctrl+,** for Appearance, Editor, Viewport, Shortcuts, Projects, and
Advanced settings. Under Appearance, choose **UI font** and **UI text size**.
The sample updates immediately. Click OK to apply and remember the choice, or
choose **Studio default** to reset the family. The script font stays independent
under Editor. Other options include theme, density, accent, code font, tab
width, wrapping, line numbers, camera sensitivity, and snap increments. Search
and rebind menu shortcuts; duplicate bindings are rejected. Cancel leaves
settings unchanged. **Syntax Colors** customizes categories or individual tokens.
Super commands, normal commands, functions, actions, and attributes have distinct
highlighting. Individual overrides take precedence over categories.

**Ctrl+Shift+P** searches available menu actions with their shortcuts; navigate
with arrows and Enter. It uses the same actions as menus and toolbars.
Notifications make save, progress, and failure states visible. Important errors
remain available in Console and in a persistent notification.

Sessions recover tabs, layout, projects, and drafts under `%LOCALAPPDATA%\4IM3 Studio`.
Draft recovery does not overwrite scripts. Use **Ctrl+S** or **Save All** to write
files. The Assets panel appears when a folder is open or restored.

## Check and run scripts

**Check Script** (Ctrl+F5) runs the engine's static checks on the current draft.
**Run Script** (F5) opens a separate playtest window and executes language logic
such as variables, arrays, branches, `!loop`, functions, and logging. Timed
waits use wall-clock time. `!wait | frame |+|` targets 60 updates per second
and sets `tick` to the elapsed time in seconds.
Native workers, cooperative tasks, and their event handlers run on the
engine's tick scheduler. Use `!await` or a completion handler to consume
worker results.
Results appear in **Script Output** when the game window closes. Pixel renderers
display their latest published canvas in a separate game window. Try `standalone-graphics.txt` to see
`!loop`, a canvas reference, and an animated rectangle.
Click the game window to focus it. `!input` supports keyboard and mouse polling
with `key`, `keys`, `mouse`, `pointer`, `snapshot`, `wheel`, and `focus`. Mouse
coordinates use the displayed canvas's pixel coordinates. Standalone `!save` and `!load`
share values for the current run.

`!!engine | run | file:"levels/next.txt" |+|` also works in standalone playtests
and exported games. Its `failed`, `ready`, `changed`, and `finished` handlers use
the language's usual scopes and path rules. Successful handoffs release the
previous program's workers, listeners, audio, canvas buffers, and scene data.
Preparation failure leaves the current game running.

Double-click a file-and-line entry in **Script Output** to open that line in
Script view. Enable **Run → Profile Playtest** before playing to capture timing
for Lua ticks, transfers, rendering, and presentation. The report also includes
Lua heap usage, scene object counts, and OpenGL geometry draw calls.
Use **Run → Run in 3D View**, then **Inspect Runtime Objects** to inspect
authored and generated objects. Choose a renderer or follow the renderer
selected by the running game. Use **Take Snapshot** or **Live** to refresh
the table. **Copy Transform Commands** copies a renderer selection and
transform that you can paste into the script after the object is created.

Use **F9** on an executable line to toggle a breakpoint, then press **F6** to
debug the standalone playtest. The **Debugger** dock shows the call stack
and watched values when the main script, a cooperative task, or a native script worker pauses. Add variables or table paths
such as `player.position[1]`. **Step Command** advances a source command and
can enter a called function. Double-click a stack frame to open its source.

Use **File → Project → Input Map** to define keyboard and mouse actions. Enter more
than one key per action using commas. The editor flags keys shared across
actions. It saves the bindings as ordinary commands in `input-map.txt` and
can insert an `!include` in your entry script. Save that script to keep the
include. Read an action with `!input | action | jump | -> | jump_state |+|`.
On Windows, XInput names such as `PAD_A`, `PAD_LY_UP`, and `PAD2_RT` work in
the same bindings.

The Windows release includes LuaJIT and the engine compiler. Standalone runs
skip OBS-only commands by default and log each skipped command once. Turn off
**Skip OBS-only commands in standalone runs** in **Window → View → Settings** to stop
on those commands. Skipped commands leave their result variables untouched.
The game window supports `kind:pixel` and `kind:3d`. The Windows OpenGL 3D
backend draws colored boxes and triangle meshes with perspective, depth,
base-color textures, basic face shading, a spotlight, and a canvas overlay.
Try the engine's `examples/cube-runner-3d.txt` or `examples/chess-game/main.txt`.
Camera-view surfaces also work in the standalone player and Studio's design
viewport: `!view | camera_view | name:Overhead,...` defines a camera, and a
mesh with `view:Overhead,unlit:true` displays its live image. Use a white tint
to preserve the image's colors. Custom OBS shaders still require OBS.
Other unsupported commands still report errors.
Use **Shift+F5** to stop a run. Checks have a 15-second time limit.
The source version uses the bundled `lua51.dll` if
present or finds it in the default Windows OBS installation folder.

Run the standalone host directly with
`python standalone.py run standalone-graphics.txt output.txt` from the
editor folder. The CLI writes the log and latest pixel frame to disk.
To open a game window directly, use `4IM3 Studio.exe --game <script-file>`
or `python main.py --game <script-file>` from source.
Append `--strict-obs` to a direct launch to stop on OBS-only commands.

### Build a Windows game

Open your game project and choose **File → Build Windows Game**. Specify
the entry script, title, window size, window mode, and a new output folder.
The game title supplies the default output folder and executable name. Studio
uses a Windows-safe spelling for those names and displays the original title
in the game window. The optional PNG or ICO is copied into the export folder
and sets the executable and game window icons. Studio can copy an icon selected
from outside the project. Use **Add files used by computed paths** for files
selected by variables or generated path expressions. The build uses open
drafts, follows literal includes, script handoffs, model preloads, model textures,
audio, modules, and shader files. Keep these dependencies inside the project
folder. Build messages identify the source line of a missing dependency and flag
computed paths for review.

**Create a shareable ZIP** adds an archive containing the full game folder.
**Run → Record Asset Access** is enabled for playtests by default. Run your
levels and exercise asset choices, then stop the playtest. Studio keeps the
successful and failed file reads in its session, including files chosen through
variables and paths opened by Lua modules with io.open, loadfile, or dofile.

**Review and Build** opens the release dependency review. It combines the script
scan, added files, and recorded reads for the entry script. Each row shows how
the file was found, where it was used, and whether it is available. Recorded
project files are selected for inclusion. Uncheck optional files to exclude
them. Missing files and files outside the project are displayed for review.
Script references remain required. Review the list and select **Build Reviewed
Files** to produce the release. Logging covers the paths exercised during
recorded playtests. Add files or folders for other runtime choices.

**Launch the exported game to check startup** runs the packaged game on the
build computer before publishing it. The check passes when the game displays a
frame and stays running briefly or the script exits successfully. It fails on
startup errors or if 25 seconds elapse without either result.

For longer release checks, see `tests/GAMEPLAY-SMOKE-README.md` in the source repository.
It exercises repeated play sessions, all six Liminal Relay chambers, checkpoint
reloads, and exported level-file transitions. Each positive scenario runs for
60 seconds by default and records its inputs, progress, and cleanup results.

Share the entire generated folder or ZIP. Extract the ZIP before opening the
executable named after the game.
The package contains that executable, `game.json`, and the files under `project`.
Press **F11** to toggle fullscreen in an exported game or a separate playtest window.
It runs on compatible 64-bit Windows systems with OpenGL for 3D rendering.
An OBS installation is required on the machine building the Studio release
from source to supply its LuaJIT DLL. The packaged player includes the DLL.

## Run or build from source

From this folder in PowerShell:

```powershell
python -m pip install -r requirements.txt
python main.py
```

To build the Windows release:

```powershell
python -m pip install -r requirements-build.txt
.\build-release.ps1
```

Run the automated checks with `python -m unittest discover -s .`.
For a Windows UI check, open the repository's `examples/model-editor` folder,
open a script, confirm the window and taskbar icon, and check that the two
command styles differ. Save a copy, rename the copy while its tab is open,
make an unsaved edit, and reopen the app to verify draft recovery.

Set `IM3_PROFILE=1` before launching Studio to log standalone Lua tick, frame
transfer, asset loading, draw submission, and presentation timings. Set
`IM3_FILE_FRAMES=1` as well to compare with file-based frame delivery.

## Scene and Script views

Use the **Scene** and **Script** tabs to switch views, or press
**Ctrl+Alt+3**. The toolbar shows the controls for the current view.
The open document tabs stay visible above the viewport in Scene. Use
**File → Open in 3D View…** and select a game's entry script to open its
folder and edit the authored scene and included objects. **New Scene from
Template** and **New 3D Script** start a fresh workspace. These actions close
the previous workspace and prompt you to save or discard unsaved edits, or
cancel. Objects created by gameplay appear in a playtest. The **Window** menu provides
panel controls, Settings, and Reset Layout. **New 3D
Script** opens a starter scene. **Play** or **F5** runs the current script in
a separate window, including unsaved edits in the entry script and its open
includes. Use **Ctrl+S** to save those edits to disk.

**Stop** appears during a playtest. Click it, use **Shift+F5** in Studio, or
close the playtest window. **Restart** launches the last playtest again.
Use **Run → Run in 3D View** for an embedded playtest.

### Scene authoring

In **View → 3D View / Code**, the **Hierarchy** and **Inspector** follow the
active scene script. Use **Window** to open, move, tab, or hide the Hierarchy,
Inspector, Assets, and Script Output docks. Studio restores their positions
and visibility when it reopens. **Window → Reset Layout** restores the
default arrangement.

| Action | Control |
| --- | --- |
| Select or clear | Click an object or empty space |
| Select multiple | Ctrl-click in the viewport or hierarchy |
| Orbit, pan, zoom | Right-drag, middle-drag, mouse wheel |
| Fly | WASD and Q/E in the design viewport |
| Frame selected or all | F or Shift+F |
| Switch camera, projection, or shading | Viewport menu in Scene |
| Move, rotate, or scale | Choose a toolbar tool and drag a colored handle |
| Snap | Enable Snap for 0.25-unit steps and 15° rotation steps |
| Cancel a transform | Esc while dragging |
| Duplicate or delete | Ctrl+D or Delete while the hierarchy has focus |

Right-drag orbits the visible selected object, or the object under the pointer
when nothing is selected. Empty space retains the scene's orbit center. The
view does not snap toward a newly chosen target. Returning the pointer to its
starting point restores the view, including after reaching a vertical limit.
Middle-drag follows the screen plane at every view angle. F explicitly centers
and frames the selected object.

The active object's axes can be switched between world and local orientation.
Dimensions scale along the object's axes. For imported models, the scale
handle edits the uniform scale. The Inspector edits literal properties and
updates during a drag. Releasing a handle records one source edit for Undo.
Ctrl+S saves it to the script. Use **Lock Picking** in the hierarchy to keep
an object visible while excluding it from viewport selection.

The design preview reads top-level, uniquely named box, mesh, and import
declarations. Empty scenes open with the grid and editor camera. Box edits
appear in the viewport as you work. Loaded meshes also update their placement,
tint, and supported visibility without reloading geometry. Studio watches
linked models, textures, and model sidecars and refreshes them when they change.
Changes to the paths of already-linked assets also refresh from the draft.
Import Model starts loading immediately, including in an unsaved scene. A viewport
panel shows the filename, loading stage, elapsed time, and mesh/texture counts.
It disappears when the importer and all required viewport resources finish.
New asset declarations typed directly into Script are published on Save.
Click visible geometry to select it.
Boxes use an oriented intersection. Small meshes use a bounds test followed
by triangle tests. Larger meshes use their bounds. The Inspector edits the
active member of a multi-selection.

Drag an object onto another Hierarchy item or use **Reparent** in its
context menu. Use **Unparent** or drop on **Scene** to bring it back to the
root. Reparenting preserves world placement. Moving, rotating, or scaling
a parent in Studio applies that edit to its subtree and records one Undo
step. Duplicate or delete a parent to act on the entire subtree.

**Rename in Hierarchy** changes the display name while keeping the runtime
name used by 4IM3 commands and the existing physics assignment. Parents
and children need literal transforms in the same scene file. If a scale
change would shear a child, Studio asks you to use uniform scaling or
separate the objects. Studio writes ordinary `!world3d | parent`
commands for the saved hierarchy. During Play, scripted movement of the
parent moves the descendants, and hiding a parent hides its descendants.
Current physics bodies hold their own world poses. A renderer link alone
does not move a static collider in the solver.

**Add Component** attaches a Rigidbody and Collider through the existing
Physics controls. Set Body to **None** to remove them or use **Reset Physics**
to restore defaults for the current body type.

### Physics

Select an object in **Scene** and use **Physics** in the Inspector. Choose
**Static** for fixed colliders, **Dynamic** for objects driven by gravity and
contacts, or **Kinematic** for objects driven by configured velocity. Choose
a **Box**, **Sphere**, **Capsule**, or **Compound** collider. **Edit Collider
Shapes** lets you add, select, reset or remove local boxes, spheres and capsules. Advanced editing accepts a JSON list of shape records. Set the
collision layer, mask, and local offset in the same Inspector. The generated
program publishes trigger transitions to `studio_physics_events`.

Try **New 3D Script**, make the Floor static, move the Cube up, and make the
Cube dynamic. Press **Play** to see it fall. The design viewport keeps the
authored poses. The simulation uses the colliders you assign, so add a
static floor wherever you want bodies to land. Set Body to **None** to
remove a collider. Physics edits participate in the script tab's Undo and
are saved with the script.

Enable **View → Show Selected Colliders** to compare the collider outlines
against the visual mesh.

Studio writes a marked block of standard 4IM3 commands into the source.
The same block runs in a compatible OBS script with a 3D renderer already
created. Keep each set of interacting Inspector-authored bodies in one
scene script. See [Editor specification](SPEC-README.md) for file and
runtime details.

### Assets

Open a project folder to show its file tree in the Assets dock. Filter by
name and select a file to see its size or an image thumbnail. Right-click
for file operations. **Assets → Import into Project** copies a file into the
selected folder and reports a name collision. **Assets → Check Scene References** reports
missing literal includes, models, and mesh textures in Script Output. To add a model instance, drag
an OBJ, glTF, or GLB file into the design viewport or use **Instantiate
Selected Model**. Keep any material, texture, and buffer files with the model.

Right-click a file or folder and choose **Find Scene References Here** to see
where the active scene and its includes refer to it. Rename and Move rewrite
supported literal paths in saved scripts and open drafts. Computed paths and
unscanned entry scripts still need source updates in Script view.
Use **Assets → Reload Scene Assets** after changing a model or texture on disk.

For an editable mesh with UVs, use **Mesh Renderer → Advanced Materials → Assign Texture** and
save the scene to reload the texture in the viewport. Configure a point,
spot, or directional light with **Scene → Scene Light**. Computed lights
remain editable in Script view.

Open the scene entry script and choose **View → Edit Included Scene** to
edit transforms, tint, visibility, and textures across its included files.
An object's Hierarchy tooltip shows its source. Studio opens the owning
drafts as needed, and **Save All** writes them. Use **Open Owning Script**
from the Hierarchy for structural edits and object components.

After assigning rigid bodies in the Inspector, open **Physics Joints** to
create a ball, hinge, distance, or rope joint. Body B can be another body in
the same script or **World**. Set anchors in each body's local coordinates,
or in world coordinates for a world anchor. Removing an endpoint body also
removes the joint from the generated simulation.

Select an animated import and open **Scene → Animation States** to map
state names to clips, set crossfade durations, and choose valid transitions.
Call the generated function with the state requested by your gameplay
script. **Animation Blend Tree** maps numeric positions to neighboring
clips. Its generated function accepts a blend value and normalized playback
phase. **Edit Imported Clip** also supports glTF cubic tangents and morph
weights in a saved copy of the asset.

**Assets → Add Sound** inserts a `!sound | create` command at the current
line. Choose the file, volume, looping, and OBS monitoring. Windows playtests
and exported games can play WAV assets through the same `!sound` command.
Use `!sound | SoundName | play |+|` and `!sound | SoundName | stop |+|` to
control playback. WAV preview plays through Windows.

Select an imported model to inspect and preview its clips. Add Playback to
Script writes a command using the chosen speed and loop setting. For boxes,
Capture Start Pose and Create Animation Function generate a position and
rotation animation function you can call from your game.

For several keyframes, select an object and choose **Scene → Transform
Timeline**. Set each keyframe's time, position, Euler rotation, and size or
scale. Start at zero seconds and use distinct times. Scrub or play the preview,
zoom the time ruler, and optionally assign an event function to a keyframe.
Use **Scene → Animation Clip** to create or edit a named clip for that
object. **Save Track** writes a 4IM3
function into the scene script. Call the function to play it during the
game. A looping function runs until its task or program stops. Imported clip
playback is available separately and leaves the original asset intact.

**Edit Imported Clip** opens a node transform or morph-weight channel with
`LINEAR`, `STEP`, or `CUBICSPLINE` interpolation. Edit its times, values, and
cubic tangents, then save a new model file with the edited clip. The original
asset and its original clips remain intact.

### Materials, shadows, and game authoring

In **Mesh Renderer → Advanced Materials**, enable **Physically Based** and edit
Metallic, Roughness and Emission. In **Scene → Scene Light**, select **Directional**
and enable **Cast Shadows**. Enable **Cast Shadows** in the Mesh Renderer for
boxes and meshes that should block the light. Increase **Softness** for a
wider penumbra. Select a mesh with UVs to **Assign Normal Map** in Mesh
Renderer's advanced controls and use **Normal Strength** to adjust it. The lighting controls affect
both Studio and the game.

Set **Opacity** in Mesh Renderer for glass and translucent surfaces. In
**Scene → Environment Lighting**, adjust the sky and ground colors
and the fill strength or choose an equirectangular reflection image. The
reflection has its own strength and rotation. Editing the literal vertices, faces, or UVs of an
existing mesh refreshes its geometry in the viewport after a short delay.
The viewport keeps the previous scene on screen while linked assets are rebuilt.

Use **Add Component** on a selected 3D object to attach a **Camera**, **Light**,
**Script**, **Audio Source**, or **Navigation Agent**. Attached components appear
in cards; their header checkbox controls Enabled, and **…** offers Reset,
Remove and Open in Script. Camera and light use the object's starting
transform, with an optional follow mode. Component authoring selects an active
camera and light in the current source; the renderer also supports multiple
named lights through its lighting commands. Script hooks receive the object's runtime name. An
Audio Source can play a selected file at startup. Use WAV for standalone
Windows playback. Enable **Spatial Audio** in Advanced to pan relative to the game camera and
attenuate with distance. **Near Distance** sets the full-volume distance and **Range**
sets the distance at which the sound fades to silence. Changes are saved to
the 4IM3 source and participate in Undo.

The **Author** menu inserts ordinary 4IM3 source on the current top-level
line. Place Terrain after the renderer is selected and before gameplay.
Open the tool again to edit a previously generated block.

- **Terrain** imports a grayscale heightmap and provides raise, lower, and
  paint brushes. The paint brush accepts a color or a repeating image.
  Studio embeds the blended surface in the generated script. It generates a
  UV mesh and a function such as
  `!Terrain_height | x,z | -> | ground_height |+|`. Pass terrain-local X
  and Z and use the returned height for movement or collision.
  Enable **Use as ground for Studio rigid bodies** for automatic contacts on
  an axis-aligned terrain. **Evergreens** scatters trees on the ground using
  the chosen seed. The trees are visual meshes.
- **Navigation Grid** paints walkable cells and obstacles and previews a
  route between two points. It generates a function such as
  `!Navigation_path | "route_job",start_x,start_z,goal_x,goal_z |+|`.
  Read the worker's result with `!worker | read | route_job | -> | route |+|`.
  The result supplies the next cell and distance.
- **Navigation Mesh** builds from the surfaces you select. Call the
  generated build function after the surface objects exist, and call the
  route function with two `{x,y,z}` variables to get world-space waypoints.
  Enable **Build when the game starts** to build automatically. On a selected
  actor use **Add Component → Navigation Agent**. Enter the mesh name, goal,
  speed, radius, and vertical offset. Studio generates the per-frame update
  so the actor can move and replan during play.
  Use the generated steer function with a waypoint and nearby actors to get
  an avoidance velocity each update.
- **Particle Burst** has spark, smoke and rain presets. Change lifetime,
  color, size, velocity, spread, and gravity to generate your own burst.
  The generated function spawns and cleans up its objects. Run it in a
  cooperative task to keep the calling script moving. Use one active burst
  per generated emitter.
- **GPU Particle Emitter** creates a script-backed emitter for one-shot or
  continuous playback. It exposes the same presets and runs particle motion
  in the renderer. Insert it after the 3D renderer is created.
- **Visual Script** previews connections between command, wait, log,
  branch, jump, and return nodes. It generates a callable 4IM3 function.
- **Insert Plugin Snippet** opens a `.4im3plugin.json` file and inserts
  a selected snippet. The manifest has this structure.

```json
{"format":"4im3-studio-snippets-1","snippets":{"Hello":"!log | \"Hello\" |+|"}}
```

**Tools → Run Editor Plugin** runs a selected executable or Python script
with your account's permissions. A Python plugin needs Python installed.
Studio sends a UTF-8 JSON request on stdin with `format`, `path`, and
`source`. The format is `4im3-studio-plugin-1`. The path is `null` for a
new script. Return one JSON response on stdout, for example:

```json
{"format":"4im3-studio-plugin-1","edits":[{"start":0,"end":0,"text":"-- Modified by plugin\n"}],"message":"Added a header"}
```

Offsets are zero-based Unicode character positions, with an exclusive end.
Studio applies the changes to the active draft in one undo step. Use stderr
with a nonzero exit code to report a failure. The dialog can cancel a plugin.

### Prefabs

Right-click a scene object and choose **Save as Prefab** to save the selected
object and its children as a reusable fragment. **Scene → Instantiate
Prefab** gives each copy unique names and identifiers. The copy can move and
change its tint independently. Use the instance's context menu to open the
definition, refresh from it, revert local placement or tint, apply overrides
to the definition, or detach the copy. Refresh updates the members of a
definition, including nested linked prefabs. A removed member with external
references needs those references resolved before the refresh can finish.

In an included scene, use the **Hierarchy** renderer selector to change the
world you are editing. Object names are scoped to that renderer. Right-click
an object to open its declaring file in Script, edit its hierarchy label, or
reparent it to an object in the same renderer, including objects from nested
includes. The owning drafts hold the object edits, and the entry script holds
the relationships. Save the changed tabs before running the scene.

Export writes the visible scene geometry and supported base-color materials
as OBJ, glTF, or GLB. Export uses the current pose and omits animation tracks.
Keep an OBJ export with its MTL and texture files.


A game entry script can point Studio at an editable scene include with
`-- @scene scene.txt`. Studio opens that file in design view. The game
loads the same declarations through `!include`; press F5 for playtest.
Vector Wing uses this for its static scenery and relay station.

Choose **UI Designer** to edit authored UI declarations, including nested
containers. The canvas uses the actual engine's layout calculation and renders
supported declarations at the chosen preview size. It does not run arbitrary
game functions/loops or execute handlers. Canvas-drawn menus and generated UI
still require **Play Preview**; they are not falsely represented as static widgets.
Legacy `-- @layout` source records retain their existing editing path.

Use **Add Widget** to insert any supported widget. Drag to move, corner-drag to
resize, Ctrl-click for multiple selection, and Escape to cancel a drag. One
release is one source edit and undo step. The toolbar offers zoom, grid/snap,
alignment, sibling ordering, canvas presets, and Flow/Absolute positioning.
Flow positions follow the container; choose Absolute for free positioning.
Responsive percentages remain expressions rather than being replaced by pixels.

Select a widget to edit its applicable Content, Transform and Appearance fields.
Visibility is in the selection header. In **Events**, choose a friendly event
name and use **Add Handler** or **Edit Handler**; the compact Remove action
deletes its assigned handler. New handlers use explicit widget references so
nested scope works. **… → Open in Script** exposes its declaration.
Runtime-dependent expressions remain read-only and may require Play Preview.

Set native-worker breakpoints and watches before launching that worker.
Native breakpoints stop between 4IM3 commands in script jobs. The built-in
sum and path algorithms do not have script command locations.


## UI/UX 2.1 reliability and authoring

New Project prepares and validates files in a temporary sibling directory before
publishing the new project. Failures clean only staging and empty parents created
by that operation. Existing destinations are never overwritten. If publishing
succeeds but opening fails, the project stays on disk and **Open Project** retries
opening it. Previous documents are retained when a workspace switch fails.

Generated starters carry a `-- @studio-template <template name>` editor comment.
With no includes they open in direct authoring mode, so **Add Box** is available.
Adding includes uses the existing included-scene editor; the comment is ordinary
text ignored by the language runtime.

UI Designer right-click actions include Open in Script, Select Parent, Focus
Widget, Switch to Absolute Position, Reset Literal Size, and Play Preview.
Flow widgets can resize using the bottom-right handle while their parent retains
position control. Expression-controlled position/size properties stay protected.
An empty canvas offers Add Panel, Add Button, Add Widget, and a short UI guide.

Welcome and Assets scroll when space is tight; Settings categories have their
own scroll areas. Inspector forms wrap long rows. The legacy Scene/Script toggle
now uses the same mode manager so it cannot swap saved dock visibility.
The first-game guide has expected results, optional term explanations, and saved
progress per project. Restart restarts the guide without deleting project work.

See [the 2.1 verification report](UI21-VERIFICATION.md) for before/after offscreen
captures, measured timings, test results, and native checks marked Not Verified.
The [UI property reference](UI-SPEC.md) specifies controls, data, defaults and limits.


### Windows LuaJIT runtime for source and packaging

Set `IM3_LUA_RUNTIME` to the full path of a trusted Windows x64 OBS-compatible LuaJIT `lua51.dll`, or place the DLL in `editor/dependencies`. Studio also checks beside the source launcher and the standard OBS installation under Program Files. Both packaging files validate the DLL and bundle it. Standalone users can run the packaged programs without installing OBS. Keep the applicable OBS and LuaJIT license notices with redistributed runtime files.
