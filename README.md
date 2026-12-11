# SAE 2.03 / 2.04 / 2.05 : site marchand de casques (Flask + MySQL)

Site de vente en ligne de casques (vélo, moto, ski, chantier…) avec un espace client et un espace administrateur, développé en Flask sur une base MySQL.

**Site déployé :** https://sdeloffre.pythonanywhere.com/

## Contexte

- Projet universitaire de **BUT 1 Informatique** (IUT Nord Franche-Comté), semestre 2, janvier – mars 2025.
- SAE regroupant les SAE 2.03, 2.04 et 2.05 : conception de la base de données, développement de l'application web, déploiement et travail en équipe.
- Travail en groupe de trois, à partir d'un squelette d'application fourni par l'équipe pédagogique.

## Fonctionnalités

**Authentification**

- Inscription, connexion et déconnexion ; mots de passe hachés.
- Deux rôles (client, administrateur) : les pages `/client` et `/admin` sont protégées selon le rôle.

**Espace client**

- Catalogue des casques avec filtres (mot-clé, type, fourchette de prix) et fiche détaillée.
- Panier : ajout, retrait, suppression d'une ligne, vidage ; contrôle du stock.
- Commande : choix des adresses de livraison et de facturation, validation, historique des commandes.
- Coordonnées : modification du profil, ajout, modification et suppression d'adresses.
- Avis : note et commentaire sur un casque acheté, moyenne des notes affichée sur la fiche.

**Espace administrateur**

- Gestion des casques et des types de casques (ajout, modification, suppression).
- Suivi et validation des commandes.
- Modération des commentaires : lecture, réponse, validation, suppression ; nombre de commentaires non lus.

## Technologies

Python 3, Flask (Blueprints), Jinja2, PyMySQL, python-dotenv, MySQL, Bootstrap. Modélisation avec Looping (MCD, MLD).

## Installation et lancement

```bash
cd 5-A2-SAE345
pip install flask pymysql python-dotenv
# Créer la base et les données d'essai
mysql -u <utilisateur> -p <base> < sae_sql.sql
```

Créer un fichier `.env` dans `5-A2-SAE345/` avec les accès à la base :

```
HOST="localhost"
LOGIN="<utilisateur>"
PASSWORD="<mot de passe>"
DATABASE="<base>"
```

Puis lancer le serveur :

```bash
flask --debug --app app run --host 0.0.0.0   # ou : bash flask_run.sh
```

L'application est disponible sur http://127.0.0.1:5000. La route `/base/init` recrée les tables et les données d'essai (dont un compte administrateur et un compte client de démonstration).

## Structure

```
MCD_projet_v1.loo, MCD_v1.pdf, MLD_v1.pdf   # modélisation de la base
livrable1_sae_2_4_bdd.ods                   # premier livrable de la partie base de données
5-A2-SAE345/
├── app.py              # application Flask, contrôle d'accès par rôle
├── connexion_db.py     # connexion MySQL (paramètres lus dans .env)
├── sae_sql.sql         # création des tables et jeu de données
├── controllers/        # un Blueprint par domaine : auth, client_*, admin_*
├── templates/          # gabarits Jinja2 : auth/, client/, admin/
└── static/             # Bootstrap, CSS, images des casques
```

## Auteurs

- **Suzanne Deloffre** (Suzdeloffre)
- Alban Choulet (Alban-70)
- Alexis Colas (Alexis-Colas)

### Ma contribution

- Avis clients : notes, commentaires et moyenne des notes sur la fiche d'un casque.
- Côté administrateur : modération des commentaires (réponse, validation, suppression, commentaires non lus) et suivi des commandes.
- Panier et gestion des casques côté administrateur, avec le reste du groupe.
- Déploiement du site sur PythonAnywhere.
