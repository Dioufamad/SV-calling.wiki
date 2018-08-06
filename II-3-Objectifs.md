h1. Objectifs

* L'objet de l'étude : les variations structurales
 
* Nous voulons : avoir dans TOGGLe une partie (le superbloc) qui fait bien leur détection avec les données de 2ème génération de séquençage
> L'avantage que doit apporter le bloc : rapporter des résultats biologiquement significatifs et de manière assez compréhensible. Ex: le bloc n'a pas besoin d'avoir énormément d'outils mais avoir 4 outils par exemple qui couvrent bien le spectre des SV et que tout soit bien géré et les résultats bien présentés en montrant vraiment des dectections qui veullent dire quelque chose biologiquement. 

* Situation : beaucoup d'outils existent pour la détection avec les données de 2ème génération de séquençage. 2 outils (breakdancer et Pindel) sont déjà intégrés.

* On veut ajouter à ces deux softs, 2 ou maximum 3 autres outils pour compléter un groupe de 4 ou 5, former le superbloc et tester ce superbloc. 

* Ce que l'on fait actuellement : c'est voir 2 ou 3 softs qui marchent et faire avec ceux-ci les mêmes analyses qui ont été faites avec BreakDancer et Pindel. 
> Si ces softs ont de meilleurs résultats, on les intègre.
> S'ils n'ont pas de meilleurs résultats, on ne les intègre pas

* Pour le moment : on a Lumpy et MetaSV. Il faut le plus vite arriver à comparer leurs resulats avec ceux de BreakDancer et Pindel. 
> Chacun d'eux qui au aura un meilleur résultat, sera intégré.
> Si l'un d'eux n'a pas de meilleurs résultats, on prend un autre soft parmi ceux qui marchent sur le groupe (BreaKmer, Genome Strip 2.0 et SeekSV).

* Ma vision : est qu'actuellement Lumpy et MetaSv auront de meilleurs résultats que Pindel et BreakDancer. Je vois Lumpy comme un outil au même rang que Pindel et BreaKdancer. MetaSv est pour moi comme un outil qui pourrait etre lancé après ceux-ci pour recevoir leurs sorties et y ajouter ses propres actions (bref couronner le tout).

* Mon urgence : est actuellement de lancer vite avec Lumpy et MetaSV les analyses qui donneront les tableaux disant "Lumpy/MetaSV detecte mieux ou pas que Pindel ou BreakDancer" et passer vite à l'intégration.

Question : Le trio (BreaKmer, Genome Strip 2.0 et SeekSV) est une liste d'attente dans laquelle on ira piocher si l'un entre Lumpy ou MetaSV n'st pas meilleur que BreakDancer ou Pindel. Si j'ai un moment où quelque chose d'assez lourd tourne avec Lumpy ou MetaSv, je pensais voir si (BreaKmer, Genome Strip 2.0 et SeekSV) arrivent à donner des sorties histoire d'avoir une liste d'attente valable au moins. Dites moi si c'est une bonne décision ou si ce n'est vraiment pas la peine. 

# Planification : 

* gant_prev_v1.png - Gantt prévisionnel pour l'intégration des outils de détection de SV sur 2nd Gen data (105,417 ko) Amad Diouf, 02/05/2018 

*Outils de détection des SV testés : pour chaque outil ici, on rapporte la documentation des auteurs

* 1-comprendre le pangénome (core + dispensable)
 - voir le private genome.exemples
 - voir le dispensable genome. exemples de phenotypes
* 2-voir quelques outils sv callers
* 3-voir le pangenome appliqué aux plantes
* 4 - Exemples d'impact du dispensable-genome: chez le pavot, des expressions chez un allele ayant des insertions occsionant des variants; chez le blé cela existe. voir plus dexemples comme cela et en marteler dans une partie
* 5 - toujours finir les exemples mrtelés par  celui ou ceux sur le riz
* 6 - si on a des genomes on va faire de l'aanotation pour detection des genes ou familles de genes
* 7 - mettre une table des outils dans tout le document selon un ordre des analyses effectuées
* 8 - trouver les noms complets de toutes les abbrév et les mettre en pied de page

# Liste des outils à tester
Lumpy
MetaSV
Pindel
BreakDancer
BreaKmer
Genome STRiP 2.0
Seeksv
