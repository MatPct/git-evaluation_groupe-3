# Git Evaluation - Projet Minitrice

## Table des matières

- [Description](#description)
- [Installation](#installation)
- [Exécution](#exécution)
  - [Mode interactif](#mode-interactif)
  - [Avec echo](#avec-echo)
  - [Avec cat](#avec-cat)
  - [Avec generator](#avec-generator)

## Description

Ce projet implémente une calculatrice simple en ligne de commande capable de réaliser les 4 opérations arithmétiques élémentaires (+, -, *, /) entre deux nombres positifs.

Le projet contient deux programmes :
- **minitrice** : la calculatrice
- **generator** : un générateur d'expressions aléatoires

## Installation

### Prérequis

- Python 3.6 ou supérieur

### Vérification de l'installation Python

```bash
python3 --version
```

Si Python n'est pas installé, suivez les instructions sur [python.org](https://www.python.org/downloads/).

### Rendre les scripts exécutables

```bash
chmod +x minitrice
chmod +x generator
```

## Exécution

### Mode interactif

Lancement du programme en mode interactif :

```bash
$ ./minitrice
> 3+9
12
> 5*7
35
> 10/2
5
> ^D
Fin des calculs
$ echo $?
0
```

**Note :** Appuyez sur `Ctrl+D` pour quitter le programme.

### Avec echo

Utilisation avec une seule expression :

```bash
$ echo "3+12" | ./minitrice
15
$ echo $?
0
```

### Avec cat

Utilisation avec un fichier contenant plusieurs expressions :

```bash
$ cat test/good-expression.txt | ./minitrice
4
11
35
-4
12
90
4.0
8.0
10
4
$ echo $?
0
```

### Avec generator

Utilisation combinée du générateur et de la calculatrice :

```bash
$ ./generator 5
234+567
89-45
123*4
1000/25
567+890

$ ./generator 5 | ./minitrice
801
44
492
40
1457
```

### Gestion des erreurs

#### Erreur de syntaxe

```bash
$ echo "3+*12" | ./minitrice
Erreur de syntaxe pour le calcul: "3+*12"
$ echo $?
1
```

#### Division par zéro

```bash
$ echo "3/0" | ./minitrice
Division par zéro
$ echo $?
1
```