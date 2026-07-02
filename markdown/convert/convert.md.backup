# Converting a Grid to another format

One of the volgrids format (`.cmap`) bundles all interaction channels into a single file. This tutorial shows how to convert it into individual `.mrc` files,one per channel, for use with tools that require the standard MRC format for example.
It's possible to convert all the formats to the other ones, note that to pack multiple single grid into a cmap, you will need to use **volgrids pack**

![Conversion tutorial](convert.gif)

## Steps

### 1. Activate the environment

```bash
conda activate volgrids
```

### 2. Explore available commands

```bash
volgrids vgtools
```

### 3. Convert the CMAP to MRC

```bash
volgrids vgtools convert 1akx.cmap -f mrc
```

This produces one `.mrc` file per interaction channel:

```
1akx.apbs.mrc
1akx.hbacceptors.mrc
1akx.hbdonors.mrc
1akx.hydrophilic.mrc
1akx.hydrophobic.mrc
1akx.stacking.mrc
```

