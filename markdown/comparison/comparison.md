# Comparing SMIF Grids Between Trajectory Frames

This tutorial shows how to compare SMIF grids computed for different frames of a trajectory — both statistically and by creating a difference grid.

![Comparison tutorial](comparison.gif)

## Steps

### 1. Activate the environment

```bash
conda activate volgrids
```

### 2. Check input files

```bash
ls
```

### 3. Compute SMIFs for the trajectory (without APBS, 4 frames at a time)

```bash
volgrids smiffer correct_topol_pept.pdb --traj traj_PEPT_small.xtc -c "SMIF_APBS=false" -n 4
```

This produces one multi-frame `.cmap` per interaction channel (e.g., `correct_topol_pept.stk.cmap`).

### 4. Unpack the per-frame CMAP into individual MRC files

```bash
volgrids vgtools unpack correct_topol_pept.stk.cmap
```

This extracts each frame into a separate `.mrc` file:

```
correct_topol_pept.0000.mrc
correct_topol_pept.0001.mrc
...
correct_topol_pept.0009.mrc
```

### 5. Compare two frames statistically

```bash
volgrids vgtools compare correct_topol_pept.0000.mrc correct_topol_pept.0009.mrc
```

```
>>> Comparing grids: correct_topol_pept.0000.mrc vs correct_topol_pept.0009.mrc (threshold=1.00e-03)
...>>> 193079/1907400 points differ (10.12%)
...>>> Accumulated difference: 7.13e+04 (avg 3.69e-01 per point)
```

### 6. Explore available grid operations

```bash
volgrids vgtools op
```

Available operations: `abs`, `add`, `sub`, `mul`, `div`, `and`.

### 7. Create a grid of the common interaction points

```bash
volgrids vgtools op mul correct_topol_pept.0000.mrc correct_topol_pept.0009.mrc diff.mrc
```

Element-wise multiplication keeps only voxels that are non-zero in both frames, producing a grid of their shared interaction regions.

### 8. Viewing the grids in ChimeraX:

**correct_topol_pept.0000.mrc** and **correct_topol_pept.0009.mrc**
![Input grids](diff1.png)

And the result: **diff.mrc**
![Input grids](diff2.png)