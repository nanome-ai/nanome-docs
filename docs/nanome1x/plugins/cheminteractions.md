---
title: Chemical Interactions
---

# Chemical Interactions

Visualize ligand-receptor and protein-protein interactions, calculated with [Arpeggio](https://github.com/PDBeurope/arpeggio).


##  Instructions

<ShotRow src="plugins-page/chem_interactions_menu_labeled.png" alt="The Chem Interactions menu with 5CEO as Structure 1, Specific Structures picked as the selection mode, and the Display settings" crop="30.0,12.0,40.8,84.0">

<Steps>

1. Select Structure 1 from the dropdown. Choose the receptor, or the larger of the 2 interacting proteins.

2. Set your Selection mode for Structure 2
    - **Selected Atoms/Residues**: Use the atoms/residues selected in the workspace, and calculate interactions with Structure 1.
        - Atoms/residues from any complex in the Entry List.
        - No need for the Structure 2 dropdown
    - **Specific Structures**: Select either another complex in the workspace, or a ligand extracted from Structure 1.
        - Ligands detected automatically when the Structure 1 dropdown is populated, and added to the choices for Structure 2.
    - For a faster calculation, use fewer atoms in the Structure 2 selection. A full protein-protein calculation can take a long time to render, so narrow the selection as much as you can.

3. Press Calculate to identify interactions using Arpeggio and render results in your workspace.

4. Modify the Display Settings to show or hide interactions of interest.
    - Change the visibility or color of each interaction type
    - **Show All**: Show all interaction types, hide them all, or go back to the default ones. Its label cycles through Show All, Hide All and Show Default.
    - **Clear Frame**: Delete all interaction lines visible in the workspace.
    - **Distances**: Label each visible interaction line with its length in Å.

</Steps>

<UiList label="Chem Interactions menu">
<UiItem name="Structure 1" area="31.1,20.0,19.2,11.3">The receptor, or the larger of the 2 interacting proteins.</UiItem>
<UiItem name="Structure 2" area="50.5,20.0,18.7,11.3">Another complex, or a ligand found in Structure 1. Used with Specific Structures.</UiItem>
<UiItem name="Selected Atoms/Residues" area="31.1,33.2,38.1,5.0">Selection mode that uses the atoms/residues selected in the workspace.</UiItem>
<UiItem name="Specific Structures" area="31.1,38.3,38.1,5.1">Selection mode that uses the Structure 2 dropdown. Picked here.</UiItem>
<UiItem name="Calculate" area="31.1,44.4,38.1,7.2">Find the interactions with Arpeggio and draw them in the workspace.</UiItem>
<UiItem name="Show All" area="31.4,59.7,6.8,3.7">Show or hide all interaction types. Its label cycles through Show All, Hide All and Show Default.</UiItem>
<UiItem name="Clear Frame" area="44.2,59.7,9.6,3.7">Delete all interaction lines visible in the workspace.</UiItem>
<UiItem name="Distances" area="56.8,59.4,12.2,4.4">Label each interaction line with its length in Å.</UiItem>
<UiItem name="Interaction types" area="32.0,65.3,16.6,30.1">Show or hide each interaction type.</UiItem>
<UiItem name="Colors" area="52.3,65.3,15.1,30.1">Set the color of each interaction type.</UiItem>
</UiList>

</ShotRow>
