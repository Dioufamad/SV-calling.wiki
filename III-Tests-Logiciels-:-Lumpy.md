h1. Problème des read groups non pris en compte dans le vcf output

Dans la doc des auteurs, il existe une commande qui permet de traiter plusieurs individus de plusieurs librairies. nous allons l'essayer pour 2 individus complets.

* statistics sur la taille d'insert pour l'individu 1
<pre>
samtools view ../../data_test/full_10/AX227.PICARDTOOLSSORT.bam \
    | ../lumpy-sv/scripts/pairend_distro.py \
    -r 83 \
    -X 5 \
    -N 6810886 \
    -o AX227.lib1.histo
</pre>
Sur le terminal : 
<pre>
Removed 9050 outliers with isize >= 577
mean:435.278854064	stdev:76.0348546209
</pre>
we keep mean =435 and stdev=76

* statistics sur la taille d'insert pour l'individu 2
<pre>
samtools view ../../data_test/full_10/BX227.PICARDTOOLSSORT.bam \
    | ../lumpy-sv/scripts/pairend_distro.py \
    -r 83 \
    -X 5 \
    -N 6533988 \
    -o BX227.lib1.histo
</pre>
Sur le terminal : 
<pre>
Removed 8632 outliers with isize >= 577
mean:435.220273366	stdev:76.290759343
</pre>
we keep mean =435 and stdev=76


* Extract the discordant paired-end alignments for each sample
<pre>
samtools view -b -F 1294 ../../data_test/full_10/AX227.PICARDTOOLSSORT.bam > AX227.discordants.unsorted.bam
</pre>

<pre>
samtools view -b -F 1294 ../../data_test/full_10/BX227.PICARDTOOLSSORT.bam > BX227.discordants.unsorted.bam
</pre>

* Extract the split-read alignments
<pre>
samtools view -h ../../data_test/full_10/AX227.PICARDTOOLSSORT.bam \
    | ../lumpy-sv/scripts/extractSplitReads_BwaMem -i stdin \
    | samtools view -Sb - \
    > AX227.splitters.unsorted.bam
</pre>

<pre>
samtools view -h ../../data_test/full_10/BX227.PICARDTOOLSSORT.bam \
    | ../lumpy-sv/scripts/extractSplitReads_BwaMem -i stdin \
    | samtools view -Sb - \
    > BX227.splitters.unsorted.bam
</pre>

* sort the the discord bam and the splitreads bam
<pre>
samtools sort -T temp_A1.bam AX227.discordants.unsorted.bam -o AX227.sorted.discordants.bam
samtools sort -T temp_B1.bam BX227.discordants.unsorted.bam -o BX227.sorted.discordants.bam
samtools sort -T temp_A2.bam AX227.splitters.unsorted.bam -o AX227.sorted.splitters.bam
samtools sort -T temp_B2.bam BX227.splitters.unsorted.bam -o BX227.sorted.splitters.bam
</pre>

* Run LUMPY traditionnal in the version taking multiple samples with multiple libraries.

========================================================
> *prototype de la commande donnant le vcf:* 
<pre>
lumpy \
    -mw 4 \
    -tt 0 \
    -pe id:sample1,bam_file:sample1.discordants.bam,read_group:rg1,read_group:rg2,histo_file:sample1.lib1.histo,mean:500,stdev:50,read_length:101,min_non_overlap:101,discordant_z:5,back_distance:10,weight:1,min_mapping_threshold:20 \
    -pe id:sample1,bam_file:sample1.discordants.bam,read_group:rg3,histo_file:sample1.lib2.histo,mean:500,stdev:50,read_length:101,min_non_overlap:101,discordant_z:5,back_distance:10,weight:1,min_mapping_threshold:20 \
    -pe id:sample2,bam_file:sample2.discordants.bam,read_group:rg4,histo_file:sample2.lib1.histo,mean:500,stdev:50,read_length:101,min_non_overlap:101,discordant_z:5,back_distance:10,weight:1,min_mapping_threshold:20 \
    -sr id:sample1,bam_file:sample1.splitters.bam,back_distance:10,weight:1,min_mapping_threshold:20 \
    -sr id:sample2,bam_file:sample2.splitters.bam,back_distance:10,weight:1,min_mapping_threshold:20 \
    > multi_sample.vcf
</pre>

*Comment renseigner les arguments des options -pe et -sr :*
> *-pe :* une option -pe sera ouverte pour chaque fichier de stats d'insert produit. chacune option -pe ouverte devra avoir dans ses arguments le fichier de stat d'insert, un nom pour le sample lié, les différents reads groups dans ce sample et le nom du discordants.bam qui a été produit à partir de ce sample.bam.
> *-sr :* une option -sr est ouverte pour chaque sample. dans chaque option -sr ouverte, il faudra y renseigner le nom de du splitters.sorted.bam qui vient du sample à l'origine de cette option -sr. les reads groups par sample sont donné dans les options -pe donc nul besoin de les donner ici
==========================================================

*Pour 2 individus, on a:*

<pre>
lumpy \
    -mw 4 \
    -tt 0 \
    -pe id:sample1,bam_file:AX227.sorted.discordants.bam,read_group:AX227,histo_file:AX227.lib1.histo,mean:435,stdev:76,read_length:83,min_non_overlap:83,discordant_z:5,back_distance:10,weight:1,min_mapping_threshold:20 \
    -pe id:sample2,bam_file:BX227.sorted.discordants.bam,read_group:BX227,histo_file:BX227.lib1.histo,mean:435,stdev:76,read_length:83,min_non_overlap:83,discordant_z:5,back_distance:10,weight:1,min_mapping_threshold:20 \
    -sr id:sample1,bam_file:AX227.sorted.splitters.bam,back_distance:10,weight:1,min_mapping_threshold:20 \
    -sr id:sample2,bam_file:BX227.sorted.splitters.bam,back_distance:10,weight:1,min_mapping_threshold:20 \
    > two_samples.vcf
</pre>

*résultat : un vcf avec sample1 et sample2 au dessus de nos variations est produit*

*Il faut donc aller chercher le nom des reads groups avec :* 

<pre>
samtools view -H sample.bam | grep '@RG'
</pre>

*puis le donner comme nom de l'échantillon après "id:"*

<pre>
lumpy \
    -mw 4 \
    -tt 0 \
    -pe id:AX227,bam_file:AX227.sorted.discordants.bam,read_group:AX227,histo_file:AX227.lib1.histo,mean:435,stdev:76,read_length:83,min_non_overlap:83,discordant_z:5,back_distance:10,weight:1,min_mapping_threshold:20 \
    -pe id:BX227,bam_file:BX227.sorted.discordants.bam,read_group:BX227,histo_file:BX227.lib1.histo,mean:435,stdev:76,read_length:83,min_non_overlap:83,discordant_z:5,back_distance:10,weight:1,min_mapping_threshold:20 \
    -sr id:AX227,bam_file:AX227.sorted.splitters.bam,back_distance:10,weight:1,min_mapping_threshold:20 \
    -sr id:BX227,bam_file:BX227.sorted.splitters.bam,back_distance:10,weight:1,min_mapping_threshold:20 \
    > two_samplesshowingAB.vcf
</pre>

*Résultat : le nom des reads_group AX227 et BX227 est maintenant affiché au dessus de nos variations.*

verifions le vcf utilise bien les readgroups pour regrouper les variations de même type qui se succèdent (ex : 30 deletions qui se succèdent en une seule délétion).

Résultat : le vcf n'utilise pas encore les read groups pour unifier les variations qui se succèdent en plus grandes.

Idée : mettre dans le samtools view de calcul des statistiques de d'insert une option -r pour sélectionner seulement les reads d'un read groupe. essayer cela avec 2 individus complets.

h1. extraire les reads de chaque read group pour tenter de fusionner dans le vcf final les SV identiques et qui se suivent en une plus grande

Nous avons deux sample.bam

Connaitre les read group dans un sample.bam
<pre>
samtools view -H ../../data_test/full_10/AX227.PICARDTOOLSSORT.bam | grep '@RG'
</pre>

résultat : un seul read group nommé AX227 dans AX227.PICARDTOOLSSORT.bam
<pre>
samtools view -H ../../data_test/full_10/BX227.PICARDTOOLSSORT.bam | grep '@RG'
</pre>

résultat : un seul read group nommé BX227 dans BX227.PICARDTOOLSSORT.bam


* statistics sur la taille d'insert pour l'individu 1
<pre>
samtools view -r AX227 ../../data_test/full_10/AX227.PICARDTOOLSSORT.bam \
    | ../lumpy-sv/scripts/pairend_distro.py \
    -r 83 \
    -X 5 \
    -N 6810886 \
    -o AX227.orfrg.lib1.histo
</pre>
Sur le terminal : 
<pre>
Removed 9050 outliers with isize >= 577
mean:435.278854064	stdev:76.0348546209
</pre>
we keep mean =435 and stdev=76

* statistics sur la taille d'insert pour l'individu 2
<pre>
samtools view -r BX227 ../../data_test/full_10/BX227.PICARDTOOLSSORT.bam \
    | ../lumpy-sv/scripts/pairend_distro.py \
    -r 83 \
    -X 5 \
    -N 6533988 \
    -o BX227.orfrg.lib1.histo
</pre>
Sur le terminal : 
<pre>
Removed 8632 outliers with isize >= 577
mean:435.220273366	stdev:76.290759343
</pre>
we keep mean =435 and stdev=76


* Extract the discordant paired-end alignments for each sample
<pre>
samtools view -b -F 1294 ../../data_test/full_10/AX227.PICARDTOOLSSORT.bam > AX227.orfrg.discordants.unsorted.bam
</pre>

<pre>
samtools view -b -F 1294 ../../data_test/full_10/BX227.PICARDTOOLSSORT.bam > BX227.orfrg.discordants.unsorted.bam
</pre>

* Extract the split-read alignments
<pre>
samtools view -h ../../data_test/full_10/AX227.PICARDTOOLSSORT.bam \
    | ../lumpy-sv/scripts/extractSplitReads_BwaMem -i stdin \
    | samtools view -Sb - \
    > AX227.orfrg.splitters.unsorted.bam
</pre>

<pre>
samtools view -h ../../data_test/full_10/BX227.PICARDTOOLSSORT.bam \
    | ../lumpy-sv/scripts/extractSplitReads_BwaMem -i stdin \
    | samtools view -Sb - \
    > BX227.orfrg.splitters.unsorted.bam
</pre>

* sort the the discord bam and the splitreads bam
<pre>
samtools sort -T temp_A1.bam AX227.orfrg.discordants.unsorted.bam -o AX227.orfrg.sorted.discordants.bam
samtools sort -T temp_B1.bam BX227.orfrg.discordants.unsorted.bam -o BX227.orfrg.sorted.discordants.bam
samtools sort -T temp_A2.bam AX227.orfrg.splitters.unsorted.bam -o AX227.orfrg.sorted.splitters.bam
samtools sort -T temp_B2.bam BX227.orfrg.splitters.unsorted.bam -o BX227.orfrg.sorted.splitters.bam
</pre>

* Run LUMPY traditionnal in the version taking multiple samples with multiple libraries.

*Pour 2 individus, on a:*

<pre>
lumpy \
    -mw 4 \
    -tt 0 \
    -pe id:AX227,bam_file:AX227.orfrg.sorted.discordants.bam,read_group:AX227,histo_file:AX227.orfrg.lib1.histo,mean:435,stdev:76,read_length:83,min_non_overlap:83,discordant_z:5,back_distance:10,weight:1,min_mapping_threshold:20 \
    -pe id:BX227,bam_file:BX227.orfrg.sorted.discordants.bam,read_group:BX227,histo_file:BX227.orfrg.lib1.histo,mean:435,stdev:76,read_length:83,min_non_overlap:83,discordant_z:5,back_distance:10,weight:1,min_mapping_threshold:20 \
    -sr id:AX227,bam_file:AX227.orfrg.sorted.splitters.bam,back_distance:10,weight:1,min_mapping_threshold:20 \
    -sr id:BX227,bam_file:BX227.orfrg.sorted.splitters.bam,back_distance:10,weight:1,min_mapping_threshold:20 \
    > samples_AB.orfrg.vcf
</pre>

*résultat : un vcf avec AX227 et BX227 au dessus de nos variations est produit*

Voyons s'il arrive à regrouper les varitations de meme type se succèdant en une qui est plus grande :

Jusqu'à présent on retrouve des variations qui se succèdent et étant de même nature. Il n'y a toujours pas de regroupement des variations si elles se succèdent.

Dois impliquer l'option -r dans les deux parties de production des bam discordants ou bam splitters?

h1. *Résumé :* 

* Lumpy traditionnal launch fonctionne et il faut prendre soin d'utiliser des stat de d'insert separés pour chaque read group.
> le vcf produit est à revoir car il semblerait ne pas merger les SV de meme types qui se suivent. En comparant avec le vcf de sortie des gens de bcbio (pour NA12878) par MetaSV(Lumpy, Manta et CVNkit), il semblerait que leurvc est ok car ils ont au moins donné la position et la SVLEN (taille sv). Revoir donc notre vcf pour voir si l'on peut avoir cela 

Comparer la detection de Lumpy avec celle des softs déjà intégrés dans TOGGLE¶
Pour cela :

Etape 1 : convertir le vcf obtenu avec les 10 individus en bed
Etape 2 : faire un intersectbed sur le bed obtenu et la liste des sv
Etape 4 : poser les definitions mathematiques de la specificité et de la sensibilité
Etape 5 : calculer des % de specificité de sensibilité de Lumpy pour chaque type de sv (del, ins, etc)
Etape 6 : comparer sur des tableaux avec les valeurs qu'avaient obtenu Laura pour BreakDancer et pour Pindel
Décision : Lumpy sera intégré s'il dépasse un des outils Breakdancer et Pindel sur tout son spectre de detection ou sur une partie du spectre ou aucun des outils ne detecte rien

# Tests effectués : 
## Essai sur un bam d'un ind reduit 
h1. Essai sur un bam d'un ind reduit (20 000 reads seulement sont gardés avec 10 000 R1.fq et 10 000 R2.fq)

* statistics sur la taille d'insert
<pre>
samtools view ./../data_test/AX227mini.PICARDTOOLSSORT.bam \
    | ./lumpy-sv/scripts/pairend_distro.py \
    -r 83 \
    -X 5 \
    -N 20000 \
    -o AX227mini.lib1.histo
</pre>

Sur le terminal : 
<pre>
Removed 20 outliers with isize >= 568
mean:437.367384758	stdev:73.3763472221
</pre>
works!
* do the Alignement:
  
<pre>
bwa mem -R "@RG\tID:id\tSM:sample\tLB:lib" human_g1k_v37.fasta sample.1.fq sample.2.fq \
    | samtools view -S -b - \
    > sample.bam
</pre>
deja fait.

* Extract the discordant paired-end alignments.
<pre>
samtools view -b -F 1294 sample.bam > sample.discordants.unsorted.bam
</pre>
works!

* Extract the split-read alignments
<pre>
samtools view -h ./../data_test/AX227mini.PICARDTOOLSSORT.bam \
    | ./lumpy-sv/scripts/extractSplitReads_BwaMem -i stdin \
    | samtools view -Sb - \
    > AX227mini.splitters.unsorted.bam
</pre>
works!

* sort the the discord bam and the splitreads bam
<pre>
samtools sort -T temp. bam AX227mini.discordants.unsorted.bam -o AX227mini.sorted.discordants
samtools sort -T temp.bam AX227mini.splitters.unsorted.bam -o AX227mini.sorted.splitters
</pre>

*LUMPY (traditional)*
* Run LUMPY with paired-end and split-reads.
<pre>
lumpy \
    -mw 4 \
    -tt 0 \
    -pe id:AX227mini,bam_file:AX227mini.sorted.discordants,histo_file:AX227mini.lib1.histo,mean:437,stdev:73,read_length:83,min_non_overlap:83,discordant_z:5,back_distance:10,weight:1,min_mapping_threshold:20 \
    -sr id:AX227mini,bam_file:AX227mini.sorted.splitters,back_distance:10,weight:1,min_mapping_threshold:20 \
    > AX227mini.vcf
</pre>
works! 
NB : un vcf est obtenu mais une liste de chromosome est affiché sur le terminal et le vcf semble incomplet (seulement le header est là ou qu'il ne trouve pas de variation)

## Essai sur un merged bam de trois individus réduits
h1. Essai sur un merged bam de trois individus réduits (20 000 reads seulement sont gardés avec 10 000 R1.fq et 10 000 R2.fq)

A this point, we know that to do a Lumpy traditional run, we need :
one bam (so we have to do do a samtools merge to treat muliple bam from multiples individuals)
the path of the scripts from lumpy-sv repository (clone the lumpy-sv repo)
the size of your reads after the quality control (see the fastqc report)
the acceptable more or less deviation of that read size in our analysis (we keep 5)
the number of reads at the entry of your alignement (samtoolsfalgstat of a bam gives it)

* statistics sur la taille d'insert
<pre>
samtools view ../data_test/merged_3/ABCmini.PICARDTOOLSSORT.merged.bam \
    | ./lumpy-sv/scripts/pairend_distro.py \
    -r 83 \
    -X 5 \
    -N 60000 \
    -o ABCminimerged.lib1.histo
</pre>
Sur le terminal : 
<pre>
Removed 76 outliers with isize >= 578
mean:438.268997311	stdev:71.6050213399
</pre>
works!

* Extract the discordant paired-end alignments.
<pre>
samtools view -b -F 1294 ../data_test/merged_3/ABCmini.PICARDTOOLSSORT.merged.bam > ABCminimerged.discordants.unsorted.bam
</pre>
works!

* Extract the split-read alignments
<pre>
samtools view -h ../data_test/merged_3/ABCmini.PICARDTOOLSSORT.merged.bam \
    | ./lumpy-sv/scripts/extractSplitReads_BwaMem -i stdin \
    | samtools view -Sb - \
    > ABCminimerged.splitters.unsorted.bam
</pre>
works!

* sort the the discord bam and the splitreads bam
<pre>
samtools sort -T temp_A.bam ABCminimerged.discordants.unsorted.bam -o ABCminimerged.sorted.discordants.bam
samtools sort -T temp_B.bam ABCminimerged.splitters.unsorted.bam -o ABCminimerged.sorted.splitters.bam
</pre>

*LUMPY (traditional)*
* Run LUMPY with paired-end and split-reads.
<pre>
lumpy \
    -mw 4 \
    -tt 0 \
    -pe id:ABCminimerged,bam_file:ABCminimerged.sorted.discordants.bam,histo_file:ABCminimerged.lib1.histo,mean:438,stdev:71,read_length:83,min_non_overlap:83,discordant_z:5,back_distance:10,weight:1,min_mapping_threshold:20 \
    -sr id:ABCminimerged,bam_file:ABCminimerged.sorted.splitters.bam,back_distance:10,weight:1,min_mapping_threshold:20 \
    > ABCminimerged.vcf
</pre>
works! 
NB : un vcf est obtenu (ABCminimerged.vcf ci-joint). Le vcf semble ne rapporte pas de SV. Pendant que la commande est en cours la liste des chromosomes parcourue est affichée sur le terminal et aucun warning n'est obtenu. 
Hypothèse 1 : il n'y a pas de sv dans les 20 000 de tete seulement gardés pour les trois individus utilisés. il faudra tester avec quelques individus mais complets. (prochaine étape ci-dessous)
Hypothèse 2 : nous avons oublié quelques part (1ère ou dernière étape) d'indiquer à lumpy les tags d'individus pour qu'il les sépare (-r ou id: respectivement aux 1ère et dernière etapes)

### Essai sur un merged bam des 10 individus complets kassalath
h1. Essai sur un merged bam des 10 individus complets kassalath


* statistics sur la taille d'insert
<pre>
samtools view ../data_test/merged_10/allfull.PICARDTOOLSSORT.merged.bam \
    | ./lumpy-sv/scripts/pairend_distro.py \
    -r 83 \
    -X 5 \
    -N 60000 \
    -o all10fullmerged.lib1.histo
</pre>
Sur le terminal : 
<pre>
Removed 454 outliers with isize >= 578
mean:438.280942465	stdev:71.921104934
</pre>
works!

* Extract the discordant paired-end alignments.
<pre>
samtools view -b -F 1294 ../data_test/merged_10/allfull.PICARDTOOLSSORT.merged.bam > all10fullmerged.discordants.unsorted.bam
</pre>
works!

* Extract the split-read alignments
<pre>
samtools view -h ../data_test/merged_10/allfull.PICARDTOOLSSORT.merged.bam \
    | ./lumpy-sv/scripts/extractSplitReads_BwaMem -i stdin \
    | samtools view -Sb - \
    > all10fullmerged.splitters.unsorted.bam
</pre>
works!

* sort the the discord bam and the splitreads bam
<pre>
samtools sort -T temp_A.bam all10fullmerged.discordants.unsorted.bam -o all10fullmerged.sorted.discordants.bam
samtools sort -T temp_B.bam all10fullmerged.splitters.unsorted.bam -o all10fullmerged.sorted.splitters.bam
</pre>

*LUMPY (traditional)*
* Run LUMPY with paired-end and split-reads.
<pre>
lumpy \
    -mw 4 \
    -tt 0 \
    -pe id:all10fullmerged,bam_file:all10fullmerged.sorted.discordants.bam,histo_file:all10fullmerged.lib1.histo,mean:438,stdev:72,read_length:83,min_non_overlap:83,discordant_z:5,back_distance:10,weight:1,min_mapping_threshold:20 \
    -sr id:all10fullmerged,bam_file:all10fullmerged.sorted.splitters.bam,back_distance:10,weight:1,min_mapping_threshold:20 \
    > all10fullmerged.vcf
</pre>
works! 
NB : un vcf est obtenu (all10fullmerged.vcf ci-joint). Il rapporte environ 14 400 variations. Il n'y avait pas de problème donc avec le traitement du bam précédent (obtenu d'un merge de 3 individus réduits à 20 000 reads chacun), seulement que Lumpy ne trouvait pas sur ces reads des variations d'où le vcf sans variations rapportées qui était obtenu.

Examen du fichier vcf : le vcf fourni ne reconnait pas les readgroups dans ce qu'il reçoit en entrée. 
### 1-Essai sur un bam d'un ind complet
h1. Essai sur un bam d'un ind complet 

* statistics sur la taille d'insert
<pre>
samtools view ./../data_test/AX227.PICARDTOOLSSORT.bam \
    | ./lumpy-sv/scripts/pairend_distro.py \
    -r 83 \
    -X 5 \
    -N 6810886 \
    -o AX227.lib1.histo
</pre>

Sur le terminal : 
<pre>
Removed 9050 outliers with isize >= 577
mean:435.278854064	stdev:76.0348546209
</pre>
works!
* do the Alignement:
  
<pre>
bwa mem -R "@RG\tID:id\tSM:sample\tLB:lib" human_g1k_v37.fasta sample.1.fq sample.2.fq \
    | samtools view -S -b - \
    > sample.bam
</pre>
deja fait.

* Extract the discordant paired-end alignments.
<pre>
samtools view -b -F 1294 ./../data_test/AX227.PICARDTOOLSSORT.bam > AX227.discordants.unsorted.bam
</pre>
works!

* Extract the split-read alignments
<pre>
samtools view -h ./../data_test/AX227.PICARDTOOLSSORT.bam \
    | ./lumpy-sv/scripts/extractSplitReads_BwaMem -i stdin \
    | samtools view -Sb - \
    > AX227.splitters.unsorted.bam
</pre>
works!

* sort the the discord bam and the splitreads bam
<pre>
samtools sort -T temp_A.bam AX227.discordants.unsorted.bam -o AX227.sorted.discordants.bam
samtools sort -T temp_B.bam AX227.splitters.unsorted.bam -o AX227.sorted.splitters.bam
</pre>

*LUMPY (traditional)*
* Run LUMPY with paired-end and split-reads.
<pre>
lumpy \
    -mw 4 \
    -tt 0 \
    -pe id:AX227,bam_file:AX227.sorted.discordants.bam,histo_file:AX227.lib1.histo,mean:437,stdev:73,read_length:83,min_non_overlap:83,discordant_z:5,back_distance:10,weight:1,min_mapping_threshold:20 \
    -sr id:AX227,bam_file:AX227.sorted.splitters.bam,back_distance:10,weight:1,min_mapping_threshold:20 \
    > AX227.vcf
</pre>
works! 
NB : un vcf est obtenu. Pendant que la commande est en cours la liste des chromosomes parcourue est affichée sur le terminal. Le vcf semble complet.

# Formatage vcf de sortie
*le vcf produit* :

est à revoir car il semblerait ne pas merger les SV de meme types qui se suivent. En comparant avec le vcf de sortie des gens de bcbio (pour NA12878) par MetaSV(Lumpy, Manta et CVNkit), ils ont la meme sortie. il semblerait que leur vcf est ok car ils ont au moins donné la position et la SVLEN (taille sv). Revoir donc notre vcf pour voir si l'on peut avoir cela. 

Examen de notre vcf de sortie : 

POS et SVLEN sont là mais revoir cela et si cela correspond bien à un formatage suffisant

Idée : refaire le formatage avec un script

* c'est confirmé que tant que les colonnes des vcf sont dans le vcf ça va. pas d'inquiétude et d'examen supplémentaire des vcf si ces colonnes ne sont pas dans l'ordre.

# Test Lumpy express

