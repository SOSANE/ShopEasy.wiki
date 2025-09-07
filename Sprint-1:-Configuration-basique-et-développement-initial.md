## Sprint 1: Configuration basique et développement initial

**SE-01 - Initialisation du projet:** Changer les noms des containers/dossiers/titre pour l'associer au projet `ShopEasy`. Changer la documentation si nécessaire pour refléter le nom du projet, incluant le `README.md`. Avec une description sur le répertoire. Ajouter une section `Contribution` dans le `README.md`. Modifier le `.github/pull_request_template.md` avec une checklist approprié. Tous les autres tickets dépendent sur celle-ci.

**SE-02 - Documentation initiale:** Ajouter des pages `Configurer votre environement` sur le Wiki pour décrire étape par étape la configuration nécessaire pour le développement du projet (i.e. installer node, Docker, python, etc.). Updatez la documentation si nécessaire.

**SE-03 - Architecture de base de données:** Écrire une architecture de notre base de données relationnelle avec une description de chaque table et un ou des diagrammes. Mettre à jour la documentation sur le Wiki et dans le dossier `docs` (`Architecture.md`) avec les images nécessaires.

**SE-04 - Backend - Création des modèles:** Ce ticket dépend sur **SE-03**. Écrire les nouveaux modèles de bases de données décrites par **SE-03** dans le `backend/backend/backend_models`: c'est-à-dire ajouter chaque modèle (qui représente une table dans la base de données) comme une classe qui hérite de `django.db.models`. Par exemple, pour créer un modèle `Product` qui représente une table du même nom dans la base de données PostgreSQL, on va ajouter un fichier `backend/backend/backend_models/product.py` qui peut ressembler à ça:
```python
from django.db import models

class Product(models.Model):
    name = models.CharField(max_length=30)
    price = models.FloatField()
```
Chaque modèle est une classe qui doit avoir son propre fichier. Ces modèles doivent être importés à `backend/backend/backend_models/models.py` pour l'auto-découverte durant la création de ou des fichiers de migrations. Ils doivent être aussi importé et registered dans `backend/backend/backend_models/admin.py` pour qu'ils soient visibles et manipulable dans le dashboard Django administration (accessible sur http://localhost:8000/api/admin/).
```python
# backend/backend/backend_models/models.py
from backend.backend_models.product import Product
```

```python
# backend/backend/backend_models/admin.py
from django.contrib import admin
from backend.backend_models.product import Product

admin.site.register(Product)
```
Il faudrait aussi appliquer les migrations pour générer des fichiers de migrations `backend/backend/backend_models/migrations/0001_initial.py`. On peut facilement faire les migrations juste en redémarrant le conteneur `shop_easy_backend` sur Docker Desktop. On peut aussi faire les migrations manuellement de cette manière:
```shell
docker exec -it shop_easy_backend bash
```
```sh
python manage.py makemigrations
```
```sh
python manage.py migrate backend_models
```

Ce qui va générer `backend/backend/backend_models/migrations/0001_initial.py`.

Ressources utiles: https://docs.djangoproject.com/en/5.2/topics/db/models/

**SE-05 - Frontend - Implémenter système de state management et structure initiale du frontend**: À l'aide de Redux Toolkit, on peut implémenter un système de state management dans le frontend. Ajouter les librairies `redux`, `bootstrap`, `react-bootstrap`, `loglevel`, `redux-devtools-extensions` et toutes les librairies qui sont peuvent être nécessaires pour la réalisation de cette tâche. Idéalement, il faudrait une structure de fichier similaire à ça pour le  dossier `frontend`:

```
frontend
├── ...
├── index.html
├── index.js
├── package.json
├── package-lock.json
├── README.md
└── src
    ├── App.jsx
    ├── main.jsx
    ├── RouteList.jsx
    ├── store-index.jsx
    ├── index.jsx
    ├── setupTests.jsx
    ├── css
	    ├── App.css
	    └── index.css
    ├── components # Dossier pour stocker les composants de pages
	    ├── Component1.jsx # Pas besoin d'implémenter des composants dans ce ticket
	    └── Component2.jsx # Juste un exemple pour afficher la structure
    ├── helpers
	    └── jwtUtil.js # Pas besoin d'implémenter
    ├── pages # Dossier pour stocker les pages
    ├── ressources
	    ├── constants.js # Pour stocker les Paths (i.e. "home: "/home"")
	    └── textressources # Pour stocker les traductions fr/en
		    ├── en.js
	        └── fr.js
    ├── tests # Stocker les tests de pages et composantes
    ├── redux # State management, code pour gérer le panier, langue de la page, etc
	    ├── CartSlice.jsx
	    ├── ProductSlice.js
	    ├── LocalizationSlice.jsx
        └── ...
    └── images
        ├── image1.png
        └── image2.png

```

Il n'est pas nécessaire de créer des composantes ou plusieurs pages. Il faut gérer l'état du frontend via `redux-toolkit` et aussi créer des fichiers ressources (`constants` et `textressources`). Le sujet de ce ticket est principalement la création de `store-index.jsx`, `RouteList.jsx`, `CartSlice.jsx`, `ProductSlice.jsx`, `LocationSlice.jsx` et aussi les fichiers de tests `frontend/src/tests/redux/` pour les slices créée. C'est-à-dire, créer `Localization.test.jsx`, `Cart.test.jsx`, `Product.test.jsx`. Il peut y avoir d'autres fichiers slices si on y voit la nécessités.

Les API de `redux-toolkit` qui seront très probablement utilisé: `configureStore()`, `createReducer()`, `createAction()`, `createSlice()`, `createSelector()`.

Ressources et code base implémentant déjà Redux:
- Documentation `redux-toolkit`: https://redux-toolkit.js.org/introduction/getting-started
- https://gitlab.com/thundercat-transition/cat-stack/
- https://github.com/sepidehAkbarii/ReactReduxToolkit/

**SE-06 - Frontend - Création de templates et composantes**: Ce ticket dépend sur **SE-05**. Dans le dossier `frontend/src/components/`: créer les dossiers `commons`, `footer`, `header`.

Créer un page template `frontend/src/components/PageTemplate.jsx` - ce fichier sera utilisé pour la création de chaque nouvelle page dans le futur. `PageTemplate.jsx` doit avoir les composantes `Header.jsx`, `Footer.jsx` et `PageDetails.jsx`.
**Commons**
- `frontend/src/components/commons/AlertError.jsx` Élément qui est utilisé pour afficher une erreur.
- `frontend/src/components/commons/ErrorWrapper.jsx` Élément qui retourne `UnexpectedErrorPage.jsx` dans le cas d'une erreur côté serveur.
- `frontend/src/components/commons/Modal.jsx` Élément pour notre modal. Dans le futur, `CartModal.jsx` va hériter de cette composante.
**footer**
- `frontend/src/components/footer/DateModified.jsx` Élément qui affiche la date de modification d'une page.
- `frontend/src/components/footer/Footer.jsx` Élément qui affiche le footer avec les liens du site avec une description de `ShopEasy`.
- `frontend/src/components/footer/PageDetails.jsx` Élément qui affiche les détails d'une page, soit `DateModified` et inclut aussi `ShareButton`.
- `frontend/src/components/footer/ShareButton.jsx` Élément qui ouvre `ShareModal` lorsque cliquée.
- `frontend/src/components/footer/ShareModal.jsx` Élément qui hérite de `Modal` qui affiche plusieurs liens de réseaux sociaux divers afin de partager le site web.
**header**
- `frontend/src/components/header/Header.jsx` Élément qui inclue `NavBar`, `Breadcrumb` et `ChangeLanguage`.
- `frontend/src/components/header/NavBar.jsx` Présente la barre de navigation du site pour navigation facile.
- `frontend/src/components/header/Breadcrumb.jsx` Élément fil d'Ariane
- `frontend/src/components/header/ChangeLanguage.jsx` Élément permettant de changer le language de la page en cliquant sur un lien ou bouton.

Il faut aussi créer les fichiers pour tester ses composantes, soit:
- `frontend/src/tests/components/commons/AlertError.test.jsx`
- `frontend/src/tests/components/commons/ErrorWrapper.test.jsx`
- `frontend/src/tests/components/commons/Modal.test.jsx`
- `frontend/src/tests/components/footer/DateModified.test.jsx`
- `frontend/src/tests/components/footer/Footer.test.jsx`
- `frontend/src/tests/components/footer/PageDetails.test.jsx`
- `frontend/src/tests/components/footer/ShareButton.test.jsx`
- `frontend/src/tests/components/footer/ShareModal.test.jsx`
- `frontend/src/tests/components/header/Header.test.jsx`
- `frontend/src/tests/components/header/NavBar.test.jsx`
- `frontend/src/tests/components/header/Breadcrumb.test.jsx`
- `frontend/src/tests/components/header/ChangeLanguage.test.jsx`
- `frontend/src/tests/components/PageTemplate.test.jsx`
- `frontend/src/tests/App.test.jsx`
- `frontend/src/tests/RouteList.test.jsx`

Ajouter un script `test` dans `frontend/package.json` qui exécute `vitest`.

Ajouter dans le `.github/workflows/github-pipeline.yml` une phase pour tester les éléments du frontend (étape test). Pour tester le frontend, on peut exécuter:
```sh
docker exec -it shop_easy_frontend bash
npm run test
```

**SE-07 - Backend - Création d'un logs view**: Nous utilisons le dossier `backend/logs/debug.log` pour stocker nos logs en développement. Il faudra créer un nouveau endpoint *POST* `/api/add-logs/` et un `/backend/backend/views/logsviews.py`. Ce views sera utile pour envoyer les logs du frontend au backend, ce qui permettra d'identifier si une erreur s'est produite dans le backend ou frontend. On doit être en mesure d'envoyer des logs sur l'interface Swagger UI sur http://locahost:8000/

**SE-08 - Frontend - Création de la page d'authentification:** Ce ticket dépendra très certainement de **SE-06**. Créer un nouveau fichier `frontend/src/pages/LoginPage.jsx` qui utilise `PageTemplate.jsx`. La page sera accessible sur `/login`. Créer un fichier `frontend/src/components/commons/LoginForm.jsx` qui sera le composante de formulaire utilisée par `LoginPage.jsx`. Ajouter un nouveau fichier utils `frontend/src/helpers/loginUtils.jsx` pour envoyer une requête vers le endpoint `/api/auth/token/login/` qui sera utilisé par `LoginForm.jsx`/`LoginPage.jsx`. S'assurer que cette page atteint les standards d'accessibilités (`WCAG2AA`). Créer des nouveaux fichiers de tests pour les composantes:
- `frontend/src/tests/components/commons/LoginForm.test.jsx`
- `frontend/src/tests/pages/LoginPage.test.jsx`

De plus, créer l'élément `frontend/src/components/commons/PrivateRoute.jsx` - un élément qui sera utilisé pour accéder aux pages privés et qui sera utilisés par `frontend/src/RouteList.jsx`. Créer aussi un fichier de test `frontend/src/tests/RouteList.test.jsx`

**SE-09 - Frontend - Création de la page d'acceuil:** Ce ticket dépendra de **SE-06**. Création de la page d'acceuil `frontend/src/pages/HomePage.jsx`, cette page est accessible sans être authentifier dans l'application via `/`. Cette page utilise l'élément `PageTemplate.jsx`. Dans le futur, on pourra créer un ticket pour afficher les catalogues de produits. Créer aussi l'élément `frontend/src/tests/pages/HomePage.test.jsx` pour tester la page. 

**SE-10 - Backend - Conception de scripts pour remplir la base de données:** En utilisant la librairie Faker, on peut créer plusieurs objects dans notre base de données. Des produits, leurs détails associés et aussi des faux utilisateurs. Exécuter ce script, puis générer des scripts `.sql` pour la base de données. Dans le `docker-compose.yml`, on peut ajouter le volume suivant dans le service `db` pour initialiser la base de données lors du développement:
```yml
volumes:
        - postgres_data:/var/lib/postgresql/data
        - ./db/commands/:/docker-entrypoint-initdb.d/ # nouveau dossier dans les volumes
```