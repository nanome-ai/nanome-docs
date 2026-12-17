---
outline: [2, 3]
title: Controls
---

# Controls

How to grab, move and scale structures, open the Main Panel, point, select and mute in Nanome XR, on each headset.

<IconGrid label="Controls by device" :cols="3">
<IconCard icon="hand-grab" title="Grab, move and scale" href="#grab-move-and-scale">The same on every headset.</IconCard>
<IconCard icon="headset" title="Quest controllers" href="#meta-quest-controllers">Every button, hand by hand.</IconCard>
<IconCard icon="hand-stop" title="Left-handed mode" href="#left-handed-mode">Swap which hand does what.</IconCard>
<IconCard icon="hand-finger" title="Hand tracking" href="#hand-tracking">Coming in v2.8, for Quest and Galaxy XR.</IconCard>
<IconCard icon="device-vision-pro" title="Apple Vision Pro" href="#apple-vision-pro">Look and pinch.</IconCard>
</IconGrid>

## <AppIcon name="hand-grab" /> Grab, move and scale {#grab-move-and-scale}

To grab, use the grip button on a controller, or pinch on Vision Pro. Pinching to grab on Quest and Galaxy XR is coming in v2.8, with hand tracking.

<UiList label="Grabbing">
<UiItem icon="hand-grab" name="Grab">Move and turn the whole workspace with your hand: all the structures together.</UiItem>
<UiItem icon="arrows-maximize" name="Grab with both hands">Move your hands apart to make the structures bigger, or together to make them smaller, from 0.1 to 10 times Nanome's default size.</UiItem>
<UiItem icon="refresh" name="Turn both hands" href="/nanome_v2/mainpanel#settings-tab">While grabbing with both hands, turn your hands around each other to rotate the workspace. Off when Allow two-handed grab rotation is off in Settings.</UiItem>
<UiItem icon="arrows-move" name="Position Molecules" href="/nanome_v2/mainpanel#components-tab">At the bottom of the Components tab. While it's on, grab a structure to move only that one, though scaling still sizes them all. Editors only.</UiItem>
<UiItem icon="lock-open" name="Grab the Main Panel" href="/nanome_v2/mainpanel">Move the panel. No effect while Lock menu position is on.</UiItem>
</UiList>

No walking or turning with the thumbsticks. To bring a structure closer, grab the workspace and pull it toward you.

## <AppIcon name="headset" /> Meta Quest controllers {#meta-quest-controllers}

The right hand is the dominant hand to start: it holds the current tool. The left is the off hand, with the menu shortcuts and the [Wrist Menu](/nanome_v2/wristmenu). To swap them, use [Left-handed mode](#left-handed-mode).

### Either controller

<UiList label="Either controller">
<UiItem icon="hand-click" name="Trigger, on a panel">Press the button the pointer is on.</UiItem>
<UiItem icon="hand-grab" name="Grip" href="#grab-move-and-scale">Grab.</UiItem>
<UiItem icon="arrows-sort" name="Thumbstick, on a panel">Scroll the panel.</UiItem>
<UiItem icon="circle-dot" name="Thumbstick press">Hold to outline that hand's pointer in your color. Others in the workspace see the outline too, so use it to point something out.</UiItem>
</UiList>

### Right hand (dominant) {#dominant-hand}

<UiList label="Dominant hand">
<UiItem icon="droplet" name="Trigger" href="/nanome_v2/toolspanel">Away from panels, use the current tool. With the Pointer, select or deselect the residue under the pointer.</UiItem>
<UiItem icon="x" name="Trigger, aimed at the sky">Clear the selection, in any tool. Aim the pointer within 30° of straight up, with nothing under it.</UiItem>
<UiItem icon="chevron-right" name="Thumbstick left or right">Away from panels, switch the current tool's mode, for example between Distance, Angle and Dihedral. In the Residue Editor, step through rotamers.</UiItem>
<UiItem icon="ban" name="A and B">Not used.</UiItem>
</UiList>

Tool display on this controller: the current tool's icon, and for a tool with several modes, the mode beside it, between arrows that light up as the thumbstick switches it.

### Left hand (off hand) {#off-hand}

<UiList label="Off hand">
<UiItem icon="menu-2" name="Menu button" href="/nanome_v2/mainpanel">Show or hide the Main Panel, in front of you. Same as the big Wrist Menu button.</UiItem>
<UiItem icon="microphone" name="X" href="/nanome_v2/wristmenu#mute">Mute or unmute your mic. Same as the Wrist Menu's mic button, and no effect while that button is grayed out.</UiItem>
<UiItem icon="sparkles" name="Y" href="/mara/overview">Open MARA, already listening. Press it again while MARA listens to close MARA and drop the recording. A loaded workspace and Editor access required.</UiItem>
<UiItem icon="droplet" name="Trigger" href="/nanome_v2/toolspanel#pointer">Always the Pointer: select or deselect the residue under this hand's pointer, whatever tool the right hand holds.</UiItem>
</UiList>

## <AppIcon name="hand-stop" /> Left-handed mode {#left-handed-mode}

To make the left hand dominant, turn on **Left-handed mode** in the [Settings tab](/nanome_v2/mainpanel#settings-tab). The tool and its display move to the left controller, and the Wrist Menu to the right wrist.

| | Right-handed (to start) | Left-handed |
|---|---|---|
| Current tool | Right trigger and thumbstick | Left trigger and thumbstick |
| Off-hand Pointer | Left trigger | Right trigger |
| Main Panel | Menu button or Wrist Menu | Wrist Menu |
| Mute | X | A |
| MARA | Y | B |
| Wrist Menu | Left wrist | Right wrist |

<Callout type="note" title="No Menu button on the right">

The Menu shortcut follows the off hand. In left-handed mode that's the right controller, which has no Menu button: its button in that spot is the Meta button. So in left-handed mode, open the Main Panel from the Wrist Menu, on the right wrist.

</Callout>

## <AppIcon name="hand-finger" /> Hand tracking <Badge type="info" text="Coming in v2.8" /> {#hand-tracking}

Hand tracking on Quest and Galaxy XR is coming in v2.8. Until then, use controllers with Nanome on these headsets. Gestures planned for v2.8, the same on both headsets:

<UiList label="Hand gestures, coming in v2.8">
<UiItem icon="hand-grab" name="Pinch" href="#grab-move-and-scale">Thumb and index finger together. It will grab, like the grip, and press the button when the hand's ray is on a panel.</UiItem>
<UiItem icon="arrows-maximize" name="Pinch with both hands" href="#grab-move-and-scale">Scaling and rotating, like grabbing with both controllers.</UiItem>
<UiItem icon="hand-finger" name="Point">Index finger out, the other fingers curled. It will hide the hand's ray, and a fingertip will also press panel buttons by touching them.</UiItem>
<UiItem icon="menu-2" name="Wrist Menu" href="/nanome_v2/wristmenu">On the off-hand wrist. A touch from the other hand will open the Main Panel or MARA, or mute your mic.</UiItem>
</UiList>

### <AppIcon name="brand-android" /> Galaxy XR {#galaxy-xr}

Coming in v2.8. Hand tracking on Galaxy XR will need the headset's hand-tracking permission for Nanome.

## <AppIcon name="device-vision-pro" /> Apple Vision Pro {#apple-vision-pro}

Nanome on Vision Pro is a beta, and uses the visionOS pinch. For its window and menus, see the [Vision Pro](/nanome_v2/visionpro) page.

<UiList label="Vision Pro gestures">
<UiItem icon="hand-grab" name="Look and pinch" href="#grab-move-and-scale">Look at a structure and pinch to grab the workspace, then move your hand to move it. To do the same directly, reach out and pinch a structure.</UiItem>
<UiItem icon="arrows-maximize" name="Pinch with both hands" href="#grab-move-and-scale">Scale and rotate.</UiItem>
<UiItem icon="window-maximize" name="Windows">Nanome's panels are visionOS windows: look at a button and pinch to press it.</UiItem>
</UiList>

No Wrist Menu, tool display or button shortcuts in the Vision Pro beta.
