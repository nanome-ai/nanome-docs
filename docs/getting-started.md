---
title: Getting Started
outline: [2, 3]
---

<script setup>
import { NANOME_HOSTS, NETWORK_ALLOWLIST, ONPREM_DNS, ONPREM_OUTBOUND, ONPREM_ALLOWLIST } from './.vitepress/data/setup-network.js'
</script>

# Getting started with Nanome XR

From boxed headsets to a shared session. For the best experience, use a headset. To start without one, open Nanome in any browser at [app.nanome.ai](https://app.nanome.ai).

<Callout type="note" title="Looking for Nanome Classic?">

Setup for Nanome XR, the headset app of Nanome Discovery Platform (formerly Nanome v2). For Nanome Classic (v1.24), the earlier headset app, see the [Nanome Classic docs](/nanome1x/overview). Icons in the Meta Horizon Store and the headset's library: a dark logo on white for Nanome Discovery Platform, a white logo on blue for Nanome Classic.

</Callout>

<IconGrid label="Setup stages" :cols="3">
<IconCard icon="device-vision-pro" title="Hardware" href="#hardware">Headsets, and where to buy them.</IconCard>
<IconCard icon="devices" title="MDM" href="#mdm">Choose and set up device management for a fleet.</IconCard>
<IconCard icon="wifi" title="Network" href="#network">Wi-Fi and the hosts IT needs to allow.</IconCard>
<IconCard icon="download" title="Install" href="#install">Get Nanome onto each headset or PC.</IconCard>
<IconCard icon="user-circle" title="Account" href="#account">An account and a license for each user.</IconCard>
<IconCard icon="login-2" title="Log in" href="#login">Sign in on a headset, with a code or a password.</IconCard>
</IconGrid>

<Callout type="note" title="Setting up one headset?">

Steps 2 and 3, device management, are for IT teams with several headsets. With one headset, skip ahead to [Wi-Fi & network](#network): the headset needs a network without a browser sign-in page.

</Callout>

## <AppIcon name="device-vision-pro" /> Hardware {#hardware}

<p class="chapter-kicker">Step 1 of 7 · Headsets, and where to buy them</p>

Supported devices: Meta Quest 3 and 3S, Samsung Galaxy XR, Apple Vision Pro,
and Windows PCs over Meta Link, plus Meta Quest 2 and Quest Pro, the minimum
Quest headsets for Nanome XR. Quest 3 and 3S are recommended: Quest 2 and Quest
Pro have a little over half the Quest 3 drawing budget, so detail drops sooner
as a scene grows. Compare them in
[Choosing Hardware](/help/choosinghardware#quest-minimum-recommended).

<div class="lineup">
  <figure>
    <img src="/assets/compressed/setup/meta-devices.webp" alt="" loading="lazy" />
    <figcaption>Meta Quest 3 and Quest Pro</figcaption>
  </figure>
  <figure>
    <img src="/assets/compressed/setup/galaxy-xr-headset.w800.webp" alt="" loading="lazy" />
    <figcaption>Samsung Galaxy XR</figcaption>
  </figure>
  <figure>
    <img src="/assets/compressed/setup/vision-pro-headset.w800.webp" alt="" loading="lazy" />
    <figcaption>Apple Vision Pro</figcaption>
  </figure>
</div>

### Where to buy

<CardGrid :cols="2">

<Card badge="Nanome hardware partner" title="Preconfigured through VR Expert" meta="Offices in the US and Europe">

Headsets prepared by VR Expert before they ship: enrolled in the organization's
MDM, configured, and loaded with Nanome. Order ready-to-go Nanome kits for
Quest 3 and Galaxy XR from the US order form, with installation and a year of
support available as add-ons for every headset.

[Order Nanome kits (US)](https://dashboard.vr-expert.com/order-form/a0jTg00000LTeqnIAD)
· [Europe and global](https://vr-expert.com/)

</Card>

<Card badge="Buy direct" title="From a retailer">

Meta Quest 3 and 3S, sold by Meta, Best Buy, and Amazon. Meta stopped selling
business editions in February 2026, so buy the standard headsets for an
organization and enroll them in Meta's free device management.

[Meta](https://www.meta.com/quest/quest-3/)
· [Best Buy](https://www.bestbuy.com/site/meta/meta-quest/pcmcat1767121486992.c?id=pcmcat1767121486992)
· [Amazon](https://www.amazon.com/s?k=meta+quest+3)

</Card>

</CardGrid>

<Callout type="note" title="Accessories">

Worth adding for shared headsets: an Elite Strap for long sessions, a facial
interface that wipes clean, and a carrying case. For Windows PCVR only: a Link
Cable.
[Meta accessories](https://www.meta.com/quest/shop-all/accessories/)

</Callout>

## <AppIcon name="devices" /> Choose an MDM {#mdm}

<p class="chapter-kicker">Step 2 of 7 · Managing a fleet of headsets</p>

With a mobile device management (MDM) service, enroll headsets into an
organization, push Wi-Fi and apps to them, and keep every headset on the
version IT has approved. Managed headsets can also run without personal store
accounts.

<Callout type="note" title="For more than one headset">

With a single headset, set it up by hand, which takes less time than
enrolling it. Use this chapter when headsets are shared or spread across a
team.

</Callout>

### Which service fits

<Chooser
  param="mdm"
  title="Answer up to 3 questions"
  :steps="[
    {
      id: 'device',
      label: 'Which headset?',
      options: [
        { id: 'meta', label: 'Meta Quest', detail: 'Quest 2, 3, 3S, and Pro' },
        { id: 'galaxy', label: 'Samsung Galaxy XR', detail: 'Android XR' },
        { id: 'visionpro', label: 'Apple Vision Pro', detail: 'visionOS' }
      ]
    },
    {
      id: 'fleet',
      label: 'How many headsets?',
      when: 'device',
      options: [
        { id: 'one', label: 'One headset', detail: 'A single user, or a headset that stays with one user' },
        { id: 'many', label: 'Several headsets', detail: 'A lab, a classroom, or a fleet shared across users' }
      ]
    },
    {
      id: 'budget',
      label: 'Is there budget for device management?',
      hint: 'Asked for Meta Quest only. HMS is the one free service, and it manages Meta hardware.',
      when: 'device=meta fleet=many',
      options: [
        { id: 'none', label: 'Free tooling only', detail: 'No line item for device management' },
        { id: 'paid', label: 'Budget available', detail: 'Room for a paid service with vendor support' }
      ]
    }
  ]">

<ChooserResult when="device=meta fleet=one" verdict="No MDM needed.">

Install Nanome Discovery Platform on the headset from the Meta Horizon Store and sign in with its
own Nanome account. Device management is worth adding once headsets are
shared or spread across a team.

[Go to Download & install →](#install)

</ChooserResult>

<ChooserResult when="device=galaxy fleet=one" verdict="No MDM needed.">

Install the Nanome APK on the headset and sign in with its own Nanome account.
Device management is worth adding once headsets are shared or spread across a
team.

[Go to Download & install →](#install)

</ChooserResult>

<ChooserResult when="device=visionpro fleet=one" verdict="No MDM needed.">

Install the Nanome beta on the headset through Apple TestFlight and sign in
with its own Nanome account. Device management is worth adding once headsets
are shared or spread across a team.

[Go to Download & install →](#install)

</ChooserResult>

<ChooserResult when="device=meta fleet=many budget=none" verdict="Use HMS on its own.">

With Meta's free service, enroll Quest headsets, push Wi-Fi and Nanome to all
of them, and keep every headset on the version IT approved. Enough for a shared
lab or classroom without a budget line.

Meta Horizon managed services (HMS), formerly Quest for Business: free since
February 20, 2026, and compatible with Quest 2, 3, 3S, and Pro.

- Enroll Meta Quest headsets and run them without personal Meta accounts
- Device presets, Wi-Fi profiles, app and file push, and remote wipe
- Install Nanome Discovery Platform from the Managed App Store under Discover Apps

[Go to the HMS setup guide →](#mdm-setup)

</ChooserResult>

<ChooserResult when="device=meta fleet=many budget=paid" verdict="Add ArborXR or ManageXR on top of HMS.">

With either service, enroll Quest headsets through HMS, get device management
with a support team, and manage headsets HMS can't. Either one
works with Nanome, so choose by price, headset mix, and which team you'd rather
have on a call.

ArborXR: from $7 per headset per month, billed annually, with a 30-day free trial.

- Also manage PICO, HTC VIVE, Galaxy XR, and Magic Leap 2 headsets
- ArborXR Home launcher or single-app kiosk, locked with an admin PIN
- Release channels to hold each group on the Nanome version IT approved

ManageXR: from $7 per headset per month, billed annually, with a 30-day free trial.

- Also manage Samsung Galaxy XR, PICO, and HTC VIVE headsets
- Import Nanome from the Meta managed store as a CSV, or an uploaded APK
- Single-app kiosk and Wi-Fi with certificates on the Essential plan, though
  Galaxy XR can't be kiosk-locked yet

[Go to the ArborXR and ManageXR guides →](#mdm-setup)

</ChooserResult>

<ChooserResult when="device=galaxy fleet=many" verdict="ArborXR or ManageXR.">

HMS manages Meta Quest headsets only, and Android XR has no free equivalent, so
manage Galaxy XR headsets with a paid service. With either one, enroll Galaxy
XR and push the Nanome APK. Samsung Knox Manage also reached Galaxy XR in 2026,
quoted by Samsung sales rather than listed per device.

ManageXR supports most Galaxy XR features today, apart from locking a headset
into a kiosk home screen.

[Samsung Knox Manage](https://www.samsungknox.com/en/solutions/it-solutions/knox-manage)
· [Go to the ArborXR and ManageXR guides →](#mdm-setup)

</ChooserResult>

<ChooserResult when="device=visionpro fleet=many" verdict="Managed with an Apple MDM.">

ArborXR doesn't manage Apple hardware and ManageXR lists visionOS as planned,
so enroll Vision Pro headsets in Apple Business Manager alongside an Apple MDM.
Several of those have free tiers at small fleet sizes, including Mosyle Business
for up to 30 devices and Jamf Now for the first 3.

Nanome on Vision Pro is a TestFlight beta, so plan a fleet rollout with the
Nanome team.

[Apple's device enrollment guide](https://support.apple.com/en-us/121160)
· [Go to Download & install →](#install)

</ChooserResult>

</Chooser>

### Compare all 3 side by side

<AccordionGroup label="Cost, supported headsets, and features">

<Accordion title="Meta Horizon managed services (HMS)" teaser="Free. Manages Meta Quest only." tag="Free">

Free since February 20, 2026. HMS was called Quest for Business before Meta
renamed it.

- Meta Quest headsets only: Quest 2, 3, 3S, and Pro
- Enrollment through HMS for Quest headsets that aren't already enrolled in an
  MDM, on Horizon OS v74 and later
- Run shared headsets without personal Meta accounts, with a fresh session for
  each user
- Device presets, Wi-Fi profiles, app and file push, and remote wipe
- Nanome Discovery Platform listed in the Managed App Store under Discover Apps
- Current version supported by Meta for Quest 3 and 3S through January 4, 2030,
  with no stated date for Quest 2 and Pro

[Meta Horizon managed services](https://work.meta.com/)

</Accordion>

<Accordion title="ArborXR" teaser="From $7 per headset per month. Multi-brand." tag="Paid">

From $7 per headset per month, billed annually, with a 30-day free trial.

- A management layer on top of HMS for Quest headsets
- Also manage PICO, HTC VIVE, Samsung Galaxy XR, and Magic Leap 2 headsets,
  with features that vary by model
- ArborXR Home launcher or single-app kiosk, locked with an admin PIN
- Secure Wi-Fi provisioning and app, video, and file push on every plan
- Release channels to hold each device group on the Nanome version IT has approved
- Remote casting and usage analytics on the Essential plan

[ArborXR pricing](https://arborxr.com/pricing)

</Accordion>

<Accordion title="ManageXR" teaser="From $7 per headset per month. Multi-brand." tag="Paid">

From $7 per headset per month, billed annually, with a 30-day free trial.

- Enroll Quest headsets through HMS with an organization enrollment token
- Also manage Samsung Galaxy XR, PICO, and HTC VIVE headsets, with features
  that vary by model
- Import Nanome from the Meta managed store as a CSV, or deploy an uploaded APK
- Single-app kiosk and Wi-Fi with certificates on the Essential plan, though
  Galaxy XR can't be kiosk-locked yet
- Multi-app home screen, release channels, remote screen streaming, and usage
  analytics on the Premium plan

[ManageXR pricing](https://www.managexr.com/pricing)

</Accordion>

</AccordionGroup>

## <AppIcon name="devices" /> MDM setup guides {#mdm-setup}

<p class="chapter-kicker">Step 3 of 7 · Setting up an MDM</p>

In each guide: signing up, enrolling headsets, and pushing Nanome.

<Callout type="warning" title="Before new headsets are switched on">

Enroll a headset during its first-time setup, before apps and accounts. For
that setup, connect to a working Wi-Fi network ([Wi-Fi & network](#network)).
On Meta Quest, factory reset a headset already signed in to a personal Meta
account before enrolling it.

</Callout>

### Choose a service

<Tabs :labels="['HMS setup', 'ArborXR setup', 'ManageXR setup']" :notes="['Meta only', 'Multi-brand', 'Multi-brand']">
<Tab>

Meta Quest headsets only.

[Official Meta Horizon managed services documentation](https://work.meta.com/help/1088202249750609)

<Steps>

1. [Sign up for a free HMS organization](https://work.meta.com/help/944423209536772)
   with Meta. Add at least 2 System admins, on shared role-based email
   addresses, so access doesn't depend on one admin.
2. Factory reset any headset that has already been set up, since enrollment
   only happens during first-time setup.
3. During setup, choose **Connect to your organization** and note the 8-digit
   code. Enter it at [work.meta.com/device](https://work.meta.com/device) while
   signed in to a managed account. Or enroll headsets over USB with the Meta
   Horizon Device Setup app, straight into Shared Mode, with no account needed.
4. In [Device Manager](https://devicemanager.meta.com), put shared headsets in a
   Shared Mode device preset and assign the Wi-Fi network to it.
5. Add Nanome Discovery Platform from **Apps & Content** > **Discover Apps** in Device Manager.

</Steps>

</Tab>
<Tab>

For Meta Quest, Samsung Galaxy XR, PICO, HTC VIVE, and Magic Leap 2, with
features that vary by model.

[Official ArborXR help center](https://help.arborxr.com/en/)

<Steps>

1. Set up the free HMS organization first (steps 1 and 2 of the HMS guide).
   Quest headsets that aren't already enrolled in an MDM enroll through HMS on
   Horizon OS v74 and later.
2. Start an [ArborXR free trial](https://arborxr.com/demo/free-trial) and create
   a device group.
3. In the group's **Enrollment** tab, create a JSON enrollment file in the
   **Horizon managed services** format, then upload it in Meta's Device Manager
   under **Third Party MDMs**.
4. Enroll each headset with its device code, then confirm it appears in ArborXR.
5. Upload the Nanome APK to **Content Library** and add it to the group.
6. Set the group's **Kiosk Experience** to ArborXR Home, ArborXR Kiosk Mode, or
   an in-house launcher, then check that **Offline Mode** is on in its Shared
   Mode settings.
7. Wi-Fi comes from the network details in the enrollment file. Once headsets
   are enrolled in ArborXR, make app and settings changes there.

</Steps>

</Tab>
<Tab>

For Meta Quest, Samsung Galaxy XR, PICO, and HTC VIVE, with features that
vary by model.

[Official ManageXR help center](https://help.managexr.com/en/)

<Steps>

1. Set up the free HMS organization first (steps 1 and 2 of the HMS guide),
   then start a [ManageXR free trial](https://www.managexr.com/free-trial).
2. In ManageXR, open **Devices** > **Add Device**, check that the default
   configuration uses the intended Meta device mode (Shared or Individual), and
   download the **Organization Enrollment Token**.
3. In Meta Admin Center, open **Devices** > **Third-party enrollments** >
   **Create third-party enrollment**, choose ManageXR as the provider, and
   upload the token.
4. During each headset's setup, choose **Connect to your organization** and
   enter the code at work.meta.com/device.
5. Save Nanome Discovery Platform in HMS **Discover Apps**, export the app list as a CSV, and
   import it in ManageXR under **VR Content** > **Add Content** > **Meta Horizon
   Store Apps**. Repeat that export when the app list changes. With a private
   Nanome server, upload the matching APK instead.
6. Deploy Nanome and the Wi-Fi network in the configuration, then save it.

</Steps>

</Tab>
</Tabs>

<Callout type="note">

Meta also supports Ivanti, Microsoft Intune, and Omnissa Workspace ONE as
third-party enrollment providers, so if IT is already standardized on one of
those, it can enroll Quest headsets the same way.

</Callout>

## <AppIcon name="wifi" /> Wi-Fi & network {#network}

<p class="chapter-kicker">Step 4 of 7 · A network Nanome can reach</p>

Connect headsets to Wi-Fi with direct internet access, and allow a short list
of hostnames through the firewall. To see what IT needs to allow, pick where
Nanome runs.

<IconGrid label="Where Nanome runs" :cols="2">
<IconCard icon="world" title="Nanome cloud" href="#cloud">app.nanome.ai, run by Nanome. 6 checks for IT.</IconCard>
<IconCard icon="server" title="On-prem or private VM" href="#on-prem">Nanome on the organization's own VM. Ports, DNS and the auth proxy.</IconCard>
</IconGrid>

### <AppIcon name="world" /> Nanome cloud (app.nanome.ai) {#cloud}

6 checks, written to hand straight to IT.

<AccordionGroup label="6 checks for IT">

<Accordion title="Direct internet, no sign-in page" teaser="Guest networks with a browser sign-in block headset setup.">

Avoid guest networks that ask for a browser sign-in (captive portals): they
block first-time headset setup. On Quest, also expect a no-internet message
whenever the headset can't reach Meta, before Nanome ever opens.

</Accordion>

<Accordion title="Nanome allowed by hostname" teaser="Outbound TCP 443 to *.nanome.ai and *.nanome.com.">

Allow outbound TCP 443 to `*.nanome.ai` and `*.nanome.com`. Nanome's servers
run on Cloudflare and AWS, where IP addresses change, so IP-based rules
eventually break. Collaboration and voice run over a secure WebSocket on the
same port, so Nanome needs no UDP ports, and it doesn't accept incoming
connections. Headsets also load structures by PDB ID straight from
files.rcsb.org.

<ul class="hosts">
  <li v-for="entry in NANOME_HOSTS" :key="entry.host">
    <code>{{ entry.host }}</code>
    <span>{{ entry.purpose }}</span>
  </li>
</ul>

</Accordion>

<Accordion title="Enterprise Wi-Fi from the MDM" teaser="802.1X networks and certificates pushed to every headset.">

Push WPA2 and WPA2-Enterprise networks (EAP-TLS and EAP-PEAP) with HMS. Add
WPA3, proxy settings, EAP-TTLS, and SCEP certificate enrollment with ArborXR or
ManageXR, and EST with ArborXR. For headsets enrolled in ArborXR or ManageXR,
set apps and settings, Wi-Fi included, in that MDM.

For 802.1X profiles, provide the RADIUS server's domain and a root certificate
served with its full chain, intermediates included.

[HMS Wi-Fi profiles →](https://work.meta.com/help/326024393156613/)
· [ArborXR Wi-Fi options →](https://help.arborxr.com/en/articles/6333203-supported-wifi-certificate-configurations)
· [ManageXR Wi-Fi profiles →](https://help.managexr.com/en/articles/5983636-configure-wi-fi-network-profiles)

</Accordion>

<Accordion title="Networks that register devices by MAC" teaser="Headsets randomize their MAC address by default.">

Quest 3 uses a randomized MAC address for each network by default, and other
Android-based headsets and Vision Pro do the same. For MAC registration, switch
that saved network to the device MAC, or turn off randomization in the HMS,
ArborXR, or ManageXR Wi-Fi profile.

[Finding a Quest's MAC address →](https://www.meta.com/help/quest/342215010667284/)

</Accordion>

<Accordion title="Firewall allowlist" teaser="Nanome, Meta, and MDM hosts and ports in one list to copy.">

<CopyBlock title="Firewall allowlist" :text="NETWORK_ALLOWLIST" />

</Accordion>

<Accordion title="Testing the connection" teaser="A curl check and a phone hotspot narrow down network problems.">

From the same network, run `curl -v https://api.nanome.com` to confirm port 443
is open (ping uses ICMP and doesn't test it). Try a phone hotspot: when it works
and the office network doesn't, the network is blocking something. Or use the
network tests ArborXR and ManageXR both publish, which also run in the
headset's browser.

[ArborXR network test →](https://network-test.arborxr.com/)
· [ManageXR network test →](https://console.managexr.com/network-test)

</Accordion>

</AccordionGroup>

### <AppIcon name="server" /> On-prem or private VM {#on-prem}

Only for Nanome Discovery Platform on the organization's own Linux VM. Skip
these checks on Nanome cloud. For installation, see Nanome's
[deployment guide](https://nanome.ai/deploy) (titled Nanome v2 Deployment).

<AccordionGroup label="6 checks for on-prem">

<Accordion title="Ports on the VM" teaser="TCP 80, and TCP 443 when SSL certificates are provisioned.">

Open TCP 80 (HTTP) on the VM, and TCP 443 (HTTPS) when SSL certificates are
provisioned. An nginx proxy on the VM routes each DNS name to its service, so
headsets and browsers reach the VM only through those names, and no other port
on it needs to be reachable from them.

</Accordion>

<Accordion title="DNS names" teaser="Names under the organization's domain, pointing to the VM.">

The deployment guide writes the organization's domain as company.com. Point
these names to the VM. The Nanome team needs them to configure the
organization's licenses:

<ul class="hosts">
  <li v-for="entry in ONPREM_DNS" :key="entry.host">
    <code>{{ entry.host }}</code>
    <span>{{ entry.purpose }}</span>
  </li>
</ul>

If the VM already has an A record, add CNAME records for these names that
point to it. Otherwise, create A records that point to the VM's IP address.
With HTTPS, use an SSL certificate that covers `*.company.com`, or each name.

The deployment guide marks nanome-auth as optional. The deployer asks for it
whenever it sets up workspaces, and headsets only need it when they can't
reach api.nanome.com.

</Accordion>

<Accordion title="Headsets without internet access" teaser="An auth proxy on the VM, set up through the MDM.">

Headsets sign in and check licenses through Nanome's API at api.nanome.com,
even on an on-prem deployment. When the internal network stops headsets from
reaching the internet, the auth proxy on the VM takes those requests and
forwards them to api.nanome.com. The proxy starts on the VM during
deployment and uses the nanome-auth name. On Meta Quest and Galaxy XR, use the
MDM to put the setting in a file on the headset.

<Steps>

1. Create a plain text file named `nanome_config` that contains
   `auth_proxy=http://nanome-auth.company.com`.
2. With the MDM, add the file to each headset at
   `/sdcard/Managed files/nanome_config`.
3. Open Nanome. On **Nanome Routing unreachable**, choose
   **Read routing file on device**, then **Allow**, and accept the Android
   prompt for file access.
4. Check that you can log in.

</Steps>

</Accordion>

<Accordion title="AI features" teaser="An LLM provider: Anthropic, OpenAI, AWS Bedrock or Microsoft Foundry.">

AI features in Nanome XR and Nanome Web need access to an LLM provider:
Anthropic, OpenAI, AWS Bedrock or Microsoft Foundry. Have the provider's URL
and API key, or other auth details, ready before installation. For another
provider, ask [support@nanome.ai](mailto:support@nanome.ai).

</Accordion>

<Accordion title="What the VM connects to" teaser="Nanome's API, image registries, the LLM provider and science data sources.">

<ul>
  <li v-for="item in ONPREM_OUTBOUND" :key="item">{{ item }}</li>
</ul>

</Accordion>

<Accordion title="Testing the deployment" teaser="The web app first, then a headset in the same workspace.">

<Steps>

1. Open nanome.company.com in a browser and log in.
2. Drag a PDB file onto the page, create a workspace, and check the workspace
   contains the molecule.
3. Log in to Nanome on a headset and check the workspace shows up with the
   molecule.
4. While in XR, check the XR cursors appear in the web preview.

</Steps>

</Accordion>

</AccordionGroup>

<CopyBlock title="On-prem network summary" :text="ONPREM_ALLOWLIST" />

<Callout type="note" title="Samsung Galaxy XR under Android Enterprise">

For Galaxy XR fleets managed under Android Enterprise, also allow
[Google's endpoints](https://support.google.com/work/android/answer/10513641).

</Callout>

## <AppIcon name="download" /> Download & install {#install}

<p class="chapter-kicker">Step 5 of 7 · Downloading and installing Nanome</p>

Get Nanome from a store, through an MDM, or as a manual download to sideload.
Pick a method and a device to see the matching download and steps, always for
the latest release.

### Pick a method and a device

<Chooser
  param="install"
  :steps="[
    {
      id: 'method',
      label: 'How will Nanome be installed?',
      options: [
        { id: 'store', label: 'Store', detail: 'Meta Horizon Store, or TestFlight on Vision Pro' },
        { id: 'mdm', label: 'Through an MDM', detail: 'The APK or managed store app, pushed to every headset' },
        { id: 'sideload', label: 'Manual download & sideload', detail: 'The APK or Windows build, downloaded and installed directly' }
      ]
    },
    {
      id: 'device',
      label: 'Which device?',
      when: 'method',
      options: [
        { id: 'meta', label: 'Meta Quest', detail: 'Quest headsets' },
        { id: 'galaxy', label: 'Android XR', detail: 'Samsung Galaxy XR' },
        { id: 'windows', label: 'Windows', detail: 'PCVR over Meta Link' },
        { id: 'visionpro', label: 'Apple Vision Pro', detail: 'TestFlight beta' }
      ]
    }
  ]">

<ChooserResult when="method=store device=meta" verdict="Install from the Meta Horizon Store.">

<Steps>

1. On the headset, open the Store and search for **Nanome Discovery Platform**.
2. Install the app with a dark logo on white. Nanome Classic and Nanome AppLab,
   with white logos on blue, are the earlier headset app.

</Steps>

[Open the store listing](https://www.meta.com/experiences/nanome-discovery-platform/25124020873911281/)

Headsets in HMS Shared Mode can't open the consumer store, so push Nanome
Discovery Platform to them from Discover Apps through an MDM.

</ChooserResult>

<ChooserResult when="method=store device=visionpro" verdict="Join the TestFlight beta.">

<Steps>

1. Install **TestFlight** from the App Store on Vision Pro.
2. Open the Nanome TestFlight link, then choose **Accept** and **Install**.

</Steps>

[Join the TestFlight beta](https://testflight.apple.com/join/NEmqrrPF)

TestFlight builds expire 90 days after upload. Find newer builds as updates in
the TestFlight app.

</ChooserResult>

<ChooserResult when="method=store device=galaxy" verdict="Not available from a store.">

Nanome isn't listed on Google Play. On Android XR headsets, install the APK,
either sideloaded or through an MDM.

</ChooserResult>

<ChooserResult when="method=store device=windows" verdict="Not available from a store.">

Current Nanome for Windows isn't sold through a store (the Steam listing,
named Nanome, is Nanome Classic). Download it directly.

</ChooserResult>

<ChooserResult when="method=mdm device=meta" verdict="Push it from the MDM's app library.">

Enroll Quest headsets through HMS first, then add Nanome from each MDM's own
app library:

- HMS: add Nanome Discovery Platform from **Apps & Content** > **Discover Apps** in Device
  Manager, or upload the APK as a private app.
- ArborXR: upload the APK to **Content Library** and assign it to a device
  group.
- ManageXR: save Nanome Discovery Platform in HMS Discover Apps and import the exported list
  under **VR Content** > **Add Content** > **Meta Horizon Store Apps**, or
  upload the APK under VR Content.

Nanome added from the Meta managed store updates through Meta. An uploaded APK
stays on its version until IT uploads a newer build, which keeps headsets
matched to a private Nanome server.

[Download the Quest APK](https://nanome.ai/versions)
· [MDM setup guides →](#mdm-setup)

</ChooserResult>

<ChooserResult when="method=mdm device=galaxy" verdict="Upload the Android XR APK to the MDM.">

HMS manages Meta Quest only. Manage Samsung Galaxy XR headsets with ArborXR or
ManageXR. With ManageXR, enroll them over USB with its Device Setup Tool for
now; it can't lock them into kiosk mode yet.

<Steps>

1. Download the Android XR APK.
2. Upload it to the MDM's app library and assign it to the Galaxy XR headsets.

</Steps>

For Managed Google Play deployments, such as through Microsoft Intune, ask
[support@nanome.ai](mailto:support@nanome.ai) for the current guidance.

[Download the Android XR APK](https://nanome.ai/versions)
· [MDM setup guides →](#mdm-setup)

</ChooserResult>

<ChooserResult when="method=mdm device=windows" verdict="Not managed this way.">

Headset MDMs don't manage Windows PCs. Download Nanome for Windows directly.

</ChooserResult>

<ChooserResult when="method=mdm device=visionpro" verdict="Not managed this way.">

Install the Vision Pro beta through Apple TestFlight.

</ChooserResult>

<ChooserResult when="method=sideload device=meta" verdict="Sideload the Quest APK.">

<Steps>

1. Turn on **Developer Mode** for the headset in the Meta Horizon phone app,
   under **Headset Settings**. Meta requires a verified developer account for
   this.
2. Connect the headset to a computer with a USB-C data cable. In the headset,
   open **Settings** > **Developer**, turn on **MTP Notification**, and allow
   USB debugging with **Always allow from this computer**.
3. Install the APK with
   [Meta Quest Developer Hub](https://developers.meta.com/horizon/documentation/unity/ts-mqdh-deploy-build/)
   (**Device Manager** > **Apps** > **Add Build**) or
   [SideQuest](https://sidequestvr.com/setup).
4. Open Nanome from **Library** > **Unknown Sources**.

</Steps>

Sideloaded apps don't update themselves, so install each new release the same
way.
[Meta's developer mode guide](https://developers.meta.com/horizon/documentation/native/android/mobile-device-setup/)

[Download the Quest APK](https://nanome.ai/versions)

</ChooserResult>

<ChooserResult when="method=sideload device=galaxy" verdict="Sideload the Android XR APK.">

<Steps>

1. Open nanome.ai/versions in the headset's browser and download the Android XR APK.
2. Allow installs from unknown sources when Android asks, then install.

</Steps>

Sideloaded apps don't update themselves, so install each new release the same
way.

[Download the Android XR APK](https://nanome.ai/versions)

</ChooserResult>

<ChooserResult when="method=sideload device=windows" verdict="Download and run the Windows build.">

<Steps>

1. Check the PC against
   [Meta's Link requirements](https://www.meta.com/help/quest/140991407990979/)
   and install the Meta Horizon Link app.
2. Unzip the download and connect a Quest with a Link cable or Air Link.
3. Open Nanome. If Windows SmartScreen appears, choose **More info** >
   **Run anyway**.

</Steps>

[Download for Windows](https://nanome.ai/versions)

</ChooserResult>

<ChooserResult when="method=sideload device=visionpro" verdict="Not installed this way.">

On Vision Pro, install apps through Apple. The Nanome beta is on TestFlight.

</ChooserResult>

</Chooser>

<Callout type="note" title="Looking for prior versions?">

Find Nanome Classic downloads, earlier Nanome builds for version-matched
enterprise deployments, and the full release notes on the
[Versions page](https://nanome.ai/versions).

</Callout>

## <AppIcon name="user-circle" /> Accounts & licenses {#account}

<p class="chapter-kicker">Step 6 of 7 · Accounts and licenses</p>

Have each user sign in with their own Nanome account, even on a shared headset.
Users work in the web app at app.nanome.ai, and admins manage licenses and
organization membership at home.nanome.ai.

### 2 sites, 2 jobs {#two-sites-two-jobs}

<CardGrid :cols="2">

<Card title="app.nanome.ai" meta="The Nanome web app" href="https://app.nanome.ai/register" cta="Create an account">

Where users create their Nanome account, with an email or a Google, Microsoft,
Apple, or SSO sign-in. Also where the work lives: projects and workspaces,
structures loaded by PDB ID or dragged in from a computer, and sharing by link,
8-character code, or email invite.

</Card>

<Card title="home.nanome.ai" meta="License management" href="https://home.nanome.ai" cta="Open home.nanome.ai">

Where admins assign and reassign licenses, invite members to the organization,
set up single sign-on, download invoices under Billing, and turn on two-factor
authentication.

</Card>

</CardGrid>

<vimg src="home-nanome/account-security.webp" alt="Two-factor authentication under Account Settings, Security, at home.nanome.ai" />

*Account Settings > Security.*

### Getting a team ready

<AccordionGroup label="4 steps">

<Accordion title="1. An account for each user" teaser="Created at app.nanome.ai, with a 14-day Full trial.">

Have each user create a Nanome account at app.nanome.ai. A 14-day Full license
trial with every new account.

</Accordion>

<Accordion title="2. A seat that includes XR" teaser="Headset use takes a Collab or Full seat.">

In a headset: Collab or Full seats only. A free license covers the browser,
with 1 owned project, 3 owned workspaces and 5 structures per workspace, and
view-only access to workspaces and projects others share.

</Accordion>

<Accordion title="3. Licenses once the trial ends" teaser="Seats and pricing, or a quote from the Nanome team.">

After the trial, keep headset access with a paid seat. See what each seat
includes on the pricing page, and ask the Nanome team for volume and academic
pricing.

[Compare the seats](/home.nanome.ai/accounttiers)
· [Plans and pricing](https://nanome.ai/pricing)
· [Ask for a quote](https://nanome.ai/pricing#contact-form)

</Accordion>

<Accordion title="4. Licenses assigned by an admin" teaser="Assigned at home.nanome.ai by account email.">

As an admin, assign licenses in home.nanome.ai under **Licenses** >
**Assign Users**, using each user's account email. The license activates once
that user confirms the email Nanome sends.

<vimg src="home-nanome/licenses-owned.webp" alt="The Owned licenses table, with Assign Users at the top right, at home.nanome.ai" />

*Licenses > Assign Users. Step by step: [Manage Licenses](/home.nanome.ai/licenses).*

</Accordion>

</AccordionGroup>

<Callout type="note" title="Enterprise rollouts">

For an enterprise rollout, start with a dedicated license-admin account (for
example, CompanyName-admin): register it at home.nanome.ai and share it with
the Nanome team, who add the organization's licenses to it.

</Callout>

## <AppIcon name="login-2" /> Log in {#login}

<p class="chapter-kicker">Step 7 of 7 · Signing in on a headset</p>

On the headset login screen, choose from 2 tabs: <Btn icon="password">Password</Btn>,
for a username and password typed in the headset, or <Btn icon="key">Code</Btn>,
for a short code confirmed from a phone or laptop. The Apple Vision Pro beta has
only username and password, so SSO, Google, Microsoft, Apple and two-factor
accounts can't sign in there yet ([Vision Pro login](/nanome_v2/visionpro#log-in)).

### 2 ways in {#two-ways-in}

<AccordionGroup label="2 ways to log in on a headset">

<Accordion title="Log in with a code" teaser="Quickest in a headset, and the sign-in for SSO accounts.">

<Steps>

1. On the headset's login screen, open the <Btn icon="key">Code</Btn> tab
   to see a short code.
2. On a phone or computer, visit nanome.ai/activate, or sign in at
   app.nanome.ai and choose <Btn icon="lock-cog">Login via Device Code</Btn>.
3. Enter the code to sign the headset in to that account.

</Steps>

One user's account per code, with a new code every 5 minutes. For accounts
that use single sign-on (SSO), accounts created with Google, Microsoft or
Apple, and accounts with two-factor authentication, sign in to headsets this
way.

</Accordion>

<Accordion title="Log in with username and password" teaser="The Password tab on the headset's login screen.">

<Steps>

1. On the <Btn icon="password">Password</Btn> tab, enter the Nanome username
   and password, then choose <Btn icon="login-2">Log in</Btn>.
2. To start a new account with a 14-day free trial, choose
   <Btn icon="user-plus">Create Account</Btn> on the same screen.

</Steps>

Reset a forgotten password at home.nanome.ai.

[Login screen guide →](/nanome_v2/login)

</Accordion>

</AccordionGroup>

<Callout type="note" title="Shared headsets">

On shared headsets, choose <Btn icon="outbound">Log Out</Btn> at the bottom of
the Settings tab, so the next user starts with their own account.

</Callout>

### Next

With headsets set up and everyone able to sign in, continue with the
[Session Guide](/session-guide#plan): planning a session, building a
workspace, and running it with a group.

<style scoped>
.lineup {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 16px;
  margin: 28px 0;
}

.lineup figure {
  margin: 0;
  padding: 18px;
  border: 1px solid var(--n-border);
  border-radius: var(--n-radius-lg);
  background: var(--n-surface);
  text-align: center;
}

.lineup img {
  display: block;
  width: 100%;
  max-width: 190px;
  height: 130px;
  margin: 0 auto 12px;
  border: 0;
  object-fit: contain;
}

.lineup figcaption {
  color: var(--n-text);
  font-size: var(--n-text-sm);
  font-weight: 600;
}

@media (max-width: 640px) {
  .lineup {
    grid-template-columns: 1fr;
  }
}
.hosts {
  margin: 16px 0;
  padding: 0;
  list-style: none;
}

.hosts li {
  display: flex;
  flex-wrap: wrap;
  align-items: baseline;
  gap: 4px 12px;
  padding: 8px 0;
  border-top: 1px solid var(--n-border-soft);
}

.hosts li::before {
  display: none;
}

.hosts code {
  flex-shrink: 0;
}

.hosts span {
  color: var(--n-text-faint);
  font-size: var(--n-text-sm);
}
</style>
