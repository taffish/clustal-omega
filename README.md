# taf-clustal-omega

TAFFISH wrapper for [Clustal Omega](https://www.ebi.ac.uk/jdispatcher/msa/clustalo),
the multiple sequence alignment tool for protein, DNA, and RNA sequences.

This repository packages Clustal Omega 1.2.4 as a TAFFISH tool app. It installs
the Debian 12 `clustalo` package and exposes the upstream `clustalo` executable
through the versioned `taf-clustal-omega` command.

## Installation

Install from the public TAFFISH Hub index:

```sh
taf update
taf install clustal-omega
```

Install the exact release:

```sh
taf install clustal-omega 1.2.4-r1
```

For local testing before the app is published to the public index:

```sh
taf install --from .
```

## Usage

Show TAFFISH app help:

```sh
taf-clustal-omega --help
```

Show the TAFFISH package version:

```sh
taf-clustal-omega --version
```

Show the upstream Clustal Omega version:

```sh
taf-clustal-omega clustalo --version
taf-clustal-omega -- --version
```

Show upstream command help:

```sh
taf-clustal-omega clustalo --help
taf-clustal-omega -- --help
```

Align sequences and write FASTA output:

```sh
taf-clustal-omega clustalo -i sequences.fa -o aligned.fa --force
```

Write CLUSTAL format:

```sh
taf-clustal-omega clustalo -i sequences.fa -o aligned.aln --outfmt=clu --force
```

Write Stockholm format and save guide-tree and distance-matrix outputs:

```sh
taf-clustal-omega clustalo \
  -i sequences.fa \
  -o aligned.sto \
  --outfmt=st \
  --guidetree-out=guide-tree.dnd \
  --distmat-out=distmat.txt \
  --full \
  --force
```

Control the number of threads:

```sh
taf-clustal-omega clustalo -i sequences.fa -o aligned.fa --threads=8 --force
```

The app also accepts the common shorthand when the first argument is a
Clustal Omega option:

```sh
taf-clustal-omega -i sequences.fa -o aligned.fa --force
```

Because this is a command-mode TAFFISH tool, the first non-option argument is
the in-container command. For normal Clustal Omega usage, naming the upstream
command explicitly is the clearest form:

```sh
taf-clustal-omega clustalo -i sequences.fa -o aligned.fa --force
```

## Package

```text
name: clustal-omega
command: taf-clustal-omega
version: 1.2.4-r1
kind: tool
image: ghcr.io/taffish/clustal-omega:1.2.4-r1
```

## Container

The container image is built from `docker/Dockerfile`. It starts from
`debian:12-slim`, installs Debian bookworm `clustalo=1.2.4-7`, and validates
that the upstream command reports version 1.2.4.

The image includes these user-facing commands:

```text
clustalo
```

Runtime dependencies are provided by Debian package resolution and include:

```text
libargtable2-0
libgomp1
libstdc++6
```

This focused image does not bundle ClustalW, ClustalX, Jalview, BLAST,
HMMER command-line tools, or the EMBL-EBI web-service client. It packages the
local Clustal Omega command-line aligner.

The image is built and validated for:

```text
linux/amd64
linux/arm64
```

The TAFFISH metadata declares a Docker smoke check:

```text
exist: clustalo
test:  Clustal Omega reports upstream version 1.2.4
test:  upstream help is available
test:  libargtable2 is linked at runtime
test:  a tiny protein FASTA can be aligned in CLUSTAL format
test:  a tiny protein FASTA can produce Stockholm, guide-tree, and distance outputs
```

During TAFFISH Hub indexing, this smoke metadata verifies that the published
image exposes the expected command surface, reports the pinned upstream
version, and can run a minimal local multiple-sequence alignment workflow.

## Upstream

- Project: Clustal Omega
- Web service and documentation: <https://www.ebi.ac.uk/jdispatcher/msa/clustalo>
- Debian package: <https://packages.debian.org/bookworm/clustalo>
- Historical project site: <http://www.clustal.org/omega/>
- Upstream license: GPL-2.0-or-later
- Primary citation: Sievers et al. 2011, doi:10.1038/msb.2011.75,
  PMID:21988835

## Maintainer Notes

Useful checks before publishing:

```sh
taf check
taf compile -- clustalo --version
taf publish --release --dry-run
docker build -t ghcr.io/taffish/clustal-omega:1.2.4-r1 -f docker/Dockerfile .
docker build --platform linux/amd64 -t ghcr.io/taffish/clustal-omega:1.2.4-r1-amd64-test -f docker/Dockerfile .
docker run --rm ghcr.io/taffish/clustal-omega:1.2.4-r1 clustalo --version
docker run --rm ghcr.io/taffish/clustal-omega:1.2.4-r1 clustalo --help
```

The repository wrapper files are licensed under Apache-2.0. Upstream Clustal
Omega is distributed under GPL-2.0-or-later, and third-party runtime
components are distributed under their own upstream licenses.
