[![Bioconda version](https://img.shields.io/conda/v/bioconda/ereuna?label=Bioconda)](https://anaconda.org/bioconda/ereuna)

Ereuna is a Rust command-line toolkit for omics analysis. The `rnaseq` workflow processes paired-end bacterial RNA-seq from FASTQ reads through alignment, fragment counting, and differential expression.

## Quick start

Install [Ereuna from Bioconda](https://anaconda.org/bioconda/ereuna) in a new environment on Linux or macOS. On Windows, use Conda inside WSL 2.

```bash
conda create -n ereuna --override-channels --strict-channel-priority \
  -c conda-forge -c bioconda ereuna
conda activate ereuna
ereuna --version
ereuna rnaseq --help
```

If you have a matching GFF3 annotation, [prepare your input files](RNA-seq-Usage#prepare-the-inputs) and [run the example](RNA-seq-Usage#with-an-existing-gff3-annotation). To generate a GFF3 from the reference genome, [set up Prokka](Installation#optional-prokka-setup) first.

## Documentation

| Page | What it covers |
| --- | --- |
| [Installation](Installation) | Bioconda packages, supported platforms, version selection, verification, and source builds with Cargo. |
| [RNA-seq usage](RNA-seq-Usage) | Input files, complete examples, output files, interpretation, checkpointing, and troubleshooting. |
| [Command reference](Command-Reference) | Every required and optional flag, its defaults, and library strandedness. |

[Source code](https://github.com/iKaiao/Ereuna) · [Bioconda recipe](https://github.com/bioconda/bioconda-recipes/tree/master/recipes/ereuna) · [Apache License 2.0](https://github.com/iKaiao/Ereuna/blob/main/LICENSE) · [Report an issue](https://github.com/iKaiao/Ereuna/issues)
