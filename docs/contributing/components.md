---
title: Interactive components
---

# Interactive components

Use the components below in any page here, since every page is markdown. They
cover the patterns a guided page needs: a picker that narrows to one answer,
collapsible detail, tabs, cards, numbered steps, and copyable blocks.

Keep headings in markdown. The right-hand rail is built from the headings on
the page, so a reader can't navigate to a heading rendered inside a component.

## Voice

Apply Alex McNerney's rule to every sentence a reader sees:

> Avoid gnomic present and aphorisms, instead prefer imperatives and noun
> phrases.

Gnomic present: a timeless statement of general truth, such as "Each license
covers one device at a time." Rewrite it as one of these, and cut an aphorism
or turn it into the instruction or fact behind it.

- **Something the reader does:** an imperative. "To bring a structure closer,
  grab the workspace and pull it toward you."
- **A control, setting or menu item:** an imperative verb phrase, like a menu
  item. "Send this workspace to Nanome XR on your headset."
- **What something is** (a caption, card blurb, status or limit): a noun
  phrase. "One device at a time per license."
- **Something the app does on its own:** a noun phrase, or the reader's side of
  it. "No pointer while a hand is on a menu." Never tell the reader to do the
  app's job.

Where none of these fits, or converting would change the meaning, keep a plain
sentence with a concrete subject. Keep the connecting words ("so", "because")
that hold a paragraph together.

## Chooser

A sequence of questions, shown one at a time, that ends in one answer. The
answers are written to the query string, so any state of the picker is a link
you can paste into a ticket.

<Chooser
  param="mdm"
  title="Which device management service fits?"
  :steps="[
    {
      id: 'device',
      label: 'Which headset?',
      options: [
        { id: 'meta', label: 'Meta Quest', detail: 'Quest 3 and Quest 3S' },
        { id: 'samsung', label: 'Galaxy XR', detail: 'Android XR' },
        { id: 'apple', label: 'Apple Vision Pro', detail: 'visionOS' }
      ]
    },
    {
      id: 'fleet',
      label: 'How many headsets?',
      when: 'device',
      options: [
        { id: 'one', label: 'Just one', detail: 'A single shared headset' },
        { id: 'many', label: 'A fleet', detail: 'Several, across a team' }
      ]
    },
    {
      id: 'budget',
      label: 'Is there budget for device management?',
      when: 'device=meta fleet=many',
      options: [
        { id: 'no', label: 'Free tooling only' },
        { id: 'yes', label: 'There is budget' }
      ]
    }
  ]">

<ChooserResult when="fleet=one" verdict="A single headset needs no MDM">

Set up the headset by hand, which takes less time than enrolling it. Skip
device management and go straight to installing Nanome.

</ChooserResult>

<ChooserResult when="device=meta fleet=many budget=no" verdict="Meta Horizon Managed Services">

The only free option, for Meta hardware only.

</ChooserResult>

<ChooserResult when="device=meta fleet=many budget=yes" verdict="ArborXR or ManageXR">

Paid services for Quest fleets, both with app distribution and kiosk mode.

</ChooserResult>

<ChooserResult when="device=samsung|apple fleet=many" verdict="A paid service, or an Apple MDM">

Meta's free tooling manages Meta hardware only, so use a paid service for a
Galaxy XR or Vision Pro fleet.

</ChooserResult>

</Chooser>

Write conditions as strings. `device=meta` matches one answer,
`device=meta fleet=many` requires both, `device=meta|samsung` matches either,
and `device!=meta` matches anything else. Give the last result `when="*"` to
catch whatever the others miss.

## Accordions

Rows with a title and a one-line teaser, and the detail behind a toggle. Rows
are native `<details>`, so the body is in the built HTML and both the site
search and a browser's own find-on-page still reach it.

<AccordionGroup label="6 network checks">

<Accordion title="Outbound HTTPS" teaser="Port 443 has to reach Nanome's hosts.">

Nanome connects outbound over 443. No inbound ports to open.

</Accordion>

<Accordion title="Captive portals" teaser="A headset cannot sign in to a splash page." tag="Common">

Guest networks that open a sign-in page in a browser will not work, because a
headset has nowhere to show that page during setup.

</Accordion>

<Accordion title="Bandwidth" teaser="What a shared session actually uses.">

Plan for a few Mbps per user in a session: a short burst to load a large
structure, and a steady, small flow for the session itself.

</Accordion>

</AccordionGroup>

## Tabs

For content that splits by vendor or platform rather than by a sequence of
questions.

<Tabs :labels="['ArborXR', 'ManageXR', 'Meta HMS']" :notes="['Paid', 'Paid', 'Meta only']">
<Tab>

Enrol the headset from the ArborXR console, then push Nanome from the app
library.

</Tab>
<Tab>

Add the device to a group in ManageXR, then assign Nanome to that group.

</Tab>
<Tab>

Meta Horizon Managed Services: free, for Meta hardware only.

</Tab>
</Tabs>

## Cards

<CardGrid :cols="3">

<Card badge="Free" title="Meta Horizon" meta="Meta hardware only" href="https://www.meta.com/business/" cta="Open site">

App distribution, kiosk mode, and remote enrolment for Quest.

</Card>

<Card badge="Paid" title="ArborXR" meta="Quest, Pico, Vision Pro" href="https://arborxr.com" cta="Open site">

Cross-vendor fleet management with remote support.

</Card>

<Card badge="Paid" title="ManageXR" meta="Quest, Pico" href="https://managexr.com" cta="Open site">

Fleet management with a configurable home screen.

</Card>

</CardGrid>

## Steps

<Steps>

1. Open the admin console and sign in.
2. Create a device group for the team that will use Nanome.
3. Add Nanome to that group's app library.
4. Enrol each headset into the group.

</Steps>

## Copyable blocks

<CopyBlock title="Allowlist" :lines="[
  '*.nanome.ai',
  'app.nanome.ai',
  'home.nanome.ai',
  '*.meta.com',
  '*.oculus.com'
]" />

## Callouts

<Callout type="tip" title="Recommended">

Build the workspace in the web app, then open it anywhere else.

</Callout>

<Callout type="warning" title="Check before the session">

Set permissions per workspace, before anyone joins. Changing them after
invitations go out does not update who already has access.

</Callout>
