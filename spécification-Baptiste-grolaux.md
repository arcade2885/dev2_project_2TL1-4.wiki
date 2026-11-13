# Spécifications PRE/POST

## `load_data`

**Signature :** `load_data()`

**Pointeur vers le code :** [`src/storage.py`, ligne 10](https://github.com/arcade2885/dev2_project_2TL1-4/blob/main/src/storage.py#L10)

| Entrées | Sorties |
|---|---|
| Aucune entrée explicite. La fonction lit le fichier défini par `DATA_FILE`. | Une liste d’objets `Equipe` lorsque le fichier contient des données valides. |

**PRE :** Si le fichier existe, il contient un JSON valide avec une clé `equipes`, dont la valeur est une liste de dictionnaires acceptés par `Equipe.from_dict`.

**POST :** Renvoie une liste d’objets `Equipe` correspondant aux équipes enregistrées. Si la liste n’est pas vide, le compteur d’identifiants de `Equipe` est réinitialisé à une valeur supérieure à l’identifiant maximal chargé.

## `save_data`

**Signature :** `save_data(listEquipes: list)`

**Pointeur vers le code :** [`src/storage.py`, ligne 40](https://github.com/arcade2885/dev2_project_2TL1-4/blob/main/src/storage.py#L40)

| Entrées | Sorties |
|---|---|
| `listEquipes` : liste d’objets `Equipe`. | Aucune valeur de retour (`None`). Le fichier JSON est créé ou remplacé. |

**PRE :** Chaque élément de `listEquipes` possède une méthode `to_dict()` qui renvoie des données sérialisables en JSON.

**POST :** Le dossier de données existe et le fichier contient un objet JSON avec une clé `equipes`, associée aux dictionnaires produits par `to_dict()`. Les erreurs d’écriture ou de sérialisation sont propagées à l’appelant.

## `add_points`

**Signature :** `add_points(jocker)`

**Pointeur vers le code :** [`src/main.py`, ligne 73](https://github.com/arcade2885/dev2_project_2TL1-4/blob/main/src/main.py#L73)

| Entrées | Sorties |
|---|---|
| `jocker` : indique si le joker est actif. La fonction demande aussi à l’utilisateur l’identifiant d’une équipe. | Aucune valeur de retour (`None`). Le score de l’équipe choisie peut être modifié et sauvegardé. |

**PRE :** `mes_equipes` contient des objets équipe avec un identifiant et une méthode `ajouterPoints`. Pour garantir l’ajout de points, l’utilisateur saisit un identifiant numérique correspondant à une équipe.

**POST :** Si l’identifiant correspond à une équipe, son score augmente de 1 point, ou de 2 points si `jocker` est vrai, puis les équipes sont sauvegardées. Si aucun identifiant ne correspond, aucun score n’est modifié. Une saisie non numérique provoque une `ValueError`.