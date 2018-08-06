# Loi de poisson : 
La loi de Poisson est également pertinente pour décrire le nombre d'évènements dans d'autres types d'intervalles, spatiaux plutôt que temporels, comme des segments, surfaces ou volumes.
# Allele frequency
From NGS data, the "allele frequency" is the proportion of reads at a site which contain the variant allele. If you have 20 reads total, and 8 of them have the variant, then its frequency is 8/20 = 40%.  Not all heterozygous sites will read out at exactly 50% all the time. You will see skew in proportion due to things like preferential amplication of one allele or just plain chance. Especially at sites which are less deeply sequenced.
# Split alignement
- Proper split alignment needs some special treatments. Most traditional aligners such as blast, blat and ssaha2 will give you contained hits you do not care, while most NGS aligners assume full-length match and will miss fragments. A proper split aligner should surpress contained hits while retaining the maximal non-overlapping fragments. To my limited knowledge, BWA-SW is the first that attempts to produce proper split alignments for sequence reads.
- Split-alignment guarantees to find a set of many-to-one alignments that maximizes the sum of (alignment score−f), where each alignment in the set is part (or all) of a candidate alignment. In other words, given a set of alignments that overlap in the query, it finds an optimal set of nonoverlapping alignment parts. One aspect of this is finding optimal breakpoints for jumping between overlapping alignments. The out
# SNP vs SNV
https://www.quora.com/Genomics-What-is-the-difference-between-an-SNP-and-an-SNV
# Fosmid indels
Fosmid indels : https://en.wikipedia.org/wiki/Fosmid
# Breakpoint
Examples of a structural variation include a large deletion, insertion, duplication and inversion. Each requires the DNA duplex to be broken and rejoined, and this creates a new sequence of bases at the rejoined sites, i.e. the breakpoints.  Sequencing the new breakpoint regions is a good way (perhaps the only way?) to demonstrate an inversion, which does not increase or decrease the amount of DNA.  Original sequence: 123456789  Sequence with inversion: 123765489  Breakpoint sequences are at 37 and 48
# SV definition in ncbi
https://www.ncbi.nlm.nih.gov/pubmed/?term=detection+of+structural+variations

