Créer une question 

signature :  def creer_question_test(self):

code : https://github.com/arcade2885/dev2_project_2TL1-4/blob/main/tests/test_question.py#L9-L15

Entrées : "Capitale de l'Australie ?", "Canberra", 2

Sortie : Question créée avec le texte "Capitale de l'Australie ?", la réponse "Canberra" et 2 points

PRE : sont des chaînes de caractères points est un entier.

POST : renvoie un nouvel objet question avec un nouvel ID et les valeurs donnée


Difficulté par défaut

signature :  def dificulter_a_vide_test(self):

code : https://github.com/arcade2885/dev2_project_2TL1-4/blob/main/tests/test_question.py#L19-L22

Entrées  : "Capitale de l'Australie ?", "Canberra", 2, 

Sortie  : Question créée avec une difficulté vide ""

PRE : aucune difficulté n'est mises

POST : l'attribut difficulte par défaut vaut "" 


Modifier les points

signature : changer_les_point_test(self):

code : https://github.com/arcade2885/dev2_project_2TL1-4/blob/main/tests/test_question.py#L25-L30

Entrées  : Question à 2 points, nouvelle valeur 3

Sortie  : Points mis à jour à 3

PRE : Points est un entier

POST : L'attribut points de la question prend la nouvelle valeur

