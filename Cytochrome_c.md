## Phylogenetics: Homologs to Multiple Sequence Alignment (MSA)

The purpose of this exercise is to reproduce a tree showing evolutionary relationships among various species with respect to the amino acid sequence of cytochrome c. This protein was used back in the 1960s to show that sequences could yield information on evolutionary relationships among highly diverged species. 

1. Look at the list of species whose sequences you'll be comparing. Which species do you think will form clades?
We'll use BLAST to fish for a set of homologs for each species on the tree using as bait (query) the sequence for human cytochrome c: NP_061820.1. The “NP” prefix of the accession number tells you this is a protein sequence in a set of linked reference sequences (“RefSeq”). RefSeq is a well curated set of records where the DNA sequence of a gene is linked to its experimentally proven mRNA sequence and protein sequence. NC is the prefix for the DNA sequence; NM is the prefix for the mRNA sequence.

2. Paste the accession number for human cytochrome c into the BLAST window (be sure to select BLASTp, for protein sequences) and choose the "RefSeq Proteins" database in the dropdown menu.
In the Organism section, you can add as many boxes as needed to make your search as specific as you want. In each box, you can either specify a species to include in the search, or a species to exclude (by checking the “exclude” box). Since we already have the human sequence, use the first box to exclude human. Then add a box for each of the species below:

+ rhesus macaque (Macaca mulatta)
+ dog (Canis lupus familiaris)
+ horse (Equus caballus)
+ donkey (Equus asinus)
+ pig (Sus scrofa)
+ wabbit (Oryctolagus cuniculus)
+ kangaroo: MGDVEKGKKI FVQKCAQCHT VEKGGKHKTG PNLNGIFGRK TGQAPGFTYT DANKNKGIIW
     GEDTLMEYLE NPKKYIPGTK MIFAGIKKKG ERADLIAYLK KATNE
+ pigeon (Columba livia)
+ duck (Anas platyrhynchos)
+ chicken (Gallus gallus)
+ penguin (Pygoscelis adeliae or Aptenodytes forsteri)
+ turtle (Chrysemys picta bellii)
+ snake (Crotalus tigris, Erythrolamprus reginae)
+ yeast (Saccharomyces cerevisiae)

Run BLAST search! From the list of descriptions of hits, choose one sequence for each species. Download the sequences in FASTA format using the Download dropdown menu at the top of the Description list. If you use a Mac, open the downloaded document with TextEdit. Use Notepad if you use a PC.

3. Next to each species listed above, write the accession number of the hit sequence you downloaded to keep as a record.
Make a duplicate of the file with the FASTA sequences. In the copy, replace everything on the header line with a short version of the common name, using no more than ten letters for each name.  For example, instead of  ">NP_061820:cytochrome c [Homo sapiens]" on the first line, the duplicate will have only ">human".

Save the file. Go to Clustal Omega (Google it!). Make sure the sequence type is set to "Protein". Upload or paste contents from your sequence file. As Output, select PHYLIP, then submit!

4. Scroll down on the "Tool Output" section and click "Show" under "Coloured sequences" when you get your results. This is the alignment in PHYLIP format. The numbers on the first line indicate how many sequences, and the length of the alignment. Take a screenshot and paste it below.


a. Look for substitutions in the alignment.  Are they in particular regions, and what might that suggest about functional constraints? 

b. Which pair of species is most similar, and which is most divergent — does that match your prediction?

**NO CREDIT IF YOUR ALIGNMENT HAS ACCESSION NUMBERS INSTEAD OF COMMON NAMES**

If you switch to the "Alignment" tab, you can see a scrollable version of the alignment. Have a look, but you do NOT need to screenshot that alignment, especially since it will not capture the full length of the sequences.
Download the alignment, using the Download button next to the black and white alignment above the "Coloured sequences". You’ll use it in the next section to build a tree!


## From MSA to tree!

In this section you’ll use your multiple sequence alignment (MSA) to generate a phylogenetic tree. Verify that your alignment shows the common names and NOT the accession numbers.  This last bit is important for you to be able to interpret the output of the tree.

PhyML is a maximum-likelihood analysis program. It exists on the cluster in the shared folder as a conda environment. After activating the environment, you can enter a command to perform a ML analysis under the 'LG' model and generate a tree file. Recall from lecture that you should use aLRT if available, but for the sake of demonstrating bootstrap values, we're using 100 bootstraps. The input file will be the .phylip file you downloaded from Clustal Omega. Look at the command and guess what each component means:

`phyml -i <input.file> -d aa -m LG -b 100`


5.a. Considering the lecture content on phylogenetics, is this a character-based or distance-based method? 

b. What is the LG model (you’ll need to look it up – it is not in the slide set)?

c. How might the choice of model could affect your tree?

Running the phyml command produces several output files, one of which ends in tree.txt. This file contains the information to generate a tree, but in a format called Newick. To render the tree from Newick you'll need a tree program. Download onto your computer the free program "FigTree". I downloaded v1.4.4. from the creator's Github site:

[FigTree per Rambaud](https://github.com/rambaut/figtree/releases#release-v1.4.4)

6. While in FigTree, open your file that ends in tree.txt (you'll need to download it from the cluster first). Play with the various options in the left-side toolbar to "prettify" your tree. For the submission, make sure your tree is showing:

+ linear format (not a starburst or circular)
+ a scale bar
+ nodes labeled with bootstrap support
+ tips labeled with common names of species

Once you're happy with your tree, take a screenshot for the assignment.

7. Write a few lines interpreting your results. For example, do the clades reflect the groupings you expected? Where is the outgroup located? What clades have the strongest bootstrap support and which clades are weakly supported? How does your tree compare to the cartoon tree in the slide set?



