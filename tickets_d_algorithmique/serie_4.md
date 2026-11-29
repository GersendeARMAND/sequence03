## Série 4 -- Tableaux

durees : TABLEAUX [8] DE REEL contenant 2.5, 4, 1.5, 6, 3, 7.5, 2, 5

* Afficher. Afficher toutes les durées, une par ligne, précédées de leur numéro de case.
    -> 1. Ce qui entre : un tableau avec comme données : durées (heures) et le nom de sentiers ; ce qui sort : toutes les durées, une par ligne, précédées de leur numéro de case.

    -> 2.

    -> 3.   ALGORITHME Afficher
            VARIABLES
            durees : REEL
            i, N : ENTIER
            DEBUT
                POUR i allant de 0 à N-1 FAIRE
                    Afficher "Case ", i, " : ", durees[i], " h"
                FIN POUR
            FIN

    -> 4.

* Somme et moyenne. Afficher la durée totale et la durée moyenne.
    -> 1. Ce qui entre : un tableau avec ses données ; ce qui sort : durée totale et durée moyenne.

    -> 2.

    -> 3.   ALGORITHME Somme et moyenne
            VARIABLES
                durees : REEL
                somme : REEL
                moyenne : REEL
                i : ENTIER
            DEBUT
                    somme <- 0
                POUR i allant de 0 à 7 FAIRE
                    afficher "case ', i, " : ", durees[i], " h"
                    somme <- somme + durees
                FIN POUR
                    moyenne <- somme / 8
                    afficher "Durée totale : ", somme, " h"
                    afficher "Durée moyenne : ", moyenne, " h"
            FIN

    -> 4.

* 