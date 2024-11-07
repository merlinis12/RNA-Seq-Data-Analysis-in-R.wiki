
## What is RNA-Seq?

**RNA sequencing (RNA-Seq)** is a high-throughput sequencing technique that captures a snapshot of gene expression by reading and quantifying mRNA molecules present in a sample. By sequencing the RNA content of cells or tissues, we can determine which genes are active and at what levels. RNA-Seq provides a global view of transcriptional activity, allowing us to measure gene expression comprehensively across the genome.

![RNA-Seq Analysis](https://upload.wikimedia.org/wikipedia/commons/8/88/RNA-seq.jpg)
<span style="font-size: 0.3em;"> Image credit CC [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:RNA-seq.jpg) </span>


## Why Use RNA-Seq?

RNA-Seq is widely used in research for several reasons:

- **High sensitivity**: It can detect a broad range of expression levels, including low-abundance transcripts.
- **Discovery power**: RNA-Seq can reveal novel genes, splice variants, and gene fusions.
- **Comparative analysis**: It enables direct comparisons of gene expression under different conditions, such as treated vs. untreated, diseased vs. healthy, or mutant vs. wild-type samples.

Because of its versatility, RNA-Seq is valuable for studying diverse biological questions, from understanding disease mechanisms to identifying potential therapeutic targets.

## Single-Cell vs. Bulk (Multi-Cell) RNA-Seq

### Bulk RNA-Seq
Bulk RNA-Seq, sometimes referred to as multi-cell RNA-Seq, captures the **average gene expression** across a population of cells. In this method, RNA is extracted from a pooled sample of thousands to millions of cells. 

- **Advantages**: Bulk RNA-Seq is cost-effective, provides robust gene expression data for whole tissues or cell populations, and is suitable for many applications where individual cell heterogeneity is not the primary focus.
- **Limitations**: Because it averages the gene expression across many cells, bulk RNA-Seq masks variations in gene expression between individual cells, making it less effective for studying cellular diversity within complex tissues.

### Single-Cell RNA-Seq
Single-cell RNA-Seq (scRNA-Seq) measures gene expression at the **individual cell level**, allowing researchers to identify heterogeneity in gene expression among different cells within the same tissue or population. This approach is particularly valuable for uncovering rare cell types, tracking developmental trajectories, and exploring cell-specific responses to stimuli.

- **Advantages**: scRNA-Seq provides insights into cell-to-cell variability, enabling the discovery of subpopulations of cells and revealing cellular diversity.
- **Limitations**: scRNA-Seq is more technically challenging and costly than bulk RNA-Seq, and it requires more complex data processing and analysis to account for the higher levels of technical noise and sparsity in the data.

### When to Use Each Approach
- Use **bulk RNA-Seq** when you need a general view of gene expression across a tissue or condition and do not require single-cell resolution.
- Use **single-cell RNA-Seq** when understanding cellular diversity, identifying subpopulations, or exploring cell-specific transcriptional profiles are key research goals.

> [!NOTE]
>Know Your Data Type: Single-Cell vs. Bulk RNA-Seq
>- **Bulk RNA-Seq** captures the **average gene expression** across a population of cells, providing a single measurement per gene for the entire sample. This approach is cost-effective for studying whole tissues or cell populations but cannot resolve differences between individual cells. 
>- **Single-cell RNA-Seq** captures gene expression at the **individual cell level**, allowing us to detect cellular diversity and subpopulations within a sample.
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
