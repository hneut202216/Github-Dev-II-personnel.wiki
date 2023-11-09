
# Cahier des charges pour le Système de Surveillance Centralisée des Sites Web

## 1. Introduction

Dans le cadre professionnelle une cliente a besoin d'un système de surveillance centralisée des sites web, comprenant un tableau de bord , un système de ligne de commande et des fonctionnalités de notification. Le système doit être conçu pour surveiller l'état, les performances et la disponibilité de plusieurs sites web distincts.

## 2. Objectifs 

L'objectif principal de ce projet est de permettre à l'utilisateur de surveiller en temps réel l'état de plusieurs sites web, de détecter les problèmes potentiels, de fournir des indicateurs de performance, et de réagir rapidement en cas de dysfonctionnement.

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