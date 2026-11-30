# Hi, I'm Elga Bintang Caputra 👋

### Computational Biology & Bioinformatics Portfolio

I started with a deep curiosity for **Biology**, then pursued **Software Engineering (*Rekayasa Perangkat Lunak / RPL*)** at **SMKN 1 Boyolangu** to learn how to build systems through code. Along the way, I realized I didn't have to choose one over the other—by combining software engineering, mathematical modeling, statistics, and machine learning with biological data, I found my passion in **Computational Biology and Bioinformatics**.

To explore how computation can solve real biological, ecological, and biomedical problems in Indonesia, I have built end-to-end research projects spanning molecular phylogenetics, network pharmacology & cheminformatics, antimicrobial resistance (AMR) evolutionary dynamics, and stochastic conservation modeling—alongside national research in aquatic ecotoxicology (**OPSI 2026**).

---

## 🔬 Featured Research Projects (2026 Timeline)

| Project | Timeline (2026) | Domain & Methods | Key Verified Outcomes | Repository / Folder |
|---|---:|---|---|---|
| **🐟 IchthyoCode (`NusantaraBarcode`)** | **Jan – Mar 2026** | COI DNA Barcoding (29 Indonesian commercial fish species), MAFFT, IQ-TREE 2 (`GTR+F+I+G4`), K2P, Vertebrate Mitochondrial ORF Verification (Table 2), Asymmetric GenBank Audit, 6-mer ML Ablation, Snakemake | 23× inter/intraspecific K2P gap; 0 internal stop codons (212 codons); 97.2% 3rd-codon polymorphism; 6-mer RF accuracy `97.38%` → `98.68%` (post-audit) → `99.56%` (*Thunnus* complex resolved) | [Open IchthyoCode ↗](https://github.com/ElgaBintangCaputra/Computational-Biology-and-Bioinformatics/tree/main/project2-nusantara-barcode) |
| **🌿 JamuNet** | **Mar – May 2026** | Network Pharmacology (27 phytochemicals × T2D), RDKit, ChEMBL, Open Targets, STRING PPI, MedChem Lead Score, Scaffold-Split & GroupCV5 QSAR (`DPP4`), PAINS vs Brenk, 10-Conformer 3D `.sdf` | 47 overlapping T2D targets (`DPP4`, `PPARA`, `GSK3B`, `PTGS2`); `naringenin` & `kaempferol` top clean leads (`PAINS=0, Brenk=0`); DPP4 QSAR Scaffold-Split `AUC = 0.924` + Applicability Domain | [Open JamuNet ↗](https://github.com/ElgaBintangCaputra/Computational-Biology-and-Bioinformatics/tree/main/project3-jamunet) |
| **🧬 Collatera (`AMR-Evolution`)** | **May – Jun 2026** | Epistatic Fitness Landscape ($K=4$, `TEM-1` → `TEM-52` inside Mutant Selection Window), 6-Antibiotic Collateral Sensitivity MDP vs Naive Random/Periodic Cycling across $\sigma_{\text{strain}} \in [0, 2]$, $N=2,000$ LHS Monte Carlo & PRCC, Snakemake | Quantifies collateral sensitivity steering failure boundary under inter-strain heterogeneity; $N=2,000$ Latin Hypercube Sampling uncertainty projections (50/80/95% CI Fan Charts) & PRCC sensitivity drivers | [Open Collatera ↗](https://github.com/ElgaBintangCaputra/Computational-Biology-and-Bioinformatics/tree/main/project4-amr-evolution) |
| **🦏 SondaicaPVA (`NusantaraRhino`)** | **Sep – Nov 2026** | Integrated 3-Engine Javan Rhino PVA (IBM + 20-Loci IBD Genetics + Correlated Catastrophe Copula $\rho$), 5 Factorial Scenarios (A–D), Latin Hypercube Sampling & True PRCC, 95% Wilson CI, Vortex 10 Spec Bridge | Baseline quasi-extinction `54.0%` vs Managed UKNP `0.8%` vs Integrated Strategy D `0.0%` extinction (`Mean N100 = 107.1`, `95.5%` $H_e$ retained); adult survival top driver (`PRCC = -0.847, p < 0.0001`); IMRaD manuscript | [Open SondaicaPVA ↗](https://github.com/ElgaBintangCaputra/Computational-Biology-and-Bioinformatics/tree/main/NusantaraRhino) |

---

## 🏆 National Scientific Research Competition (OPSI 2026)

* **Lead Researcher — Indonesian Student Research Olympiad (OPSI 2026, Kemendikbudristek RI)** *(Jun – Aug 2026)*  
  *Title:* **"Biocomputational Modeling of Carbonate Stress: Respons Dinamika *Chlorella vulgaris* sebagai Indikator Dini Ketidakstabilan Ekosistem Akibat Deposisi $\text{CaCO}_3$ Industri Marmer Tulungagung"**  
  Two-stage coupled open-water carbonate equilibrium (`brentq`) and singularity-free Modified Haldane pH growth kinetics ($R^2 = 0.9951$, $\text{RMSE} = 0.0203\text{ g/L}$, $\text{pH}_{\text{opt}} = 9.29$), integrated with Euler-Maruyama stochastic Verhulst population dynamics and Early Warning Signals ($\text{CV}$, $\text{AR}(1)$).

---

## 🌐 Main Research Portfolio Repository

Explore the unified codebase, data dictionaries, and reproducible workflows at **[Computational Biology and Bioinformatics](https://github.com/ElgaBintangCaputra/Computational-Biology-and-Bioinformatics)**.

---

## 🛠️ Core Computational Stack

`Python` • `NumPy` • `Pandas` • `SciPy` • `scikit-learn` • `Biopython` • `RDKit` • `NetworkX` • `Pydantic` • `Snakemake` • `MAFFT` • `IQ-TREE 2` • `Vortex 10` • `Matplotlib` • `Plotly` • `Streamlit`
