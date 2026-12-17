---
title: Stack Studio
---

# Stack Studio

*A drag and drop interface for creating Plugin Menus*

A GUI for creating plugin user interfaces that appear before users in Nanome. The 2 major components of a typical Nanome plugin: the plugin scripts, which contain the behavior and computation of the plugin, and the plugin UI, which is what the user sees and accesses in Nanome software. To create a sophisticated Nanome plugin, expect to both write the script and create the UI.

## Get Started

Send feedback to bugs@nanome.ai or chat with us in our Slack user group (https://nanome.ai/slack).

### Download Stack Studio

<a href="https://nanome.s3-us-west-1.amazonaws.com/installers/StackStudio/StackStudio_v5.2_Windows.zip" class="btn">Windows Download</a>
<a href="https://nanome.s3-us-west-1.amazonaws.com/installers/StackStudio/StackStudio_v0.5_Mac.zip" class="btn">Mac Download</a>


1. Download Stack Studio and extract the zip file. If you can't extract it, use an archiver such as [7-Zip](https://www.7-zip.org/download.html).

2. Once you extract the file, open Stack Studio from the extracted folder (StackStudio.exe on Windows). The interface once it's running:
<vimg src="plugins-page/pluginator/stackstudio.JPG" alt="Stack Studio on first launch, with an empty menu view, the Outline, and the Editor reading Create a Menu" />

3. Create a JSON file at your preferred location. Copy the [RMSD plugin menu JSON](https://raw.githubusercontent.com/nanome-ai/plugin-rmsd/master/plugin/rmsd_pluginator.json) into the JSON file.

4. Open the **File** menu in Stack Studio and choose **Import**, then pick the JSON file that you just created.
<vimg src="plugins-page/pluginator/import.JPG" alt="The File menu with Import highlighted" />

5. The interface once the JSON file is loaded:
<vimg src="plugins-page/pluginator/rmsd.JPG" alt="Stack Studio with the RMSD plugin's menu in the menu view and its nodes in the Outline" />

6. The menu of Nanome's first-party plugin, RMSD. Try changing it to get a rough idea of how Stack Studio works.

## Workspace

<vimg src="plugins-page/pluginator/new1.JPG" alt="The Stack Studio workspace with a new menu titled Header, the Root node in the Outline, and the Editor on the Layout tab" />

### Menu View

<vimg src="plugins-page/pluginator/menu.JPG" alt="The menu view with an empty menu titled Header" />

A 2D interactable preview of the menu that you are creating, updated right away as you change the menu. Use your mouse to interact with interactable menu contents such as buttons and sliders in the preview, to check their visual behavior such as highlight color. However, since this is only a preview, interacting with the menu will not trigger any function.

### Outline View

<vimg src="plugins-page/pluginator/outline.JPG" alt="The Outline view with the Root node, and the Add Node and Delete Node buttons" />

A view of the hierarchy in which Nanome plugin UI is managed. Each component in the menu is called a node. A node can't be larger than its parent node. Collapse or expand a node that contains multiple children nodes. Toggle a node's visibility with its eye icon, and drag a node to move it to a new parent.

### Editor View

<vimg src="plugins-page/pluginator/editor.JPG" alt="The Editor view on the Content tab, with an Add Content button" />

Options for a node's layout and content, and for the menu size, organized into 3 tabs. Click a tab to switch the view, and click a node in the Outline to pick the node to edit.

#### Layout Tab

<vimg src="plugins-page/pluginator/layout.JPG" alt="The Layout tab for the Root node, with Name, Orientation, Sizing Type, Padding and other settings" />

In the Layout tab, change the way children nodes are laid out under the node that you are editing.

#### Content Tab

<vimg src="plugins-page/pluginator/content.JPG" alt="The Content tab for a node with no content, showing only Add Content" />

In the Content tab, change the properties of a node's content. The properties that get displayed here depend on the type of the content. No content in a new node by default. Click **Add Content** to give it content.

<vimg src="plugins-page/pluginator/button_content.JPG" alt="The Content tab for a button named newButton, with its Text, Icon, Mesh, Outline and Tooltip settings" />

When a node is assigned a content type, view and edit its properties, such as name and padding. Above: the properties of a button. For each content type, see [UI Components](#ui-components).

#### Window Tab

<vimg src="plugins-page/pluginator/window.JPG" alt="The Window tab with the title Header, width 0.7 and height 0.6" />

In the Window tab, change the menu window title and size. This tab changes the menu window properties, so it's independent from the node you selected to edit.

## UI Components

<vimg src="plugins-page/pluginator/contenttype.JPG" alt="The Add Content menu: Button, Mesh, Slider, List, Image, Label, Text Input and Loading Bar" />

The contents currently available when you add content to a new node.

### Button

<vimg src="plugins-page/pluginator/button.JPG" alt="A menu with one button that reads Button" />

The fundamental interactable component of a plugin menu. When clicked on, a button sends an event to the plugin script with its name as payload. A button can include 5 sub-components, all of them optional: __Text__, __Icon__, __Mesh__, __Outline__, __Tooltip__. A button contains 5 states: __Idle__, __Selected__, __Highlighted__, __Both__, __Unusable__. Customize the properties, such as color and visibility, of all 5 sub-components under all 5 states.

### Mesh

<vimg src="plugins-page/pluginator/mesh.JPG" alt="A menu filled with a solid blue mesh" />

A solid chunk that serves as a background, in a color you can customize.

### Slider

<vimg src="plugins-page/pluginator/slider.JPG" alt="A menu with a slider set partway" />

An interactable component that sends the current slider position to the plugin script. Useful for letting the plugin user change a value.

### List

<vimg src="plugins-page/pluginator/list.JPG" alt="A menu with a list of numbered tiles in 2 columns and a scroll bar" />

A two-dimensional grid of children nodes that have to be assigned and managed during runtime in the plugin script. A way for the plugin to dynamically generate a menu of contents.

### Image

<vimg src="plugins-page/pluginator/image.JPG" alt="A menu showing an image of a worker in a hard hat" />

A 2D image, in a color you can change.

### Label

<vimg src="plugins-page/pluginator/label.JPG" alt="A menu with a label that reads Label" />

Static text that users can't interact with.

### Text Input

<vimg src="plugins-page/pluginator/textinput.JPG" alt="A menu with a text input that reads Type your text here" />

A text input field, whose content is sent to the plugin script when the text is submitted.

### Loading Bar

<vimg src="plugins-page/pluginator/loadingbar.JPG" alt="A menu with a loading bar about a quarter full" />

A horizontal bar that can be empty or filled by a solid color that represents progress. Mainly used to indicate progress for plugins that can take a longer time to run.

## Integrate a Plugin Menu

To integrate a menu made with Stack Studio into a plugin:

### 1. Export the plugin menu as a JSON file

<vimg src="plugins-page/pluginator/export.jpg" alt="The File menu with Export highlighted" />

Open the **File** menu and choose **Export**.

### 2. Place the exported JSON file in the folder where you are creating your plugin

<vimg src="plugins-page/pluginator/integrate.JPG" alt="File Explorer showing a plugin folder with __init__.py, My_Plugin.py and the exported plugin_menu.json" />

Check that this is the same folder as the plugin script that you are writing.

## Hotkeys
__ctrl-n__: spawn a new menu

__n__: add a node

__c__: add a content

__1,2,3__: switch tabs in the Editor

__up, down__: change selected node to the one above, below

__left, right__: change selected node to parent, child

__ctrl-up, ctrl-down__: move selected node up/down

__ctrl-left, ctrl-right__: deparent, parent selected node

__ctrl-c, ctrl-x, ctrl-v__: copy, cut, paste selected node

__ctrl-shift-c, ctrl-shift-v__: copy node to clipboard, paste node from clipboard

__ctrl-s, ctrl-o__: export, import

__F2__: rename selected node

__delete, backspace__: delete selected node
