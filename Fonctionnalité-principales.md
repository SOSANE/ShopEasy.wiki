Lister les fonctionnalités principales mais aussi leurs détails et aussi documenter user stories pour **ShopEasy**.

## Catalogue de produits
### Gestion des produits avec images multiples
Une table `product` pour stocker les images est nécessaire. 

Pour le frontend: on ajoute une route `/products/:id` pour affichage d'un produit spécifique selon un ID donné. Cette route mène vers la page `ProductPage.jsx`. Qui permet voir les images, le prix, détails spécifiques, description et nom d'un produit sur la page. Ajouter un test frontend associé, `ProductPage.test.jsx`, qui inclue aussi un test d'accessibilité. 

Pour le backend: on ajoute une route `/api/products/:id` qui fetch l'information associé à un produit. Ajouter un fichier views, le serializer associé et aussi ajouter des tests pour tester le endpoint. `RetrieveAPIView` fonctionne bien, probablement meilleur que `APIView`.

### Catégories et sous-catégories hiérarchiques
Les produits peuvent être catégorisés. Par exemple, le produit `pants` est une sous-catégorie de `bottom` qui est une sous-catégories de `clothes`. On doit trouver quels catégories de produits on doit faire focus dans la conception du logiciel. On pourra ajouter une colonne `category` dans la table `product`. Cette colonne sera une FK pour la table `category` qui décrit plusieurs catégories.

### Système de tags et attributs personnalisés
...

### Recherche full-text avec filtres avancés
Pour le frontend, on ajoute une route `/search` pour la recherche full-text de noms de produits avec filtres avancés. La route mène vers la page `SearchPage.jsx`. La page inclue un élément input pour la recherche et aussi un élément pour le filtering d'attributs de produits et aussi le ordering. Sur la page, on voie le catalogue de produits. La page inclue aussi une pagination, ce qui nécessite probablement la création d'un nouveau component `Pagination.jsx`. Ajouter les tests frontend associés, `SearchPage.test.jsx` et `Pagination.test.jsx`.

Pour le backend, on ajoute une route `/api/products?search=...&category=...&ordering=...`On ajoute un nouveau fichier view, en utilisant aussi `django-filters`, on ajoute aussi un serializer, de la pagination (la pagination est faite server-side ici), et aussi ajouter des tests pour tester la fonctionnalité de recherche. 

Ressources backend:
- pagination: https://www.django-rest-framework.org/api-guide/pagination/
- filtering: https://www.django-rest-framework.org/api-guide/filtering/

### Tri par prix, popularité, notes, nouveautés
Inclue dans la section [Recherche full-text avec filtres avancés](#recherche-full-text-avec-filtres-avancés)

### Gestion des stocks et alertes de rupture
La table `product` doit avoir une colonne pour représenter la quantité d'un produit donné. On doit implémenter une fonctionnalité qui envoie des alertes lorsque la quantité d'un produit donné est en dessous d'un certain minimum. L'alerte peut être reçu par l'administrateur et par les clients qui ont mis le produit en question dans leur wishlist.

## Expérience client
### Navigation intuitive avec breadcrumbs
On peut inclure ce point dans une plus grande initiative pour créer un `PageTemplate.jsx`. Cette page sera réutilisé par les autres pages comme `SearchPage.jsx` ou `ProductPage.jsx`. `PageTemplate.jsx` va inclure non seulement un component `Breadcrumb.jsx`, `NavBar.jsx`, `Footer.jsx`, `Header.jsx` (`Header.jsx` inclue `NavBar.jsx` et `Breadcrumb.jsx`). Créer aussi les tests correspondant, i.e.:  `PageTemplate.test.jsx`, `Breadcrumb.test.jsx`, `NavBar.jsx`, `Footer.test.jsx`, `Header.test.jsx`.

### Panier d'achat persistent (localStorage + base)
Peut être inclue dans une initiative d'implémenter un state management system comme Redux Toolkit. Ce qui nous permettra d'utiliser localStorage pour stocker un panier d'achat persistent.

### Wishlist et produits favoris
Lorsqu'on consulte un produit sur la page `ProductPage.jsx`, il y a un élément/bouton pour favoriser un produit. 

Pour le frontend, on peut ajouter une route `/wishlist` qui mène à une page `WishlistPage.jsx`. La page affiche tous les produits favorisé par l'utilisateur connecté. Ajouter un test `WishlistPage.test.jsx`

Pour le backend, on peut ajouter une route `/api/products/` (? pas encore déterminé). Ajouter le fichier views correspondant, le serializer et des tests pour tester le nouveau endpoint. 

### Système de recommandations basique
À explorer plus? Doit probablement impliquer l'implantation d'un algorithme (ou un modèle de machine learning) qui prend en compte les produits les plus populaires, les produits dans la wish list et qui fait des recommendations basique.

### Comparaison de produits
Développer un outil qui permet d'ajouter des produits dans un "board" de comparaison. On peut ajouter un bouton "comparer" dans la `ProductPage.jsx`. Cette outil affiche chaque détail des produits et les compare.

### Avis et évaluations clients
Chaque produits doit avoir une section avis et évaluations clients. On peut ajouter un nouveau composant et l'incorporer avec `ProductPage.jsx`

## Gestion des commandes
### Processus de checkout simplifié
Un élément de panier est constamment présent dans l'interface. L'élément est cliquable: un modal est ouvert qui présente le contenu du panier et les prix avec des options pour supprimer un élément du panier ou augmenter le nombre (- et +). Le modal a un bouton pour fermer ou passer à la caisse. On peut créer un nouveau component `Modal.jsx` qui sera utilisé par un autre élément `CartModal.jsx`. On peut créer une nouvelle page `CheckoutPage.jsx`, qui présente tous les éléments du panier de manière similaire aux `CartModal.jsx` mais qui ajoute la fonctionnalité de paiement. Pour les tests, on doit intégrer `CartModal.test.jsx` (et/ou `Modal.test.jsx`) et aussi `CheckoutPage.test.jsx`.
### Calcul automatique des taxes et frais de port
On peut créer un dossier `/frontend/src/utils` pour stocker toutes les fonctions utilitaires du frontend. Incluant des fonction pour calculer le prix totals des produits, avec les taxes et les frais de port (? transport plutôt)
### Simulation de paiement (pas de vraie intégration)
Simplement un élément dans `CheckoutPage.jsx` qui va simuler un paiement. L'élément peut être `Payment.jsx`, qui ressemble plutôt un formulaire qui va avoir les inputs pour le numéro de carte et autres détails et aussi un bouton pour confirmer (le bouton est juste un timeout pour simulation). On ajoute un élément `Payment.test.jsx`.
### Suivi des commandes avec statuts
...
### Historique des achats
...
### Système de retours et remboursements
...

## Administration
### Dashboard vendeur avec analytics
...

### Gestion des produits (CRUD complet)
...

### Gestion des commandes et expéditions
...

### Rapports des ventes et statistiques
...

### Gestion des clients et support
...

## API et intégrations
### API REST complète pour mobile/partenaires
...

### Export des données (CSV, JSON)
...

### Intégration avec services de livraison (simulation)
...

### Webhooks pour notifications externes
...