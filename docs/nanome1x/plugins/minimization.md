---
title: Minimization
---

# Minimization

Optimize the conformation of the selected molecule or complex with the [molecular mechanics force fields](https://open-babel.readthedocs.io/en/latest/Forcefields/Overview.html) implemented in [Open Babel](https://openbabel.org/), to find a geometry where the net force on each atom is as close to zero as possible.

<vimg src="plugins-page/minimization_plugin.png" alt="The Plugin List with Minimization selected and its Advanced Settings button" />

## Instructions

To use the minimization plugin, activate it from the Stacks menu and select one or more complexes in the Entry List. Then press Run to use the default settings.

For a separate Minimize menu, press the gear button on the **Modify** menu's Compute tab. It has **Force Fields**, **Number of Steps**, a **Steepest Descent** toggle and **Start minimization**, as [Main Menus](/nanome1x/navigation/menus#compute) shows.

Toggle the separate **Auto-minimize** feature on or off in the Prep tab of the [MedChem Tools](/nanome1x/navigation/toolsmenu#medchem-tools). Turn it on to minimize small molecules or edits to the protein automatically. See [MedChem Tools](/nanome1x/navigation/toolsmenu#medchem-tools) for more.

Stop the minimization process at any time by pressing the 'Stop' button.


## Settings

Before a run, view and change the settings from **Advanced Settings**, the gear button above **Run** in the Stacks menu.

Force fields supported in Nanome: *General Amber*, *Ghemical*, *MMFF94*, *MMFF94s*, and *Universal*. Default force field: **Universal**.

Choose from 2 first derivative methods:
- **Steepest Descent**: robust when the structure starts far from a minimum.
- **Conjugate Gradient**: faster convergence once the structure is near a minimum.

Select up to 5000 steps (default 2500) and press **Start Minimizing**. The selected structures then get bounding boxes, and their energies are minimized.


