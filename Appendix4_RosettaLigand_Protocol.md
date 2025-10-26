# Appendix 4 — Protocol for Ligand Docking with RosettaLigand

This protocol outlines the ligand docking workflow using **RosettaLigand**.  
The **hP2X7R selective antagonist AZ10606120** is used as an example ligand.

---

## 1. Ligand Parameter File Generation

The mol2 file of the antagonist was converted to a Rosetta parameter file using the `molfile_to_params.py` script.  
This produces:
- A new ligand PDB file (`AZ1_001.pdb`)  
- A Rosetta params file (`AZ1.params`)

```bash
molfile_to_params.py -n AZ1 AZ_106.mol2
```

---

## 2. Add Ligand to Receptor Models

Append the ligand coordinates to the end of each receptor model PDB file:

```bash
cat AZ1_001.pdb >> model1.pdb
```

Repeat this step for all receptor model files you intend to use.

---

## 3. Ligand Docking XML File

Create an XML instruction file, for example:

```
ligand_dock_P2X7.xml
```

Define:
- The docking site coordinates (X, Y, Z)  
- The receptor–ligand docking movers  
- Scoring functions and filters  

Example XML files are available in the official Rosetta demos.

---

## 4. Ligand Docking Options File

Prepare a Rosetta options file, for example:

```
ld.options
```

This file should specify:
- Input PDB file(s)
- Ligand parameter file(s)
- XML protocol file
- Additional docking settings

---

## 5. Running RosettaLigand Docking

You can run RosettaLigand locally or on an HPC cluster.

### Example: Local run (macOS)

```bash
rosetta_scripts.default.macosclangrelease     @ld.options     -out:file:atom_tree_diff p2x7.out     -nstruct 1000     -out:prefix 1st_
```

### Example: HPC cluster run with PBS

```bash
#!/bin/bash
#PBS -N AZ1
#PBS -l walltime=48:00:00
#PBS -l pvmem=4gb
#PBS -m bea
#PBS -M saad1@le.ac.uk

module load intel/impi/4.1.3
module load intel/compilers/14.0.2
module load gcc/4.8.1
module load rosetta/2015.39.58186

cd /scratch/strubio/saad1/rosetta_p2x7_AZ_docking_D92

/cm/shared/apps/rosetta/2015.39.58186/main/source/bin/rosetta_scripts     @ligand_dock.options1     -database /cm/shared/apps/rosetta/2015.39.58186/main/database     -out:file:atom_tree_diff p2x7_1.out     -nstruct 1000     -out:prefix 1_
```

---

## 6. Structure Filtering by Energy

After docking, the **top 10% of structures** (based on Rosetta total energy) are extracted from the merged output silent file:

```
p2x7.out
```

Rank these by ligand binding energy to identify the best-scoring models.

---

## 7. Best Pose Selection

Use `extract_atomtree_diffs` and `awk` to extract poses with the lowest `interface_delta_X` values:

```bash
extract_atomtree_diffs.default.macosclangrelease     -database /Users/sudad/rosetta/rosetta_bin_mac_2015.38.58158_bundle/main/database     -extra_res AZ1.params     -s p2x7.out     -tags $(./best_ifaceE.py -n 1000 -f 1000 p2x7.out)

awk '/^interface_delta_X / {print FILENAME, $NF}' *_P2X7_*.pdb | sort -nk2
```

---

## 📚 References

- Davis IW, Baker D. *RosettaLigand docking with full ligand and receptor flexibility.* J Mol Biol. 2009.  
- Lemmon G, Meiler J. *Rosetta Ligand docking with flexible XML protocols.* Methods Mol Biol. 2012.

---
