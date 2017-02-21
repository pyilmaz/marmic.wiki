In this exercise we will focus on getting together information on the archaeon “_Cenarchaeum symbiosum_” (Csymb) from a variety of biological data resources, because we have a project starting on Csymb proteomics. As good scientists, we first want to know who Csymb is, who is it related to, where does it live, what does it do, does it have its genome sequenced etc… The resources we will use range from primary sequence databases, to microbial nomenclatural resources; therefore, at the end of this exercise you should have a good idea of where to get taxonomic, phylogenetic, DNA/protein sequence, metabolic, and genomic data.
## 1. Who is Cenarchaeum symbiosum?
In the first part of the exercise we will gather information on our archaeon’s identity, relatives, and general phenotype, growth characteristics etc…
Start browsing the “List of Prokaryotic Species with Standing in Nomenclature” (LPSN) website at:  

http://www.bacterio.cict.fr

This is an excellent hand-made resource for all your needs in cultured bacterial and archaeal species; current name, original publication, or classification.
Search this website to answer the following questions:
* _Full taxonomic classification of Csymb (domain, phylum, class…)_
* _What does the term “without standing in nomenclature” mean? Does Csymb have standing in nomenclature?_
* _Where was the sample that the scientists isolated Csymb obtained?_
* _What is the hypothesized temperature adaptation of Csymb?_
* _What are the isolation sources for relatives (from a sequence identity perspective) of Csymb?_
* _Has the classification of Csymb change from what is proposed in the original publication?_
* _What is the INSDC sequence accession number of the 16S rRNA sequence from Csymb? (hint: the accession number should be the one in the original publication)_

## 2. Who are the relatives of Csymb?
If you have the INSDC sequence accession number, it is time to move to sequence-centric resources. We’ll start with a secondary database, SILVA ribosomal RNA database, and try to get some data on relatives of Csymb. Go to:

http://www.arb-silva.de

Here, use the search page to find the sequence information that SILVA provides on Csymb, and try to answer the following questions:
* _What is the sequence quality according to SILVA?_
* _Is this sequence likely to be a chimera (hint: check the definition of chimeric sequences and the pintail program)?_
* _What is the sequence length?_  

Once you are done with the above questions, follow the link to ENA and download the Csymb sequence in FASTA format. We will now use the “search” function of the “SINA” online aligner on SILVA website to retrieve sequences related to Csymb sequence. Find the aligner page, upload the FASTA sequence that you downloaded from ENA, and set the following parameters for the aligner:
* Check the box “search and classify”
* Set “min identity with query sequence” to 0.85
* Set “number of neighbours to query sequence” to 50
* Under “advanced alignment parameters” check the option saying “Archaea” under the “Variability profile” menu
* Under “advanced search and classification parameters” change the “Ref NR” selection to “Ref”

Run the aligner and once finished, “add the neighbours to the cart”. Now find the “show cart” option and start searching in your cart.

* _How many of the neighbours sequences originate from “cultured” organisms/named organisms (hint: you need to look at the "strain" field, see the [FAQs](https://www.arb-silva.de/documentation/faqs) for an explanation of strain field flags)?_
* _Are there any rRNA sequences from genomes among these (hint: use strain field in search, or check the accession number)? If you find one, note this down._

Once you are done with answering these questions, download your cart sequences in ARB file format. Normally, the next step would be to construct a phylogenetic tree with your sequence of interest and the neighbouring sequences. Unfortunately, we will not have time for this. However, it is encouraged to use the [Tree Viewer](http://treeviewer.mpi-bremen.de/tree_viewer_public) and explore and find sequences you found via sequence search in the tree.

## 3. Where does Cenarchaeum symbiosum live?
Now we will try to see where Csymb lives (or the relatives of it). We will first visit a database called MG-RAST:

http://metagenomics.anl.gov

Again, have a browse around; try to figure out what MG-RAST is all about and what it does. Once you are done, go to the [search page](http://metagenomics.anl.gov/mgmain.html?mgpage=search&search=), and do a search on organism name, with the condition that it “equals to” “Cenarchaeum symbiosum”.
* _What types of data can you find in MG-RAST?_
* _How many metagenomes did you find that contain Csymb (or Csymb associated sequences)?_
* _Did you find Csymb in environments other than the marine environment?_

Now, we'd like to filter the search results. Using the "Refine Search" box, search for projects where the PI lastname is "Delong".
* _How many metagenomes did you find with filtered search?_
* _Which environments are these metagenomes coming from?_

Let's explore one of the metagenomes a little further, go to the metagenome overview page for the study of your choice, and note the following information:
* _Sequence count before and after quality control (QC)_
* _Percentage of annotated and unknown proteins_
* _Latitude and longitude where the sample was collected_
* _Number of Csymb associated reads (hint: you need to download the genus level taxonomic hit table, and find Csymb in this file)_






