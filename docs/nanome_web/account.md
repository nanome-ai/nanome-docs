---
outline: [2, 3]
title: Account & Settings
---

# Account & Settings

The account menu, under your initial at the right end of the top bar: your username and email, links to the account pages and, on its last line, the version of the web app.

<ShotRow src="nanome-web/account-menu.webp" alt="The account menu">

<UiList label="Account menu">
<UiItem icon="lock-cog" name="Login via Device Code" href="#login-via-device-code" area="37.9,31.6,54.0,6.5">Sign a headset in.</UiItem>
<UiItem icon="user" name="Account" area="37.9,41.2,54.0,6.4">Open the Account tab of Settings.</UiItem>
<UiItem icon="list" name="Billing" area="37.9,50.6,54.0,6.4">Open the Billing page.</UiItem>
<UiItem icon="building" name="Organization" area="37.9,60.0,54.0,6.4">Open the Organization page.</UiItem>
<UiItem icon="settings" name="Settings" href="#settings" area="37.9,69.4,54.0,6.3">API keys, MCP setup and display preferences.</UiItem>
<UiItem icon="logout" name="Logout" area="37.9,79.0,54.0,6.2">Sign out of Nanome Web.</UiItem>
</UiList>

</ShotRow>

## <AppIcon name="lock-cog" /> Login via Device Code {#login-via-device-code}

<ShotRow src="nanome-web/login-device-code.webp" alt="The Login via Device Code dialog">

Nanome XR can sign in with a 4-character code. Find the code and the address [nanome.ai/activate](https://nanome.ai/activate) on the headset's login page; the address opens **Login via Device Code** on Nanome Web. Enter the code there to sign the headset in to the same account. Or open the same dialog from the <AppIcon name="lock-cog" /> lock icon in the top bar.

</ShotRow>

## <AppIcon name="settings" /> Settings {#settings}

**Settings** has 2 tabs: **Account** and **System**. System holds API Keys, MCP Setup and the preference switches. Below the tabs, open this site's [MARA overview](/mara/overview) with **Help**, or send Nanome feedback or a bug report with **Feedback**.

### Account

<UiList label="Account settings">
<UiItem name="Nanome ID">Your account's ID.</UiItem>
<UiItem name="Username">Your username.</UiItem>
<UiItem name="Email">Your email address.</UiItem>
<UiItem name="Organization">Your organization.</UiItem>
<UiItem name="Change password">Set a new password.</UiItem>
<UiItem name="Profile">First and last name, location, persona and bio.</UiItem>
</UiList>

### System

**API Keys** for authenticating requests to Nanome's server from tool routes and the `mara-client` Python package. The list shows only the last characters of each key, with its expiry date.

<ShotRow src="nanome-web/settings-api-keys.webp" alt="API Keys in System settings">

<UiList label="API Keys">
<UiItem name="+ Create" area="84.4,37.3,11.4,8.5">Make a new key, copied to the clipboard.</UiItem>
<UiItem icon="eye" name="Show" area="81.6,67.4,2.4,4.5">Show the key, or cover it again with Hide.</UiItem>
<UiItem icon="copy" name="Copy" area="85.9,67.4,2.4,4.5">Copy the key.</UiItem>
<UiItem icon="trash" name="Revoke" area="90.3,67.4,2.4,4.5">Revoke the key, after a confirmation.</UiItem>
</UiList>

</ShotRow>

### MCP Setup {#mcp-setup}

**MCP Setup**: the command that connects an AI assistant to the Nanome MCP server, with versions for Claude Code, Codex and Gemini CLI. For Claude Code:

```bash
claude mcp add --transport http nanome https://workspaces.nanome.ai/mcp
claude mcp login nanome
```

The first time the assistant connects, sign in and approve access in a browser when it asks you to. Through the MCP server, an assistant can list and manage projects, workspaces, scenes, entries and components, and read a summary of each workspace (chains, residue ranges, ligands and ions). It can also load structures, export entries as SDF, PDB, SMILES or FASTA, export ligands as SDF, and add text labels and distance, angle and dihedral measurements.

### Preferences

<ShotRow src="nanome-web/settings-preferences.webp" alt="The preference switches in System settings" stack>

<UiList label="Preferences">
<UiItem icon="file-import" name="Auto-open Files" area="3.5,9.1,92.7,9.1">Open supported files in the split view when they're added to a chat.</UiItem>
<UiItem icon="route" name="Auto-run Workflows" area="3.5,27.9,92.7,9.1">Run workflows in chat automatically.</UiItem>
<UiItem icon="moon" name="Dark Mode" area="3.5,46.7,92.7,9.2">Darker colors for the web app.</UiItem>
<UiItem icon="infinity" name="Hide Credits" area="3.5,65.6,92.7,8.6">Hide the credits display. The switch shows only for accounts with unlimited credits.</UiItem>
<UiItem icon="trash" name="Reset chats" area="3.5,84.2,92.7,9.2">Permanently delete all MARA chats and uploaded files with its Delete all button.</UiItem>
</UiList>

</ShotRow>

## Licenses and sign-in

Since release 2.7, Nanome XR warns when a license will expire within 30 days, and signs out with a notice when it does. Its sign-in errors say what went wrong: wrong credentials, an account that has to use Google, Microsoft, Apple or SSO sign-in, an organization IP restriction, or a network problem.

Limits on free licenses: 1 owned project, 3 owned workspaces and 5 structures per workspace, with view-only access to shared workspaces and projects. Compare the free and paid seats on [Account Tiers](/home.nanome.ai/accounttiers).
