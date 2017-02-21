Normally (but not today because everything is installed) you need a local BLAST installation, as well as locally stored databases to search against (download weekly updates from NCBI: nr, nt, or your own personal sequence databases)
Sequence database: specially formatted multifasta file of sequences. Remember multifasta format: (in this example: nucleotide sequences; can be also protein sequences!):
1. 	You want to format a 16S rRNA database
•	Find the files ‘marmic_aquificae_db.fasta.tar.gz’ (database) and ‘marmic_16Sseq.fasta.tar.gz’ (query) under:
CMS/marmic_general/MSc/Class_of_2014/Practical_Courses/Bioinformatics/
•	Save the files to your directory and extract the archives using the following command in your terminal:   
 
    tar -zxvf [filename_here]
    more [filename_here]