# Installation

[Wiki home](Home) · [Run RNA-seq](RNA-seq-Usage) · [Command reference](Command-Reference)

## Requirements

Use a Linux or macOS shell and download builds of the dependencies for your architecture. On Windows, run the workflow inside a Linux distribution under WSL 2. Commands and paths below use Bash syntax. The workflow was verified on Linux x86-64.

| Requirement | What to install |
| --- | --- |
| Rust and Cargo | Rust 1.97.1 or newer, plus a C toolchain and linker for the platform. [Install Rust](https://rust-lang.org/tools/install/) |
| Git | Required to clone the source or install directly from the GitHub repository. |
| Trimmomatic and Java | Use Trimmomatic 0.40 with Java 17, the combination used for testing. Add an executable named `trimmomatic` to `PATH`. [Trimmomatic releases](https://github.com/usadellab/Trimmomatic/releases) |
| Bowtie2 | Install the complete distribution. Ereuna resolves the native small and large align, build, and inspect executables by name. Keep these binaries together on `PATH`. [Bowtie2 releases](https://github.com/BenLangmead/bowtie2/releases) |
| Subread | Install Subread 2.0.2 or newer and make `featureCounts` available on `PATH`. [Subread downloads](https://subread.sourceforge.net/) |
| A system font | Install a sans-serif font for PDF and PNG reports. Ereuna prefers Arial, Liberation Sans, DejaVu Sans, or DejaVu Sans Mono when available. |
| Prokka | Optional for automatic annotation. Install it when you plan to run without `--gff`. [Prokka](https://github.com/tseemann/prokka) |

### Set up a Trimmomatic launcher

If your installation supplies an executable named `trimmomatic`, verify it with `command -v trimmomatic` and continue below. For a standalone JAR, create the following launcher as `$HOME/.local/bin/trimmomatic` or use another directory on `PATH`. If that location already has a launcher, use the existing launcher or choose a different directory. Replace the JAR path with the absolute path to your installation.

```bash
mkdir -p "$HOME/.local/bin"
cat > "$HOME/.local/bin/trimmomatic" <<'SH'
#!/bin/sh
exec java -jar "/absolute/path/to/trimmomatic-0.40.jar" "$@"
SH
chmod +x "$HOME/.local/bin/trimmomatic"
export PATH="$HOME/.local/bin:$PATH"
```

You can put the `export PATH` line in your shell startup file for future terminals. Keep the adapter FASTA for your library kit from your provider or Trimmomatic installation. Use the FASTA path with `--adapter` when running Ereuna.

## Build from a checkout

Use this method if you want a local source checkout or intend to modify and rebuild the program.

```bash
git clone https://github.com/iKaiao/Ereuna.git
cd Ereuna
rustc --version
cargo --version
cargo build --locked --release
./target/release/ereuna --version
```

Add the build output to `PATH` from inside the checkout if you want to run `ereuna` after changing to your experiment directory:

```bash
export PATH="$PWD/target/release:$PATH"
```

You can also use the executable by its absolute path in your analysis command.

## Install with Cargo from GitHub

Use this method to place the executable in your Cargo bin directory:

```bash
cargo install --locked --git https://github.com/iKaiao/Ereuna.git ereuna
ereuna --version
```

If your shell cannot find the executable, make sure that Cargo's bin directory is on `PATH`. With the default Rust installation, use `export PATH="$HOME/.cargo/bin:$PATH"`. To reproduce a specific revision, add `--rev <commit>` to the Cargo command and record that commit with the experiment. [Cargo install reference](https://doc.rust-lang.org/cargo/commands/cargo-install.html)

## Verify the installation

```bash
ereuna --version
ereuna rnaseq --help
java -version
command -v trimmomatic featureCounts
command -v bowtie2-align-s bowtie2-align-l bowtie2-build-s bowtie2-build-l \
  bowtie2-inspect-s bowtie2-inspect-l
bowtie2-align-s --version
featureCounts -v
```

If a command cannot be found, add the corresponding installation's executable directory to `PATH`. Keep the Rust executable and all runtime tools available in the same shell. For WSL, use Linux paths in commands and manifests, such as `/mnt/c/data/reads/A1.R1.fq.gz`.

## Optional Prokka setup

Make the `prokka` executable and its dependencies available on `PATH`, and run `prokka --version` to check the setup. If it is installed in a separate environment, add that environment's executable directory to `PATH`. Ereuna gives the directory containing the Prokka executable priority for the annotation subprocess. Supply `--gff` when you already have an annotation for the reference assembly.
