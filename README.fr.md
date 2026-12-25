# 📋✅Task Manager (Excel)

[ 🇬🇧 English](README.md) | ** 🇫🇷 Français**


Classeur Excel interactif pour structurer le travail au quotidien : un registre de tâches unique, détection automatique des thèmes et des domaines, suivi des retards et des échéances, et un dashboard qui montre en un coup d'œil ce qui est fait et ce qui reste à faire. Construit uniquement avec des formules, sans macro.

> Toutes les données du classeur sont **fictives** (une charge de travail générique en cybersécurité et conformité) et servent uniquement à illustrer la structure.

![Tableau de bord](screenshots/dashboard.png)
![Liste des tâches](screenshots/task-list.png)

## 🎯 Fonctionnalités clés

- **Registre unique** (`LIST TASKS`) : une ligne par tâche, avec statut, priorité, dates d'attribution, de réalisation et d'échéance, demandeur, évolution et notes. Capacité : environ 1 300 tâches.
- **Thèmes automatiques** : le thème est lu dans le texte avant les deux-points du nom de la tâche (`INTERNAL AUDIT: Review controls`). Les tâches sans deux-points sont classées dans `OTHERS`.
- **Domaines automatiques** : chaque thème est rattaché à un domaine (GovSec, SOC, Awareness, etc.) grâce à une table de correspondance dans `OPTIONS`.
- **Suivi des retards et des périodes** : chaque tâche ouverte est classée en Overdue, This week, Next week, This month, Later, Recurring ou No date, à partir de `TODAY()`.
- **Tâches récurrentes** : saisir un texte comme `EVERYDAY` ou `EVERY WEEK` dans les colonnes de dates suffit pour que la tâche soit suivie comme récurrente.
- **Statuts en couleur** : To do, In progress, On hold, Done, Cancelled / obsolete et Delegated, avec une mise en évidence dédiée pour les retards.
- **Dashboard** : 10 indicateurs clés et 4 graphiques (statuts, tâches par période, top 5 des thèmes, tâches par domaine).
- **Matrice de synthèse** : tâches par domaine et par priorité, avec taux d'avancement.

## 🏗️Structure du classeur

| Feuille | Rôle |
|---|---|
| `SUMMARY` | Matrice des tâches par domaine et priorité (HIGH / MEDIUM / LOW), totaux et % réalisé |
| `DASHBOARD` | Indicateurs clés et graphiques |
| `LIST TASKS` | Le registre : seul endroit où l'on saisit les tâches |
| `DATA` | Feuille de calcul alimentant les graphiques du dashboard (ne pas modifier) |
| `RESOURCES` | Table de référence des outils et sites utiles (valeurs fictives dans cette version) |
| `DOMAIN OWNERS` | Responsable, suppléant et observateur par domaine (valeurs fictives dans cette version) |
| `OPTIONS` | Listes de statuts, priorités et domaines, et correspondance thème → domaine |
| `Description` | Présentation intégrée au classeur |

## ▶️ Démarrage rapide

1. Ouvrir `Task_Manager_Template.xlsx` dans Excel 365 ou Excel 2021.
2. Dans `LIST TASKS`, remplacer les lignes d'exemple par vos propres tâches. Commencer chaque nom de tâche par `THEME:` pour obtenir le regroupement automatique.
3. Choisir un statut et une priorité, puis renseigner les dates (`ATTRIBUTION DATE`, `DUE DATE`, `DATE DONE`).
4. Ne pas saisir dans les colonnes calculées `TOPICS`, `Domain`, `OVERDUE` et `PERIOD`.
5. Quand un nouveau thème apparaît, ouvrir `OPTIONS` et vérifier que la colonne `K` lui attribue le bon domaine (voir la note ci-dessous).
6. Ouvrir `DASHBOARD` et `SUMMARY` : tout se met à jour automatiquement.

## ⚠️ Bon à savoir

- **Correspondance thème → domaine** : la colonne `J` de `OPTIONS` liste les thèmes dans l'ordre de première apparition et la colonne `K` contient le domaine de chacun. Si vous insérez une tâche avec un thème nouveau au-dessus de lignes existantes, l'ordre de `J` peut changer : vérifiez alors que `K` reste bien alignée.
- **Dates** : les dates d'exemple sont fixes, alors que les indicateurs de retard et de période dépendent de la date du jour. Les chiffres des captures sont ceux du 24 décembre 2026 et évolueront avec le temps.

## 🛠️ Stack technique

![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=flat&logo=microsoft-excel&logoColor=white)

## ⚙️ Compatibilité

Nécessite **Excel 365 ou Excel 2021** (tableaux dynamiques et fonctions comme `XLOOKUP`, `UNIQUE`, `FILTER`, `SORT`, `LET`). Les versions plus anciennes d'Excel et LibreOffice avant 24.8 ne prennent pas en charge ces fonctions.

## 👤 Auteur

Nimrod Ndoudi, cybersécurité et audit IT / GRC. Portfolio : https://ndoudinimrod.github.io

## Licence

Ajouter la licence de votre choix (par exemple MIT) avant publication.
