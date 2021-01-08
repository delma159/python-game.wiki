# Cahier des charges : 

## Circonstance
Dans le cadre de la création de sa plateforme de jeu, Monsieur J. Joestar nous demande de
programmer un mini-jeu de type réflexion/puzzle. Celui-ci devra être simple à prendre en main et
ludique. Afin de faciliter le lien entre le jeu et la plateforme, Monsieur Joestar demande que le jeu soit
programmé en python. L’interface graphique sera simple et dans un style plutôt rétro afin de
correspondre avec le thème général de la plateforme du client.
## Présentation du projet
Le but de notre projet est de créée un jeu, qui sera un mini-jeu jouable en console par ligne de
commande. Ce jeu est un petit labyrinthe représenté par une grille d’une taille définie avec des
obstacles représentés par un caractère spéciale choisis, qui seront ajoutés dans la grille de manière
aléatoire, le caractère aura pour but en se déplaçant d’atteindre la case finale pour valider le niveau.
## Intervenants
### Client :
* Nom : Jospeh Joestar
* Téléphone : 0466 66 66 66
* Mail : j.joestar@jojo.jp
* Ville : Bruxelles
### Développeurs
*  Nom : Devashish Basnet, Adel Salhi
* Téléphone : 0483 12 10 66
* Mail : python@hotmail.com
* Ville : Waterloo
## Cible - Utilisateurs
Les cibles de ce jeu sont les joueurs de jeux vidéo. Mais aussi tout types de personnes voulant
simplement passer du temps. En effet les jeux présents sont des jeux rapides et simple qui permettent
de raccourcir les trop longs moments d’ennui.
## Charte Graphique et Ergonomique
L’interface sera composée d’une grille représentant un labyrinthe. Le personnage contrôlé, les
obstacles et la case finale seront représentés par différents caractères définis.
Un tableau récapitulatif sera mis en place dans le but de légender les caractères utilisés. Cet affichage
sera visible en console.
Cette interface sera visible en console, il y aura également une interface graphique assez simple de
type « rétro ».

![image](https://user-images.githubusercontent.com/59198120/104031120-a21e3900-51cc-11eb-8701-8dc6043ccf35.png)

## Planification et Organisation
Le projet doit être rendu et fonctionnel pour la fin du mois de décembre 2020.
Des démos et réunions seront planifiés chaque mercredi matin vers 9h30. Ces réunions serviront à
montrer l’état d’avancement du projet et de discuter les éventuels problèmes. Ces réunions
s’effectueront durant tout le projet.
### Planification
1. Plan technique du projet (26 octobre 2020 – 30 octobre 2020)
   * Création du cahier des charges
   * Création du MVP
   * Création du diagramme UML
2. Codage (2 novembre 2020 – 6 Novembre 2020)
   * Codage de l’ensemble du projet en Python
3. Test (9 novembre 2020 – 13 novembre 2020)
   * Vérification des fonctionnalités du programme
   * Vérification de l’ergonomie du programme
Démo Finale du Programme (date inconnue )
 Présentation du programme et défense du projet.
 Éventuels changements de dernières minutes sur demande du client.
## Contraintes
- Sur demande du client, le langage de programmation sera le Python 3.8.
- Le programme devra fonctionner sans erreurs, les commandes de l’utilisateurs seront à
rentrer sous forme d’input en console.
- L’interface graphique sera simple et de type rétro.
- Le jeu doit être simple à prendre en main, il doit être fluide.
## Demandes Fonctionnelles
- Une map composé de cases dont la largeur et la longueur seront définis par l’utilisateur via
un input.
- Des obstacles placés aléatoirement sur la map, définis en fonction du nombre de case totale
(exemple : si total case < 20 && >10  7 obstacles, si total case < 30 && >20  10)
- Un personnage qui aura la possibilité de se déplacer (haut, bas, droite, gauche).
- Un point de fin de niveau immobile qui sera représenté par la princesse.
- Des bonus placés sur des positions aléatoires au chargement de la map qui ajoute 1 à 5
points au score. (En fonction du nombre de case totale)
- Des malus placés sur des positions aléatoires au chargement de la map qui retire 1 à 5 points
au score. (En fonction du nombre de case totale)
- Enregistrement de pseudo dans une base de données à la fin de la partie.
- Affichage des scores trié
- Création d’un interface graphique
## Fonctionnalités
- Possibilité d’enregistrer son score et son pseudo
- Création d’un mode de jeu (différent du principale)
- Ajout d’item (bonus/malus)
