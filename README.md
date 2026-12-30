# Hi, I'm Elga Bintang Caputra 👋

### Software Engineering (SMK RPL) Student · Self-Directed Computational Biology & Bioinformatics Portfolio

I am a Vocational High School (*SMK*) student in **Software Engineering (*Rekayasa Perangkat Lunak / RPL*)** at **SMKN 1 Boyolangu, East Java**, with a strong interest in **Bioinformatics and Computational Biology**.

Outside of school, I learn by building **reproducible, self-directed computational projects** using real public biological datasets from NCBI—focusing on clean Python data pipelines, data quality auditing, statistical validation, leakage-free machine learning evaluation, and automated testing (`pytest` / `Snakemake`). Alongside my national student research competition (**OPSI 2026**), this profile documents two focused independent projects in **COI DNA barcoding & phylogenetics** and ***Escherichia coli* antimicrobial resistance (AMR) genomic auditing**.

> **🎯 Seeking Internship (PKL):** I am currently looking for a **Bioinformatics / Computational Biology internship (PKL)** at Indonesian university laboratories or research institutes (e.g., IPB, UB, BRIN). As an RPL student, I can assist research teams with **Python data pipelines, sequence/data QC, statistical visualization, automated testing, and interactive dashboards (Streamlit/web)**—and I warmly welcome expert feedback, mentorship, and live technical interviews.

---

## 🔬 Featured Independent Projects (2026)

| Project | Timeline (2026) | Domain & Methods | Key Verified Outcomes | Repository / Folder |
|---|---:|---|---|---|
| **🐟 IchthyoCode** | **Jan – Mar 2026** | COI DNA Barcoding (29 Indonesian commercial fish species, 71.6% Indonesia), MAFFT, IQ-TREE 2 (`TVM+F+I+G4`, Clean Medoid), K2P, Vertebrate Mitochondrial ORF Verification (Table 2), Median-Robust Asymmetric GenBank Audit, Repeated 5×3-Fold CV 6-mer ML (L2-SVM vs RF vs 1-NN) + Open-Set Rejection, Snakemake, `pytest` (12/12) | Isolates 3 mislabelled GenBank specimens (`229 → 226` clean): K2P inter/intra ratio jumps `23.1× → 43.3×`, positive Barcode Gap & monophyly `25/29 → 27/29`, `0` internal stop codons (212 codons, 97.2% 3rd-codon polymorphism); L2-Norm Linear SVM Repeated CV `99.11% ± 0.65%` → `100.00% ± 0.00%` (*Thunnus* complex resolved) + calibrated Open-Set unknown rejection | [Open IchthyoCode ↗](https://github.com/ElgaBintangCaputra/Computational-Biology-and-Bioinformatics/tree/main/project2-nusantara-barcode) |
| **🦠 ColiAudit** | **Nov – Dec 2026** | Clinical & Environmental *E. coli* (`taxid=562`) AMR Genomics Audit (NCBI Pathogen Detection `PDG000000004.6556`, AMRFinderPlus v4.2.7, `PDS_acc` SNP Clusters), 6 priority antibiotics, Fisher's Exact + BH-FDR, Co-Carriage Bystander Audit, Leakage-Free `Pipeline` Benchmark (Random vs SNP-Cluster vs BioProject vs Country vs Clinical↔Environmental Transfer), FDA VME/ME metrics, `pytest` (14/14) | Audits `10,992 → 8,627` valid binary-AST *E. coli* isolates (`21.5%` ND/I-only removed; `90.5%` from 3 countries); exposes `71%–94%` off-target MDR plasmid bystander signals and `+67.5 pp` Ciprofloxacin penetrance shift (`4.8%` vs `72.3%` R for single `gyrA`); proves BioProject (`-0.142 MCC`) & Country (`-0.172 MCC`) shift dominate over SNP-cluster leakage (`-0.0004` to `-0.011`) and triggers `64.5%` Clin→Env Ciprofloxacin VME; mechanistic feature filtering lifts Gentamicin Env→Clin `+0.217 MCC` (`11×` fewer false positives) | [Open ColiAudit ↗](https://github.com/ElgaBintangCaputra/Computational-Biology-and-Bioinformatics/tree/main/project4-ecoli-amr-audit) |

---

## 🏆 National Scientific Research Competition (OPSI 2026)

* **Lead Researcher — Indonesian Student Research Olympiad (OPSI 2026, Kemendikbudristek RI)** *(Feb – Aug 2026)*  
  *Title:* **"Biocomputational Modeling of Carbonate Stress: Respons Dinamika *Chlorella vulgaris* sebagai Indikator Dini Ketidakstabilan Ekosistem Akibat Deposisi $\text{CaCO}_3$ Industri Marmer Tulungagung"**  
  Two-stage coupled open-water carbonate equilibrium (`brentq`) and singularity-free Modified Haldane pH growth kinetics ($R^2 = 0.9951$, $\text{RMSE} = 0.0203\text{ g/L}$, $\text{pH}_{\text{opt}} = 9.29$), integrated with Euler-Maruyama stochastic Verhulst population dynamics and Early Warning Signals ($\text{CV}$, $\text{AR}(1)$).

---

## 🌐 Main Research Portfolio Repository

Explore the unified codebase, data dictionaries, and reproducible workflows at **[Computational Biology and Bioinformatics](https://github.com/ElgaBintangCaputra/Computational-Biology-and-Bioinformatics)**.

---

## 🛠️ Core Computational Stack

`Python` • `NumPy` • `Pandas` • `SciPy` • `scikit-learn` • `Biopython` • `Snakemake` • `MAFFT` • `IQ-TREE 2` • `pytest` • `Matplotlib` • `Plotly` • `Streamlit`
