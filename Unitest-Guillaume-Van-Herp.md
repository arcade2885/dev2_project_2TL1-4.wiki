# Guillaume Van Herp

## `load_data_question`

**Signature :** `test_load_data_question(data_question = DATA_FILE_QUESTION)`

**Pointeur vers le code :** [`tests/test_load_data_question.py`](https://github.com/arcade2885/dev2_project_2TL1-4/blob/main/tests/test_load_data_question.py)

| Entrées | Sorties |
|---|---|
| `data_question` : chemin vers le fichier JSON contenant les questions. Si aucun chemin n'est fourni, utilise `DATA_FILE_QUESTION`. | Une liste d'objets `question`. Si le fichier est absent ou invalide, une liste vide est retournée. |

**PRE :**

- Le fichier JSON peut ne pas exister.
- Si le fichier existe, il doit contenir un JSON valide avec une clé `questions`.
- Chaque élément de `questions` doit être compatible avec `question.from_dict()`.

**POST :**

- Retourne une liste d'objets `question` correspondant aux données enregistrées.
- Si des questions sont chargées, le compteur d'identifiants est remis à jour avec une valeur supérieure à l'identifiant maximal.
- Si le fichier est absent ou invalide, retourne une liste vide.

---

## `save_data_question`

**Signature :** `test_save_data_question(listQuestions: list, data_question = DATA_FILE_QUESTION)`

**Pointeur vers le code :** [`tests/test_save_data_question.py`](https://github.com/arcade2885/dev2_project_2TL1-4/blob/main/tests/test_save_data_question.py)

| Entrées | Sorties |
|---|---|
| `listQuestions` : liste d'objets `question` à sauvegarder.<br>`data_question` : chemin du fichier JSON de destination. | Aucune valeur de retour (`None`). Le fichier JSON est créé ou remplacé. |

**PRE :**

- `listQuestions` est une liste Python valide.
- Chaque objet de la liste possède une méthode `to_dict()` permettant sa conversion en dictionnaire JSON.

**POST :**

- Le dossier `data` est créé s'il n'existe pas.
- Le fichier JSON contient une clé `questions` contenant les questions converties en dictionnaires.
- Les données sauvegardées peuvent être relues avec `load_data_question()`.

---

## `load_data_equipe`

**Signature :** `test_load_data_equipe(data_equipe = DATA_FILE_EQUIPE)`

**Pointeur vers le code :** [`tests/test_load_data_equipe.py`](https://github.com/arcade2885/dev2_project_2TL1-4/blob/main/tests/test_load_data_equipe.py)

| Entrées | Sorties |
|---|---|
| `data_equipe` : chemin vers le fichier JSON contenant les équipes. Si aucun chemin n'est fourni, utilise `DATA_FILE_EQUIPE`. | Une liste d'objets `Equipe`. Si le fichier est absent ou invalide, une liste vide est retournée. |

**PRE :**

- Le fichier peut ne pas encore exister.
- Si le fichier existe, il doit contenir un JSON valide avec une clé `equipes`.
- Chaque élément de la liste doit être compatible avec `Equipe.from_dict()`.

**POST :**

- Retourne une liste d'objets `Equipe` correspondant aux équipes enregistrées.
- Si la liste n'est pas vide, le compteur d'identifiants de `Equipe` est réinitialisé après le chargement.
- Si le fichier est absent, illisible ou contient un JSON invalide, retourne une liste vide.