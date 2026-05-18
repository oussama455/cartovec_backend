# CartoVec — Backend Django REST

> API REST du projet de fin d'année **CartoVec** — Vectorisation Automatique de Cartes Historiques  
> **Étudiant :** Oussama CHOUAIBI · **Encadrant :** Kamel BENRAIS (ELFOULADH) · **École :** EABA Tunisie

---

## Table des matières

1. [Présentation](#présentation)
2. [Architecture du projet](#architecture-du-projet)
3. [Modèles de données](#modèles-de-données)
4. [Endpoints API](#endpoints-api)
5. [Installation](#installation)
6. [Initialisation de la base de données](#initialisation-de-la-base-de-données)
7. [Dépendances](#dépendances)
8. [Configuration](#configuration)
9. [Auteur](#auteur)

---

## Présentation

`cartovec_backend` est le serveur Django REST Framework qui expose les données du projet CartoVec à l'application Flutter de présentation. Il gère quatre ressources principales : le profil étudiant, les tâches du projet, la chronologie des jalons et la bibliographie académique.

---

## Architecture du projet

```
oussama455-cartovec_backend/
├── manage.py
├── seed_data.py                    # Script de peuplement initial
├── db.sqlite3                      # Base de données SQLite (générée)
├── cartovec_backend/
│   ├── settings.py                 # Configuration Django
│   ├── urls.py                     # Routes racine  →  /admin/ + /api/
│   ├── asgi.py
│   └── wsgi.py
└── pipeline_api/
    ├── models.py                   # 4 modèles métier
    ├── serializers.py              # Sérialiseurs DRF
    ├── views.py                    # ViewSets CRUD
    ├── urls.py                     # Router DRF
    └── migrations/
        ├── 0001_initial.py
        └── 0002_bibliographyreference.py
```

---

## Modèles de données

| Modèle | Description | Champs clés |
|--------|-------------|-------------|
| `UserProfile` | Informations étudiant / projet | `full_name`, `email` (unique), `supervisor`, `institution`, `project_title`, `project_description` |
| `ProjectTask` | Tâches de développement | `title`, `description`, `status` (`todo` / `in_progress` / `completed`), `updated_at` |
| `TimelineMilestone` | Jalons de la chronologie | `date_range`, `title`, `achievement_details`, `progress_percentage` |
| `BibliographyReference` | Références académiques | `title`, `authors`, `source_info`, `ref_type` (`dataset` / `article` / `framework`), `url` |

---

## Endpoints API

Base URL : `http://localhost:8000/api/`

| Ressource | Endpoint | Méthodes |
|-----------|----------|----------|
| Profil | `/api/profile/` | GET, POST, PUT, PATCH, DELETE |
| Tâches | `/api/tasks/` | GET, POST, PUT, PATCH, DELETE |
| Chronologie | `/api/timeline/` | GET, POST, PUT, PATCH, DELETE |
| Bibliographie | `/api/bibliography/` | GET, POST, PUT, PATCH, DELETE |

Tous les endpoints suivent le standard **ModelViewSet** de DRF. L'interface navigable est accessible à `http://localhost:8000/api/` en mode DEBUG.

---

## Installation

### Prérequis

- Python 3.10+
- pip

### Étapes

```bash
# 1. Cloner le dépôt
git clone https://github.com/oussama455/cartovec_backend.git
cd cartovec_backend

# 2. Créer et activer un environnement virtuel
python -m venv venv
source venv/bin/activate        # Linux / macOS
venv\Scripts\activate           # Windows

# 3. Installer les dépendances
pip install django djangorestframework django-cors-headers

# 4. Appliquer les migrations
python manage.py migrate

# 5. Lancer le serveur de développement
python manage.py runserver
```

Le serveur démarre sur `http://127.0.0.1:8000/`.

---

## Initialisation de la base de données

Un script de peuplement complet est fourni. Il insère le profil, les 8 tâches, les 8 jalons et les 8 références bibliographiques :

```bash
python seed_data.py
```

Sortie attendue :

```
🚀 Début du remplissage complet de la base de données...
👤 Initialisation du profil...
✅ Profil inséré ou déjà existant.
✅ Tâches insérées.
✅ Chronologie insérée.
✅ Bibliographie insérée.

🎉 Base de données initialisée avec succès !
```

---

## Dépendances

| Package | Rôle |
|---------|------|
| `django` | Framework web principal |
| `djangorestframework` | Sérialisation et ViewSets REST |
| `django-cors-headers` | Autorisation cross-origin (Flutter / React) |

---

## Configuration

Paramètres importants dans `cartovec_backend/settings.py` :

```python
# Hôtes autorisés (ajouter l'IP de l'émulateur / appareil si nécessaire)
ALLOWED_HOSTS = ['10.0.2.2', '127.0.0.1', 'localhost']

# CORS : autorise toutes les origines en développement
CORS_ALLOW_ALL_ORIGINS = True

# Base de données : SQLite par défaut
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.sqlite3",
        "NAME": BASE_DIR / "db.sqlite3",
    }
}
```

> ⚠️ `DEBUG = True` et `CORS_ALLOW_ALL_ORIGINS = True` sont des réglages de développement uniquement. Ne pas déployer en production sans les sécuriser.

---

## Auteur

**Oussama CHOUAIBI**  
Étudiant en Géomatique — EABA Tunisie  
Encadrant : Kamel BENRAIS (Ingénieur Principal, ELFOULADH)  
Contact : ochouaibi1919@gmail.com

---

*CartoVec © 2026 — Projet de Fin d'Année Géomatique*
