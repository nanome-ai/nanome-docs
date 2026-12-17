---
title: What's New in 2.7
---

# What's New in 2.7

Release 2.7 shipped on October 12, 2026, and 2.7.1 followed as a patch. Full release notes at [nanome.ai/versions](https://nanome.ai/versions), and videos in the [v2.7 announcement](https://nanome.ai/blog/nanome-v2.7:-comments-pocket-minimization-ligand-builder-upgrades-and-more).

<IconGrid label="What's new in 2.7" :cols="3">
<IconCard icon="message" title="Comments" href="#comments">Threaded comments, tied to atoms.</IconCard>
<IconCard icon="hexagon-plus-2" title="Builder Tool" href="#ligand-builder">Attachment points, ring fusion and auto relax.</IconCard>
<IconCard icon="minimize" title="Pocket minimization" href="#pocket-minimization">Minimize a ligand inside its binding site.</IconCard>
<IconCard icon="atom" title="Rendering" href="#rendering">GPU impostors, finer surfaces and new skyboxes.</IconCard>
<IconCard icon="lasso" title="Hover, select and measure" href="#hover-select-and-measure-on-desktop-and-web">The selection and measurement tools on desktop and web.</IconCard>
<IconCard icon="droplet" title="Pointing in XR" href="#pointing-in-xr">Whole-residue hover, tooltips and the off-hand pointer.</IconCard>
<IconCard icon="crown" title="Following" href="#following">The leader's tool and edits, live for followers.</IconCard>
<IconCard icon="player-play" title="Trajectories and file loading" href="#trajectories-and-file-loading">Playback, GROMACS files and ligand bonds.</IconCard>
<IconCard icon="dots" title="Everything else" href="#everything-else">Alignment, rotamers, exports and more.</IconCard>
</IconGrid>

## <AppIcon name="message" /> Comments {#comments}

<DocVideo src="v2-7/comments.mp4" caption="Comments, from the v2.7 release video. The Agent tag in the video is for illustration." />

Comments inside the workspace, threaded and tied to the atoms they're about, with replies, @mentions, reactions and unread tracking. Post one on an annotation, a scene or the whole workspace. Annotations and comments now share one panel. For comments in full, see the [Tools Panel page](/nanome_v2/toolspanel#comments).

## <AppIcon name="hexagon-plus-2" /> Builder Tool {#ligand-builder}

- Attachment points that follow each atom's valence and hybridization, fragment previews before they attach, torsions that snap to favorable angles, and rings that close automatically.
- Use **Replace** to fuse a ring fragment onto an existing ring, with an aromatic preview.
- **Auto relax**, which cleans up nearby geometry after each edit, and aromaticity recalculated every time.

Details in the [Builder Tool](/nanome_v2/toolspanel#builder-tool) section of the Tools Panel page.

## <AppIcon name="minimize" /> Pocket minimization {#pocket-minimization}

<DocVideo src="v2-7/pocket-minimization.mp4" caption="Pocket minimization in Nanome XR, from the v2.7 release." />

Minimize a ligand in place inside a receptor's binding site, with a rigid receptor, a flexible pocket or flexible side chains, and a pocket radius from 2 Å to 10 Å. Results: the energy, the ligand RMSD and the pocket RMSD. No pocket minimization for ligands that contain metal atoms. For the settings, see [Pocket minimization](/nanome_v2/toolspanel#pocket-minimization) on the Tools Panel page.

## <AppIcon name="atom" /> Rendering {#rendering}

Atoms and bonds drawn as GPU impostors, which stay smooth at any zoom and raise frame rates on large structures. Molecular surfaces generated at a higher resolution. Procedurally generated skyboxes of mountains in each theme's colors, which trim about 30 MB from the Quest download. Themes and night mode reach Nanome Web too.

## <AppIcon name="lasso" /> Hover, select and measure on desktop and web {#hover-select-and-measure-on-desktop-and-web}

<DocVideo src="v2-7/web-hover-select-measure.mp4" caption="Hovering, selecting and measuring in Nanome Web, from the v2.7 release." />

Hover to highlight atoms, bonds and residues, and click to select them. Pick atoms, residues or chains with the Selection tool, measure distances, angles and dihedrals with the Measurement tool, and double-click to zoom to a residue or an entry. Nanome Web can also create and remove interaction components. In Nanome Web, find these tools on the [tool rail](/nanome_web/workspace#tool-rail).

## <AppIcon name="droplet" /> Pointing in XR {#pointing-in-xr}

Whole-residue highlighting with the default [Pointer](/nanome_v2/toolspanel#pointer), an off-hand that always works as a pointer, and tooltips with the details of interactions, measurements and text notes. To toggle mute, press the off-hand controller's primary button (**X**, or **A** in left-handed mode).

## <AppIcon name="crown" /> Following {#following}

The leader's current tool, mode, hovers, selections and edits, shown to followers as they happen. Follow chains that lead to the person at the end, and a steadier Spotlight. Nanome Web viewers follow straight away. For the controls, see [Spotlight Mode](/nanome_v2/scenespanel#spotlight-mode) on the Scenes Panel page.

## <AppIcon name="player-play" /> Trajectories and file loading {#trajectories-and-file-loading}

<DocVideo src="v2-7/web-md-playback.mp4" caption="Trajectory playback in Nanome Web: an IRMOF-16 metal-organic framework supercell with a guest polymer." />

In Nanome XR, upcoming frames computed in the background during playback. Interactions, annotations and residue labels that update as frames advance. GROMACS `.gro` files that load faster and split into chains where residue numbering restarts. For PDB and mmCIF files with a PDB ID, ligand bonds now come from the RCSB copy of the Chemical Component Dictionary, bonds the dictionary flags as metal coordination are no longer drawn as covalent bonds, and covalently bound ligands keep their bond to the protein. For playback in Nanome Web, see [MD Trajectory Playback](/nanome_web/mdplayback).

## <AppIcon name="dots" /> Everything else {#everything-else}

- Structure alignment on the server, with **CE-Align** or **TM-Align**.
- In the Residue Editor, rotamer scoring against visible atoms or all atoms, and much faster rotamer suggestions in large workspaces.
- Components gained **Delete Atoms**, an atom count on hover and a grayed look when empty. Distance components can include atoms from every entry.
- Clash markers that grow with how much atoms overlap.
- Metal coordination detection for methionine sulfur, iron-sulfur cluster sulfides and aromatic nitrogens in ligands, such as those in porphyrin and imidazole rings.
- Hide annotations one at a time or all at once.
- In Nanome Web, use **Export analysis** in the [workspace menu](/nanome_web/home#workspaces) to download the current scene's interactions, measurements and minimization history as a ZIP of CSV files.
- A new sortable table for Projects, Workspaces, Ligands and rotamer lists.
- Instant updates to presence, invitations and join requests.
- Limits on free licenses (1 owned project, 3 owned workspaces, 5 structures per workspace), a warning 30 days before a license expires, and sign-in errors that explain what went wrong.

## <AppIcon name="clock" /> Release 2.6 {#release-2-6}

Release 2.6 added:

- scene recording, in the [Scenes Panel](/nanome_v2/scenespanel#recording-a-scene)
- the Residue Editor and MARA Tools in XR, in the [Tools Panel](/nanome_v2/toolspanel)
- Halogen-π interactions
- view presets in the Ligands tab
- PDBQT import
