## Step 1 - Get the genomes

Pre-made files for this step can be found in `hero_example/genomes`

This example utilizes a 2013 dataset of 616 _Streptococcus pneumoniae_ whole-genomes obtained from this paper by Croucher et al: [https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3725542/](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3725542/). Accession IDs for each genome can be found in its Supplementary Material 2.

### Step 1a - Download the genomes
Download the genome reads from NCBI, then assemble them using your preferred method. The GFF files provided here (see `hero_example/genomes/`) were created by using [Spades](https://github.com/ablab/spades) and default parameters.

### Step 1b - Annotate the genomes
Here we'll use [Prokka](https://github.com/tseemann/prokka) to annotate the genes of the genomes. Again, we'll do this with default parameters. This will give us the GFF files found in `hero_example/genomes/`.
