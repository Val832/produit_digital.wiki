# Guide de Normes de Codage Python

## Style de Codage

Nous suivons les conventions [PEP 8](https://www.python.org/dev/peps/pep-0008/). PEP 8 est un guide de style pour le code Python qui couvre des aspects tels que la mise en forme du code, les conventions de nommage et bien plus.

Nous utiliserons pylint comme indicateur, les codes devront avoir une note minimale de 7. 

Pylint donne une note à votre code sur une échelle de 10, et affiche une liste de messages d'avertissement et d'erreur
Erreurs (E) : Problèmes qui peuvent empêcher votre code de s'exécuter correctement.
Avertissements (W) : Problèmes potentiels qui peuvent conduire à des bugs.
Refactorisations (R) : Suggestions pour améliorer la structure et la lisibilité du code.
Conventions (C) : Violations mineures des conventions de codage.

**Exemple d'utilisation et d'output**
```
(venv) valentinnaud@MacBook-Pro-de-Valentin produit_digital % cd src/df_manipulation
(venv) valentinnaud@MacBook-Pro-de-Valentin df_manipulation % pylint df_tools.py
```
```
df_tools.py:1:19: C0303: Trailing whitespace (trailing-whitespace)
df_tools.py:47:0: C0301: Line too long (103/100) (line-too-long)
df_tools.py:80:0: C0301: Line too long (101/100) (line-too-long)
df_tools.py:81:67: C0303: Trailing whitespace (trailing-whitespace)
df_tools.py:127:57: C0303: Trailing whitespace (trailing-whitespace)
df_tools.py:128:49: C0303: Trailing whitespace (trailing-whitespace)
df_tools.py:130:0: C0303: Trailing whitespace (trailing-whitespace)
df_tools.py:131:49: C0303: Trailing whitespace (trailing-whitespace)
df_tools.py:1:0: C0114: Missing module docstring (missing-module-docstring)
df_tools.py:2:0: C0411: standard import "import re" should be placed before "import pandas as pd" (wrong-import-order)
df_tools.py:3:0: C0411: standard import "from collections import defaultdict" should be placed before "import pandas as pd" (wrong-import-order)
df_tools.py:4:0: C0411: standard import "import ast" should be placed before "import pandas as pd" (wrong-import-order)

-----------------------------------
Your code has been rated at 7.27/10
```

## Conventions de Nommage en Python

### Nom des Fichiers de Données

- La base de données principale pour ce projet doit être nommée `rbnb.csv`.
- Si une nouvelle base de données est créée avec des spécifications différentes, elle doit être nommée `rbnb_new_specifications.csv`.

### Conventions de Nommage des Variables

- **Noms des Variables** : Utilisez toujours des noms explicites pour les variables, même si cela entraîne des noms longs. Les noms doivent clairement refléter ce que la variable représente ou stocke.

### Utilisation de Chemins Relatifs

- Pour référencer des fichiers ou des dossiers dans le code, utilisez toujours des chemins relatifs plutôt que des chemins absolus. Cela assure que le code reste portable et fonctionnel sur différentes machines.

### Structure du Code

- **Fonctions** : Toutes les fonctions doivent être placées en dehors des fichiers exécutables. Utilisez un fichier nommé `un_nom_tools.py` (où `un_nom` est à remplacer par le nom approprié) pour stocker ces fonctions.
- **Tests** : Les tests unitaires doivent être écrits et placés dans un fichier `test` situé à la racine du projet.
- **Essentialité des Fonctions** : Toute fonction considérée comme essentielle doit être accompagnée de tests unitaires pour vérifier son bon fonctionnement.


### Objets, Fonctions et Variables

- **Noms de Fonctions et Variables** : Utilisez des noms descriptifs et en minuscules. Pour les noms composés, séparez les mots par des underscores (`_`). Par exemple : `calculer_somme`, `nom_utilisateur`.
- **Noms d'Objets** : Suivez les mêmes règles que pour les fonctions et variables. Par exemple, un objet de type `Voiture` pourrait s'appeler `ma_voiture`.

### Classes

- **Noms de Classes** : Utilisez le style CapWords (chaque mot commence par une majuscule, sans underscores). Par exemple : `ClasseUtilisateur`, `DonneesVoiture`.

### Constantes

- **Noms de Constantes** : Écrivez les noms des constantes en majuscules, avec des underscores séparant les mots. Par exemple : `TAUX_TVA`, `MAX_UTILISATEURS`.

### Exemples

```python
# Bonnes pratiques pour les noms de variables et de fonctions
def calculer_distance(point_a, point_b):
    pass

utilisateur_actuel = "John Doe"

# Bonnes pratiques pour les noms de classes
class GestionnaireDeVoitures:
    pass

# Bonnes pratiques pour les noms de constantes
MAX_CLIENTS = 100
URL_API = "https://api.exemple.com"
```

## Points Clés à Suivre

- **Indentation** : Utilisez 4 espaces pour l'indentation.
- **Longueur de ligne** : Limitez toutes les lignes à un maximum de 100 caractères.
- **Importations** : Les importations doivent être regroupées dans l'ordre suivant : bibliothèques standard, bibliothèques tierces, 
importations locales.
```python
import os
import sys

import numpy as np
import pandas as pd
import requests

from .local_module import local_class
from .utils import utility_function
```
- **Espacements** : Utilisez des espaces autour des opérateurs et après les virgules.
```python
# Correct
result = a + b
my_list = [1, 2, 3, 4]

# Incorrect
result=a+b
my_list = [1,2,3,4]
```

## Documentation du Code

### Docstrings

Les fonctions en Python doivent être documentées avec des docstrings pour expliquer ce qu'elles font. Un docstring est une chaîne de caractères multiligne utilisée pour documenter un module, une classe, une méthode ou une fonction.

#### Exemple de Docstring

```python
def add(a, b):
    """
    Add two numbers and return the result.

    Parameters:
    a (int): The first number.
    b (int): The second number.

    Returns:
    int: The sum of the two numbers.
    """
    return a + b
