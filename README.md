# Nom du projet : ScanMyCar 🚗

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white) ![Markdown](https://img.shields.io/badge/Markdown-000000?style=flat&logo=markdown&logoColor=white)    

## Auteurs

- Groupe D121
- g60167 Imrane Shaita
- g63551 Ayoub Zekri

## Description du Projet

ScanMyCar est une application de gestion des véhicules conçue pour les contrôleurs techniques. Grâce à la reconnaissance optique de caractères (OCR), elle permet de scanner les plaques d'immatriculation et d'accéder instantanément aux informations du véhicule, aux données du propriétaire et à l'historique des contrôles techniques. L'application permet également d'ajouter de nouveaux véhicules et leurs propriétaires à la base de données, facilitant ainsi la gestion et le suivi des inspections. On y retrouve également une option qui permet d'afficher des graphiques mettant en évidence l'état des véhicules enregistrés dans la base de données ainsi que le nombre de contrôles techniques effectués chaque mois de l'année. Un service d'aide est également disponible sur l'application. 


## Diagramme de Classes

Le diagramme de classe ci-dessous illustre la structure du modèle de l'application. 

![Diagramme de classe](./project/diagram/classDiagram.png)

## Choix de l'Architecture

L'architecture retenue pour ce projet est _model-view-presenter_. 


## Plan de Tests Fonctionnels

Les tests fonctionnels élémentaires pour le projet sont les suivants :

### Test de lancement de l’application
- Démarrer l’application avec `mvn exec:java "-Dexec.mainClass=scanmycar.Main"`.
- Résultat attendu : L’interface utilisateur s’ouvre sans erreur.

### Test de scan d’une plaque d’immatriculation
- Prendre une image d’une plaque et lancer la reconnaissance OCR.
- Résultat attendu : Le numéro de la plaque est correctement détecté et affiché.

### Test d’ajout d’un véhicule
- Entrer les informations d’un véhicule (modèle, marque, année, etc.) et enregistrer.
- Résultat attendu : Le véhicule est bien ajouté à la base de données et s’affiche dans la liste.

### Test d'ajout d'un véhicule dont le propriétaire est déjà enregistré 
- Entrer les informations du véhicule + cocher la case `déjà enregistré` et enregistrer.
- Résultat attendu : Le véhicule est bien ajouté à la base de données et le propriétaire est relié à ce nouveau véhicule en plus.

### Test d’ajout d’un conducteur
- Ajouter un conducteur avec ses informations lors de l'ajout d'un véhicule.
- Résultat attendu : Le conducteur est bien enregistré et affiché.

### Test de consultation de l’historique des visites techniques
- Sélectionner un véhicule et afficher l’historique des visites techniques.
- Résultat attendu : La liste des visites passées s’affiche correctement.

### Test d'ajout d'une visite
- Ajouter une visite à l'historique de visites d'un véhicule.
- Résultat attendu : la visite est ajoutée à la base de donnée et l'état du vehicule est mis à jour.

### Test de génération d'un rapport de visite technique
- Cliquer sur le bouton `Imprimer Rapport`.
- Résultat attendu : le rapport d'inspection est bien généré au format pdf dans le dossier `Reports`.

### Test d'envoi de mail automatique
- Ajouter un nouveau véhicule et son propriétaire grace au formulaire.
- Rédultat attendu : Envoi automatique d'un mail au propriétaire pour confirmer son inscription.

### Test des performances et de la fluidité
- Effectuer plusieurs actions en parallèle (scan, ajout de véhicules, navigation).
- Résultat attendu : L’application reste fluide et réactive grâce au multithreading.

La couverture de test du `model` est de `83%`

## Calendrier Hebdomadaire des Tâches

### Semaine 1 - 6H

| Qui       | Description  
|--         | --
|Tous       | Analyse du projet et définition des besoins
|Imrane     | Initialisation du dépot Git et configuration du workflow
|Ayoub      | Configuration de l'environnement de développement (Java, Tesseract, MySqLite)

### Semaine 2 - 6H

| Qui       | Description  
|--         | --
|Tous       | Mise au point 
|Ayoub      | Implémentation du module OCR avec Tesseract
|Imrane     | Création et configuration de la base de données (Modélisation et script SQL)


### Semaine 3 - 6H

| Qui       | Description  
|--         | --
|Tous       | Mise au point 
|Ayoub      | Développement du modèle de données en java
|Imrane     | Développement des services pour l'interaction avec la base de données

### Semaine 4 - 6H

| Qui       | Description  
|--         | --
|Ayoub      | Développement de l'interface utilisateur en JavaFX
|Imrane     | Intégration de l'OCR avec l'interface graphique

### Semaine 5 - 6H

| Qui       | Description  
|--         | --
|Tous       | Mise au point 
|Ayoub      | Ajout de la gestion des véhicules et conducteurs
|Imrane     | Implémentation de l'historique et des visites techniques

### Semaine 6 - 6H

| Qui       | Description  
|--         | --
|Tous       | Mise au point 
|Ayoub      | Optimisation et ajout du multithreading pour la fluidité de l'application
|Imrane     | Implémentation des tests et corrections d'éventuels bugs

### Semaine 7 - 6H

| Qui       | Description  
|--         | --
|Tous       | Mise au point et tests finaux + vidéo de présentation
|Ayoub      | Rédaction finale du README.md et documentation finale
|Imrane     | Tests finaux et préparation de la présentation du projet



## Installation et utilisation

Pour utiliser l'application, suivez les étapes suivantes : 

2. Exécutez la commande suivante : 
   ```bash
   cd project
   ```
3. Assurez-vous d'avoir Maven installé, puis exécutez la commande suivante pour compiler le projet avec Maven :
   ```bash
   mvn clean compile
   ```
4. Renommez le fichier `.env.example` en `.env` et remplacez les valeurs des variables par : 
   ```bash
   EMAIL_USERNAME=
   EMAIL_PASSWORD=
   ```      
5. Démarrez l'application en exécutant la commande :  
   ```bash
   mvn exec:java "-Dexec.mainClass=scanmycar.Main"
   ```

## Problèmes connus de l'application

Lors de la réalisation des tests fonctionnels, nous avons constatés les problèmes suivants : 

- Lors du scan, tesseract se trompe parfois dans la reconnaissance des caractères.
- Certaines images de plaques trop grandes font que le label `image scannée` ne s'affiche pas entièrement sur la page d'accueil après un scan de plaque.


## Retrospective

Nous avons constaté les différences suivantes entre le diagramme de classes imaginé au départ et l'implémentation réalisée: 

- Ajout d'un package `mail` qui est composé de 3 classes permettant l'envoi de mail :
	- MailScheduler.java 
	- MailSender.java 
	- MailService.java 


- Ajout d'un package `utils` au model composé de classes utilitaires telles que :
	- BarChartUtils.java
	- PdfUtils.java
	- PieChartUtils.java 


- Ajout d'une classe `AbstractRepository` dans le package `repository`

- Ajout d’un package `service`, introduit pour centraliser la logique métier.  
  Ce package joue un rôle similaire à une façade, mais les responsabilités ont été décomposées en services plus ciblés, selon les domaines métier traités.

## Remarques 


Ce projet utilise un compte Gmail gratuit avec un mot de passe d’application pour l’envoi d’e-mails. La limite est d’environ 500 e-mails/jour, ce qui est suffisant dans le cadre de notre projet scolaire.

Dans un contexte professionnel, on recommande des alternatives plus robustes :

- SendGrid : 100 mails/jour gratuits (plan payant ensuite), API moderne, gestion de templates — parfait pour les e-mails transactionnels.

- Mailgun : Excellente délivrabilité, validation des mails, idéal pour les backends.

- Amazon SES : Très bon marché et scalable, mais nécessite une configuration technique (DNS, SPF, DKIM).

- Brevo : Respectueux du RGPD, 300 mails/jour gratuits, interface simple pour marketing et transactionnel.


Modifié le : le samedi 10 mai 2025, 19:20
