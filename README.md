# update_blastdb

## Description

Scripts for creating and updating blast database locally

## Author:

Nanjiang Shu
Senior researcher and system developers at NBIS

Email: nanjiang.shu@scilifelab.se


## Requirements

`wget`, `curl`, `gzip` and `makeblastdb` from BLAST+ (2.6.0 or newer) in
`PATH`. On Ubuntu/Debian: `apt install ncbi-blast+`.

With BLAST+ 2.8 or newer the databases are written in BLAST database
format version 4 in 1 GB volumes, as BLAST+ 2.6.0 did, which legacy
`blastpgp` and older BLAST+ can read. Set `BLASTDB_VERSION=5` for the newer
format. A database is only rebuilt when the remote FASTA file has changed:
to change the format of an existing database, delete its FASTA file (e.g.
`<PATH-OF-BLASTDB>/swissprot`) first. Tested with BLAST+ 2.16.0 and
swissprot.

## Usage

create the blastdb for swissprot

    bash update_blastdb.sh swissprot  <PATH-OF-BLASTDB>


create the blastdb for NCBI nr database

    bash update_blastdb.sh nr <PATH-OF-BLASTDB>

create the blastdb for the UniProt uniref90 database

    bash update_blastdb.sh uniref90 <PATH-OF-BLASTDB>



