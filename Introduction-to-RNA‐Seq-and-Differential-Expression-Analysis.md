
## What is RNA-Seq?

**RNA sequencing (RNA-Seq)** is a high-throughput sequencing technique that captures a snapshot of gene expression by reading and quantifying mRNA molecules present in a sample. By sequencing the RNA content of cells or tissues, we can determine which genes are active and at what levels. RNA-Seq provides a global view of transcriptional activity, allowing us to measure gene expression comprehensively across the genome.

## Why Use RNA-Seq?

RNA-Seq is widely used in research for several reasons:

- **High sensitivity**: It can detect a broad range of expression levels, including low-abundance transcripts.
- **Discovery power**: RNA-Seq can reveal novel genes, splice variants, and gene fusions.
- **Comparative analysis**: It enables direct comparisons of gene expression under different conditions, such as treated vs. untreated, diseased vs. healthy, or mutant vs. wild-type samples.

Because of its versatility, RNA-Seq is valuable for studying diverse biological questions, from understanding disease mechanisms to identifying potential therapeutic targets.

## RNA-Seq Technology (in brief)

![RNA-Seq Analysis](https://upload.wikimedia.org/wikipedia/commons/8/88/RNA-seq.jpg)
<span style="font-size: 0.3em;"> Image source: [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:RNA-seq.jpg) </span>

RNA sequencing (RNA-seq) involves converting RNA molecules into complementary DNA (cDNA) and sequencing them, often using high-throughput platforms like Illumina. This process generates millions of short sequence fragments, or reads, that can be aligned to a reference genome and quantified to analyze gene expression.

**RNA-Seq Analysis Workflow**
- **1. Sample Preparation**: Extract RNA, fragment it, synthesize cDNA, and prepare a library for sequencing.
- **2. Sequencing**:High-throughput sequencing of cDNA libraries yields raw read data. Find out more about quality control [here](https://github.com/ua-datalab/Bioinformatics/wiki/CLI-Tools-for-DNA-and-RNA%E2%80%90seq).
- **3. Read Alignment**: Map reads to a reference genome for accurate quantification. Discover how to do sequence alignment [here](https://github.com/ua-datalab/Bioinformatics/wiki/CLI-Tools-for-DNA-and-RNA%E2%80%90seq#sequence-alignment-tools).
- **4. Quantification**: Count mapped reads to estimate gene expression levels.
- **5. Differential Expression Analysis**: Use statistical methods to detect significant expression differences between conditions.

> [!IMPORTANT]
>  RNA-Seq is used not only to identify genes with expression changes across conditions.
>- **Transcript Isoform Analysis**: Study different transcript variants.
>- **Novel Transcript Discovery**: Identify previously unannotated transcripts.
>- **RNA Modification Analysis**: Explore chemical modifications on RNA molecules.


> [!NOTE]
>**Know Your Data Type: Single-Cell vs. Bulk RNA-Seq**
>- **Bulk RNA-Seq** captures the **average gene expression** across a population of cells, providing a single measurement per gene for the entire sample. This approach is cost-effective for studying whole tissues or cell populations but cannot resolve differences between individual cells.
>
>  :x: Single-cell resolution  
>  :white_check_mark:General view of gene expression across tissue or condition
>
>- **Single-cell RNA-Seq**(scRNA-Seq) captures gene expression at the **individual cell level**, allowing us to detect cellular diversity and subpopulations within a sample, understanding cellular diversity, identifying subpopulations, or exploring cell-specific transcriptional profiles are key research goals.
>
>For this workshop, we will focus on **single-cell RNA-Seq** data analysis. For more information on bulk RNA-Seq analysis, consider reviewing [this reference on bulk RNA-Seq methodologies and applications](https://doi.org/10.1016/j.cell.2018.10.031).


## What is Differential Gene Expression (DGE) Analysis?

**Differential Gene Expression (DGE) Analysis** is a statistical approach used to identify genes whose expression levels vary significantly between conditions. This analysis helps us understand how different experimental conditions influence gene activity. For example, DGE can reveal genes that are upregulated or downregulated in a disease state compared to a control.

### Applications of DGE Analysis

DGE analysis provides insights into biological mechanisms and can inform various applications, including:

- Identifying genes associated with disease or treatment response.
- Studying the effects of genetic mutations on gene expression.
- Characterizing regulatory networks and pathways involved in a biological process.

## Creating a Read Counts Matrix

A **read counts matrix** is the essential starting point for DGE analysis. This matrix contains counts of sequencing reads mapped to each gene across multiple samples. Each row represents a gene, and each column corresponds to a sample. The values in the matrix indicate the number of reads aligning to each gene, providing a measure of expression.

### Why the Counts Matrix is Important

The read counts matrix serves as the foundation for DGE analysis, as it quantifies expression levels that statistical models can use to test for significant differences between conditions. Proper generation of the counts matrix is crucial for accurate results, as it ensures that the data reflects genuine biological variation rather than technical noise.

### Steps to Generate a Counts Matrix

1. **Read Alignment**: Raw sequencing reads are first aligned to a reference genome to identify where each read originated.
2. **Quantification**: After alignment, the reads are counted for each gene, creating a snapshot of expression levels across samples.
3. **Quality Control**: Before proceeding to analysis, it's essential to verify the accuracy of read counts through quality checks to avoid biases or artifacts.

RNA-Seq data and DGE analysis offer a powerful toolkit for exploring gene expression patterns across conditions. In the sections that follow, we will dive deeper into the processes and best practices for performing DGE analysis using popular tools like limma, DESeq2, and edgeR.
