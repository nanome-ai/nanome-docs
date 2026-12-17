---
title: Conversations
outline: [2, 3]
---

# Conversations

Chat with MARA from **Conversations** in Nanome Web's top bar. Its other 2 tabs: the comment threads you watch, and the comments that mention you.

Not listed in Conversations: chats started in a workspace's MARA tab, which stay with that workspace. To compare the two, see [Chats in a workspace](#workspace-chats).

<IconGrid label="Conversations tabs" :cols="3">
<IconCard icon="messages" title="Chat" href="#chat">Chats started on this page, and new ones.</IconCard>
<IconCard icon="message" title="Threads" href="#threads">Comment threads you watch.</IconCard>
<IconCard icon="at" title="Mentions" href="#mentions">Comments that mention you.</IconCard>
</IconGrid>

## <AppIcon name="messages" /> Chat {#chat}

The chats started on this page, newest first: pinned chats at the top, then Today, Past week, Past month, the earlier months of this year, and older years. With no chat open: 3 starting points, a few prompts to try, and the message box.

<ShotRow src="mara/conversations.webp" alt="The Conversations page with the Chat tab open and no chat selected" stack>

<UiList label="Chat page">
<UiItem icon="plus" name="New Chat" area="0.9,15.6,15.0,4.5">Start a new chat.</UiItem>
<UiItem icon="search" name="Search (⌘F)" area="0.9,20.7,15.0,4.6">Search your chat titles. Shortcut on Windows and Linux: Ctrl+F.</UiItem>
<UiItem icon="play" name="Learn the Basics" area="39.1,40.6,11.0,15.4">Play a walkthrough video of Nanome and MARA.</UiItem>
<UiItem icon="message-2-share" name="Open Examples" href="#examples" area="50.7,40.6,10.9,15.4">4 example chats, one for each field.</UiItem>
<UiItem icon="upload" name="Click to upload files" area="62.5,40.6,15.8,15.4">Open a file picker, then choose what to do with the files, such as attach them to the chat or add them to a workspace. Or drop files anywhere on the page to upload them.</UiItem>
</UiList>

Hover a chat in the list for <AppIcon name="pin" /> **Pin**, which moves it to Pinned at the top, and <AppIcon name="trash" /> **Delete**, which asks for a second click.

</ShotRow>

### Message box {#message-box}

<ShotRow src="mara/conversations-message-box.webp" alt="The message box, with prompts to try above it">

<UiList label="Message box">
<UiItem icon="paperclip" name="Attach file" area="72.8,58.0,2.5,18.6">Add a file to your message.</UiItem>
<UiItem icon="hexagon" name="Draw SMILES" area="77.5,58.0,2.5,18.6">Open Sketch Molecule, to draw a structure.</UiItem>
<UiItem icon="tool" name="Run tool" area="82.3,58.0,2.5,18.6">Open Select tool, to pick a MARA tool to run.</UiItem>
<UiItem icon="route" name="Run workflow" area="87.1,58.0,2.5,18.6">Open Select workflow, to pick a workflow to run.</UiItem>
<UiItem icon="arrow-up" name="Send" area="91.3,49.7,4.8,34.4">Send your message.</UiItem>
</UiList>

</ShotRow>

Use the same message box in each workspace's [MARA tab](/nanome_web/workspace#mara-tab).

## <AppIcon name="message-2-share" /> Example chats {#examples}

Click **Open Examples** to see one card for each field, with the tasks its example covers. To open an example chat, click **Open** on its card.

<ShotRow src="mara/open-examples.webp" alt="The 4 example chat cards" crop="0.9,2.7,98.3,95.3">

<UiList label="Example chats">
<UiItem icon="hexagons" name="Cheminformatics" area="2.5,7.3,22.8,86">Calculate molecular properties, analyze SAR data, visualize data.</UiItem>
<UiItem icon="dna2" name="Bioinformatics" area="26.6,7.3,22.8,86">Design protein sequences, align sequences, fold a sequence with ESMFold.</UiItem>
<UiItem icon="microscope" name="Drug Discovery" area="50.8,7.3,22.9,86">Find related structures, find binding pockets, run docking.</UiItem>
<UiItem icon="atom" name="Comp Chemistry" area="74.8,7.3,22.8,86">Process molecular dynamics trajectories, calculate distances, prepare structures.</UiItem>
</UiList>

</ShotRow>

No message box in an example chat, which is marked **Example**. To carry on from one, copy it into your own chats with **Continue this chat with your own copy**, at the bottom.

## <AppIcon name="messages" /> In a chat {#in-a-chat}

<ShotRow src="mara/example-chat.webp" alt="The Cheminformatics - PCA example chat, with a tool step, file links and a plot" stack>

In the header of your own chats: <AppIcon name="pencil" /> **Rename** next to the title, and <AppIcon name="share-2" /> [Share](#sharing).

Above each answer, the tool or workflow MARA ran. To see the tool's inputs and output, expand the step with the <AppIcon name="chevron-right" /> chevron beside it. Files that MARA makes appear as links in the answer, with images and structures under it.

<UiList label="In a chat">
<UiItem icon="files" name="Files" href="#files-panel" area="91.6,1.4,7.8,6.3">The chat's files, tables and context.</UiItem>
<UiItem icon="eye-off" name="hide 1 file" area="18.7,84.1,9,5.5">Hide the file previews under the answer.</UiItem>
</UiList>

</ShotRow>

### 3D viewer {#3d-viewer}

A small 3D viewer inside the chat, for structure files.

<ShotRow src="mara/chat-3d-viewer.webp" alt="Docking poses in the chat's 3D viewer" crop="1.9,2.1,94.7,94.8">

<UiList label="3D viewer">
<UiItem name="First Model" area="4.4,4.6,8.0,7.9">Go to the first model in a file with several, such as docking poses.</UiItem>
<UiItem name="Previous Model" area="12.4,4.6,8.0,7.9">Step back one model.</UiItem>
<UiItem name="Next Model" area="20.4,4.6,8.0,7.9">Step forward one model. On the bar: the model on screen, such as Model 1 / 9.</UiItem>
<UiItem name="Reset Zoom" area="85.5,4.1,9.1,8.9">Fit the structure back into the view.</UiItem>
<UiItem name="Screenshot / State Snapshot" area="85.5,13.1,9.1,9">Save an image or the viewer's state.</UiItem>
<UiItem icon="cloud-download" name="Download" area="90.4,91.0,4.6,4.2">Beside the file's name under the viewer. Download the structure file.</UiItem>
</UiList>

</ShotRow>

### <AppIcon name="share-2" /> Sharing a chat {#sharing}

Set who can see the chat with **Share**, in your own chat's header.

<ShotRow src="mara/share-menu.webp" alt="A chat's Share menu, set to Private">

<UiList label="Share">
<UiItem name="Private" area="39.7,23.8,18.8,13.8">Visible only to you.</UiItem>
<UiItem name="Org" area="59.4,23.8,14.1,13.8">Visible to members of your organization. Offered when you're in an organization.</UiItem>
<UiItem name="Public" area="74.1,23.8,17.2,13.8">Visible to anyone with the link.</UiItem>
<UiItem icon="copy" name="Copy Link" area="64.2,62.5,25.9,13.3">Copy a link to the chat. On a Private chat, Copy Link first switches the chat to Org, or to Public if you're not in an organization.</UiItem>
</UiList>

</ShotRow>

For anyone else who opens a shared chat: a **View Only** label, the owner's name under the title, and no message box.

No Share button for chats in a workspace's MARA tab.

### <AppIcon name="files" /> Files panel {#files-panel}

Click **Files** to open a panel on the right with 3 sections.

<ShotRow src="mara/files-panel.webp" alt="The Files panel with 6 files, the Tables section and Context">

<UiList label="Files panel">
<UiItem name="Files" area="3.4,1.7,93,48.1">Every file in the chat, uploaded or made by MARA. Tick files to act on several at once.</UiItem>
<UiItem icon="dots-vertical" name="More (⋮)" area="79.8,9.7,5.6,3">On a file: Add to Workspace and Download. In your own chats, also Open as Data Table (CSV and SDF files) and Delete.</UiItem>
<UiItem icon="file-arrow-right" name="Add to Workspace" area="3.1,55.8,46.5,4.6">Load the ticked files into a workspace.</UiItem>
<UiItem icon="cloud-download" name="Download" area="50.7,55.9,9.4,4.4">Download the ticked files.</UiItem>
<UiItem icon="trash" name="Delete" area="61,55.8,9.7,4.6">Delete the ticked files.</UiItem>
<UiItem icon="table" name="Tables" href="/mara/features#tables" area="3.1,74.8,93.3,15.8">Data tables for the chat. Drop CSV or SDF files here to make them tables, or ask MARA to make one from a file.</UiItem>
<UiItem name="Context" area="3.3,93,93.2,5.3">Values from tool results and the conversation that MARA keeps for this chat. Editable in your own chats.</UiItem>
</UiList>

</ShotRow>

## <AppIcon name="sparkles" /> Chats in a workspace {#workspace-chats}

Start a chat either on this page or in a workspace's [MARA tab](/nanome_web/workspace#mara-tab). Each chat stays where it started, with no control in the app for moving it from one to the other.

| | Conversations | MARA tab |
|---|---|---|
| **Listed in** | This page | Chat History |
| **Workspace** | None attached | This one |
| **File link** | Open beside the chat | Choose where to open it |
| **Files** | A side panel, with Tables | In place of the chat |
| **Add to Workspace** | Choose the workspace | Choose the workspace |
| **Rename, Pin, Share** | Yes | No |

A chat on this page has no workspace attached, but MARA's Nanome tools can still make a workspace and load files into it. In both kinds of chat, choose which workspace to load into when you use **Add to Workspace** in Files. In the MARA tab, the workspace you're in isn't filled in for you.

In the MARA tab, say "this scene" or "this workspace" in a question. The chat belongs to the workspace it started in, and each message also tells MARA which scene is on screen. In the chat below, the question names no workspace, and MARA runs Export Entry from Nanome Workspace on this one.

<ShotRow src="mara/workspace-chat.webp" alt="A chat in a workspace's MARA tab, with a tool step and a file link">

<UiList label="Chat in the MARA tab">
<UiItem icon="messages" name="Chat History" area="2.4,2.6,42.6,6.6">The open chat's title, and a list of the chats started in this workspace. Hover one for <Btn icon="trash">Delete</Btn>, which asks for a second click.</UiItem>
<UiItem icon="files" name="Files" area="82.5,2.7,6.7,6.5">Show the chat's files and context in place of the chat. To return to the chat, click <Btn icon="arrow-left">Back</Btn>.</UiItem>
<UiItem icon="plus" name="New Chat" area="90.4,2.7,6.7,6.5">Start another chat in this workspace.</UiItem>
<UiItem icon="tool" name="Tool step" area="3.5,38.0,63.3,4.0">The tool MARA ran. To see the tool's inputs and output, click the chevron beside it.</UiItem>
<UiItem icon="file" name="File link" href="#open-file-in" area="25.0,44.2,19.6,4.3">Choose where to open the file.</UiItem>
</UiList>

</ShotRow>

### Opening a file from the MARA tab {#open-file-in}

In the MARA tab, click a file link to open a dialog with 4 choices. On this page, the same click opens the file beside the chat.

<ShotRow src="mara/open-file-in.webp" alt="The dialog that asks where to open 4ceo.pdb">

<UiList label="Open file in">
<UiItem icon="cube-3d-sphere" name="This Workspace" area="7.3,27.3,85.4,13.6">Load the file into this workspace.</UiItem>
<UiItem icon="cube-3d-sphere" name="Other Workspace" area="7.3,43.7,85.4,13.6">Open the <strong>Add to Workspace</strong> dialog, to pick another workspace.</UiItem>
<UiItem icon="eye" name="Quick Preview" area="7.3,60.1,85.4,13.6">Show the file in a window, without loading it into the workspace.</UiItem>
<UiItem icon="cloud-download" name="Download" area="7.3,76.6,85.4,13.6">Download the file.</UiItem>
</UiList>

</ShotRow>

## <AppIcon name="message" /> Threads {#threads}

The comment threads you watch, from all your workspaces. Each row shows who started the thread, the workspace, the first comment and the number of replies. Click a row to open the thread on the right. In a thread's menu: **Unwatch thread**, or **Watch thread** on one you don't watch.

<ShotRow src="mara/threads.webp" alt="The Threads tab with a thread open" stack>

<UiList label="Threads">
<UiItem icon="mail" name="Unread" area="1.1,8.6,8.7,5.1">Show only threads with comments you haven't read.</UiItem>
<UiItem icon="search" name="Search (⌘F)" area="10,8.6,14,5.4">Search the threads. Shortcut on Windows and Linux: Ctrl+F.</UiItem>
<UiItem name="Open Workspace" area="87.7,8.5,11.7,5.5">Open the thread's workspace.</UiItem>
<UiItem name="Reply in thread" href="/nanome_web/comments" area="33.8,91,58.1,8">Add a reply, the same as in the workspace's Comments tab.</UiItem>
</UiList>

</ShotRow>

## <AppIcon name="at" /> Mentions {#mentions}

The comments that mention you, with the same **Unread** filter and search as Threads.
