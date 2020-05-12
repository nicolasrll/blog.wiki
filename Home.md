# Sommaire 
* [1. Installation](https://github.com/nicolasrll/blog/wiki#installation)
* [2. Composer](https://github.com/nicolasrll/blog/wiki#composer)
* [3. Twig](https://github.com/nicolasrll/blog/wiki#twig)
* [4. Bootstrap](https://github.com/nicolasrll/blog/wiki#bootstrap)
* [5. Sécurité](https://github.com/nicolasrll/blog/wiki#s%C3%A9curit%C3%A9)

# Installation

# Composer
Pour installer Composer, se référencer à la documentation officielle:
* [Linux, Unix, MacOS](https://getcomposer.org/doc/00-intro.md#installation-linux-unix-macos)
* [Windows](https://getcomposer.org/doc/00-intro.md#installation-windows)

# Twig
Une [installation simple](https://twig.symfony.com/doc/3.x/installation.html) a été réalisé à l'intérieur du dossier du projet
Résultat obtenu dans composer.json:

    {
        "require": {
            "twig/twig": "^3.0"
        }
    }

# Bootstrap
Bootstrap a été installé avec Composer pour apporter une meilleure gestion des dépendances.
Se référencer [ici](https://getbootstrap.com/docs/3.4/getting-started/#download-composer) pour l'installation

# Sécurité
Liste des failles couvertes pour ce projet et mécanismes mis en place:
Nom de la faille | Mécanisme(s) appliqué(s)
-----------------|--------------------------
SQL Injection | requêtes préparés
XSS | échappement intégré à Twig avec le filtre raw 
CSRF | jeton CSRF dans le formulaire
Session hijacking | utilisation de HTTPS systématiquement (à confirmer lors de l'hébergement!), vérifier que session_use_only_cookie vaut 1, paramétrer session.cookie_httponly à 1

[session.cookie_httponly](https://www.php.net/manual/fr/session.configuration.php#ini.session.cookie-httponly): permet de rendre le cookie accessible uniquement via HTTP. Ce qui rend le cookie inacessible par des langages de script tel que JS. Permet également de limiter en partie les attaques XSS (selon les navigateurs)
[session.use_only_cookies](https://www.php.net/manual/fr/session.configuration.php#ini.session.use-only-cookies): permet d'utiliser uniquement les cookies pour stocker les identifiants de sessions. Son activation permet d'éviter les attaques qui utilisent des identifiants de session dans les URL

