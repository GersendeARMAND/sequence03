## Série 2 -- Conditions

* Majorité. Demander un âge, afficher "majeur" ou "mineur".  
    -> 1. Ce qui entre : un âge ; Ce qui sort : "majeur" ou "mineur".

    -> 2. 

    -> 3.   
    ALGORITHME Majorité  
    VARIABLES  
        &emsp;age : ENTIER  
        &emsp;majeur : TEXTE  
        &emsp;mineur : TEXTE  
    DEBUT  
        &emsp;LIRE age
        &emsp;SI age >= 18 ALORS  
        &emsp;&emsp;ECRIRE "majeur"  
        &emsp;SINON  
        &emsp;&emsp;ECRIRE "mineur"  
        &emsp;FIN SI  
    FIN  
    
    -> 4.

* Parité. Demander un entier, afficher "pair" ou "impair".  
    -> 1. Ce qui entre : un entier ; ce qui sort : "pair" ou "impair"

    -> 2.

    -> 3.   
    ALGORITHME Parité  
    VARIABLES  
        &emsp;&emsp;unEntier : ENTIER  
    DEBUT  
        &emsp;&emsp;LIRE unENTIER  
        &emsp;SI unEntier MOD 2 = 0 ALORS  
        &emsp;&emsp;ECRIRE "pair"  
        &emsp;SINON  
        &emsp;&emsp;ECRIRE "impair"  
        &emsp;FIN SI   
    FIN  

    -> 4.

* Le plus grand. Demander deux nombres, afficher le plus grand. Que faites-vous s'ils sont égaux ?  
    -> 1. Ce qui entre : deux nombres ; ce qui sort : un nombre .......

    -> 2.

    -> 3.    
    ALGORITHME Le plus grand  
    VARIABLES  
    &emsp;&emsp;nombreUn : REEL  
    &emsp;&emsp;nombreDeux : REEL  
    DEBUT  
    &emsp;&emsp;LIRE nombreUn  
    &emsp;&emsp;LIRE nombreDeux  
    &emsp;SI nombreUn > nombreDeux ALORS  
    &emsp;&emsp;ECRIRE nombreUn  
    &emsp;SINON nombreDeux  
    &emsp;FIN SI  
    FIN  

    -> 4.

* Tarif d'une sortie. Le tarif dépend de l'âge : moins de 12 ans, 5 € ; de 12 à 25 ans, 8 € ; de 26 à 64 ans, 12 € ; 65 ans et plus, 7 €. Demander l'âge, afficher le tarif.  
    -> 1. Ce qui entre : un âge ; ce qui sort : le tarif.

    -> 2.

    -> 3.   
    ALGORITHME Tarif d'une sortie  
    VARIABLES  
        &emsp;&emsp;age : ENTIER  
        &emsp;&emsp;moins12 : ENTIER  
        &emsp;&emsp;12_25 : ENTIER  
        &emsp;&emsp;26_64 : ENTIER  
        &emsp;&emsp;65_Plus : ENTIER  
        &emsp;&emsp;tarifM12 : ENTIER  
        &emsp;&emsp;tarif12_25 : ENTIER  
        &emsp;&emsp;tarif26_64 :  ENTIER  
        &emsp;&emsp;tarif65_Plus : ENTIER  
    DEBUT  
        &emsp;&emsp;tarifsM12 <- 5  
        &emsp;&emsp;tarif12_25 <- 8  
        &emsp;&emsp;tarif26_64 <- 12  
        &emsp;&emsp;tarif65_Plus <- 7  
        &emsp;&emsp;LIRE âge  
    &emsp;SI age < 12 ALORS  
        &emsp;&emsp;ECRIRE tarifsM12  
    &emsp;SINON SI age >= 12 ET âge < 26 ALORS  
        &emsp;&emsp;ECRIRE tarif12_25  
    &emsp;SINON SI age >= 26 ET âge < 65 ALORS  
        &emsp;&emsp;ECRIRE tarif26_64  
    &emsp;SINON SI age >= 65 ALORS  
        &emsp;&emsp;ECRIRE tarif65_Plus  
    &emsp;FIN SI  
    FIN  

    -> 4.

* Difficulté d'un sentier. On saisit la durée en heures et le dénivelé en mètres. Le sentier est "difficile" si la durée dépasse 6 h **ou** si le dénivelé dépasse 1000m ; "facile" si la durée est d'au plus 3 h **et** le dénivelé d'au plus 300 m ; "moyen"" dans les autres cas.  
    -> 1. Ce qui entre : durée en heures et le dénivelé en mètres ; ce qui sort : les difficultés "difficile", "facile" et "moyen".

    -> 2. 

    -> 3.   
    ALGORITHME Difficulté d'un sentier  
    VARIABLES  
        &emsp;&emsp;duree_Heures : REEL  
        &emsp;&emsp;denivele : REEL  
        &emsp;&emsp;difficile : TEXTE  
        &emsp;&emsp;moyen : TEXTE  
        &emsp;&emsp;facile : TEXTE  
    DEBUT  
        &emsp;SI duree_Heures > 6 OU denivele > 1000 ALORS  
        &emsp;&emsp;ECRIRE "difficile"  
        &emsp;SINON SI duree_heures <= 3 ET denivele <= 300 ALORS  
        &emsp;&emsp;ECRIRE "facile"  
        &emsp;SINON  
        &emsp;&emsp;ECRIRE "moyen"  
        &emsp;FIN SI  
    FIN  
    
    -> 4.

* Année bissextile. Une année est bissextile si elle est divisible par 4 mais pas par 100, ou si elle est divisible par 400. Demander une année, afficher la réponse. À tester avec 2024, 2026, 1900, 2000.  
    -> 1. Ce qui entre : une année ; ce qui sort : oui ou non.

    -> 2.

    -> 3.   
    ALGORITHME Année bissextile  
    VARIABLES  
        &emsp;&emsp;une_annee : ENTIER  
        &emsp;&emsp;anneeBissextile : BOOLEEN   
    DEBUT  
        &emsp;&emsp;LIRE une_annee  
        &emsp;SI une_annee MOD 4 = 0 ET une_annee MOD 100 = 0 ALORS  
        &emsp;&emsp;anneeBissextile <- FAUX  
        &emsp;&emsp;ECRIRE anneebissextile  
        &emsp;SINON SI une_annee MOD 4 = 0 ET une_annee MOD 100 > 0 OU < 0 ALORS  
        &emsp;&emsp;anneeBissextile <- VRAI  
        &emsp;&emsp;ECRIRE anneeBissextile  
        &emsp;SINON SI une_annee MOD 4 = 0 ET une_annee MOD 100 = 0 OU une_année MOD 400 = 0  
        &emsp;&emsp;anneeBissextile <- VRAI  
        &emsp;&emsp;ECRIRE anneeBissextile  
        &emsp;FIN SI  
    FIN   
    
    -> 4.

* Remise et livraison. On saisit le montant d'un panier. Remise de 10 % à partir de 100 €, de 5 % à partir de 50 €, aucune en dessous. La livraison coûte 6 €, offerte si le montant **après remise** atteint 80 €. Afficher la remise, les frais de livraison et le total à payer.  
    -> 1.

    -> 2.

    -> 3.
    ALGORITHME Remise et livraison  
    VARIABLES  
        &emsp;&emsp;panier : REEL  
        &emsp;&emsp;remise : REEL  
        &emsp;&emsp;montant_remise : REEL  
        &emsp;&emsp;livraison : REEL  
        &emsp;&emsp;total : REEL  
    DEBUT  
        &emsp;&emsp;LIRE panier  
        &emsp;SI panier >= 100 ALORS  
        &emsp;&emsp;remise <- 0.10
        &emsp;&emsp;panier <- panier * 0.10  
        &emsp;SINON SI panier >= 50 ALORS  
        &emsp;&emsp;remise <- 0.05
        &emsp;&emsp;panier <- panier * 0.05  
        &emsp;SINON  
        &emsp;&emsp;remise <- 0  
        &emsp;FIN SI  
        &emsp;&emsp;montant_remise <- panier - remise  
        &emsp;SI montant_remise >= 80 ALORS  
        &emsp;&emsp;livraison <- 0  
        &emsp;SINON  
        &emsp;&emsp;livraison <- 6  
        &emsp;FIN SI  
        &emsp;&emsp;total <- montant_remise + livraison  
        &emsp;&emsp;ECRIRE "remise : ", remise, " €"  
        &emsp;&emsp;ECRIRE "frais de livraison : ", livraison, " €"  
        &emsp;&emsp;ECRIRE "total : ", total, " €"  
    FIN  

    -> 4.
