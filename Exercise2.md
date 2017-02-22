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

## 1. Inform yourself about contextual data and standards.
Go to http://gensc.org/ and have a look at the Genomic Standards Consortium organization, activities and projects 
* _Briefly describe what the following projects are about:_
    * _MIGS/MIMS_
    * _MIMARKS_
    * _EnvO_
 
4. 	Describe what a structured comment is 
Hints: 
http://www.ncbi.nlm.nih.gov/genbank/structuredcomment.html
http://wiki.gensc.org/index.php?title=Proposal.007:Structured_Comment 
5. 	What kind of additional contextual data can be included in the following sections of MIGS/MIMS/MIMARKS checklists? 
• 	Sequencing 
• 	Nucleic acid sequence source 
• 	Investigation 
6. 	You have extracted DNA, successfully amplified and sequenced 16S rRNA sequences from soil samples obtained from arid and hyperarid soils in the Negev Desert, Israel. Select appropriate terms on habitat, environmental 

feature and environmental material level from the EnvO ontology to describe the environment of your samples 
Hints: 
http://en.wikipedia.org/wiki/Negev
http://www.ebi.ac.uk/ontology-lookup/browse.do?ontName=ENVO 
7. 	Now some hands-on experience with metadata-rich sequences. Go to http://www.megx.net/CDinFusion/ and start a new MIMARKS submission. This web-based tool is pretty straightforward to use, and you should be able to easily go through different steps. This is exactly the process you would be going through once you have “real” sequences that you want to submit to public repositories later in your research life.
Use the fasta file with three sequences (course_seq.fasta) and the contextual data sheet (course_seq_meta.xls) to provide the required information. 
Remember to follow the syntax rules for filling in metadata values!
Once you have your sequence and metadata files, this is the process of submitting sequences to NCBI/GenBank (no need to do it in the practical):
With the output files a submission can be made with Sequin (number of sequences < 10.000) or with tbl2asn (number of sequences > 10.000) as usual. Read more about Sequin and tbl2asn: http://www.ncbi.nlm.nih.gov/Sequin/index.html.
When users prepared their sequence submission in Sequin and have imported the CD enriched FASTA file sequence , the “annotate” => “advanced table readers” > “load structured comments from table” function imports the CD into Sequin.  The locally stored *.cmt file needs to be selected for this. An example submission entry can be viewed under: http://www.ncbi.nlm.nih.gov/nuccore/JF681370.
