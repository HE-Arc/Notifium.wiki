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
L'application mobile a été développée au sein du cours d'applications Android. L'objectif de cette application est de gérer nos différentes alertes. Elles  peuvent s'activer en fonction de différents types de conditions (date, heure, géolocalisation, batterie, etc.). L'idée, à termes, est de regroupé tous les déclencheurs possibles pour un smartphone dans cette application, mais seulement quelques-uns sont implémentés dans cette application.

# Analyse de besoins
L'application devait comprendre au moins deux des quatre points suivants :

- Mesure de performance
- Persistance des données
- Gestion de l'utilisation d'un moyen de communication
- Utilisation d'au moins deux capteurs

La persistance des données et l'utilisation d'au moins deux capteurs (GPS, niveau de batterie) ont été sélectionnés.

## Exigences fonctionnelles
Le cœur de l'application étant les alertes, nous nous devons d'avoir une gestion simple pour pouvoir les maintenir.

Les alertes pourront se déclencher selon les critères suivant :
- Le temps (Heure/Date)
- Le niveau batterie
- La position GPS

Nous avons traités le critère du temps de différentes manières. Cela peut être un moment unique ou périodique. C'est-à-dire qu'il est possible de définir une alerte qui va se répéter selon les jours de la semaine, du mois, de l'année ou tout les N jours.

## Exigences non-fonctionnelles
### Codage
Nous avons choisi d'utiliser le design pattern singleton pour toutes nos classes gestionnaires
qui devaient être appelées depuis plusieurs endroits, ceci pour éviter de devoir les mettre comme
attributs dans toutes les autres classes.

### Maintenabilité
Grâce à une bonne modularisation des classes, la compréhension, la maintenance et l'amélioration du code de l'application est relativement aisée.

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

Initialement les alertes devaient se différencier par leur hashcode. Celui-ci est obtenu en combinant ceux des déclencheurs qui eux-mêmes génèrent le leur avec ceux des conditions. Cependant nous avons découvert que la fonction retournant cette fameuse valeur subit des débordements et provoque des OverFlowException. Ceci fausse donc la récupération et même l'insertion des alertes dans certains cas. Afin de contourner cela nous utilisons uniquement le nom des alertes.

### Service

Fabien s'est occupé de la partie arrière de l'application, le service tournant en arrière-plan veillant à évaluer de manière régulière les différentes alertes et de les déclencher si nécessaire.

Dans l'API 28, il y a deux approches pour obtenir un programme qui tourne en tâche de fond. Il est possible de créer une seconde application qui tourne en fond. Cela impliquerait de mettre en place une base de données aux quelles les deux applications auraient accès. Cette solution semblait un peu lourde. La seconde solution qui a été choisie était de créer un service, associé à un broadcast reciever. Le broadcast reciever est en charge de démarrer le service à chaque fois qu'Android ferme l'application ou que le téléphone redémarre.

Le service crée d'abord un channel de notification qui lui permettra d'envoyer des notifications et  crée un timer qui, à chaque seconde, recontrôle la liste des alertes. Si une alerte est évaluée à vrai, le service lance une notification dans le channel et démarre la sonnerie.

Un petit système a été mis en place pour éviter que l'alerte renvoie constamment une notification. La première fois que l'alerte est déclenchée, on l'ajoute à une liste. Comme ça, si on est toujours dans la zone géolocalisée ou à la même heure et même minute, lorsqu'on réévalue la condition on ne lance pas de notification si elle est toujours valide.

### Sauvegarde

Fabien s'est occupé de la sauvegarde des alertes et de la communication entre l'application et le service. Le choix s'est porté sur la lecture et écriture d'un fichier au format JSON.

Pour la sérialisation / désérialisation, le choix c'est porté sur la bibliothèque Gson. Cette bibliothèque n'est pas capable de sérialiser par elle même les types LocalTime et LocalDate. Comme la sauvegarde par d'une alerte, il a fallut changé le contexte de sérialisation depuis l'alerte et, par conséquent, créer nos propres classe pour sérialiser / désérialiser les alertes, les déclencheurs et les conditions.

Ainsi l'application va modifier le fichier JSON à chaque modification. Le service lui lit les données. Pour recharger les données après modification, il a été envisagé de binder le service dans le contexte de l'application au redémarrage de celle-ci et d'utiliser un broadcast reciever pour demander au service de recharger ses données. En effet, si on lance l'application, puis on redémarre le téléphone et rouvre l'application, le service existe déjà, mais n'est pas accessible dans le contexte. Il faudrait récupérer une référence du service dans l'application. Malheureusement dans l'état actuel des choses, cela fait planter le démarrage du service. Par manque de temps, il a été convenu d'abandonner cette solution et de simplement recharger la liste des alertes à chaque contrôle. Ainsi l'application et le service fonctionne indépendamment l'un de l'autre.

# Bilan
<!-- todo -->
## État final du projet
<!-- todo -->
## Possibilités d'améliorations

Bien que Notifium soit fonctionnel dans son état final, l'expérience utilisateur reste médiocre dans sa globalité car l'application manque de certaines fonctionnalités, celles-ci sont citées ci-dessous

##### Utilisation de google map
Pour l'instant l'application permet de sélectionner des coordonnées géographiques au travers de deux textbox, une pour la longitude, l'autre pour la latitude. L'amélioration consisterais à placer une carte utilisant l'api GoogleMap afin que l'utilisateur puisse choisir l'emplacement aisément. La mise en place d'une telle interface est un processus assez complexe pour donner à l'utilisateur également la possibilité de placer des marqueurs sur la carte.

##### Correction de la fonction de hashage
Dans la version actuelle de l'application la fonction de hashage génère des OverFlowException. Il faudrait alors réimplémenter cette fonction correctement en veillant à ne pas déborder.

##### Edition d'une alerte

##### IFTTT

##### Synchroniser avec un compte Google

##### Recharger uniquement les données nécessaire dans le service (à préciser <--)

# Conclusion
<!-- todo -->
Cela nous a également permis de découvrir Android Studio

## Fabien

Travailler sur le service, la sauvegarde et la communication avec l'application m'a énormément appris sur le contexte et le fonctionnement interne d'Android. Je déplore le manque de constance sur la méthodologie appliquée entre les différentes API. Par ailleurs les procédés à mettre en place me semblent bancals.

# Sources
<!-- todo -->

## Fabien

- 20.10.2018 : https://fabcirablog.weebly.com/blog/creating-a-never-ending-background-service-in-android
  C'est un exemple de service qui tourne constamment, donc qu'il redémarre dès qu'il s'arrête, et qui lance périodiquement du code
- 10.11.2018 : https://developer.android.com/training/notify-user/build-notification#java
  C'est de la documentation pour envoyer des notifications.
- 16.11.2018 :  http://dostmuhammad.com/blog/how-to-play-ringtonealarmnotification-sound-in-android/
  C'est de la documentation pour lancer des sonneries.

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
