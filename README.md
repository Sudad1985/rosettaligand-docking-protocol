# RosettaLigand Docking Protocol (Appendix 4)

This repository contains **Appendix 4 — Protocol for ligand docking with RosettaLigand**,  
extracted and cleaned from *Sudad A. Dayl’s PhD Thesis (2018, University of Leicester)*.  

The protocol provides a **step-by-step workflow** to:
- Generate ligand parameter files (`molfile_to_params.py`)  
- Add ligands to receptor models  
- Set up docking using XML & option files  
- Run RosettaLigand locally or on HPC clusters  
- Filter and rank poses by energy (`interface_delta_X`)

## 🧪 Example ligand
- **Target receptor**: hP2X7R  
- **Ligand**: AZ10606120 (allosteric antagonist)

## 📂 Repository structure
```
rosettaligand-docking-protocol/
├── Appendix4_RosettaLigand_Protocol.md
└── README.md
```

## 🖥️ Rosetta version
This protocol was originally run with **Rosetta 2015.39.58186** on macOS and HPC.

## 📚 References
- Davis IW, Baker D. *RosettaLigand docking with full ligand and receptor flexibility.* J Mol Biol (2009).  
- Lemmon G, Meiler J. *Rosetta Ligand docking with flexible XML protocols.* Methods Mol Biol (2012).

---

⭐ **Tip:** You can adapt this protocol to any ligand by changing the `.mol2` file and the XML center coordinates.
