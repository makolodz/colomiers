# US Colomiers Football : refonte du site

Refonte du site du club de football de Colomiers, réalisée en une semaine et en équipe de cinq : site public, back-office pour gérer les contenus, et données externes (classement, météo).

> **Étape du parcours :** BUT MMI, 2e année (semestre 3, janvier 2026). Webweek, la SAÉ 301 « Concevoir et développer », dernière grosse mise en situation de développement web avant le choix des parcours. Consigne : tout coder sans framework.

## L'équipe

- [@makolodz](https://github.com/makolodz) : constitution de l'équipe, dépôt principal, intégration des contributions et back-office
- [@Louismwebg](https://github.com/Louismwebg)
- [@LucasMunoz105](https://github.com/LucasMunoz105)
- [@KylianBidault](https://github.com/KylianBidault)
- [@Fanny801-dj](https://github.com/Fanny801-dj)

C'était notre premier projet versionné à plusieurs : chacun travaillait sur son fork, et les contributions rejoignaient le dépôt principal par pull request (44 au total).

## Le site

- **Pages publiques** : accueil, actualités et page de chaque article, le club et son histoire, l'équipe de National 3, les autres équipes, les partenaires.
- **Classement de National 3** mis à jour depuis l'API API-Football, avec un cache local pour limiter les appels.
- **Prévisions météo** depuis l'API OpenWeatherMap.
- **Back-office** réservé aux administrateurs : publier les articles, gérer les équipes, le staff, les joueurs et les sponsors (avec leurs images). Les formulaires passent par des appels AJAX, sans rechargement de page.

## Stack

PHP sans framework (une classe par table de la base), MySQL via PDO et requêtes préparées, JavaScript natif et Mustache pour les gabarits côté client, CSS écrit à la main.

## Lancer en local

1. Importer `colomiersfootball.sql` dans MySQL (par exemple avec XAMPP et phpMyAdmin).
2. Régler la connexion à la base dans `configuration/config.php`.
3. Créer `configuration/apikeys.php`, ignoré par git, avec les clés des API :

   ```php
   <?php
   $apikey = 'clé OpenWeatherMap';
   // + la clé API-Football utilisée par php/api/classement.php
   ```

4. Servir le dossier avec PHP, puis se connecter au back-office via `login.php` avec un compte de démonstration (`admin1@example.test`, mot de passe `changez-moi`).

## Limites connues

Projet étudiant livré en une semaine. Les mots de passe des administrateurs sont stockés et comparés en clair : il faudrait passer à `password_hash()` et `password_verify()` avant toute mise en production.
