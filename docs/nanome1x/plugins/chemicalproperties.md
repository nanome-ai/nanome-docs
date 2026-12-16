---
title: Chemical Properties
---

# Chemical Properties

Chemical properties of a complex, calculated with RDKit.

<vimg src="plugins-page/chemicalproperties_plugin.png" alt="The Chemical Properties menu for 5202, showing its 2D structure and properties such as MW, logP and TPSA, beside the molecule in 3D" />

If you host this plugin yourself, install RDKit by following the [RDKit install guide](https://www.rdkit.org/docs/Install.html).

Use the plugin's "snapshots" feature to take a snapshot of a complex and compare properties against other snapshots. Snapshots only persist while the plugin is active, so deactivating the plugin will lose the current snapshots.

To create a snapshot, select a complex and press the "snapshot" button.

To view a table comparison of your snapshots, press the "view snapshots" button.

In the snapshots view:

- Press a column header to switch through the sorting options for that column: once to sort ascending, a second time to sort descending, and a third time to remove sorting on that column.
- Press a snapshot row to bring up a window with a 2D rendering of the snapshot, as well as the snapshot timestamp and options to rename, load (as a new entry), replace (back into its original entry) or delete the snapshot.
- Press "export csv" to save the snapshot names, SMILES string, and properties to ~\Documents\nanome\snapshots on the computer running Nanome.
