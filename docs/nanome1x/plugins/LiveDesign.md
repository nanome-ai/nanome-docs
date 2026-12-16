---
title: LiveDesign
---

# LiveDesign

## Authentication

Set up an authentication token so this Nanome plugin can interact with LiveDesign.

<ShotRow src="plugins-page/livedesign/main.jpg" alt="The LiveDesign Login menu with its three steps">

The login menu, the first time you start the plugin:

<UiList label="LiveDesign Login">
<UiItem name="1. Login to LD" area="4.4,11.7,91.5,17.0">Open the Nanome web browser to log in to LiveDesign.</UiItem>
<UiItem name="2. Get Auth Token" area="4.4,28.9,91.5,16.7">Open a web page with your token.</UiItem>
<UiItem name="Auth Token" area="4.4,61.5,91.5,17.3">The field under "3. Paste Auth Token Below", where the token goes.</UiItem>
<UiItem name="Login with Token" area="4.4,81.5,91.5,14.0">Log in with the pasted token.</UiItem>
</UiList>

</ShotRow>

First, click "Login to LD" to open the Nanome web browser. There, log in to LiveDesign with your usual credentials.

<vimg src="plugins-page/livedesign/okta.jpg" alt="The LiveDesign Login menu beside the Nanome web browser open to a sign-in page, with the keyboard below" />

<ShotRow src="plugins-page/livedesign/token.jpg" alt="The Nanome web browser with a blank page, the keyboard open below it and Copy circled in red">

Once logged in, click "Get Auth Token" to open a web page with your token.

If the keyboard is not opened, click on the keyboard icon on the lower left part of the web browser, then click to select the whole token string and click the "Copy" button next to the keyboard.

<UiList label="Web browser">
<UiItem icon="keyboard" name="Keyboard" area="8.3,68.5,5.8,5.5">Lower left of the web browser. Open the keyboard.</UiItem>
<UiItem icon="copy" name="Copy" area="8.9,79.7,6.0,5.7">Copy the selected token.</UiItem>
</UiList>

</ShotRow>

<ShotRow src="plugins-page/livedesign/token_paste.jpg" alt="The LiveDesign Login menu above the keyboard, with Paste circled in red">

Then, on the LiveDesign plugin, click on the "Auth Token" input field, just under the "Paste Auth Token Below" text. When the keyboard appears, use the "Paste" button to paste the authentication token.

<UiList label="Paste the token">
<UiItem name="Auth Token" area="34.1,41.4,45.7,13.7">Click here first to open the keyboard.</UiItem>
<UiItem icon="clipboard" name="Paste" area="5.1,81.9,9.2,12.9">Paste the token into the field.</UiItem>
</UiList>

</ShotRow>

Lastly, click "Login with Token" to open this menu:

<vimg src="plugins-page/livedesign/main_page.jpg" alt="The LiveDesign Plugin menu with empty Project Name, LiveReport Name and 3D column lists, asking you to select a project, a LiveReport and a 3D column" />

Repeat this login once every 30 days, since LiveDesign tokens refresh every 30 days. Until then, the plugin reuses the token.

## Usage

Load molecular data from LiveDesign, or send ligand poses to a LiveReport.

## Load data from LiveDesign

<ShotRow src="plugins-page/livedesign/unfiltered.jpg" alt="The LiveDesign Plugin menu with the LiveReport list open and unfiltered">

To load data from LiveDesign, first select a Project name in the list of projects (the first 50 projects only). If the project you want isn't listed, type the first letters of the project name in the "Project filter" input field to show only projects whose names contain those letters.

Similarly, select a LiveReport name and 3D columns. To filter both, type in the input fields above the dropdown menus.

<UiList label="Plugin menu">
<UiItem name="Project filter" area="0.5,8.9,29.0,8.5">Type the first letters of a project name.</UiItem>
<UiItem name="Project Name" area="0.5,19.3,29.0,8.7">The list of projects, showing the one you picked, here Project 1.</UiItem>
<UiItem name="LiveReport filter" area="30.0,8.9,38.9,8.5">Filter the LiveReport names.</UiItem>
<UiItem name="LiveReport Name" area="30.0,19.3,38.9,45.4">The list of LiveReports, open here.</UiItem>
<UiItem name="3D column filter" area="69.4,8.9,29.0,8.5">Filter the 3D columns.</UiItem>
<UiItem name="3D column" area="69.4,19.3,29.0,8.7">The list of 3D columns.</UiItem>
</UiList>

</ShotRow>

Example of unfiltered (above) and filtered LiveReport names:

<vimg src="plugins-page/livedesign/filtered.jpg" alt="The LiveDesign Plugin menu with wee typed in the LiveReport filter, leaving only Wee1 Data Snapshot in the list" />

<ShotRow src="plugins-page/livedesign/preview.jpg" alt="The entity list, with a larger preview of a compound's 2D picture">

Now, a list of entities presented in rows should be displayed. Hover over the compound 2D picture to get a larger preview of the image.

To show only part of the entity list, filter entity names with the "Entity names" input field.

<UiList label="Entity list">
<UiItem name="Compound picture" area="4.6,37.9,16.0,23.5">Hover over it for a larger preview.</UiItem>
<UiItem name="Larger preview" area="31.1,37.2,37.9,54.0">Visible while you hover.</UiItem>
<UiItem name="Entity names" area="2.5,28.4,78.0,8.6">Filter the entity list.</UiItem>
<UiItem name="Check box" area="22.2,47.2,3.6,5.4">Select the entity.</UiItem>
<UiItem name="Select all" area="6.3,91.4,20.4,8.4">Select every entity.</UiItem>
<UiItem name="Load" area="41.1,91.4,13.6,8.4">Load the 3D data of the selected entities into Nanome.</UiItem>
<UiItem name="Send to LiveDesign" href="#send-3d-poses-to-livedesign" area="63.1,91.4,31.7,8.4">Send selected ligand poses to the LiveReport.</UiItem>
</UiList>

</ShotRow>

<ShotRow src="plugins-page/livedesign/column.jpg" alt="The LiveDesign Plugin menu with two added column filters, Lot Scientist and Glide Docking">

Click the "+" sign to add up to 2 descriptive columns, and filter entities using the added column:

<UiList label="Added columns">
<UiItem icon="plus" name="Add column" area="93.9,79.2,4.4,16.8">The "+" sign. Add a descriptive column, up to 2.</UiItem>
<UiItem name="Column filter" area="35.1,74.7,25.3,23.9">One for each added column, such as Lot Scientist. Filter entities by that column.</UiItem>
</UiList>

</ShotRow>

Select one or more entities and click "Load" to retrieve their 3D data and display them in Nanome:

<vimg src="plugins-page/livedesign/loaded.jpg" alt="V35000 checked in the LiveDesign Plugin menu and loaded into the Entry List, beside the protein in the workspace" />

<ShotRow src="plugins-page/livedesign/advanced.jpg" alt="The Entry List with the Advanced Menus button circled in red">

A single entry for poses of the same ligand, containing several frames. To change frames, click the advanced menu here:

<UiList label="Entry List">
<UiItem name="Advanced Menus" area="77.8,29.0,5.8,5.8">On the entry's row. Toggle advanced menus such as Frames.</UiItem>
</UiList>

</ShotRow>

<ShotRow src="plugins-page/livedesign/advanced2.jpg" alt="The advanced menu for V35000 beside the Entry List, with the next frame arrow circled in red">

<UiList label="Advanced menu">
<UiItem icon="chevron-left" name="Previous frame" area="49.0,19.2,4.7,8.7">Go back one frame.</UiItem>
<UiItem icon="chevron-right" name="Next frame" area="65.8,19.1,4.9,9.2">Go to the next frame. The counter shows the frame, here 1/3.</UiItem>
</UiList>

</ShotRow>

## Send 3D poses to LiveDesign

To upload to LiveDesign, first select the ligand(s) you want to send, then open the LiveDesign plugin, select the Project and the LiveReport you want to upload to.
Lastly, click on the "Send to LiveDesign" button.

If the LiveReport already contains the uploaded ligand, find the poses on that ligand's row, in the "Nanome Upload (3D)" column.
If not, find them on a new row, in the "Nanome Upload (3D)" column.

<vimg src="plugins-page/livedesign/sending.jpg" alt="The Entry List with V35000_modif selected, beside the LiveDesign Plugin menu set to Project 1 and the TestImport LiveReport" />
<vimg src="plugins-page/livedesign/ld.jpg" alt="A LiveReport in LiveDesign with the sent pose in the Nanome Upload (3D) column of the V35000 row" />

## Experiencing issues or not seeing the plugin?
Contact our team at support@nanome.ai for help, and we'll get back to you soon.
