# Sommaire 
* [1. Installation](https://github.com/nicolasrll/blog/wiki#installation)
* [2. Composer](https://github.com/nicolasrll/blog/wiki#composer)
* [3. Twig](https://github.com/nicolasrll/blog/wiki#twig)
* [4. Bootstrap](https://github.com/nicolasrll/blog/wiki#bootstrap)
* [5. Sécurité](https://github.com/nicolasrll/blog/wiki#s%C3%A9curit%C3%A9)
* [6. Qualité](https://github.com/nicolasrll/blog/wiki/Home/_edit#6-qualit%C3%A9)
   * [6.1 PHPStan](https://github.com/nicolasrll/blog/wiki/Home/_edit#61-php-stan)
   * [6.2 Code Climate](https://github.com/nicolasrll/blog/wiki/Home/_edit#6-qualit%C3%A9)
   * [6.3 WIP](https://github.com/nicolasrll/blog/wiki/Home/_edit#wip)


# 1. Installation

# 2. Composer
Pour installer Composer, se référencer à la documentation officielle:
* [Linux, Unix, MacOS](https://getcomposer.org/doc/00-intro.md#installation-linux-unix-macos)
* [Windows](https://getcomposer.org/doc/00-intro.md#installation-windows)

# 3. Twig
Une [installation simple](https://twig.symfony.com/doc/3.x/installation.html) a été réalisé à l'intérieur du dossier du projet
Résultat obtenu dans composer.json:

    {
        "require": {
            "twig/twig": "^3.0"
        }
    }

# 4. Bootstrap
Bootstrap a été installé avec Composer pour apporter une meilleure gestion des dépendances.
Se référer [ici](https://getbootstrap.com/docs/3.4/getting-started/#download-composer) pour l'installation.
Pour utiliser Bootstrap avec Composer, j'ai suivi ce [post](https://stackoverflow.com/questions/38202654/use-bootstrap-with-composer) (cf la réponse de Rahul Shinde) sur le forum pour déplacer mon Bootstrap dans mon dossier public.

    "scripts": {
        "post-update-cmd": [
            "rm -rf public/bootstrap",
            "cp -R vendor/twbs/bootstrap/dist public/bootstrap"
        ]
    }

# 5. Sécurité
Liste des failles couvertes pour ce projet et mécanismes mis en place:
Nom de la faille | Quoi | Mécanisme(s) appliqué(s)
-----------------|------|--------------------------
SQL Injection | Consiste à placer des requête malveillante dans les instructions SQL dans le but de s'attaquer aux données (récupération, altération, destruction) | requêtes préparés
XSS | Passer du code via un langage de script dans des balise input pour compromettre et exploiter le système | échappement intégré à Twig avec le filtre raw 
CSRF | Force un utilisateur final à exécuter des actions indésirables sur une application Web dans laquelle il est actuellement authentifié. Les attaques CSRF ciblent spécifiquement les demandes de changement d'état, pas le vol de données, car l'attaquant n'a aucun moyen de voir la réponse à la demande falsifiée. | jeton CSRF dans le formulaire
Session hijacking | Il s'agit d'exploiter une sesssion existante pour accéder à des informations ou des services sur un systèmet | utilisation de HTTPS systématiquement (à confirmer lors de l'hébergement!), vérifier que session_use_only_cookie vaut 1, paramétrer session.cookie_httponly à 1

[session.cookie_httponly](https://www.php.net/manual/fr/session.configuration.php#ini.session.cookie-httponly): permet de rendre le cookie accessible uniquement via HTTP. Ce qui rend le cookie inacessible par des langages de script tel que JS. Permet également de limiter en partie les attaques XSS (selon les navigateurs)
[session.use_only_cookies](https://www.php.net/manual/fr/session.configuration.php#ini.session.use-only-cookies): permet d'utiliser uniquement les cookies pour stocker les identifiants de sessions. Son activation permet d'éviter les attaques qui utilisent des identifiants de session dans les URL

# 6. Qualité
   ## 6.1 PHP Stan
Sert à trouvé des bugs et des erreurs dans le code sans exécuter de test. 
[Documentation officielle](https://phpstan.org/)
[Repo Github](https://github.com/phpstan/phpstan)

   ## 6.2 Code Climate
Intégrer au workflow Github, Code Climate analyse le code avec des analyses statiques et configurables. Améliorer la qualité du code en remontant les choses à améliorer et va jusqu'à bloquer la validation des pull request

 ## 6.3 WIP
WIP apporte à l'auteur d'une pull request la possibilité de la mettre en attente en ajoutant "WIP" dans le titre de la PR et ainsi permettre de continuer à travailler sur le code à livrer pour la PR.
[Github](https://github.com/apps/wip)