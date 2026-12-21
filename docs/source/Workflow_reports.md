# HTML reports of workflows

Many workflows of the geneXplain platform finish with an interactive HTML report. The report collects the main results of the run on one page: key numbers, the input data and parameters, plots and filterable tables. You can explore the results there before opening the individual tables, tracks and diagrams of the results folder.

Reports are created by the last step of the workflow, **Create HTML report**. No extra input is needed: the report is written into the results folder that you specified for the run. The table [Workflows that create an HTML report](#workflows-that-create-an-html-report) lists the workflows with a report and the report type each one uses.

## Opening, exporting and sharing a report

When the workflow has finished, the report opens automatically in the Work Space. It is also stored as an HTML document in the results folder (for example *DE report* or *Upstream analysis report*), so you can reopen it later from the Tree Area like any other result.

A report is a single, self-contained HTML file. All plotted values and tables are stored inside the file, and it does not load anything from the internet. After you export it to your local computer, it opens in any modern web browser without a connection to the platform. This makes the report convenient to archive with a project or to send to colleagues who do not have a platform account.

The report is a snapshot of the results at the time of the run. If you later edit or delete tables in the results folder, the report does not change. Run the workflow again to get an updated report.

## Elements common to all reports

All reports share the same layout and controls:

- **Header.** The title is the name of the results folder. Below it you find the name of the workflow, the results folder and the date the report was generated.
- **Navigation.** A row of buttons under the header jumps to the sections of the report.
- **Summary cards.** The most important numbers of the run, for example the number of differentially expressed genes or the number of significant master regulators.
- **Inputs and parameters.** The full platform paths of the input data and of the main result tables, with the number of rows, and the main parameters of the run (species, promoter window, profile, network and so on). Use these paths to find the underlying tables in the Tree Area.
- **Interactive thresholds.** Sliders for fold change, p-value, FDR, score and other values. When you move a slider, all plots, summary numbers and tables that depend on it are updated immediately. Where the source table has an adjusted p-value (FDR), a check box switches between raw and adjusted p-values.
- **Plots.** Hover over a point, bar or node to see its values. In some plots you can click an element to find it in the table below.
- **Tables.** Click a column header to sort by that column. Use the search box and the range sliders above a table to filter its rows, and **Reset filters** to clear them. **Download (TSV)** saves the rows that currently pass the filters as a tab-separated text file that you can open in a spreadsheet program. To keep reports fast, very long tables show only the first rows (the line above the table states how many rows are shown and how many there are in total). The complete data are always available in the corresponding table of the results folder.
- **Footer.** The name of the generator script and, where relevant, the database releases that were used (for example TRANSFAC® and TRANSPATH®).

The thresholds in the report only change what the report shows. They do not change the result tables in the results folder, which are filtered with the fixed criteria described for each workflow.

## Report types

There are four report types. Each workflow uses the type that fits its results, and sections that do not apply to a workflow are left out.

### Differential expression report

The differential expression report (*DE report*) is created by the workflows that compute differentially expressed genes from microarray data or RNA-seq counts (Affymetrix, EBarrays, limma, limma with metadata, the full RNA-seq workflows and the Cufflinks quantification workflows).

The header cards show the number of genes or features tested and how many of them are up- or down-regulated at the current thresholds. The **Inputs and parameters** section lists the experiment and control data and the table with fold changes and p-values that the report is based on.

![](new_images/workflow_reports/de_overview.png)

**Differential expression.** Two sliders set the thresholds for the absolute log2 fold change (default 1.0) and the p-value (default 0.05). Check **use adjusted p-value (FDR)** to filter by the adjusted p-value instead; the check box is inactive if the result table has no adjusted p-values. All plots and the gene table below follow these thresholds. If the workflow compared more than two conditions (for example the limma workflows with up to five groups), a **Comparison** drop-down menu selects the contrast that is displayed.

**Volcano plot.** Each dot is one gene or probe, with the log2 fold change on the x-axis and the −log10 p-value on the y-axis. Up-regulated genes are shown in orange, down-regulated genes in blue and the others in grey. Dashed lines mark the current thresholds, and the most significant regulated genes are labelled. Hover over a dot to see its values, and click it to find the gene in the table.

![](new_images/workflow_reports/de_thresholds_volcano.png)

**MA plot.** Shown only when the result table contains an average expression value. It plots the fold change against the average expression level; weakly expressed genes usually show the widest spread of fold changes.

**Distribution of p-values.** A histogram of the raw p-values, useful as a quality check. A good analysis shows a flat background with a peak near zero. A U-shaped histogram or a peak near one can point to problems with the statistical model or the normalization.

![](new_images/workflow_reports/de_pvalue_distribution.png)

**Genes.** The table of genes that pass the current thresholds, with gene symbol, Ensembl ID, description, log2 fold change and p-value. Use the drop-down menu to show significant genes in both directions, only up- or down-regulated genes, or all genes, and the search box to find a gene by symbol, ID or description.

![](new_images/workflow_reports/de_genes_table.png)

**Up-regulated genes (Ensembl)** and **Down-regulated genes (Ensembl)**. These tables show the gene lists that the workflow itself produced, filtered with the fixed criteria of the workflow and converted to Ensembl genes. They are not affected by the sliders. For this reason, the number of genes in these tables can differ from the counts in the header cards, which follow the sliders.

### Enrichment report

The enrichment report is created by the workflows for gene set enrichment analysis, by the workflows for mapping to ontologies, and by the ChIP-seq workflows that identify and classify target genes. It works with two kinds of results:

- **Mapping (over-representation analysis, ORA).** For each term or pathway, the hypergeometric test checks whether the input genes are over-represented. Fold enrichment is the number of hits divided by the expected number of hits.
- **Gene set enrichment analysis (GSEA).** For each term, the normalized enrichment score (NES) shows whether its genes are concentrated at the top or the bottom of the ranked input list.

The header cards show the number of classifications (for example GO biological process, GO cellular component, GO molecular function, Reactome, HumanCyc, TRANSPATH® pathways or HumanPSD™ disease), the number of significant terms in the selected classification and its most significant term.

![](new_images/workflow_reports/enrichment_overview.png)

**Summary by classification.** One row per classification, with the kind of analysis (mapping or GSEA), the number of terms tested, the number of significant terms at the current thresholds and the most significant term. Click a row to show that classification in the **Terms** section.

![](new_images/workflow_reports/enrichment_summary.png)

**Terms.** Choose the classification in the drop-down menu and set the thresholds for the (adjusted) p-value and the minimum number of hits. The **Top terms** chart shows up to 25 of the most significant terms. For mapping results, the bar length is the −log10 (adjusted) p-value and the dot size is the number of hits; the label gives hits, group size and fold enrichment. For GSEA results, the bar length is the NES and the dot size is the number of genes in the leading edge. The **All terms** table lists every term with its ID, level in the ontology, hits, group size, expected hits, fold enrichment, p-value, adjusted p-value and the input genes that fall into the term.

![](new_images/workflow_reports/enrichment_terms.png)

The ChIP-seq workflows that identify and classify target genes add two sections:

- **Target genes of the peaks.** The annotated genes whose promoter or gene body overlaps the ChIP-seq peaks.
- **Network clusters of the target genes.** Clusters of target genes that are connected by shortest paths in the signalling network.

### Upstream analysis report

The upstream analysis report is created by the upstream analysis workflows (TRANSFAC® and TRANSPATH®), by the master regulator workflows (TRANSPATH®) and by the TRANSFAC® workflows that identify enriched motifs. Which sections it contains depends on the workflow:

- The upstream analysis workflows produce the complete report (*Upstream analysis report*), from enriched motifs to master regulators and their networks.
- The workflows that identify enriched motifs in promoters, tracks, ChIP-seq peaks or miRNA promoters stop after the transcription factors (*Motif enrichment report*). *Find enriched TF binding sites in variation sites* creates the same kind of report under the name *Variant analysis report*.
- The master regulator workflows start from a list of genes or molecules and show only the master regulator sections (*Master regulators report*).

The header shows the analysis as a chain of cards: the Yes gene set (compared with the No set), the transcription factors behind the enriched binding motifs, and the significant master regulators. **Inputs and parameters** lists the Yes and No sets, species, promoter window, TRANSFAC® profile, signalling network and maximum search radius.

![](new_images/workflow_reports/upstream_overview.png)

**Enriched PWMs (binding motifs).** The position weight matrices (PWMs) that are enriched in the Yes promoters compared with the No promoters, with the site densities in both sets, the Yes-No ratio, p-value and FDR.

**Transcription factors.** The transcription factor genes that bind the enriched PWMs, with the statistics of their best matrix (matrices, Yes-No ratio, p-value). A small **MR** label marks transcription factors that are also significant master regulators (FDR ≤ 0.05).

![](new_images/workflow_reports/upstream_transcription_factors.png)

**Master regulators.** Master regulators are searched in the TRANSPATH® or GeneWays signalling network upstream of the transcription factors. The section contains:

- A bar chart of the top 20 master regulators, ranked by the **Ranks sum** column (FDR ≤ 0.05). The bar length is the score; darker bars have a higher Z-score.
- A matrix that shows which target transcription factors each of these master regulators reaches. Targets reached by all top regulators are listed below the matrix rather than shown as columns, so the matrix highlights the targets that distinguish the regulators.
- The full table of master regulators with score, FDR, Z-score, ranks sum, the number and names of the targets reached, the total number of reachable molecules and the maximal search radius. Sliders filter the table by FDR (default 0.05), Z-score, score and number of targets reached.

![](new_images/workflow_reports/upstream_master_regulators.png)

For the meaning of score, Z-score, FDR and ranks sum, see the description of the workflow [Upstream analysis (TRANSFAC(R) and TRANSPATH(R))](Workflows.html#upstream-analysis-transfac-r-and-transpath-r).

**Master regulators with expression in the input.** Only in *Upstream analysis with feedback loop*. It lists the master regulators whose own genes are part of the input gene set, together with their expression values: the feedback loop between the regulators and the regulated genes.

**Regulatory networks of the top master regulators.** The signalling paths from each top master regulator (top row) through intermediate molecules down to the transcription factors (bottom row), taken from the network diagrams of the workflow. Select a network in the drop-down menu and adjust the zoom. Hover over a molecule to highlight its paths, and click it to keep the highlight.

![](new_images/workflow_reports/upstream_networks.png)

### Composite module (CMA) report

The CMA report is created by the TRANSFAC® workflows that identify composite modules in promoters or ChIP-seq peaks with the Composite Module Analyst (CMA). A composite module is a combination of PWMs whose sites, scored together, best separate the Yes promoters from the No promoters.

The header cards show the main statistics of the best model: CMA score, Wilcoxon p-value, area under the ROC curve (AUC), false positive and false negative rates, separation point, number of matrices and the population size of the genetic algorithm.

**Composite model.** One panel per module, with its matrices, the factors, the PWM score cut-off, the maximal number of best sites per matrix counted by the model, the number of sites in the Yes set and the matrix logo. Click a matrix to highlight its sites in the site map. The original model view of the platform is available in a collapsible panel.

![](new_images/workflow_reports/cma_model.png)

**Score distribution** and **ROC curve.** The distribution of the CMA scores of the Yes and No promoters, with the separation point chosen by CMA. The ROC curve shows, for every score threshold, the share of Yes promoters above the threshold (true positive rate) against the share of No promoters above it (false positive rate). The dashed diagonal is a random classifier (AUC = 0.5). Next to the curve, the AUC computed from the scores is compared with the AUC reported by CMA, together with the true and false positive rates at the separation point.

![](new_images/workflow_reports/cma_score_roc.png)

**Site map in the yes-set promoters.** The positions of the module sites in each Yes promoter, relative to the transcription start site (TSS, +1; upstream positions are negative). Each gene has one lane per module. Sites on the gene's strand are drawn above the centre line of the lane, sites on the opposite strand below it, and the opacity of a box follows the weight of the site in the model. You can search for a gene, sort the promoters by CMA score, gene name or number of sites, show a single module and hide sites below a minimum weight. The map is split into pages; use **Previous** and **Next** to move between them, and **Download sites (TSV)** to save the sites.

![](new_images/workflow_reports/cma_site_map.png)

**Transcription factors of the composite module.** The transcription factor genes that belong to the matrices of the model.

**Enriched PWMs in the site search.** The PWMs from the preceding site search with their site densities in the Yes and No sets, Yes-No ratio and p-value, with filters for each of these values.

## Workflows that create an HTML report

The following workflows create an HTML report. Workflow names link to the workflow in the platform.

```eval_rst
.. raw:: html

   <style>
   .wy-table-responsive table.report-workflows td,
   .wy-table-responsive table.report-workflows th { white-space: normal; }
   </style>
```

```eval_rst
.. list-table::
   :header-rows: 1
   :class: report-workflows
   :widths: 12 50 20 18

   * - Folder
     - Workflow
     - Report type
     - Report name in the results folder
   * - Common
     - `ChIP-Seq - Identify and classify target genes <https://platform.genexplain.com/bioumlweb/#de=analyses/Workflows/Common/ChIP-Seq%20-%20Identify%20and%20classify%20target%20genes>`__
     - `Enrichment <#enrichment-report>`__
     - *ChIP-seq target genes report*
   * - Common
     - `Compute differentially expressed genes (Affymetrix probes) <https://platform.genexplain.com/bioumlweb/#de=analyses/Workflows/Common/Compute%20differentially%20expressed%20genes%20(Affymetrix%20probes)>`__
     - `Differential expression <#differential-expression-report>`__
     - *DE report*
   * - Common
     - `Compute differentially expressed genes using EBarrays <https://platform.genexplain.com/bioumlweb/#de=analyses/Workflows/Common/Compute%20differentially%20expressed%20genes%20using%20EBarrays>`__
     - `Differential expression <#differential-expression-report>`__
     - *DE report*
   * - Common
     - `Compute differentially expressed genes using Limma <https://platform.genexplain.com/bioumlweb/#de=analyses/Workflows/Common/Compute%20differentially%20expressed%20genes%20using%20Limma>`__
     - `Differential expression <#differential-expression-report>`__
     - *DE report*
   * - Common
     - `Compute differentially expressed genes using Limma and Metadata <https://platform.genexplain.com/bioumlweb/#de=analyses/Workflows/Common/Compute%20differentially%20expressed%20genes%20using%20Limma%20and%20Metadata>`__
     - `Differential expression <#differential-expression-report>`__
     - *DE report*
   * - Common
     - `Full RNAseq analysis with HISAT2, featureCounts and limma (paired-end) <https://platform.genexplain.com/bioumlweb/#de=analyses/Workflows/Common/Full%20RNAseq%20analysis%20with%20HISAT2%2C%20featureCounts%20and%20limma%20(paired-end)>`__
     - `Differential expression <#differential-expression-report>`__
     - *DE report*
   * - Common
     - `Full RNAseq analysis with HISAT2, featureCounts and limma (single-end) <https://platform.genexplain.com/bioumlweb/#de=analyses/Workflows/Common/Full%20RNAseq%20analysis%20with%20HISAT2%2C%20featureCounts%20and%20limma%20(single-end)>`__
     - `Differential expression <#differential-expression-report>`__
     - *DE report*
   * - Common
     - `Full RNAseq analysis with HISAT2, htseq-counts and limma (paired-end) <https://platform.genexplain.com/bioumlweb/#de=analyses/Workflows/Common/Full%20RNAseq%20analysis%20with%20HISAT2%2C%20htseq-counts%20and%20limma%20(paired-end)>`__
     - `Differential expression <#differential-expression-report>`__
     - *DE report*
   * - Common
     - `Full RNAseq analysis with HISAT2, htseq-counts and limma (single-end) <https://platform.genexplain.com/bioumlweb/#de=analyses/Workflows/Common/Full%20RNAseq%20analysis%20with%20HISAT2%2C%20htseq-counts%20and%20limma%20(single-end)>`__
     - `Differential expression <#differential-expression-report>`__
     - *DE report*
   * - Common
     - `Full RNAseq analysis with subread, featureCounts and limma (paired-end) <https://platform.genexplain.com/bioumlweb/#de=analyses/Workflows/Common/Full%20RNAseq%20analysis%20with%20subread%2C%20featureCounts%20and%20limma%20(paired-end)>`__
     - `Differential expression <#differential-expression-report>`__
     - *DE report*
   * - Common
     - `Full RNAseq analysis with subread, featureCounts and limma (single-end) <https://platform.genexplain.com/bioumlweb/#de=analyses/Workflows/Common/Full%20RNAseq%20analysis%20with%20subread%2C%20featureCounts%20and%20limma%20(single-end)>`__
     - `Differential expression <#differential-expression-report>`__
     - *DE report*
   * - Common
     - `Gene set enrichment analysis (Affymetrix probes) <https://platform.genexplain.com/bioumlweb/#de=analyses/Workflows/Common/Gene%20set%20enrichment%20analysis%20(Affymetrix%20probes)>`__
     - `Enrichment <#enrichment-report>`__
     - *Enrichment report*
   * - Common
     - `Gene set enrichment analysis (Agilent probes) <https://platform.genexplain.com/bioumlweb/#de=analyses/Workflows/Common/Gene%20set%20enrichment%20analysis%20(Agilent%20probes)>`__
     - `Enrichment <#enrichment-report>`__
     - *Enrichment report*
   * - Common
     - `Gene set enrichment analysis (Gene table) <https://platform.genexplain.com/bioumlweb/#de=analyses/Workflows/Common/Gene%20set%20enrichment%20analysis%20(Gene%20table)>`__
     - `Enrichment <#enrichment-report>`__
     - *Enrichment report*
   * - Common
     - `Gene set enrichment analysis (Illumina probes) <https://platform.genexplain.com/bioumlweb/#de=analyses/Workflows/Common/Gene%20set%20enrichment%20analysis%20(Illumina%20probes)>`__
     - `Enrichment <#enrichment-report>`__
     - *Enrichment report*
   * - Common
     - `Gene set enrichment analysis - select a classification (Gene table) <https://platform.genexplain.com/bioumlweb/#de=analyses/Workflows/Common/Gene%20set%20enrichment%20analysis%20-%20select%20a%20classification%20(Gene%20table)>`__
     - `Enrichment <#enrichment-report>`__
     - *<results table> report*
   * - Common
     - `Mapping to ontologies (Gene table) <https://platform.genexplain.com/bioumlweb/#de=analyses/Workflows/Common/Mapping%20to%20ontologies%20(Gene%20table)>`__
     - `Enrichment <#enrichment-report>`__
     - *Enrichment report*
   * - Common
     - `Quantification of RNA-seq with Cufflinks (no de-novo assembly) for FASTQ files <https://platform.genexplain.com/bioumlweb/#de=analyses/Workflows/Common/Quantification%20of%20RNA-seq%20with%20Cufflinks%20(no%20de-novo%20assembly)%20for%20FASTQ%20files>`__
     - `Differential expression <#differential-expression-report>`__
     - *DE report*
   * - Common
     - `Quantification of RNA-seq with Cufflinks (with de-novo assembly) for FASTQ files <https://platform.genexplain.com/bioumlweb/#de=analyses/Workflows/Common/Quantification%20of%20RNA-seq%20with%20Cufflinks%20(with%20de-novo%20assembly)%20for%20FASTQ%20files>`__
     - `Differential expression <#differential-expression-report>`__
     - *DE report*
   * - HumanPSD
     - `ChIP-Seq - Identify and classify target genes (HumanPSD(TM)) <https://platform.genexplain.com/bioumlweb/#de=analyses/Workflows/HumanPSD/ChIP-Seq%20-%20Identify%20and%20classify%20target%20genes%20(HumanPSD(TM))>`__
     - `Enrichment <#enrichment-report>`__
     - *ChIP-seq target genes report*
   * - HumanPSD
     - `Gene set enrichment analysis HumanPSD (Affymetrix probes) <https://platform.genexplain.com/bioumlweb/#de=analyses/Workflows/HumanPSD/Gene%20set%20enrichment%20analysis%20HumanPSD%20(Affymetrix%20probes)>`__
     - `Enrichment <#enrichment-report>`__
     - *Enrichment report*
   * - HumanPSD
     - `Gene set enrichment analysis HumanPSD (Agilent probes) <https://platform.genexplain.com/bioumlweb/#de=analyses/Workflows/HumanPSD/Gene%20set%20enrichment%20analysis%20HumanPSD%20(Agilent%20probes)>`__
     - `Enrichment <#enrichment-report>`__
     - *Enrichment report*
   * - HumanPSD
     - `Gene set enrichment analysis HumanPSD (Gene table) <https://platform.genexplain.com/bioumlweb/#de=analyses/Workflows/HumanPSD/Gene%20set%20enrichment%20analysis%20HumanPSD%20(Gene%20table)>`__
     - `Enrichment <#enrichment-report>`__
     - *Enrichment report*
   * - HumanPSD
     - `Gene set enrichment analysis HumanPSD (Illumina probes) <https://platform.genexplain.com/bioumlweb/#de=analyses/Workflows/HumanPSD/Gene%20set%20enrichment%20analysis%20HumanPSD%20(Illumina%20probes)>`__
     - `Enrichment <#enrichment-report>`__
     - *Enrichment report*
   * - HumanPSD
     - `Mapping to ontologies (HumanPSD(TM)) <https://platform.genexplain.com/bioumlweb/#de=analyses/Workflows/HumanPSD/Mapping%20to%20ontologies%20(HumanPSD(TM))>`__
     - `Enrichment <#enrichment-report>`__
     - *Enrichment report*
   * - TRANSFAC
     - `ChIP-Seq - Identify TF binding sites on peaks (TRANSFAC(R)) <https://platform.genexplain.com/bioumlweb/#de=analyses/Workflows/TRANSFAC/ChIP-Seq%20-%20Identify%20TF%20binding%20sites%20on%20peaks%20(TRANSFAC(R))>`__
     - `Upstream analysis <#upstream-analysis-report>`__
     - *Motif enrichment report*
   * - TRANSFAC
     - `ChIP-Seq - Identify composite modules on peaks (TRANSFAC(R)) <https://platform.genexplain.com/bioumlweb/#de=analyses/Workflows/TRANSFAC/ChIP-Seq%20-%20Identify%20composite%20modules%20on%20peaks%20(TRANSFAC(R))>`__
     - `Composite module (CMA) <#composite-module-cma-report>`__
     - *CMA report*
   * - TRANSFAC
     - `Find enriched TF binding sites in variation sites (TRANSFAC(R)) <https://platform.genexplain.com/bioumlweb/#de=analyses/Workflows/TRANSFAC/Find%20enriched%20TF%20binding%20sites%20in%20variation%20sites%20(TRANSFAC(R))>`__
     - `Upstream analysis <#upstream-analysis-report>`__
     - *Variant analysis report*
   * - TRANSFAC
     - `Identify composite modules in promoters (TRANSFAC(R)) <https://platform.genexplain.com/bioumlweb/#de=analyses/Workflows/TRANSFAC/Identify%20composite%20modules%20in%20promoters%20(TRANSFAC(R))>`__
     - `Composite module (CMA) <#composite-module-cma-report>`__
     - *CMA report*
   * - TRANSFAC
     - `Identify enriched composite modules in promoters (TRANSFAC(R)) <https://platform.genexplain.com/bioumlweb/#de=analyses/Workflows/TRANSFAC/Identify%20enriched%20composite%20modules%20in%20promoters%20(TRANSFAC(R))>`__
     - `Composite module (CMA) <#composite-module-cma-report>`__
     - *CMA report*
   * - TRANSFAC
     - `Identify enriched motifs in cell line specific miRNA promoters (TRANSFAC(R)) <https://platform.genexplain.com/bioumlweb/#de=analyses/Workflows/TRANSFAC/Identify%20enriched%20motifs%20in%20cell%20line%20specific%20miRNA%20promoters%20(TRANSFAC(R))>`__
     - `Upstream analysis <#upstream-analysis-report>`__
     - *Motif enrichment report*
   * - TRANSFAC
     - `Identify enriched motifs in cell specific promoters (TRANSFAC(R)) <https://platform.genexplain.com/bioumlweb/#de=analyses/Workflows/TRANSFAC/Identify%20enriched%20motifs%20in%20cell%20specific%20promoters%20(TRANSFAC(R))>`__
     - `Upstream analysis <#upstream-analysis-report>`__
     - *Motif enrichment report*
   * - TRANSFAC
     - `Identify enriched motifs in promoters (TRANSFAC(R)) <https://platform.genexplain.com/bioumlweb/#de=analyses/Workflows/TRANSFAC/Identify%20enriched%20motifs%20in%20promoters%20(TRANSFAC(R))>`__
     - `Upstream analysis <#upstream-analysis-report>`__
     - *Motif enrichment report*
   * - TRANSFAC
     - `Identify enriched motifs in tissue specific miRNA promoters (TRANSFAC(R)) <https://platform.genexplain.com/bioumlweb/#de=analyses/Workflows/TRANSFAC/Identify%20enriched%20motifs%20in%20tissue%20specific%20miRNA%20promoters%20(TRANSFAC(R))>`__
     - `Upstream analysis <#upstream-analysis-report>`__
     - *Motif enrichment report*
   * - TRANSFAC
     - `Identify enriched motifs in tissue specific promoters (TRANSFAC(R)) <https://platform.genexplain.com/bioumlweb/#de=analyses/Workflows/TRANSFAC/Identify%20enriched%20motifs%20in%20tissue%20specific%20promoters%20(TRANSFAC(R))>`__
     - `Upstream analysis <#upstream-analysis-report>`__
     - *Motif enrichment report*
   * - TRANSFAC
     - `Identify enriched motifs in tracks (TRANSFAC(R)) <https://platform.genexplain.com/bioumlweb/#de=analyses/Workflows/TRANSFAC/Identify%20enriched%20motifs%20in%20tracks%20(TRANSFAC(R))>`__
     - `Upstream analysis <#upstream-analysis-report>`__
     - *Motif enrichment report*
   * - TRANSFAC
     - `Identify enriched motifs in tracks with MATCH (TRANSFAC(R)) <https://platform.genexplain.com/bioumlweb/#de=analyses/Workflows/TRANSFAC/Identify%20enriched%20motifs%20in%20tracks%20with%20MATCH%20(TRANSFAC(R))>`__
     - `Upstream analysis <#upstream-analysis-report>`__
     - *Motif enrichment report*
   * - TRANSFAC and TRANSPATH
     - `Enriched upstream analysis (TRANSFAC(R) and TRANSPATH(R)) <https://platform.genexplain.com/bioumlweb/#de=analyses/Workflows/TRANSFAC%20and%20TRANSPATH/Enriched%20upstream%20analysis%20(TRANSFAC(R)%20and%20TRANSPATH(R))>`__
     - `Upstream analysis <#upstream-analysis-report>`__
     - *Upstream analysis report*
   * - TRANSFAC and TRANSPATH
     - `Upstream analysis (TRANSFAC(R) and TRANSPATH(R)) <https://platform.genexplain.com/bioumlweb/#de=analyses/Workflows/TRANSFAC%20and%20TRANSPATH/Upstream%20analysis%20(TRANSFAC(R)%20and%20TRANSPATH(R))>`__
     - `Upstream analysis <#upstream-analysis-report>`__
     - *Upstream analysis report*
   * - TRANSFAC and TRANSPATH
     - `Upstream analysis with feedback loop (TRANSFAC(R) and TRANSPATH(R)) <https://platform.genexplain.com/bioumlweb/#de=analyses/Workflows/TRANSFAC%20and%20TRANSPATH/Upstream%20analysis%20with%20feedback%20loop%20(TRANSFAC(R)%20and%20TRANSPATH(R))>`__
     - `Upstream analysis <#upstream-analysis-report>`__
     - *Upstream analysis report*
   * - TRANSPATH
     - `ChIP-Seq - Identify and classify target genes (TRANSPATH(R)) <https://platform.genexplain.com/bioumlweb/#de=analyses/Workflows/TRANSPATH/ChIP-Seq%20-%20Identify%20and%20classify%20target%20genes%20(TRANSPATH(R))>`__
     - `Enrichment <#enrichment-report>`__
     - *ChIP-seq target genes report*
   * - TRANSPATH
     - `Find master regulators in mutated network (TRANSPATH(R)) <https://platform.genexplain.com/bioumlweb/#de=analyses/Workflows/TRANSPATH/Find%20master%20regulators%20in%20mutated%20network%20(TRANSPATH(R))>`__
     - `Upstream analysis <#upstream-analysis-report>`__
     - *Master regulators report*
   * - TRANSPATH
     - `Find master regulators in networks (TRANSPATH(R)) <https://platform.genexplain.com/bioumlweb/#de=analyses/Workflows/TRANSPATH/Find%20master%20regulators%20in%20networks%20(TRANSPATH(R))>`__
     - `Upstream analysis <#upstream-analysis-report>`__
     - *Master regulators report*
   * - TRANSPATH
     - `Mapping to ontologies (TRANSPATH(R)) <https://platform.genexplain.com/bioumlweb/#de=analyses/Workflows/TRANSPATH/Mapping%20to%20ontologies%20(TRANSPATH(R))>`__
     - `Enrichment <#enrichment-report>`__
     - *Enrichment report*
```

In the workflow *Gene set enrichment analysis - select a classification (Gene table)*, the report is saved next to the result table and named after it.

A few workflows still create the earlier summary report named *Report*, for example the workflows that compute differentially expressed genes for Agilent, Agilent Tox or Illumina probes or with the hypergeometric test, and some of the TRANSPATH® master regulator workflows. That report is described together with each workflow.

## Example reports

These example reports were created with sample data from the platform. They open in your browser and can be explored like a report from your own run.

```eval_rst
- `Differential expression report <_static/reports/de_report_example.html>`__ (Compute differentially expressed genes (Affymetrix probes))
- `Enrichment report <_static/reports/chipseq_target_genes_report_example.html>`__ (ChIP-Seq - Identify and classify target genes)
- `Upstream analysis report <_static/reports/upstream_analysis_report_example.html>`__ (Upstream analysis (TRANSFAC(R) and TRANSPATH(R)))
```
