# RNA-seq usage

[Wiki home](Home) · [Installation](Installation) · [Command reference](Command-Reference)

Ereuna compares gene expression between two conditions in paired-end bacterial RNA-seq. It trims reads with Trimmomatic, aligns surviving read pairs with Bowtie2, counts fragments with featureCounts, and fits a DESeq2-compatible model with the Rust library rsdeseq2.

- [Prepare the inputs](#prepare-the-inputs)
- [Run the workflow](#run-the-workflow)
- [Command reference](Command-Reference)
- [Output files](#output-files)
- [Read the differential expression results](#reading-differential-expression-results)
- [Resume a run and troubleshoot](#resuming-an-interrupted-run)

## Prepare the inputs

### Project layout

This example compares libraries from Agar and Glucose conditions. Run the example commands from the `experiment/` directory. Substitute your own genome, annotation, and paired FASTQ files.

```text
experiment/
├── reference/
│   ├── adapters.fa
│   ├── genome.fna
│   └── genome.gff
├── reads/
│   ├── A1.R1.fq.gz
│   ├── A1.R2.fq.gz
│   ├── A2.R1.fq.gz
│   ├── A2.R2.fq.gz
│   ├── G1.R1.fq.gz
│   ├── G1.R2.fq.gz
│   ├── G2.R1.fq.gz
│   └── G2.R2.fq.gz
└── samples.tsv
```

### Reference genome

Pass an uncompressed FASTA to `--genome`. Use the assembly for the strain being analyzed, with all contigs relevant to the experiment. Keep a record of the assembly identifier or version and use the GFF3 from the same assembly.

### GFF3 annotation (optional)

Use `--gff` for an existing GFF3. The first column must match the corresponding FASTA sequence identifier, which is the part of the FASTA header before the first whitespace character. For example, a contig beginning with `>chr1 chromosome` uses `chr1` in the GFF3.

Ereuna counts `CDS` records by default and uses the `locus_tag` attribute as the gene identifier. A default-compatible feature looks like this:

```text
chr1	.	CDS	101	400	.	+	0	ID=cds0001;locus_tag=gene0001
```

Here, the third field is the feature type and `locus_tag=gene0001` in the ninth field supplies the count-table ID. If your annotation uses a different convention, choose an applicable pair of options, such as `--feature gene --attribute ID` for a GFF3 that identifies each gene on a `gene` record. [featureCounts documentation](https://subread.sourceforge.net/featureCounts.html)

### Sample manifest

Copy [samples.example.tsv](https://github.com/iKaiao/Ereuna/blob/main/samples.example.tsv) and edit it for your experiment. Save it as a UTF-8, tab-separated file with exactly these columns and this header:

```tsv
sample	condition	r1	r2
A1	Agar	reads/A1.R1.fq.gz	reads/A1.R2.fq.gz
A2	Agar	reads/A2.R1.fq.gz	reads/A2.R2.fq.gz
G1	Glucose	reads/G1.R1.fq.gz	reads/G1.R2.fq.gz
G2	Glucose	reads/G2.R1.fq.gz	reads/G2.R2.fq.gz
```

| Column | Value |
| --- | --- |
| `sample` | One identifier per library. Use ASCII letters, digits, dots, underscores, or hyphens. Identifiers must be unique even when case is ignored. |
| `condition` | The exact group label. The command uses these values for `--condition-a` and `--condition-b`. `Agar` and `agar` are different labels. |
| `r1` | Path to the first mate of the paired FASTQ library. |
| `r2` | Path to the matching second mate. Both files must contain reads for the same library, in matching order. |

The two conditions in the contrast must each have at least two libraries. Use independent biological replicates for inference and add more than the minimum when possible. Each FASTQ path is relative to the directory where you invoke Ereuna, or it can be absolute. For paths containing spaces, use the literal path in the TSV cell and quote it when passing it as a shell argument. On WSL, use Linux paths such as `/mnt/c/data/reads/A1.R1.fq.gz`.

### Adapter FASTA

If you [installed Ereuna with Bioconda](Installation#install-with-bioconda) and your kit uses `TruSeq3-PE.fa`, activate the environment and omit `--adapter`. Ereuna finds this file in the Trimmomatic installation. In that case, you can leave out `reference/adapters.fa` from the example layout and remove the entire `--adapter` line from the commands below.

For other kits or installations outside Conda, obtain the matching paired-end adapter FASTA from your sequencing provider or Trimmomatic installation. The examples below use `--adapter reference/adapters.fa`.

Trimmomatic runs with Phred+33 input, `ILLUMINACLIP:adapter.fa:2:30:10`, `LEADING:3`, `TRAILING:3`, `SLIDINGWINDOW:4:15`, and `MINLEN:36`. Ereuna saves both paired and unpaired files. Only the surviving pairs enter Bowtie2 alignment.

## Run the workflow

After following the [installation guide](Installation), verify that Ereuna is on `PATH`.

```bash
ereuna --version
ereuna rnaseq --help
```

### With an existing GFF3 annotation

From the example `experiment/` directory:

```bash
ereuna rnaseq \
  --genome reference/genome.fna \
  --gff reference/genome.gff \
  --samples samples.tsv \
  --out results/agar_vs_glucose \
  --condition-a Agar \
  --condition-b Glucose \
  --strand 0 \
  --adapter reference/adapters.fa \
  --threads 8
```

The example assumes unstranded libraries. Set [library strandedness](Command-Reference#library-strandedness) and `--adapter` to match your experiment. For this comparison, a positive `log2FoldChange` means higher expression in Agar. The primary result table is `results/agar_vs_glucose/deseq2/DESeq2_Agar_vs_Glucose.csv`.

### Without a GFF3 annotation

Make [Prokka available on `PATH`](Installation#optional-prokka-setup) and omit `--gff`:

```bash
ereuna rnaseq \
  --genome reference/genome.fna \
  --samples samples.tsv \
  --out results/agar_vs_glucose_prokka \
  --condition-a Agar \
  --condition-b Glucose \
  --strand 0 \
  --adapter reference/adapters.fa \
  --threads 8
```

Ereuna annotates its own copy of the reference and uses `prokka_annotation/annotation.gff` under the output directory. Check `logs/prokka.log` for annotation diagnostics.

### Custom adapters or annotation fields

Set these options in the same command. This example assumes an adapter FASTA at `reference/adapters.fa`, and a GFF3 whose `gene` features carry individual `ID` values.

```bash
ereuna rnaseq \
  --genome reference/genome.fna \
  --gff reference/genome.gff \
  --samples samples.tsv \
  --out results/agar_vs_glucose_custom \
  --condition-a Agar \
  --condition-b Glucose \
  --strand 2 \
  --adapter reference/adapters.fa \
  --feature gene \
  --attribute ID \
  --threads 8
```

## Output files

Paths below are relative to `--out`. In the counts filenames, `N` is the strand mode. In the analysis filenames, `<A>_vs_<B>` comes from the contrast labels, with spaces replaced by underscores.

| Path | What to look for |
| --- | --- |
| `samples.tsv` | Copy of the input manifest with resolved FASTQ paths. |
| `reference/reference.fasta` and the adjacent Bowtie2 index files | The reference used for mapping and the matching index. |
| `prokka_annotation/annotation.gff` | Generated GFF3 when running without `--gff`. |
| `clean/<sample>.R[12].paired.fq.gz` and `clean/<sample>.R[12].unpaired.fq.gz` | Trimmed paired and unpaired reads. The bracket notation represents the two mate files. |
| `bam/<sample>.sorted.bam` and `bam/<sample>.sorted.bam.bai` | Coordinate-sorted alignments and BAM index. |
| `qc/read_qc_report.html`, `read_qc_summary.tsv`, `read_qc_by_cycle.tsv`, and `read_qc_lengths.tsv` | Trimmed-pair read counts, Q30, GC content, per-cycle quality and base composition, and length distributions. The TSV files are also under `qc/`. |
| `qc/<sample>.flagstat.txt` and `qc/<sample>.idxstats.txt` | Alignment flag counts and per-reference mapped and unmapped read counts. |
| `counts/raw_counts.sN.txt` and `counts/raw_counts.sN.txt.summary` | Raw featureCounts table and per-sample assignment categories such as `Assigned` and `Unassigned_NoFeatures`. |
| `deseq2/DESeq2_<A>_vs_<B>.csv` | Primary differential expression results. |
| `deseq2/DESeq2_summary.txt` and `deseq2/sample_metadata.csv` | Contrast, direction counts, and sample-to-condition mapping. |
| `deseq2/raw_counts_matrix.csv` and `deseq2/library_sizes_raw_counts.csv` | Full assigned raw count matrix and per-sample sums of assigned feature counts. |
| `deseq2/DESeq2_normalized_counts.csv` and `deseq2/DESeq2_size_factors.csv` | Size-factor-normalized counts for genes retained for analysis and the size factor per sample. |
| `deseq2/PCA.pdf`, `deseq2/sample_correlation.pdf`, and `deseq2/sample_correlation.csv` | Sample structure and correlations from variance-stabilized expression data. |
| `deseq2/MA_plot.pdf`, `deseq2/volcano_DESeq2_<A>_vs_<B>.pdf` and `.png` | Fold-change and significance plots. `volcano_source_data_<A>_vs_<B>.csv` contains the plotted values and labels. |
| `logs/pipeline.log` and the step logs in `logs/` | Run progress, tool diagnostics, and the stage where an error occurred. |

### Check sample and alignment quality

First compare retained read counts and quality in `qc/read_qc_report.html`. Then compare Bowtie2 alignment rates in `logs/<sample>.bowtie2.log` and fragment assignment in `counts/raw_counts.sN.txt.summary`. A sample can align to the reference yet have a low assignment rate when its reads do not overlap the selected features. Use `PCA.pdf` and the correlation heatmap to assess replicate similarity before interpreting individual genes.

## Reading differential expression results

Open `deseq2/DESeq2_<A>_vs_<B>.csv`. Rows are sorted by adjusted p-value, with missing adjusted p-values at the end.

| Column | Meaning |
| --- | --- |
| `Geneid` | Identifier from the selected GFF3 attribute. |
| `baseMean` | Mean normalized count across the samples in the fitted model. |
| `log2FoldChange` | Estimated log₂ fold change for A relative to B. `+1` represents an estimated twofold increase in A, and `-1` represents about half the expression in A. |
| `lfcSE` | Standard error of the estimated log₂ fold change. |
| `stat` | Wald test statistic. |
| `pvalue` | Unadjusted p-value from the Wald test. |
| `padj` | Benjamini–Hochberg adjusted p-value for multiple testing. `NA` denotes an unavailable value. |
| `direction` | `Up in <A>` requires `padj < 0.05` and `log2FoldChange >= 1`. `Up in <B>` requires `padj < 0.05` and `log2FoldChange <= -1`. The other rows are labeled `Not significant`. |

Ereuna fits a condition-only negative-binomial model using median-of-ratios size factors, a Wald test, Cook's distance outlier handling, and independent filtering. When the manifest has exactly two conditions, a gene enters the model if at least as many samples as the smaller group each have a raw count of 10 or more. If the manifest includes additional conditions, all samples enter the condition-only model and Ereuna skips this preliminary count filter. The command produces one A-versus-B contrast per run. [DESeq2 methods and result interpretation](https://bioconductor.org/packages/release/bioc/vignettes/DESeq2/inst/doc/DESeq2.html)

## Resuming an interrupted run

Run the same command from the same working directory with the same `--out`. Ereuna stores checkpoints in `.bact-rnaseq/` and reuses completed steps when their tracked files and options still match. Files are checked by path, size, and modification time. Completed stages report `already complete` in `logs/pipeline.log`.

Differential expression and plots run again at the end. Use a separate `--out` to retain separate results for a different contrast, annotation, or strand setting. Use one active process per output directory.

## Mapping command used by this workflow

Ereuna starts the native Bowtie2 executables directly and aligns paired reads with `--very-sensitive`. It streams SAM output to the Rust BAM sorter and indexer. featureCounts uses paired-fragment counting (`-p --countReadPairs`) and requires both mates to be aligned (`-B`); it excludes chimeric fragments (`-C`). The annotation, feature type, attribute, and strand are provided by the RNA-seq parameters. [featureCounts documentation](https://subread.sourceforge.net/featureCounts.html)

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| `ereuna: command not found` | For the Bioconda example, run `conda activate ereuna` in the current shell. Then [verify the installation](Installation#verify-the-installation). |
| Missing tools or `java` errors | Check [the runtime environment](Installation#verify-the-installation). Check `logs/<sample>.trimmomatic.log` for Trimmomatic errors. |
| `TruSeq3-PE.fa was not found` | Supply the adapter FASTA for your library kit with `--adapter`. |
| Manifest or missing FASTQ error | Check tabs, the exact header, case-sensitive condition labels, and paths relative to the directory where you ran Ereuna. |
| Low alignment rate | Verify the reference strain and assembly, paired file order, and adapter choice. Compare the per-sample Bowtie2 and Trimmomatic logs. |
| High alignment rate but few reads assigned | Inspect `counts/raw_counts.sN.txt.summary`. Check FASTA/GFF3 contig IDs, `--strand`, `--feature`, and `--attribute`. |
| `No genes passed the minimum count filter` | Check raw counts and library assignments. With exactly two conditions, look for genes with at least 10 counts in the required number of samples. |
| Fold changes appear reversed | Check the `Contrast` line in `deseq2/DESeq2_summary.txt` and confirm the order of `--condition-a` and `--condition-b`. |
| Missing font error | Install a system font available to the runtime. See `logs/DESeq2.log` for the message. |
