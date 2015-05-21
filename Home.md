# Foundation Plant Services Cluster Guide

by Arun Durvasula with help from the [Ross-Ibarra lab](https://github.com/RILAB/lab-docs/wiki)

Welcome to the FPS cluster usage guide! Please read this document fully before working on the cluster.

If you are analyzing data, please see this page for a walkthrough: https://github.com/ucdavisfps/cluster-guide/wiki/How-to-analyze-data

The scripts are backed up here: https://github.com/ucdavisfps/scripts
## Setting up an account
In order to set up an account on the cluster, you will need to 1) be able to use SSH on your computer and 2) register an account with your KERBEROS username here: https://wiki.cse.ucdavis.edu/cgi-bin/index2.pl

### Windows
In order to set up SSH on Windows, you will need to install Putty: http://www.putty.org
 
You will also need to generate a public and private key so that you can log in to the cluster. In order to do this, please follow this guide: http://www.ualberta.ca/CNS/RESEARCH/LinuxClusters/pka-putty.html


### Mac
To set up ssh on your Mac, follow these instructions:

1. Generate your key with `ssh-keygen`. Be sure to use a passphrase.

        $ ssh-keygen -b 2048
        Generating public/private rsa key pair.
        Enter file in which to save the key (/Users/username/.ssh/id_rsa):
        Enter passphrase (empty for no passphrase):
        Enter same passphrase again:
        Your identification has been saved in /Users/username/.ssh/id_rsa.
        Your public key has been saved in /Users/username/.ssh/id_rsa.pub.
        The key fingerprint is:
        e1:1e:3d:01:e1:a3:ed:2b:6b:fe:c1:8e:73:7f:1f:f0 
        The key's randomart image is:
        +--[ RSA 2048]----+
        |.o... ...        |
        |  .  .   o       |
        | .     *         |
        |  .  o +         |
        | .   S .         |
        |  o   E          |
        |   +     .       |
        |oo+..  . .       |
        |+=oo... o.       |
        +-----------------+

**WARNING:** There are two keys generated: private and public. The
  public key is sent to the Farm (or any other servers you have access
  to) and the private key stays where it is. **Never share or transfer
  your private key -- key it safe and private**, Any computer with
  your private key can log in to your account. Treat your private key
  like a password.

2. Your keys are located in the `~/.ssh/` directory:

        /Users/<username>/.ssh

Your public key is in a file called `id_rsa.pub`. 

3. Attach `id_rsa.pub` to the [application form](http://wiki.cse.ucdavis.edu/cgi-bin/index2.pl) for an account.

### Linux
Same as Mac.

## Logging in
Now that you have your account set up, you need to log in. If you are using Putty on Windows, you will need to follow this guide: https://www.howtoforge.com/ssh_key_based_logins_putty

The host name for the cluster is `agri.cse.ucdavis.edu`

On Mac or Linux, you can log in using the ssh command in the terminal:

`ssh <username>@agri.cse.ucdavis.edu`

## General cluster notes

### Filenames
Never *ever* use spaces in your filenames. Linux uses spaces to delimit arguments in many programs and will break if there is a space in a filename. In order to avoid this, please use the _ (underscore) character instead of spaces.

### Directory structure
The cluster is a linux computer, which has a standard hierarchy of folders. Each user gets a home directory, located at `/home/<username>`. We also have a group directory, located at `/group/mahergrp` which everyone has access to. Because we want everyone to be able to access the data files and run analyses on them, we will store all data and results in `/group/mahergrp`. However, because everyone will have access to these files, you have to be very careful when removing or modifying files because other people may be using them. Please check with other members of the lab before removing/modifying files.

- `/group/mahergrp/software`: this directory contains the exectuable programs that we will use. This directory only contains software that isn't installed on a system-wide basis.
- `/group/mahergrp/data`: this directory contains all the data that we will be using.
- `/group/mahergrp/scripts`: this directory contains the scripts we will use to run our anaylses. This directory should be backed up with git and should be on Github.
- `/group/mahergrp/resources`: this directory contains useful files like adapter sequences.

#### Scripts

Here is a list of the scripts that are in the `/group/mahergrp/scripts` folder:

- `idba_assemble.sh <file.fastq.gz>`: this script submits a job that uses IDBA_UD to assemble sequences
- `blast.sh <contigs.fa>` : this script submits a job that runs blast on a list of contigs.


### Removing temporary files
Assembly creates a lot of temporary files that we do not need after the assembly is run. Please remove the temporary files after the assembly has finished to save disk space. For IDBA_UD assemblies, there is a script called `clean_idba.sh` to do this.



## fps-init.sh
[need to write this] -Arun

Run this script to set up your environment and install the necessary software.

- install R packages
- add `/group/mahergrp/software` to path


## Running analyses

In order to run analyses, we will need to submit jobs to the cluster queueing system. The cluster uses a program called slurm to manage its queue. In order to submit jobs to slurm, you will need to write a slurm script. The following example will walk you through how to do that:

*Note: most tasks you need to do will already have a script written for them. This information is useful if you need to write a new script.*

### An Example Slurm Batch Script Header

We wrap our jobs in little batch scripts, which is nice because these
also help make steps reproducible. We'll see how to write batch
scripts for Slurm in the next section, but suppose we had one written
called `steve.sh`. To keep your directory organized, I usually
keep a `scripts/` directory (or even `slurm-scripts/` if you have lots
of other little scripts). 

I like to organize each of my projects in their own directory in a
general `~/projects/` directory. In each project directory, I make a
directory called `slurm-log` for Slurm's logs. Tip: use these logs, as
these are **very** helpful in debugging. I separate them from my
project because they fill up directories rather quickly.

Let's look at an example batch script header for a job called `steve`
(which is run with script `steve.sh`) that's in a project directory
named `your-cool-project` (you're going to change these parts).

	#!/bin/bash -l
	#SBATCH -D /home/vince251/projects/your-cool-project/
	#SBATCH -o /home/vince251/projects/your-cool-project/slurm-log/steve-stdout-%j.txt
	#SBATCH -e /home/vince251/projects/your-cool-project/slurm-log/steve-stderr-%j.txt
	#SBATCH -J steve
	set -e
	set -u

    # insert your script here

 - `-D` sets your project directory.
 - `-o` sets where standard output (of your batch script) goes.
 - `-e` sets where standard error (of your batch script) goes.
 - `-J` sets the job name.

Note that the programs in your batch script can redirect their output
however they like — something you will like want to do. This is the
standard output and standard error of the batch script itself.

Also note that these directories must already be made — Slurm will not
create them if they don't exist. If they don't exist, `sbatch` will
not work and die silently (since there's no place to write standard
error). If you keep trying something and it doesn't log the error,
make sure all these directories exist.

As mentioned, the jobname is how you distinguish your jobs in
`squeue`. If we ran this, we'd see "steve" in the JOBS column.

### An example script

Try running this test script:

    #!/bin/bash -l
    #SBATCH -D /home/USERNAME
    #SBATCH -J bob
    #SBATCH -o /home/USERNAME/out-%j.txt
    #SBATCH -e /home/USERNAME/error-%j.txt
    #SBATCH --array=1-9

    bob=( 1 1 1 2 2 2 3 3 3 )
    sue=( 1 2 3 1 2 3 1 2 3 )

    block=${bob[$SLURM_ARRAY_TASK_ID]}
    min=${sue[$SLURM_ARRAY_TASK_ID]}

    echo "$block is $min" 

Make sure you switch your user name for USERNAME.  You should see a bunch of files named "error" and "out" show up in your home directory.  Try launching this using `sbatch -p bigmem` and `sbatch -p serial` to make sure you have access to both queues.