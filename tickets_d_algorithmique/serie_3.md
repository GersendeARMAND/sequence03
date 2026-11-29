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