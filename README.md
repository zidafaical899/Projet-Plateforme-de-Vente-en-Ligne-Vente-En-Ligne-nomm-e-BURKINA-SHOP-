RAPPORT DE PROJET TUTORE LICENC 2 - GENIE LOGICIEL
Projet : Plateforme de Vente en Ligne (Vente En Ligne nommée BURKINA SHOP+)

Introduction
Dans le cadre de ce projet, nous avons conçu et développé une plateforme de vente en ligne permettant la gestion des produits, des catégories, des utilisateurs, des commandes, des paiements et des interactions sociales (likes, commentaires, posts).
Le projet a été réalisé en binôme, avec une collaboration à distance via GitHub, en utilisant le framework Django et la base de données PostgreSQL.

1. Objectifs du projet
Les objectifs principaux du projet étaient :
•	Concevoir une application web dynamique de vente en ligne ;
•	Mettre en place une architecture backend robuste avec Django ;
•	Utiliser PostgreSQL comme système de gestion de base de données ;
•	Implémenter une gestion des utilisateurs et des profils ;
•	Gérer les produits, catégories, paniers et commandes ;
•	Mettre en pratique le travail collaboratif via GitHub.

2. Technologies utilisées
Langages :
•	Python ;
•	HTML5 ;
•	CSS3 ;
•	JavaScript.

Framework & outils :
•	Django ;
•	PostgreSQL ;
•	Git & GitHub ;
•	PowerShell (Windows) ;
•	Visual Studio Code.
Bibliothèques et dépendances :
•	psycopg2 ;
•	Django ORM ;
•	Librairies intégrées de Django (auth, admin, sessions, content types).

3. Répartition des tâches
Le projet a été réalisé par deux membres, avec une répartition des tâches comme suit :
KONOMBO Moussa :
•	Conception de la base de données ;
•	Création des modèles Django (models.py) ;
•	Gestion des migrations ;
•	Configuration et connexion PostgreSQL – Django ;
•	Résolution des erreurs liées aux tables et aux migrations ;
•	Commandes PowerShell et gestion manuelle de la base de données.
ZIDA Faïçal :
•	Création des vues et URLs ;
•	Gestion de l’interface utilisateur (templates HTML) ;
•	Intégration CSS et JavaScript ;
•	Gestion de l’authentification et des profils utilisateurs ;
•	Tests fonctionnels de l’application.
La collaboration a été assurée via GitHub, avec des commits réguliers et la résolution de conflits lorsque nécessaire.

4. Difficultés rencontrées
4.1 Connexion PostgreSQL à Django
Problèmes rencontrés :
•	Erreurs de connexion à la base de données ;
•	Mauvaise configuration du fichier settings.py ;
•	Problèmes liés au driver PostgreSQL (psycopg2) ;
•	Incompatibilité de versions Python / Django / PostgreSQL.
Solutions apportées :
•	Installation correcte de psycopg2-binary ;
•	Vérification des paramètres NAME, USER, PASSWORD, HOST, PORT ;
•	Tests directs avec psql ;
•	Vérification des permissions utilisateur PostgreSQL.

4.2 Problèmes de migrations Django
Difficultés majeures :
•	Ajout d’un champ non nullable (slug) sur une table existante ;
•	Migrations incohérentes avec la base de données ;
•	Tables existantes mais migrations non reconnues ;
•	Erreurs lors de migrate shopapp zero ;
•	Tables ManyToMany créées partiellement (shopapp_product_categories).


Solutions trouvées :
	Utilisation de :
•	python manage.py migrate –fake ;
•	python manage.py migrate --fake-initial ;
•	Suppression manuelle des tables avec PostgreSQL ;
•	Nettoyage de la table django_migrations ;
•	Recréation complète des migrations.
	Vérification avec :
•	\dt shopapp_* ;
4.3 Utilisation de PowerShell
Problèmes :
•	Confusion entre commandes Django et commandes SQL ;
•	Exécution incorrecte de commandes SQL dans PowerShell ;
•	Erreurs dues au contexte (shell Django / psql / PowerShell).
Solutions :
•	Séparation claire des environnements :
o	PowerShell → commandes Django ;
o	psql → commandes SQL ;
•	Connexion directe à PostgreSQL avant toute commande SQL.

4.4 Problèmes liés aux librairies
Difficultés :
•	Erreurs d’importation de librairies Python ;
•	Conflits de versions ;
•	Problèmes d’environnement Python.

Solutions :
•	Réinstallation des librairies nécessaires ;
•	Utilisation de pip list et pip install ;
•	Vérification de l’environnement Python actif.
4.5 Autres difficultés rencontrées
•	Gestion des relations ManyToMany ;
•	Duplication involontaire de tables ;
•	Synchronisation GitHub entre les deux membres ;
•	Conflits de commits ;
•	Temps de débogage important sur les migrations ;
•	Gestion des dépendances entre modèles.

5. Résultats obtenus
À la fin du projet :
•	La base de données PostgreSQL est fonctionnelle ;
•	Toutes les tables nécessaires sont créées correctement ;
•	Les relations entre modèles sont opérationnelles ;
•	L’application Django démarre sans erreur ;
•	Le projet est stable et extensible.

6. Conclusion
Ce projet nous a permis de renforcer nos compétences en :
•	Développement backend avec Django ;
•	Gestion de bases de données PostgreSQL ;
•	Travail collaboratif avec GitHub ;
•	Résolution de problèmes complexes liés aux migrations et aux bases de données.
Malgré les nombreuses difficultés rencontrées, les solutions trouvées ont permis d’aboutir à une application fonctionnelle et bien structurée. Cette expérience a été très enrichissante sur le plan technique et collaboratif.

BIBLIOTHEQUE
Lien github où se trouve le projet : 
https://github.com/zidafaical899/Projet-Plateforme-de-Vente-en-Ligne-Vente-En-Ligne-nomm-e-BURKINA-SHOP-.git
