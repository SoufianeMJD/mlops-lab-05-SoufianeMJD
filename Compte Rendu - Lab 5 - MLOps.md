# Compte Rendu - Lab 5 - MLOps

Soufiane MAJDALANE

# **Du Notebook au Déploiement Conteneurisé d’un Modèle de Machine Learning**

### **Étape 1 : Vérifier l’installation de Docker**

![image.png](image.png)

### **Étape 2 : Lancer un serveur Nginx dans un conteneur**

**Lancement d’un conteneur Nginx en arrière-plan :**

![image.png](image%201.png)

![image.png](image%202.png)

**Les conteneurs en cours d’exécution :**

![image.png](image%203.png)

**Arrêt puis suppression du conteneur :**

![image.png](image%204.png)

### **Étape 3 : Ouvrir un shell Linux isolé dans un conteneur**

**Lancement d’un conteneur Linux interactif**

![image.png](image%205.png)

![image.png](image%206.png)

**Installation d’un paquet**

![image.png](image%207.png)

![image.png](image%208.png)

 **le conteneur existe toujours mais est arrêté**

![image.png](image%209.png)

### **Étape 4 : Comprendre la structure d’une commande docker run**

![image.png](image%2010.png)

### **Étape 5 : Conteneuriser l’API churn du projet mlops-lab-01**

### **Étape 6 : Créer un fichier requirements.txt pour l’image Docker**

requirements.txt

![image.png](image%2011.png)

### **Étape 7 : Créer un Dockerfile pour l’API churn**

Dockerfile:

![image.png](image%2012.png)

### **Étape 8 :Préparer un modèle actif avant de construire l’image**

![image.png](image%2013.png)

Le model actuel:

![image.png](image%2014.png)

### **Étape 9 : Construire l’image Docker du projet churn**

 **construction d’image:**

![image.png](image%2015.png)

### **Étape 10 : Lancer l’API churn dans un conteneur**

Lancement du conteneur:

![image.png](image%2016.png)

![image.png](image%2017.png)

Test de l’endpoint:

![image.png](image%2018.png)

### **Étape 11 : Vérifier les logs générés à l’intérieur du conteneur**

Liste des fichiers de conteneur:

![image.png](image%2019.png)

**Vérification que l’application écrit des logs à l’exécution :**

![image.png](image%2020.png)

**Arrêt et suppression du conteneur :**

![image.png](image%2021.png)

### **Étape 12 : Orchestration locale avec Docker Compose**

Creation du fichier docker-compose.yml

![image.png](image%2022.png)

### **Étape 13 : Démarrer l’API via Docker Compose**

![image.png](image%2023.png)

Test:

![image.png](image%2024.png)

![image.png](image%2025.png)

Arret de tous les services:

![image.png](image%2026.png)

### **Étape 14 : lancer les services en arrière-plan et observer les logs**

**Lancement des services en mode détaché :**

![image.png](image%2027.png)

![image.png](image%2028.png)

Les logs du service:

![image.png](image%2029.png)

![image.png](image%2030.png)

Arret des services

![image.png](image%2031.png)

### **Étape 15 : lier Docker Compose au reste du cours (Git + DVC)**

![image.png](image%2032.png)