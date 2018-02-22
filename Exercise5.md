One common use of HMMER is to search a sequence database for homologues of a protein family of interest. You need a multiple sequence alignment of the sequence family you're interested in. The multiple sequence alignment is used for building a profile HMM. This profile HMM is then used to search for new homologues in other unknown sequences.

Building a profile HMM is straightforward:
* collect sequences from members of a protein family
* create a multiple sequence alignment
* construct an HMM profile that expresses the characteristics of protein family

For simplicity, we are providing you with aligned methyl-coenzyme M reductase alpha subunit (mcrA) protein sequences. This enzyme, together with beta and gamma subunits, catalyzes the last step in methanogenesis.

## 1. Building the profile HMM

* _ Firstly, download the file "marmic_mcrA.fa" from:_
_https://github.com/pyilmaz/marmic/blob/master/sequences/marmic_mcrA.fa_

_The file contains 15 aligned mcrA sequences, which represent the alpha subunit of methyl coenzyme M reductase, also called coenzyme-B sulfoethylthiotransferase. We obtained the alignments from an excellent resource called "[FunGene](http://fungene.cme.msu.edu/)"._

_Let's also place the hmmer in your path, like we did with BLAST+_:

      export PATH=$PATH:/bioinf/software/hmmer/hmmer-3.1b2/bin

* _Now you can build your own HMM profile with hmmbuild. As usual, first have a look at the usage and options of hmmbuild program by typing:_

      hmmbuild -h

_To build the HMM profile type:_
     
      hmmbuild --informat afa --amino mcrA.hmm marmic_mcrA.fa

_Take a look at the profile file (mcrA.hmm), does it look similar to those you have seen in PFAM?_

## 2. Search a genome for homologues using profile HMM
Now we want to use this profile to search for mcrA in other organisms. For the sake of results, we will perform an HMM search on the genome of Methanopyrus kandleri AV19, but you can use this profile to search for mcrAs in any other genome or metagenome sequence.
* _Go to the NCBI Genomes page; find, and download the genome sequence of Methanopyrus kandleri AV19 in fasta format, make sure you download the amino acid sequences (or open reading frames), not the nucleotides!_

* _Again, have a look at the usage and options of hmmsearch program by typing:_
       
       hmmsearch -h

_Now time for the HMM search:_

       hmmsearch mcrA.hmm GENOME_FILENAME > mcrA_methanpy.out
* _How many hits to the mcrA.hmm profile are there with an E-value better than E-10?_
* _Is Methanopyrus a methanogen?_

If you'd like to know more about the interpretation of the output, below is the relevant section from the [HMMER3 user guide](http://eddylab.org/software/hmmer3/3.1b2/Userguide.pdf):

In the output file, the ﬁrst section is the header that tells you what program you ran, on what, and with what options.
The second section is the sequence top hits list. It is a list of ranked top hits (sorted by E-value, most signiﬁcant hit ﬁrst), formatted in a BLAST-like style. The last two columns, obviously, are the name of each target sequence and optional description. The most important number here is the ﬁrst one, the sequence E-value. This is the statistical signiﬁcance of the match to this sequence: the number of hits we’d expect to score this highly in a database of this size if the database contained only nonhomologous random sequences. The lower the E-value, the more significant the hit.

The E-value is based on the sequence bit score, which is the second number. This is the log-odds score for the complete sequence. Some people like to see a bit score instead of an E-value, because the bit score doesn’t depend on the size of the sequence database, only on the profile HMM and the target sequence.

The next number, the bias, is a correction term for biased sequence composition that has been applied to the sequence bit score. The only time you really need to pay attention to the bias value is when it’s large, on the same order of magnitude as the sequence bit score.

The next three numbers are again an E-value, score, and bias, but only for the single best-scoring domain in the sequence, rather than the sum of all its identified domains. The “single best dom” score and E-value are the bit score and E-value as if the target sequence only contained the single best-scoring domain, without this summation. The idea is that we might be able to detect that a sequence is a member of a multidomain family because it contains multiple weakly-scoring domains, even if no single domain is solidly significant on its own. On the other hand, if the target sequence happened to be a piece of junk consisting of a set of identical internal repeats, and one of those repeats accidentially gives a weak hit to the query model, all the repeats will sum up and the sequence score might look “significant” (which mathematically, alas, is the correct answer: the null hypothesis we’re testing against is that the sequence is a random sequence of some base composition, and a repetitive sequence isn’t random).
So operationally:
* if both E-values are significant (<< 1), the sequence is likely to be homologous to your query
* if the full sequence E-value is significant but the single best domain E-value is not, the target sequence is probably a multidomain remote homolog; but be wary, and watch out for the case where it’s just a repetitive sequence.

When HMMER identifies domains, it identifies what it calls an envelope bounding where the domain’s alignment most probably lies. The “single best dom” score is calculated after the domain envelope has been defined, and the summation is restricted only to the ensemble of possible alignments that lie within the envelope.

The two columns headed #doms are two different estimates of the number of distinct domains that the target sequence contains. The first, the column marked exp, is the expected number of domains according to HMMER’s statistical model. It’s an average, calculated as a weighted marginal sum over all possible alignments. Because it’s an average, it isn’t necessarily a round integer. The second, the column marked N, is the number of domains that HMMER’s domain postprocessing and annotation pipeline finally decided to identify, annotate, and align in the target sequence. This is the number of alignments that will show up in the domain report later in the output file. These two numbers should be about the same. Rarely, you might see that they’re wildly different, and this would usually be a sign that the target sequence is so highly repetitive that it’s confused the HMMER domain postprocessors.

The sequence top hits output continues until it runs out of sequences to report. By default, the report includes all sequences with an E-value of 10.0 or less. Then comes the third output section, which starts with:
_Domain annotation for each sequence (and alignments)_ Now for each sequence in the top hits list, there will be a section containing a table of where HMMER thinks all the domains are, followed by the alignment inferred for each domain. 
