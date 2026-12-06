# Lab4-Devops

## Présentation
Ce projet consiste à mettre en place un pipeline d'intégration continue (CI) pour une application Node.js simple en utilisant GitHub Actions.

L'objectif est d'automatiser l'exécution des tests à chaque modification du code.

## Technologies utilisées
- Node.js
- npm
- Git et GitHub
- GitHub Actions
- YAML

## Structure du projet

```text
Lab4-Devops/
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── index.js
├── index.test.js
├── package.json
└── README.md
```

## Application

L'application contient deux fonctions :
- `add(a, b)` : additionne deux nombres.
- `multiply(a, b)` : multiplie deux nombres.

## Installation et exécution

1. Cloner le dépôt :

```bash
git clone https://github.com/VOTRE-USERNAME/Lab4-Devops.git
```

2. Accéder au projet :

```bash
cd Lab4-Devops
```

3. Exécuter les tests :

```bash
npm test
```

## GitHub Actions

Le pipeline CI sera configuré dans `.github/workflows/`.

Il permettra de :
- Déclencher automatiquement le workflow lors d'un `push` ou d'un `pull_request`.
- Récupérer le code source.
- Installer Node.js.
- Installer les dépendances.
- Exécuter automatiquement les tests.

## Auteur

Projet réalisé dans le cadre du TP DevOps - MLIAEdu.