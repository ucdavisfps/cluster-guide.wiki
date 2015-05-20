This page is a guide/walkthrough that shows you how to analyze data using the scripts on the cluster. It is meant to take you from the beginning (downloading data) to the end (looking at summaries of the data).

#1. Downloading data

More info: https://github.com/ucdavisfps/cluster-guide/wiki/Downloading-data

In order to download data to farm, we have set up a WinSCP connection from Maher's computer to farm. To get data onto farm, you just need to drag and drop it into new folder. When creating the new folder, you must ensure that all users can read from the new folder to prevent permissions issues.

You can also use `wget` or `curl` to download data from the web. More info is in the link above.

#2. Do the analysis.

Each new analysis should be in a new directory. First create a new directory:

    $ mkdir test-analysis

Great! Now go into that new directory:

    $ cd test-analysis

We have created a script called `do_pipeline.sh` which will carry out all the analysis steps needed, including adapter trimming, quality trimming, assembly, blast, and summarizing the results. This script takes two arguments, 

1. the sample filename (e.g. `/group/mahergrp/data/grape/55_ACAGTG_L001_R1_001.fastq.gz`) and 
2. the adapters to trim (e.g. `/group/mahergrp/resources/total_nucleic_acid_adapters.fasta`).

You can execute this script directly in the following way:

    $ sbatch -p bigmemm do_pipeline.sh /group/mahergrp/data/grape/55_ACAGTG_L001_R1_001.fastq.gz /group/mahergrp/resources/total_nucleic_acid_adapters.fasta

which will run the analysis on the `bigmemm` partition of farm. Usually, however you want to run the analysis on multiple samples. In order to accomplish this, you need to write a very simple bash script. This script can be called `analysis.sh` or something similar. The idea is to run `do_pipeline.sh` on all the samples you wish to run the pipeline on. Here is an example/template:

First open the file editor:

    $ nano analysis.sh

analysis.sh:
    
    #!/bin/bash
    set -u
    DATA_PREFIX="/group/mahergrp/data/grape/"
    ADAPTERS="/group/mahergrp/resources/total_nucleic_acid_adapters.fasta"
    for sample in "${DATA_PREFIX}*.fastq.gz"; do
        sbatch -p bigmemm do_pipeline.sh $sample $ADAPTERS
    done

This script will run the pipeline on all `.fastq.gz` files in the `/group/mahergrp/data/grape/` directory and output the results in whatever directory you are currently in when you start the script. In order to customize this script, all you need to do is change the `DATA_PREFIX` variable to be wherever your data is. For example, if my data is in `/group/mahergrp/data/pistachio/dsRNA`, I just need to change `DATA_PREFIX` to:

    DATA_PREFIX="/group/mahergrp/data/pistachio/dsRNA"

and run the same script. Note that if the adapters are different, you will also need to change the path to the adapters. 

Finally, you need to execute the script. This is the easiest part. Just type in:

    $ bash analysis.sh
The script will be run and it will submit 1 job per sample to the cluster.