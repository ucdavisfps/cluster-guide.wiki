Because we have access to the cluster, we can run multiple jobs at once. In order to do this, we need to write a script that submits multiple jobs automatically for us:

    #!/bin/bash -l
    samples=( /group/fps/data/55.fastq /group/fps/data/56.fastq /group/fps/data/57.fastq )

    for i in "${samples[@]}"
    do
        sbatch -p bigmemm idba_assemble.sh $i adapters.fasta
    done

This script can be saved in your home directory (probably in a directory called `scripts`). This script will submit multiple assembly jobs at once.