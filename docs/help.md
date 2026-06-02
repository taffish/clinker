taf-clinker 0.0.32-r1

TAFFISH wrapper for clinker, a Python tool for comparing gene clusters from
GenBank or GFF3 inputs and generating alignment summaries, sessions, similarity
matrices, and clustermap.js HTML visualisations.

Usage:
  taf-clinker [TAF-APP-OPTION]
  taf-clinker -- [CLINKER-ARGS...]
  taf-clinker clinker [CLINKER-ARGS...]
  taf-clinker [IN-CONTAINER-COMMAND] [ARGS...]

TAF app options:
  -h, --help       Show this help text
  -v, --version    Show package and command version
  --compile        Print generated shell code instead of running it
  --               Stop parsing TAFFISH wrapper options

Help and version:
  taf-clinker -- --help
  taf-clinker -- --version
  taf-clinker clinker --version
  taf-clinker clinker --help

Recommended command-mode form:
  taf-clinker clinker cluster1.gbk cluster2.gbk -o alignments.txt
  taf-clinker clinker cluster1.gbk cluster2.gbk -s session.json -p plot.html
  taf-clinker clinker cluster1.gff3 cluster2.gff3 -p plot.html

Because clinker usually takes positional input files, do not use
taf-clinker cluster1.gbk cluster2.gbk as the normal form. TAFFISH command mode
would treat cluster1.gbk as an executable inside the container. Use either:
  taf-clinker clinker cluster1.gbk cluster2.gbk ...
or:
  taf-clinker -- cluster1.gbk cluster2.gbk ...

Common outputs:
  -o FILE           Save pairwise gene alignment summary
  -s FILE           Save a clinker session JSON file
  -mo FILE          Save a cluster similarity matrix
  -p FILE.html      Save a portable static HTML visualisation
  -f                Overwrite an existing output file

Input notes:
  GenBank inputs commonly use .gbk, .gb, .genbank, .gbf, or .gbff.
  GFF3/GTF inputs need a matching FASTA file with the same basename in the
  same directory, for example cluster1.gff3 plus cluster1.fa.
  Use -j/--jobs to control alignment parallelism.

Boundaries:
  clinker uses the Biopython pairwise aligner and Python dependencies packaged
  in this image. It does not call external DIAMOND, BLAST, MAFFT, or MUSCLE.
  Bare -p without a filename starts upstream's temporary localhost HTTP server
  inside the container and tries to open a browser. That mode is not exposed as
  a stable TAFFISH GUI/service. Use -p plot.html for portable output.
  clinker is intended for small gene-cluster regions, not whole-genome
  alignment or very large synteny plots.

Packaged commands:
  clinker, python, python3

Container:
  image: ghcr.io/taffish/clinker:0.0.32-r1
  platforms: linux/amd64, linux/arm64
  upstream tag: v0.0.32

Upstream:
  source: https://github.com/gamcil/clinker
  license: MIT
  citation: Gilchrist and Chooi 2021
  doi: 10.1093/bioinformatics/btab007
