mlst 2.35.0-r1

TAFFISH wrapper for Torsten Seemann's mlst.
It scans assembled contigs/genomes against bundled PubMLST typing scheme
snapshots and reports scheme, ST, and allele calls.

Usage:
  taf-mlst --help
  taf-mlst --version
  taf-mlst -- --help
  taf-mlst mlst contigs.fa
  taf-mlst -- --full contigs.fa
  taf-mlst -- --scheme neisseria --full --csv contigs.fa

Common examples:
  taf-mlst mlst assembly.fa
  taf-mlst -- --full assembly.fa
  taf-mlst -- --scheme saureus --full assembly.fa
  taf-mlst -- --fofn assemblies.txt --full --outfile mlst.tsv
  taf-mlst mlst --info

Inputs:
  FASTA, GenBank, or EMBL assemblies.
  gzip, bzip2, and zip-compressed inputs are supported by upstream helpers.
  Use --fofn FILE for many assemblies.

Useful upstream options:
  --full             recommended table with FILE, SCHEME, ST, STATUS, SCORE, ALLELES
  --scheme NAME      force one scheme instead of auto-detection
  --csv              write CSV instead of TSV
  --outfile FILE     write output to a file
  --fofn FILE        read input filenames from a file
  --nopath           print basenames instead of full input paths
  --info             list bundled schemes and database summary

Output:
  Default output is tab-separated and has no header.
  --full adds a stable header and upstream status/score fields.
  ST may be '-' when no exact sequence type is assigned.

Databases:
  The image includes the PubMLST-derived snapshot bundled with upstream/
  Bioconda mlst 2.35.0.
  MLST_DBDIR is set to /opt/mlst/db inside the container.
  mlst 2.35.0 uses BLAST prefix MLST_DBDIR/blast/mlst.fa and
  MLST_DBDIR/pubmlst by default.
  Explicit --blastdb and --datadir override these defaults.

Custom database notes:
  Upstream no longer provides a simple built-in PubMLST update script.
  Fresh PubMLST data may require a PubMLST account, API access, and the
  separate upstream mlstdb workflow.
  For a prepared database in the working directory:
    taf-mlst -- --datadir ./mlst-db/pubmlst --blastdb ./mlst-db/blast/mlst.fa contigs.fa
  For a fixed host database root with Docker:
    TAFFISH_DOCKER_RUN_ARGS='-v /host/mlst-db:/db:ro -e MLST_DBDIR=/db' taf-mlst -- --full contigs.fa
  After adding private schemes, rebuild indices with mlst-make_blast_db.

Wrapper notes:
  taf-mlst --help shows this TAFFISH app help.
  taf-mlst -- --help passes --help to upstream mlst.
  taf-mlst mlst --info runs an explicit command inside the same container.
  Use taf-mlst mlst assembly.fa when the first upstream argument is a filename.
  taf-mlst blastn -version checks the packaged BLAST+ runtime.

Boundaries:
  The app does not download or update PubMLST data during normal runs.
  It does not provide PubMLST credentials, scheme access approvals, or
  downstream epidemiology interpretation.
  Smoke tests use a tiny synthetic fixture and do not validate every scheme.

Links:
  Upstream: https://github.com/tseemann/mlst
  PubMLST citation: https://pubmed.ncbi.nlm.nih.gov/30345391/
