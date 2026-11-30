# learnExport

**learnExport** est un module PowerShell permettant d'exporter des cursus Microsoft Learn au format Markdown et HTML pour une consultation hors ligne.

L'objectif principal du projet est de faciliter la consultation hors ligne des contenus Learn et de fournir aux formateurs un support de lecture consolidé à partir d'un cursus Microsoft Learn.

## Fonctionnalités

- Export d'un cursus Microsoft Learn complet
- Génération d'un document Markdown consolidé
- Téléchargement automatique des illustrations publiques
- Enrichissement des Knowledge Checks lorsque les sources sont accessibles
- Installation automatique des dépendances nécessaires

## Prérequis

Aucun prérequis particulier.

Lors de la première exécution, le module vérifie la présence de Pandoc et l'installe automatiquement si nécessaire.

## Installation

Depuis la PowerShell Gallery :

```powershell
Install-Module learnExport -Scope CurrentUser
```