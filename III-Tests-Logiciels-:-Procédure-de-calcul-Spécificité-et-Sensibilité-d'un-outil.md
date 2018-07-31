h1. 

Pour chaque outil :

* comprendre son processus
* ce qu'il prend en entree, sa sortie
* faire le script de tri (page 32 du rapport de Laura en Perl)
* calculs de sensibilté et specificité => outil Intersect BEDtools (suite BEDtools)
> specificité : capacité à detecter tous les vrais positifs
> sensibilité : capacité à detecter le moins de faux positifs 
> !spec_sens_by_laura.png!
> Commande pour variations en commun :
<pre>
intersectBed -wa -u -a fichier_listeControle.bed -b fichier_logiciel.bed > communs.bed
</pre>
+Paramètre(s) :+
-wa : l'entrée originale du fichier donné en premier paramètre
-u : l'entrée est affichée une seule fois même si elle répétée
-a : fichier de la liste contrôle au format BED
-b : sortie d'un logiciel au format BED
communs.bed : output
Commande pour retirer les variations de la liste contrôle de la sortie d'un logiciel: 
<pre>
intersectBed -v -a fichier_logiciel.bed -b fichier_listeControle.bed > difference.bed
</pre>
+Paramètre(s) :+
-v : reporte les entrées de a qui n'ont aucun overlaps avec b
-u : l'entrée est achée une seule fois même si elle répétée
-a : sortie d'un logiciel au format BED
-b : fichier de la liste contrôle au format BED
difference.bed : output