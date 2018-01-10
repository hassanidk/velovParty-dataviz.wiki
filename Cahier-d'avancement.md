# Semaine 1 - 16/11 au 23/11

## Actions réalisées

* Mise en place du repository GitHub
* Choix de la thématique du sujet
* Remplissage des "Five Design Sheet"
* Nous partons sur la visualisation de l'affluence des stations Velo'v en soirée dans la ville de Lyon

## "Five Design Sketch"

![](https://i.imgur.com/lalPNAD.jpg)
![](https://i.imgur.com/lz6haae.jpg)
![](https://i.imgur.com/ucfv3XG.jpg)
![](https://i.imgur.com/vvqmVMJ.jpg)


# Semaine 2 - 23/11 au 30/11

## Actions réalisées

* Rédaction de l'article présentant notre projet
* Réflection sur les différents outils que nous allons utiliser
* Amélioration de notre thématique de projet(Disponible dans l'article)

## Diverses API/Sites/Techno à utiliser
* API Google Map (Pour récuperer les période d'affluence d'un endroit). L'API Google Map ne nous permet pas cependant d'avoir accès à
  ces données. Pour ce faire, nous avons découvert la librairie "PopularTimes" qui réalise cela
  https://github.com/m-wrzr/populartimes
* API FourthSqaure, pour récuperer les différents bars de Lyon. Nous pensons qu'il est possible de le faire directement via l'API Google,
  mais dans le doute , nous gardons cela
* API OpenDataLyon, pour récuperer sur une durée d'une semaine, toutes les donnés liées aux différentes stations Velo'v

# Semaine 3 - 30/11 au 7/12

## Actions réalisées

* Import des données des différentes stations velo'v d'une semaine dite "normale"
  Semaine allant du 27/11 00H00 au 03/12 22h00
* Mise en place de la page web en attendant la réalisation finale
* 

## Demarches effectuées
* Utilisation de l'API du grand Lyon
* TODO

# Semaine 4 - 07-12-2017
2 représentations : 
-la première avec affichage de l'évolution des stations de velo'v + parking et lorsqu'on clique sur une des stations, les informations liées à cette station apparaissent à droite dans une tooltip.

-la seconde dans laquelle on peut faire une sélection manuelle sur la carte (broching à la souris) et cela superpose les informations sur chacune des stations appartenant à la zone. L'objectif est de conseiller l'utilisateur sur quel moyen de transport il devrait choisir selon son lieu d'arrivée.

https://data.rennesmetropole.fr/explore/dataset/etat-des-stations-le-velo-star-en-temps-reel/table/?sort=idstation
 
![](https://img15.hostingpics.net/pics/313317interface1.png)
![](https://img15.hostingpics.net/pics/916217interface2.png)

Todo :
- Creer la carte 
- Ajouter les stations vélo en temps réel
- Ajouter les stations parking en temps réel
- Garder un historique de ces stations (par intervalle à définir) sur 1 semaine

# Semaine 5 - 14-12-2017

# Semaine 6 - 21-12-2017
- Faire le script pour récupérer des données (1 à 7 jours pour toutes les heures) pour la prédiction (Kassim) - Fait 
- Ajouter les parkings + visualisation des noms et préparation des données (Tangui)
- Marqueurs de visualisation + animation (Anthony)
- Séparer la visualisation en 2, la carte + une fenêtre pour les informations (Kassim) - Fait
- Outil de sélection multiple (ctrl + clic / souris) (Kassim) - Fait
- Création du graph : historique sur 24h + prédiction sur 24h (Anthony)

Pour l'affichage des données dans le graph : 
Graphique par rapport à une heure t --> -24h / +24h avec intervalle toutes les heures
24 heures passées récupérées grâce aux données sauvegardées du script
24 heures de prévisions par rapport au même jour de la semaine dernière
format du type : 
{ id : 42
   { Mardi 20 0h00 : 50%
    ....
   }

Graph de comparaison (en dev) : http://blockbuilder.org/AnthonyBrage/21ec77449fc45a4fbfac0d4bf16094f9

![](https://i.imgur.com/takVhMz.png)