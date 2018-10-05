# Spécification

L'application permet de gérer nos différentes alertes. Ces alertes sont définies par une condition (heure, géolocalisation, etc.) et un signalement (notification, sonnerie).

## Menu de gestion

### Accueil

On voit la liste des alertes triées par nom. Il y a un bouton "+" qui permet de créer une alerte en fonction d'un type de condition prédéfini et lui définir un type de signalement, notification avec texte ou alarme (sonnerie).

Lorsqu'on maintient un clic durant  une seconde sur une alerte, on passe sur l'écran d'édition d'une notification.

Lorsqu'on swippe de gauche à droite ou droite à gauche, cela supprime la notification.

### Edition notification

Au sommet, il y a un textbox pour définir le nom. En-dessous on sélectionne le signalement. En-dessous, on lui sélectionne un type de condition et la liste des paramètres apparaissent juste dessous. En-dessous, on sélectionne un signalement et la liste des paramètres apparaissent juste dessous.

## Types de condition

### Dates/Heures

Les différents types de configurations :

1. On doit pouvoir sélectionner une heure de la journée et sélectionner quels jours de la semaine, elle se répète.
2. On doit pouvoir sélectionner un jour et une heure spécifique
3. On doit pouvoir sélectionner chaque numéro de jour d'un mois (ex: chaque 12 du mois)

### Géolocalisation

On doit pouvoir sélectionner une zone géolocalisée avec un certain rayon et choisir si le déclencheur se lance à l'entrée ou la sortie.

### BAtterie

On doit pouvoir lancer une alerte quand la batterie descend en-dessous d'un certain seuil ou quand il dépasse un certain seuil.

## Types de signalement

### Notification

L'application envoie une notification avec un petit texte qu'on aura prédéfini.

### Alarme

L'application lance une alarme(sonnerie).

## Evolution envisagée

* Les alertes ont une liste de conditions et de signalement
  * Se déclenche quand l'un ou l'autre est vrai
  * Se déclenche quand l'une et l'autre est vrai
* Ajouter des filtres sur le menu principal
* Ajouter des icônes sur les notifications sur le menu principal
* Utiliser l'API IFTTT pour créer un nouveau type de signalement pour lier notre application a des smartwatch
* Permettre d'activer/désactiver des notifications, des conditions ou des signalements
* Pouvoir sélectionner le type de sonnerie pour l'alarme
* Ajouter différents types d'alertes
  * Utilisation d'une minuterie
  * Stockage de données
  * Données possibles
  * Etc.