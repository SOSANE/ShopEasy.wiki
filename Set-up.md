Python 3.13 et VS Code utilisé.

Installer localement: `django`, `djangorestframework`, `drf-spectacular`, `prettier`, `black`, `pylint`
```sh
pip install djangorestframework drf-spectacular prettier black pylint
```

### Extensions VS Code recommandées

| Extension                                                                      | Auteur/Organisation |
| ------------------------------------------------------------------------------ | ------------------- |
| Python, Pylance, Python Debugger, Python Environments, Black Formatter, Pylint | Microsoft           |
| Container Tools, Dev Containers, Docker                                        | Microsoft           |
| ESLint                                                                         | Microsoft           |
| GitHub Actions                                                                 | GitHub              |
| GitLens — Git supercharged                                                     | GitKraken           |
| PostgreSQL                                                                     | Chris Kolkman       |
| Prettier                                                                       | Prettier            |
### Modifier les réglages VS Code
Ouvrir le fichier `C:\Users\<username>\AppData\Roaming\Code\User\settings.json` - ajouter les lignes suivantes:
```json
"eslint.run": "onSave",
"eslint.trace.server": "off",
"editor.tabCompletion": "on",
"diffEditor.ignoreTrimWhitespace": false,
"workbench.editor.wrapTabs": true,
"python.defaultInterpreterPath": "C:/Users/<username>/AppData/Local/Programs/Python/Python313/python",
"python.analysis.autoImportCompletions": true,
"[python]": {  
"editor.defaultFormatter": "ms-python.black-formatter"
 },
"editor.formatOnType": true
"[javascriptreact]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
```
### Exécuter le projet
```sh
docker compose up --build -d
```

### Exécuter des tests

```sh
docker exec -it project_backend bash
python manage.py test tests
```
### Créer un super-utilisateur (superuser)

```sh
docker exec -it project_backend bash
python manage.py createsuperuser
```
### Formatting et linting pour le backend
Pour vérifier le formatage des dossiers du backend, nous utilisons Black Formatter:
```sh
python -m black --check . # OU utiliser 'black check .'
```

Exécuter linter avec:
```sh
python -m pylint $(git ls-files *.py) # Ou encore 'python -m pylint --recursive=yes backend'
```

### Base de données
Accéder au CLI du container PostgreSQL
```sh
docker exec -it project_db psql -U postgres -d postgres
```


## Monitoring et visualisation
Monitoring avec prometheus et visualisation avec Grafana.
`django_prometheus` comme app
