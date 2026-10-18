# Branching Model:

Liste des branches et leur contenu
* master = upstream/master
* feat/namespace = gestionnaire de namespace + autoinclude
* feat/ErrorHandler = un gestionnaire d'erreur personnalisé
* feat/swagger-ui = swagger-ui accessible en local dans /doc
* phpdoc = workflow pour générer la doc php dans Github Pages (3 commits) (génère la branche gh-pages)
* feat/JsonRPC = tests PHPUnit concernant l'API JsonRPC
* feat/ArrayAccess = objet ArrayAccess remplace un tableau global de config
* feat/git_repo2 **DRAFT**: utilisation de gitlab ou repo autre que github
* feat/restore_on_start **DRAFT**: automatic restore si un backup existe dans /backup
* feat/phpstan_baseline: dépendance phpstan dans Composer et test d'intégration de la baseline
* fix/docker_build: init.sh et Dockerfile améliorations sur le build

* develop = upstream/develop + différentes MR