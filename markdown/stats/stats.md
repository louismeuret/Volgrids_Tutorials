# Inspecting Grid Statistics

After computing or converting grids, you can inspect their contents using `vgtools summary` and `vgtools histogram`. This tutorial uses the `.mrc` and `.cmap` files produced by the conversion tutorial.

![Stats tutorial](stats.gif)

## Steps

### 1. Activate the environment

```bash
conda activate volgrids
```

### 2. Explore available subcommands

```bash
volgrids vgtools
```

### 3. Summarize a CMAP file

```bash
volgrids vgtools summary 1akx.cmap
```

This prints metadata and statistics for each channel in the file:

```
>>> Grid summary: 1akx.cmap
... fmt: CMAP, ngrids: 6
... grid: 1akx.apbs
...... resolution: 168x258x135; deltas: (0.25,0.25,0.25)
...... box: (-20.34,-34.10,-18.55)->(21.66,30.40,15.20)
...... min: -2.25e+01; max: 0.00e+00; mean: -7.04e+00
...... non-zero points: 4711810/5851440 (80.52%)
... grid: 1akx.hbacceptors
...
```

### 4. Show the voxel value distribution

```bash
volgrids vgtools histogram 1akx.stacking.mrc
```

```
>>> Voxel distribution: 1akx.cmap
volgrids vgtools histogram 1akx.stacking.mrc
>>> Voxel distribution: 1akx.stacking.mrc
Non-zero voxels: 774895/5851440 (13.24%)
  p  50: 4.843e-08
  p  75: 0.001372
  p  90: 0.1087
  p  95: 0.5706
  p  99: 2.423
  p99.9: 3.439
```
![](smif_histogram.png)