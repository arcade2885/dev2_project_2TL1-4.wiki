# Cahier des charges

# 1. Contexte
## 1.1. Présentation du client

- "Présentation du client".

Le café des Curieux organise tout les mardis de 20h à 22h30 une soirée quiz.

- "Présentation de son contexte métier et de ses enjeux"

Ils se présentent entre 10 à 16 équipes de 2 à 6 personnes chacune, chaque équipe note les réponses sur leurs feuilles qu'ils font passer à la serveuse qui aide à récupérer les totaux, et le gérant additions et affiche les scores. 


## 1.2. Présentation du projet
Pour le moment, il corrige tout sur papier , additionne les scores à la main et note le classement au tableau. Le 
problème étant qu'il se trompe, et que c'est long. Ne veut pas utiliser excel car pas assez intuitif.

- Présentation des parties prenantes (client, prestataires, ...).

| **Partie prenante**  | **Rôle** | 
| --- | --- |
| Gérant | Client + utilisateur principale. encode les points , afficher le score | 
| Serveuse | utilisateurs secondaire. Encoder des points ou vérifier les scores | 
| Groupe 2TL1-4 | Prestataire. Réalise l’application. |

- Présentation des grandes lignes du projet

Créé une application simple permettent au gérant d'ajouter/ enlever des équipe, de calculer les points pour les équipes et les afficher.

## 1.3. Objectifs du projet

 1. Créé/ enlever des équipes.
 2. Calculer les points de chaque équipe.
 3. Afficher le résultat.
 4. Préparer les questions.
 5. Ne pas avoir deux fois le même nom d'équipe.

**Plus-value**. Ne plus faire d'erreur de calcule et rendre le tout plus rapide

**Risques en cas de non-réalisation, alternatives possibles**. Les erreur de calcule et le temps perdu reste. J'ai proposer des alternatives mais c'était soit trop complexe pour le gérant soit pas adapté pour les groupes d'habitués. 

# 2. Description générale

## 2.1. Vue d'ensemble du produit et de son environnement

- Garder le format papier pour les équipes.
- Aucun système de base existant.
- Faire une application pour l'utilisation personnel du gérant/Remplacent.
- L'application fait automatiquement les calcule et la mise en forme pour pouvoir afficher les résultats.

## 2.2. Profils utilisateurs (acteurs)

| Acteur | Description |
| --- | --- |
| Gérant | Acteur principal; Bas niveau en informatique; rentre le nom des équipes et leurs points.  |
| Serveuse | Acteur occasionnel; Aucun niveau en informatique; Pareil que le gérant. |
| Remplacent | Acteur occasionnel; Aucun niveau en informatique; Pareil que le gérant. |

## 2.3. Périmètre

**Inclus :** calcule des points, affichage score, minuteur pour les questions, masquer les réponses jusqu'au bon moment, un backup en cas de crash.

**Exclus :** il ne faut pas que le classement s'affiche trop tôt ou qu'une réponse se dévoile trop tôt.

## 2.4. Règles métier

- **RM-01**: Une question dure entre 30s et 1min. 
- **RM-02**: Une question peut valoir 1 ou 2 point.
- **RM-03**: Le gérant peut rajouter un point pour une réponse créative/drôle.
- **RM-04**: Des question où l'on peut parier ses points existe (même en négatif), mise de 1 à 5 points et l'on gagne sa mise.
- **RM-05**: Un Joker existe pour chaque équipe.

PS: je sais pas si c'est le bonne endroit pour sa.

Une règle ne doit jamais être décrite à deux endroits.

## 2.5. Données

***D-01 Gérer les équipes***

| *Opération* | *Acteur* | *Fonctionnalité* |
| --- | --- | --- |
| Créer une équipe | Gérant, Remplacent | F-01 |
| Supprimer une équipe | Gérant, Remplacent | F-02 |
| Modifier le nom d'une équipe | Gérant, Remplacent | F-03 |

***D-02 Gérer les scores***

| *Opération* | *Acteur* | *Fonctionnalité* |
| --- | --- | --- |
| Gérer les points | Gérant, Serveuse, Remplacent | F-04 |
| Gérer les paries | Gérant, Remplacent | F-05 |
| Activer le joker pour une équipe | Gérant, Serveuse, Remplacent | F-06 |

***D-03 Gérer les Questions***

| *Opération* | *Acteur* | *Fonctionnalité* |
| --- | --- | --- |
| Sélectionner une question | Gérant, Remplacent | F-07 |
| Crée une question | Gérant | F-08 |
| Classer les questions par difficulté/catégorie | Gérant, Serveuse, Remplacent | F-09 |

***D-03 Gérer l'affichage***

| *Opération* | *Acteur* | *Fonctionnalité* |
| --- | --- | --- |
| Montré le classement | Gérant, Remplacent | F-10 |
| Afficher une question | Gérant | F-11 |
| Afficher/masqué la réponse | Gérant | F-12 |


# 3. Exigences

## 3.1. Exigences fonctionnelles
## Vue d'ensemble


| ID     | Fonctionnalité            | Acteur(s) | Priorité        |
| ------ | ------------------------- | --------- | --------------- |
| F-01 | créer les équipes | Gérant | Indispensable |
| F-04 | calculer les points          | Gérant     | Indispensable|
| F-06 | Activer le joker pour une équipe          | Gérant    | Indispensable|
| F-10 | afficher le classement sur le projecteur         | Gérant     | Indispensable|
| F-11 | Afficher une question         | Gérant    | Indispensable|
| F-12 | Afficher/masqué la réponse         | Gérant    | Indispensable|
| F-02 | Supprimer une équipe         | Gérant    | souhaitable          |
| F-05 | Gérer les paries          | Gérant    | souhaitable           |
| F-07 | Sélectionner une question          | Gérant    | souhaitable           |
| F-03 | Modifier le nom d'une équipe          | Gérant    | optionnelle           |
| F-06 | Activer le joker pour une équipe          | Gérant    | optionnelle           |
| F-08 | Crée une question          | Gérant    | optionnelle           |
| F-09 | Classer les questions par difficulté/catégorie       | Gérant    | optionnelle           |

Priorités : **indispensable**, **souhaitable**, **optionnelle** (si le temps le permet).


## 3.2. Exigences non fonctionnelles



# 4. Contraintes

- l'appli n'est pas fait pour être utiliser par les groupes de joueur.
- Les questions sont dans une arborescence Quiz -> Musique, Ciné, etc
- Pour la difficulté des questions soit c'est mis en fin de question entre parenthèse soit il faut deviner
- Le joker utilisable qu'une fois par soirée pour doublé les points de la question sauf le parie, et il faut l'activer avant que la question soit afficher

# 5. Budget

Quel est le budget (éventuellement en heures de travail) prévu pour ce projet ?

Il ne veut pas payer des étudients dans le besoin, on fait déjà un project pour nos études, on devrait être content.
Il n'y pensera que si on fait un programme de la NASA.

# 6. Livrables et planning

## 6.1. Livrables

l'application directement, il comprendra rien au code source, la doc n'est pas nécessaire non plus car l'appli devra déjà être assez clair.

## 6.2. Échéances


¯\_(ツ)_/¯

## 6.3. Retours vers le client

à chaque fonctionnalité fini, une démo devra être possible.

# 7. Validation du projet

Sur quelles bases le client acceptera-t-il la livraison ?

- Qui effectue la validation (recette), et à quel(s) moment(s) (MVP, versions intermédiaires, version finale) ?
- Sur quelle base : (ex : les critères d'acceptation de la section 3, ou une version plus complète définie dans un autre document annexe, ou ...) 
- Comment les anomalies sont-elles signalées et suivies ? Elles doivent citer l'identifiant de l'exigence concernée (ex : EF-01.3).

# 8. Maintenance *(optionnel)*

Qui corrige les anomalies après la livraison, et pendant combien de temps ? Comment le client demande-t-il des évolutions ? Comment cela est-il facturé? 

# 9. Questions ouvertes

Les points qui ne sont pas encore tranchés et qui doivent être clarifiés avec le client. Pour chaque question : à qui la poser, et quelles parties du document seront impactées par la réponse.

Mieux vaut une question ouverte clairement identifiée qu'une supposition présentée comme une exigence.

# 10. Glossaire

Les termes métier et les abréviations utilisés dans le document, avec leur définition.

# Annexes

[diagramme_de_classe.drawio](https://github.com/user-attachments/files/34279932/diagramme_de_classe.drawio)

<img width="913" height="784" alt="image" src="https://github.com/user-attachments/assets/627310ff-d734-49f0-b479-759a60c59861" />