# clinker

clinker compares gene clusters in GenBank or GFF3 files and produces HTML diagrams and similarity matrices.

clinker is developed by the [clinker project](https://github.com/gamcil/clinker). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `clinker` · `0.0.32-r1`

📖 **Usage guide** — See how to install and use this version on [TAFFISH Hub](https://taffish.github.io/en/apps/clinker/0.0.32-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/clinker) and [GHCR](https://github.com/taffish/clinker/pkgs/container/clinker).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

**clinker 0.0.32** runs as `clinker` in **Python 3.11.15**. Put `clinker` before positional input files so the launcher selects the correct program. Interactive plots are HTML files you open in a browser.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install clinker 0.0.32-r1
```

## Quick Start

Run from the directory containing the two annotated GenBank files `cluster1.gbk` and `cluster2.gbk`.

```sh
taf-clinker-v0.0.32-r1 clinker cluster1.gbk cluster2.gbk -o alignments.txt
```

Read `alignments.txt` for the cluster comparison. This invocation requests text output, not an HTML plot.

## Usage

Show TAFFISH app help:

```sh
taf-clinker --help
```

Show the TAFFISH package version:

```sh
taf-clinker --version
```

Show upstream clinker help and version:

```sh
taf-clinker -- --help
taf-clinker -- --version
taf-clinker clinker --version
```

Because clinker normally starts with positional input files, the clearest
TAFFISH form is to run the upstream executable explicitly through command mode:

```sh
taf-clinker clinker cluster1.gbk cluster2.gbk -o alignments.txt
```

Do not use `taf-clinker cluster1.gbk cluster2.gbk` as the normal form. In
TAFFISH command mode, `cluster1.gbk` would be interpreted as an executable
inside the container. These two forms are appropriate:

```sh
taf-clinker clinker cluster1.gbk cluster2.gbk ...
taf-clinker -- cluster1.gbk cluster2.gbk ...
```

Generate a static HTML visualisation:

```sh
taf-clinker clinker cluster1.gbk cluster2.gbk -s session.json -p plot.html -f
```

Save alignment and matrix outputs:

```sh
taf-clinker clinker cluster1.gbk cluster2.gbk \
  -o alignments.csv \
  -dl "," \
  -dc 3 \
  -mo matrix.tsv \
  -s session.json \
  -p plot.html \
  -j 4 \
  -f
```

Run on GFF3 inputs:

```sh
taf-clinker clinker cluster1.gff3 cluster2.gff3 -p plot.html -f
```

For GFF3 or GTF input, clinker expects a corresponding FASTA file with the same
basename in the same directory, such as `cluster1.gff3` plus `cluster1.fa`.
Supported FASTA suffixes include `.fa`, `.fsa`, `.fna`, `.fasta`, and `.faa`.

### TAFFISH help

```sh
taf-clinker-v0.0.32-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/clinker/0.0.32-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

### Outputs And Boundaries

Useful output options include:

```text
-o FILE       pairwise gene alignment summary
-s FILE       clinker session JSON
-mo FILE      cluster similarity matrix
-p FILE.html  portable static clustermap.js HTML visualisation
```

Use `-p plot.html` for TAFFISH workflows. Upstream clinker also supports bare
`-p`, which starts a temporary localhost HTTP server and tries to open a web
browser. In a one-shot TAFFISH container that server runs inside the container
and is not treated as a stable GUI or service app. This package therefore
documents static HTML generation as the recommended visualisation path.

clinker was designed for small gene-cluster regions, especially biosynthetic
gene clusters. It is not a whole-genome alignment engine, and very large inputs
can scale poorly because the pairwise alignment and SVG visualisation become
large.

## Technical Details

Release: [v0.0.32-r1](https://github.com/taffish/clinker/tree/v0.0.32-r1) · [Package manifest](https://github.com/taffish/clinker/blob/6d8ebdc652c45072dd02023457a7bfca3624cd2c/taffish.toml) · Image: `ghcr.io/taffish/clinker:0.0.32-r1`

<details>
<summary>Package overview</summary>

TAFFISH wrapper for [clinker](https://github.com/gamcil/clinker), a Python
tool for comparing gene clusters and generating publication-oriented
clustermap.js visualisations from GenBank or GFF3 inputs.

This repository packages upstream clinker release `0.0.32` as the TAFFISH
package `0.0.32-r1`.

</details>

<details>
<summary>Installation notes and alternatives</summary>

Install from the public TAFFISH Hub index:

```sh
taf update
taf install clinker
```

Install the exact release:

```sh
taf install clinker 0.0.32-r1
```

To test a local source checkout instead:

```sh
taf install --from .
```

</details>

<details>
<summary>Package</summary>

```text
name: clinker
command: taf-clinker
version: 0.0.32-r1
kind: tool
image: ghcr.io/taffish/clinker:0.0.32-r1
upstream tag: v0.0.32
runtime version: clinker v0.0.32
```

</details>

<details>
<summary>Container</summary>

The container image is built from `docker/Dockerfile`. It starts from
`python:3.11-slim-bookworm`, installs the pinned PyPI package
`clinker==0.0.32`, and verifies the matching upstream GitHub source archive
with a pinned sha256 checksum before copying upstream README, citation,
license, and example GenBank files into `/opt/clinker/`.

The image exposes these user-facing commands:

```text
clinker
python
python3
```

The packaged Python dependency set includes Biopython, NumPy, SciPy,
`gffutils`, and `disjoint-set`. Upstream clinker uses the Biopython pairwise
aligner; it does not call external DIAMOND, BLAST, MAFFT, MUSCLE, or other
bioinformatics executables for the packaged workflows.

The image is built and validated for:

```text
linux/amd64
linux/arm64
```

</details>

<details>
<summary>Smoke Checks</summary>

The TAFFISH metadata declares Docker smoke checks that verify:

```text
exist: clinker, python, python3
test:  PyPI/runtime version reports 0.0.32
test:  help output and Python dependency imports are available
test:  upstream GenBank examples produce alignment, session, matrix, and HTML outputs
test:  minimal GFF3 plus matching FASTA inputs parse and produce a static HTML plot
```

Each smoke command is self-contained because the public index runs every
`[smoke].test` entry in a fresh temporary container.

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: MIT.

### Upstream

```text
source:  https://github.com/gamcil/clinker
tag:     https://github.com/gamcil/clinker/tree/v0.0.32
package: https://pypi.org/project/clinker/0.0.32/
license: MIT
```

The TAFFISH app wrapper, Dockerfile, smoke metadata, and documentation in this
repository are released under Apache-2.0. The bundled upstream clinker software
is distributed under the upstream MIT license.

Please cite clinker when using this package in scientific work:

```text
Gilchrist CLM, Chooi Y-H. clinker & clustermap.js: automatic generation of
gene cluster comparison figures. Bioinformatics. 2021.
doi:10.1093/bioinformatics/btab007. PMID: 33459763.
```

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
