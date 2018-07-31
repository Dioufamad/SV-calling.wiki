h1. utiliser l'option des outils absents pour mettre en entrée les vcf d'outils qui fonctionnent mais qui n'ont pas de handler (une option prevue pour les entrer) dans MetaSV. 

* voir ce script des vcf_utils.py de metasv (https://programtalk.com/vs2/?source=python/1440/metasv/metasv/vcf_utils.py)

* l'affaire serait de remplacer ds la 2nde ligne du vcf (source=nom_outil_ds_metaSV) le nom de l'outil étranger. le reste du vcf serait juste un vcf et probablement il echapperait à toute autre regle de verification de quelle outil il vient. Et on profitera ainsi des infos qu'apportent l'outil étranger.

* nous avons deux outils que nous n'aurons pas (breakseq,CNVnator), on pourrait utiliser leurs options. 

* vision : Si cela marche: On se retrouverait potentiellement avec 1 outil de plus sur les 4 que proposent MetaSV de manière native. on pourrait utiliser cet place pour caler un outil qui detecte bien une partie au moins du spectre non detecté.  


*MetaSv est adaptable* : c'est à dire que qu'en modifiant quelques scripts on peut intégré les entrées d'un autre ouil. Les scripts repéré pour le moment pour y revenir pmus tard sont : 
> svtool_to_vcf.py (sripts folder) qui appelle les scripts des outils
> pidel_reader.py ou breakseq_reader.py (metasv folder) pour des templates de script d'outil

* objectif : on pourra au final faire passer les sorties de tous nos outils intégrés dans MetaSV. 
* Intérêt : certaines parties du spectre comme les grandes insertions (> à 100 pb) ne sont pas détectées par des outils ou encore la taille des reads est juste trop courte après nettoyage pour contenir ces insertions. De telles situations d'analyses ou d'utilisation d'un outil, qui hormis cette faiblesse a une bonne detection, peuvent être complétées par le soft clip analysis de MetaSV. 

* MetaSV fait cette analyse en proposant des candidats d'intervalles d'insertions et par la suite l'étape d'assemblage donnera

h1. bwamem sans l'option -M et avec l'option -M (et impact sur detection avec outils SR)

* sans l'option -M : il n'y a qu'un alignement primaire avec le 1er segment aligné et les autres segments sont ordonnés.
* avec l'option -M : on a un alignement primaire avec le 1er segment d'un split-read. Les autres segments sont considérés comme suplémentaires


Attentes : On a besoin avec les split-reads que tous les segments soient pris en compte. Opter pour utiliser bwa mem sans l'option -M garantit cela. 


Si l'on utilise l'option -M est utilisée, à partir du 3ème segment, les alignments des segments de split-read ne soient plus pris en compte et donc la sortie d'un outil SR est appauvrie. c'est le cas en utilisant -M pour masquer les 3ème à nième hits primary alignements à Picard’s markDuplicates qui ne fonctionne pas avec les split alignements. 

Pour preuve, tester une detection SR d'un outil avec les 2 cas (bwa mem vs bwa mem -M) et vérifier si la sortie est appauvre avec l'option -M.


