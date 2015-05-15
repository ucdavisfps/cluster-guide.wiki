In order to run Blast, make sure you have the `.ncbirc` file in your home directory and that it contains the following information:

    [NCBI]
    Data=/group/mahergrp/software/blast-2.2.24/data

    [BLAST]
    BLASTDB=/group/mahergrp/data/refseq
    BLASTMAT=/group/mahergrp/software/blast-2.2.24/data

    [mpiBLAST]
    Shared=/group/mahergrp/data/refseq
    Local=/group/mahergrp/data/refseq

Also add the `mpiblast.sh` script to your path:

    PATH=$PATH:/group/mahergrp/scripts/
    export PATH

Then run blast on your files with: `mpiblast.sh contig.fa`