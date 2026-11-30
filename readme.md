# Présentation du projet UIN-Campus
UIN-Campus est une application développée en C++23 conçue pour la gestion académique : étudiants, unités
d’enseignement (UE) et notes. Le projet sert de socle pour appliquer les bonnes pratiques du développement
logiciel moderne, notamment avec CMake, Git et les outils d’analyse statique du code.
## Versions des outils
 g++ 15.2.0- clang++ 21.1.8- cmake 4.2.3- ninja 1.13.2- gdb 17.1- git 2.53.0

## Construction et compilation
La configuration et la compilation peuvent être effectuées avec le preset debug. Dans cette configuration, les
sanitizers ASan et UBSan sont activés pour aider à détecter certaines erreurs à l’exécution.
## Configuration et compilation
cmake --preset debug
cmake --build --preset debug
## Exécution de l’application
./build/debug/app/uin-campus
## Construire à nouveau depuis un répertoire de build propre
rm -rf build
cmake --preset debug
cmake --build --preset debug
./build/debug/app/uin-campus

## Résultat attendu

UIN-Campus 0.1.0 — Relevé d'un étudiant

#   remplissage de note
Matricule : INF2..  
Nom : Daouda Mahamadou
Prénom : Souleymane 
Nombre d'UE (1 à 30) : 2

UE 1
  Code : 3
  Intitulé : 2
  Crédits (1 à 30) : 1
  Coefficient (1 à 10) : 8
  Note : 19

UE 2
  Code : 3
  Intitulé : 2
  Crédits (1 à 30) : 1
  Coefficient (1 à 10) : 8
  Note : 19  
 # resultat de la fin 

========================================================================
Relevé de notes — Souleymane  Daouda Mahamadou (INF2..)
========================================================================
Code     Intitulé                        Coef  Crédits   Note Statut
------------------------------------------------------------------------
3        2                                  8        1  19.00 Validée
------------------------------------------------------------------------
Moyenne : 19.00   Crédits : 1 / 1   Mention : Tres bien



## Installation de la version Release :
    cmake --preset release
    cmake --build --preset release
    cmake --install build/release --prefix ~/.local
    ~/.local/bin/uin-campus --version 