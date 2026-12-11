# Projet DB Abinaya, Sirine, Shaima
Projet de base de données réalisé dans le cadre de notre travail.
# MCD
<img width="813" height="813" alt="image" src="https://github.com/user-attachments/assets/f66bf002-a6cf-464b-ad39-6812acf8c4cc" />
Pour la conception du MCD, nous avons fait plusieurs choix afin de respecter les règles du sujet :

Création de l'entité tentative : utiliser une entité tentative reliée à joueur et epreuve au lieu d'une association avec attributs permet d'autoriser un joueur à soumettre plusieurs flags pour la même épreuve sans bloquer la clé primaire.
Séparation entre joueur et organisateur : séparer les participants en deux entités distinctes permet de garantir qu'un organisateur ne puisse pas rejoindre une équipe ni tenter d'épreuve.
Association ternaire disqualifier : relier organisateur, equipe et evenement permet de savoir quel organisateur a disqualifié quelle équipe et sur quel événement.

Concernant le respect de la 3FN, chaque entité possède une clé primaire et des attributs atomiques et tous les attributs des associations dépendent de la totalité de leur clé composée. Enfin, nous n'avons pas mis de colonne score ou classement dans les tables car ce sont des données calculées à partir des épreuves validées et des indices débloqués : les calculer avec SQL évite les redondances.
