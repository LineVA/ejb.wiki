Welcome to the ejb wiki!

Projet réalisé dans un cadre scolaire au cours de l'année 2015-2016. Le but était de mettre en place un système de persistance de données à l'aide de JPA et d'utiliser des EJB 3.0. La librairie Lombok est utilisée pour l'écriture des Getters et des Setters.

Il s'agit du site internet d'un commerce électronique de DVD. 

Les principales fonctionnalités sont les suivantes : 
* Création d'un DVD avec titre, genre, date de sortie, stock et fournisseur.
* Les genres sont fixés : Horror, Action, Humor et Sentimental.
* Il n'existe que trois fournisseurs : Supplier1, Supplier2 et Supplier3.
* Affichage de la liste des DVD : tous les DVD enregistrés ou selon l'un des critères précédents.
* Enregistrement des personnes (acteurs, réalisateurs...) ayant participé à un film et recherche d'un DVD selon ces critères
* Sauvegarde d'un panier
* Panneau d'administration permettant de gérer le statut d'une livraison : en cours de préparation (READY), en attente de livraison de la part du fournisseur (WAITING), envoyée(GONE)