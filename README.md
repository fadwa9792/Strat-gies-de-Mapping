# TP4 – Héritage avec Hibernate : Stratégies de Mapping

## 📌 Objectifs du TP

Ce TP a pour objectifs :

- Créer un projet Maven avec Hibernate et H2
- Implémenter les trois stratégies d’héritage JPA/Hibernate
- Comprendre les avantages et inconvénients de chaque stratégie
- Tester les opérations CRUD et les requêtes polymorphiques

---

## 🛠 Technologies utilisées

- Java 8  
- Maven  
- JPA (Java Persistence API)  
- Hibernate  
- H2 Database (base en mémoire)  
- SLF4J  
- JUnit  

---

## 📁 Structure du projet
![alt text](screens/img1.jpg)


---

## ⚙️ Configuration Maven

Le fichier `pom.xml` contient toutes les dépendances nécessaires :

- JPA API  
- Hibernate Core  
- Hibernate Validator  
- H2 Database  
- SLF4J  
- JUnit  


---

## ⚙️ Configuration Hibernate & H2

Le fichier `persistence.xml` configure :

- Le provider Hibernate
- La connexion à la base H2
- Le dialecte
- La génération automatique des tables
- L’affichage des requêtes SQL


---

# 🧬 Stratégie 1 : SINGLE_TABLE

## 📌 Principe

Une seule table pour toute la hiérarchie avec une colonne discriminante.

## 📦 Hiérarchie utilisée

Classe abstraite :
- Vehicule

Classes filles :
- Voiture
- Moto

Toutes les entités sont stockées dans une seule table : `vehicules`.

### 📷 Screenshot – Table générée
   ## 📸 Screenshot 1
![alt text](screens/img2.jpg)
![alt text](screens/img3.jpg)

  ## 📸 Screenshot 2
  ![alt text](screens/img4.jpg)
  ![alt text](screens/img5.jpg)


## ✅ Avantages

- Excellentes performances
- Requêtes simples
- Implémentation rapide

## ❌ Inconvénients

- Colonnes nulles
- Moins normalisé

---

# 🧬 Stratégie 2 : JOINED

## 📌 Principe

Une table pour la classe mère et une table pour chaque classe fille.

## 📦 Hiérarchie utilisée

Classe abstraite :
- Employe

Classes filles :
- Developpeur
- Manager

### 📷 Screenshot – Tables générées

 ## 📸 Screenshot 1
![alt text](screens/img6.jpg)
![alt text](screens/img7.jpg)

  ## 📸 Screenshot 2
  ![alt text](screens/img8.jpg)
  ![alt text](screens/img9.jpg)

## ✅ Avantages

- Bonne normalisation
- Pas de colonnes inutiles
- Intégrité des données respectée

## ❌ Inconvénients

- Requêtes avec jointures
- Légère baisse de performance

---

# 🧬 Stratégie 3 : TABLE_PER_CLASS

## 📌 Principe

Chaque classe concrète possède sa propre table.

## 📦 Hiérarchie utilisée

Classe abstraite :
- Produit

Classes filles :
- Livre
- Electronique

### 📷 Screenshot – Tables générées
![alt text](screens/img10.jpg)
![alt text](screens/img11.jpg)

  ## 📸 Screenshot 2
  ![alt text](screens/img12.jpg)
  ![alt text](screens/img13.jpg)

  
## ✅ Avantages

- Indépendance totale des tables
- Structure claire

## ❌ Inconvénients

- Duplication des colonnes héritées
- Requêtes polymorphiques plus complexes

---

# ▶️ Test des stratégies

La classe `App` permet de :

- Créer les entités
- Les persister en base
- Tester les requêtes polymorphiques
- Afficher les résultats en console

Chaque stratégie est testée séparément :

- testSingleTable()
- testJoined()
- testTablePerClass()

# 🎓 Conclusion

Ce TP m’a permis de :

- Configurer un projet Maven avec Hibernate et H2
- Implémenter les trois stratégies d’héritage
- Tester les requêtes polymorphiques
- Comparer les performances et la structure des tables

### 📌 Choix recommandé :

- SINGLE_TABLE → meilleures performances  
- JOINED → meilleure normalisation  
- TABLE_PER_CLASS → indépendance des entités  