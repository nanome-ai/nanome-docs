---
title: How To
---

# How To

## How to enable/disable auto height adjustment

<ShotRow src="howto-page/autoheightsetting.png" alt="The Action Menu with Auto Height Adjust selected and its Enabled toggle open">

Turn Auto Height Adjust on or off from the action menu. If you're having height issues, use this toggle to help troubleshoot them. By default, the toggle is off in Mixed Reality Passthrough and on in virtual reality. If height issues persist, reset your floor height by calibrating your device. On Meta headsets, that means resetting the Boundary (formerly called Guardian).

<UiList label="Action Menu">
<UiItem name="Auto Height Adjust" area="32.7,77.9,30.8,8.4">Open the toggle for auto height adjustment.</UiItem>
<UiItem icon="check" name="Enabled" area="64.4,1.9,29.4,8.6">Turn auto height adjustment on or off.</UiItem>
<UiItem icon="refresh" name="Reset To Default" area="64.4,10.4,29.4,7.3">Set the toggle back to its default.</UiItem>
</UiList>

</ShotRow>

## How to export a molecule for future access or other software

1. Select the structure you want to save.
2. On the Entry List menu, click the [Export button](/nanome1x/navigation/menus#menu-actions).
3. In Save As, name the file and pick the format (.PDB, .SDF or .MMCIF).
4. Under Where, pick Desktop or Documents.
5. Select Export.

## How to load a structure stored on local computer

1. Go to the [Load menu](/nanome1x/navigation/menus#load).
2. Click on [Files](/nanome1x/navigation/menus#my-files) and then select the location (Desktop or Documents) where you saved the structure.
3. You should then see the filename for the structure you saved. Click on the file, then click Load files.

## How to load an MD trajectory file {#how-to-load-a-md-trajectory-file}


Supported MD trajectory files (v1.24): .PDB, .PSE, .DCD, .GRO, .XTC, .TRR. For trajectory support in Nanome v2, see [Supported File Formats](/nanome_web/fileformats#trajectory-molecular-dynamics). 
1. Go to the [Load menu](/nanome1x/navigation/menus#load).
2. Click on [Files](/nanome1x/navigation/menus#my-files). Navigate to the folder that contains your trajectories and press load (you may also have to multi-select the topology file for trajectories generated via GROMACS or Desmond).
3. To play the trajectory once it's loaded, open the Frame Menu with its button on the [Entry List](/nanome1x/navigation/menus#entry-list), shown in [the next section](#how-to-open-the-frame-menu-and-execute-frame-operations).

If a trajectory doesn’t load properly, try reducing its frame count to make it easier to load, and/or exporting it as a multi-model .PDB. Also, please let us know some details about the problematic files, such as the file format type and the number of frames, and we can look into resolving them. 

## How to open the Frame Menu and execute frame operations

<ShotRow src="navigating-page/Entry-Hierarchy.jpg" alt="The Entry List with 6LU7 loaded, and the Frame Menu button on its row" crop="0,0,35.6,100">

Find the entity containing multiple frames that you have loaded on the [Entry List](/nanome1x/navigation/menus#entry-list). Click on the second button from the right on the same row: the [Frame Menu](/nanome1x/navigation/menus#frame-data) Button.

<UiList label="Entry List row">
<UiItem name="Entity row" area="0.7,23.8,34.6,11.1">The entity you loaded, here 6LU7.</UiItem>
<UiItem name="Frame Menu" area="29.5,27.2,3.3,7.6">Second button from the right. Open the Frame Menu.</UiItem>
</UiList>

</ShotRow>

<ScreenMap src="navigating-page/frame_menu_speeds.png" alt="The Frame Menu for 2HIU with the Playback and Edit tabs open" label="Frame Menu">
<MapCard icon="list-details" title="Frames tab" href="#how-to-swap-molecules-from-the-list-of-frames" side="left" area="1.6,14.7,24.3,8.3">Top left. Show the list of frames.</MapCard>
<MapCard icon="chevron-right" title="Previous / Next frame" href="#how-to-change-frame" side="left" area="5.2,25.2,40.8,9.7">The arrow buttons on the left side.</MapCard>
<MapCard icon="tag" title="Meta Data tab" href="#how-to-show-meta-data-on-frame" side="right" area="73.9,14.7,24.3,8.3">Top right. Show the meta data.</MapCard>
<MapCard icon="copy-plus" title="Duplicate frame" href="#how-to-duplicate-a-frame" side="right" area="53.8,66.3,40.5,11.8">On the right side.</MapCard>
</ScreenMap>

### How to change frame

Click on the arrow buttons on the left side of the [Frame Menu](/nanome1x/navigation/menus#frame-data) to change frame.

### How to duplicate a frame 

Click on the Duplicate Frame button on the right side of the [Frame Menu](/nanome1x/navigation/menus#frame-data) to duplicate the current frame.

### How to swap molecules from the list of frames

<ShotRow src="navigating-page/Entry-FrameData2.jpg" alt="The Frame Menu for 2HIU with the Frames and Meta Data tabs open">

<Steps>

1. Click on the Frames Tab Button on the top left to switch to the Frames Tab.
2. Click on one of the models in the list to switch to that molecule.

</Steps>

<UiList label="Frames tab">
<UiItem icon="list-details" name="Frames tab" area="0.7,14.0,24.7,8.3">Top left.</UiItem>
<UiItem name="Model list" area="4.6,36.0,40.9,58.1">One row per frame. Click one to switch to it.</UiItem>
</UiList>

</ShotRow>

### How to show meta data on frame

Click on the Meta Data Tab Button on the top right to switch to Meta Data Tab.

## How to access the MedChem tool and build molecules

Hold down the B Button on the right controller to bring up the [Tools Menu](/nanome1x/navigation/toolsmenu), hover the ray over the [MedChem Tool](/nanome1x/navigation/toolsmenu#medchem-tools) button to the bottom left and release B button.

### How to open the library of molecules 

Click on the [Build Menu](/nanome1x/navigation/toolsmenu#build) Tab Button on the top right of the MedChem menu on the left hand.

### How to build molecules using the MedChem tool

1. Click on a structure on the [Build menu](/nanome1x/navigation/toolsmenu#build) to select it for placement.
2. Overlap the structure on the right controller with an atom on the ligand. Once a yellow outline encloses the atom(s) that you want to build on, press the trigger on your right controller to place the structure.

## How to use the Measurement tool

1. Hold down the B Button on the right controller to bring up the [Tools Menu](/nanome1x/navigation/toolsmenu), hover the ray over the [Measurement Tool](/nanome1x/navigation/toolsmenu#measurement-tool) button to the top right and release B button.
2. Overlap the tip of the tool with the atom that you want to measure and press trigger on the right hand controller to place a measurement point.
3. Do the same action for another atom in order to create a distance measurement between the 2 atoms.

## How to change the color of your avatar

1. Open the [Action Menu](/nanome1x/navigation/actionmenu#action-menu): in VR, press the Y button on the left controller; on desktop, right-click anywhere in the window.
2. Click the Settings button at the bottom of the Action Menu to open the Settings submenu.
3. Click Change My Color to change your avatar's color.

## How to view Windows content in Nanome

<vimg src="howto-page/WindowsContent.gif" alt="Opening Oculus Dash in Nanome and pinning a desktop window beside the menus" />

With the Oculus Rift/Rift S or Oculus Link (Quest connected to a desktop), use Oculus Dash to ‘pin’ windows or your entire desktop in VR and Nanome. That way, you can view Excel sheets, websites, and other 3rd party software while the headset is on, and work in Nanome with your existing desktop apps. Other users in the same room can't see a pinned window, though, so to collaboratively view a PDF file with your colleague in Nanome, [load](/nanome1x/navigation/menus#load) the PDF file into your workspace.

For a tutorial on how to use Oculus Dash to pin windows, see this UploadVR article: [https://uploadvr.com/oculus-dash-windows-button/](https://uploadvr.com/oculus-dash-windows-button/)

## How to capture 2D videos in Oculus Quest

For a tutorial on how to capture 2D videos and retrieve them in Oculus Quest, see this UploadVR article: [https://uploadvr.com/how-to-transfer-screenshots-videos-quest/](https://uploadvr.com/how-to-transfer-screenshots-videos-quest/)

## How to capture 2D videos on PC

For a tutorial on how to capture 2D videos on PC, see this PCMag article: [https://www.pcmag.com/how-to/how-to-capture-video-clips-in-windows-10](https://www.pcmag.com/how-to/how-to-capture-video-clips-in-windows-10)


## How to find the log file of a previous session

<vimg src="howto-page/LogFile.png" alt="The History folder in File Explorer, with log files named by date and time" />

If your session crashes or you encounter any issues in Nanome, go to "C:\Users\\[USERNAME]\AppData\LocalLow\Nanome Inc_\Nanome\History" to retrieve the log file, and send it to us at support@nanome.ai so that we can help you troubleshoot the problem.

If you're using the Oculus Quest or Oculus Quest 2 VR headsets, plug your device into a computer and go to "Quest\Internal shared storage\Android\data\com.Nanome.NanomeCurie\files\History" to access the log file.

To find a session's log file, look for the session's starting time in the file names, which follow the format "YYYY-MM-DD_HH-MM-SS_details.txt".

## How to access Nanome on the Oculus Quest family of headsets

Load Nanome Classic onto the Oculus Quest or Oculus Quest 2 with any of a few different methods. In 2021, Nanome was added to the Oculus App Lab, which Meta has since merged into the Meta Horizon Store. To find it, search for [Nanome Classic](https://www.meta.com/experiences/nanome-classic/2038368596280231/) in the Meta Horizon Store. The animation below shows the 2021 App Lab search on a smartphone.

<vimg src="howto-page/nanome_on_oculus_quest.gif" alt="Searching for Nanome in the Oculus phone app and opening its App Lab page" />

For the easiest install on a Quest, download Nanome Classic from the Meta Horizon Store. For other methods, such as sideloading, see the [Nanome Classic downloads](https://nanome.ai/versions#classic).

## How to use Oculus Dash

<vimg src="howto-page/OculusDash.gif" alt="A person in a headset pinning desktop windows with Oculus Dash" />

For what Oculus Dash does, see [How to view Windows content in Nanome](#how-to-view-windows-content-in-nanome).

## How to access pre-release beta versions of Nanome

Prior to the official release of each new Nanome version, we will make available a beta release on the Steam and Oculus stores. These are strictly beta builds, not meant for regular use. Instead, use them to preview the next version as we are putting the finishing touches on it.

On the Steam store, switch to the beta release by following [this guide](https://partner.steamgames.com/doc/store/application/branches). On the Oculus store, refer to the following GIF. (Switch back to LIVE for the latest stable release.)

<vimg src="howto-page/beta-release-oculus-store.gif" alt="Switching Nanome from the LIVE version to the BETA version on its Oculus store page" />

If you are participating in our Oculus Quest Nanome beta, please request the pre-release beta of the next version by emailing [support@nanome.ai](mailto:support@nanome.ai).

**Reminder:** For collaborative sessions, use the same version of Nanome as everyone else. Otherwise, you can't see each other's lobbies, and some features may not work.

To leave us any feedback on the beta releases, fill out [this form](https://forms.gle/DsTkDCuqAzhP4vJR8).

<!--
## How to load molecules or workspace



## How to save my molecules or workspace

## How to change the display of the molecule

## How to view a Density Map

## How to change the Density Map Configuration

## How to play a trajectory

## How to view docked results

## How to focus on a binding site

## How to build a small molecule

## How to build an animation via frame duplication

## How to measure distances

## How to rotate a bond with measurements

## How to do advanced selection

## How to mutate a residue

## How to align structures through the RMSD plugin

## How to hide the environment

## How to export an image or file

## How to request presenter

## How to change the audio settings

## How to change your name

## How to teleport

## How to build/modify a macro -->
