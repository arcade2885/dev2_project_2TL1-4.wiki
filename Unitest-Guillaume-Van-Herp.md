# Spécifications PRE/POST des tests unitaires

## `test_fichier_question_inexistant`

**Méthode testée :** `load_data_question()`

**Signature :** `test_fichier_question_inexistant()`

**Pointeur vers le code :** [`src/tests/test_storage.py`](https://github.com/arcade2885/dev2_project_2TL1-4/blob/main/src/tests/test_storage.py)

| Entrées | Sorties |
|---|---|
| Un chemin vers un fichier JSON inexistant. | Une liste vide `[]`. |

**PRE :** Le chemin fourni ne correspond à aucun fichier existant.

**POST :** La fonction `load_data_question()` retourne une liste vide sans provoquer d'exception.

---

## `test_charger_une_question`

**Méthode testée :** `load_data_question()`

**Signature :** `test_charger_une_question()`

**Pointeur vers le code :** [`src/tests/test_storage.py`](https://github.com/arcade2885/dev2_project_2TL1-4/blob/main/src/tests/test_storage.py)

| Entrées | Sorties |
|---|---|
| Un fichier JSON temporaire contenant une question valide avec les attributs `question`, `reponse`, `points` et `difficulte`. | Une liste contenant un objet `question`. |

**PRE :** Le fichier JSON existe et respecte le format attendu par `question.from_dict()`.

**POST :** La fonction retourne une liste contenant une question dont les informations correspondent aux données enregistrées dans le fichier JSON.

---

## `test_sauvegarder_liste_vide`

**Méthode testée :** `save_data_question()`

**Signature :** `test_sauvegarder_liste_vide()`

**Pointeur vers le code :** [`src/tests/test_storage.py`](https://github.com/arcade2885/dev2_project_2TL1-4/blob/main/src/tests/test_storage.py)

| Entrées | Sorties |
|---|---|
| Une liste vide de questions et un chemin de fichier temporaire. | Un fichier JSON contenant une clé `questions` associée à une liste vide. |

**PRE :** La liste fournie est une liste Python valide pouvant être sérialisée.

**POST :** Le fichier JSON est créé et contient une structure valide avec `"questions": []`.

---

## `test_sauvegarder_question`

**Méthode testée :** `save_data_question()`

**Signature :** `test_sauvegarder_question()`

**Pointeur vers le code :** [`src/tests/test_storage.py`](https://github.com/arcade2885/dev2_project_2TL1-4/blob/main/src/tests/test_storage.py)

| Entrées | Sorties |
|---|---|
| Une liste contenant un objet `question` et un chemin de fichier temporaire. | Un fichier JSON contenant les informations de la question sauvegardée. |

**PRE :** Chaque objet de la liste possède une méthode `to_dict()` permettant sa conversion en dictionnaire JSON.

**POST :** Le fichier créé contient les données de la question et celles-ci correspondent à l'objet sauvegardé.

---

## `test_fichier_equipe_inexistant`

**Méthode testée :** `load_data_equipe()`

**Signature :** `test_fichier_equipe_inexistant()`

**Pointeur vers le code :** [`src/tests/test_storage.py`](https://github.com/arcade2885/dev2_project_2TL1-4/blob/main/src/tests/test_storage.py)

| Entrées | Sorties |
|---|---|
| Un chemin vers un fichier JSON d'équipe inexistant. | Une liste vide `[]`. |

**PRE :** Le fichier indiqué n'existe pas.

**POST :** La fonction `load_data_equipe()` retourne une liste vide sans erreur.

---

## `test_charger_une_equipe`

**Méthode testée :** `load_data_equipe()`

**Signature :** `test_charger_une_equipe()`

**Pointeur vers le code :** [`src/tests/test_storage.py`](https://github.com/arcade2885/dev2_project_2TL1-4/blob/main/src/tests/test_storage.py)

| Entrées | Sorties |
|---|---|
| Un fichier JSON temporaire contenant une équipe valide. | Une liste contenant un objet `Equipe`. |

**PRE :** Le fichier JSON contient une clé `equipes` avec une liste de dictionnaires compatibles avec `Equipe.from_dict()`.

**POST :** La fonction retourne une liste contenant une équipe dont le nom et le score correspondent aux valeurs enregistrées.