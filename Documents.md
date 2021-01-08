## Diagramme UML : 

![Diagramme UML](https://user-images.githubusercontent.com/59198120/104028335-e3ace500-51c8-11eb-8ee4-ff63618363ff.png)
## Description :

* Map :
La classe map correspond à la génération de la map. L’utilisateur introduira la taille de la
map via un input, il définira la largeur et la longueur qui sont les attributs de la map de plus
que le mode souhaité, ensuite les obstacles, la princesse et le personnage seront généré
aléatoirement sur la map.
* User :
Une fois l’utilisateur ayant atteint la princesse, il aura fini la partie, il verra son score ainsi 
que la taille de la map et un input demandant d’entrer son pseudo.
(Son pseudo ainsi que son score et la taille de la map seront enregistrés dans une base de
données)
* Case :
X et y sont les coordonnées de chaque case, contenue case définit le contenue de la case
(par exemple : 0 = case dispo, 1 = obstacle, 2=princesse)
* Items :
Bonus sont des additions au score de l’utilisateur à l’inverse malus qui sont des
soustractions.
* Type :
La classe type déterminera le type de la case, soit une case dispo, soit un obstacle, le
personnage ou le point de réussite.
* Controleur :
Le contrôleur est le maitre du jeu, il déplacera le personnage(haut,bas ,gauche,droit) dans la
map ainsi que sur l’interface graphique.



## Cahier des charges :

Circonstance
Dans le cadre de la création de sa plateforme de jeu, Monsieur J. Joestar nous demande de
programmer un mini-jeu de type réflexion/puzzle. Celui-ci devra être simple à prendre en main et
ludique. Afin de faciliter le lien entre le jeu et la plateforme, Monsieur Joestar demande que le jeu soit
programmé en python. L’interface graphique sera simple et dans un style plutôt rétro afin de
correspondre avec le thème général de la plateforme du client.
Présentation du projet
Le but de notre projet est de créée un jeu, qui sera un mini-jeu jouable en console par ligne de
commande. Ce jeu est un petit labyrinthe représenté par une grille d’une taille définie avec des
obstacles représentés par un caractère spéciale choisis, qui seront ajoutés dans la grille de manière
aléatoire, le caractère aura pour but en se déplaçant d’atteindre la case finale pour valider le niveau.
Intervenants 
//////////////