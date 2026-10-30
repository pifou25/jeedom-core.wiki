# Branching Model:

Liste des branches et leur contenu
* master = upstream/master
* develop = upstream/develop + workflow pour l'intégration
* integration = upstream/develop + différentes MR
* feat/namespace = gestionnaire de namespace + autoinclude
* feat/ErrorHandler = un gestionnaire d'erreur personnalisé
* feat/swagger-ui = swagger-ui accessible en local dans /doc
* fix/docker_build: init.sh et Dockerfile améliorations sur le build
* phpdoc = workflow pour générer la doc php dans Github Pages (génère la branche gh-pages)
* feat/ArrayAccess = objet ArrayAccess remplace un tableau global de config

* feat/dockerfile_copy_develop = MR [#3274 sur jeedom/core](https://github.com/jeedom/core/pull/3274)
* feat/git_repo2 **DRAFT**: utilisation de gitlab ou repo autre que github
* feat/restore_on_start **DRAFT**: automatic restore si un backup existe dans /backup

## PHP unit & stan
* feat/run_phpunit = run phpunit from /vendor dans le workflow existant docker-test.yml
* feat/integrated_phpunit = workflow phpunit.yml (php-actions/phpunit@v4) + plusieurs class test php
* feat/JsonRPC = tests PHPUnit concernant l'API JsonRPC (pas de nouveau workflow)
* feat/phpstan: ajoute un workflow phpstan.yaml - PHP Static Analysis (run phpstan from /vendor)
* feat/phpstan_baseline: dépendance phpstan dans Composer et test d'intégration de la baseline
