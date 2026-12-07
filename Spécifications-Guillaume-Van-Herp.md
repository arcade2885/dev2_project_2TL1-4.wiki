# Spécifications PRE/POST

## `ajouter_question`

**Signature :** `ajouter_question()`

**Pointeur vers le code :** [`src/main.py`, ligne 127](https://github.com/arcade2885/dev2_project_2TL1-4/blob/main/src/main.py#L127)

| **Entrées** | **Sorties** |
| ------------ | ----------- |
| Aucune entrée explicite. La fonction demande à l'utilisateur le texte de la question, la réponse, le nombre de points et éventuellement une difficulté. | Aucune valeur de retour (`None`). Une nouvelle question est ajoutée à `mes_questions` puis sauvegardée dans le fichier JSON. |

**PRE :** L'utilisateur saisit un nombre entier valide pour le nombre de points. `mes_questions` est une liste pouvant recevoir un objet créé par `CreerQuestion`.

**POST :** Une nouvelle question est créée avec les informations saisies, ajoutée à `mes_questions`, puis enregistrée dans le fichier `question.json` grâce à `save_data_question()`.

---

## `afficherQuestion`

**Signature :** `afficherQuestion(listeQuestion)`

**Pointeur vers le code :** [`src/main.py`, ligne 175](https://github.com/arcade2885/dev2_project_2TL1-4/blob/main/src/main.py#L175)

| **Entrées** | **Sorties** |
| ------------ | ----------- |
| `listeQuestion` : liste contenant des objets `question`. | Un entier correspondant au numéro de la question choisie. |

**PRE :** `listeQuestion` contient au moins trois questions. L'utilisateur saisit un entier compris entre 1 et 3.

**POST :** La question correspondant au numéro choisi est affichée à l'écran et son numéro est renvoyé.

---

## `afficherReponse`

**Signature :** `afficherReponse(choix1, listeQuestion)`

**Pointeur vers le code :** [`src/main.py`, ligne 193](https://github.com/arcade2885/dev2_project_2TL1-4/blob/main/src/main.py#L193)

| **Entrées** | **Sorties** |
| ------------ | ----------- |
| `choix1` : numéro de la question sélectionnée.<br>`listeQuestion` : liste contenant les questions et leurs réponses. | Aucune valeur de retour (`None`). La réponse peut être affichée selon le choix de l'utilisateur. |

**PRE :** `choix1` correspond à une question existante dans `listeQuestion`. La liste contient autant de réponses que de questions.

**POST :** Si l'utilisateur répond **"oui"**, la réponse associée à la question est affichée. Si l'utilisateur répond **"Quitter"**, la fonction se termine. Dans les autres cas, un message d'erreur est affiché et la question est reposée.