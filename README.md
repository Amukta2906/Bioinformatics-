# Finding the Gene Signal In Pediatric Septic Shock
 
**BIOL 3340 final project, UT Arlington**
 
Team: Poorvaja Venkateswaran, Sidhantaa Sarna, Amukta Chaganty, Clarissa Bejar
 
## Question
 
Can a small set of blood genes tell apart healthy children, children with SIRS, and children with infection (sepsis or septic shock)?
 
## Data
 
- Source: NCBI GEO dataset GSE66099
- Platform: GPL570 (Affymetrix HG-U133 Plus 2.0)
- Sample: whole blood from 276 children in the intensive care unit on day 1
- Groups: 47 healthy, 30 SIRS, 199 infection (18 sepsis and 181 septic shock)
- Values: 54,675 probes, already normalized and log2 scaled, no missing values
- Probes were mapped to 22,880 genes
- The data is public and de-identified
## Files
 
1. GSE66099_gene_panel.ipynb: Builds the gene table, SHAP gene panels, baselines, stability checks, and figures.
2. Baseline_and_Classweight.ipynb: logistic regression and XGBoost baselines with class weights. Use probes and seed 0.
3. sepsis_smote.ipynb: tests SMOTE oversampling. Uses probes and seed 0.
4. sepsis_enrichment-analysis.ipynb: pathway enrichment of the top 20 panel genes using Enrichr through gseapy.
5. ai_usage.md: log of how AI tools were used.
6. README.md: this file.
