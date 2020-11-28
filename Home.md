# Boucle

Nettoyage fichier ES 	
- supression des produits si prix et ref vides	
- supression de ligne si désignation produit vide		
	
Création de listes contenant les doublons de ref FR et ES		
	
Vérification catalogue FR, si présence ref vide le programme renvoi une erreur.	
	
**Boucle 1**
	
-  Si les doublons FR ne sont pas des doublons ES	
	-	Erreur 1	
		
**Boucle 2**	

(*comparaison classique = comparaison prix/origine/promo*)
	
-  Si ref FR est présente dans la liste des doublons ES	
	- recherche par nom	
		- si aucune correspondance -> erreur 02
		- si 2 ou + correspondances -> erreur 03
		- si 1 correspondance
			- comparaison REF
				- si ref identiques -> compaison classique
				- si ref différentes -> erreur 14	

- Sinon
	- recherche par ref
		- si échec recherche -> recherche par nom
			- si aucune correspondance -> erreur 04
			- si 2 ou + correspondances -> erreur 05
			- si 1 correspondance -> erreur 06
				- comparaison classique
		- si doublon -> erreur 07
		- si 1 correspondance
			- comparaison classique