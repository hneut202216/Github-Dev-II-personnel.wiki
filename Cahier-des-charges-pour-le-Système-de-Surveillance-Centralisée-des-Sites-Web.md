
# Cahier des charges pour le Système de Surveillance Centralisée des Sites Web

## 1. Introduction

Madame Géraldine Durant qui est développeuse web full stack et exerce en freelance depuis plus de 10 ans.
Elle développe sur demande dans diverses technologies. Elle propose également la mise en production sur différents types d'hébergement et assure la maintenance lorsque le client le demande cependant ca lui prend  beaucoup trop de temps et n'a donc plus la possibilité d'accueillir de nouveau client. 

C'est donc pour cela qu'elle souhaite un programme qui vise a être un système de surveillance centralisée des sites web, comprenant un tableau de bord , un système de ligne de commande et des fonctionnalités de notification. Le système doit être conçu pour surveiller l'état, les performances et la disponibilité de plusieurs sites web distincts. De projet est de permet à l'utilisateur de surveiller en temps réel l'état de plusieurs sites web, de détecter les problèmes potentiels, de fournir des indicateurs de performance, et de réagir rapidement en cas de dysfonctionnement.

## 2. Objectifs 

Développer un outils permettant a Madame Géraldine Durant de faire des maintenance plus rapidement et gagner du temps pour pouvoir accueillir d'autre client pour son entreprise.  

## 3. Utilisateur

Le site sera utilisé par Geraldine Durant ,la cliente , qui est une développeuse sur demande depuis dix ans . Elle a beaucoup de compétence en Informatique.

## 4. Spécifications fonctionnelles

### 4.1. Dashbord 

Le site doit inclure un tableau de bord affichant les informations suivantes pour chaque site surveillé :
- L'indicateur de l'état actuel (joignable, en fonctionnement ou en panne).
- Indicateurs de performance tels que les délais, temps de chargement de la page, etc.
- Indicateurs de la nature du problème (erreurs HTTP, problèmes de serveur, connectivité IP).

### 4.2. Surveillance des sites web 

Le système doit permettre de configurer des tests personnalisés pour chaque site web, y compris des scénarios de test spécifiques. Les types de tests à appliquer varieront en fonction des sites, et ils devront être configurables par l'utilisateur. Les données collectées lors de ces tests doivent être stockées pour une analyse ultérieure.

### 4.3. Notifications 

Le système doit être capable de générer des notifications en temps réel pour informer l'utilisateur en cas de dysfonctionnement d'un site web. Les notifications doivent être adaptées aux heures de travail et doivent également être envoyées en dehors des heures de bureau et les week-ends.

### 4.4 Interface en ligne de commande 

En plus du tableau de bord, le système doit offrir une interface en ligne de commande pour permettre à l'utilisateur de vérifier l'état d'un site web en utilisant des commandes spécifiques (par exemple, pour obtenir les ports ouverts ou les temps de chargement de la page).

## 5. Contrainte 

Le système doit être développé en Python pour faciliter la maintenance et les modifications ultérieures, étant donné que Python est l'outil principal du client.

## 6. Hébergement et Maintenance 

La maintenance n'est pas nécessaire car la cliente le fera elle même.

## 7 Gestion de projet

### 7.1 Modèle de développement

Ce projet sera mené avec une approche selon la méthode agile. Chaque semaine une réunion sera prévue pour que le client et moi-même puisse discuter de l'avancement du projet.

### 7.2 MVP

La première Itération de cette outils sera composé d'un interface en ligne de commande permettant d'avoir des détails sur les fonctionnement des différents sites. La deuxième partie de cette outils sera une interface graphique qui représentera un dashboard qui affichera si le site est apte a fonctionner sans problème.

### 7.3 Plan du projet 

La durer total du projet sera de 8 semaine ce qui veut dire que le programme sera clôturé en décembre.

Les 8 semaine seront divisés en 3 partie:
- Étape 1: Analyse et conception du projet selon la demande se la client Madame Durant (3 semaine).
- Étape 2: développement approfondit du projet (3 semaine).
- Étape 3: Teste finaux pour un déploiement de l'outils (2 semaine). 


