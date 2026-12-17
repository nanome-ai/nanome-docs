---
title: Antibody Representation
---

# Antibody Representation

Add the IMGT color scheme, label antibody regions on a selected protein, and highlight CDR loops. Select CDR loops independently from a table of Antibody Regions, for calculations or representational changes. The plugin modifies only antibodies and fragments of antibodies, and leaves the representation of antigens in the complex unchanged.

Find the plugin in the Stacks menu. Select the antibody structure in the Entry List, click Activate and then Run. The structure then updates, with heavy and light chains colored in grays and CDR loops colored according to the IMGT scheme.

<vimg src="plugins-page/antibodies/image1.png" alt="The Stacks menu with Antibody Representation selected and its Activate button" />

<table>
<tbody>
<tr>
<td width="50%"><vimg src="plugins-page/antibodies/image4.png" alt="5GGS after the run, with the antibody chains in grays and the CDR loops in color" /></td>
<td width="50%"><vimg src="plugins-page/antibodies/image7.png" alt="The 5GGS Regions table, with H and K columns of CDRH1 to CDRH3 and CDRK1 to CDRK3" /></td>
</tr>
</tbody>
</table>

*Output of run on PDB code 5GGS, PD-1 + pembrolizumab Fab and Regions Table. Only the antibody portions recolored and labeled, with the antigen protein as loaded*

Select CDR loops from the table by clicking the labeled buttons. The 3D structure then shows selection highlights on the loops.

<vimg src="plugins-page/antibodies/image10.png" width="100%" alt="A close-up of PD-1 and the labeled CDR loops of 5GGS, with 2 loops selected in the 5GGS Regions table" />

*5GGS close up of the interface of PD-1 with the CDR loops of the antibody fragment, with 2 loops selected in the table and on the structure*

## Application of CDR Selections
Use CDR loops selected in the Regions table with other Nanome menus and plugins, for example the [Chemical Interactions](cheminteractions.md) and **High Quality Surfaces** plugins.

<table>
<tbody>
<tr>
<td width="50%"><vimg src="plugins-page/antibodies/image9.png" alt="The Stacks menu with Chemical Interactions selected and its Settings, Deactivate and Run buttons" /></td>
<td width="50%"><vimg src="plugins-page/antibodies/image6.png" alt="The Stacks menu with High Quality Surfaces selected and its Activate button" /></td>
</tr>
</tbody>
</table>

### Chemical Interactions on CDR loops

Find interactions between the residues of the selected CDR loops and protein residues within 5 Å, in 4 steps:

<vimg src="plugins-page/antibodies/image8.png" alt="The 5GGS Regions table with CDRH3 and CDRK3 selected, beside the Chem Interactions menu with 5GGS as Structure 1 and Selected Atoms/Residues picked" />

1.  Make selections in the Regions table
2.  Activate and Run the Chemical Interactions plugin from the Stacks menu to launch the plugin menu
3.  In the menu, confirm the selection of your protein, the selection of “Selected Atoms/Residues”, and make any adjustment to what interactions to show.
4.  Click “Calculate”

*The result, in the 5GGS close-up above: the dotted lines are the Chemical Interactions made by the residues of the 2 selected CDR loops.*

### High Quality Surfaces on CDR loops

Add surfaces to any selection of CDR loops in 5 steps:

1.  Make selections in the Regions table
2.  Activate the High Quality Surfaces plugin from the Stacks menu to launch the plugin menu
3.  In the menu, select the protein, and a chain that contains the selection or the entire protein.
4.  In the right panel of the menu, set the Selection Only toggle to On, to apply surfaces to the selected CDR loops in the Regions table, as well as any other selections made on the structure using the select tool, Entry List, or other menus.  
5.  Click “Generate”, then adjust surface color and opacity.

<vimg src="plugins-page/antibodies/image5.png" alt="The High Quality Surfaces menu with 5GGS as the entry and Selection Only on, beside the 5GGS Regions table with CDRH3 and CDRK3 selected" />


## Citations

David Příhoda. (2021). AbNumber: Convenience Python APIs for antibody numbering and alignment using ANARCI (Version 0.3.2). Retrieved from https://github.com/prihoda/AbNumber/

Dunbar, J., & Deane, C. M. (2016). ANARCI: antigen receptor numbering and receptor classification. Bioinformatics, 32(2), 298-300. https://doi.org/10.1093/bioinformatics/btv552
