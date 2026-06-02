# taf-clinker

TAFFISH wrapper for [clinker](https://github.com/gamcil/clinker), a Python
tool for comparing gene clusters and generating publication-oriented
clustermap.js visualisations from GenBank or GFF3 inputs.

This repository packages upstream clinker release `0.0.32` as the TAFFISH
package `0.0.32-r1`.

## Installation

Install from the public TAFFISH Hub index:

```sh
taf update
taf install clinker
```

Install the exact release:

```sh
taf install clinker 0.0.32-r1
```

For local testing before the app is published to the public index:

```sh
taf install --from .
```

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

## Package

```text
name: clinker
command: taf-clinker
version: 0.0.32-r1
kind: tool
image: ghcr.io/taffish/clinker:0.0.32-r1
upstream tag: v0.0.32
runtime version: clinker v0.0.32
```

## Container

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

## Outputs And Boundaries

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

## Smoke Checks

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

## Upstream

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
