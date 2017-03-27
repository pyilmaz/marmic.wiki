This is an easy and short exercise designed to accompany lectures 4 and 5 (patterns, profiles, and motifs).
* _Why is the detection of sequence motifs an important tool in sequence analysis?_
* _Which ways of representing “sequence motifs” do you know?_
* _Go to NCBI and search for the sequences with the accession numbers AAM63382 and ABX10674. Display the sequences in fasta format and save them as regulator.fasta and sulfatase.fasta, respectively. Then, go to EXPASY and link to the PROSITE database. Use the tool ScanProsite to check the sequences just retrieved._
     * _How many motifs do you find for each of the sequences?_
     * _What are the Prosite accession numbers of these motifs and are all of the motifs of the same type?_
     * _Look at the Prosite documentation for the patterns. How well does that pattern find members of the protein family?
 Can you “trust” the discriminatory power of the patterns or do they find also a lot of false positives (i.e. proteins not belonging to this family as known from experimental results)?_
     * _Uncheck the box “exclude patterns with a high probability of occurrence” below the scanprosite box and repeat one of the searches above_
     * _Describe the pattern for the myristoylation (“Myristyl”) site in words:_
     
                 G-{EDRKHPFYW}-x(2)-[STAGCN]-{P}   (G is the N-myristoylation site) 

* _Infer a possible sequence pattern from the following sequences and express it in Prosite syntax. Connect single positions with "-". In cases with more than two-times ambiguity use "x"._

      APRQGGKT
      GRSAAGKT
      GSAGTGKS
      AQLTRGKT

      * _How many proteins containing your pattern do you find in SwissProt for Planctomycetes? (Use the box on the right site of the ScanProsite website at EXPASY Prosite)_ 

* _How do profiles differ from patterns?_
* _Go to EBI and link to Interpro. What is special about the Interpro database compared to protein classification databases such as Prosite and Pfam?_
* _Do a search in Interpro (go to InterProScan along the left panel) with the sulfatase.fasta and compare the result you get with that in exercise 3_
* _Given: three regular expressions 
   
      R1={a} 
      R2={G,C} 
      R3={t} 
_From these regular expressions, infer a valid string for the regular expressions C and D:_ 

      C=R2*⊗(R2⋃R3)⊗R3⨂R1  
      D=R1*⊗(R2⋃R3)⊗(R1⋃R2⋃R3)*⨂R3*  

_Remember definitions from the lecture: R is called a regular expression, if R is:_
	
      * _a symbol s from the alphabet Σ_
      * _the empty string ε_
      * _the empty language Ø_
      * _the union R1⋃R2_
      * _the concatenation R1⊗R2_
      * _the repetition R1*_