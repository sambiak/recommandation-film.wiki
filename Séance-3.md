Compte rendu Mercredi 8 février 

Résumé de ce qu’on a fait depuis mercredi dernier

Nous avons parlés des problèmes rencontrées avec les différentes fonctions (Nan,fonction moyenne par film …). De plus nous avons fait un recap des fonctions que nous avons faite.

conseil → trouver 2 noms pour index du tableau et id original(pour celui du fichier), voir si nos fonctions sont plus faciles à écrire avec id original ou « nos » id.

idée →  faire des test pour les fonctions

Recap du MOOC
Régression linéaire
n exemples (xi, yi)...(xn,yn) ou i =[0,1,….,n]
xi Є Rd et yi Є R

xi=vecteur de descripteur ,variables qui sert à prédire yi 
yi=quantité à prédire 
Il nous faut une fonction de prédictions(hypothèse), hθ : Rd→ R
Notion de modèle → on choisit de se restreindre aux fonctions de prédictions linéaires.

cost fonction → dérivé pratique
J(θ)= 1/2n(Σ(hθ-yi)² 
J(θ) : RD+ 1 → R

Problème= minimiser J(θ) (descente du gradient)
Résolution → algorithme descente du gradient 

Problème de régression avec nos données

Pour la semaine prochaine, trouver le lien entre la fonction de prédiction et nos données , appliquer ce que l’on a.
Il nous faudrait d films déjà notée par n utilisateurs   
tableau avec n/d sans Nan → on veut prédire la note d’un nouveau film
On doit donc extraire un petit nombre d’utilisateur avec un petit nombre de film.
C’est à dire faire une extraction de sous ensemble de nos données pour qu’il n’y ait pas de Nan  
On peut alors essayer de prédire la note d’un film à partir des autres films 
question : comment extraire ces données ? (le but étant qu’il y en est un max)

trouver si possible erreur de prédiction 








