Normally (but not today because everything is installed) you need a local BLAST installation, as well as locally stored databases to search against (for example you can download NR or NT from NCBI, or create your own personal sequence database)

What is a sequence database? specially formatted multifasta file, used as "target" in BLAST sequence searches. The target database is almost always larger, and contains sequences with known annotations (i.e. if it is a protein sequence, you would have an idea of its function, or for a 16S rRNA sequence, you would know the taxonomic identity). 

1. 	You want to format a 16S rRNA database
•	Find the files ‘marmic_aquificae_db.fasta.tar.gz’ (database) and ‘marmic_16Sseq.fasta.tar.gz’ (query) under:
CMS/marmic_general/MSc/Class_of_2014/Practical_Courses/Bioinformatics/
•	Save the files to your directory and extract the archives using the following command in your terminal:
tar -zxvf [filename_here]
2. 	Have a look at your files and see if everything seems right (you’re supposed to have a multifasta files with nucleotide sequences); use the command: 
more [filename_here]
How many sequences are in the files? To find out, count the “>” of the header lines by typing
grep -c “>” [filename_here] 
3. 	Now you can start using the command line blast. Firstly you need to have the blast programs in your default path. To do this, type the command below:
export PATH=$PATH: /bioinf/software/blast+/blast+-2.2/bin
	a.	 Check the usage and options for the ‘makeblastdb’ program
makeblastdb -help
b.	 Now do the formatting of the 16S rRNA database (marmic_aquificae_db). Check with the help to see if the command given below is correct.
makeblastdb –in [filename_here] –dbtype nucl –parse_seqids -out [databasename_here] -title “[title_here]”
4. 	Now you want to compare the query sequences against all the sequences in the database
a. 	 Type blastn -help to see the syntax and options of blastn program
b. 	Now time for the blast search
blastn -task blastn -db [databasename_here] -query [queryfilename_here] –evalue 0.00001 –perc_identity 97 -out [outputfilename_here] –outfmt “6 sacc qacc qstart qend sstart send qseq evalue pident bitscore”
When the process is finished you are notified and can look at the output file to check the results.
5. 	In order to make more sense of the output and results, you will need to retrieve additional information from the blast database.
First type in the following command to retrieve the subject accession numbers as a list from the output file.
cut –f 1 [outputfilename_here] > sacc.txt
Now you will use the blastdbcmd, which is a program used to examine contents of a blast database. In our case, we will try to retrieve the corresponding taxonomic classifications of the subject sequences.
blastdbcmd –db [databasename_here] –entry_batch [sacc.txt] –outfmt “%a %t ” > tax.txt
Now we want to join the output file, and the taxonomic classification, but first we have to make a few modifications in the blast results out file, and the tax.txt file:
We need to replace the “space” character in the tax.txt file with a “tab” character, in order to do this, we use the sed command:
sed ‘s/ /\t/’ tax.txt > tax_repl.txt
Then we need to sort the blast output file and the tax_repl.txt file:
sort [blastoutput_filename] > sorted_file.txt
sort tax_repl.txt > tax_repl_sort.txt
Now finally the joining of two files:
join [sorted_file_name_here] tax_repl_sort.txt > classified_out.txt
If you look into the new output file, you will see that each of your query sequences now has a taxonomic classification.