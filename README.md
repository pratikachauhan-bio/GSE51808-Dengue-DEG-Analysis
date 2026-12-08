# Transcriptomic Profiling & Pathway Enrichment of Acute Dengue Infection (GSE51808)

## Overview
This project analyzes whole-blood host gene expression changes during acute Dengue virus (DENV) infection using publicly available microarray data from the NCBI Gene Expression Omnibus (GEO). Differential gene expression (DGE) analysis, custom volcano plot visualization in Python, and functional pathway enrichment were performed to identify key molecular signatures and biological pathways driving acute infection.

---

## Dataset & Experimental Design
* **GEO Accession:** [GSE51808](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE51808) (*Systems biological analysis of immunity to dengue*)
* **Sample Selection ($n = 37$):**
  * **Acute Dengue Group ($n = 28$):** Whole-blood samples from Dengue Fever (DF) and Dengue Hemorrhagic Fever (DHF) patients (`GSM1253028`–`GSM1253055`)
  * **Healthy Control Group ($n = 9$):** Whole-blood samples from healthy individuals (`GSM1253075`–`GSM1253083`)
  * *(Note: 19 convalescent-phase samples were excluded to isolate the acute transcriptional response.)*

---

## Methodology
1. **Differential Expression Analysis (GEO2R / `limma`):**
   * Contrasted acute Dengue samples against healthy controls using linear models for microarray data (`limma`) with Benjamini–Hochberg False Discovery Rate (FDR) correction.
   * Applied statistical and biological significance cutoffs of $|\log_2\text{FC}| > 1.0$ and $\text{adj.P.Val} < 0.05$.
2. **Data Processing & Visualization (Python):**
   * Filtered probe-level GEO2R results in Google Colab using `pandas` and `numpy`, removing unannotated entries and resolving multi-mapped gene symbols.
   * Generated a 300 DPI volcano plot using `matplotlib` and `seaborn`, highlighting top statistically significant genes (`IFI27`, `MTHFD2`, `FAM72A`, `TOMM40L`, `GRAMD1C`).
3. **Functional Pathway & Ontology Enrichment (Enrichr):**
   * Evaluated top differentially expressed gene sets against **Reactome Pathways 2024** and **GO Biological Process** databases to identify enriched cellular mechanisms.

---

## Key Results
* **Differentially Expressed Genes:** Identified **3,037 significant DEGs** passing threshold filters (**1,247** and **1,790** across the two directional contrasts out of 44,238 valid annotated entries).
* **Top Enriched Pathways (Reactome 2024):**
  * **Intrinsic Apoptotic Signaling:** *Apoptotic Factor-Mediated Response*, *Intrinsic Pathway for Apoptosis*, *Activation of Caspases Through Apoptosome-Mediated Cleavage*, and *SMAC (DIABLO)-mediated Dissociation of IAP Caspase Complexes* — reflecting virus-induced mitochondrial stress and programmed leukocyte death during acute infection.
  * **Cell-Cycle Progression:** *Mitotic Anaphase* and *Mitotic Metaphase and Anaphase* — indicating rapid clonal expansion and proliferation of activated immune cells in response to DENV.

### Visualizations
![Volcano Plot](GSE51808_volcano_plot.png)
![Reactome Pathways 2024 Enrichment](Reactome_Pathways_2024_bar_graph.png)

---

## Repository Contents
* `GSE51808_volcano_plot.png` — High-resolution volcano plot (300 DPI) of differentially expressed genes
* `Reactome_Pathways_2024_bar_graph.png` — Enrichr Reactome pathway enrichment bar chart
* `Reactome_Pathways_2024_table.txt` — Statistical enrichment table with p-values and overlapping genes
* `GSE51808_top50_up.csv` & `GSE51808_top50_down.csv` — Filtered top 50 significant DEGs per contrast direction
* `analysis.ipynb` — Google Colab notebook containing the Python filtering, plotting, and export code

---

## Tools & Libraries
* **Bioinformatics Resources:** NCBI GEO, GEO2R (`limma`), Enrichr
* **Programming & Visualization:** Python 3, Google Colab, `pandas`, `numpy`, `matplotlib`, `seaborn`
