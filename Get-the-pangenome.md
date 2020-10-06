## Step 2 - Get the pangenome

Pre-made results for this step can be found in `hero_example/roary`

The pangenome (i.e., the totality of all unique gene families in a population), is an important piece of this workflow. Our process of detecting recombination will work best when done iteratively on individual gene families. Therefore, identifying the pangenome will subsequently sort each gene family out for us. To identify the pangenome in this example we will use [Roary](https://github.com/sanger-pathogens/Roary).

Roary has a lot of customizable options. The most important for us is the `-z` option which will keep intermediate files for us, including a directory called `pan_genome_sequences` which contains an aligned FASTA file for every gene family in the pangenome. These files will be used in the next step.

To get these files yourself, use the following command:
`roary -e -n -z -v -f roary_results hero_example/genomes/*.gff`

A description of the options we added:

`-e, -n`            - Will generate a core genome alignment with MAFFT. Not required for the tutorial, but useful for future analyses if desired.

`-z`                - Keeps the `pan_genome_sequences` folder discussed above.

`-v`                - verbose output. Useful for diagnosing a failed run.

`-f roary_results`  - Designates the output folder. Here the output folder will be `roary_results`

**NOTE:** If your computer can support it, it is **highly** recommended to add the `-p X` argument to increase the number of threads used where `X` is the number of threads.