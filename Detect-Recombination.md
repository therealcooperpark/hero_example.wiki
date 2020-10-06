## Step 3 - Detect Recombination

Pre-made files for this step can be found in `hero_example/fastGEAR`

Now that we have a FASTA file for each gene family, we can use those files to look for recombination using [fastGEAR](https://users.ics.aalto.fi/~pemartti/fastGEAR/fastGEAR_manual.pdf). fastGEAR is the only tool for detecting recombination that is currently supported by HERO.

Before we can detect recombination, we need to make sure that each gene's fastGEAR run can be comparable. Unfortunately, the sequence headers in Roary's gene alignment files are not easily comparable since they are specific to the protein. To solve this, HERO is packaged with a preliminary tool called `Sidekick` which can use the original GFF files provided to Roary to convert the gene alignment headers to the original genome names and then run fastGEAR on each renamed gene alignment. 

In this example, the renamed files can be found in `hero_example/fastGEAR/sidekick_genes` and the fastGEAR run for each gene can be found in `hero_example/fastGEAR/fastgear_genes`. 

These files were generated using the following command from the `hero_example` directory:

`sidekick.py fastGEAR/gff_table --alns roary/pan_genome_sequences --fastgear --output fastGEAR/sidekick_genes --fgout fastGEAR/fastgear_genes`

**NOTE:** This is a computationally intensive step. It is highly recommended to add the option `--cpus X` to the command to improve the speed if your computer can handle it.
