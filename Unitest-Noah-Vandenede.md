# Créer une question

**Signature :** `def creer_question_test(self):`

**Code :** https://github.com/arcade2885/dev2_project_2TL1-4/blob/main/tests/test_question.py#L9-L15

**Entrées :**
- "Capitale de l'Australie ?"
- "Canberra"
- 2

**Sortie :** Question créée avec le texte "Capitale de l'Australie ?", la réponse "Canberra" et 2 points.

**PRE :** Le texte et la réponse sont des chaînes de caractères. Les points sont un entier.

**POST :** Renvoie un nouvel objet question avec un nouvel ID et les valeurs données.

---

# Difficulté par défaut

**Signature :** `def dificulter_a_vide_test(self):`

**Code :** https://github.com/arcade2885/dev2_project_2TL1-4/blob/main/tests/test_question.py#L19-L22

**Entrées :**
- "Capitale de l'Australie ?"
- "Canberra"
- 2

**Sortie :** Question créée avec une difficulté vide "".

**PRE :** Aucune difficulté n'est mise.

**POST :** L'attribut difficulté par défaut vaut "".

---

# Modifier les points

**Signature :** `changer_les_point_test(self):`

**Code :** https://github.com/arcade2885/dev2_project_2TL1-4/blob/main/tests/test_question.py#L25-L30

**Entrées :**
- Question à 2 points
- Nouvelle valeur : 3

**Sortie :** Points mis à jour à 3.

**PRE :** Les points sont un entier.

**POST :** L'attribut points de la question prend la nouvelle valeur.

---

Usage de l'ia : Mise en page et correction des fautes d'orthographe avec ChatGPT.



