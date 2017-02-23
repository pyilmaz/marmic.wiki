
URLs: 
NCBI http://www.ncbi.nlm.nih.gov/ 
EXPASY http://www.expasy.org/ 
EBI http://www.ebi.ac.uk/interpro/index.html 

1. 	Why is the detection of sequence motifs an important tool in sequence analysis? 
2. Which ways of representing “sequence motifs” do you know? 
3. Go to NCBI and search for the sequences with the accession numbers AAM63382 and ABX10674, respectively. Display the sequences in fasta format and save them as regulator.fasta and sulfatase.fasta. 
	a. 	Go to EXPASY and link to the PROSITE database. Use the tool ScanProsite to check the sequences just retrieved. 
	b. 	How many motifs do you find for each of the sequences? 
	c. 	What are the Prosite accession numbers of these motifs and are all of the motifs of the same type? 
Look at the Prosite documentation for the patterns. How well does that pattern find members of the protein family? Can you “trust” the discriminatory power of the patterns or do they find also a lot of false 

positives (i.e. proteins not belonging to this family as known from experimental results)? 
	d. 	Uncheck the box “exclude patterns with a high probability of occurrence” below the scanprosite box and repeat one of the searches above. 
	e. 	Describe the pattern for the myristoylation (“Myristyl”) site in words: 
G-{EDRKHPFYW}-x(2)-[STAGCN]-{P}   (G is the N-myristoylation site) 
4. 	Infer a possible sequence pattern from the following sequences and express it in Prosite syntax. Connect single positions with “-“. In cases with more than 2-times ambiguity use ‘x’.
 
	a. 	How many proteins containing your pattern do you find in SwissProt for Planctomycetes? (Use the box on the right site of the ScanProsite website at EXPASY Prosite). 
5. 	How do profiles differ from patterns? 
6. 	Go to EBI and link to Interpro. What is special about the Interpro database compared to protein classification databases such as Prosite and 

Pfam? 
7. 	Do a search in Interpro (go to InterProScan along the left panel) with the sulfatase.fasta and compare the result you get with that in exercise 3
8. 	Given: three regular expressions 
R1={a} 
R2={G,C} 
R3={t} 
From these regular expressions, infer a valid string for the regular expressions C and D: 
C=R2*⊗(R2⋃R3)⊗R3⨂R1  
D=R1*⊗(R2⋃R3)⊗(R1⋃R2⋃R3)*⨂R3*  
Remember definitions from the lecture: R is called a regular expression, if R is :
	• a symbol s from the alphabet Σ 
	• the empty string ε 
	• the empty language Ø 
	• the union R1⋃R2 
	• the concatenation R1⊗R2 
	• the repetition R1* 
