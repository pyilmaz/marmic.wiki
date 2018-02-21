The command line (UNIX or Windows) version of BLAST is named BLAST+. Normally (but not today because everything is installed) you need a local BLAST+ installation, which you can download it from [here](ftp://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/LATEST/). The user manual for BLAST+ is [here](https://www.ncbi.nlm.nih.gov/books/NBK279690/) and contains instructions on installation of the command line tools. This covers all of the functionality of BLAST+. Today, we will only cover a subset of features and basic usage.

You also need a locally stored database to search against (for example you can download NR or NT from NCBI, or create your own personal sequence database). A BLAST+ database is a specially formatted multifasta file, used as "target" in BLAST sequence searches. The target database is almost always larger, and contains sequences with known annotations (i.e. if it is a protein sequence, you would have an idea of its function, or for a 16S rRNA sequence, you would know the taxonomic identity). 

## 1. Query and target database sequence files

We will download and extract fasta files that we will use in this exercise. The first file is called [marmic_aquificae_db.fasta.tar.gz](https://github.com/pyilmaz/marmic/blob/master/sequences/marmic_aquificae_db.fasta.tar.gz). This is your target database, and contains nearly full-length 16S rRNA sequences from Aquificae phylum, with known taxonomic associations. 
The second file is called [marmic_16Sseq.fasta.tar.gz](https://github.com/pyilmaz/marmic/blob/master/sequences/marmic_16Sseq.fasta.tar.gz), and these are your query sequences. They are partial sequences (less than 1200 bp), and we do not know their taxonomic affiliations.

* _Save the files to your directory and extract the archives using the following command in your terminal:_

      tar -zxvf [filename_here]
* _Have a look at your files and see if everything seems right (you’re supposed to have a multifasta files with nucleotide sequences); use the command:_

      more FILENAME
* _How many sequences are in the files? To find out, count the “>” of the header lines by typing:_

      grep -c ">" FILENAME

## 2. Make a BLAST+ database
Now you can start using BLAST+. 
* _Firstly you need to have the blast programs in your default path. To do this, type the command below:_

      export PATH=$PATH:/bioinf/software/blast+/blast+-2.2/bin

_To run the programs from the command line we need to place them in our "PATH". The path tells the computer the location of each program so that we do not have to type out the location each time._

* _Check the usage and options for the "makeblastdb" program. Remember that you can pretty much use the same type of command for all command line bioinformatics tools to get usage information and help!_

      makeblastdb -help

* _Now do the formatting of the 16S rRNA database (marmic_aquificae_db.fasta). Check with the help to see if the command given below is correct._

      makeblastdb –in FILENAME –dbtype nucl –parse_seqids -out DBNAME

_The FILENAME and DBNAME should be replaced with relevant names. The FILENAME should correspond to the target database fasta file. The DBNAME is up to you, it will be the name of the BLAST+ database that will be created._

## 3. Running BLAST+

Now you want to compare the query sequences against all the sequences in the database. After "makeblastb" command has finished running, check your working directory for newly created files, these are the BLAST+ formatted database files.

* _Check the usage and options for the "blastn" program:_

      blastn -help

* _Time for the blast search:_

      blastn -task blastn -db DBNAME -query QUERY_FILENAME –evalue 0.00001 –perc_identity 97 -out OUTPUT_FILENAME –outfmt "6 sacc qacc qstart qend sstart send qseq evalue pident bitscore"

_This command will perform a blastn search, using all the sequences in the query fasta file (marmic_16Sseq.fasta), using the Aquificae database and output the results to OUTPUT_FILENAME. The output will not be similar to the ones you see with online BLAST, as we often don't need the output alignments but want all the details of each hit (e-value, bit score, percent identity etc...) on 1 line. This is achieved by changing the output type, which is achieved with the "-outfmt" flag. There are 11 output types (listed in the help output) but we used type 6: tabular output. This gives you a line per hit with 10 columns that we specified in the command._

## 4. Post-processing the results

In order to make more sense of the output and results, you will need to retrieve additional information from the blast database.

* _First type in the following command to retrieve the subject accession numbers as a list from the output file:_
       
        cut –f 1 OUTPUT_FILENAME > sacc.txt

* _Now you will use the "blastdbcmd", which is a program used to examine contents of a BLAST+ database. In our case, we will try to retrieve the corresponding taxonomic classifications of the subject sequences:_

        blastdbcmd –db DBNAME –entry_batch sacc.txt –outfmt "%a %t" > tax.txt

* _Now we want to join the output file, and the taxonomic classification, but first we have to make a few modifications in the blast results output file, and the tax.txt file. We need to replace the “space” character in the tax.txt file with a “tab” character, in order to do this, we use the sed command:_

        sed 's/ /\t/' tax.txt > tax_repl.txt

_Then we need to sort the blast output file and the tax_repl.txt file:_
        
        sort OUTPUT_FILENAME > SORTED_OUTPUT_FILENAME.txt
        sort tax_repl.txt > sorted_tax_repl.txt

_Now finally the joining of two files:_

        join SORTED_OUTPUT_FILENAME.txt sorted_tax_repl.txt > classified_output.txt

_If you look into the new output file, you will see that each of your query sequences now has a taxonomic classification._