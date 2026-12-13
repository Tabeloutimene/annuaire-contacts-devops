\# Annuaire de Contacts — Projet DevOps



\*\*Réalisé par :\*\* TABELOUT Imene  

\*\*Formation :\*\* M1 SI — Université Oran 1  

\*\*Année universitaire :\*\* 2026–2027



\## 1. Présentation du projet



Ce projet consiste à mettre en place une chaîne DevOps pour une application web de gestion d'un annuaire de contacts développée avec Python et Flask.



L'objectif est de conteneuriser l'application avec Docker, d'assurer la persistance des données avec un volume Docker et d'automatiser les étapes Build, Test et Deploy avec GitHub Actions.



\## 2. Technologies utilisées



\- Python 3

\- Flask

\- Pytest

\- Docker et Docker Desktop

\- Git et GitHub

\- GitHub Actions

\- GitHub Container Registry (GHCR)



\## 3. Structure du projet



```text

annuaire-contacts/

│

├── app.py

├── contacts.csv

├── requirements.txt

├── test\_app.py

├── Dockerfile

├── .gitignore

└── .github/

&#x20;   └── workflows/

&#x20;       └── ci-cd.yml

```



\## 4. Exécution locale



Installation des dépendances :



```bash

pip install -r requirements.txt

```



Exécution des tests :



```bash

python -m pytest -v

```



Résultat obtenu : \*\*4 tests réussis\*\*.



\## 5. Conteneurisation avec Docker



Construction de l'image :



```bash

docker build -t annuaire-contacts:local .

```



Création du volume :



```bash

docker volume create contacts\_data

```



Démarrage du conteneur :



```bash

docker run -d --name annuaire-container -p 5000:5000 -v contacts\_data:/app annuaire-contacts:local

```



L'application est accessible à l'adresse :



http://localhost:5000



La persistance des données a été vérifiée : les contacts restent disponibles après l'arrêt et le redémarrage du conteneur.



\## 6. Pipeline CI/CD avec GitHub Actions



Le pipeline est déclenché automatiquement lors d'un push sur la branche `main`. Il comprend trois étapes séquentielles :



\### Build



\- Récupération du code source.

\- Connexion à GitHub Container Registry.

\- Construction de l'image Docker.

\- Publication de l'image sur GHCR.



\### Test



\- Installation de Python.

\- Installation des dépendances.

\- Exécution automatique des tests avec Pytest.



\### Deploy



\- Connexion à GHCR.

\- Téléchargement de l'image Docker publiée.

\- Création d'un volume Docker.

\- Démarrage du conteneur.

\- Vérification de la disponibilité de l'application sur le port 5000.



\*\*Résultat :\*\* les trois étapes Build, Test et Deploy ont été exécutées avec succès.



\## 7. Dépôt GitHub et registre Docker



Dépôt GitHub :



https://github.com/Tabeloutimene/annuaire-contacts-devops



Registre Docker :



GitHub Container Registry (GHCR).



Image publiée :



`ghcr.io/tabeloutimene/annuaire-contacts-devops:latest`



\## 8. Captures d'écran


### 1. Résultat des tests Pytest
![Tests Pytest](captures/01-tests-pytest.png)

### 2. Pipeline CI/CD GitHub Actions
![Pipeline GitHub Actions](captures/02-github-actions.png)

### 3. Image Docker publiée sur GHCR
![Image GHCR](captures/03-image-ghcr.png)

### 4. Application Flask dans le navigateur
![Application Flask](captures/04-application-flask.png)

### 5. Persistance des données après redémarrage Docker
![Persistance Docker](captures/05-persistance-docker.png)







\## 9. Difficultés rencontrées et solutions



| Difficultés | Solutions |

|---|---|

| Blocage de l'activation de l'environnement virtuel sous PowerShell | Configuration de la politique d'exécution pour l'utilisateur courant avec `RemoteSigned`. |

| Authentification GitHub lors du premier push | Utilisation de Git Credential Manager et autorisation via le navigateur. |

| Fichiers temporaires détectés par Git | Création d'un fichier `.gitignore`. |

| Persistance des données dans Docker | Utilisation d'un volume Docker nommé `contacts\_data`. |

| Automatisation des étapes du projet | Création d'un workflow GitHub Actions avec trois jobs séquentiels. |



\## 10. Conclusion



Ce mini-projet a permis de mettre en pratique les principes fondamentaux de DevOps : gestion du code source avec Git, conteneurisation avec Docker, automatisation des tests avec Pytest et mise en place d'un pipeline CI/CD avec GitHub Actions.



Les trois étapes du pipeline ont été exécutées avec succès et l'image Docker a été publiée sur GHCR.



