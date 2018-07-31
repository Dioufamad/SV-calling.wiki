h1. MetaSV : Documentation des auteurs

MetaSV is an accurate and integrative structural-variant caller for next generation sequencing. It is available at https://github.com/bioinform/metasv .

Complete doumentation is at http://bioinform.github.io/metasv/ .

h2. Requirements

The following Python packages must be installed:

* pybedtools: Note that bedtools (version 2.21 or greater) has to be installed separately in order for pybedtools to work. Please use pybedtools version 0.6.9.
* pysam-0.7.7: MetaSV has only been tested with version 0.7.7 of pysam.
* pyvcf: Please use pyvcf version 0.6.7.

In addition, paths to the following tools must be provided as MetaSV arguments:

* SPAdes: Used for assembly around the SV breakpoints (http://bioinf.spbau.ru/spades and manual at http://cab.spbu.ru/files/release3.12.0/manual.html)
* AGE: Used for determining the SV breakpoints using assembled contigs. Please compile AGE without OpenMP support using make OMP=no.

h2. Installing MetaSV

MetaSV is a python package and can be installed using pip. To install type pip install https://github.com/bioinform/metasv/archive/0.5.2.tar.gz. The current version of MetaSV is 0.5.2. In general, the install source would be https://github.com/bioinform/metasv/archive/version.tar.gz

h2. Running MetaSV

h3. Options of MetaSV :

<pre>
Type run_metasv.py -h for help.
</pre>

*Important options :*
!imp_options_metasv.png!

*Advanced Options for balancing the sensitivity/specificity trade-off*

The trade-off is that when sensitivity is purposely increased (resp. decreased), the specificity will be consequently decreased (resp. increased).  We use the following marks : 

* INC:	Increasing/Enabling will increase sensitivity (and thus decrease specificity)

* DEC:	Decreasing/Disabling will increase sensitivity (and thus decrease specificity)
!tradeoff_options_metasv.png!

h3. Inputs and output

*Inputs :* 

* Path to spades on the IRD cluster  (SPAdes version: 3.11.1, Python version: 2.7.10): 
<pre>
/usr/local/SPAdes-3.11.1/bin/spades.py
/usr/local/SPAdes-3.11.1/bin/spades
</pre>
* Path to AGE on the IRD cluster (AGE v0.4)
<pre>
/usr/local/AGE-1.0/age_align.cpp
/usr/local/AGE-1.0/age_align
</pre>


h3. Running examples of MetaSV

* *Complete run of MetaSV using all 4 SV detectors (BreakDancer, BreakSeq, CNVnator, Pindel) soft-clips based analysis to enhance insertion detection, and local assembly to improve breakpoint resolution (SPAdes, AGE).*
<pre>
run_metasv.py --reference reference.fasta --boost_ins --breakdancer_native breakdancer.out --breakseq_native breakseq.gff --cnvnator_native cnvnator.call --pindel_native pindel_D pindel_LI pindel_SI pindel_TD pindel_INV --sample HG005 --bam alignments.bam --spades SPAdes/spades.py --age AGE/age_align --num_threads 15 --workdir work --outdir out --min_ins_support 2 --max_ins_intervals 500000 --isize_mean 500 --isize_sd 150
</pre>

* *Only merging output of 4 SV detectors (BreakDancer, BreakSeq, CNVnator, Pindel) without further soft-clips based analysis or local assembly.*
<pre>
run_metasv.py --reference reference.fasta --breakdancer_native breakdancer.out --breakseq_native breakseq.gff --cnvnator_native cnvnator.call --pindel_native pindel_D pindel_LI pindel_SI pindel_TD pindel_INV --outdir out --sample NA12878 --disable_assembly --filter_gaps --keep_standard_contigs
</pre>

* *Only perform analysis of soft-clipped reads to enhance insertions detection along with the assembly (without using other SV detectors).*
<pre>
run_metasv.py --reference reference.fasta --boost_ins --sample HG005 --bam alignments.bam --spades SPAdes/spades.py --age AGE/age_align --num_threads 15 --workdir work --outdir out --min_ins_support 2 --max_ins_intervals 500000 --isize_mean 500 --isize_sd 150
</pre>

* *Restrict the analysis to detection of deletion SVs.*
<pre>
run_metasv.py --reference reference.fasta --breakdancer_native breakdancer.out --breakseq_native breakseq.gff --cnvnator_native cnvnator.call --pindel_native pindel_D --sample HG005 --bam alignments.bam --spades SPAdes/spades.py --age AGE/age_align --num_threads 15 --workdir work --outdir out --isize_mean 500 --isize_sd 150 --svs_to_assemble DEL --svs_to_report DEL
</pre>
