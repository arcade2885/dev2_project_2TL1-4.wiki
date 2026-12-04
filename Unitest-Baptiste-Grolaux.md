# Méthodes d’équipe

## 1. Créer une équipe

**Signature :** `def __init__(self, nom:str, scoreTotal=0, jokerUtilise=False, equipe_id=None)`

**Code :** [Equipe.__init__](https://github.com/arcade2885/dev2_project_2TL1-4/blob/main/src/equipe.py#L8-L12) · [Test](https://github.com/arcade2885/dev2_project_2TL1-4/blob/main/tests/test_equipe.py#L10-L14)

| Entrées | Sortie |
|---|---|
| `"A", 0, False, None` | Équipe créée avec le prochain ID (ex. `1`), le nom `"A"`, un score de `0` et sans joker utilisé. |

**PRE :** le compteur d’ID est disponible si aucun ID n’est fourni.  
**POST :** l’équipe est créée avec les valeurs fournies ou par défaut.

## 2. Ajouter des points

**Signature :** `def ajouterPoints(self, points=1)`

**Code :** [Equipe.ajouterPoints](https://github.com/arcade2885/dev2_project_2TL1-4/blob/main/src/equipe.py#L13-L14) · [Test](https://github.com/arcade2885/dev2_project_2TL1-4/blob/main/tests/test_equipe.py#L16-L21)

| Entrées | Sortie |
|---|---|
| Score `0`, ajout de `3` points | Score mis à jour à `3`. |

**PRE :** le score et les points peuvent être additionnés.  
**POST :** le score augmente du nombre de points indiqué (par défaut `1`).

## 3. Retirer des points

**Signature :** `def retirerPoints(self, points=1)`

**Code :** [Equipe.retirerPoints](https://github.com/arcade2885/dev2_project_2TL1-4/blob/main/src/equipe.py#L15-L16) · [Test](https://github.com/arcade2885/dev2_project_2TL1-4/blob/main/tests/test_equipe.py#L23-L29)

| Entrées | Sortie |
|---|---|
| Score `3`, retrait de `2` points | Score mis à jour à `1`. |

**PRE :** le score et les points peuvent être soustraits.  
**POST :** le score diminue du nombre de points indiqué (par défaut `1`); il peut devenir négatif.
