# I-Origine des données

Le riz asiatique (Oryza sativa) : -> deux sous-espèces sont : Oryza sativa ssp japonica et Oryza sativa ssp indica (qui a + de gènes). Dans le cadre du stagede Laura, deux variétés de riz ont été utilisées : Nipponbare (japonica) et Kasalath (indica).
donc nomm cpmlet de ntre genome : Oryza sativa ssp indica var Kasalath.
Kasalath: diploide, genome de 363 MB (vs Nipponbare = 384-387MB), 12 chr
séquençage : Illimina PE (1.5), 14X

* ?1

On va détecter les SV pour chaque outil puis comparer à une liste de résultats dite considérée controle.
NB: la liste de SV controle a été obtenue en comparant de l'indica et du japonica. Nous allons nous avoir une liste de SV en comparant du Kassalath et le génome de référence Nipponbare (si la référence qu'ils avaient utilisé eux est le Nipponbare,it seems fair...)

# Accès données cluster
* Données Kassalath utilisées par Laura Helou : /data3/projects/SV/
- FASTQ-RAW : 10 individus kassalah
- REFERENCE : MSU7.fa (12 chromosomes Oryza japonica)
- LIST_SV_nip_kas/all_aln2indel.bed : liste des insertions deletions détectées à la paillasse (servira pour calcul specificité / sensitivité)