# lancement test fourni avec MetaSV
**Description**

Le vcf fourni en sorti de MetaSV est pour le moement vide. Nous avons une erreur du parseur fournissant les SV trouvées dans le vcf. voici l'erreur :
```
INFO 2018-05-19 18:56:27,784 metasv.main          Running MetaSV 0.5.4
INFO 2018-05-19 18:56:27,784 metasv.main          Command-line /usr/local/python-2.7.10/bin/run_metasv.py --reference ../../REFERENCE_faidx/MSU7.fa --sample AX227mini --bam ../../data_test/small/AX227mini.PICARDTOOLSSORT.bam --spades /usr/local/SPAdes-3.11.1/bin/spades.py --age /usr/local/AGE-1.0/age_align.cpp --num_threads 15 --workdir work --outdir out --isize_mean 500 --isize_sd 150 --svs_to_assemble DEL --svs_to_report DEL
INFO 2018-05-19 18:56:27,785 metasv.main          Arguments are Namespace(age='/usr/local/AGE-1.0/age_align.cpp', age_timeout=300, age_window=20, assembly_max_tools=1, assembly_pad=500, bams=['../../data_test/small/AX227mini.PICARDTOOLSSORT.bam'], boost_sc=False, breakdancer_native=[], breakdancer_vcf=[], breakseq_native=[], breakseq_vcf=[], chromosomes=[], cnvkit_vcf=[], cnvnator_native=[], cnvnator_vcf=[], disable_assembly=False, enable_per_tool_output=False, extraction_max_read_pairs=10000, filter_gaps=False, gaps=None, gatk_vcf=[], gt_normal_frac=0.05, gt_window=100, inswiggle=100, isize_mean=500.0, isize_sd=150.0, keep_standard_contigs=False, lumpy_vcf=[], manta_vcf=[], max_ins_cov_frac=1.5, max_ins_intervals=10000, max_nm=10, maxsvlen=1000000, mean_read_coverage=50, mean_read_length=100, min_avg_base_qual=20, min_del_subalign_len=50, min_ins_cov_frac=0.5, min_inv_subalign_len=50, min_mapq=5, min_matches=50, min_soft_clip=20, min_support_frac_ins=0.05, min_support_ins=15, minsvlen=50, num_threads=15, outdir='out', overlap_ratio=0.5, pindel_native=[], pindel_vcf=[], reference='../../REFERENCE_faidx/MSU7.fa', sample='AX227mini', sc_other_scale=5, spades='/usr/local/SPAdes-3.11.1/bin/spades.py', spades_max_interval_size=50000, spades_options='', spades_timeout=300, stop_spades_on_fail=False, svs_to_assemble=set(['DEL']), svs_to_report=['DEL'], svs_to_softclip=set([]), wham_vcf=[], wiggle=100, workdir='work')
INFO 2018-05-19 18:56:27,785 metasv.main          Only SVs on the following contigs will be reported: ['Chr1', 'Chr10', 'Chr11', 'Chr12', 'Chr2', 'Chr3', 'Chr4', 'Chr5', 'Chr6', 'Chr7', 'Chr8', 'Chr9', 'ChrSy', 'ChrUn', 'chrC|11562', 'chrM|11706']
INFO 2018-05-19 18:56:27,785 metasv.main          Load native files
INFO 2018-05-19 18:56:27,785 metasv.main          Load VCF files
INFO 2018-05-19 18:56:27,785 metasv.main          SV types are set([])
INFO 2018-05-19 18:56:27,786 metasv.main          Do merging
INFO 2018-05-19 18:56:27,786 metasv.main          Output merged VCF without assembly 
INFO 2018-05-19 18:56:27,793 metasv.main          Running assembly
INFO 2018-05-19 18:56:27,794 metasv.main          Will run assembly now
INFO 2018-05-19 18:56:27,794 metasv.run_spades    Running SPAdes on the intervals in None
INFO 2018-05-19 18:56:27,794 metasv.run_spades    No BED file specified
INFO 2018-05-19 18:56:27,794 run_age_parallel-<_MainProcess(MainProcess, started)> Generating the contig dictionary for parallel execution
WARNING 2018-05-19 18:56:27,794 run_age_parallel-<_MainProcess(MainProcess, started)> AGE not run since no contigs found
WARNING 2018-05-19 18:56:27,794 parallel_genotype_intervals-<_MainProcess(MainProcess, started)> No intervals file specified. Perhaps no intervals to process
INFO 2018-05-19 18:56:27,794 metasv.main          Output final VCF file
Traceback (most recent call last):
  File "/usr/local/python-2.7.10/bin/run_metasv.py", line 143, in <module>
    sys.exit(run_metasv(args))
  File "/usr/local/python-2.7.10/lib/python2.7/site-packages/metasv/main.py", line 338, in run_metasv
    convert_metasv_bed_to_vcf(bedfile=genotyped_bed, vcf_out=final_vcf, workdir=args.workdir, sample=args.sample, reference=args.reference, pass_calls=False)
  File "/usr/local/python-2.7.10/lib/python2.7/site-packages/metasv/generate_final_vcf.py", line 620, in convert_metasv_bed_to_vcf
    vcf_writer = vcf.Writer(open(vcf_out, "w"), vcf_template_reader)
  File "/usr/local/python-2.7.10/lib/python2.7/site-packages/vcf/parser.py", line 676, in __init__
    if line.length:
AttributeError: 'tuple' object has no attribute 'length'
```
**Solution proposée (https://github.com/bioinform/metasv/issues/105) :**
```
The following resolved the MetaSV issue "Object has no attribute 'length' in the last step, Output final VCF file" 

python/2.2.0-anaconda/lib/python2.7/site-packages/vcf/parser.py
Change Line: 670
From
if line.length:
to
if len(line):

-Justin :
```
Avant de s'attaqur à changer le script, lançons le script de test fourni avec MetaSV pour voir si si l'erreur persiste.

Le script de test fourni avec MetaSV donne bien des resultats sans aucun warning  ou erreur en local

Trouver ce script test et voir son contenu 

*Le script test_run.sh contient :*
<pre>
METASV="run_metasv.py"
$METASV --pindel_native pindel/22_* --breakdancer_native breakdancer/22.out --cnvnator_native cnvnator/22.out --breakseq_native breakseq/breakseq.gff --reference reference/human_g1k_v37_decoy.fasta --outdir out --sample NA12878 --disable_assembly --filter_gaps --keep_standard_contigs
</pre>

essayons de voir quelles commandes de la doc il exploite pour voir les éléments de différences et donc savoir ce qui bloquerait notre commande

en clair le script contient ceci :
<pre>
run_metasv.py --pindel_native pindel/22_* --breakdancer_native breakdancer/22.out --cnvnator_native cnvnator/22.out --breakseq_native breakseq/breakseq.gff --reference reference/human_g1k_v37_decoy.fasta --outdir out --sample NA12878 --disable_assembly --filter_gaps --keep_standard_contigs
</pre>
Rappel : MetaSV= Integrateur 4 softs + assemblage + soft-clip analysis

Cette version test utilise plutot les 4 softs de detection sans faire l'assemblage ni le soft clip analysis

et notre script ayant une erreur, utilisait l'assemblage+soft clip analysis sans faire l'integration. il etait : 
<pre>
run_metasv.py --reference ../../REFERENCE_idx_faidx/MSU7.fa --sample AX227 --bam ../../data_test/full/AX227.PICARDTOOLSSORT.bam --spades /usr/local/SPAdes-3.11.1/bin/spades.py --age /usr/local/AGE-1.0/age_align --num_threads 15 --workdir work_ins_full --outdir out_ins_full --min_support_ins 2 --max_ins_intervals 500000 --isize_mean 500 --isize_sd 150
</pre>

* Hypothèses : 
> H1 : essayons de diminuer nos options pour nous rapprocher du script test, une option coupable de l'erreur pourrait etre ainsi connue
> H2 : garantir que la partie integration de softs comme le fait le script test marche en testant les sorties de breakdancer et pindel qui sont dans /data3/projects/SV/resulatsSV_Caller/. si elle fonctionne, c'est à dire le problème vient de la partie assemblage-soft clip analysis de Spades et AGE.
> H3 : le problème est de la partie assemblage-soft clip analysis de Spades et AGE.  à moins de pouvoir le régler, ce n'est pas nécessaire d'integrer MetaSV.

h2. Hypothèse H1 :

*liste des options qui diffère (suspectés donc) :*
* isize mean and isize_sd ne sont pas utilisé par le script : par defaut ces valeurs sont à 350 et 50 respectivement. Nous les donnions dans notre script à 500 et 150 sans même les calculer. esayons d'y fournir de bonnes valeurs alors. Un script de calcul de ces valurs est disponible en 1ère étape de l'outil Lumpy (statistiques de la taille d'insert): il est comme suit :

<pre>
samtools view ../../data_test/full/AX227.PICARDTOOLSSORT.bam \
    | ../../lumpy_test/lumpy-sv/scripts/pairend_distro.py \
    -r 83 \
    -X 5 \
    -N 6810886 \
    -o AX227.lib1.histo
</pre> 
resultat : 
Removed 9050 outliers with isize >= 577
mean:435.278854064	stdev:76.0348546209
==> essayons donc avec mean  = 435 et std = 76
<pre>
run_metasv.py --reference ../../REFERENCE_idx_faidx/MSU7.fa --sample AX227 --bam ../../data_test/full/AX227.PICARDTOOLSSORT.bam --spades /usr/local/SPAdes-3.11.1/bin/spades.py --age /usr/local/AGE-1.0/age_align --num_threads 15 --workdir work_ins_full --outdir out_ins_full --min_support_ins 2 --max_ins_intervals 500000 --isize_mean 435 --isize_sd 76
</pre>
not working!

* enlevons les valeurs --min_support_ins, --max_ins_intervals et num_threads pour voir
<pre>
run_metasv.py --reference ../../REFERENCE_idx_faidx/MSU7.fa --sample AX227 --bam ../../data_test/full/AX227.PICARDTOOLSSORT.bam --spades /usr/local/SPAdes-3.11.1/bin/spades.py --age /usr/local/AGE-1.0/age_align --workdir work_ins_full --outdir out_ins_full --isize_mean 435 --isize_sd 76
</pre>
not working!

h2. Hypothèse H2 : tester si la partie intégration fonctionne 

Le script test va recevoir en entrée les données de pindel et breakdancer de laura 

<pre>
run_metasv.py --pindel_native ../../data_test/output_laura/pin/28juin_* --breakdancer_native ../../data_test/output_laura/bk/28juinV6.ctx --reference ../../REFERENCE_idx_faidx/MSU7.fa --outdir out --sample pin_bk_laura --disable_assembly --filter_gaps --keep_standard_contigs
</pre>

1ère observation : le vcf obtenu n'a pas n'entrées de variation. des erreurs ont été vues d'ailleurs sur le terminal.
Idée : dans la doc des auteurs, seulement les fichiers (prefix_D, prefix_LI, prefix_SI, prefix_TD, prefix_INV) ont été mis en entrées comme venant de Pindel. Essayons alors avec seulement ceux -ci.

essai H1_(2)
<pre>
run_metasv.py --pindel_native ../../data_test/output_laura/pin/iso/28juin_* --breakdancer_native ../../data_test/output_laura/bk/28juinV6.ctx --reference ../../REFERENCE_idx_faidx/MSU7.fa --outdir out --sample pin_bk_laura --disable_assembly --filter_gaps --keep_standard_contigs
</pre>

h1. Des erreurs de BreakDancer ont été vues sur le terminal en testant l'hypothèse H2 (voir si l'intégration focntionne).

*2 pistes :* 
* voir la ou les versions de BreakDancer que supporte MetaSV
* essayer juste avec Pindel pour voir si lui aussi ne pose pas à lui tout problème. pour ce test, nous allons nous limiter aux sorties de Pindel que la plus complète commande de MetaSV accepte dans la doc des auteurs.

## BreakDancer en entrée

h1. Suite à des erreurs de BreakDancer qui ont été vues sur le terminal en testant MetaSV, voir si l'intégration des sorties de Breakdancer fonctionne).

* piste :* 
* voir la ou les versions de BreakDancer que supporte MetaSV

h1. BreakDancer 

Breakdancer 1.4.5 ne pose pas problème avec metasv (source : https://github.com/bioinform/metasv/issues/40)

Or sur le cluster sont installées les versions 1.1.2 et 1.4 .5

et TOGGLe-0.3.6 utilise la version 1.1.2 actuellement. d'où MetaSV ne peut utiliser les données de sorties de Pindel présentes actuellement.

Solution : tester: breakdancer 1.4.5 deja installé et avoir ses sorties dans MetaSV

h2. *Etapes de test breakdancer 1.4.5*

* tester si pour voir on a bien une sortie 
* voir si sa sortie est acceptée par MetaSV

h1. Test de BreakDancer 1.4.5

Breakdancer est en 2 etapes :
> creation d'un fichier de config par bam2cfg.pl
> detection des SV par breakdancer-max en utilisant les stat de taille d'insert du fichier de config
============================
les liens nécessaires sont : 
<pre>
/usr/local/breakdancer-1.4.5/lib/breakdancer-max1.4.5-unstable-66-4e44b43/bam2cfg.pl 
</pre>

<pre>
/usr/local/breakdancer-1.4.5/bin/breakdancer-max 
</pre>
=================================
Essai de construction lignes de commandes :

creation config
<pre>
SYNOPSIS
bam2cfg.pl [options] input_bams > config_file
OPTIONS
-q INT
Minimum mapping quality [default = 35]
-m
Using mapping quality instead of alternative mapping quality
-s
Minimal mean insert size [default = 50]
-C
Change default system from Illumina to SOLiD
-c FLOAT
Cut off in unit of standard deviation [default = 4]
-n INT
Number of observation required to estimate mean and s.d. insert size [10000]
-v FLOAT
Cutoff on coefficients of variation [default = 1]
-f STRING
A two column tab-delimited text file (RG, LIB) specify the RG=>LIB mapping, useful when BAM header is incomplete
-b INT
Number of bins in the histogram [default = 50]
-g
Output mapping flag distribution
-h
Plot insert size histogram for each BAM library
</pre> 

<pre>
/usr/local/breakdancer-1.4.5/lib/breakdancer-max1.4.5-unstable-66-4e44b43/bam2cfg.pl -h ../../../data_test/full_10/AX227.PICARDTOOLSSORT.bam ../../../data_test/full_10/BX227.PICARDTOOLSSORT.bam > AB_full.cfg
</pre>
* Résultat : 
> erreur "Use of uninitialized value $lib in hash element at chemin de bam2cfg.pl". cfg file empty. 
> Idée : cela serait dû au fait que dans nos fichiers bam , les lignes ayant @RG doivent avoir ID:nom_du_readgroup  SM:nom_du_readgroup  LB:nom_du_readgroup.  dans nos bam, il manque le LB:nom_du_readgroup sur de telles lignes. 
> prooposition : aller voir du coté de picardtools ADD or Replace pour corriger nos bam. verifier après que la ligne RG a ID, SM et LB fixés

utilisation de ADD or Replace de PicardTools (https://broadinstitute.github.io/picard/command-line-overview.html):

on fixera PL:Illimina et PU:meme_que_ID (on ne l'a pas dans nos bam)

<pre>
java -jar /usr/local/picard-tools-2.5.0/picard.jar AddOrReplaceReadGroups \
      I=AX227.PICARDTOOLSSORT.bam \
      O=AX227.PICARDTOOLSSORT.reheaded.bam \
      RGID=AX227 \
      RGLB=AX227 \
      RGPL=Illumina \
      RGPU=AX227 \
      RGSM=AX227
</pre>

Les lignes RG contiennent maintenant le LB qui manquait.

ressayons l'étape 1 de breakdancer 1.4.5 :
<pre>
/usr/local/breakdancer-1.4.5/lib/breakdancer-max1.4.5-unstable-66-4e44b43/bam2cfg.pl -h ../../../data_test/full_2_bam_rhred/AX227.PICARDTOOLSSORT.reheaded.bam ../../../data_test/full_2_bam_rhred/BX227.PICARDTOOLSSORT.reheaded.bam > AB_full_2_reheaded.cfg
</pre>

Resultat : 
works!
on a le .cfg qui est généré et un meme formatage que ce qui est attendu 
NB: avec des infos en plus quand meme. on reviendra dessus s'il y'a un problème par la suite. sont produits egalement un .insertsize_histogram et un .insertsize_histogram.png que l'on verra plus tard pour notre culture

essayons la partie de breakdancer 1.4.5 (la detection maintenant)


detection 
<pre>
SYNOPSIS
breakdancer-max [options] config_file
OPTIONS
-o STRING
operate on a single chromosome [default is all chromosomes]
-c INT
cutoff in unit of standard deviation [default = 3]
-t
only detect transchromosomal rearrangement
-p FLOAT
prior probability of SV [default = 0.001] (Not available in C++ version)
-e
learn parameters from data before applying to SV detection (Not available in C++ version)
-l
analyze Illumina long insert (mate-pair) library
-f
use Fisher's method to combine P values from multiple library (Not available in C++ version)
-d STRING
prefix of fastq files that SV supporting reads will be saved by library
-g _FILE_
dump SVs and supporting reads in BED format for GBrowse
-m INT
maximum SV size [default = 1000000]
-q INT
minimum alternative mapping quality [default = 35]
-s INT
minimum length of a region [default = 7]
-b INT
buffer size for building connection [default = 100]
-r INT
minimum number of read pairs required to establish a connection
-x INT
maximum threshold of haploid sequence coverage for regions to be ignored [default = 1000]
-a
print out copy number by bam file rather than library [defaults on]
-h
print out Allele Frequency column [defaults off]
-y INT
output score filter [default = 30]
</pre>

<pre>
/usr/local/breakdancer-1.4.5/bin/breakdancer-max -d detections_BK145 AB_full_2_reheaded.cfg > AB227_BK145_trial1.ctx
</pre>

* The option -c : this will instruct BreakDancerMax to detect deletions using read pairs that are at least 300 bp apart (outer distance) and detect insertions using read pairs that are at most 100 bp apart. by default -c 3. we leave it at default for now.

* The -d specifies a fastq file where all SV supporting reads will be saved in the fastq format.  These reads can be realigned by other aligners such as novoalign, and then reanalyzed by BreakDancer.

Résultat:
* on a l'erreur "[bam_header_read] EOF marker is absent. The input is probably truncated." qui est affichée. essayer de revenir à la première etap et rectifier ce qui l'a causée
* l'output .ctx de breakdancer est obtenu. le formatage semble bon (chr1-Pos1-orientation1-chr2-Pos2-Orientation2-type-taille-score etc...). seulement deux individus (AX227 et BX227 ont été utilisés) mais on a detecté ces types de SV : DEL,INV,ITX, CTX. il ne manque que les INS a l'appel mais nous les aurons peut être en faisant une detection sur plus d'indvidus. pour le moment, tachons juste de passer à fournir la sortie de Breakdancer 1.4.5 à MetaSV.
* et parce que nous avions utilisé l'option -d, les reads supportant des SV detectés ont été rapportés dans un couple de fichier prefix.1.fastq et prefix.2.fastq. on peut les fournir à nouveau à de nouveau aligneur pour concentrer nos SV calling et explorer des options plus stringeantes d'analyses.

Essais à faire : 
> + avec 2 bam complets (done!)
> + avec les 10individus (à faire). look out for INS callings...

h1. breakdancer 1.4.5 a une sortie. essayons de la fournir à MetaSV pour voir s'il la prend

on utilisera a dernière ligne de commande MetaSV quioffrait le max de possibilités sans poser aucun problème. il s'agit de celle qui prend les 5 entrées de Pindel isolées dans un repertoire (D,INV,LI,SI,TD) et n'utilise ni Spades ni AGE (pas de SCA ni AS donc)

<pre>
run_metasv.py --pindel_native ../../data_test/output_laura/pin/iso/28juin_* --breakdancer_native ../../breakdancer145/tryouts/now/AB227_BK145_trial1.ctx --reference ../../REFERENCE_idx_faidx/MSU7.fa --outdir out --sample pin_bk_laura --disable_assembly
</pre>

Résultat :
works!
on a ces stats de sur le vcf de sortie :
<pre>
INFO 2018-05-24 15:58:20,159 metasv.main          Output merged VCF without assembly 
INFO 2018-05-24 16:01:14,324 metasv.main          ('CTX', 'LowQual', 'IMPRECISE', ('BreakDancer',)):55
INFO 2018-05-24 16:01:14,324 metasv.main          ('DEL', 'LowQual', 'IMPRECISE', ('BreakDancer',)):564
INFO 2018-05-24 16:01:14,324 metasv.main          ('DEL', 'LowQual', 'IMPRECISE', ('Pindel',)):4927
INFO 2018-05-24 16:01:14,324 metasv.main          ('DEL', 'LowQual', 'PRECISE', ('Pindel',)):26631
INFO 2018-05-24 16:01:14,324 metasv.main          ('DEL', 'PASS', 'IMPRECISE', ('BreakDancer', 'Pindel')):51
INFO 2018-05-24 16:01:14,324 metasv.main          ('DEL', 'PASS', 'PRECISE', ('BreakDancer', 'Pindel')):433
INFO 2018-05-24 16:01:14,324 metasv.main          ('DUP', 'LowQual', 'IMPRECISE', ('Pindel',)):188
INFO 2018-05-24 16:01:14,324 metasv.main          ('DUP', 'LowQual', 'PRECISE', ('Pindel',)):1671
INFO 2018-05-24 16:01:14,325 metasv.main          ('INS', 'LowQual', 'IMPRECISE', ('Pindel',)):429
INFO 2018-05-24 16:01:14,325 metasv.main          ('INS', 'LowQual', 'PRECISE', ('Pindel',)):3845
INFO 2018-05-24 16:01:14,325 metasv.main          ('INV', 'LowQual', 'IMPRECISE', ('BreakDancer',)):3
INFO 2018-05-24 16:01:14,325 metasv.main          ('INV', 'LowQual', 'IMPRECISE', ('Pindel',)):847
INFO 2018-05-24 16:01:14,325 metasv.main          ('INV', 'LowQual', 'PRECISE', ('Pindel',)):8904
INFO 2018-05-24 16:01:14,325 metasv.main          ('INV', 'PASS', 'IMPRECISE', ('BreakDancer', 'Pindel')):1
INFO 2018-05-24 16:01:14,325 metasv.main          ('INV', 'PASS', 'PRECISE', ('BreakDancer', 'Pindel')):3
INFO 2018-05-24 16:01:14,325 metasv.main          ('ITX', 'LowQual', 'IMPRECISE', ('BreakDancer',)):49
INFO 2018-05-24 16:01:31,729 metasv.main          Clean up pybedtools
INFO 2018-05-24 16:01:31,739 metasv.main          All Done!
</pre>

NB : sur cette dernière analyse, on a toujours pas les INS dans le calling. Pour  MetaSV, on comptait surtout sur le soft clip analysis et l'asemblage pour les trouver. concentrons nous maintenant vers ce deux aspects de metaSV et chercher d'autres outils qui le font.

## Pindel en entrée
h1. Suite à des erreurs qui ont été vues sur le terminal en testant MetaSV, voir si l'intégration des sorties de Pindel fonctionne).

*piste :*
* essayer juste avec Pindel pour voir si lui aussi ne pose pas à lui tout problème. pour ce test, nous allons nous limiter aux sorties de Pindel que la plus complète commande de MetaSV accepte dans la doc des auteurs.

h1. Pindel 

 dans le repertoire H2 :
<pre>
run_metasv.py --pindel_native ../../data_test/output_laura/pin/iso/28juin_* --reference ../../REFERENCE_idx_faidx/MSU7.fa --outdir out --sample pin_bk_laura --disable_assembly --filter_gaps --keep_standard_contigs
</pre>

Résultat : vcf ne comptant pas de variation

hypothèse 1 : rectifier le isizemean et le istdev => pas de sv
hypothèse 2 : try this command (elle suit une logique d'incorporer les options que l'on pense utile et tester à chaque fois)

<pre>
run_metasv.py --pindel_native ../../data_test/output_laura/pin/iso/28juin_* --reference ../../REFERENCE_idx_faidx/MSU7.fa --outdir out --sample pin_bk_laura --isize_mean 435 --isize_sd 76 --bam ../../data_test/merged_10/allfull.PICARDTOOLSSORT.merged.bam --spades /usr/local/SPAdes-3.11.1/bin/spades.py --age /usr/local/AGE-1.0/age_align
</pre>
-dont forget to index the bam (done for AX227 alone and the merged bam from 10 individuals)

rechercher cette erreur :
<pre>
ERROR 2018-05-23 02:48:33,621 run_spades_single-<Process(PoolWorker-1, started daemon)> Spades failed
INFO 2018-05-23 02:48:33,621 run_spades_single-<Process(PoolWorker-1, started daemon)> Too few read pairs (3) extracted. Skipping assembly.
INFO 2018-05-23 02:48:33,621 run_spades_single-<Process(PoolWorker-1, started daemon)> Processing interval Chr2	
</pre>

h3. Spades pose problème à ce point

*tester :* 
* Pindel seulement sans Spades et avec les entrées de Pindel seulement
* Pindel seulement sans Spades et avec AGE
* retourner voir si spages pose problème 
> si oui, run spades séparément :
> > s'il refuse c'est qu'il faudra faire sans spades
> si non, essayer de l'inclure dans ce qui marche

Test Pindel sans Spades et avec les entrées de pindel seulement :
<pre>
run_metasv.py --pindel_native ../../data_test/output_laura/pin/iso/28juin_* --reference ../../REFERENCE_idx_faidx/MSU7.fa --outdir out --sample pin_bk_laura --disable_assembly --filter_gaps --keep_standard_contigs
</pre>
résultat : vcf sans variation rapportée. aucun type de SV pris en compte (Sv type are set vide) pendant l'analyse
* enlever l'option --filter gaps car on a pas de bed file à lui fournir pour les gaps
* enlever l'options --keep_standard_contigs car cela limite les contigs etudiés
et sera aussi plus en contexte si on assemble
nouvel essai :
<pre>
run_metasv.py --pindel_native ../../data_test/output_laura/pin/iso/28juin_* --reference ../../REFERENCE_idx_faidx/MSU7.fa --outdir out --sample pin_bk_laura --disable_assembly
</pre>
Résultat : 
+ l'option --keep_standard_contigs empechait décidément la detection des 12 chr de kasalath. maintenant on a :Only SVs on the following contigs will be reported: ['Chr1', 'Chr10', 'Chr11', 'Chr12', 'Chr2', 'Chr3', 'Chr4', 'Chr5', 'Chr6', 'Chr7', 'Chr8', 'Chr9', 'ChrSy', 'ChrUn', 'chrC|11562', 'chrM|11706']
+ les SV types sont set mainenant : (['DUP', 'INV', 'DEL', 'INS'])
voici l'output sur le terminal :
<pre>
INFO 2018-05-23 11:14:37,184 metasv.main          Running MetaSV 0.5.4
INFO 2018-05-23 11:14:37,184 metasv.main          Command-line /usr/local/python-2.7.10/bin/run_metasv.py --pindel_native ../../data_test/output_laura/pin/iso/28juin_D ../../data_test/output_laura/pin/iso/28juin_INV ../../data_test/output_laura/pin/iso/28juin_LI ../../data_test/output_laura/pin/iso/28juin_SI ../../data_test/output_laura/pin/iso/28juin_TD --reference ../../REFERENCE_idx_faidx/MSU7.fa --outdir out --sample pin_bk_laura --disable_assembly
INFO 2018-05-23 11:14:37,184 metasv.main          Arguments are Namespace(age=None, age_timeout=300, age_window=20, assembly_max_tools=1, assembly_pad=500, bams=[], boost_sc=False, breakdancer_native=[], breakdancer_vcf=[], breakseq_native=[], breakseq_vcf=[], chromosomes=[], cnvkit_vcf=[], cnvnator_native=[], cnvnator_vcf=[], disable_assembly=True, enable_per_tool_output=False, extraction_max_read_pairs=10000, filter_gaps=False, gaps=None, gatk_vcf=[], gt_normal_frac=0.05, gt_window=100, inswiggle=100, isize_mean=350.0, isize_sd=50.0, keep_standard_contigs=False, lumpy_vcf=[], manta_vcf=[], max_ins_cov_frac=1.5, max_ins_intervals=10000, max_nm=10, maxsvlen=1000000, mean_read_coverage=50, mean_read_length=100, min_avg_base_qual=20, min_del_subalign_len=50, min_ins_cov_frac=0.5, min_inv_subalign_len=50, min_mapq=5, min_matches=50, min_soft_clip=20, min_support_frac_ins=0.05, min_support_ins=15, minsvlen=50, num_threads=1, outdir='out', overlap_ratio=0.5, pindel_native=['../../data_test/output_laura/pin/iso/28juin_D', '../../data_test/output_laura/pin/iso/28juin_INV', '../../data_test/output_laura/pin/iso/28juin_LI', '../../data_test/output_laura/pin/iso/28juin_SI', '../../data_test/output_laura/pin/iso/28juin_TD'], pindel_vcf=[], reference='../../REFERENCE_idx_faidx/MSU7.fa', sample='pin_bk_laura', sc_other_scale=5, spades=None, spades_max_interval_size=50000, spades_options='', spades_timeout=300, stop_spades_on_fail=False, svs_to_assemble=set(['DUP', 'INV', 'INS']), svs_to_report=set(['INV', 'CTX', 'INS', 'DEL', 'ITX', 'DUP']), svs_to_softclip=set(['DUP', 'INV', 'INS']), wham_vcf=[], wiggle=100, workdir='work')
INFO 2018-05-23 11:14:37,184 metasv.main          Creating directory work
INFO 2018-05-23 11:14:37,185 metasv.main          Creating directory out
INFO 2018-05-23 11:14:37,185 metasv.main          Creating directory work/bedtools
INFO 2018-05-23 11:14:37,185 metasv.main          Only SVs on the following contigs will be reported: ['Chr1', 'Chr10', 'Chr11', 'Chr12', 'Chr2', 'Chr3', 'Chr4', 'Chr5', 'Chr6', 'Chr7', 'Chr8', 'Chr9', 'ChrSy', 'ChrUn', 'chrC|11562', 'chrM|11706']
INFO 2018-05-23 11:14:37,185 metasv.main          Load native files
INFO 2018-05-23 11:14:37,186 metasv.pindel_reader File is ../../data_test/output_laura/pin/iso/28juin_D
INFO 2018-05-23 11:15:09,240 metasv.pindel_reader File is ../../data_test/output_laura/pin/iso/28juin_INV
INFO 2018-05-23 11:15:14,571 metasv.pindel_reader File is ../../data_test/output_laura/pin/iso/28juin_LI
INFO 2018-05-23 11:15:15,502 metasv.pindel_reader File is ../../data_test/output_laura/pin/iso/28juin_SI
INFO 2018-05-23 11:15:32,804 metasv.pindel_reader File is ../../data_test/output_laura/pin/iso/28juin_TD
INFO 2018-05-23 11:15:33,454 metasv.main          Load VCF files
INFO 2018-05-23 11:15:33,454 metasv.main          SV types are set(['DUP', 'INV', 'DEL', 'INS'])
INFO 2018-05-23 11:15:33,454 metasv.main          Do merging
INFO 2018-05-23 11:15:33,454 metasv.main          Processing SVs of type DUP
INFO 2018-05-23 11:15:33,454 metasv.main          Intra-tool Merging SVs of type DUP
INFO 2018-05-23 11:15:33,455 metasv.main          First level merging for DUP for tool Pindel
INFO 2018-05-23 11:15:34,015 metasv.main          Inter-tool Merging SVs of type DUP
INFO 2018-05-23 11:15:36,498 metasv.main          Processing SVs of type INV
INFO 2018-05-23 11:15:36,498 metasv.main          Intra-tool Merging SVs of type INV
INFO 2018-05-23 11:15:36,499 metasv.main          First level merging for INV for tool Pindel
INFO 2018-05-23 11:15:39,584 metasv.main          Inter-tool Merging SVs of type INV
INFO 2018-05-23 11:15:51,106 metasv.main          Processing SVs of type DEL
INFO 2018-05-23 11:15:51,107 metasv.main          Intra-tool Merging SVs of type DEL
INFO 2018-05-23 11:15:51,107 metasv.main          First level merging for DEL for tool Pindel
INFO 2018-05-23 11:16:02,070 metasv.main          Inter-tool Merging SVs of type DEL
INFO 2018-05-23 11:16:48,331 metasv.main          Processing SVs of type INS
INFO 2018-05-23 11:16:48,334 metasv.main          Intra-tool Merging SVs of type INS
INFO 2018-05-23 11:16:48,335 metasv.main          First level merging for INS for tool Pindel
INFO 2018-05-23 11:16:49,602 metasv.main          Inter-tool Merging SVs of type INS
INFO 2018-05-23 11:16:54,107 metasv.main          Output merged VCF without assembly 
INFO 2018-05-23 11:18:05,468 metasv.main          ('DEL', 'LowQual', 'IMPRECISE', ('Pindel',)):4990
INFO 2018-05-23 11:18:05,468 metasv.main          ('DEL', 'LowQual', 'PRECISE', ('Pindel',)):27052
INFO 2018-05-23 11:18:05,468 metasv.main          ('DUP', 'LowQual', 'IMPRECISE', ('Pindel',)):188
INFO 2018-05-23 11:18:05,468 metasv.main          ('DUP', 'LowQual', 'PRECISE', ('Pindel',)):1671
INFO 2018-05-23 11:18:05,469 metasv.main          ('INS', 'LowQual', 'IMPRECISE', ('Pindel',)):429
INFO 2018-05-23 11:18:05,469 metasv.main          ('INS', 'LowQual', 'PRECISE', ('Pindel',)):3845
INFO 2018-05-23 11:18:05,469 metasv.main          ('INV', 'LowQual', 'IMPRECISE', ('Pindel',)):849
INFO 2018-05-23 11:18:05,469 metasv.main          ('INV', 'LowQual', 'PRECISE', ('Pindel',)):8906
INFO 2018-05-23 11:18:30,656 metasv.main          Clean up pybedtools
INFO 2018-05-23 11:18:33,349 metasv.main          All Done!
</pre>
+ le vcf obtenu semble ok. on a POS, SVLEN. revoir avec Francois et Christine en meme temps que le formatage du vcf de Lumpy.

h3. MetaSV fonctionne sur des entrées de Pindel sans Spades. testons maintenant si MetaSV fonctione sur des entrées de Pindel en y ajoutant juste l'assemblage.

l'erreur précédente vient aussi avec un : 

appelée un floating point error 

Solution proposée : indexer avec samtools faidx (toutes nos données càd la ref => exist et produire des données uniquemet indexées avec du samtools faidx)

### test d'entrées Pindel générées récemment
 
les entrées de Pindel testées sur MetaSV on été générées avant nous. Pindel est deja intégré alors il ne sera pas intégré mais nous devons quand meme faire un test pour savoir si des sorties de Pindel générées récemment par Toggle sont bien prises par MetaSV. En même temps, on peut les utiliser pour tester Spades et AGE dans MetaSV car les bam utilisés viennent d'alignement bwa mem. 

On essaye de générer des sorties de Pindel avec Toggle avec cette config : 

<pre>
# config file for pindel results from a set of bam files

$order
1=pindel

#PUT YOUR OWN SCHEDULER CONFIGURATION HERE
#Example for SGE
$sge
-q bioinfo.q
-b Y
-pe ompi 2

$scp
/scratch

$pindel
</pre>

on a les erreurs suivantes :
 
amad_bam2pindel_2bam_from_bwamem.o1202219  sur le /home/adiouf/
<pre>
ls: impossible d'accéder à /home/adiouf/adiouf_tools/TOGGLe_trials32_bam2pindel_full_2_bwamem/output/AX227/1_pindel/*: Aucun fichier ou dossier de ce type
ANALYSIS ABORTED... Look at /home/adiouf/adiouf_tools/TOGGLe_trials32_bam2pindel_full_2_bwamem/TOGGLE_24-05-2018-16_07_log.e

ERROR: toolbox::readDir : Can't open the directory /home/adiouf/adiouf_tools/TOGGLe_trials32_bam2pindel_full_2_bwamem/output/AX227/1_pindel/*

 at /usr/local/TOGGLE-0.3.6/modules/toolbox.pm line 90.
        toolbox::exportLog("ERROR: toolbox::readDir : Can't open the directory /home/adio"..., 0) called at /usr/local/TOGGLE-0.3.6/modules/toolbox.pm line 361
        toolbox::readDir("/home/adiouf/adiouf_tools/TOGGLe_trials32_bam2pindel_full_2_b"...) called at /usr/local/TOGGLE-0.3.6/toggleGenerator.pl line 677
</pre>

AX227_schedulerScript.sh.e1202220 sur le /home/adiouf/ :
<pre>
Undefined subroutine &pindel::pindelConfig called at /home/adiouf/adiouf_tools/TOGGLe_trials32_bam2pindel_full_2_bwamem/toggleBzz.pl line 389.
</pre>

TOGGLE_24-05-2018-16_07_log.e dans le repertoire TOGGLe de sortie :
<pre>
ERROR: toolbox::readDir : Can't open the directory /home/adiouf/adiouf_tools/TOGGLe_trials32_bam2pindel_full_2_bwamem/output/AX227/1_pindel/*
</pre>


TOGGLE_24-05-2018-16_07_log.o sur le /home/adiouf/ : 
<pre>
#########################################
INFOS: TOGGLE analysis starts 
#########################################

INFOS: /usr/local/TOGGLE-0.3.6/toggleGenerator.pl : Command line : /usr/local/TOGGLE-0.3.6/toggleGener
ator.pl -d /home/adiouf/adiouf_tools/data_test/full_2_bwamem/ -c /home/adiouf/adiouf_tools/config_file
s/toggle.config32_bam2pindel.txt -o /home/adiouf/adiouf_tools/TOGGLe_trials32_bam2pindel_full_2_bwamem
 -r /home/adiouf/adiouf_tools/REFERENCE/MSU7.fa -nocheck -report

INFOS: Your output folder is /home/adiouf/adiouf_tools/TOGGLe_trials32_bam2pindel_full_2_bwamem

INFOS: the current version of TOGGLE is Release 0.3.6, 22nd of February, 2018

#########################################
INFOS: Software version/location 
#########################################

TOGGLE : /usr/local/TOGGLE-0.3.6 : Release 0.3.6, 22nd of February, 2018
NOTE: The Latest version of TOGGLE (Release 0.3.6, 22nd of february, 2018) is available at http://togg
le.southgreen.fr/


PINDEL : /usr/local/pindel-0.2.4/pindel : Pindel version 0.2.5b9, 20160729.

#########################################
INFOS: Data checking 
#########################################

INFOS: toolbox::checkInitialDirContent : The directory /home/adiouf/adiouf_tools/data_test/full_2_bwam
em/ contain only files

INFOS : /usr/local/TOGGLE-0.3.6/toggleGenerator.pl : Transferring /home/adiouf/adiouf_tools/TOGGLe_tri
als32_bam2pindel_full_2_bwamem/output/AX227.PICARDTOOLSSORT.bam to /home/adiouf/adiouf_tools/TOGGLe_tr
ials32_bam2pindel_full_2_bwamem/output/AX227

INFOS : /usr/local/TOGGLE-0.3.6/toggleGenerator.pl : Transferring /home/adiouf/adiouf_tools/TOGGLe_trials32_bam2pindel_full_2_bwamem/output/BX227.PICARDTOOLSSORT.bam to /home/adiouf/adiouf_tools/TOGGLe_trials32_bam2pindel_full_2_bwamem/output/BX227

#########################################
INFOS: Generating reference index if requested 
#########################################

INFOS: checkFormat::checkFormatFasta : The file /home/adiouf/adiouf_tools/TOGGLe_trials32_bam2pindel_full_2_bwamem/referenceFiles/MSU7.fa is a FASTA file

#########################################
INFOS: Generating graphical view of the current pipeline 
#########################################

INFOS : /usr/local/TOGGLE-0.3.6/toggleGenerator.pl : onTheFly::generateGraphviz is creating the graphical view of the current pipeline.

INFOS: toolbox::run : dot -Tpng -o/home/adiouf/adiouf_tools/TOGGLe_trials32_bam2pindel_full_2_bwamem/togglePipeline.png /home/adiouf/adiouf_tools/TOGGLe_trials32_bam2pindel_full_2_bwamem/togglePipeline.dot


#########################################
INFOS: Running individual pipeline script 
#########################################

INFOS: onTheFly::generateScript : The script /home/adiouf/adiouf_tools/TOGGLe_trials32_bam2pindel_full_2_bwamem/toggleBzz.pl has been generated

INFOS: /usr/local/TOGGLE-0.3.6/toggleGenerator.pl : Correctly launched for AX227 in qsub mode through the command:
        qsub -q bioinfo.q -b Y -pe ompi 2 /home/adiouf/adiouf_tools/TOGGLe_trials32_bam2pindel_full_2_bwamem/schedulerJobs/AX227_schedulerScript.sh

INFOS: /usr/local/TOGGLE-0.3.6/toggleGenerator.pl : Correctly launched for BX227 in qsub mode through the command:
        qsub -q bioinfo.q -b Y -pe ompi 2 /home/adiouf/adiouf_tools/TOGGLe_trials32_bam2pindel_full_2_bwamem/schedulerJobs/BX227_schedulerScript.sh


#########################################
JOBS SUMMARY
#########################################

---------------------------------------------------------
Individual      JobID   ExitStatus
---------------------------------------------------------
AX227   1202220 Normal
BX227   1202221 Normal
---------------------------------------------------------

ERROR: toolbox::exportLog : Look at /home/adiouf/adiouf_tools/TOGGLe_trials32_bam2pindel_full_2_bwamem/TOGGLE_24-05-2018-16_07_log.e for more infos
ANALYSIS ABORTED
</pre>

sur un essai avec une config différente, on a :

la config toggle.config32_bam2pindel.txt : 
<pre>
# config file for pindel results from a set of bam files

$order
1000=pindel

#PUT YOUR OWN SCHEDULER CONFIGURATION HERE
#Example for SGE
$sge
-q bioinfo.q
-b Y
-pe ompi 2

$scp
/scratch

$pindel
</pre>

 amad_bam2pindel_2bam_from_bwamem.o1202255 sur le /home/adiouf/ :

<pre>
grep: /home/adiouf/adiouf_tools/TOGGLe_trials32_bam2pindel_full_2_bwamem_index1000/output/output_log.e: Aucun fichier ou dossier de ce type
Use of uninitialized value $lastOrder in concatenation (.) or string at /usr/local/TOGGLE-0.3.6/toggleGenerator.pl line 746.
Use of uninitialized value $lastOrder in hash element at /usr/local/TOGGLE-0.3.6/toggleGenerator.pl line 746.
Use of uninitialized value in concatenation (.) or string at /usr/local/TOGGLE-0.3.6/toggleGenerator.pl line 746.
ls: impossible d'accéder à /home/adiouf/adiouf_tools/TOGGLe_trials32_bam2pindel_full_2_bwamem_index1000/output/_/*: Aucun fichier ou dossier de ce type
ANALYSIS ABORTED... Look at /home/adiouf/adiouf_tools/TOGGLe_trials32_bam2pindel_full_2_bwamem_index1000/TOGGLE_24-05-2018-16_46_log.e

ERROR: toolbox::readDir : Can't open the directory /home/adiouf/adiouf_tools/TOGGLe_trials32_bam2pindel_full_2_bwamem_index1000/output/_/*

 at /usr/local/TOGGLE-0.3.6/modules/toolbox.pm line 90.
        toolbox::exportLog("ERROR: toolbox::readDir : Can't open the directory /home/adio"..., 0) called at /usr/local/TOGGLE-0.3.6/modules/toolbox.pm line 361
        toolbox::readDir("/home/adiouf/adiouf_tools/TOGGLe_trials32_bam2pindel_full_2_b"...) called at /usr/local/TOGGLE-0.3.6/toggleGenerator.pl line 749
</pre>

Global_schedulerScript.sh.o1202256 sur le /home/adiouf/ est :
<pre>
vide
</pre>


 Global_schedulerScript.sh.e1202256 sur le /home/adiouf :

<pre>
Undefined subroutine &pindel::pindelConfig called at /home/adiouf/adiouf_tools/TOGGLe_trials32_bam2pindel_full_2_bwamem_index1000/toggleMultiple.pl line 389.
</pre>

TOGGLE_24-05-2018-16_46_log.e dans le repertoire de sortie :

<pre>
ERROR: toolbox::readDir : Can't open the directory /home/adiouf/adiouf_tools/TOGGLe_trials32_bam2pindel_full_2_bwamem_index1000/output/_/*
</pre>

TOGGLE_24-05-2018-16_46_log.o dans le repertoire de sortie :

<pre>
#########################################
INFOS: TOGGLE analysis starts 
#########################################

INFOS: /usr/local/TOGGLE-0.3.6/toggleGenerator.pl : Command line : /usr/local/TOGGLE-0.3.6/toggleGenerator.pl -d /home/adiouf/adiouf_tools/data_test/full_2_bwamem/ -c /home/adiouf/adiouf_tools/config_files/toggle.config32_bam2pindel.txt -o /home/adiouf/adiouf_tools/TOGGLe_trials32_bam2pindel_full_2_bwamem_index1000 -r /home/adiouf/adiouf_tools/REFERENCE/MSU7.fa -nocheck -report

INFOS: Your output folder is /home/adiouf/adiouf_tools/TOGGLe_trials32_bam2pindel_full_2_bwamem_index1000

INFOS: the current version of TOGGLE is Release 0.3.6, 22nd of February, 2018

#########################################
INFOS: Software version/location 
#########################################

TOGGLE : /usr/local/TOGGLE-0.3.6 : Release 0.3.6, 22nd of February, 2018
NOTE: The Latest version of TOGGLE (Release 0.3.6, 22nd of february, 2018) is available at http://toggle.southgreen.fr/


PINDEL : /usr/local/pindel-0.2.4/pindel : Pindel version 0.2.5b9, 20160729.

#########################################
INFOS: Data checking 
#########################################

INFOS: toolbox::checkInitialDirContent : The directory /home/adiouf/adiouf_tools/data_test/full_2_bwamem/ contain only files

#########################################
INFOS: Generating reference index if requested 
#########################################

INFOS: checkFormat::checkFormatFasta : The file /home/adiouf/adiouf_tools/TOGGLe_trials32_bam2pindel_full_2_bwamem_index1000/referenceFiles/MSU7.fa is a FASTA file

#########################################
INFOS: Generating graphical view of the current pipeline 
#########################################

INFOS : /usr/local/TOGGLE-0.3.6/toggleGenerator.pl : onTheFly::generateGraphviz is creating the graphical view of the current pipeline.

INFOS: toolbox::run : dot -Tpng -o/home/adiouf/adiouf_tools/TOGGLe_trials32_bam2pindel_full_2_bwamem_index1000/togglePipeline.png /home/adiouf/adiouf_tools/TOGGLe_trials32_bam2pindel_full_2_bwamem_index1000/togglePipeline.dot


#########################################
 INFOS: Running multiple pipeline script
#########################################

INFOS: onTheFly::generateScript : The script /home/adiouf/adiouf_tools/TOGGLe_trials32_bam2pindel_full_2_bwamem_index1000/toggleMultiple.pl has been generated

INFOS: /usr/local/TOGGLE-0.3.6/toggleGenerator.pl : Correctly launched for Global in qsub mode through the command:
        qsub -q bioinfo.q -pe ompi 2 -b Y /home/adiouf/adiouf_tools/TOGGLe_trials32_bam2pindel_full_2_bwamem_index1000/schedulerJobs/Global_schedulerScript.sh


#########################################
JOBS SUMMARY
#########################################

---------------------------------------------------------
Individual      JobID   ExitStatus
---------------------------------------------------------
global  1202256 Normal
---------------------------------------------------------

ERROR: toolbox::exportLog : Look at /home/adiouf/adiouf_tools/TOGGLe_trials32_bam2pindel_full_2_bwamem_index1000/TOGGLE_24-05-2018-16_46_log.e for more infos
ANALYSIS ABORTED 
</pre>
## Lumpy en entrée
h1. Lumpy a été utilisée auparavant dans MetaSV par une équipe qui avait faite Metasv(Lumpy,Manta et CNVkit)

* On ne peut pas faire un MetaSV (breakdancer, pindl, breakseq et CNVnator (CNVnator difficle à installer. On se fixe comme objectif de faire un metasv (Lumpy, breakdancer et pindel).

* Etudions ici comme mettre les entrées de Lumpy dans MetaSv.

Voici la commande de MetaSv qui prenait les donnees de Pindel sans erreur

<pre>
run_metasv.py --pindel_native ../../data_test/output_laura/pin/iso/28juin_* --lumpy_vcf ../../lumpy_test/multi/samples_AB.orfrg.vcf --reference ../../REFERENCE_idx_faidx/MSU7.fa --outdir out --sample pin_bk_laura --disable_assembly
</pre>

Resultat : 
> we have a vcf with variations entries
> cependant des erreurs "ERROR (date) metasv.sv_interval Ignoring record due to missing SVTYPE" sont mpontrées sur le terminal
> ceci est dû au fait que Lumpy n'annote pas ses translocations CTX et ITX. SVTYPE a alors comme valeur les coordonnées de la 2nd extrémité du breakpoint. Mohoyuddin confirme que les translocations de Lumpy ne sont pas supportées pour le moment (https://www.bountysource.com/issues/38763941-lumpy-translocations-ignored-by-metasv). Dan notre plan général, Breakdancer fournit des translocations alors on peut se tenir à celles-ci pour le moment.

proposition : essayer maintenant de lancer MetaSV avec des entrées de Lumpy, Pindel, et breakdancer 1.4.5. 

## complèter la ligne de command de Lumpy

* Pour enrichir la ligne de commande de MetaSV après que Lumpy aura fonctionné dessus : https://www.bountysource.com/issues/31414238-object-has-no-attribute-length-in-the-last-step-output-final-vcf-file

* plus d'options qui marchent : https://github.com/bioinform/metasv/issues/117

d'autres options qui marchent : https://www.bountysource.com/issues/31414238-object-has-no-attribute-length-in-the-last-step-output-final-vcf-file

## tester Spades (SCA) et AGE (assemblade)

lets try with the same command that worked for Pindel alone no spades no age
+we take out of it the --disable_assembly option otherwise disable_assembly=True
+we add the path to AGE because it is in charge of the assembly
<pre>
run_metasv.py --pindel_native ../../data_test/output_laura/pin/iso/28juin_* --reference ../../REFERENCE_idx_faidx/MSU7.fa --outdir out --sample pin_bk_laura --age /usr/local/AGE-1.0/age_align
</pre>

Résultat :Spades executable not specified
+seems that Spades and AGE go together on this one

lets retry by adding Spades
<pre>
run_metasv.py --pindel_native ../../data_test/output_laura/pin/iso/28juin_* --reference ../../REFERENCE_idx_faidx/MSU7.fa --outdir out --sample pin_bk_laura --age /usr/local/AGE-1.0/age_align --spades /usr/local/SPAdes-3.11.1/bin/spades
</pre>

Resultats : 
+l'assemblage semble s'etre bien passé. cependant à la fin, on a une erreur au moment où l'index de l'assemblage doit etre construit. 
+ Building mate dictionary from 0 reads error (verifier
> +idée : si spades puisqu'il utilise les soft clip requires du bam from bwa mem, il faudrait reessayer cette commande prenant spades avec des sortires de pindel venant de bam produit par du bwa mem.
> +verifier la version de Spadesutilisée et la comparer avec celles conseillée

> + si ces deux solutions ne fonctionnent pas, exlure spades de Metasv

Nous allons maintenant relancer metasv sur un bam venant de bwa mem (sans l'option -M au fait) : 

<pre>
run_metasv.py --reference ../../REFERENCE_idx_faidx/MSU7.fa --bam ../../data_test/full_2_bwamem/AX227.PICARDTOOLSSORT.bam --boost_sc --outdir out --sample spades_AGE_only --age /usr/local/AGE-1.0/age_align --spades /usr/local/SPAdes-3.11.1/bin/spades.py --max_ins_intervals 500000 --min_support_ins 2 --isize_mean 435 --isize_sd 76
</pre>

* remplacer --boost_ins par --boost_sc 
* reclame un index pour le bam : faire un samtools index bam bam.bai
* revoir le chemin de SPAdes : les bons chemins = spades.py et age_align
* run en cours sur un ind complet (l'auteur rapporte que cela prend du temps, proposer de lancer le run des merging en options pour les plus pressés)
 
# Evolution globale sur MetaSV
h1. Running examples using a small sample (20 000reads input of one individual)

* *Complete run of MetaSV using all 4 SV detectors (BreakDancer, BreakSeq, CNVnator, Pindel) soft-clips based analysis to enhance insertion detection, and local assembly to improve breakpoint resolution (SPAdes, AGE).*

* *Only merging output of 4 SV detectors (BreakDancer, BreakSeq, CNVnator, Pindel) without further soft-clips based analysis or local assembly.*

> Nous pourrions lancer ces deux analyses avec les données produites par Laura pour BreakDancer et Pindel.


* Breakseq n'est pas monté haut dans notre préselection bibliographique. => -Breakseq-

* CNVnator est difficile à installer => -CNVnator-

* Breakdancer est présent dans sa version  1.1.2 dans TOGGLe 0.3.6 or MetaSV n'accepte pas le formatage des sorties de cette version de Breakdancer => tester breakdancer 1.4.5 qui semble avoir un bon formatage

* Pindel => Pindel sort un vcf actuellement mais rencontre des erreurs => revoir la ligne de commande et les options 

* Des gens de bcbio (https://github.com/bioinform/metasv/pull/55) ont été dans la même situation que nous : ils veulent essayer MetaSv mais n'ont pas tous les softs d'entrée => ils ont fait mis alors en entrée Lumpy, Manta et CNVkit. On pourrait faire de même mais en mettant Lumpy, Pindel, breakdancer 1.4.5. => tester les entrées de Lumpy, tester si breakdancer 1.4.5 donne une sortie et si cette sortie est pris par MetaSV, et donr une bonne ligne de commande pôur Pindel

A ce point :
* MetaSV accepte les sorties de Lumpy, Pindel et breakdancer 1.4.5 en entrée et fournit un vcf.
* Spades et AGE fonctionne mais une erreur est rencontrée avec SPAdes et il faudrait revoir la version de pyvcf appelée. la 0.6.7 est recommandée par les auteurs
* Après avoir resolu cette erreur, calculer la spécifité et la sensibilité pour comparer avec ce qu'il y'a deja dans Toggle afin de motiver l'integration puis passer à l'integation 

# tester Lumpy, Pindel et Breakdancer 1.4.5 en entrée
Voici la commande de MetaSv qui prenait les donnees de lumpyet pindel sans erreur (support des CTX et ITX non ajouté mais Breakdancer en fournit)

Nous allons utiliser celle-ci et y ajouter ce qu'il faut pour les entrées de breakdancer 1.4.5
<pre>
run_metasv.py --pindel_native ../../data_test/output_laura/pin/iso/28juin_* --lumpy_vcf ../../lumpy_test/multi/samples_AB.orfrg.vcf --breakdancer_native ../../breakdancer145/tryouts/now/AB227_BK145_trial1.ctx --reference ../../REFERENCE_idx_faidx/MSU7.fa --outdir out_test2 --workdir work_test2 --sample lum_pin_bk --disable_assembly
</pre>

works: vcf obtenu avec DEL, INS, DUP, INV, CTX et ITX

 