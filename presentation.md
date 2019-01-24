# Notifium
Raphaël Margueron / Fabien Mottier / Segan Salomon

Haute-École Arc

25 janvier 2018

===
## Sommaire
1. Application
2. Alertes
3. Interfaces graphiques
4. Stockage
5. Service
6. Démonstration
7. Améliorations possibles

---
## Application
- Application natives Android (java)
- Système d'alertes centralisé
- Notifications

---
## Alertes
- Temporelles
- Positionnelles
- Batterie

===
#### Fonctionnement
- Gérées par AlertStorage
- Liste de conditions
- Evaluation en cascade

===
### AlertStorage
- Gestion des alertes
- Singleton

===
### Déclencheurs (trigger)
- Contenu dans une alerte
- ET logique

===
#### Fonctionnement
- Liste de conditions
- Méthode d'évaluation

===
### Conditions (conditions)
- Contenu dans un déclencheur
- OU logique

===
#### Fonctionnement
- Méthode d'évaluation

---
## Interfaces graphiques
===
![](img/addAlertTime.jpeg)
===
![](img/addAlertPeriodicDay.jpeg)
===
![](img/addAlertPeriodicWeek.jpeg)
===
![](img/addAlertPeriodicMonth.jpeg)
===
![](img/addAlertLocation.jpeg)
===
![](img/addAlertBattery.jpeg)

===
### La liste des alertes
- Divers filtres
- Suppression d'alerte
- Accès à l'ajout d'une alerte
===
![](img/listAlert.jpeg)

===
### La création d'une alerte
===
...

---
## Stockage
...

===
### JSON
- Liste d'alertes -> liste de triggers -> liste de conditions
- Accessible depuis l'application et le service.
- Utilisable partout

===
### Sérialisation
- Gson
- LocalTime & LocalDate

---
## Service
- Toujours actif
- Séparé de l'application
- Actif périodiquement
===
![](img/notifications.jpeg)

---
## Démonstration
...

---
## Améliorations possibles
- Editer une alerte
- Google maps
- IFTTT

---
## Questions
...
