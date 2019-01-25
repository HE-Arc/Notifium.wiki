# Notifium
R. Margueron / F. Mottier / S. Salomon

Haute-École Arc

25 janvier 2018

---
## Application
- Application natives Android (java)
- API 28
- Système centralisé d'alertes
- Notifications
===
## Sommaire
2. Alertes
3. Interfaces graphiques
4. Stockage
5. Service
6. Démonstration
7. Améliorations possibles

---
## Alertes
- Temporelles
- Positionnelles
- Batterie

===
#### Fonctionnement
- Gérées par AlertStorage
- Liste de conditions
- Évaluation en cascade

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
## Géolocalisation
- Complexe
- Natif
- Google

===
### LocationManager
- Fourni par android
- Récupère la position
- GPS
- Network

===
### LocationResolver
- Wrapper de LocationManager
- Fournit la position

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
- Vérification des inputs
- Menu adaptatif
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
- Évaluation des alertes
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
- Localisation complexe à fournir à l'utilisateur
- Régression des outils pour les services
---
## Questions
