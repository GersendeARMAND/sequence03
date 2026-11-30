# Algorithmes débranchés -- le robot idiot
## Manche 1 -- La tartine

* Ecrire, étape par étape, comment préparer une tartine beurrée à partir de :
    + un sachet de pain de mie fermé, 
    + une plaquette de beurre emballée, 
    + un couteau posé sur la table.

        1. Ouvrir le sachet de pain de mie
        2. Ouvrir la plaquette de beurre emballée
        3. Prendre une tranche de pain de mie
        4. Saisir le couteau posé sur la table
        5. Récupérer du beurre avec le couteau en faisant glisser le couteau au-dessus de la plaquette de beurre déballée
        6. Etaler le beurre qui est sur le couteau, sur la tranche de pain de mie

-> tartine beurrée préparée.

Blocage observé : il manque des étapes, et utilisation de verbes qui n'étaient pas dans la liste.

Ce qui manquait dans l'instruction : rien. 

## Manche 2 -- Le dessin dicté

**Figure géométrique :**
1. Dessiner un carré d'environ 4 cm de côté
2. Au-dessus du carré, faire un cercle d'environ 2.5 cm de diamètre, coincident au milieu du côté haut du carré
3. En bas à droite du carré, coincide un triangle rectangle isocèle (il a deux côtés de même longueur). Le côté qui coincide avec le carré est l'un de ses deux côtés égaux. L'autre côté égaux (qui n'est donc pas l'hypoténuse) se trouve sur la même ligne du côté bas du carré. L'hypoténuse forme deux angles de 45 degrès avec les deux autres côtés.

Les deux dessinateurs avaient le même texte. Ont-ils obtenu le même dessin ? Qu'est-ce-qui, dans le texte, laissait le choix ?

Oui, ils ont obtenu le même dessin.

## Manche 3 -- Décider et répéter

Ecrire en français structuré, avec les mots "Si... ALORS... SINON" et "TANT QUE... FAIRE" : 

1. **Le feu tricolore** : ce que fait un piéton devant un feu, selon sa couleur.  
-> **SI** le feu tricolore est rouge **ALORS** le piéton traverse **SINON** il patiente.

2. **Le distributeur** : rendre la monnaie sur un billet de 10 € pour un article à 6 €, avec des pièces de 2 € et de 1 €.

    -> **SI** le distributeur reçoit un billet de 10 € pour un article à 6 € **ALORS** il rend la monnaie avec deux pièces de 2 € **SINON** avec une pièce de 2 € et deux pièces de 1 €.

3. **Le tri de cartes** : vous tenez dix cartes numérotées, mélangées, face cachée ; vous ne pouvez en retourner que deux à la fois. Décrire comment trouver la plus grande.

    -> **SI** en retournant les deux premières cartes, la carte 1 est supérieure à la carte 2, **ALORS** je retourne face cachée la deuxième carte, **SINON** la première carte.
    **TANT QUE** je n'ai pas trouvé la carte la plus grande des dix cartes, **FAIRE** le tirage de la carte suivante et, retourner face cachée la carte inférieure jusqu'à trouver la plus grande des cartes.

Faire exécuter chaque texte par le robot du trio voisin, avec de vraies cartes pour le troisième.

## Manche 4 -- Ce qu'on retient

+ Définition d'un algorithme, en une phrase : une suite d'instructions à exécuter, dans le but de résoudre un problème donné.

+ Trois qualités d'une bonne instruction : simplicité, exactitude, exécutable.

+ Les trois "briques" (je n'en vois que deux) qu'on a utilisées dans la manche 3. Donnez-leur un nom : 
    * "SI... ALORS... SINON..." : condition,
    * "TANT QUE... FAIRE..." : boucle en continu tant que condition reste vraie. Dès qu'elle devient fausse, le programme passe à la suite.

Définition commune retenue : une suite d'instructions à exécuter, dans le but de résoudre un problème donné.

## Pour finir :

**Dix instructions au plus, l'algorithme d'un geste de mon ancien métier ou d'un loisir :**

Le geste d'une activité de mon ancien métier : conditionner des bocaux de caramel beurre salée à l'aide d'une doseuse :


1. Préparer 20 bocaux vides (car série choisie : 20) sur la partie gauche de la table, deux par deux, prêts à être déplacer, un à un, sous la doseuse.
2. Préparer les couvercles des bocaux sur la partie droite de la table.
3. Se placer en face de la doseuse, qui se situe au milieu de la table.
4. Mettre un premier bocal sous la doseuse.
5. Appuyer sur le bouton de mise en route d'une série.
6. La doseuse mesure et verse 210g de caramel beurre salé par bocal.
7. Dès que le premier bocal a été rempli ; refermer ce bocal avec un couvercle ; déplacer ce même bocal au plus loin sur la partie droite de la table (pour laisser place aux 19 autres bocaux de la série) et placer le prochain bocal vide sous la doseuse.
8. Répéter l'étape 7 jusqu'à la pose du couvercle du 20e bocal.
9. Lorsque les 20 bocaux sont remplis, les peser : si le bocal à un poids net inférieur à 210g, alors remplir à l'aide d'une cuillère, la différence. 
10. Pour commencer une autre série : répéter toutes les étapes, depuis la première jusque la septième inclus.
11. Lorsque tous les bocaux sont remplis (en général, il y en avait 180 à remplir au total par production), nettoyer la machine. 


# Tickets d'algorithmique -- séries 1 à 5

**Méthode pour chaque ticket :** 
1. Reformuler : qu'est-ce-qui entre, qu'est-ce-qui sort ?
2. Résoudre un exemple à la main.
3. Ecrire le pseudo-code.
4. Prévoir un jeu d'essai de trois cas (normal, limite, erreur) et le dérouler.
5. Faire relire par mon binôme.

## Série 1 -- Variables, saisie, affichage

* Bonjour. Demander son prénom à l'utilisateur et afficher "Bonjour" suivi du prénom.  
    -> 1. Ce qui entre : prénom de l'utilisateur ; ce qui sort : "Bonjour + prénom"

    -> 2.

    -> 3.   
    ALGORITHME Bonjour  
    VARIABLE  
        &emsp;Prénom : TEXTE  
    DEBUT  
        &emsp;LIRE Prénom  
        &emsp;ECRIRE "Bonjour", Prénom  
    FIN  

    -> 4.

* Surface. Demander la longueur et la largeur d'une pièce, afficher sa surface.  
    -> 1. Ce qui entre : longueur et largeur d'une pièce ; ce qui sort : surface.

   -> 2. 

   -> 3.    
    ALGORITHME Surface  
    VARIABLES  
        &emsp;Longueur : REEL  
        &emsp;Largeur : REEL  
        &emsp;Surface : REEL  
    DEBUT  
        &emsp;LIRE Longueur  
        &emsp;LIRE Largeur  
        &emsp;Surface <- Longueur * Largeur  
        &emsp;ECRIRE Surface  
    FIN  

    -> 4.

* Echange. Deux variables a et b contiennent chacune un nombre saisi. Echanger leurs valeurs, puis les afficher.  
    -> 1. Ce qui entre : deux variables ; ce qui sort : deux nombres ;

    -> 2.

    -> 3.   
    ALGORITHME Echange  
    VARIABLES  
        &emsp;a : REEL  
        &emsp;b : REEL  
        &emsp;c : REEL  
    DEBUT  
        &emsp;c <- a  
        &emsp;a <- b  
        &emsp;b <- c  
        &emsp;ECRIRE a   
        &emsp;ECRIRE b  
    FIN  
    -> 4.   

* Durée de randonnée. Une durée est saisie en minutes. L'afficher en heures et minutes. Exemple : 135 donne "2 h 15 min".  
    -> 1. Ce qui entre : durée en minutes ; ce qui sort : heures et minutes.

    -> 2.

    -> 3.   
    ALGORITHME Durée de randonnée  
    VARIABLE  
        &emsp;TotalMinutes : ENTIER  
        &emsp;Heures : ENTIER  
        &emsp;Minutes : ENTIER  
        &emsp;Duree : TEXTE  
    DEBUT  
        &emsp;LIRE Minutes  
        &emsp;Heures <- TotalMinutes DIV 60  
        &emsp;Minutes <- TotalMinutes MOD 60  
        &emsp;Duree <- Heures, "h", Minutes, "min"  
        &emsp;ECRIRE TotalMinutes donne "Duree"  
    FIN

    -> 4. 

* Prix TTC. Demander un prix hors taxes et un taux de TVA en pourcentage. Afficher le montant de la taxe et le prix TTC.  
    -> 1. Ce qui entre : prix hors taxes et taux de TVA en pourcentage ; ce qui sort : la taxe et le prix TTC.
    -> 2. 

    -> 3.   
    ALGORITHME Prix TTC  
    VARIABLES  
        &emsp;prixHorsTaxes : REEL  
        &emsp;tauxTVA : REEL  
        &emsp;montantTVA : REEL  
        &emsp;prixTTC : REEL  
    DEBUT  
        &emsp;LIRE prixHorsTaxes  
        &emsp;LIRE tauxTVA  
        &emsp;montantTVA <- prixHorsTaxes * tauxTVA  
        &emsp;prixTTC <- prixHorsTaxes + montantTVA  
        &emsp;ECRIRE montantTVA  
        &emsp;ECRIRE prixTTC  
    FIN  

    -> 4.

* Rendu de monnaie. Un montant entier en euros est saisi. Afficher le nombre minimal de billets de 10 €, de billets de 5 €, de pièces de 2 € et de pièces de 1 € pour le composer.  
    -> 1. Ce qui entre : un montant entier en euros ; ce qui sort : le nombre minimal de billets de 10 €, le nombre minimal de billets de 5 €, le nombre minimal de pièces de 2 €, et le nombre minimal de pièces de 1 €.

    -> 2.

    -> 3.   
    ALGORITHME Rendu de monnaie  
    VARIABLES  
        &emsp;montantEnt : ENTIER  
        &emsp;reste : ENTIER  
        &emsp;nbrmin10 : ENTIER  
        &emsp;nbrmin5 : ENTIER  
        &emsp;nbrmin2 : ENTIER  
        &emsp;nbrmin1 : ENTIER  
    DEBUT  
        &emsp;LIRE montantEnt  
        &emsp;nbrmin10 <- montant DIV 10  
        &emsp;reste <- montant MOD 10  
        &emsp;nbrmin5 <- reste DIV 5  
        &emsp;reste <- reste MOD 5  
        &emsp;nbrmin2 <- reste DIV 2  
        &emsp;nbrmin1 <- reste MOD 2  
        &emsp;ECRIRE "Billet de 10 € : ", nbrmin10  
        &emsp;ECRIRE "Billet de 5 € : ", nbrmin5  
        &emsp;ECRIRE "Pièce de 2 € : ", nbrmin2  
        &emsp;ECRIRE "Pièce de 1 € : ", nbrmin1  
    FIN  

    -> 4.

## Série 2 -- Conditions

* Majorité. Demander un âge, afficher "majeur" ou "mineur".  
    -> 1. Ce qui entre : un âge ; Ce qui sort : "majeur" ou "mineur".

    -> 2. 

    -> 3.   
    ALGORITHME Majorité  
    VARIABLES  
        &emsp;age : ENTIER  
        &emsp;majeur : ENTIER  
        &emsp;mineur : ENTIER  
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
        &emsp;&emsp;âge : ENTIER  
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
    &emsp;SI âge < 12 ALORS  
        &emsp;&emsp;ECRIRE tarifsM12  
    &emsp;SINON SI âge >= 12 ET âge < 26 ALORS  
        &emsp;&emsp;ECRIRE tarif12_25  
    &emsp;SINON SI âge >= 26 ET âge < 65 ALORS  
        &emsp;&emsp;ECRIRE tarif26_64  
    &emsp;SINON SI âge >= 65 ALORS  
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
        &emsp;&emsp;difficile : REEL  
        &emsp;&emsp;moyen : REEL  
        &emsp;&emsp;facile : REEL  
    DEBUT  
        &emsp;SI duree_Heures > 6 OU denivele > 1000 ALORS  
        &emsp;&emsp;ECRIRE difficile  
        &emsp;SINON SI duree_heures <= 3 ET denivele <= 300 ALORS  
        &emsp;&emsp;ECRIRE facile  
        &emsp;SINON  
        &emsp;&emsp;ECRIRE moyen  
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
        &emsp;SI      une_annee MOD 4 = 0 ET une_annee MOD 100 = 0 ALORS  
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
        &emsp;&emsp;panier <- panier * 0.10  
        &emsp;SINON SI panier >= 50 ALORS  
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

## Série 3 -- Boucles

* Compter. Afficher les entiers de 1 à 10, puis de 10 à 1.  
    -> 1. Ce qui entre : les entiers de 1 à 10 ; ce qui sort : les entiers de 1 à 10.

    -> 2.

    -> 3.   
    ALGORITHME Compter  
    VARIABLES  
        &emsp;&emsp;i : ENTIER  
    DEBUT  
        &emsp;POUR i DE 1 à 10 FAIRE  
        &emsp;&emsp;ECRIRE i  
        &emsp;FIN POUR  
        &emsp;POUR i DE 10 à 1 PAS -1 FAIRE  
        &emsp;&emsp;ECRIRE i  
        &emsp;FIN POUR  
    FIN  

    -> 4.

* Table de multiplication. Demander un entier, afficher sa table de 1 à 10 sous la forme "7 x 3 = 21".  
    -> 1. Ce qui entre : un entier ; ce qui sort : une table de multiplication sous la forme "7 x 3 = 21".

    -> 2.

    -> 3.   
    ALGORITHME Table de multiplication  
    VARIABLES  
        &emsp;&emsp;un_entier : ENTIER  
        &emsp;&emsp;i : ENTIER  
    DEBUT  
        &emsp;&emsp;LIRE un_entier  
        &emsp;POUR i DE 1 à 10 FAIRE  
        &emsp;&emsp;ECRIRE un_entier, "x", i, "=", un_entier * i  
        &emsp;FIN POUR  
    FIN  

    -> 4.

* Somme. Demander un entier N, afficher la somme des entiers de 1 à N.  
    -> 1. Ce qui entre : un entier N ; ce qui sort : somme des entiers de 1 à N.

    -> 2.

    -> 3.   
    ALGORITHME Somme  
    VARIABLES  
        &emsp;&emsp;N : ENTIER  
        &emsp;&emsp;i : ENTIER  
        &emsp;&emsp;somme_des_entiers : ENTIER  
    DEBUT  
        &emsp;&emsp;LIRE N  
        &emsp;&emsp;somme_des_entiers <- 0  
        &emsp;POUR i de 1 à N FAIRE  
        &emsp;&emsp;somme_des_entiers <- somme_des_entiers + i  
        &emsp;FIN POUR  
        &emsp;&emsp;ECRIRE somme_des_entiers  
    FIN  

    -> 4.

* Saisie controlée. Demander une note entre 0 et 20, et la redemander tant qu'elle n'est pas valide. Afficher la note retenue.  
    -> 1. Ce qui entre : une note entre 0 et 20 ; ce qui sort : une note valide.

    -> 2.

    -> 3.   
    ALGORITHME Saisie contrôlée  
    VARIABLES  
        &emsp;&emsp;note : ENTIER  
        &emsp;&emsp;note_valide : ENTIER  
    DEBUT  
        &emsp;&emsp;LIRE note  
        &emsp;TANT QUE note < 0 OU note > 20 FAIRE  
        &emsp;&emsp;ECRIRE "note invalide. Recommencez (entre 0 et 20)"  
        &emsp;&emsp;LIRE note  
        &emsp;FIN TANT QUE  
        &emsp;&emsp;ECRIRE "La note retenue est : ", note  
    FIN  
    
    -> 4.

* Moyenne. L'utilisateur saisit des notes, une par une, et tape -1 pour terminer. Afficher le nombre de notes et leur moyenne. Que se passe-t-il s'il tape -1 tout de suite ?  
    -> 1. Ce qui entre : des notes ; ce qui sort : le nombre de notes et leur moyenne.

    -> 2.

    -> 3.   
    ALGORITHME Moyenne  
    VARIABLES  
        &emsp;&emsp;note : REEL  
        &emsp;&emsp;nombre_de_notes : ENTIER  
        &emsp;&emsp;moyenne : REEL  
        &emsp;&emsp;somme : REEL  
    DEBUT  
        &emsp;&emsp;somme <- 0  
        &emsp;&emsp;nombre_de_notes <- 0  
        &emsp;&emsp;LIRE note  
        &emsp;TANT QUE note <> -1 FAIRE  
        &emsp;&emsp;somme <- somme + note  
        &emsp;&emsp;nombre_de_notes <- nombre_de_notes + 1  
        &emsp;&emsp;ECRIRE "Entrez une autre note (-1 pour terminer)"  
        &emsp;&emsp;LIRE note  
        &emsp;FIN TANT QUE  
        &emsp;SI nombre_de_notes > 0 ALORS  
        &emsp;&emsp;moyenne <- somme / nombre_de_notes  
        &emsp;&emsp;ECRIRE "nombre_de_notes : ", nombre_de_notes  
        &emsp;&emsp;ECRIRE "moyenne : ", moyenne  
        &emsp;SINON  
        &emsp;&emsp;ECRIRE "aucune note saisie"  
        &emsp;FIN SI  
    FIN  

    -> 4.

* Nombre mystère. Le nombre à deviner vaut 42. L'utilisateur propose des nombres ; le programme répond "trop grand" ou "trop petit" jusqu'à ce qu'il trouve, puis affiche le nombre d'essais.  
    -> 1. Ce qui entre : des nombres ; ce qui sort : le nombre d'essais.

    -> 2.

    -> 3.   
    ALGORITHME Nombre mystère  
    VARIABLES  
        &emsp;&emsp;nombre : ENTIER  
        &emsp;&emsp;nombre_essais : ENTIER  
        &emsp;&emsp;bon_nombre : ENTIER  
    DEBUT  
        &emsp;&emsp;bon_nombre <- 42  
        &emsp;&emsp;nombre_essais <- 0  
        &emsp;&emsp;LIRE nombre  
        &emsp;&emsp;nombre_essais <- nombre_essais + 1  
        &emsp;TANT QUE nombre <> bon_nombre FAIRE  
        &emsp;SI nombre < bon_nombre ALORS  
        &emsp;&emsp;ECRIRE "Trop petit"  
        &emsp;SINON  
        &emsp;&emsp;ECRIRE "Trop grand"  
        &emsp;FIN SI  
        &emsp;&emsp;ECRIRE "Essayez encore"  
        &emsp;&emsp;LIRE nombre  
        &emsp;&emsp;nombre_essais <- nombre_essais + 1  
        &emsp;FIN TANT QUE  
        &emsp;&emsp;ECRIRE "Bravo ! Le bon nombre était bien ", bon_nombre  
        &emsp;&emsp;ECRIRE "Nombre_essais : ", nombre_essais  
    FIN  

    -> 4.

* Factorielle. Demander un entier N positif ou nul, afficher N! (le produit des entiers de 1 à N ; par convention 0! vaut 1).  
    -> 1. Ce qui entre : un entier N positif ou nul ; ce qui sort : N!.

    -> 2.

    -> 3.   
    ALGORITHME Factorielle  
    VARIABLES  
        &emsp;&emsp;N : ENTIER  
        &emsp;&emsp;fact : ENTIER  
        &emsp;&emsp;i : ENTIER  
    DEBUT  
        &emsp;&emsp;ECRIRE "un entier positif ou nul"  
        &emsp;&emsp;LIRE N  
        &emsp;TANT QUE N < 0 FAIRE  
        &emsp;&emsp;ECRIRE "N doit être positif ou nul. Recommencez."  
        &emsp;&emsp;LIRE N  
        &emsp;FIN TANT QUE  
        &emsp;&emsp;fact <- 1  
        &emsp;POUR i de 1 à N FAIRE  
        &emsp;&emsp;fact <- fact * i  
        &emsp;FIN POUR  
        &emsp;&emsp;ECRIRE N, "! = ", fact  
    FIN  
    
    -> 4.

* Nombre premier. Demander un entier supérieur à 1, dire s'il est premier.  
    -> 1. Ce qui entre : un entier supérieur à 1 ; ce qui sort : s'il est premier.

    -> 2.

    -> 3.   
ALGORITHME Nombre premier  
VARIABLES  
        &emsp;&emsp;n, i : ENTIER  
        &emsp;&emsp;estPremier : BOOLEEN  
DEBUT  
        &emsp;&emsp;ECRIRE "Saisir un entier supérieur à 1 :"  
        &emsp;&emsp;LIRE n  
        &emsp;&emsp;estPremier <- VRAI  
        &emsp;POUR i allant de 2 à n - 1 Faire  
        &emsp;SI n MOD i = 0 ALORS  
        &emsp;&emsp;estPremier <- FAUX  
        &emsp;FIN SI  
        &emsp;FIN POUR  
        &emsp;SI estPremier = VRAI ALORS  
        &emsp;&emsp;ECRIRE n, " est un nombre premier"  
        &emsp;SINON  
        &emsp;&emsp;ECRIRE n, " n'est pas un nombre premier"  
        &emsp;FIN SI  
FIN  

    -> 4.

* Triangle. Demander une hauteur, afficher un triangle d'étoiles : une étoile sur la première ligne, deux sur la deuxième et ainsi de suite.  
    -> 1. Ce qui entre : une hauteur ; ce qui sort : un triangle d'étoiles.

    -> 2.

    -> 3.
    ALGORITHME Triangle  
    VARIABLES  
        &emsp;&emsp;hauteur : ENTIER  
        &emsp;&emsp;ligne : ENTIER  
        &emsp;&emsp;colonne : ENTIER  
        &emsp;&emsp;texte_ligne : CHAINE  
    DEBUT  
        &emsp;&emsp;LIRE hauteur  
        &emsp;POUR ligne allant de 1 à hauteur FAIRE  
        &emsp;&emsp;texte_ligne <- ""  
        &emsp;&emsp;POUR colonne de 1 à ligne FAIRE  
        &emsp;&emsp;&emsp;texte_ligne <- texte_ligne + '*'  
        &emsp;&emsp;FIN POUR  
        &emsp;&emsp;ECRIRE texte_ligne  
        &emsp;FIN POUR  
    FIN  
    
    -> 4.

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

* Panier. Ecrire trois fonctions, puis l'algorithme principal qui affiche le total à payer :  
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



