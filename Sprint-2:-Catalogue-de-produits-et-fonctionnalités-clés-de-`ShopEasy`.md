**SE-11 - Backend - Vue d'un produit individuel:** on ajoute une route `/api/products/:id` qui fetch l'information associé à un produit. Ajouter un fichier views, le serializer associé et aussi ajouter des tests pour tester le endpoint. `RetrieveAPIView` fonctionne bien, probablement meilleur que `APIView`. Créer un test associé dans `backend/test/backend/product_test.py`.

**SE-12 - Frontend - Vue d'un produit individuel:** on ajoute une route `/products/:id` pour affichage d'un produit spécifique selon un ID donné. Cette route mène vers la page `ProductPage.jsx`. Qui permet voir les images, le prix, détails spécifiques, description et nom d'un produit sur la page. Ajouter un test frontend associé, `ProductPage.test.jsx`, qui inclue aussi un test d'accessibilité. `ProductPage.jsx` utilisera `useParams` pour déterminer le `:id` du produit.

**SE-13 - Backend - Recherche de produit avec filtres et tri:** on ajoute une route du format `/api/products?search=...&category=...&ordering=...`On ajoute un nouveau fichier view, en utilisant aussi `django-filters`, on ajoute aussi un serializer, de la pagination (la pagination est faite server-side ici), et aussi ajouter des tests pour tester la fonctionnalité de recherche. 

Ressources backend:
- pagination: https://www.django-rest-framework.org/api-guide/pagination/
- filtering: https://www.django-rest-framework.org/api-guide/filtering/

**SE-14 - Frontend - Recherche de produit avec filtres et tri:** on ajoute une route `/search` pour la recherche full-text de noms de produits avec filtres avancés. La route mène vers la page `SearchPage.jsx`. La page inclue un élément input pour la recherche et aussi un élément pour le filtering d'attributs de produits et aussi le ordering. Sur la page, on voie le catalogue de produits. La page inclue aussi une pagination, ce qui nécessite probablement la création d'un nouveau component `Pagination.jsx`. Ajouter les tests frontend associés, `SearchPage.test.jsx` et `Pagination.test.jsx`.