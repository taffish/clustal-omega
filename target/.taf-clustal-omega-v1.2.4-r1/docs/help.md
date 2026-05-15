taf-clustal-omega 1.2.4-r1

TAFFISH wrapper for Clustal Omega, the multiple sequence alignment tool for
protein, DNA, and RNA sequences.

Usage:
  taf-clustal-omega [TAF-APP-OPTION]
  taf-clustal-omega [CLUSTALO-CMD] [CLUSTALO-ARGS...]
  taf-clustal-omega [CLUSTALO-OPTION] [CLUSTALO-ARGS...]

TAF app options:
  -h, --help       Show this help text
  -v, --version    Show package and command version
  --compile        Print generated shell code instead of running it
  --               Stop parsing TAFFISH wrapper options

Upstream option calls:
  taf-clustal-omega -- --version
  taf-clustal-omega -- --help
  taf-clustal-omega -i sequences.fa -o aligned.fa --force

Upstream commands:
  taf-clustal-omega clustalo --help
  taf-clustal-omega clustalo --version
  taf-clustal-omega clustalo -i sequences.fa -o aligned.fa --force
  taf-clustal-omega clustalo -i sequences.fa -o aligned.aln --outfmt=clu --force
  taf-clustal-omega clustalo -i sequences.fa -o aligned.sto --outfmt=st --force

Recommended examples:
  taf-clustal-omega --version
  taf-clustal-omega clustalo --version
  taf-clustal-omega clustalo -i sequences.fa -o aligned.fa --force
  taf-clustal-omega -i sequences.fa -o aligned.fa --force
  taf-clustal-omega clustalo -i proteins.fa -o proteins.aln --outfmt=clu --threads=8 --force
  taf-clustal-omega clustalo -i proteins.fa -o proteins.sto --outfmt=st --guidetree-out=proteins.dnd --distmat-out=proteins.dist --full --force

Common Clustal Omega options:
  -i, --in, --infile        Input sequence file, or - for stdin
  -o, --out, --outfile      Output alignment file, or - for stdout
  -t, --seqtype            Force Protein, RNA, or DNA
  --infmt                  Force input format
  --outfmt                 Output format: fasta, clu, msf, phylip, selex, stockholm, vienna
  --guidetree-out          Write guide tree
  --distmat-out            Write pairwise distance matrix
  --threads                Number of processors to use
  --force                  Overwrite existing output files

Notes:
  - This command runs Clustal Omega inside the TAFFISH container image.
  - The upstream executable is named clustalo, so the clearest command-mode
    form is taf-clustal-omega clustalo ...
  - taf-clustal-omega --help and taf-clustal-omega --version are handled by
    the TAFFISH command wrapper. Use taf-clustal-omega clustalo --version or
    taf-clustal-omega -- --version for the upstream Clustal Omega version.
  - If the first argument is a Clustal Omega option, taf-clustal-omega forwards
    it to clustalo, so taf-clustal-omega -i sequences.fa -o aligned.fa --force
    also works.
  - Clustal Omega refuses to overwrite existing output files unless --force is
    supplied.
  - For --distmat-out, use --full when you need a complete pairwise distance
    matrix output.
  - Input and output paths should be accessible from the current working
    directory or from mounted user paths.
  - This image packages the Debian 12 clustalo 1.2.4 command-line aligner. It
    does not bundle ClustalW, ClustalX, Jalview, BLAST, HMMER command-line
    tools, or the EMBL-EBI web-service client.

Container:
  image: ghcr.io/taffish/clustal-omega:1.2.4-r1
  supported backends: apptainer, podman, docker
  supported platforms: linux/amd64, linux/arm64

Upstream:
  project: Clustal Omega
  web:     https://www.ebi.ac.uk/jdispatcher/msa/clustalo
  package: https://packages.debian.org/bookworm/clustalo
  citation: Sievers et al. 2011, doi:10.1038/msb.2011.75
