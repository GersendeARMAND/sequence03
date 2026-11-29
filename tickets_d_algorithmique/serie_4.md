## Série 4 -- Tableaux

durees : TABLEAUX [8] DE REEL contenant 2.5, 4, 1.5, 6, 3, 7.5, 2, 5

* Afficher. Afficher toutes les durées, une par ligne, précédées de leur numéro de case.  
    -> 1. Ce qui entre : un tableau avec comme données : durées (heures) et le nom de sentiers ; ce qui sort : toutes les durées, une par ligne, précédées de leur numéro de case.

    -> 2.

    -> 3.   
    ALGORITHME Afficher  
    VARIABLES  
        &emsp;&emsp;durees : REEL  
        &emsp;&emsp;i, N : ENTIER  
    DEBUT  
        &emsp;POUR i allant de 0 à N-1 FAIRE  
        &emsp;&emsp;Afficher "Case ", i, " : ", durees[i], " h"  
        &emsp;FIN POUR  
    FIN  

    -> 4.

* Somme et moyenne. Afficher la durée totale et la durée moyenne.  
    -> 1. Ce qui entre : un tableau avec ses données ; ce qui sort : durée totale et durée moyenne.

    -> 2.

    -> 3.   
    ALGORITHME Somme et moyenne  
    VARIABLES  
        &emsp;&emsp;durees : REEL  
        &emsp;&emsp;somme : REEL  
        &emsp;&emsp;moyenne : REEL  
        &emsp;&emsp;i : ENTIER  
    DEBUT  
        &emsp;&emsp;somme <- 0  
        &emsp;POUR i allant de 0 à 7 FAIRE  
        &emsp;&emsp;afficher "case ', i, " : ", durees[i], " h"  
        &emsp;&emsp;somme <- somme + durees  
        &emsp;FIN POUR  
        &emsp;&emsp;moyenne <- somme / 8  
        &emsp;&emsp;afficher "Durée totale : ", somme, " h"  
        &emsp;&emsp;afficher "Durée moyenne : ", moyenne, " h"  
    FIN  

    -> 4.

* Le plus long. Afficher la durée la plus longue et le numéro de la case où elle se trouve.  
    -> 1. Ce qui entre : tableau avec ses données ; ce qui sort : la durée la plus longue et le numéro de sa case.

    -> 2.

    -> 3.   ALGORITHME Le plus long
            VARIABLES


    -> 4.

* 