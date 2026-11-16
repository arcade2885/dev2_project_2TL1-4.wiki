# **Spécifications Noah**
_Note concernant l’usage de l’IA : Ce texte a été écrit à la main et corrigé par l’IA Claude Sonnet 5_


## **activer_joker**
**Signature :** activer_joker(equipe, question, participation)

**Vers le code:** `src/joker.py` – Ligne 2(https://github.com/arcade2885/dev2_project_2TL1-4/blob/main/src/joker.py#L2)

**Entrées :**
- **Equipes** l'équipe qui joue son joker
- **Question** la question en cours
- **participations** la participation de l'équipe à cette question

**Retour :** 
- **string ** message qui valide l'acceptation du joker ou son refus

**PRE** : equipe , question sont des objets valides et participation concerne l'équipe et la question 

**POST** : Si joker déjà utilisé, si la question est affichée ou si elle est pariable rien ne change et la fonction renvoie le message de refus qui correspond à la raison du refus. Sinon le joker est activé et marqué comme utilisé et donc la fonction renvoie **"joker accepté et actif"**


## **utiliser_joker**
**Signature :** utiliser_joker(equipes, question, participations)

**Vers le code:** `src/joker.py` – Ligne 2(https://github.com/arcade2885/dev2_project_2TL1-4/blob/main/src/joker.py#L15)

**Entrées :**
- **Equipes** liste d'objets Equipe
- **Question** la question en cours
- **participations** liste des participations à cette question

**Retour :** 
- **Aucune valeur de retour : none**  les messages sont affichés dans la console

**PRE** : participation contient une participation par équipe dans le même ordre que equipes. L'utilisateur tape un nombre quand on lui demande le numéro de l'équipe 

**POST** : Quand l'utilisateur répond **oui**, il peut choisir une équipe pour pouvoir activer le joker pour cette équipe. Si le numéro de l'équipe choisi est invalide cela génère un message d'erreur et rien ne change

## **afficher_classement**
**Signature :** afficher_classement(equipes)

**Vers le code:** `src/joker.py` – Ligne 2(https://github.com/arcade2885/dev2_project_2TL1-4/blob/main/src/classement.py#L1)

**Entrées :**
- **equipes**  liste d'objets Equipe

**Retour :**
- **string** message qui montre le classement

**PRE** : chaque équipe de la liste possède un **nom **et un


