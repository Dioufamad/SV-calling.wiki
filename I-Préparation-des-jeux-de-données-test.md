# Générer les fichiers sam/bam
Description

Creer dossier AMAD :
lancer toggle sur les données fastq-raw dans un dossier MAPPING-WITH-TOGGLE

- repertoire donnees brutes fastq
- fichier configuration (a telecharger sur le site)
- reference
Rq : -report -nockeck

h1. Analyse des données : des Fastq aux SAM

h2. Qualité

# Analyse qualité des reads => on utilise : FastQC
<pre>
fastqc <fastq-file>
</pre>
# Nettoyage des reads et retrait adaptateurs si besoin => cutadapt
R1 : 
<pre>
ACACTCTTTCCCTACACGACGCTCTTCCGATCT
</pre>
R2 :
<pre>
TCTAGCCTTCTCGCAGCACATCCCTTTCTCACA
</pre>
Comande:
<pre>
cutadapt -b adapt_R1 -B adapt_R2 -q 30,30 -m 35 -o R1_nettoye -p R2_nettoye fichierR1.fastq fichierR2.fastq
</pre>

* Paramètre(s) :
-b : séquence de l'adapateur à retirer de l'extrémité 3' ou 5' des reads R1
-B : séquence de l'adapateur à retirer de l'extrémité 3' ou 5' des reads R2
-q : qualité minimale requise pour un read (30 pour l'extrémité 5' et 30 pour l'extrémité 3'
-m : taille minimale pour un read (35bp)
-o : sortie où se trouve les R1 après nettoyage
-p : sortie où se trouve les R2 après nettoyage
A la fin : Les 2 fichiers d'entrée contenant respectivement les reads R1 et les R2

NB : les 20 fichiers .fq de Laura ont déja les adaptateurs enlevés. Preuve : ces 2 commandes suivantes ne donnent aucun résultat. on peut passer en supposant que la commande les ayant enlevés a aussi enlevé les bases de basse qualité (reverifier les fastqc.html pour cela).
<pre>
grep ACACTCTTTCCCTACACGACGCTCTTCCGATCT *
</pre>
<pre>
grep TCTAGCCTTCTCGCAGCACATCCCTTTCTCACA *
</pre>

h2. Mapping

* paired-reads => (bwa aln, bwa sampe) avec options par defaut sortie = SAM (Sequence Alignement Map)
NB: Le choix est donné entre fair un bwa  mem et un bwa aln puis bwa sampe. faire (bwa aln -> bwa sampe) est choisi ici car mem est surtout pour un gain de temps mais reste moins précis que (aln -> sampe). Or nous préférons ici cette précision à cet infime gain de temps.

+Prototype :+
<pre>
bwa aln ref.fa short_read.fq > aln_sa.sai
bwa sampe -r ‘@RG\tID:foo\tSM:bar’ ref.fa aln_sa1.sai aln_sa2.sai read1.fq read2.fq > aln-pe.sam
</pre>
+Commandes :+
-r = STR Specify the read group in a format like ‘@RG\tID:foo\tSM:bar’. [null] (sampe)
ID = id name for the readgroup 
SM = sample name
LB = label? dunno about this one
PL = platform
lien vers doc bwa (http://bio-bwa.sourceforge.net/bwa.shtml)
+Vraiment fait :+
<pre>

</pre>

* +Un fichier SAM contient :+ 
<pre>
@SQ SN:Chr1 LN:43270923
@SQ SN:Chr2 LN:35937250
@SQ SN:Chr3 LN:36413819
------------------------
r001 Chr1 ref 7 30 8M2I4M1D3M = 37 39 TTAGATAAAGGATACTG *
r002 Chr1 ref 9 30 3S6M1P1I4M * 0 0 AAAAGATAAGGATA *
r003 Chr1 ref 9 30 5S6M * 0 0 GCCTAAGCTAA * SA:Z:ref,29,-,6H5M,17,0;
r004 Chr2 ref 16 30 6M14N5M * 0 0 ATAGCTTCAGC *
</pre>

@SQ SN :ref LN :45 = Entête (SQ : séquence du génome, LN : longueur)
Colonnes :
1 : QNAME (nom de la séquence)
2 : TAG (16 : reverse complémentaire du read a été mappé, 4 : le read n'est pas mappé, 0 : le read
est mappé dans le bon sens)
3 : Chromosome
4 : Position de mapping
Dernière colonne se trouve l'OPT (Optional fields) :
NM :i :0 : mappe parfaitement au génome (NM : number of mismatch par rapport au génome).
XT :A :U (U pour unique) pas d'ambiguité, le read est mappé qu'à un seul endroit dans le génome.

* analyse qual alignement => samtools flagstat (permet d'avoir nbre de reads n'ayant pas mappés, info nice dans detection SV)

* Conversion SAM en BAM (Binary Alignement Map) => samTools view 

* +utiliser tout ceci pour construire un config_file de TOGGLe+

h1. Utiliser TOGGLe

* exemple de module lançant un outil dans rapport de Laura P37
* lancer TOGGLe 
<pre>
toggleGenerator.pl -d DIR -r FILE -o DIR -c FILE
</pre>
+Paramètre(s) :+
-d : Répertoire contenant les chiers d'entrée (SAM/BAM/vcf,etc.)
-r : Fichier contenant la référence
-o : Répertoire de stockage des résultats générés.
-c : Fichier de configuration
-nocheck : by default checks if given formats for input files are correct. This option allows to skip this step
-report : generate pdf report


* travail de TOGGLe:
# lecture + verif config_file pour valider le pipeline
# indexe la ref
# creation arborescence pour gestion output files
# generation du code à la volée, outils par individu dabord (ex: fastqc) puis les outils multi-individus (LUMPY)
# creation dossier finalResults

* Comprendre un fichier de configuration d'une analyse avec TOGGLe :
il s'agit d'un fichier texte que l'outil Toggle va lire et puiser les paramètres dont il a besoin pour effectuer l'analyse 
<pre>
#Ceci est un commentaire. On peut mettre ici une description de l'analyse visée. Ex : lets mock up a config file to generate with TOGGLe the desired bam files for our SV detection

#dans cette section est listée, les outils qui vont etre utilisés. 
#avec les index de 1 à 999 sont listés la suite des analyes à lancer en parallèle entre les échantillons : si on a 4 echantillons, 4 suites de Fastqc à samtoolsflagstat seront lancées, une pour chaque échantiloon. #avec les index à partir de 1000 se trouvent les analyses à lancer successivement. il s'agit d'habitude d'analyse de diversité à effectuer donc sur tous nos échantillons t donc une seule suite sera lancé 
$order
1=fastqc
2=cutadapt
3=fastqc
4=bwaAln
5=bwaSampe
6=picardToolsSortSam
7=samtoolsflagstat
1000 : breakdancer

#cette section liste les index des étapes à pour lesquels on veut demander la supression des fichiers resultats après leur utilisation. Ceci permet de se débarasser de fichiers intermediaires avant la fin de l'analyse. Par princip, le nettoyage des fichiers resultant d'une etape n est faite juste après l'étape n+2.
$cleaner
2
4
5

#PUT YOUR OWN SCHEDULER CONFIGURATION HERE
#Example for SGE
$sge  
-q bioinfo.q     #choix de la queue sur laquellelancer les analyses
-b Y   # lancer une commande cmd avec le cluster de l'ird se fait avec qsub -b y cmd1. ceci vient donc completer cette commande. qsub sera mis avant notre script de lancement. la commande cm1 sera composée avec les fichiers indiqués par des chemins dans le script et les analyses précisées dans le fichier de config de TOGGLe.

#ceci permet de d'indiquer à Toogl où checher les fichiers d'analyse pour les rapatrier dans un dossier /home/user pour conservation des résultats
$scp
/scratch

#à partir de là, on customise pour certaines analyses les options à utiliser en mettant un "$" suivi du nom de l'analyse. Cela est suivi par les options à modifier
$cutadapt
-O=10
-m=35
-q=30,30
# Adaptator1 is removed in the forward (-b) and reverse (-B) reads (5' and 3' position)
-b ACACTCTTTCCCTACACGACGCTCTTCCGATCT -B ACACTCTTTCCCTACACGACGCTCTTCCGATCT
# Same traitement is done for the forward adaptator sequence
-b TCTAGCCTTCTCGCAGCACATCCCTTTCTCACA -B TCTAGCCTTCTCGCAGCACATCCCTTTCTCACA

$bwa aln

$bwa sampe

$picardToolsSortSam
SORT_ORDER=coordinate
VALIDATION_STRINGENCY=SILENT
CREATE_INDEX=TRUE
</pre>

* Comprendre un script de lancement d'une analyse avec TOGGLe : 

<pre>

</pre>

*Process to launch a job from already existing files: 
> set up your samples (which ones and where they are?)
> if your ref changed, set it up
> set up your config file ()
> set up your lauching script (job name, sample dir, dest dir, confi file, permissions)
> verify if your output folder doesnt exist 

h3. A comprendre dans TOGGLe :
* connaitre les options
* fabriquer un conf_file
* comprendre le système de log (global et par étape avec un .o et un  .e à chaque fois)

h1. Log des essais effectués et résultats:

*Nous disposons :*

> de reads de séquençage de 2ème génération pour 10 individu d riz kasalath (20 fichiers .fastq car R1.fastq et R2.fastq pour chaque individu) 
> d'une séquence qui est le génome de référence pour les analyses de diversité sur ce riz kasalath
d'un hpc (high performance cluster) sur lequel on peut faire nos analyses avec une limite en memoire et performance plus relevée)

> Nous allons utiliser des manipulations sur ces données en étant sur ce cluster pour tester nos outils. 

h3. Premiers essais

> *Comprendre l'organisation du cluster :* de manière résumée, à la connection au cluster, on arrive à un zone "maitre". Elle sert à gérer le cluster et des analyses ne sont pas autorisées a y être faites. Elle permet dacceder aux espaces physique de stockage des données (les nas 1, 2 et 3) et d'invoquer des coeurs de calcul (node 1 à 20 et quelques)



> on dispose d'un repertoire /user qui se trouve dans /home. /home est synchronisé à travers tous les nas 1 2 et 3; il est donc visible et navigable en se connectant à tout nas. on préférera y acceder par le nas 1.  
> les données se trouvent sur le nas 3 du cluster. On crée dans notre home un repertoire /Sv_trials1 pour y copier les données. on se retrouve avec le contenu suivant : 
> !arb_SV_trials1.png!
> Le repertoire FASTQ-RAW-2MOD contient les 20 .fastq de nos 10 individus. 
> !arb_FASTQ-RAW-2MOD.png! 
> Un scp a été fait du nas3 au nas 1 pour les avoir. Aux premières analyses, on est tenté de décomresser les .fastq.gz cependant on se rend vite compte que cela n'est pas nécessaire car Toggle les reconnait même sous forme compressée
> Le reprtoire FASTQ-RAW-MINI contient 6 .fastq limités à 40 000 lignes (donc 3 individus)
> !arb_FASTQ-RAW-MINI.png! 
> il s'agit d'une version de tests rapides de nos données. Pour créer de tels fichiers, il faut se rappeler que les fichier .fastq sont des successions de 4 lignes. En coupant le fichier d'origine, il faudrait donc couper à un multiple de 4 d'où 40 000 lignes. 
> Le repertoire REFERENCE : ne contient que le fichier de la sequence de reference utilisé par exemple pour les alignements.
> !arb_REFERENCE.png!
> elle est obtenue avec un scp qui a été fait du nas3 au nas 1.
> Pour chaque analyse que nous devons lancer avec TOGGLe, nous avonsbesoin d'un  fichier de configuration et d'un script .bash de lancement : 
> >  Le repertoire config_files est uilisé pour stocké les fichiers de configuration
> !arb_config_files.png!
> > Le repertoire config_files est uilisé pour stocké les scripts de lancement
> !arb_launch_files.png!

> Nous disposons pour le repertoire /home d'un quota de 100Go. Cetaines analyses pour faciliment donner des résultats occupant la moitié de ce quota. nous allons donc souvent devoir copier nos données non nécessaires dans l'immédiat mais à conserver en local. Cette copie est faisable avec des commandes scp ou rsync vers notre machine locale. Voir les 2 exemple ci-dessus ou les liens dans la partie [[Liens de culture]]
<pre>
se déplacer vers le repertoire local de stockage :
cd PALADIN/1PORT\ OF\ MIAMI/WS_NGS_SV/imported/

synchroniser avec rsync (noter comment comment on exclut un dossier):
rsync -arv --exclude=referenceFiles adiouf@bioinfo-nas.ird.fr:/home/adiouf/SV_trials1/TOGGLe_trials8 .
ou 
faire un secure copy avec scp pour copier tout un repertoire:
scp -r adiouf@bioinfo-nas.ird.fr:/home/adiouf/SV_trials1/TOGGLe_trials7/ .
</pre>
> Egalement, un repertoire 2transfer eput accueillir toute donnée que l'on voudra regrouper avec d'autres pour les copier en local d'une seule commande.

Maintenant que nos fichiers sont disponibles, nous allons juste poser des hypothèses et faire des tests
h3. hypothèses et tests : 

Les hypothèses sont gras, les tests sont des jobs (tests lancés sur le cluster) et R signfie résultat obtenu.

*Puis-je bien avoir des fichiers .bam (et leur index .bai) avec mes fichiers?*

* job 1172538 (TOGGLe_trials1): du fastqc au bam ordonné sur AX227mini_1 et AX227mini_2 (des scripts limités aux 40000 1eres lignes).
> R: i have my final bam and its index (bai)
*En testant plusieurs individus, ai-je plusieurs .bam ou un seul .bam résultant d'une eventuelle fusion? *
* job 1172674 (TOGGLe_trials2): du fastqc au bam ordonné sur AX227mini_1 et AX227mini_2, les 2 BX_mini, et les 2 CX_mini (des scripts limités aux 40000 1eres lignes).
> R: jai pour chaque individu (2.fq) un bam 
*Si la generation de .bam est faite sur tous les 10 individus, en combiende temps ils peuvent être obtenus?*
* job 1172765 (TOGGLe_trials3): all the 10 individuals meaning 20 fastq used to generate bam files (codename : allbam2_amad)
> R: cela ne prend pas plus de 4h de temps pour tous les run.
*Qu'elles sont les étapes qui enlèvent des reads de nos .bam après l'alignement?*
* job 1173669 (TOGGLe_trials4): des flagstat ponctuels après chaque étape pour vérifier les reads alignés et non alignés (with toggle.config4.txt et les fq _mini)  
> R: les bam avant le samtoolsview ont les ifos sur tous les reads. I learned that not to use samtoolsview option -f=0x02 if i want bam files with more than just the properly mapped reads (thinking about the AS tools to test)
> Savoir lire le résultat d'un flagstat sur un .bam :
<pre>
=====================================================================
Sortie d'un bam avant l'option -f=0x02 d'un samtoolsview (toggletrials4):
20000 + 0 in total (QC-passed reads + QC-failed reads)   (nbre de reads analysés)
0 + 0 secondary
0 + 0 supplementary
0 + 0 duplicates
18479 + 0 mapped (92.40% : N/A)
20000 + 0 paired in sequencing      (la moitié de ce nbre est le nbre de paires)
10000 + 0 read1   (une des moitié est ici et elle manque si des reads sur ce nbre ne sont pas alignés)
10000 + 0 read2   (une des moitié est ici et elle manque si des reads sur ce nbre ne sont pas alignés)
17204 + 0 properly paired (86.02% : N/A)   --> <-- verticaly aligned au genome 
17960 + 0 with itself and mate mapped      both reads mapped to genome -->a<-- with a can be any distance
519 + 0 singletons (2.59% : N/A)    one reads of the paired end reads is mapped to the genome --> or <-- wherever it might be
598 + 0 with mate mapped to a different chr
255 + 0 with mate mapped to a different chr (mapQ>=5)
</pre>
!flagstat_reads.png!
<pre>
				--------------vs----------------
Sortie du meme bam après 'option -f=0x02 du samtoolsview :
17204 + 0 in total (QC-passed reads + QC-failed reads)
0 + 0 secondary
0 + 0 supplementary
0 + 0 duplicates
17204 + 0 mapped (100.00% : N/A)
17204 + 0 paired in sequencing
8602 + 0 read1
8602 + 0 read2
17204 + 0 properly paired (100.00% : N/A)
17204 + 0 with itself and mate mapped
0 + 0 singletons (0.00% : N/A)
0 + 0 with mate mapped to a different chr
0 + 0 with mate mapped to a different chr (mapQ>=5)
====> LESSON : after the samtoolsview, you got the boring version of the alignment. No discordants alignments. almost everything is flat. better use the bam that didnt endure a samtoolsview if we want to take advantage of the PEM,SR and even the AS tools.
=====================================================================
</pre>

*voir combien de reads sont enlevés par samtoolsview sur la totalité de nos données?*
--> job 1173670 (toggletrials5) : des flagstat ponctuels après chaque étape pour vérifier les reads alignés et non alignés (sur le grand jeu de données) 
> R: with toggle config4.txt, stopped because memory outage)
* A cette étape, essayons de nous repérer dans le plus large des workflow et donner les formats d'ntrée et sortie*
> FastQC : Entrée= .fastq Sortie= (1 .zip et 1.html)/.fastq en entrée
> Cutadapt : Entrée= 1 .fastq Sortie= le meme .fastq mais trimmé
> BwaAln : Entrée= (2 .fastqc, 1 .fa) Sortie= 2 .sai
> BwaSampe : Entrée= (1 .fa, 2 .sai, 2 .fastq) Sortie= 2.sam
> Samtoolsview : Entrée= 1 .sam Sortie= 1 .bam
> picardtoolssort : Entrée : 1 .bam Sortie : le meme .bam mais ordonné
> Samtoolssort : Entrée : 1 .bam Sortie : le meme .bam mais ordonné
> flagstat : Entrée : 1 .bam Sortie : les stat du .bam en entrée
> Samtoolsindex : Entrée : 1 .bam Sortie : l'index .bai de ce .bam en entrée
> *  R: on a ce batch d'analyses que l'on comprend bien, essayons de contruire un workflow pouvant nous permettre d'obtenir des .bam capturant le maximum de la diversité de nos 10 indivuds kasalath et qui peuvent être fourni à nos outils lors des tests.

