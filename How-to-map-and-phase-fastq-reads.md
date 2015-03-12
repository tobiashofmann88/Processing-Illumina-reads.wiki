# An automated pipeline for fq-file processing
Author: Tobias Hofmann (tobiashofmann@gmx.net)  

## Introduction
With the here presented, automated pipeline you can process quality and adapter trimmed reads (fq-format) and map them against provided references (fasta-format). The process is automated so that you can run multiple fastq-files (from different samples) against multiple loci/references (fasta-format-input). A bam file is created (+indexfile) for each locus for each input sample which then is phased with samtools. Using samtools mpileup, this script creates a consensus sequence for each locus, separately for each phased allele and the unphased bam-file. These consensus sequences are stored in fasta format and copied into project/summary_results).

## Installation
First, download exe.sh and map_and_phase.sh from this GitHub account.
You also need to have CLC-AssemblyCell (clc-assembly-cell-4.3.0-linux_64), samtools (samtools-0.1.19) and picard-tools (picard-tools-1.97) installed and you might also need to download and install the rpl ([link here](downloads.laffeycomputer.com/current_builds/rpl-1.3.0b3-mac-osX.tar.gz)) function.

Then create a project folder, containing a folder named "data" which contains the two scripts:

`project/`  
	`---data/`  
		`------exe.sh`  
		`------map_and_phase.sh`  
	
## Setting up your data
Now load your trimmed reads into the data folder, each set of trimmed reads in a separate folder, named with the sample name/ID. The trimmed reads should be named as in this example: species1-READ1.fq species1-READ2.fq
Next, copy your reference.fasta files into the data folder (you can run multiple references at the same time).
The final file structure should look like this:

`project/`  
	`---data/`  
		`------species1/`  
			`---------species1-READ1.fq	species1-READ2.fq`  
		`------species2/`  
			`---------species2-READ1.fq	species2-READ2.fq`  
		`------exe.sh`  
		`------map_and_phase.sh`  
		`------reference_gene_a.fasta`  
		`------reference_gene_b.fasta`  
		`------reference_gene_c.fasta`  


When everything is in place run exe.sh (enter the folder data/ and type `sh exe.sh`)

