# Branching Model:

Liste des branches et leur contenu
* master = upstream/master
* develop = upstream/develop + workflow pour la branche intégration
* integration = upstream/develop + différentes MR rebase + merge dans cet ordre:
1. feat/namespace = gestionnaire de namespace + autoinclude
1. feat/ErrorHandler = un gestionnaire d'erreur personnalisé
1. feat/swagger-ui = swagger-ui accessible en local dans /doc
1. fix/docker_build: init.sh et Dockerfile améliorations sur le build
1. feat/ArrayAccess = objet ArrayAccess remplace un tableau global de config
1. phpdoc = workflow pour générer la doc php dans Github Pages (génère la branche gh-pages)

* feat/dockerfile_copy_develop = MR [#3274 sur jeedom/core](https://github.com/jeedom/core/pull/3274)
* feat/git_repo2 **DRAFT**: utilisation de gitlab ou repo autre que github
* feat/restore_on_start **DRAFT**: automatic restore si un backup existe dans /backup : dans ce cas on écrase la version de Jeedom

## PHP unit & stan
* feat/run_phpunit = run phpunit from /vendor dans le workflow existant docker-test.yml
* feat/integrated_phpunit = workflow phpunit.yml (php-actions/phpunit@v4) + plusieurs class test php
* feat/JsonRPC = tests PHPUnit concernant l'API JsonRPC (pas de nouveau workflow)
* feat/phpstan: ajoute un workflow phpstan.yaml - PHP Static Analysis (run phpstan from /vendor)
* feat/phpstan_baseline: dépendance phpstan dans Composer et test d'intégration de la baseline
