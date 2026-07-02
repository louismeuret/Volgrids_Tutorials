# Computing SMIFs over a Trajectory

SMIFs can be computed for every frame of a molecular dynamics trajectory, not just for a static structure. The output is a multi-frame `.cmap` file where each frame stores its own set of interaction grids.

![Trajectory SMIF tutorial](compute_traj.gif)

## Steps

### 1. Activate the environment

```bash
conda activate volgrids
```

### 2. Check input files

```bash
ls
```

Input: a topology PDB file and an `.xtc` trajectory file, the inputs can be all the files supported by MDAnalysis.

### 3. Compute SMIFs for each trajectory frame

```bash
volgrids smiffer correct_topol_pept.pdb --traj traj_PEPT_small.xtc
```

The tool processes each frame sequentially, printing progress as it goes:

```
>>> Frame 0/10
>>> Frame 1/10
...
```

Each frame runs the full SMIF pipeline (APBS + 5 interaction grids). For large trajectories it can start to take a lot of time and space, you can run the calculation on multiple cores using the **-n** that specify the number of cores, or skip the apbs calculation that take half the calculation time using **-c "SMIF_APBS=false"**.

The output is a `.cmap` file for each interaction type, with one grid slice per trajectory frame.

### 4. Open the result in ChimeraX

It's possible to move the sliders on the bottom right of the page to view the differents frames. 

**First frame:**
![First frame](traj_1.png)

**Fifth frame:**

![5th Frame](traj_2.png)

To play the trajectory alongside the grids, you can use **coordset #1; vseries play #2**, replace #1 and #2 by the number corresponding to your grids. if you want to stop the playback, use: **coordset stop #1; vseries stop #2**