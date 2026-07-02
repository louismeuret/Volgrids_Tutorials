# Computing SMIFs for a Single Structure

Statistical Molecular Interaction Fields (SMIFs) describe where different types of molecular interactions can occur around a structure. They are computed across 6 channels: electrostatics (APBS), HB acceptors, HB donors, hydrophilic, hydrophobic, and stacking. Here is a short example on how to compute them using Volgrids.

![Simple SMIF tutorial](simple_smif.gif)

## Steps

### 1. Activate the environment

```bash
conda activate volgrids
```

### 2. Check input files

```bash
ls -ltr
```
Volgrids support pdb format, and all the topology format supported by MDAnalysis.

### 3. Compute SMIFs for a PDB structure

```bash
volgrids smiffer 1akx.pdb 
```

The tool first runs APBS for the electrostatics grid, then computes the remaining 5 interaction grids. This produces 6 files in `mrc` format it's supported by ChimeraX and Pymol. If you want to open the files in VMD, you need to select the dx format (-c "OUT_FORMAT=DX"), if you want to output in CMAP format, which is a format that contain all the grids in a same file, **-c "OUT_FORMAT=CMAP"**



### 4. Visualize in ChimeraX

Open `1akx.cmap` (or the .mrc files) in ChimeraX to explore the grids. Use the slider in the Volume viewer to navigate between channels and adjust the isovalue threshold (the colored bar in the isovalue histogram) to see where interaction values are highest. The last channel is the stacking field.

You can toggle which grids are displayed in the Models panel, on the right side, in our case we choosed to show the apbs and stacking grids. 

![](grids_chimerax.png)

