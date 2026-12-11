# Machine Learning & Structure-Based Discovery of Antimalarial *Pfmrk* Kinase Inhibitors

End-to-end cheminformatics, QSAR machine learning, and structure-based molecular modelling pipeline targeting *Plasmodium falciparum* MO15-related kinase (*Pfmrk*), an essential CDK7 homologue involved in parasite cell-cycle regulation.

---

### Methodology & Workflow
1. **Cheminformatics Curation & Leakage Prevention:**
   * Curated **373 *Pfmrk* inhibitors** with quantitative IC50 data from ChEMBL, SASPinjara, and primary literature.
   * Standardized structures via **RDKit** (SMILES canonicalization, salt/counter-ion removal, charge neutralization, tautomer/stereoisomer enumeration) and deduplicated to **230 unique molecules** to eliminate train–test data leakage.
2. **Feature Engineering & Outlier Filtering:**
   * Computed **1,614 2D descriptors** using **Mordred** and RDKit.
   * Reduced dimensionality via Pearson correlation ranking (`|r| = 0.699–0.771`), iterative **Variance Inflation Factor (VIF < 10)** filtering to 6 non-redundant descriptors (`naHRing`, `SlogP_VSA8`, `nHRing`, `GGI8`, `ATS7dv`, `SRW08`), and **Cook's distance** outlier removal (`n = 215`).
3. **QSAR Model Training & Statistical Validation:**
   * Trained and hyperparameter-tuned **RBF-SVR**, **Random Forest (RF)**, and **Multiple Linear Regression (MLR)** models in **Scikit-learn** (80:20 train/test split).
   * Validated generalizability via LOO, 5-fold, and 10-fold cross-validation plus **100-iteration Y-randomization**.
4. **Applicability Domain Virtual Screening & Structure-Based Validation:**
   * Screened **12,429 external molecules** (3,417 ChEMBL approved drugs, 8,381 Phase 2/3 INDs, 631 CDK7 inhibitors) within the applicability domain using RF–SVR consensus.
   * Built a validated *Pfmrk* 3D homology model (SWISS-MODEL; 97.9% Ramachandran favoured/allowed), verified conformational stability via **200 ns explicit-solvent GROMACS MD** (RMSD, Rg, RMSF, SASA, H-bonds), and automated **AutoDock Vina** batch docking.

---

### Key Validation Results

| Model | R2 (Train) | R2 (Test) | Q2 (LOO) | Q2 (10-Fold) | Y-Rand R2 (100 iter) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **RBF-SVR (Selected)** | **0.864** | **0.837** | **0.847** | **0.831** | **-0.153** |
| **Random Forest** | 0.939 | 0.844 | 0.819 | 0.820 | 0.431 |
| **Linear Regression** | 0.778 | 0.768 | 0.766 | — | — |

---

### Tech Stack
`Python` · `RDKit` · `Mordred` · `Scikit-learn` · `Pandas` · `NumPy` · `Matplotlib` · `GROMACS` · `AutoDock Vina` · `SWISS-MODEL` · `CASTp`
