Because we have access to the cluster, we can run multiple jobs at once. In order to do this, we need to write a script that submits multiple jobs automatically for us:

    #!/bin/bash -l
    samples=( 55.fastq 56.fastq 57.fastq )

    for i in "${samples[@]}"
    do
        sbatch -p bigmemh idba_assemble.sh $i adapters.fasta
    done

This script will submit multiple assembly jobs at once.