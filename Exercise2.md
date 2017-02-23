Contextual data (also called "metadata") are secondary data (information) attached to primary sequence data. In simple words, it is "data about data". Contextual data describes aspects of a sequence(s) like:

1. origin of a sample and the corresponding environmental parameters
    * site characteristics (longitude, latitude, depth, altitude, temperature ...)
    * chemical parameters (pH, nitrate, phosphate ...)

2. processing of a sample resulting in sequence information
    * PCR primers
    * cloning vectors

__Why is contextual data important?__

Because only these additional data allow turning primary sequence information into sound biological knowledge. An example:
A 16S rRNA sequence deposited in the public databases annotated as "uncultured bacterium", but without any additional information (contextual data) is of limited use only. In contrast, if it was just supplemented with the sample location (latitude, longitude, time, depth) it can already be used to:
* investigate the geography of the sequence
* link the sequence with specific habitat conditions
* integrate the diversity data with functional data from (meta)genomic surveys
* supplement the sequence information with data from remote sensing surveys

## 1. Inform yourself about contextual data and standards
Go to http://gensc.org/ and have a look at the Genomic Standards Consortium organization, activities and projects 
* _Briefly describe what the following projects are about:_
    * _MIGS/MIMS_
    * _MIMARKS_
    * _EnvO_
* _What kind of additional contextual data can be included in the following sections of MIGS/MIMS/MIMARKS checklists? (hint: you have to download the checklists as an excel file and explore this file to see what kind of contextual data fields are included in each section)_ 
    * _Sequencing_
    * _Nucleic acid sequence source_
    * _Investigation_

## 2. Submitting contextual data
Visit the [submission help page](http://gensc.org/mixs/submit-mixs-metadata/) on the GSC website.
* _Which sequence databases accept sequences with MIxS contextual data_?
* _Find an example records in NCBI's BioSample database that match the following conditions:_
    * _soil metagenome_
    * _amplicon sequences from a human stool sample_


## 3. Ontologize your sample
You have extracted DNA, successfully amplified and sequenced 16S rRNA sequences from soil samples obtained from arid and hyperarid soils in the Negev Desert, Israel. Select appropriate terms on biome, environmental feature and environmental material level from the EnvO ontology to describe the environment of your samples. 

Hints: http://en.wikipedia.org/wiki/Negev and http://www.environmentontology.org/Browse-EnvO

## 4. Fill in a basic contextual data file
Now let's simulate the type of work that you have to do before submitting sequences to a database, provided that you want all the wonderful contextual data that collected to be included as well.

Go to MG-RAST's [MetaZen tool](http://metagenomics.anl.gov/mgmain.html?mgpage=metazen2). Let's imagine that you 16S rRNA amplicon sequences from a water column sample, and you've amplified the V3-V4 region. Select the correct options in the configuration window of MetaZen to customize the spreadsheet template. Using the [[excel file provided|https://github.com/pyilmaz/marmic/blob/master/sequences/course_seq.fasta]], and your imagination, fill in this template.
