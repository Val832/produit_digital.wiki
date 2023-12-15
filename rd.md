# Projet de Prédiction des Prix de Location Airbnb à Paris

## 1. Description du Projet

### Objectif
- Développer un outil avancé pour la prédiction des prix de location des logements Airbnb à Paris.
- Fournir des estimations précises des prix à la nuitée, basées sur les caractéristiques détaillées de chaque logement.

### Fonctionnalités et Méthodologie
- **Estimations Personnalisées** : Utiliser un formulaire pour permettre aux utilisateurs de recevoir des estimations basées sur des critères spécifiques.
- **Interface Utilisateur en VBA** : Créer une interface conviviale pour la saisie des données et l'affichage des résultats.
- **Traitement des Données en Excel** : Analyser et traiter les données via Excel pour une approche robuste.

### Problématique
- Adresse la lacune de l'outil d'estimation de prix proposé par Airbnb, en offrant des prévisions plus précises et détaillées.

## 2. Utilisation et Sources des Données

### Source des Données : Inside Airbnb
- **Provenance** : Les données proviennent d'Inside Airbnb, une initiative indépendante offrant des analyses détaillées des listings Airbnb.
- **Contenu** : Informations détaillées sur les listings parisiens, y compris emplacement, fréquence de location et revenus des hôtes.
- **Fiabilité** : Données régulièrement mises à jour pour garantir leur exactitude et pertinence.

### Utilisateurs Ciblés
- Le projet est destiné aux chercheurs, décideurs politiques, journalistes et analystes de marché intéressés par le marché locatif Airbnb à Paris.

## Conclusion
Ce projet utilise de manière innovante les données d'Inside Airbnb pour améliorer les estimations de prix pour les locations Airbnb à Paris, bénéficiant ainsi aux hôtes et aux analystes du marché.

---

Pour plus d'informations ou pour accéder à la base de données, veuillez contacter les responsables du projet ou visiter [Inside Airbnb](http://insideairbnb.com/get-the-data.html).


# Projet de Prédiction des Prix de Location Airbnb à Paris

## Configuration et utilisation

### Prérequis
Il est recommandé d'utiliser un environnement virtuel Python pour gérer les dépendances de ce projet. Vous pouvez créer et activer un environnement virtuel en utilisant les commandes suivantes :

```bash
# Installation du package
pip install virtualenv

# Création et activation de l'environnement 
python3 -m venv env
source env/bin/activate

# Installation des dépendances 
pip install -r requirements.txt
```
### Structure du projet 

* `VBA` : Folder which contains the Excel file FormulaireAIRBNB.xlsm.  
* `config` : Folder which contains URL and paths to download databases.  
* `src` : Source folder. It contains two subfolders:  
        - `data_science` : Subfolder which contains the scripts to create the model.  
        - `df_manipulation` : Subfolder which contains the scripts to download the database and create dummy variables. There are one Airbnb database dated back to 2017 and           another of 2023.  
* `tests` : Folder which contains unit tests.
* `venv` : Folder which contains the virtual environment.
* `README.txt` : File which presents the organization of the project and helps for files manipulation.
* `requirements.txt` : File which lists the Python packages required to use the application.  

Additionally, a dictionary of database variables is available in the wiki : 





