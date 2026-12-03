# Lecteur de catalogue - Bibliothèque ISTILE

## Objectif

Lire le fichier catalogue.json, afficher une fiche par livre et
calculer des statistiques. Projet de la Leçon 1 (React JS, ISTILE).

## Prérequis - Node.js (version LTS) - vérifier avec : node -v

## Lancement

    cd mini1-catalogue
    node lire-catalogue.js

## Structure - catalogue.json : données (id, titre, auteur, annee, categorie,

                       prix, disponible) - lire-catalogue.js  : chargement, affichage, statistiques

## Choix techniques - Module fs de Node.js pour lire le fichier ; JSON.parse pour l'analyse. - Erreurs gérées par try/catch et renvoyées sous forme d'objet. - Prix absent (null) : affiché "Prix non communiqué", ignoré

dans la moyenne.

## Limites connues - Pas d'interface graphique (console uniquement). - Aucune modification du catalogue (lecture seule). - Les données sont fictives pour les prix.

## Source des données

Catalogue d'oeuvres littéraires africaines ; prix et statuts simulés.
