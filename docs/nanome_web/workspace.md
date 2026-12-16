---
outline: [2, 3]
title: Workspace View
---

# Workspace View

An open workspace: the workspace panel on the right, the 3D view in the middle and the scenes rail on the left.

The workspace's main menus, in the panel's 6 tabs:

<ScreenMap src="nanome-web/workspace-overview.webp" alt="A workspace in Nanome Web" label="Workspace View screen">
<MapCard icon="cube-3d-sphere" title="Workspace tabs" href="#workspace-tabs" side="top" area="0.4,7.6,9.0,5.3">One tab for each open workspace, under the top bar.</MapCard>
<MapCard icon="chevrons-right" title="Workspace panel" href="#workspace-panel" side="top" area="66.2,12.9,33.8,87.1">The workspace's name, project and description, above the 6 tabs.</MapCard>
<MapCard icon="stack-2" title="Entries" href="/nanome_web/entries" side="top" area="66.0,29.9,5.6,5.3">The structures and how each is drawn.</MapCard>
<MapCard icon="hexagon" title="Ligands" href="/nanome_web/ligands" side="top" area="71.7,29.9,5.4,5.3">Every ligand in a table, with properties.</MapCard>
<MapCard icon="message" title="Comments" href="/nanome_web/comments" side="top" area="77.4,29.9,6.6,5.3">Threaded comments.</MapCard>
<MapCard icon="sparkles" title="MARA" href="#mara-tab" side="top" area="84.4,29.9,4.7,5.3">A MARA chat inside the workspace.</MapCard>
<MapCard icon="upload" title="Import" href="/nanome_web/loading" side="top" area="89.4,29.9,4.8,5.3">Loading structures.</MapCard>
<MapCard icon="users" title="Users" href="/nanome_web/collaboration" side="top" area="94.5,29.9,4.4,5.3">Sharing and sending to a headset.</MapCard>
<MapCard icon="box" title="Scenes rail" href="#scenes" side="bottom" area="0.0,12.9,3.1,87.1">The scenes saved in this workspace, on the left.</MapCard>
<MapCard icon="mouse" title="Moving around" href="#moving-around" side="bottom" area="3.2,12.9,62.9,87.1">Rotate, pan and zoom with the mouse or touch.</MapCard>
<MapCard icon="lasso" title="Tool rail" href="#tool-rail" side="bottom" area="62.9,47.0,3.0,19.2">Default, Selection, Measurement and Add a comment, on the view's right edge.</MapCard>
<MapCard icon="player-play" title="Bottom bar" href="#bottom-bar" side="bottom" area="3.5,93.7,39.6,5.7">Point of view, scene stepping and playback, Capture image and viewer settings.</MapCard>
<MapCard icon="mist" title="Sequence viewer" href="#sequence-viewer" side="bottom" area="62.9,93.8,3.0,5.5">The sequences of every entry, for hovering and selecting residues.</MapCard>
</ScreenMap>

## <AppIcon name="chevrons-right" /> Workspace panel {#workspace-panel}

The workspace name, project and description, above the panel's 6 tabs. Buttons in the panel header:

<UiList label="Workspace panel header">
<UiItem icon="chevrons-right" name="Collapse panel">At the top of the panel: collapse it to give the viewer more room.</UiItem>
<UiItem icon="device-vision-pro" name="Open in XR" href="/nanome_web/collaboration#sending-a-workspace-to-a-headset">Send this workspace to Nanome XR on your headset. With other people in the headset's session, choose whether to load it just for you or for everyone.</UiItem>
<UiItem icon="dots" name="More (...)" href="/nanome_web/home#workspaces">Open in new tab, Edit info, Copy shareable link, Duplicate, Open in XR, Move to project, Export analysis and Delete. If you don't own the workspace or its project, Leave takes the place of Delete.</UiItem>
</UiList>

## <AppIcon name="sparkles" /> MARA tab {#mara-tab}

The **MARA** tab: a MARA chat inside the workspace, beside the 3D view.

<ShotRow src="nanome-web/mara-tab.webp" alt="The MARA tab with no chats yet" stack>

<UiList label="MARA tab">
<UiItem icon="messages" name="Chat History" area="2.7,1.4,30.8,7.8">The chats started in this workspace.</UiItem>
<UiItem icon="files" name="Files" area="82.5,1.5,6.9,7.7">The current chat's files. Grayed out until a chat is open.</UiItem>
<UiItem icon="plus" name="New Chat" area="90.3,1.5,6.8,7.7">Start a new chat.</UiItem>
<UiItem icon="paperclip" name="Attach file" area="55.8,87.4,5.9,6.5">Add a file to your message.</UiItem>
<UiItem icon="hexagon" name="Draw SMILES" area="63.7,87.4,5.9,6.5">Open Sketch Molecule, to draw a structure.</UiItem>
<UiItem icon="tool" name="Run tool" area="71.7,87.4,5.9,6.5">Pick a MARA tool to run.</UiItem>
<UiItem icon="route" name="Run workflow" area="79.7,87.4,5.9,6.5">Pick a workflow to run.</UiItem>
<UiItem icon="arrow-up" name="Send" area="87.5,86.2,7.9,8.8">Send your message.</UiItem>
</UiList>

</ShotRow>

Chats started here stay with this workspace, in its **Chat History**. MARA works on this workspace and the scene on screen, so in a question you can refer to the scene as "this scene". For how these chats compare with chats on the Conversations page, see [Chats in a workspace](/mara/conversations#workspace-chats).

For more on what MARA can do, see the [MARA section](/mara/overview).

## <AppIcon name="lasso" /> Tool rail {#tool-rail}

Use the 4 buttons on the right edge of the viewer to choose what a click in the 3D view does. Hover a button to see its name.

<UiList label="Tool rail">
<UiItem icon="droplet" name="Default" href="#default">Hover to highlight a residue, and click to select it. No modes.</UiItem>
<UiItem icon="lasso" name="Selection" href="#selection-tool">Modes: Atom, Residue, Chain.</UiItem>
<UiItem icon="ruler-2" name="Measurement" href="#measurement-tool">Modes: Distance, Angle, Dihedral, Delete.</UiItem>
<UiItem icon="message" name="Add a comment" href="#add-a-comment">Start a comment from the 3D view. No modes.</UiItem>
</UiList>

With the Selection or Measurement tool, pick a mode in the bar that takes the place of the scene controls at the bottom of the viewer. To go back to the Default tool, select <Btn icon="x">Exit tool</Btn> at the end of the bar.

For a click to count, keep the mouse movement to 4 pixels or less between pressing and releasing the button. A longer drag turns or pans the view, so dragging never selects or measures.

<DocVideo src="v2-7/web-hover-select-measure.mp4" caption="Hovering, selecting and measuring in Nanome Web (from the v2.7 release)." />

### <AppIcon name="droplet" /> Default {#default}

<ShotRow src="nanome-web/hover-highlight.webp" alt="A residue on the ribbon highlighted and labeled on hover" stack>

Hover to highlight the whole residue under the cursor, whether the cursor is on an atom, a bond or the ribbon. Click to add that residue to the selection, or to remove it when it's already selected. Click empty space to clear the selection, and double-click to zoom to a residue or an entry.

<UiList label="Hover">
<UiItem icon="droplet" name="Hovered residue" area="34.4,28.0,9.4,11.4">Outlined in blue, with a two-line label: the entry name, then the chain, residue and residue number, such as A|GLY'59. On an atom, the label adds the atom name.</UiItem>
</UiList>

</ShotRow>

The Default tool works like the [Pointer](/nanome_v2/toolspanel#pointer) in Nanome XR.

### <AppIcon name="lasso" /> Selection tool {#selection-tool}

<ShotRow src="nanome-web/selection-chain-selected.webp" alt="Chain A selected in Chain mode, outlined in white">

Pick atoms at the level set in the bar:

<UiList label="Selection modes">
<UiItem icon="atom" name="Atom" area="37.6,92.7,6.1,5.5">One atom. The mode the tool opens in.</UiItem>
<UiItem icon="hexagons" name="Residue" area="43.9,92.7,6.1,5.5">The whole residue.</UiItem>
<UiItem icon="scribble" name="Chain" area="50.4,92.7,6.0,5.5">The whole chain.</UiItem>
<UiItem icon="x" name="Exit tool" area="56.6,92.7,6.1,5.5">Go back to the Default tool.</UiItem>
</UiList>

Hover to outline in blue what a click would pick. Click to add it to the selection, or to remove it when all of it is already selected. Selected atoms are outlined in white. Click empty space to clear the selection.

</ShotRow>

Rotation and zoom pivot on the selection. Select residues in the [sequence viewer](#sequence-viewer) too, and turn the selection into a component with its **Create** button.

In Nanome XR, the [Selection Tool](/nanome_v2/toolspanel#selection-tool) can also select by dragging over atoms. In Nanome Web a drag turns the view.

### <AppIcon name="ruler-2" /> Measurement tool {#measurement-tool}

Measure between atoms. Set what to measure in the bar:

<UiList label="Measurement modes">
<UiItem icon="ruler-measure" name="Distance">Click 2 atoms. The distance, in ångströms to 2 decimal places. The mode the tool opens in.</UiItem>
<UiItem icon="angle" name="Angle">Click 3 atoms. The angle at the second atom, in degrees to 1 decimal place.</UiItem>
<UiItem icon="rotate-clockwise-2" name="Dihedral">Click 4 atoms. The torsion angle around the bond axis from atom 2 to atom 3, in degrees from 0° to 180°, to 1 decimal place.</UiItem>
<UiItem icon="trash" name="Delete">Remove the measurement you click.</UiItem>
<UiItem icon="x" name="Exit tool">Go back to the Default tool.</UiItem>
</UiList>

<ShotRow src="nanome-web/measure-results.webp" alt="A finished distance and angle on the 4CEO ligand">

<Steps>

1. Hover an atom to ring it and label it with the entry, chain, residue and atom name.
2. Click it. A dashed line then follows the cursor and shows the value live. In Angle mode, an arc marks the angle at the second atom.
3. Click the last atom to complete the measurement. Finished measurements stay drawn in the viewer with their values.

</Steps>

<UiList label="Finished measurements">
<UiItem icon="angle" name="Angle" area="28.0,38.0,10.5,4.5">The value, beside the second atom, with lines to the other two.</UiItem>
<UiItem icon="ruler-measure" name="Distance" area="48.5,41.5,13.0,6.0">The value, at the middle of the dashed line.</UiItem>
</UiList>

</ShotRow>

- To cancel the measurement in progress, click empty space or an atom that's already picked.
- Only atoms can be picked, so bonds and ribbons don't get in the way, and hidden atoms can't be measured.
- Measurements are saved in the current scene, so everyone in the workspace sees them, in Nanome Web and in Nanome XR. Editor access required to save one.
- Find them in the CSV files from **Export analysis**, in the workspace's **More (...)** menu.

<Callout type="note" title="Dihedral angles have no sign">

Nanome shows dihedral angles from 0° to 180°. Torsions of −60° and +60° both read 60°, so read the direction of the twist from the structure.

</Callout>

Nanome Web draws measurements the same way as Nanome XR. A distance, an angle and a dihedral look like this:

<ShotRow src="nanome-v2/v2-7/measurement-types.webp" alt="A distance from the 1KV2 ligand to Met109, then an angle and a dihedral on the ligand, one per panel">

<UiList label="Measurement types">
<UiItem icon="ruler-measure" name="Distance" area="11.1,32.4,10.2,37.4">2 atoms, in Å.</UiItem>
<UiItem icon="angle" name="Angle" area="44.9,41.4,11.4,19.3">3 atoms, measured at the second atom, in degrees.</UiItem>
<UiItem icon="rotate-clockwise-2" name="Dihedral" area="76.5,33.6,14.6,17.1">4 atoms: the torsion around the axis from atom 2 to atom 3, in degrees.</UiItem>
</UiList>

</ShotRow>

In **Delete** mode, hover a measurement to turn it red, and click to remove it.

<Accordion title="How the tool picks" teaser="The live line, and a 12-pixel reach in Delete mode.">

- Between clicks, the dashed line ends at the hovered atom. Away from any atom, it follows the cursor at the depth of the first picked atom.
- In **Delete** mode, the cursor picks the measurement whose lines pass closest to it, within 12 pixels on screen.

</Accordion>

### <AppIcon name="message" /> Add a comment {#add-a-comment}

Start a comment from the 3D view, as described on [Comments](/nanome_web/comments).

## <AppIcon name="mouse" /> Moving around {#moving-around}

Mouse and touch controls in the 3D viewer:

<UiList label="Mouse and touch controls">
<UiItem name="Rotate">Left-drag. On a touch screen, a one-finger drag.</UiItem>
<UiItem name="Pan">Right-drag. On a touch screen, a two-finger drag.</UiItem>
<UiItem name="Zoom">Scroll wheel. On a touch screen, pinch.</UiItem>
<UiItem name="Zoom to a residue or entry">Double-click it.</UiItem>
</UiList>

Rotation and zoom pivot on the current selection, or on the highlighted residue under the cursor, so the part being inspected stays in view.

While you're [following someone](/nanome_web/collaboration#following-from-the-web), drag to turn or pan the view as usual. When you let go, the view eases back to theirs.

<Accordion title="Pivot and double-click details" teaser="What the view turns around, and what a double-click frames.">

- Rotation and zoom turn around the center of the selection. With nothing selected, they turn around the center of what's highlighted under the cursor, such as the hovered residue. With nothing under the cursor, they turn around a point in the middle of the view.
- The scroll wheel keeps the same pivot until scrolling pauses for 0.5 seconds, so the view doesn't jump as other residues pass under the cursor.
- Double-click to frame what's highlighted under the cursor: the residue with the Default tool, or the atom, residue or chain with the Selection tool. Double-click inside an entry's bounding box, but off its atoms and ribbon, to frame the whole entry, as long as the box covers less than 75% of the view.

</Accordion>

## <AppIcon name="player-play" /> Bottom bar {#bottom-bar}

At the bottom of the viewer: Settings on the left, the scene controls in the middle and Sequences on the right.

<UiList label="Bottom bar">
<UiItem icon="settings" name="Settings" href="#viewer-settings">The viewer settings.</UiItem>
<UiItem icon="scan-eye" name="Set point of view" href="#point-of-view">Save the current view as the point of view of the active scene.</UiItem>
<UiItem icon="chevron-right" name="‹ 1/1 ›">Step to the previous or next scene. The number shows the active scene and the total.</UiItem>
<UiItem icon="player-play" name="Play scenes" href="#playing-scenes">Play through the scenes in order.</UiItem>
<UiItem icon="camera" name="Capture image">Open the Capture Image card, with sizes from Single column (1050 × 788) to 8K (7680 × 4320) and switches for Include annotations and Include background. To save the image, select <strong>Capture</strong>.</UiItem>
<UiItem icon="mist" name="Sequences" href="#sequence-viewer">Open the sequence viewer, at the bottom right.</UiItem>
</UiList>

### <AppIcon name="settings" /> Viewer settings {#viewer-settings}

<ShotRow src="nanome-web/viewer-settings-themes.webp" alt="The viewer settings with the theme list open">

<UiList label="Viewer settings">
<UiItem icon="settings" name="Settings" area="9.5,87.3,13.4,11.4">At the bottom left of the viewer: open the settings card.</UiItem>
<UiItem icon="sun" name="Toggle night/day skybox" href="#environment-themes" area="14.6,64.0,11.2,9.6">Switch the theme between its day and night versions.</UiItem>
<UiItem icon="view-360" name="Theme" href="#environment-themes" area="27.2,3.7,61.1,70.1">Default, Arctic Cyan, Aurora Green, Black & White, Gold Orange, Island or Pure Black.</UiItem>
<UiItem icon="arrows-maximize" name="Fullscreen" area="14.8,74.6,73.8,10.2">Show the viewer full screen.</UiItem>
</UiList>

The same 7 themes as in Nanome XR.

</ShotRow>

### <AppIcon name="view-360" /> Environment themes {#environment-themes}

Since release 2.7, the background around the structures is a range of procedurally generated mountains in the colors of the theme, with a day and a night version of each theme. Nanome Web draws the same mountains as Nanome XR.

See the viewer in each theme, by day or by night, in the copy of the theme settings below.

<ThemeDemo app="web" />

- Pure Black: plain black by day and by night.
- The theme and the day or night choice change only your own view. Other people in the workspace keep theirs.
- Nanome Web has no floor grid, so it has no Floor switch, and it doesn't show other people's avatars. For the headset's floor, passthrough and avatars, see [Environment](/nanome_v2/environment).

<Accordion title="How the mountains are drawn" teaser="One panorama per theme, redrawn when the theme or day and night changes.">

Each theme has a day palette and a night palette. A palette sets the colors of the sky from the top down to the horizon, the sun, and the ground near and far. Nanome draws layered mountain ridges in these colors into one panoramic image, with the farther ridges fading into the haze at the horizon. It redraws the image only when the theme or the day and night setting changes.

</Accordion>

## <AppIcon name="mist" /> Sequence viewer {#sequence-viewer}

Select the **Sequences** button at the bottom right of the viewer to open the sequences of every entry in the workspace, one row per entry, with chain labels and residue numbers above the letters. Hover a residue to highlight it in 3D and see its name at the top right of the sequence viewer (for example, `4ceo A: GLY 59`). Click residues to select them.

<ShotRow src="nanome-web/sequence-panel.webp" alt="The sequence viewer for 4CEO">

<UiList label="Sequence viewer">
<UiItem icon="mist" name="Sequences" area="1.0,7.1,16.4,12.5">The header, with the number of entries shown.</UiItem>
<UiItem icon="chevron-down" name="Collapse" area="96.2,8.7,1.7,9.3">Fold the sequence viewer away.</UiItem>
<UiItem name="Entry" area="0.6,39.4,4.4,10.9">The entry's name, at the start of its row.</UiItem>
<UiItem name="Chain label" area="13.5,32.4,1.4,8.3">The chain's letter, at the start of each chain.</UiItem>
<UiItem name="Residue numbers" area="13.4,41.7,83.5,6.7">At the start of each chain, on numbers that are multiples of 10, and after a jump of 10 or more in the numbering.</UiItem>
<UiItem name="Missing residues" area="13.4,48.7,36.8,9.0">In gray: residues that are in the sequence but have no atoms in the structure.</UiItem>
<UiItem name="Clear" area="84.0,73.7,6.8,23.7">Empty the selection.</UiItem>
<UiItem name="Create" area="91.2,73.7,7.8,23.7">Make a component from the selection.</UiItem>
</UiList>

</ShotRow>

## <AppIcon name="box" /> Scenes {#scenes}

A saved view of the workspace: its components, annotations, molecule positions and point of view. The rail lists scenes by number. Up to 50 scenes per workspace, and always at least 1.

<ShotRow src="nanome-web/scenes-panel-menu.webp" alt="The scenes rail with a scene menu open">

<UiList label="Scenes rail">
<UiItem icon="chevrons-left" name="Collapse / Expand" area="41.0,5.5,6.8,8.8">At the top: narrow the rail to the scene numbers, or widen it again to show the scene names.</UiItem>
<UiItem icon="box" name="Scene" area="2.4,25.4,17.0,9.2">Select a scene to switch to it.</UiItem>
<UiItem icon="video" name="Recording" href="#recordings" area="34.2,33.2,13.0,7.4">On a scene that holds a recording: the recording's length, such as 0:37.</UiItem>
<UiItem icon="plus" name="New Scene" area="3.9,48.7,28.2,8.8">Add a scene, up to 50 per workspace.</UiItem>
<UiItem icon="pencil" name="Rename" href="#scene-menu" area="42.0,43.4,47.6,13.3">Rename the scene.</UiItem>
<UiItem icon="copy" name="Duplicate" href="#scene-menu" area="42.0,58.4,47.6,13.3">Add a copy of the scene right after it.</UiItem>
<UiItem icon="trash" name="Delete" href="#scene-menu" area="42.0,73.5,47.6,13.3">Delete the scene.</UiItem>
</UiList>

</ShotRow>

- A workspace opens on the scene you last viewed in it, or on its first scene.
- Switching scenes moves your view to the scene's [point of view](#point-of-view), and stops [following](/nanome_web/collaboration#following-from-the-web) anyone you were following.
- Editor access required for creating, renaming, duplicating, deleting and reordering scenes (by dragging them in the rail), and for setting a point of view.

### <AppIcon name="dots" /> Scene menu {#scene-menu}

In each scene's <AppIcon name="dots" /> menu: Rename, Duplicate and Delete.

- **Duplicate**: place a copy right after the original, with its components, annotations, recording, molecule positions and point of view. The copy counts toward the 50-scene limit.
- **Delete**: remove the scene. The last scene in a workspace can't be deleted.

### <AppIcon name="scan-eye" /> Point of view {#point-of-view}

To save your current view as the active scene's point of view, select <Btn icon="scan-eye">Set point of view</Btn> in the bottom bar. Switching to that scene, or opening the workspace on it, brings the view back there. Nanome Web always moves to the point of view when you switch scenes. To turn this off in Nanome XR, use the [scene settings](/nanome_v2/scenespanel#scene-settings).

### <AppIcon name="player-play" /> Playing scenes {#playing-scenes}

Select <Btn icon="player-play">Play scenes</Btn> to play the scenes in order, starting from the current one. Playback also switches to the Default tool.

- A scene without a recording stays on screen for 5 seconds.
- A scene with a recording plays it: the presenter's voice and pointer movements, and any moving, turning or zooming of the scene they did while recording. The next scene starts when the recording ends.
- Playback pauses at the end of the last scene.

<Accordion title="Playback timing" teaser="Point of view first, then 5 seconds or the recording.">

Each scene starts by moving the view to its point of view and pausing 0.8 seconds for it to settle. A scene without a recording then holds for 5 seconds. A scene with a recording lasts as long as its recording. A recording that moved, turned or zoomed the scene starts from the view it recorded, in place of the point of view.

</Accordion>

### <AppIcon name="video" /> Recordings {#recordings}

To give a scene a recorded presentation, use [Add Recording](/nanome_v2/scenespanel#recording-a-scene) in Nanome XR. No recording options in the scene menu in Nanome Web. A scene with a recording shows a red <AppIcon name="video" /> and the recording's length in the rail. Play it back with **Play scenes**.

## <AppIcon name="cube-3d-sphere" /> Workspace tabs {#workspace-tabs}

<UiList label="Workspace tabs">
<UiItem icon="cube-3d-sphere" name="Workspace tab">One for each open workspace, under the top bar.</UiItem>
<UiItem icon="plus" name="New tab">Open another workspace tab.</UiItem>
</UiList>

## <AppIcon name="wifi-off" /> Connection warning {#connection-warning}

When the ping to Nanome's server is 160 ms or more on 2 checks in a row (the app checks every 5 seconds), a yellow warning icon <AppIcon name="alert-triangle" /> appears at the top left of the viewer. From 220 ms it turns into a red <AppIcon name="wifi-off" />. Hover it to see **High ping** and the ping time. A ping warning goes away after 3 checks in a row under 160 ms. The red icon also shows while the viewer reconnects after losing its connection to the session. In that case, hover it to see **Connection lost** or **Reconnecting**.
