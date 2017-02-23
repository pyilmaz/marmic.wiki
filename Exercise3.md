Sequence alignment is the procedure of comparing two (pair-wise alignment) or more (multiple sequence alignment) sequences by searching for a series of individual characters or character patterns that are in the same order in the sequences. Two sequences are aligned by writing them across a page in two rows. Identical or similar characters are placed in the same column, and nonidentical characters can either be placed in the same column as a mismatch or opposite a gap in the other sequence.

In an optimal alignment, nonidentical characters and gaps are placed to bring as many identical or similar characters as possible into vertical register. Sequences that can be readily aligned in this manner are said to be similar.

There are two types of sequence alignment, global and local. In global alignment, an attempt is made to align the entire sequence, using as many characters as possible, up to both ends of each sequence. Sequences that are quite similar and approximately the same length are suitable candidates for global alignment. In local alignment, stretches of sequence with the highest density of matches are aligned, thus generating one or more islands of matches or subalignments in the aligned sequences. Local alignments are more suitable for aligning sequences that are similar along some of their lengths but dissimilar in others, sequences that differ in length, or sequences that share a conserved region or domain.

Dynamic programming is a computational method that is used to align two protein or nucleic acid sequences. The method compares every pair of characters in the two sequences and generates an alignment. This alignment will include matched and mismatched characters and gaps in the two sequences that are positioned so that the number of matches between identical or related characters is the maximum possible. The dynamic programming algorithm provides a reliable computational method for aligning DNA and protein sequences. The method has been proven mathematically to produce the best or optimal alignment between two sequences under a given set of match conditions.

## 1. Basic concepts
* _Why do we need to do sequence comparisons?_
* _What do you need for an assessment of how similar 2 sequences are to each other?_
* _“Align” the following symbol sequences by hand, i.e. position identical letters vertically to each other and connect them by a vertical line. Represent gaps (insertions, deletions) by "-"_

D A R L I N G

A I R L I N E

* _Which edit-operations do you know?_
* _What is the unit cost model?_
* _Calculate identity and edit-distance of the sequences in question 3_
* _Now, calculate the identity score of your alignment in question 3_
* _Calculate the similarity score according to the BLOSUM62 substitution matrix (see [here](https://github.com/pyilmaz/marmic/blob/master/graphics/Slide6.jpg) for BLOSUM62) for the following alignment_

<img src="https://github.com/pyilmaz/marmic/blob/master/graphics/Slide1.jpg" width="120" align="middle">

## 2. Alignments using matrices
* _Construct a “dotplot” for the following 2 sequences, i.e. for identical symbols, mark the respective square by a diagonal: What does the alignment look like? (is more than one alignment possible?)_

<img src="https://github.com/pyilmaz/marmic/blob/master/graphics/Slide2.jpg" width="800" align="middle">
	
* _What is “Dynamic Programming” (DP)?_

* _Calculate the Dynamic Programming-Matrix for a global alignment (Needleman-Wunsch algorithm) and infer the optimal global alignment(s) for the given sequences_

_Use the following scoring:_

    s(a,a) = 1

    s(a,b) = -1

    s(a,-) = s(-,a) = -1 

<img src="https://github.com/pyilmaz/marmic/blob/master/graphics/Slide3.jpg" width="800" align="middle">						

* _Consider the following questions:_
     * _How is the matrix initialized for a global alignment? Why?_ 
     * _Which three cases have to be checked for each cell of the matrix?_
     * _Where in the matrix is the trivial solution of the DP approach stored?_
     * _With respect to the comparison of the two sequences: what does each cell of the 2D-matrix stand for?_

* _Calculate the Dynamic Programming-Matrix for a local alignment (Smith-Waterman algorithm) and infer the optimal local alignment for the given sequences_

_Use the following scoring:_

    s(a,a) = 1

    s(a,b) = -1

    s(a,-) = s(-,a) = -1 

<img src="https://github.com/pyilmaz/marmic/blob/master/graphics/Slide4.jpg" width="800" align="middle">
					
* _Consider the following questions:_
    * _How is the matrix initialized for a local alignment? Why?_
    * _Which additional criterion (compared to the global alignment matrix) has to be added in the evaluation of each cell of the matrix?_

## 3. Some fun with dotplots
Two sequences (S1 and S2) encode proteins of different domain architecture. S1 and S2 are to be compared by means of a dotplot. Consider the following cases and draw the corresponding dotplots: 
* _S1 and S2 are identical_
* _S1 and S2 have only one similar domain at their 5'-ends_
* _S1 and S2 each consist of 2 domains that are similar in the two sequences but their order is switched_
* _S1 and S2 each consist of 2 domains that are similar in the two sequences but the 5’¬terminal domain of S1 is inverted in S2_ 
* _S2 lacks the middle domain of 3 S1 domains 
* _S2 consists of a repeat of 3 domains that are similar to the 5’-terminal domain of 3 S1 domains_

<img src="https://github.com/pyilmaz/marmic/blob/master/graphics/Slide5.jpg" width="800" align="middle">

 






 

