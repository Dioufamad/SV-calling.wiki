# Analyse de données de 2ème génération de séquençage
h1. Analyse de données de 2ème génération de séquençage

h2. Fichiers en entrée

Les données sont généralement des reads de 2nde Génération (short reads en paired-end d'Illumina par exemple)(courtes séquences).

Les fichiers en entrée sont : 
* au format .fastq et contiennent les reads du séquençage précédemment effectué. (avec les séquences qualité correspondantes)
* au format .fasta (il s'agit de la référence. pas de séquence qualité car on se réfère à elle et on la questionne pas)

Les noms des fichiers sont comme suit : Date_NomAppareil_Experience_Flowcell

h2. 1 - Récupération et préparation des données

Une analyse commence par 2 choses :  
* un besoin de certains résultats : on veux ici faire repertorier les snp et voir avec certains de ceux-ci comment la population se structure selon le sexe 
* et des données desquelles on part : on dispose de données que l'on place dans le cluster (on suppose ici qu'elles y sont déjà ou sinon les y mettre).

NB: le cluster ici est utilisé car il apporte les performances de calcul que mémoire que nécessitent nos analyses. La machine locale depuis laquelle on lance nos "jobs" n'est alors qu'une interface pour lancer et visualiser les résultats. Ainsi, celle-ci n'a plus nécessairement à etre extraordinairement puissante

h3. A) Connexion au cluster 

Pour se connecter au cluster de l'IRD, sur un terminal, faites :
<pre>
ssh votre_id_cluster@bioinfo-master.ird.fr
</pre>
puis donner votre mot de passe cluster (pas d'affichage en entrant les lettres mais pris en compte quand meme)

h3. B) Préparation d'un environnement de travail

Il est plus correct de créer des dossiers où nous manipulerons nos données :
* Créer un dossier général de travail : 
<pre>
mkdir /scratch/votre_travail
</pre>
* Se déplacer vers ce dossier
<pre>
cd /scratch/votre_travail
</pre>
* Créer 4 dossiers (1 pour la réference, 1 pour les données de séquençage, 1 pour les résultats intermédiaires, 1 pour les résultats finaux comme les fichiers BAM)
<pre>
mkdir reference data results resBam
</pre>

h3. C) Récupération des données

Nous allons ici aller chercher la reference et les données de séquençage où qu'ils puissent être pour les apporter dans notre dossir de travail.
*Ces données peuvent être trouvées sous format compressé. Pour les décompresser, faire :
<pre>
gzip -d *.gz
</pre>
NB: cette commande enlève les formats compressés originaux
Si elles sont d'autres emplacements du cluster, faire des cp. 
* pour la reference, 1 cp :
<pre>
cp /scratch/omics/data/reference.fa /scratch/votre_travail/reference/
</pre>
* pour avoir les .fastq , X cp pour X individus ou un cp pour tous les fichiers .fastq
<pre>
cp -r /scratch/omics/data/groupXi/* /scratch/votre_travail/data/
</pre>
ou
<pre>
cp source/*.fastq /scratch/votre_travail/data/
</pre>

h3. D) Analyse des reads (contrôle de qualité)

L'analyse des fichiers .fastq peut être faite avec l'outil FastQC.
* on peut le faire par fichier ou pour tous en meme temps
<pre>
fastqc data/R1.fastq -o results/
fastqc data/R2.fastq -o results/
</pre>
ou 
<pre>
fastqc data/*.fastq -o results/
</pre>
Explication :
-o [dossier]: dossier de sortie 
Faire ctrl+o pour aller dans le dossier tmp/votre_travail après voir les résultats

h3. E) Nettoyage

* Cette étape sert à nettoyer les jeux de données. Nous pouvons utiliser des outils tels que cutadapt ou trimmomatic. 

* Si les données sont de bonne qualité, cette étape n'est pas nécessaire. Aussi, certaines avis de chercheurs est qu'en nettoyant les données, on perd des données et cela n’améliore pas de beaucoup les résultats et donc autant ne pas faire le nettoyage.

h3. D) Analyse des reads éventuelle

* Si vous êtes amenés à effectuer un nettoyage, il faut penser à re-analysez les reads après nettoyage

h2. 2 - Alignement sur un génome de référence

L'objectif de l'alignement est de placer les reads en les bons endroits desquels ils viennent du génome en utilisant la référence et cela pour avoir une image d'ensemble des bases chez l'échantillon. Cette image d'ensemble sous formats de fichiers SAM/BAM peut être utilisée par certains outils pour décrire comment l'individu échantillon est différent de la référence.

h3. A) Indexation

* La tache d'alignement peut être accélérée par un index. Le principe de l'index est le meme que l'ordre des mots dans un dictionnaire : cet ordre rend l'approximation de la position d'un mot (un read) dans le livre (la référence) beaucoup plus rapide. 
*  on indexe notre référence grâce à BWA index:
<pre>
bwa index reference/reference.fa
</pre>

h3. B) Mapping (Alignement proprement dit)

* Maintenant nous allons aligner les reads sur le génome de référence qu'on vient d'indexer. Ici, les outils de mapping proposent divers paramètres. C'est à nous de faire le bon compromis entre précision et rapidité. 
* Pour faire le mapping, nous allons utiliser l'outil BWA-MEM:
<pre>
bwa mem -R '@RG\tID:SX\tSM:SX' reference/reference.fa data/le_fichier_R1.fastq  data/le_fichier_R2.fastq > results/SXalign.sam
</pre>

Explication : 
*'@RG\tID:SX\tSM:SX' est ici pour tagguer le SAM qui sera produit. X est à remplacer par un chiffre et donc ce chiffre, en restant pour le reste de l'analyse dans le nom du SAM, va indiquer de quels duo de fichiers .fastq il vient. NB: Cela suppose que sur un brouillon on notele chiffre et le duo de fichiers .fastq auquels il correspond.

h3. C) Conversion du fichier SAM en BAM

* Le fichier SAM obtenu du mapping est souvent de l'ordre du Giga donc lourd pour les prochaines analyses et les éventuel déplacements. Solution proposée : le convertir en un format moins lourd appelé BAM (Binary Alignement Map); se rappeler Binary -> binaire -> léger

* Pour effectuer cette étape, nous allons utiliser l'outil SAMtools

<pre>
samtools view -b -S -h -o resBAM/SXalign.bam results/SXalign.sam 
</pre>

Explication: 
* Dans cette commande, le fichier de sortie est défini avant le fichier d'entrée.
* -b: Convertir en fichier bam 
* -S: Le fichier d'entrée est un fichier sam 
* -h: Inclure le header 
* -o [fichier]: fichier de sortie 



h3. D) Ordonner le fichier BAM

Toujours dans le souci d'accélérer les prochaines analyses sur les BAM, on peut ordonner le fichier BAM produit dans l'étape précédente

<pre>
samtools sort resBAM/SXalign.bam resBAM/SXalign_sorted.bam
</pre>

h3. E) Indexation du fichier BAM

Vu que le fichier BAM sera utilisé par la suite par des outils qui vont le parcourir, on peut lui créer un index pour accélérer cela

<pre>
samtools index resBAM/SXalign_sorted.bam
</pre>


h2. 3 - Utilisation du BAM pour des taches comparatives 

h3. A) Visualisation graphique avec IGV

IGV (Integrative Genomics Viewer) est un outil offrant une vue large sur toute la longueur du génome et met en exergue les position où les indivius sont différents de la référence.

Il est plus facile à installer sur une machine locale alors il faudrait déplacer certains des fichiers résultats obtenus sur le cluster vers une machine locale pour la visualisation. 

3 groups de fichiers seront à copier :
* la référence 
* le contenu du repertoire resBAM (on y trouve le BAM ordonné et son index)
* les fichiers .zip issu de l'analyse qualité des fichiers .fastq utilisés

La copie peut se faire de 2 manières :
* avec des scp. Par exemple, pour le repertoire resBAM, on fera :  
<pre>
scp -r /scratch/votre_travail/resBam nas@:~/.
</pre>
puis
<pre>
scp -r votre_id_clster@bioinfo-nas.ird.fr:~/resBam .
</pre>
* avec un outil de ftp (file transfer protocol) comme FileZilla. Il suffit d'installer l'outil en local puis de se connectr au cluster. un interface à 2 fenetres (une pour vos fichiers locaux, une pour le cluster) permet de faire un glisser-déposer de vos fichiers vers la machine locale

*  Visualisation proprement dite avec IGV
sur le terminal en local, faire :
<pre>
igv
</pre> 

puis lui fournir la référence et les fichiers BAM (ordonné et indexés)

h3. B) GATK pour les snp

h2. Résumé des formats d'entrée et de sortie

h3. 1) Analyse des reads 

* Entrée : 1 .fastq 
* Sortie : 1 .html, 1 .zip (contenant le .html d'ailleurs)

h3. 2) Nettoyage

* Entrée : je ne sais pas...(un .fastq je crois) 
* Sortie : je ne sais pas...(le meme .fastq mais coupé)

h3. 1) Analyse des reads 

* 
* 

h3. 3) Indexation

* Entrée : 1 .fasta (reference)
* Sortie : le meme .fasta demeure + un petit groupe de fichiers (dont un fichier .fai)

h3. 4) Mapping (=alignement)

* Entrée : l'adresse d'un .fasta (reference), 2 .fastq (les reads 1 et 2)
* Sortie : 1 .sam 

h3. 5) Convertir le fichier sam en fichier bam:

* Entrée : 1 .sam 
* Sortie : 1 .bam 

h3. 6) Ordonner le fichier bam:
* Entrée : 1 .bam 
* Sortie : 1 .bam 

h3. 7) Indexer le fichier bam:

* Entrée : 1 .bam 
* Sortie : le meme .bam demeure + un petit groupe de fichiers (dont un fichier .bai)

h3. 8) Visualisation graphique via IGV

* Entrée : 1 .fasta (reference)+ 1 dossier contenant .bam ordonné et ses fichiers d'indexation + IGV
* Sortie : 1 visualisation