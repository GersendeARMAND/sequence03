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

    -> 3.   
    ALGORITHME Le plus long  
    VARIABLES  
        &emsp;&emsp;T : tableau [1..N] d'ENTIER  
        &emsp;&emsp;i, posMax : ENTIER  
        &emsp;&emsp;maxDuree : ENTIER  
    DEBUT  
        &emsp;&emsp;maxDuree <- T[1]  
        &emsp;&emsp;posMax <- 1  
        POUR i de 2 à N FAIRE  
        &emsp;SI (T[i] > maxDuree) ALORS  
        &emsp;&emsp;maxDuree <- T[i]  
        &emsp;&emsp;posMax <- i  
        &emsp;FIN SI  
        FIN POUR  
        &emsp;&emsp;ECRIRE ("La durée la plus longue est : ", maxDuree)  
        &emsp;&emsp;ECRIRE ("Elle se trouve à la case numéro : ", posMax)  
    FIN  

    -> 4.

* Recherche. Demander une durée, afficher le numéro de la première case qui la contient, ou -1 si elle est absente.  
    -> 1. Ce qui entre : une durée ; ce qui sort : le numéro de la première case qui la contient, ou -1 si elle est absente.  

    -> 2.  

    -> 3.  
    ALGORITHME Recherche  
    VARIABLES  
        &emsp;&emsp;T : Tableau [1..N] d'ENTIER  
        &emsp;&emsp;dureeRecherchee : ENTIER  
        &emsp;&emsp;i, position : ENTIER  
        &emsp;&emsp;trouve : BOOLEEN  
    DEBUT  
        &emsp;&emsp;LIRE dureeRecherchee  
        &emsp;&emsp;position <- 1  
        &emsp;&emsp;trouve <- Faux  
        &emsp;&emsp;i <- 1  
        TANT QUE (i<= N) ET (NON trouve) FAIRE  
        &emsp;SI (T[i] = dureeRecherchee) ALORS  
        &emsp;&emsp;position <- i  
        &emsp;&emsp;trouve <- Vrai  
        &emsp;SINON  
        &emsp;&emsp;i <- i + 1  
        &emsp;FIN SI  
        FIN TANT QUE  
        &emsp;&emsp;ECRIRE position  
    FIN  

    -> 4.  

* Compter. Afficher le nombre de sentiers d'une durée inférieure ou égale à 3 h.
    -> 1. Ce qui entre : sentier et durée ; ce qui sort : le nombre de sentiers d'une durée inférieure ou égale à 3 h.  

    -> 2.  

    -> 3.  
    ALGORITHME Compter  
    VARIABLES  
    &emsp;&emsp;T : tableau [1..N] : REEL  
    &emsp;&emsp;i, compteur : ENTIER  
    DEBUT  
    &emsp;&emsp;compteur <- 0  
    POUR i de 1 à N FAIRE  
    &emsp;SI (T[i] <= 3) ALORS  
    &emsp;&emsp;compteur <- compteur + 1  
    &emsp;FIN SI  
    FIN POUR  
    &emsp;&emsp;ECRIRE ("Nombre de sentiers d'une durée <= 3h : ", compteur)  
    FIN  

    -> 4.  

* Inverser. Inverser l'ordre des valeurs dans le tableau lui-même, sans second tableau, puis l'afficher.  
    -> 1. Ce qui entre : tableau ; ce qui sort : tableau inversé.  

    -> 2.  

    -> 3.  
    ALGORITHME Inverser  
    VARIABLES  
    &emsp;&emsp;T : tableau [1..N] REEL  
    &emsp;&emsp;i : ENTIER  
    &emsp;&emsp;Temp : REEL  
    DEBUT  
    &emsp;POUR i de 1 à (N DIV 2) FAIRE  
    &emsp;&emsp;temp <- T[i]  
    &emsp;&emsp;T[i] <- T[N - i + 1]  
    &emsp;&emsp;T[N - i + 1] <- Temp  
    &emsp;FIN POUR  
    &emsp;&emsp;ECRIRE ("Tableau inversé :")  
    &emsp;POUR i de 1 à N FAIRE  
    &emsp;&emsp;ECRIRE (T[i])  
    &emsp;FIN POUR  
    FIN  

    -> 4.  

* Trier. Trier le tableau par ordre croissant. Méthode conseillée, le tri par sélection : chercher la plus petite valeur, la placer en première case ; recommencer avec le reste du tableau.  
    -> 1. Ce qui entre : tableau ; ce qui sort : un tableau trié par ordre croissant.  

    -> 2.  

    -> 3.  
    ALGORITHME Trier  
    VARIABLES  
    &emsp;&emsp;&emsp;&emsp;T : Tableau [1..N] REEL  
    &emsp;&emsp;&emsp;&emsp;i, j, posMin : ENTIER  
    &emsp;&emsp;&emsp;&emsp;Temp : REEL  
    DEBUT  
    &emsp;POUR i de 1 à N-1 FAIRE  
    &emsp;&emsp;&emsp;&emsp;posMin <- i  
    &emsp;&emsp;POUR j de i + 1 à N FAIRE  
    &emsp;&emsp;&emsp;SI (T [j] < T[posMin]) ALORS  
    &emsp;&emsp;&emsp;&emsp;posMin <- j  
    &emsp;&emsp;&emsp;FIN SI  
    &emsp;&emsp;FIN POUR  
    &emsp;&emsp;SI (posMin <> i) ALORS  
    &emsp;&emsp;&emsp;Temp <- T[i]  
    &emsp;&emsp;&emsp;T[i] <- T[posMin]  
    &emsp;&emsp;&emsp;T[posMin] <- Temp  
    &emsp;&emsp;FIN SI  
    &emsp;FIN POUR  
    &emsp;&emsp;&emsp;&emsp;ECRIRE ("Tableau trié par ordre croissant :")  
    &emsp;POUR i de 1 à N FAIRE  
    &emsp;&emsp;&emsp;&emsp;ECRIRE (T[i])  
    &emsp;FIN POUR  
    FIN  

    -> 4.  

* Deux dimensions. Le tableau **ventes : TABLEAU [3][4] D'ENTIER** contient les ventes de 3 producteurs sur 4 semaines. Afficher le total de chaque producteur, puis le numéro du producteur qui a le plus vendu.  
    -> 1. Ce qui entre : tableau ventes ; ce qui sort : le total de chaque producteur et le numéro du producteur qui a le plus vendu.  

    -> 2.  

    -> 3.  
    ALGORITHME Deux dimensions  
    VARIABLES  
    &emsp;&emsp;&emsp;ventes : Tableau[1..3][1..4] d'ENTIERS  
    &emsp;&emsp;&emsp;i, j : ENTIER  
    &emsp;&emsp;&emsp;sommeProd, maxVentes, meilleurProd : ENTIER  
    DEBUT  
    &emsp;&emsp;&emsp;maxVentes <- -1  
    &emsp;&emsp;&emsp;meilleurProd <- 1  
    &emsp;POUR i de 1 à 3 FAIRE  
    &emsp;&emsp;&emsp;sommeProd <- 0  
    &emsp;&emsp;POUR j de 1 à 4 FAIRE  
    &emsp;&emsp;&emsp;sommeProd <- sommeProd + ventes [i][j]  
    &emsp;&emsp;FIN POUR  
    &emsp;&emsp;&emsp;ECRIRE ("Total des ventes du producteur ", i, " : ", sommeProd)  
    &emsp;&emsp;SI (sommeProd > maxVentes) ALORS  
    &emsp;&emsp;&emsp;maxVentes <- sommeProd  
    &emsp;&emsp;&emsp;meilleurProd <- i  
    &emsp;&emsp;FIN SI  
    &emsp;FIN POUR  
    &emsp;&emsp;&emsp;ECRIRE ("Le producteur ayant le plus vendu est le numéro : ", meilleurProd)  
    FIN  

    -> 4.  