## Série 5 -- Fonctions et procédures  

* Carré. Ecrire la fonction **carre(n : ENTIER) : ENTIER**, puis un algorithme qui l'utilise pour afficher les carrés de 1 à 10.  
    -> 1. Ce qui entre : fonction ; ce qui sort : algorithme pour afficher les carrés de 1 à 10.  

    -> 2.  

    -> 3.  
    ALGORITHME Carre  
    VARIABLES  
    &emsp;Fonction carre (n : ENTIER) : ENTIER  
    DEBUT  
    &emsp;&emsp;Retourner n * n  
    &emsp;FIN FONCTION  
    &emsp;Algorithme Afficher_Carres  
    &emsp;Variables :  
    &emsp;&emsp;i : ENTIER  
    DEBUT  
    &emsp;&emsp;POUR i de 1 à 10 FAIRE  
    &emsp;&emsp;&emsp;ECRIRE ("Le carré de ", i, " est : ", carre(i))  
    &emsp;&emsp;FIN POUR  
    FIN  

    -> 4.  

* Pair. Ecrire la fonction **estPair(n : ENTIER) : BOOLEEN**.  
    -> 1. Ce qui entre : fonction ; ce qui sort : fonction pair.  

    -> 2.  

    -> 3.  
    ALGORITHME Pair  
    VARIABLES  
    &emsp;Fonction estPair(n : ENTIER) : BOOLEEN  
    DEBUT  
    &emsp;Retourner (n MOD 2 = 0)  
    FIN FONCTION  
    FIN  

    -> 4.  

* Maximum. Ecrire la fonction **maximum(tab : TABLEAU DE REEL, n : ENTIER) : REEL** qui renvoie la plus grande des **n** valeurs du tableau.  
    -> 1. Ce qui entre : fonction ; ce qui sort : la plus grande des **n** valeurs du tableau.  

    -> 2.  

    -> 3.  
    ALGORITHME Maximum  
    &emsp;Fonction maximum(tab : Tableau de Reels, n : Entier) : REEL  
    VARIABLES  
    &emsp;&emsp;&emsp;&emsp;i : ENTIER  
    &emsp;&emsp;&emsp;&emsp;maxVal : REEL  
    DEBUT  
    &emsp;&emsp;&emsp;&emsp;maxVal <- tab[1]  
    &emsp;&emsp;POUR i de 2 à N FAIRE  
    &emsp;&emsp;&emsp;SI (tab[i] > maxVal) ALORS  
    &emsp;&emsp;&emsp;&emsp;maxVal <- tab[i]  
    &emsp;&emsp;&emsp;FIN SI  
    &emsp;&emsp;FIN POUR  
    &emsp;&emsp;&emsp;&emsp;Retourner maxVal  
    &emsp;FIN FONCTION  
    FIN  

    -> 4.  

* Prix TTC. Ecrire la fonction **prixTTC(ht : REEL, taux : REEL) : REEL**, puis l'utiliser pour afficher le prix TTC de trois articles saisis.  
    -> 1. Ce qui entre : fonction ; ce qui sort : le prix TTC de trois articles.  

    -> 2.  

    -> 3.  
    ALGORITHME Prix TTC  
    &emsp;Fonction prixTTC(ht : Réel, taux : Réel) : REEL  
    DEBUT  
    &emsp;&emsp;Retourner ht * (1 + taux / 100)  
    &emsp;FIN FONCTION  
    VARIABLES  
    &emsp;&emsp;i : ENTIER  
    &emsp;&emsp;prixHT, tauxTVA, ttc : REEL  
    DEBUT  
    &emsp;POUR i de 1 à 3 FAIRE  
    &emsp;&emsp;ECRIRE("--- Article ", i, " ---")  
    &emsp;&emsp;ECRIRE("Entrez le prix HT : ")  
    &emsp;&emsp;LIRE (prixHT)  
    &emsp;&emsp;ECRIRE("Entrez le taux de TVA (en %) : ")  
    &emsp;&emsp;LIRE(tauxTVA)  
    &emsp;&emsp;ttc <- prixTTC(prixHT, tauxTVA)  
    &emsp;&emsp;ECRIRE("Le prix TTC de l'article ", i, " est : ", ttc)  
    &emsp;FIN POUR  
    FIN  

    -> 4.  

* Ligne et triangle. Ecrire la procédure **afficherLigne(caractere : TEXTE, n : ENTIER)** qui affiche **n** fois le caractère puis passe à la ligne. La réutiliser pour refaire le triangle du ticket 3.9.  
    -> 1. Ce qui entre : procédure ; ce qui sort : triangle d'étoiles de la série 3.  

    -> 2.  

    -> 3.  
    ALGORITHME Ligne et triangle  
    Procédure afficherLigne(caractere : texte, n : ENTIER)  
    VARIABLES  
    &emsp;i : ENTIER  
    DEBUT  
    &emsp;POUR i de 1 à n FAIRE  
    &emsp;&emsp;EcrireSansRetour(caractere)  
    &emsp;FIN POUR  
    &emsp;ECRIRE("")  
    FIN PROCEDURE  
    ALGORITHME Triangle_Etoiles  
    VARIABLES  
    &emsp;i, hauteur : ENTIER  
    DEBUT  
    &emsp;ECRIRE("Entrez la hauteur du triangle : ")  
    &emsp;LIRE (hauteur)  
    &emsp;POUR i de 1 à hauteur FAIRE  
    &emsp;&emsp;afficherLigne("*", i)  
    &emsp;FIN POUR  
    FIN  

    -> 4.  

* Premiers. Ecrire la fonction **estPremier(n : ENTIER) : BOOLEEN**, puis afficher tous les nombres premiers inférieurs à 100.  
    -> 1. Ce qui entre : fonction ; ce qui sort : les nombres premiers inférieurs à 100.  

    -> 2.  

    -> 3.  
    ALGORITHME Premiers  
    Fonction estPremier(n : ENTIER) : BOOLEEN  
    VARIABLES  
    &emsp;&emsp;i : ENTIER  
    DEBUT  
    &emsp;SI (n <= 1) ALORS  
    &emsp;&emsp;Retourner Faux  
    &emsp;FIN SI  
    &emsp;POUR i de 2 à RacineCarree(n) FAIRE  
    &emsp;&emsp;SI (n MOD i = 0) ALORS  
    &emsp;&emsp;&emsp;Retourner Faux  
    &emsp;&emsp;FIN SI  
    &emsp;FIN POUR  
    &emsp;Retourner Vrai  
    FIN FONCTION  
    VARIABLES  
    &emsp;&emsp;k : ENTIER  
    DEBUT  
    &emsp;&emsp;ECRIRE("Nombres premiers inférieurs à 100 : ")  
    &emsp;POUR k de 2 à 99 FAIRE  
    &emsp;&emsp;SI (estPremier(k)) ALORS  
    &emsp;&emsp;&emsp;ECRIRE (k)  
    &emsp;&emsp;FIN SI  
    &emsp;FIN POUR  
    FIN  

    -> 4.  

*  Panier. Ecrire trois fonctions, puis l'algorithme principal qui affiche le total à payer :  
    + **sousTotal(prix : TABLEAU DE REEL, quantites : TABLEAU D'ENTIER, n : ENTIER) : REEL**
    + **remise(montant : REEL) : REEL**, avec les règles du ticket 2.7
    + **fraisLivraison(montantApresRemise : REEL) : REEL**, avec les règles du ticket 2.7  

    -> 1. Ce qui entre : trois fonction ; ce qui sort : le total à payer.  

    -> 2.  

    -> 3.  
    ALGORITHME Panier  
    Fonction sousTotal(prix: Tableau de Réels, quantites : Tableau d'Entiers, n : Entier) :  
    VARIABLES  
    &emsp;&emsp;i : ENTIER  
    &emsp;&emsp;total : REEL  
    DEBUT  
    &emsp;&emsp;total <- 0  
    &emsp;POUR i de 1 à n FAIRE  
    &emsp;&emsp;total <- total + (prix[i] * quantites[i])  
    &emsp;FIN POUR  
    &emsp;&emsp;Retourner total  
    FIN FONCTION  
    Fonction remise(montant: Réel) : REEL  
    DEBUT  
    &emsp;SI (montant >= 100) ALORS  
    &emsp;&emsp;Retourner montant * 0.10  
    &emsp;SINON  
    &emsp;&emsp;Retourner 0  
    &emsp;FIN SI  
    FIN FONCTION  
    Fonction fraisLivraison(montantApresRemise : Réel) : REEL  
    DEBUT  
    &emsp;SI (montantApresRemise >= 50) ALORS  
    &emsp;&emsp;Retourner 0  
    &emsp;SINON  
    &emsp;&emsp;Retourner 5.90  
    &emsp;FIN SI  
    FIN FONCTION  
    ALGORITHME Facture_Totale  
    VARIABLES  
    &emsp;&emsp;prix : Tableau[1..N] de Réels  
    &emsp;&emsp;quantites : Tableau[1..N] d'ENTIERS  
    &emsp;&emsp;n : ENTIER  
    &emsp;&emsp;st, rem, apresRemise, port, totalAPayer : REEL  
    DEBUT  
    &emsp;&emsp;st <- sousTotal (prix, quantites, n)  
    &emsp;&emsp;rem <- remise(st)  
    &emsp;&emsp;apresRemise <- st - rem  
    &emsp;&emsp;port <- fraisLivraison(apresRemise)  
    &emsp;&emsp;totalAPayer <- apresRemise + port  
    &emsp;&emsp;ECRIRE("Sous-total : ", st)  
    &emsp;&emsp;ECRIRE("Remise : -"; rem)  
    &emsp;&emsp;ECRIRE("Frais de livraison : ", port)  
    &emsp;&emsp;ECRIRE("Total à payer : ", totalAPayer)  
    FIN  

    -> 4.  

**Question pour tous** : une variable déclarée dans une fonction existe-t-elle en dehors ? Vérifier votre réponse sur le ticket 5.4.  
Non, elle n'existe que dans la fonction.  
