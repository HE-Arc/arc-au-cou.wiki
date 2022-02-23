# Cahier des charges

## Introduction
Dans le cadre du cours de développement web, les étudiants doivent réaliser une application web sous forme de projet tout en utilisant le Framework Django. Le groupe a décidé de créer une application de résolution de Sudoku. Un Sudoku sera généré chaque jour et le temps de résolution de l'utilisateur lui indiquera un score.

## Description du projet
Le projet Arc au cou est une api avec une interface web qui permet à l'utilisateur de résoudre un sudoku. La particularité est que le sudoku est le même pour tous les utilisateurs et ne change que toutes les 24 heures. Le temps que les utilisateurs mettent pour résoudre le sudoku est sauvegardé pour créer un power ranking. Un utilisateur peut résoudre le sudoku sans compte mais ne sera dans ce cas là pas dans le ranking. En plus, une implémentation de groupe entre utilisateur est de mise pour pouvoir se comparer à ses amis et montrer qui a le plus gros cerveau.

## Objectifs

### Primaires
- Création de l'api
   - Générateur de sudoku
   - Vérification des sudokus
   - Gestion des points
- Classement des utilisateurs
- ORM Utilisateur et Groupe ainsi que le ranking
- Interface web via VueJS
- Séparation Front-end, Back-end et api

### Secondaires
- Défi entre joueurs
- Mise de points lors des défis
- Observer les défis et parier des points
- Compétition avec cashprize
- Développement d'une scène esport

## Technologies utilisées
- Django
- VueJS
- Confetti-js

## Références
https://github.com/Agezao/confetti-js

## Délais