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
        &emsp;LIRE a
        &emsp;LIRE b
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
        &emsp;LIRE TotalMinutes  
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
        &emsp;nbrmin10 <- montantEnt DIV 10  
        &emsp;reste <- montantEnt MOD 10  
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
