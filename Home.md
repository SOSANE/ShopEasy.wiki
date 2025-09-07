Bienvenue sur la page Wiki de ShopEasy!


ShopEasy est un projet pour le cours INF1763, et ce Wiki sera utilisé pour documenter la configuration de l'environement de développement, l'écriture des user stories, les notes des stand-up meetings et de début/fin de sprints, le tech stack, les diagrammes de notre base de données, l'architecture du projet, les fonctionnalités principales de ShopEasy, la description des tickets durant les sprints et bien plus encore.

## Tech Stack

On se met d'accord sur la tech stack suivante, risque à être modifié:

- Backend & API: Django 5.x (Python), Django Rest Framework (avec drf-spectacular)
- Cache: Redis
- Base de données: PostgreSQL +14
- Frontend: React/Redux +18 (Styling avec React Bootstrap, Tailwind CSS, Styled Components)
- Frontend testing: Vitest + React Testing Library
- Backend testing: Django's TestCase/DRF's APITestCase
- Outils CI/CD: Github Actions, container avec Docker
- Monitoring: Prometheus/Grafana
- Reverse proxy: Nginx

## Base de données
PostgreSQL +v14 - Le projet n'étant toujours pas choisi, on ne peut pas faire une architecture ou un croquis de la base de données.

Toutefois, après la création d'un croquis, on peut utiliser la libraire Faker pour populer la base de données (https://faker.readthedocs.io/en/master/)

# Défis
Plusieurs défis majeurs seront rencontrées, notamment la création de user stories pour chaque fonctionnalités, implémenter des standards de code et pull requests. La gestion des échecs et rollbacks dans une pipeline CI/CD lors d'un déploiement. Se mettre d'accord sur les design patterns appropriés et les documenter. Documentation de toute la méthodologie agile et collaboration: Stand-up meetings, product backlog complet avec user stories, planification des sprints et aussi les backlogs, burndown charts et métriques de vélocité (statistiques liés à la performance personnelle des contributeurs? nombre de tickets par personne?), compte rendus des cérémonies agiles (??). 