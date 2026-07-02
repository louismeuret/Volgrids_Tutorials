# Computing Occupancy Grids for Peptide–Protein Interactions

Occupancy grids (OGs) track where a molecule spends time across a trajectory. By multiplying an occupancy grid from one molecule against a SMIF grid from another, you can identify regions of space where specific interactions are formed.

This tutorial uses a peptide and a protein extracted from a simulation into two separate trajectories.

![Occupancy grids tutorial](occupancy.gif)

## Steps

### 1. Activate the environment

```bash
conda activate volgrids
```

### 2. Check input files

```bash
ls -ltr
```

Input: `correct_topol_prot.pdb` + `traj_PROT_small.xtc` (protein), and `correct_topol_pept.pdb` + `traj_PEPT_small.xtc` (peptide).

### 3. Compute SMIFs for the protein trajectory

```bash
volgrids smiffer correct_topol_prot.pdb -t traj_PROT_small.xtc -n 10 -c "SMIF_APBS=false"
```

- `-n 10`: compute 10 frames at a time (parallelism)
- `-c "SMIF_APBS=false"`: skip the APBS electrostatics grid to reduce computation time


![smifs of the traj loaded in chimerax](stackings_prot.png)


### 4. Compute occupancy grids for the peptide trajectory

```bash
volgrids smutils occupancy correct_topol_pept.pdb --traj traj_PEPT_small.xtc -c "SMIF_APBS=false"
```

This produces per-channel occupancy grid files (`.og.cmap`) encoding where the peptide's interaction sites are located across all frames.

![](og_grid_pept.png)

### 5. Compute the overlap between the two grids

```bash
volgrids vgtools op mul correct_topol_pept.stk.og.cmap correct_topol_prot.stk.cmap output_occupancy_stacking.cmap
```

The element-wise multiplication keeps only the voxels where both grids have non-zero values i.e., regions where the peptide's stacking occupancy overlaps with the protein's stacking SMIF. The result visualized in grey shows where pi-stacking interactions are formed between the two molecules.

### 7. Visualisation of the results in ChimeraX 

We can now follow the evolution of the interactions during our trajectories, for example at the first frame: 
![stacking interactions at first frame](intersection_frame_1.png)

Or at frame 10:

![](intersection_frame_10.png)