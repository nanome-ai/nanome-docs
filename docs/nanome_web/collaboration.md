---
title: Users & Sharing
---

# Users & Sharing

Use a workspace's **Users** tab to control who can open it and what they can change, and to send it to colleagues in Nanome XR. In the 3D view, see other people's pointers and follow someone's view.

<ScreenMap src="nanome-web/users-tab.webp" alt="The Users tab" label="Users tab">
<MapCard icon="device-vision-pro" title="Open in XR" href="#sending-a-workspace-to-a-headset" side="top" area="82.5,4.2,4.3,2.5">Send the workspace to your headset.</MapCard>
<MapCard icon="cube-3d-sphere" title="Join via Code" href="#join-via-code" side="right" area="2.5,29.9,95,8.6">The workspace code and Copy link.</MapCard>
<MapCard icon="link" title="Link access" href="#link-access" side="right" area="2.5,38.9,95,13.1">What opening the code or link allows.</MapCard>
<MapCard icon="user-plus" title="Adding people" href="#adding-people" side="right" area="2.5,54.1,95,21">Invite by email as Viewer or Editor.</MapCard>
<MapCard icon="share" title="Roles" href="#roles" side="right" area="85.4,70.5,12.0,4.4">Owner, Editor, Viewer or None, and what each can do.</MapCard>
<MapCard icon="device-vision-pro" title="Queue for All" href="#sending-a-workspace-to-a-headset" side="bottom" area="2.5,92.3,27.4,5.8">Send the workspace to every member in Nanome XR.</MapCard>
</ScreenMap>

## <AppIcon name="share" /> Roles {#roles}

What someone can do in a workspace. Find each person's role beside their address in the Users tab, and your own in the **Access** column on the Home page.

<UiList label="Roles">
<UiItem name="Owner">The person who creates a workspace. Each workspace has 1 Owner, who can do everything an Editor can and can't be removed from it.</UiItem>
<UiItem name="Editor">Can change the workspace.</UiItem>
<UiItem name="Viewer">Can open the workspace, look around, follow and spotlight without changing it.</UiItem>
<UiItem name="None">No access. The role of someone who isn't a member of the workspace or its project, while Link access is Members only and Public workspace is off.</UiItem>
</UiList>

On a free license, you open workspaces that others own as a Viewer, even when you're added as an Editor. For the other limits, see [Account limits](/nanome_web/home#account-limits).

<Accordion title="Where a role comes from" teaser="The workspace, its project, link access and public access. The highest one applies.">

With access to a workspace in more than one way, someone gets the highest of these roles:

- **Added to the workspace**: the role chosen when they were added.
- **Added to the workspace's project**: their project role, up to Editor. Set project members on the project's [Members tab](/nanome_web/home#projects).
- **Link access**: Viewer with **Anyone can view**, or Editor with **Anyone can edit**, for anyone signed in.
- **Public workspace**: Viewer for anyone, signed in or not.

</Accordion>

## <AppIcon name="cube-3d-sphere" /> Join via Code {#join-via-code}

An 8-character code for every workspace, shown at the top of the tab in the form <span style="white-space: nowrap">`XXXX-XXXX`</span>. Anyone with access can type the code into **Join via Code** in Nanome Web, or into the **Workspaces** tab in Nanome XR.

<UiList label="Workspace code">
<UiItem icon="link" name="Copy link">Copy a link to the workspace, instead of the code.</UiItem>
</UiList>

## <AppIcon name="link" /> Link access {#link-access}

<ShotRow src="nanome-web/users-link-access.webp" alt="Link access levels in the Users tab">

With **Link access**, set what happens when someone opens the workspace's code or link:

<UiList label="Link access">
<UiItem name="Members only" area="63.3,42,33.3,15.1">Let only people added to the workspace, or to its project, open it.</UiItem>
<UiItem name="Anyone can view" area="63.3,57.5,33.3,15.1">Let anyone signed in who has the code or link open it as a Viewer.</UiItem>
<UiItem name="Anyone can edit" area="63.3,72.9,33.3,15.3">Let anyone signed in who has the code or link open it as an Editor.</UiItem>
<UiItem name="Public workspace" area="2.6,45.1,31.8,14.5">Allow anonymous viewers. Let anyone with the code or link open the workspace as a Viewer, with or without signing in.</UiItem>
</UiList>

</ShotRow>

Editors and the Owner can change **Link access**, and only the Owner sees **Public workspace**.

**Link access** is the same setting as the global permission level in the [Share dialog](/nanome_v2/mainpanel#share) in Nanome XR. There, None matches **Members only**, Viewer matches **Anyone can view** and Editor matches **Anyone can edit**.

<Callout type="warning" title="Sharing and unpublished data">

**Public workspace** makes the workspace readable by anyone who has its code or link, with no sign-in, whatever **Link access** is set to. To keep a workspace that holds proprietary structures limited to its members, turn **Public workspace** off and set **Link access** to **Members only**.

**Copy shareable link** in the [workspace menu](/nanome_web/home#workspaces) changes **Members only** to **Anyone can view** before it copies the link. To copy it and leave access as it is, use **Copy link** in the Users tab.

</Callout>

## <AppIcon name="user-plus" /> Adding people {#adding-people}

<ShotRow src="nanome-web/users-invite-role.webp" alt="Inviting a person by email with a role">

<UiList label="Adding people">
<UiItem name="Workspace" area="2.6,3.3,21.7,20.5">The tab under the sharing settings: the people added to this workspace and their role.</UiItem>
<UiItem name="My Org" area="24.7,3.3,15.1,20.5">The tab of colleagues in your organization, each with In Workspace, Offline, or Invite and Join buttons. For someone without access, pick a role when Invite asks.</UiItem>
<UiItem name="Add people by email" area="2.6,28.8,57.7,18.1">Enter an email address that matches their Nanome account exactly.</UiItem>
<UiItem name="Viewer / Editor" href="#roles" area="60.9,28.8,23.5,59">The role menu beside the address.</UiItem>
<UiItem name="+ Add" area="84.6,28.6,12.9,18.3">Invite them.</UiItem>
<UiItem name="Person" area="4.1,55.5,32.0,10.5">Someone added to the workspace, by their email address.</UiItem>
<UiItem name="Role" href="#roles" area="85.4,54.3,12.0,13.3">Their role. Here it's Owner, the role the workspace's creator gets.</UiItem>
<UiItem name="Role menu">On another member's row: change their role between Viewer and Editor. For project members, it shows Project Viewer or Project Editor instead.</UiItem>
<UiItem icon="dots" name="More">On another member's row: take them out of the workspace with Remove.</UiItem>
</UiList>

</ShotRow>

People added to the workspace's project already have their project role in the workspace, up to Editor. If you add them here as well, they get the higher of the 2 roles.

Visible to Editors and the Owner only: the add form, the role menus, Remove, Invite and Queue for All.

## <AppIcon name="device-vision-pro" /> Sending a workspace to a headset {#sending-a-workspace-to-a-headset}

<UiList label="Sending to Nanome XR">
<UiItem icon="device-vision-pro" name="Open in XR">In the workspace header: send the workspace to Nanome XR on your headset. While it's queued, the button is highlighted and its tooltip reads Queued for XR; click it again to cancel the queue. With another workspace already queued, first answer Replace existing queue?</UiItem>
<UiItem icon="device-vision-pro" name="Queue for All">At the bottom of the Users tab: send the workspace to every member, after a prompt. People in a headset move to it right away, and the rest get it the next time they open Nanome XR.</UiItem>
</UiList>

**Open in XR** goes to Nanome XR signed in to your own Nanome account. Sign a headset in to your account with [Login via Device Code](/nanome_web/account#login-via-device-code). What happens next depends on the headset:

- **Alone in its session**: Nanome XR opens the workspace straight away.
- **With other people in the session**: in the **Load from Web** prompt, choose <Btn icon="user">Just Me</Btn> or <Btn icon="users">Load for All</Btn>, which brings everyone in your current session along.
- **Closed or signed out**: Nanome XR opens the workspace the next time it signs in, in place of the last workspace you had open.

No change when the workspace is already open in the headset. **Load for All** can first offer to add people who don't have access as Viewers or Editors, as described under [Load for All vs. Load](/nanome_v2/collaboration#load-for-all-vs-load-for-me).

## <AppIcon name="droplet" /> Pointers {#pointers}

In the 3D view, see the pointers of people in Nanome XR, so you can tell what they point at from the browser.

- Each pointer in its owner's color, on the same part of the structure for everyone.
- Pointers only for people in the same scene as you.
- No name tags on pointers in Nanome Web, and no headset avatars in the 3D view.
- When you follow someone, their pointer also shows the tool they're using.

## <AppIcon name="crown" /> Following from the web {#following-from-the-web}

Follow someone in Nanome XR from Nanome Web, so the browser view tracks what they're looking at. For following in a headset, see [Spotlight and follow](/nanome_v2/collaboration#spotlight-and-follow).

- To follow someone, click their initial at the top of the workspace panel.
- Following moves Nanome Web to the leader's scene, and to each scene they move to after that.
- You can still drag to rotate or pan the view. When you let go, the view eases back to the leader's.
- While you follow, a border in the leader's color frames the 3D view, and a bar names the leader. Click **Stop** to end following, or **Reset orientation** to line your view up with theirs again.
- Following also stops when the leader leaves the workspace.

Start a spotlight from the browser with <AppIcon name="crown" /> **Spotlight Me**, the crown button beside the initials. The button shows while someone else is in the workspace, for every role and seat. While you spotlight, a Spotlighting bar counts your followers; click **Stop** to end the spotlight. When someone starts a spotlight, Nanome Web follows them straight away. A headset first shows a prompt for about 6 seconds. People who open the workspace during a spotlight follow it too, and its followers stop following when it ends. For the headset's controls, see [Spotlight Mode](/nanome_v2/scenespanel#spotlight-mode).

<Accordion title="What following shows" teaser="The leader's tool and edits, and chains of followers.">

Since release 2.7, following also shows the leader's current tool, what they hover and select, and their edits as they make them. When you follow someone who is following another person, you follow the person at the end of the chain. If the chain leads back to you, following stops. If the person you picked leaves, you keep following the person at the end of their chain.

</Accordion>

<Accordion title="How the view tracks the leader" teaser="It moves when the leader turns or steps far enough, then eases into place.">

Following keeps the structures where they sit in the leader's view. To keep the browser view steady, it doesn't copy every small head movement. The view moves once the leader has turned or stepped noticeably and their head has come to rest, then eases to the new view. No view change from head movement while the leader looks at a menu.

</Accordion>

### Video: Invite Users & Follow from the Web

<YoutubeEmbed videoId="6v7xlQNzzoY" title="Nanome v2.5 Quick Tips: Invite Users & Follow from the Web" />

A v2.5 tutorial on setting a collaborator to Viewer or Editor, adding specific people to a workspace by email, and following: locking the web view to what an XR user sees, for example while they zoom in to a metal-residue bond or move through a binding site. Since then, the access menu has become **Link access**, with **Members only**, **Anyone can view** and **Anyone can edit** in place of the video's Disabled, Viewer and Editor, and the Users tab has moved to the workspace panel. Following still starts from someone's initial, as shown.
