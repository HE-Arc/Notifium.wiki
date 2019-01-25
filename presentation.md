# Notifium
R. Margueron / F. Mottier / S. Salomon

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
### La liste des alertes
- Divers filtres
- Suppression d'alerte
- Accès à l'ajout d'une alerte
===
![](img/listAlert.jpeg)
### La création d'une alerte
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


---
## Permissions
- Obligatoire
- Impose l'autorisation

---
## Service
- Toujours actif
- Séparé de l'application

===
### Fonctionnement
- Evaluation des alertes
- Actif périodiquement

===
### Redémarrage
- Broadcast reciever
- Propre Contexte
- Binding

===
### Notifications
- Channel
- Une seule activation
===
![](img/notifications.jpeg)

===
### Sonnerie
- Une seule sonnerie
- Durée limitée

---
## Stockage
- Accessibilité
- Simplicité

===
### JSON
- Sauvegarde des alertes
- Bilbiothèque Gson

===
### Sérialisation
- LocalTime & LocalDate
- JsonObject

---
## Démonstration

---
## Améliorations possibles
- Editer une alerte
- Google maps
- IFTTT

---
## Conclusion
- Interfaces graphiques rébarbatifs et complexes
-
- Régression des outils pour les services autonomes

---
## Questions
