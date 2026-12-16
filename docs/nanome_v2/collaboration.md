---
title: Collaboration
---

# Collaboration and Managing Structures

A workspace: the structures, their representations, scenes, comments and permissions, in one place where several people can work at once. Manage workspaces from the Workspaces tab of the Main Panel and in Nanome Web.

<IconGrid label="Working together" :cols="3">
<IconCard icon="share" title="Permissions" href="#permissions">Viewer, Editor, Owner or None.</IconCard>
<IconCard icon="users-group" title="Invitations and join requests" href="#invitations-and-join-requests">Invite a colleague in, or ask to join them.</IconCard>
<IconCard icon="layout-grid" title="Load for All vs. Load" href="#load-for-all-vs-load-for-me">Move everyone to the next workspace, or just you.</IconCard>
<IconCard icon="crown" title="Spotlight and follow" href="#spotlight-and-follow">Show your view, or step into someone else's.</IconCard>
<IconCard icon="hierarchy" title="Structures and scenes" href="#structures-and-scenes">What to know when several people share a session.</IconCard>
</IconGrid>

## <AppIcon name="share" /> Permissions {#permissions}

Who can open a workspace and who can change it. Set permissions with <Btn icon="share">Share</Btn> in the [Users tab](/nanome_v2/mainpanel#share) or the left sidebar.

<ShotRow src="nanome-v2/v2-7/users-tab-share-dialog.webp" alt="The Share dialog with the workspace code and the people with access" crop="9.6,20.0,81.0,60.4">

<UiList label="Permission levels">
<UiItem name="Viewer" area="55.7,31.5,19.4,6.4">Chosen from the same menu as Editor. Can look around, select, point, read comments, follow, spotlight their own view and move between scenes.</UiItem>
<UiItem name="Editor" area="55.7,31.5,19.4,6.4">Can make every change and invite others to view or edit.</UiItem>
<UiItem name="Owner" area="58.0,55.0,9.6,4.0">The same as Editor, and can remove people and delete the workspace.</UiItem>
<UiItem name="Project Owner" area="58.0,48.0,18.8,4.0">Access that comes from the workspace's project, shown as Project Viewer, Editor or Owner. Managed in Nanome Web.</UiItem>
<UiItem name="None" area="68.5,22.9,19.4,6.3">The global level for a private workspace. Open only to people added by email, or with access to its project.</UiItem>
</UiList>

</ShotRow>

<Callout type="note" title="What Viewers can't do">

Viewers can't measure, edit structures or representations, or use the Interactions, Builder, Torsion, Residue Editor or MARA tools. A Collab seat: Viewer access in Nanome XR, whatever its level in the workspace. A free license: Nanome Web only.

</Callout>

## <AppIcon name="users-group" /> Invitations and join requests {#invitations-and-join-requests}

Start both from **Users in organization**, in the Users tab.

<UiList label="Invitations and join requests">
<UiItem icon="plus" name="Invite">Beside a colleague: invite them to your workspace.</UiItem>
<UiItem icon="login" name="Join">Go to the colleague's workspace. Without access, send the colleague a join request, so the button is off when the colleague has less than Editor access there.</UiItem>
</UiList>

When a colleague invites you, answer **Join Workspace?** with <Btn icon="x">Refuse</Btn> or <Btn icon="check">Accept</Btn>. When a colleague asks to join you, accept the request as <Btn icon="eye">Viewer</Btn> or <Btn icon="edit">Editor</Btn>, or <Btn icon="ban">Deny</Btn> it.

## <AppIcon name="layout-grid" /> Load for All vs. Load {#load-for-all-vs-load-for-me}

<UiList label="Loading a workspace">
<UiItem icon="users-group" name="Load for All">Bring everyone in your current session with you to the next workspace.</UiItem>
<UiItem icon="user" name="Load">Go alone, and leave the others in their current workspace.</UiItem>
</UiList>

Along the way, 3 popups can appear:

<Tabs :labels="['Need Permissions', 'Loading Workspace', 'Load from Web']" :ids="['need-permissions', 'loading-workspace', 'load-from-web']">
<Tab>

When some people in your session don't have access, **Load for All** shows a **Need Permissions** prompt that reads "Some users cannot access the workspace". Add them as <Btn icon="eye">Viewers</Btn> or <Btn icon="edit">Editors</Btn>, or <Btn icon="x">Cancel</Btn>.

</Tab>
<Tab>

People moving with you see a **Loading Workspace** notice, "[User] is moving all to [Workspace]", with <Btn icon="x">Cancel</Btn> to stay behind or <Btn icon="arrow-right">Go Now</Btn> to go straight away. If they do nothing, they join the new workspace.

</Tab>
<Tab>

A workspace sent from Nanome Web with **Open in XR** opens straight away when you're alone. With other people in your session, choose <Btn icon="user">Just Me</Btn> or <Btn icon="users">Load for All</Btn> in the **Load from Web** prompt.

</Tab>
</Tabs>

## <AppIcon name="crown" /> Spotlight and follow {#spotlight-and-follow}

Follow another person to see their view and their scene. When others follow you, you're the spotlight.

<SpotlightDemo />

For the controls, see [Spotlight Mode](/nanome_v2/scenespanel#spotlight-mode) on the Scenes Panel page.

Even when nobody is following, point at a structural feature and everyone sees your pointer on that same feature, since pointers point relative to the structures.

No designated presenter needed: anyone can spotlight and follow, Viewers included, and Editors can move structures freely, much like editing a shared document. Step into a colleague's view to see exactly what they're asking about.

<Accordion title="Changes in 2.7" teaser="Followers see the leader's tools and edits live.">

Since release 2.7, when you follow someone, you see their current tool and mode, what they hover and select, and their edits as they happen, including ligand building, torsion changes and rotamers. If they're following another person, the chain leads you to the person at the end.

</Accordion>

## <AppIcon name="hierarchy" /> Structures and scenes {#structures-and-scenes}

Details for when several people work in the same session:

- Structures organized into entries and components, listed in the Components tab.
- Every entry hidden at the start of a new scene. To bring back an entry's default components, select its eye in the Components tab.
- A duplicated scene: identical to the scene it came from.
- To show your selection to the others in your color, turn on **Share selection** in the Selection Tool.
