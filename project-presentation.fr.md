# Task Manager

**Excel · Piloté par formules · Sans macro · Productivité personnelle**

## Le problème

Au démarrage d'un nouveau poste, les tâches arrivent de nombreuses personnes et sous de multiples formes : e-mails, réunions, audits, tâches récurrentes. Une simple to-do list ne montre ni ce qui est en retard, ni qui a demandé quoi, ni comment la charge se répartit entre les sujets.

## La solution

Un registre Excel unique où chaque tâche n'est saisie qu'une fois. Le classeur détecte le thème à partir du nom de la tâche, lui attribue un domaine, signale les retards et les échéances à venir, et alimente un dashboard qui rend la charge de travail visible d'un coup d'œil.

## Fonctionnement

- **Un seul registre** : statut, priorité, dates d'attribution, d'échéance et de réalisation, demandeur, évolution et notes pour chaque tâche.
- **Classement automatique** : le texte avant les deux-points du nom de la tâche devient le thème, et une table de correspondance transforme chaque thème en domaine.
- **Suivi du temps** : chaque tâche ouverte est placée dans une période (en retard, cette semaine, la semaine prochaine, ce mois-ci, plus tard, récurrente ou sans date) à partir de la date du jour.
- **Dashboard** : 10 indicateurs clés et 4 graphiques (statuts, périodes, top des thèmes, domaines), plus une matrice de synthèse par domaine et priorité.
- **Tâches récurrentes** : saisir `EVERYDAY` ou `EVERY WEEK` dans une colonne de date suffit pour suivre une tâche de routine.

## Choix de conception

- Formules uniquement : le fichier reste portable, auditable et sûr à ouvrir en environnement d'entreprise.
- Un vocabulaire contrôlé (6 statuts, 3 priorités, 14 domaines) garde les données propres et les graphiques fiables.
- Des fonctions de tableaux dynamiques (`XLOOKUP`, `UNIQUE`, `FILTER`, `SORT`, `LET`) remplacent les listes manuelles : ajouter une tâche n'oblige jamais à toucher au dashboard.

## Résultat

Un outil de productivité personnel réutilisable, livré avec une charge de travail fictive en cybersécurité et conformité de 45 tâches pour illustrer la structure.

## Compétences mobilisées

Modélisation Excel avancée, tableaux dynamiques, conception de dashboard, gestion de la charge et des priorités, documentation.

**Liens** : dépôt GitHub (à ajouter) · Télécharger le modèle · [Portfolio](https://ndoudinimrod.github.io)

*Toutes les données présentées sont fictives.*
