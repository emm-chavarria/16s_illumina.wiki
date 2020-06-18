Welcome to the 16s_illumina wiki!
Follow the next few lines and you'll be able to have wonderful insights of your research.

# Preparing a few things before we start
## Login to Stinger

`ssh username@stinger.wvstateu.edu`

## Load the necessary modules:
* [Trim Galore](https://www.bioinformatics.babraham.ac.uk/projects/trim_galore/) For quality control.
* [Cutadapt](https://cutadapt.readthedocs.io/en/stable/) For removing adapters.
* [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) For checking quality of reads.
* [Qiime](http://qiime.org)  For performing main analyses.

`module load bio/processing/trim_galore/0.4.4 bio/processing/cutadapt/1.2.1 bio/ngs/quality/FastQC/0.11.3 bio/meta/qiime_software/1.8.0 bio/alignment/usearch/6.1.544`

## If not already, install FLASH
This program will later allow us join pair-end sequences.

`mkdir ~/my_utils`

`curl http://ccb.jhu.edu/software/FLASH/FLASH-1.2.11-Linux-x86_64.tar.gz -o ~/my_utils/FLASH-1.2.11.tar.gz`

Alternatevely, you could go to [link](https://ccb.jhu.edu/software/FLASH/).

# Quality processing of your sequences
## Joining pair ends
Assuming your raw files are already in Stinger

`flash sample1_file_R1.fastq.gz sample1_file_R2.fastq.gz -o sample1`

## Filter based on quality using Trim Galore.
We're using the default settings (min. q-score 20) but different quality could be used with "-q" flag

`trim_galore --fastqc sample1.extendedFrags.fastq `

[Optional] Filtering reads by length.
Trim Galore allows filtering reads based on length. Simply add "--length" followed by the desired value.

`trim_galore --fastqc --length 350 sample1.extendedFrags.fastq`


Split fastq into fasta and qual files.

`convert_fastaqual_fastq.py -c fastq_to_fastaqual -f sample1.extendedFrags_trimmed.fastq -o sample1_split`

QIIME doesn't like ":" in your sequences. So let's reformat fasta headers to avoid trouble in the future.

`sed -i ’s/:/_/g’ sample1_split/sample1.fasta`

Add a prefix to your sequences. Use one unique prefix per sample.

`sed -i ’s/>/>sample1_/g’ sample1_split/sample1.fasta`

## Chimera checking
Change working directory

`cd sample1_split`

Download greengenes database

`curl -O http://greengenes.lbl.gov/Download/Sequence_Data/Fasta_data_files/Caporaso_Reference_OTUs/gg_otus_4feb2011.tgz`

Uncompress database

`tar -zxf gg_otus_4feb2011.tgz -C gg_otus_4feb2011/rep_set/gg_97_otus_4feb2011.fasta`

Now check for chimeras using [USEARCH](https://www.drive5.com/usearch/)

`identify_chimeric_seqs.py -i sample1_split/sample1.fasta -m usearch61 -o sample1_split/usearch61_chimera -r gg_otus_4feb2011/rep_set/gg_97_otus_4feb2011.fasta`

And extract non-chimeric sequences for further analysis

`filter_fasta.py -f sample1_split/sample1.fasta -o sample1_split/sample1_nonChimeric.fasta -s sample1_split/usearch61_chimera/chimeras.txt -n`

So far, you've processed sequences from one sample, do the same for all other samples you want to include in the analysis before proceeding.

Now that you have all your non-chimeric reads for all your samples, let's merge them in a single file

`cat sample1_split/sample1_nonChimeric.fasta sample2_split/sample2_nonChimeric.fasta sample3_split/sample3_nonChimeric.fasta > all_my_samples.fasta`

## OTU picking
Cluster your reads into OTUs 97% similar

`pick_de_novo_otus.py -i all_my_samples.fasta -o otus97`

Summarize biom table and convert it to txt for later reference

`biom summarize-table -i otus97/otu_table.biom -o otus97/otu_table_biom_summary.txt
biom convert -i otus97/otu_table.biom -o otus97/otu_table.txt -b`

## Create a mapping file
This mapping file should be prepared by you and is specific to your dataset. Name it "map.txt"
Create this in a simple text editor that saves files in linux compatible format. Avoid using "Notepad" text editor in Windows.
Here is an example of a [mapping file](http://qiime.org/_static/Examples/File_Formats/Example_Mapping_File.txt).
More information on mapping files is [here](http://qiime.org/documentation/file_formats.html#metadata-mapping-files).

Once you have your mapping file, make sure its correctly formatted

`validate_mapping _file.py -m map.txt`

## Assign taxonomy

[Optional] Before anything else, you should consider removing singletons from biom table as as they tend to contain disproportionate errors.

`filter_otus_from_otu_table.py -i otus97/otu_table.biom -o otus97/otu_table_wo_singletons.biom - n 2`

Then assign taxonomy and make stacked bar graphs

`summarize_taxa_through_plots.py -i otus97/otu_table.biom -o otus97/taxa_summary -m map.txt`


## Alpha diversity
In your preferred text editor make a file "alpha_params.txt" with the following contents:

`# Alpha diversity parameters
alpha_diversity:metrics	ACE, berger_parker_d, brillouin_d, chao1, chao1_confidence, dominance, doubles, enspie, equitability, esty_ci, fisher_alpha, gini_index, goods_coverage, heip_e, kempton_taylor_q, margalef, mcintosh_d, mcintosh_e, menhinick, michaelis_menten_fit, observed_species, osd, simpson_reciprocal, robbins, shannon, simpson, simpson_e, singles, strong, PD_whole_tree`

Then run:

`alpha_rarefaction.py -i otus97/otu_table.biom -m map.txt -o alpha_diversity -p alpha_params.txt -t otus97/rep_set.tre`

All alpha diversity parameters are in directory output. Replot in your favorite program.

## Beta diversity
Normalize biom table by randomly subsampling to the lowest number of sequences in “otus97/otu_table_biom_summary.txt”. Modify "-d" as needed.

`single_rarefaction.py -i otus97/otu_table.biom -d 146 -o otus97/otu_table_e146.biom`

Obtain Weighted and Unweighted UniFrac. Use "-s" to see all metrics available.

`beta_diversity.py -i otus97/otu_table.biom -o otus97/bdiversity_even146 -t otus97/rep_set.tre`

Calculate principal coordinate analysis (PCoA) of UniFac results

`principal_coordinates.py -i otus97/bdiversity_even146/unweighted_unifrac.txt -o otus97/bdiversity_even146/unweighted_unifrac_PCoA.txt`

`principal_coordinates.py -i otus97/bdiversity_even146/weighted_unifrac.txt -o otus97/bdiversity_even146/weighted_unifrac_PCoA.txt`

Done, replot Unifracs using your favorite program.