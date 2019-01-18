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
toc: toc
header-includes: |
    \usepackage{lscape}
---

# Introduction
Le but ce projet à tout d'abord été d'améliorer nos connaissances en développement d'applications Android.

# Analyse de besoins
Le but principal que nous nous sommes posé était de pouvoir avoir une gestion d'alerte sur mobile. En utilisant les notifications (d'où le nom du projet), proposées par Android.

## Exigences fonctionnelles
Le cœur de l'application étant les alertes, nous nous devons d'avoir une gestion simple pour pouvoir les maintenir.

Les alertes pourront se déclencher selon les critères suivant :
- Le temps (Heure/Date)
- Le niveau batterie
- La position GPS

Pour le temps nous nous sommes également fixé de pouvoir utiliser avoir des alertes périodiques. C'est-à-dire avoir la possibilité d'avoir une alerte qui va se répéter selon le jour de la semaine, du mois, de l'année ou tout les N jours.

## Exigences non-fonctionnelles
### Codage
Nous avons choisi d'utiliser le design pattern singleton pour toutes nos classes gestionnaires
qui devaient être appelées depuis plusieurs endroits, ceci pour éviter de devoir les mettre comme
attributs dans toutes les autres classes.

### Maintenabilité
Grâce à une bonne modularisation des classes, la compréhension, la maintenance et l'amélioration
du code de l'application est relativement aisée.

### Ergonomie
Les interactions sont intuitives, nous utilisons des parties du Material Design de Google avec AppTheme de l'API 28, ce qui rend l'interface assez conventionnelle.

# Conception

## Architecture logiciel

La partie logique des alertes étant assez complexe, nous l'avons pré-designé dans un UML.

## Maquettes
Afin d'avoir tous une même idée général de l'aspect visuel du projet nous avons créé quelques maquettes.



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

Bien que Notifium soit fonctionnel dans son état final, l'expérience utilisateur reste médiocre dans sa globalité car l'application manque de certaines fonctionnalités, celles-ci sont citées ci-dessous

##### Utilisation de google map
Pour l'instant l'application permet de sélectionner des coordonnées géographiques au travers de deux textbox, une pour la longitude, l'autre pour la latitude. L'amélioration consisterais à placer une carte utilisant l'api GoogleMap afin que l'utilisateur puisse choisir l'emplacement aisément. La mise en place d'une telle interface est un processus assez complexe pour donner à l'utilisateur également la possibilité de placer des marqueurs sur la carte.

##### Edition d'une alerte

##### IFTTT

##### Synchroniser avec un compte Google

##### Recharger uniquement les données nécessaire dans le service (à préciser <--)

# Conclusion
<!-- todo -->
Cela nous a également permis de découvrir Android Studio

# Sources
<!-- todo -->

# Annexes

## Maquettes

\begin{figure}[!htb]
   \begin{minipage}{0.49\textwidth}
     \centering
     \includegraphics{../maquettes/images/listalertes.png}
     \caption{Menu principal}
   \end{minipage}
   \hfill
   \begin{minipage}{0.49\textwidth}
     \centering
     \includegraphics{../maquettes/images/configalertemain.png}
     \caption{Menu de configuration d'alerte}
   \end{minipage}
\end{figure}

\begin{figure}[!htb]
   \begin{minipage}{0.49\textwidth}
     \centering
     \includegraphics{../maquettes/images/configalertetempsunique.png}
     \caption{Configuration alerte en temps unique}
   \end{minipage}
   \hfill
   \begin{minipage}{0.49\textwidth}
     \centering
     \includegraphics{../maquettes/images/configalertetempsrepetition.png}
     \caption{Configuration alerte en temps avec répétion}
   \end{minipage}
\end{figure}

\begin{figure}[!htb]
   \begin{minipage}{0.1\textwidth}
     \centering
     \includegraphics{../maquettes/images/configalertebatterie.png}
     \caption{Configuration alerte batterie}
   \end{minipage}\hfill
   \begin{minipage}{0.1\textwidth}
     \centering
     \includegraphics{../maquettes/images/configalertelocation.png}
     \caption{Configuration alerte location}
   \end{minipage}
\end{figure}

\newpage

\begin{landscape}
    \section{Planification}
    \begin{figure}[!htb]
       \begin{minipage}{0.2\textwidth}
         \centering
         \includegraphics{../Planification/Planification.jpg}
         \caption{Planification}
       \end{minipage}
    \end{figure}
\end{landscape}


\newpage

\begin{landscape}
    \section{UML}
    \begin{figure}[!htb]
       \begin{minipage}{1.30\textwidth}
         \centering
         \includegraphics{../UML/Class_diagram.png}
         \caption{Diagramme de classe UML}
       \end{minipage}
    \end{figure}
\end{landscape}