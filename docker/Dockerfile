FROM mambaorg/micromamba:1.5.10-bookworm-slim AS mlst-package

ARG MLST_VERSION=2.35.0

USER mambauser

RUN micromamba install -y -n base \
      -c conda-forge \
      -c bioconda \
      "mlst=${MLST_VERSION}" \
 && micromamba clean -a -y

FROM mambaorg/micromamba:1.5.10-bookworm-slim

ARG MLST_VERSION=2.35.0
ARG BLAST_VERSION=2.16.0
ARG ANY2FASTA_VERSION=0.8.1
ARG PERL_VERSION=5.32.1

USER root

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    for attempt in 1 2 3 4 5; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            bash \
            bzip2 \
            ca-certificates \
            curl \
            findutils \
            gawk \
            gzip \
            grep \
            sed \
            tar \
            unzip; then \
        break; \
      fi; \
      if [ "${attempt}" = "5" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

USER mambauser

RUN micromamba install -y -n base \
      -c conda-forge \
      -c bioconda \
      "perl=${PERL_VERSION}" \
      "blast=${BLAST_VERSION}" \
      "any2fasta=${ANY2FASTA_VERSION}" \
      perl-json \
      perl-list-moreutils \
      perl-moo \
      perl-io-compress \
 && micromamba clean -a -y

USER root

COPY --from=mlst-package --chown=root:root /opt/conda/bin/mlst /opt/conda/bin/mlst
COPY --from=mlst-package --chown=root:root /opt/conda/bin/mlst-make_blast_db /opt/conda/bin/mlst-make_blast_db
COPY --from=mlst-package --chown=root:root /opt/conda/perl5 /opt/conda/perl5
COPY --from=mlst-package --chown=root:root /opt/conda/db /opt/conda/db

ENV PATH=/opt/conda/bin:/usr/local/bin:${PATH}

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

RUN set -eux; \
    chmod 0755 /opt/conda/bin/mlst /opt/conda/bin/mlst-make_blast_db; \
    mkdir -p /opt/mlst/share/doc/mlst /opt/mlst/share/licenses/mlst /opt/mlst/share/testdata; \
    test -d /opt/conda/db/pubmlst; \
    ln -s /opt/conda/db /opt/mlst/db; \
    ln -sf /opt/conda/bin/mlst-make_blast_db /usr/local/bin/mlst-make_blast_db; \
    { \
      printf "upstream_repo=https://github.com/tseemann/mlst\n"; \
      printf "upstream_tag=v%s\n" "${MLST_VERSION}"; \
      printf "runtime_source=bioconda::mlst=%s copied from builder stage\n" "${MLST_VERSION}"; \
      printf "blast_package=bioconda::blast=%s\n" "${BLAST_VERSION}"; \
      printf "any2fasta_package=bioconda::any2fasta=%s\n" "${ANY2FASTA_VERSION}"; \
      printf "perl_package=conda-forge::perl=%s\n" "${PERL_VERSION}"; \
      printf "database_root=/opt/mlst/db\n"; \
      printf "database_note=Bundled PubMLST-derived snapshot is the one distributed with upstream/Bioconda mlst %s.\n" "${MLST_VERSION}"; \
      printf "policy_note=Newer PubMLST data may require user credentials and external download with mlstdb; use MLST_DBDIR or explicit --datadir/--blastdb for custom databases.\n"; \
      printf "runtime_note=Final image keeps mlst scripts, MLST Perl modules, DB files, BLAST, any2fasta, and required Perl modules; broad BioPerl-run alignment/Java helper dependencies from the Bioconda mlst dependency closure are intentionally not included because upstream mlst does not call them on its primary path.\n"; \
      printf "blast_note=BLAST %s is pinned for multi-architecture Bioconda compatibility.\n" "${BLAST_VERSION}"; \
    } > /opt/mlst/share/doc/mlst/source.txt; \
    printf "mlst is distributed under GPL-2.0-only. See https://github.com/tseemann/mlst\n" > /opt/mlst/share/licenses/mlst/LICENSE-note.txt

ENV MLST_DBDIR=/opt/mlst/db

RUN cat > /opt/mlst/share/testdata/make_fixture.pl <<'PERL'
#!/usr/bin/env perl
use strict;
use warnings;

my ($pubmlst_dir, $outdir) = @ARGV;
die "usage: make_fixture.pl PUBMLST_DIR OUTDIR\n" unless $pubmlst_dir && $outdir;

opendir(my $dh, $pubmlst_dir) or die "open $pubmlst_dir: $!";
my @schemes = sort grep { !/^\./ && -d "$pubmlst_dir/$_" } readdir($dh);
closedir($dh);

sub read_first_profile {
  my ($scheme_dir, $scheme) = @_;
  my $file = "$scheme_dir/$scheme.txt";
  return unless -s $file;
  open(my $fh, '<', $file) or return;
  my $header = <$fh>;
  my $row;
  while (defined($row = <$fh>)) {
    next if $row =~ /^\s*$/;
    last;
  }
  close($fh);
  return unless defined $header && defined $row;
  chomp($header, $row);
  my @h = split(/\t/, $header, -1);
  my @v = split(/\t/, $row, -1);
  return unless @h == @v && @h > 2;
  return (\@h, \@v);
}

sub read_allele {
  my ($file, $locus, $allele) = @_;
  open(my $fh, '<', $file) or return;
  my ($id, $seq) = ('', '');
  while (my $line = <$fh>) {
    chomp $line;
    if ($line =~ /^>(\S+)/) {
      if ($id ne '' && is_match($id, $locus, $allele)) {
        close($fh);
        $seq =~ s/\s+//g;
        return uc($seq);
      }
      ($id, $seq) = ($1, '');
    } else {
      $seq .= $line;
    }
  }
  close($fh);
  if ($id ne '' && is_match($id, $locus, $allele)) {
    $seq =~ s/\s+//g;
    return uc($seq);
  }
  return;
}

sub is_match {
  my ($id, $locus, $allele) = @_;
  return 1 if $id eq $allele;
  return 1 if $id eq "${locus}_${allele}";
  return 1 if $id eq "${locus}-${allele}";
  return 1 if $id =~ /^\Q$locus\E[ _-]\Q$allele\E(?:\s|$)/;
  return;
}

sub wrap {
  my ($seq) = @_;
  $seq =~ s/(.{1,80})/$1\n/g;
  return $seq;
}

for my $scheme (@schemes) {
  my $scheme_dir = "$pubmlst_dir/$scheme";
  my ($headers, $values) = read_first_profile($scheme_dir, $scheme);
  next unless $headers && $values;
  next unless $headers->[0] =~ /^ST$/i;
  my $st = $values->[0];
  next unless defined $st && $st =~ /\S/;

  my (@loci, @alleles, @seqs);
  for (my $i = 1; $i < @$headers; $i++) {
    my $locus = $headers->[$i];
    last if $locus =~ /^(?:mlst_clade|clonal_complex|species|CC|Lineage)$/i;
    next unless defined $locus && $locus =~ /\S/;
    my $allele = $values->[$i];
    next unless defined $allele && $allele =~ /\S/;
    $allele =~ s/[~?]//g;
    $allele =~ s/[;,].*$//;
    my $file = "$scheme_dir/$locus.tfa";
    next unless -s $file;
    my $seq = read_allele($file, $locus, $allele);
    next unless defined $seq && length($seq) >= 60;
    push @loci, $locus;
    push @alleles, $allele;
    push @seqs, $seq;
  }

  next unless @seqs >= 3;
  my $joined = join('N' x 40, @seqs);
  my $safe_scheme = $scheme;
  $safe_scheme =~ s/[^A-Za-z0-9_.-]/_/g;

  open(my $fa, '>', "$outdir/fixture.fa") or die "write fixture.fa: $!";
  print {$fa} ">taf_mlst_${safe_scheme}_st${st}\n", wrap($joined);
  close($fa);

  open(my $ex, '>', "$outdir/fixture.expected.tsv") or die "write fixture.expected.tsv: $!";
  print {$ex} join("\t", $scheme, $st, join(';', @loci), join(';', @alleles)), "\n";
  close($ex);
  exit 0;
}

die "Could not build a complete MLST fixture from $pubmlst_dir\n";
PERL

RUN set -eux; \
    chmod 0755 /opt/mlst/share/testdata/make_fixture.pl; \
    /opt/conda/bin/perl /opt/mlst/share/testdata/make_fixture.pl /opt/mlst/db/pubmlst /opt/mlst/share/testdata; \
    test -s /opt/mlst/share/testdata/fixture.fa; \
    test -s /opt/mlst/share/testdata/fixture.expected.tsv

RUN set -eux; \
    micromamba list -n base | grep -E "blast[[:space:]]+${BLAST_VERSION}[[:space:]]+" >/dev/null; \
    micromamba list -n base | grep -E "any2fasta[[:space:]]+${ANY2FASTA_VERSION}[[:space:]]+" >/dev/null; \
    micromamba list -n base | grep -E "perl[[:space:]]+${PERL_VERSION}[[:space:]]+" >/dev/null; \
    PERL5LIB=/opt/conda/perl5 perl -MPath::Tiny -MList::MoreUtils -MMoo -MJSON -MMLST::PubMLST -MMLST::Scheme -MMLST::Logger -MMLST::Requirements -e 'print q(perl-deps-ok)' | grep -F "perl-deps-ok" >/dev/null; \
    mlst --version 2>&1 | grep -Fx "mlst ${MLST_VERSION}" >/dev/null; \
    mlst --help 2>&1 | grep -F -- "--scheme" >/dev/null; \
    mlst --info > /tmp/taf-mlst-info.tsv; \
    grep -F "LOCII" /tmp/taf-mlst-info.tsv >/dev/null; \
    test "$(wc -l < /tmp/taf-mlst-info.tsv)" -gt 2; \
    rm -f /tmp/taf-mlst-info.tsv; \
    blastn -version 2>&1 | grep -F "blastn: ${BLAST_VERSION}+" >/dev/null; \
    makeblastdb -version 2>&1 | grep -F "makeblastdb: ${BLAST_VERSION}+" >/dev/null; \
    command -v any2fasta >/dev/null; \
    { any2fasta -h 2>&1 || true; } | grep -iF "any2fasta" >/dev/null; \
    command -v mlst-make_blast_db >/dev/null; \
    command -v find >/dev/null; \
    gzip --version 2>&1 | grep -F "gzip" >/dev/null; \
    unzip -v 2>&1 | grep -F "UnZip" >/dev/null; \
    bzip2 --version 2>&1 | grep -F "bzip2" >/dev/null

RUN set -eux; \
    tmp=/tmp/taf-mlst-full; \
    rm -rf "${tmp}"; \
    mkdir -p "${tmp}"; \
    cp /opt/mlst/share/testdata/fixture.fa "${tmp}/fixture.fa"; \
    cp /opt/mlst/share/testdata/fixture.expected.tsv "${tmp}/expected.tsv"; \
    scheme="$(cut -f1 "${tmp}/expected.tsv")"; \
    st="$(cut -f2 "${tmp}/expected.tsv")"; \
    mlst --quiet --scheme "${scheme}" --full "${tmp}/fixture.fa" > "${tmp}/out.tsv"; \
    test -s "${tmp}/out.tsv"; \
    awk -F '\t' -v s="${scheme}" -v st="${st}" 'NR==2 && $2==s && $3==st {ok=1} END{exit !ok}' "${tmp}/out.tsv"; \
    grep -E "PERFECT|NOVEL|OK" "${tmp}/out.tsv" >/dev/null; \
    gzip -c "${tmp}/fixture.fa" > "${tmp}/fixture.fa.gz"; \
    mlst --quiet --scheme "${scheme}" --full --csv --outfile "${tmp}/out.csv" "${tmp}/fixture.fa.gz"; \
    test -s "${tmp}/out.csv"; \
    head -n 1 "${tmp}/out.csv" | grep -F "FILE,SCHEME,ST,STATUS,SCORE,ALLELES" >/dev/null; \
    grep -F "${scheme}" "${tmp}/out.csv" >/dev/null; \
    grep -F ",${st}," "${tmp}/out.csv" >/dev/null; \
    rm -rf "${tmp}"

RUN set -eux; \
    tmp=/tmp/taf-mlst-ldd; \
    rm -f "${tmp}"; \
    for exe in blastn makeblastdb; do \
      ldd "$(command -v "${exe}")" >> "${tmp}"; \
    done; \
    if grep -F "not found" "${tmp}"; then exit 1; fi; \
    rm -f "${tmp}"

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=mlst
