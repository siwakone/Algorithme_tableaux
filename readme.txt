Ce que vous visez
À ce point de contrôle, il vous est demandé d’écrire un algorithme qui remplit la description suivante :

Description:

Problème 1
 
Étant donné deux ensembles d’éléments, déterminez la somme de tous les éléments distincts de l’ensemble. En d’autres termes, déterminez la somme de tous les éléments présents dans l’un ou l’autre des ensembles donnés.
Exemple:
Série 1 : [3, 1, 7, 9], Série 2 : [2, 4, 1, 9, 3]
Sortie : 13 (éléments distincts 4, 7, 2 )
Donnez une solution à ce problème, en utilisant des tableaux

 
Problème 2
Vous êtes invité à écrire un algorithme qui remplit les conditions suivantes :

Nom : Produit scalaire
Description:
Ecrire une procédure, appelée dot_product qui calcule dans la variable ps, le produit scalaire de v1 et v2 (v1 et v2 sont des vecteurs de IR)
Écrivez un algorithme qui détermine, pour n paires de vecteurs donnés, si deux vecteurs de RI donnés sont orthogonaux, en appelant la procédure définie dans la question précédente. Le produit scalaire de deux vecteurs orthogonaux est nul.
Modifiez l’algorithme précédent si vous utilisez une fonction dot_product au lieu d’une procédure.

Instructions
Problème 1
Solution avec un tableau.

Initialiser la somme = 0.
Comparez chaque élément de l’ensemble un avec le deuxième ensemble et si l’élément n’est pas présent, ajoutez cet élément à la somme.
Faites ensuite l’inverse pour ajouter des éléments du deuxième ensemble.
Problème 2

Lors de la création de votre algorithme, vous devez :

Utilisez un tableau pour présenter le vecteur.
Utilisez une boucle imbriquée (une boucle à l’intérieur d’une autre si vous le souhaitez)
Utiliser différents types de paramètres de passage


echo "# Algorithme_tableaux" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/siwakone/Algorithme_tableaux.git
git push -u origin main