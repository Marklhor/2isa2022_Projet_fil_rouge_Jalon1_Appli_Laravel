# Gestion des incidents informatiques avec Laravel

**Projet fil rouge 2ISA · Jalon 1 sur 2 · Juin 2023**

Formation Concepteur développeur d’applications · RNCP 31678 · Niveau 6 · Millau

[**Consulter le rapport final du jalon 1 (PDF, 39 pages)**](./PATRICK_NARDI_Projet_fil_rouge_Jalon1_DossierProjet_4GitHub.pdf)

Comment permettre à un utilisateur de signaler une panne et de suivre sa résolution sans perdre le fil des échanges avec le service informatique ? Pour ce premier jalon, j’ai développé une application web qui regroupe le signalement, les messages et la clôture dans un même ticket.

## Du signalement à la clôture

1. L’utilisateur s’authentifie, ouvre un ticket et décrit l’incident.
2. Le service informatique consulte le ticket et demande, si nécessaire, des précisions. Les messages restent associés à l’incident.
3. Les participants retrouvent l’historique dans le détail du ticket jusqu’à sa clôture.

![Liste des incidents](./Img4ReadeMe/TousLesIncidents.jpg)

## Ma démarche

J’ai utilisé le QQOQCP pour préciser le besoin, puis j’ai rédigé les récits utilisateurs. En parallèle des maquettes Figma, j’ai préparé le schéma de données et un jeu d’essai sous MariaDB. Une fois les écrans validés, j’ai développé les parcours en PHP avec Laravel et Fortify.

Pour chaque parcours, j’ai appliqué le cycle PDCA. Je définissais d’abord le résultat attendu, puis je réalisais la fonctionnalité. Je comparais le comportement de l’application au plan de validation avant de corriger les écarts et de rejouer le scénario. Le rapport détaille ces contrôles fonctionnels, de robustesse et de sécurité.

## Repères dans le code

| Point d’entrée | Ce qu’on peut y suivre |
| --- | --- |
| [Routes web](./fil-rouge/routes/web.php) | Passage d’une requête HTTP à l’action du contrôleur |
| [TicketController](./fil-rouge/app/Http/Controllers/TicketController.php) | Traitement des demandes liées aux incidents |
| [MessageController](./fil-rouge/app/Http/Controllers/MessageController.php) | Gestion des échanges autour d’un ticket |
| [Vues Blade](./fil-rouge/resources/views) | Présentation des formulaires et des données |
| [Dépendances PHP](./fil-rouge/composer.json) | PHP 8.1 minimum, Laravel 10 et Fortify |

<details>
<summary>Voir les autres écrans</summary>

![Connexion](./Img4ReadeMe/login.jpg)
![Menu de navigation](./Img4ReadeMe/menu.jpg)
![Création d’un ticket](./Img4ReadeMe/nouvelIncident.jpg)
![Détail d’un incident](./Img4ReadeMe/detailIncident.jpg)
![Premier échange sur un ticket](./Img4ReadeMe/message01.jpg)
![Suite de la conversation](./Img4ReadeMe/message02.jpg)
![Clôture du ticket](./Img4ReadeMe/cloturerIncident.jpg)

</details>

Le [jalon 2](https://github.com/Marklhor/2isa2022_Projet_fil_rouge_Jalon2_WinForms_APIREST) aborde le même parc informatique du point de vue du service qui gère les équipements.
