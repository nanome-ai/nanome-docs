---
title: Login Screen
---

# Login Screen

The first screen Nanome opens on, with 2 tabs: one for your password, and one for a code you enter on another device.

<ScreenMap src="nanome-v2/v2-7/login-password.webp" alt="The Nanome XR login screen on the Password tab" crop="1.9,0.5,45.1,95" label="Login screen">
<MapCard icon="password" title="Password" href="#password" side="top" area="10.6,11.9,13.7,4.6">Your Nanome username or email address, and password.</MapCard>
<MapCard icon="key" title="Code" href="#code" side="top" area="24.6,11.9,13.7,4.6">A 4-character code, entered on another device.</MapCard>
<MapCard icon="user-plus" title="Create Account" href="#create-account" side="right" area="9.9,55.8,29.1,5.8">A new account, made from the headset.</MapCard>
</ScreenMap>

## <AppIcon name="password" /> Password {#password}

On the **Password** tab, enter your Nanome username or email address and your password, and select <Btn icon="login-2">Log in</Btn> to sign in. Reset a forgotten password at [home.nanome.ai](https://home.nanome.ai), as the line under the field says.

## <AppIcon name="key" /> Code {#code}

<ShotRow src="nanome-v2/v2-7/login-code.webp" alt="The Code tab with a 4-character code and the time until a new one" crop="1.9,0.5,45.1,95">

Use the **Code** tab to sign in from another device.

<Steps>

1. Find the 4-character code on the headset. A new code appears every 5 minutes.
2. Enter the code at [nanome.ai/activate](https://nanome.ai/activate), or in **Login via Device Code** on [app.nanome.ai](/nanome_web/account#login-via-device-code).

</Steps>

</ShotRow>

<Callout type="note" title="Accounts that sign in with a code">

For an account created with Google, Microsoft or Apple, an account that uses single sign-on (SSO), or an account with two-factor authentication, sign in with the **Code** tab.

</Callout>

## <AppIcon name="user-plus" /> Create Account {#create-account}

Make a new account from the headset with **Create Account**.

<UiList label="Create Account">
<UiItem name="Email">The account's email address.</UiItem>
<UiItem name="Username">6 to 120 characters: lowercase letters, numbers, dots, underscores and hyphens.</UiItem>
<UiItem name="Password">8 to 250 characters, with an uppercase letter, a lowercase letter and a symbol.</UiItem>
<UiItem name="I'm part of a">Classroom, Academic Lab, National Research Lab, Commercial Company or Other.</UiItem>
<UiItem name="Company / Institution">Optional.</UiItem>
<UiItem name="Subscribe to Newsletter">Sign up for Nanome's newsletter.</UiItem>
</UiList>

### Video: Creating Your Account

<YoutubeEmbed videoId="cB82b8xIZoY" title="Nanome v2.4 Quick Tips: Creating Your Account" />

Recorded in Nanome 2.4. The **Collaboration** tab is now called **Users**, and the **Settings** tab has more options. Since 2.6, **Show other user Avatars** is off to start.

## <AppIcon name="info-circle" /> Also on the screen {#also-on-the-screen}

<UiList label="Login screen">
<UiItem name="Remember Me">Stay signed in on the headset.</UiItem>
<UiItem name="Close">Close the tutorial banner on the left, which helps new users get started. Turn it back on with Show tutorial guides in the Settings tab.</UiItem>
<UiItem name="Version">The Nanome version and build number.</UiItem>
<UiItem icon="info-circle" name="About Nanome">The i button beside the version. Show the app details and attributions.</UiItem>
<UiItem icon="maximize" name="Passthrough">Below the login screen. On by default on headsets that support passthrough.</UiItem>
</UiList>

## <AppIcon name="alert-triangle" /> Sign-in messages {#sign-in-messages}

Since release 2.7, sign-in errors say what went wrong. To see the error code, HTTP status and time, select **Details**. The messages cover:

- a wrong username or password
- an account that has to use the **Code** tab (Google, Microsoft, Apple, SSO or 2FA)
- an organization IP restriction
- an account without a license for Nanome XR
- network problems

One device at a time per Nanome license. When the account is already in use on another device, a **Device Limit** screen lists the other sessions, each with **Sign Out**. Select **Retry** to continue. Signing in on another device can sign this one out, with a notice.

Nanome warns when your license will expire within 30 days. When it expires, Nanome signs out with a notice.
