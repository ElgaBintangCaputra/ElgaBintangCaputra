# Hi, I'm Elga Bintang Caputra 👋

### Computational Biology & Bioinformatics Portfolio

I started with a deep curiosity for **Biology**, then pursued **Software Engineering (*Rekayasa Perangkat Lunak / RPL*)** at **SMKN 1 Boyolangu** to learn how to build systems through code. Along the way, I realized I didn't have to choose one over the other—by combining software engineering, mathematical modeling, statistics, and machine learning with biological data, I found my passion in **Computational Biology and Bioinformatics**.

To explore how computation can solve real biological and biomedical problems in Indonesia, I focus on reproducible, end-to-end research projects in **molecular phylogenetics & DNA barcoding** and **antimicrobial resistance (AMR) evolutionary dynamics**—alongside national research in aquatic ecotoxicology (**OPSI 2026**).

---

## 🔬 Featured Research Projects (2026 Timeline)

| Project | Timeline (2026) | Domain & Methods | Key Verified Outcomes | Repository / Folder |
|---|---:|---|---|---|
| **🐟 IchthyoCode** | **Jan – Mar 2026** | COI DNA Barcoding (29 Indonesian commercial fish species, 71.6% Indonesia), MAFFT, IQ-TREE 2 (`TVM+F+I+G4`, Clean Medoid), K2P, Vertebrate Mitochondrial ORF Verification (Table 2), Median-Robust Asymmetric GenBank Audit, Repeated 5×3-Fold CV 6-mer ML (L2-SVM vs RF vs 1-NN) + Open-Set Rejection, Snakemake, `pytest` (12/12) | Isolates 3 mislabelled GenBank specimens (`229 → 226` clean): K2P inter/intra ratio jumps `23.1× → 43.3×`, positive Barcode Gap & monophyly `25/29 → 27/29`, `0` internal stop codons (212 codons, 97.2% 3rd-codon polymorphism); L2-Norm Linear SVM Repeated CV `99.11% ± 0.65%` → `100.00% ± 0.00%` (*Thunnus* complex resolved) + calibrated Open-Set unknown rejection | [Open IchthyoCode ↗](https://github.com/ElgaBintangCaputra/Computational-Biology-and-Bioinformatics/tree/main/project2-nusantara-barcode) |
| **🧬 Collatera (`AMR-Evolution`)** | **May – Jun 2026** | Epistatic Fitness Landscape ($K=4$, `TEM-1` → `TEM-52` inside Mutant Selection Window), 6-Antibiotic Collateral Sensitivity MDP vs Naive Random/Periodic Cycling across $\sigma_{\text{strain}} \in [0, 2]$, $N=2,000$ LHS Monte Carlo & PRCC, Snakemake | Quantifies collateral sensitivity steering failure boundary under inter-strain heterogeneity; $N=2,000$ Latin Hypercube Sampling uncertainty projections (50/80/95% CI Fan Charts) & PRCC sensitivity drivers | [Open Collatera ↗](https://github.com/ElgaBintangCaputra/Computational-Biology-and-Bioinformatics/tree/main/project4-amr-evolution) |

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
