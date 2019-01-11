---
documentclass: "report"
title: "Rapport - Notifium - Projet Android"
papersize: "a4"
institute: "Haute École Arc"
author: "Raphaël Margueron / Fabien Mottier / Segan Salomon"
date: "Haute École Arc, le 10 janvier 2019"
geometry: margin=2cm
linestretch: 1.2
output: pdf_document
---

# Indroduction
Le but ce projet a tout d'abord été d'améliorer nos connaissances en développement d'applications Android.

# Analyse de besoins
Le but principal que nous nous sommes posé était de pouvoir, avoir une gestion d'alerte sur mobile. En utilisant les notifications (d'où le nom du projet), proposé par Android.

## Exigences fonctionnelles
Le cœur de l'application étant les alertes, nous nous devons d'avoir une gestion simple pour pouvoir les maintenir.

Les alertes pourront se déclencher selon les critères suivant :
- Le temps (Heure/Date)
- Le niveau batterie
- La position GPS

Pour le temps nous nous sommes également fixé de pouvoir utiliser avoir des alertes périodiques.

## Exigences non-fonctionnelles
<!-- todo -->
# Conception
<!-- todo -->
## Architecture logiciel
<!-- todo -->
## Spécification
<!-- todo -->
## Maquettes
<!-- todo -->

# Développement et réalisation
Lors du développement, chacun s'est vu attribué un ensemble de tâche définissant un pilier de l'application. Chacun de ses piliers était initialement indépendant et ceux-ci ont été mis en relation lors du premier déploiement sur un périphérique réel.

### Interface de création

Raphaël s'est occupé de fournir aux utilisateurs les interfaces nécessaires à la création d'une alerte en proposant des outils pour gérer les différentes conditions de cette dernière.

[...] TODO: à compléter

### Partie métier

Segan s'est occupé de la partie métier en implémentant les alerts avec leurs différents types de conditions ainsi que la présentation de celle-ci avec une liste pouvant être filtrée.

Afin de faciliter la gestion des conditions, l'implémentation d'une interface était nécessaire car les conditions n'ont pas nécessairement de lien entre elles. Cependant elles doivent toutes implémenter la méthode
```java
public bool evaluate() {}
```
Celle-ci va évaluer la condition d'une manière spécifique à la condition en fonction de son type.

Les alertes possèdent des triggers et ceux-ci possèdent des conditions. En suivant une telle logique il est alors possible d'avoir plusieurs façon de déclencher une même alerte.
Les triggers effectue un "OR" entre eux, quant aux conditions elles effectuent un "AND" entre elles.

### Service

Fabien s'est occupé de la partie arrière de l'application, le service tournant en arrière-plan veillant à évaluer de manière régulière les différentes alertes et de les déclencher si nécessaire.

TODO: à compléter

[...]

<!-- todo -->

# Bilan
<!-- todo -->
## État final du projet
<!-- todo -->
## Possibilités d'améliorations
<!-- todo -->

# Conclusion
<!-- todo -->
Cela nous a également permis de découvrir  Android Studio

# Sources
<!-- todo -->

# Annexes
<!-- todo -->
