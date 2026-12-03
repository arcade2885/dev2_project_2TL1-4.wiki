# Nom Étudiant

## `load_data_question`

**Signature :** `load_data_question(data_question = DATA_FILE_QUESTION)`

**Pointeur vers le code :** [`src/storage.py`, ligne XX](https://github.com/arcade2885/dev2_project_2TL1-4/blob/main/src/storage.py#LXX)

| Entrées | Sorties |
|---|---|
| `data_question` : chemin vers le fichier JSON contenant les questions. Si aucun chemin n'est fourni, utilise `DATA_FILE_QUESTION`. | Une liste d'objets `question`. Si le fichier est absent ou invalide, une liste vide est retournée. |

**PRE :**

- Le fichier JSON existe éventuellement.
- Si le fichier existe, il contient une structure JSON valide avec une clé `questions`.
- Chaque élément de `questions` doit être compatible avec `question.from_dict()`.

**POST :**

- Retourne une liste d'objets `question` correspondant aux données enregistrées.
- Si des questions sont chargées, le compteur d'identifiants est remis à jour avec un identifiant supérieur au maximum existant.
- Si le fichier n'existe pas ou contient un JSON invalide, retourne une liste vide.

---

## `save_data_question`

**Signature :** `save_data_question(listQuestions: list, data_question = DATA_FILE_QUESTION)`

**Pointeur vers le code :** [`src/storage.py`, ligne XX](https://github.com/arcade2885/dev2_project_2TL1-4/blob/main/src/storage.py#LXX)

| Entrées | Sorties |
|---|---|
| `listQuestions` : liste contenant des objets `question`.<br>`data_question` : chemin du fichier JSON de sauvegarde. | Aucune valeur de retour (`None`). Le fichier JSON est créé ou remplacé. |

**PRE :**

- `listQuestions` est une liste Python valide.
- Chaque élément de la liste possède une méthode `to_dict()` permettant sa conversion en dictionnaire JSON.

**POST :**

- Le dossier contenant les données est créé s'il n'existe pas.
- Le fichier JSON contient une clé `questions` contenant les questions converties en dictionnaires.
- Les données sauvegardées peuvent être relues avec `load_data_question()`.

---

## `load_data_equipe`

**Signature :** `load_data_equipe(data_equipe = DATA_FILE_EQUIPE)`

**Pointeur vers le code :** [`src/storage.py`, ligne XX](https://github.com/arcade2885/dev2_project_2TL1-4/blob/main/src/storage.py#LXX)

| Entrées | Sorties |
|---|---|
| `data_equipe` : chemin vers le fichier JSON contenant les équipes. Si aucun chemin n'est fourni, utilise `DATA_FILE_EQUIPE`. | Une liste d'objets `Equipe`. Si le fichier est absent ou invalide, une liste vide est retournée. |

**PRE :**

- Le fichier peut ne pas exister.
- Si le fichier existe, il contient un JSON valide avec une clé `equipes`.
- Chaque élément de cette liste doit être compatible avec `Equipe.from_dict()`.

**POST :**

- Retourne une liste d'objets `Equipe correspondant aux données enregistrées.
- Si des équipes existent, le compteur d'identifiants est réinitialisé après le chargement.
- Si le fichier est absent, illisible ou invalide, retourne une liste vide.