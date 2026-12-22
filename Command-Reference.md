# Command reference

[Wiki home](Home) · [Installation](Installation) · [Run RNA-seq](RNA-seq-Usage)

```text
ereuna rnaseq [OPTIONS] --genome PATH --samples PATH --out DIR \
  --condition-a LABEL --condition-b LABEL --strand 0|1|2
```

### Required parameters

| Parameter | Value | How it is used |
| --- | --- | --- |
| `--genome PATH` | Reference FASTA | Ereuna copies this file to `reference/reference.fasta` under the output directory and builds the Bowtie2 index there. |
| `--samples PATH` | Four-column TSV | Specifies library names, groups, and mate paths. The manifest order is used for sample columns in the count matrices. |
| `--out DIR` | Output directory | Ereuna creates it as needed. Reuse it to resume the same run, or choose a new directory to retain separate results. |
| `--condition-a LABEL` | Exact label from `condition` | Numerator of the contrast. Positive log2 fold change means higher expression in this condition. |
| `--condition-b LABEL` | Exact label from `condition` | Denominator and model reference level. Negative log2 fold change means higher expression in this condition. |
| `--strand N` | `0`, `1`, or `2` | Required even for unstranded libraries. Passed to featureCounts as `-s`. See [library strandedness](#library-strandedness). |

### Optional parameters

| Parameter | Default | How it is used |
| --- | --- | --- |
| `--gff PATH` | Run Prokka | Provide a matching GFF3 to use an existing annotation. With the option omitted, Ereuna finds Prokka on `PATH`. |
| `--adapter PATH` | Auto-detect `TruSeq3-PE.fa` | With [Bioconda](Installation#install-with-bioconda), Ereuna looks under `$CONDA_PREFIX/share/` for the TruSeq3 paired-end adapter file. Supply the [matching adapter FASTA](RNA-seq-Usage#adapter-fasta) for other kits or when running outside Conda. |
| `--threads N` | `8` | A positive integer for Trimmomatic, Bowtie2 alignment, and differential expression. Ereuna currently uses eight threads for featureCounts and optional Prokka. |
| `--feature TYPE` | `CDS` | The feature type in column 3 of the GFF3, passed to featureCounts as `-t`. |
| `--attribute KEY` | `locus_tag` | The attribute in column 9 of the GFF3 used to group records and name the resulting count rows, passed as `-g`. |
| `--read-qc` | Enabled | Writes the FASTQ quality reports for trimmed pairs. `--fastqc` is a compatibility alias. |
| `--no-read-qc` | FASTQ QC enabled | Skips the FASTQ quality reports. BAM-level alignment statistics still run. `--no-fastqc` is a compatibility alias. |
| `-h`, `--help` | Show help on request | Run `ereuna --help` for available workflows or `ereuna rnaseq --help` for RNA-seq options. |
| `-V`, `--version` | Show version on request | Prints the version of the executable. |

Older commands that pass RNA-seq options directly to `ereuna` remain supported. Use `ereuna rnaseq` for new commands.

## Library strandedness

| `--strand` | featureCounts mode |
| --- | --- |
| `0` | Unstranded |
| `1` | Forward-stranded |
| `2` | Reverse-stranded |

Use the library-preparation protocol or sequencing provider's report to select the mode. If strand information is unavailable, compare forward and reverse assignment patterns on a representative BAM using the same annotation and counting options. Check the resulting patterns against what you know about how the libraries were prepared. [featureCounts documentation](https://subread.sourceforge.net/featureCounts.html)
