---
title: "Full-stack Django Template"
description: "Un template Django prêt à l'emploi pour démarrer une application web complète : comptes, profils, e-mails et déploiement Docker."
project: "django-template"
github: "https://github.com/abdoulayeDABO/Full-stack-django-template"
---

## Ce que contient le template

- **Comptes utilisateurs** : inscription, connexion, déconnexion, réinitialisation et changement de mot de passe par e-mail.
- **Profil** : modification des informations et photo de profil.
- **Suppression douce du compte** : le compte est désactivé mais les données sont conservées.
- **Frontend léger sans étape de build** : Alpine.js pour les interactions, HTMX pour les mises à jour partielles, Tailwind CSS via CDN.
- **Tâches en arrière-plan** : Celery et Redis pour envoyer les e-mails sans bloquer l'utilisateur.
- **Images** : stockage local ou sur Amazon S3 avec `django-storages`.
- **Tests** : suite de tests avec le runner Django.

## Déploiement

Toute la stack se lance avec **Docker Compose** : Nginx comme reverse proxy, Gunicorn pour Django, PostgreSQL, Redis et un worker Celery. La configuration passe par un fichier `.env`, et un guide détaille le développement local et la mise en production.

## Utilisation

1. Cloner le dépôt ou l'utiliser comme template.
2. Copier `.env.example` vers `.env` et renseigner les valeurs.
3. Suivre `development.md` pour lancer le projet en local, puis `deployment.md` pour la production.

```bash
python manage.py test
```

**Stack :** Django, Python, PostgreSQL, Redis, Celery, Docker, Template.
