---
creation-date: 2026-09-25
parent: "[[Dev II]]"
type: note
---
# Template — Cahier des charges

*Dans ce template, seuls les titres sont à conserver : supprimez les explications et les exemples avant d'y ajouter le contenu propre à votre projet*

*Bien que divers exemples dans différents domaines sont présentés dans ce document, l'exemple principal utilisé concerne un système de prise de rendez-vous dans un cabinet médical.*  

*Ce template a été rédigé le 27/09/2026 par V. Van den Schrieck dans sa version initiale, et corrigé/amélioré par interaction avec l'outil IA Claude Opus 5.5. (Moyen) le même jour (détection des incohérences et typos + diverses suggestions dont l'usage d'une convention d'identification)

# Informations sur le document

- **Titre :** Cahier des charges — Soirée quiz
- **Auteurs :** 2TL1-4
- Historique : dates des différentes versions, et modifications apportées à chaque version.
  14/10, GVH,  modification : titre, auteurs, 1.1, 1.2, 1.3
  15/10, GVH,  modification : 2.1, 2.2, 2.3, 2.4, 2.5
  17/10, GVH,  modification :4, 5 et 6
  18/10, GVH,  modification :3.1
- Date de validation par le client
- ...

## Conventions d'identification

Chaque élément du cahier des charges reçoit un identifiant unique. Ces identifiants permettent d'y faire référence partout : dans le document lui-même, dans les diagrammes UML, les tests, les issues GitHub et lors de la recette.

| Élément | Format | Exemple |
| --- | --- | --- |
| Règle métier | RM-xx | RM-01 |
| Donnée | D-xx | D-02 |
| Fonctionnalité | F-xx | F-03 |
| Exigence fonctionnelle | EF-xx.y (xx = numéro de la fonctionnalité) | EF-03.2 |
| Exigence non fonctionnelle | ENF-xx | ENF-04 |

# 1. Contexte

Objectif de cette section : avoir rapidement en tête les éléments et enjeux principaux permettant de comprendre le reste du document.

## 1.1. Présentation du client / de l'entreprise

- "Présentation du client".

Le café des Curieux organise tout les mardis de 20h à 22h30 une soirée quiz.

- "Présentation de son contexte métier et de ses enjeux"

Ils se présentent entre 10 à 16 équipes de 2 à 6 personnes chacune, chaque équipe note les réponses sur leurs feuilles qu'ils font passer à la serveuse qui aide à récupérer les totaux, et le gérant additions et affiche les scores. 


## 1.2. Présentation du projet

- Problématique à solutionner : quelle est la situation actuelle, et quels problèmes pose-t-elle ?

  Pour le moment, il corrige tout sur papier , additionne les scores à la main et note le classement au tableau. Le        problème étant qu'il se trompe, et que c'est long. Ne veut pas utiliser excel car pas assez intuitif.

- Présentation des parties prenantes (client, prestataires, ...).

| **Partie prenante**  | **Rôle** | 
| --- | --- |
| Gérant | Client + utilisateur principale. encode les points , afficher le score | 
| Serveuse | utilisateurs secondaire. Encoder des points ou vérifier les scores | 
| Groupe 2TL1-4 | Prestataire. Réalise l’application. |

- Présentation des grandes lignes du projet

Créé une application simple permettent au gérant d'ajouter/ enlever des équipe, de calculer les points pour les équipes et les afficher.

## 1.3. Objectifs du projet

- Ce que le projet permet concrètement de résoudre. Chaque objectif doit être mesurable.
- Plus-value de la réalisation : qu'est-ce que le client va gagner avec ce projet ? Idéalement quantifiable.
- Risques en cas de non-réalisation, alternatives possibles.
 1. Créé/ enlever des équipes.
 2. Calculer les points de chaque équipe.
 3. Afficher le résultat.
 4. Préparer les questions.
 5. Ne pas avoir deux fois le même nom d'équipe.

**Plus-value**. Ne plus faire d'erreur de calcule et rendre le tout plus rapide

**Risques en cas de non-réalisation, alternatives possibles**. Les erreur de calcule et le temps perdu reste. J'ai proposer des alternatives mais c'était soit trop complexe pour le gérant soit pas adapté pour les groupes d'habitués. 

# 2. Description générale

Objectif de cette section : donner les grandes lignes de la solution à réaliser.

## 2.1. Vue d'ensemble du produit et de son environnement

- Systèmes existants avec lesquels la solution doit cohabiter ou communiquer
- Interfaces avec ces systèmes
- ...

- Garder le format papier pour les équipes.
- Aucun système de base existant.
- Faire une application pour l'utilisation personnel du gérant/Remplacent.
- L'application fait automatiquement les calcule et la mise en forme pour pouvoir afficher les résultats.

## 2.2. Profils utilisateurs (acteurs)

Pour chaque type d'utilisateur : qui il est, ce qu'il attend du système, son niveau de familiarité avec l'informatique, ses contraintes particulières.

| Acteur | Description |
| --- | --- |
| Gérant | Acteur principal; Bas niveau en informatique; rentre le nom des équipes et leurs points.  |
| Serveuse | Acteur occasionnel; Aucun niveau en informatique; Pareil que le gérant. |
| Remplacent | Acteur occasionnel; Aucun niveau en informatique; Pareil que le gérant. |

## 2.3. Périmètre

Ce qui est inclus, et ce qui est explicitement exclu. Cet élément est important à préciser afin d'éviter les dérives de périmètre et les débordements de budget !

Les exclusions doivent avoir été validées avec le client.

**Inclus :** calcule des points, affichage score, minuteur pour les questions, masquer les réponses jusqu'au bon moment, un backup en cas de crash.

**Exclus :** il ne faut pas que le classement s'affiche trop tôt ou qu'une réponse se dévoile trop tôt.

## 2.4. Règles métier

Les règles métier sont les informations relatives au domaine du projet, qui devront être respectées par la solution.

*Exemples :*

- *RM-xx : Une période de cours dure 60 minutes.*
- *RM-xx : Un employé a droit à 25 jours de congé par an.*
- *RM-xx : Une réservation peut être annulée sans frais jusqu'à 24h à l'avance.*
- *RM-xx : Les enfants de moins de 12 ans voyagent gratuitement.*

Où placer une règle métier ?

- Si elle concerne **plusieurs fonctionnalités**, elle est décrite ici, avec un identifiant, et les exigences y font référence.
- Si elle ne concerne **qu'une seule fonctionnalité**, elle peut être décrite directement dans les exigences de cette fonctionnalité.

- **RM-01**: Une question dure entre 30s et 1min. 
- **RM-02**: Une question peut valoir 1 ou 2 point.
- **RM-03**: Le gérant peut rajouter un point pour une réponse créative/drôle.
- **RM-04**: Des question où l'on peut parier ses points existe (même en négatif), mise de 1 à 5 points et l'on gagne sa mise.
- **RM-05**: Un Joker existe pour chaque équipe.

PS: je sais pas si c'est le bonne endroit pour sa.

Une règle ne doit jamais être décrite à deux endroits.

## 2.5. Données

Cette section est le référentiel des informations gérées par le système. Chaque donnée est décrite **une seule fois** ici ; les fonctionnalités y font ensuite référence.

On décrit les informations telles que le client les voit, pas leur stockage technique : pas de tables, de types SQL ni de choix de base de données (cela relève de la conception).

Pour chaque donnée, préciser :

- son contenu (les informations qui la composent) et les règles qui s'y appliquent (unicité, champs facultatifs, formats) ;
- les volumes attendus ;
- son origine : saisie dans le système, ou reprise de données existantes (ex : un fichier Excel du client à importer) ;
- sa durée de conservation et son niveau de confidentialité ;
- les opérations permises : quel acteur, par quelle fonctionnalité. Nommez les opérations en termes métier : on *annule* une réservation, on *désactive* un compte, on *anonymise* des données personnelles... plutôt que de les « supprimer ».

*Exemple :*

> ***D-02 Rendez-vous*** *Contenu : date, heure, type de rendez-vous (voir RM-05),patient  concerné (D-01).* *Volume : environ 30 rendez-vous par jour.* *Conservation : 5 ans (obligation légale du cabinet médical).*
> 
> | *Opération* | *Acteur* | *Fonctionnalité* |
> | --- | --- | --- |
> | *Créer* | *Patient, secrétariat* | *F-01, F-04* |
> | *Consulter* | *Patient (ses rendez-vous), médecin, secrétariat* | *F-02, F-03* |
> | *Annuler* | *Patient (jusqu'à 24h avant), secrétariat* | *F-02, F-04* |
> | *Modifier* | *— (on annule puis on reprend un rendez-vous)* | *—* |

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

Une exigence est une condition **précise et vérifiable** que le système doit satisfaire. Elle répond soit à un besoin fonctionnel (ce que le système fait), soit à un autre impératif (la manière dont il fonctionne : performances, fiabilité, ...).


## 3.1. Exigences fonctionnelles

Une fonctionnalité est un service offert à un acteur. Elle est découpée en exigences, chacune précise et testable. Les fonctionnalités et exigences font référence aux règles métier et aux données par leurs identifiants.

### Vue d'ensemble

Ce tableau reprend la liste de toutes les fonctionnalités, avec les intervenants concernés par chacune d'elle

| ID     | Fonctionnalité            | Acteur(s) | Priorité        |
| ------ | ------------------------- | --------- | --------------- |
| *F-01* | *Réserver un rendez-vous* | *Patient* | *Indispensable* |
| *F-02* | *...*                     | *...*     | *...*           |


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


### Minimum Viable Product

Le Minimum Viable Product est la première itération du projet : elle doit contenir le minimum de fonctionnalités possibles permettant d'offrir une plus-value au client.  
Ce MVP doit permettre une première démo rapide au client et/ou aux utilisateurs afin de tester si le projet part dans la bonne direction.  Il s'agit en quelque sorte d'un prototype.  

Pour définir le MVP : Listez la ou les fonctionnalités (ID et descriptif court) qui vous paraissent les plus prioritaires en terme de "business value", tout en constituant un produit cohérent bien que minimal.  Justifiez ce choix.  

### F-01 — Nom de la fonctionnalité

**Acteur(s) :** *...* 

**Priorité :** *indispensable / souhaitable / optionnelle*

#### Description

*Exemple : le patient doit pouvoir réserver un rendez-vous, en indiquant le jour et l'heure sélectionnés et en indiquant la raison de ce rendez-vous parmi une liste (première consultation, suivi post-opératoire, consultation de contrôle : voir RM-05). Il doit également indiquer son nom et son adresse e-mail.*

#### Exigences

- *EF-01.1 Le système affiche au patient les créneaux disponibles.*
- *EF-01.2 Le système ne permet pas la réservation moins de deux heures avant le rendez-vous (RM-06).*
- *EF-01.3 Un patient ne peut avoir qu'un seul rendez-vous à venir (RM-07).*
- *EF-01.4 Le patient doit sélectionner un type de rendez-vous pour pouvoir valider la réservation.*
- *EF-01.5 Le patient doit indiquer son nom et son adresse e-mail.*
- *...*

#### Critères d'acceptation

Les critères d'acceptation décrivent comment on vérifiera que les exigences sont satisfaites. Ils serviront lors de la vérification du projet par le client (phase de recette). Chaque critère décrit une situation concrète et le résultat attendu.

**Au minimum un critère par exigence des fonctionnalités indispensables.** Pensez aux cas limites : que se passe-t-il exactement à la frontière d'une règle ?

- *EF-01.2 : L'utilisateur souhaite prendre rendez-vous en urgence, pour le jour même. Il est 10h00. Deux créneaux sont libres : un à 11h00 et un à 17h00. Seul le créneau de 17h00 est réservable par l'utilisateur.*
- *EF-01.3 : Un patient qui a déjà un rendez-vous à venir tente d'en réserver un second : la réservation est refusée, avec un message qui lui indique son rendez-vous existant.*
- *...*

#### Données impliquées

Indique les données du référentiel (section 2.5) utilisées par la fonctionnalité, et l'opération effectuée.

*Exemple : la fonctionnalité F-01 *
- *consulte l'agenda du médecin (D-03) : rendez-vous déjà encodés et indisponibilités ;*
- *crée un rendez-vous (D-02) ;*
- *crée ou met à jour la fiche patient (D-01) : nom et adresse e-mail.*

#### Maquettes

Éventuellement, maquettes des écrans d'encodage ou d'affichage. Elles illustrent le besoin ; elles n'imposent pas le design final, sauf accord explicite du client.

### F-02 — Nom de la fonctionnalité

**Acteur(s) :** **Priorité :**

#### Description

#### Exigences

#### Critères d'acceptation

#### Données impliquées

#### Maquettes

## 3.2. Exigences non fonctionnelles

Les exigences non fonctionnelles précisent la manière dont le système doit fonctionner, en termes de critères de qualité et de performances, indépendamment des fonctionnalités métier. Aspects couverts : sécurité, performance, disponibilité, maintenabilité, ergonomie, accessibilité, compatibilité...

Les exigences non fonctionnelles doivent être précises et vérifiables. Leur formulation doit être non ambiguë et mesurable.

*Exemples d'exigences non fonctionnelles claires :*

- *ENF-xx Le système doit avoir un SLA de 99 % (être disponible 99 % du temps).*
- *ENF-xx Toutes les fonctionnalités du MVP doivent être utilisables avec un lecteur d'écran (utilisateurs non-voyants).*
- *ENF-xx La page d'accueil doit être chargée en moins d'une seconde pour 99 % des requêtes.*
- *ENF-xx Le système doit tourner sur une machine disposant de 2 Go de mémoire vive.*

*Exemples d'exigences non fonctionnelles floues :*

- *ENF-xx Le système doit être rapide et fiable.*
- *ENF-xxLe système doit tourner sur les navigateurs modernes.*

Les exigences non fonctionnelles doivent également pouvoir être vérifiées. Pour chacune, indiquez comment.  Par exemple : 

| ID | Exigence | Vérification |
| --- | --- | --- |
| *ENF-03* | *Page d'accueil chargée en moins d'une seconde* | *Mesure du temps de chargement sur 100 requêtes, avec la connexion du client* |

# 4. Contraintes

Indiquez ici les éléments qui sont imposés dans le projet : des contraintes internes ou externes qui limitent ou imposent des choix techniques (ex : choix d'un langage de programmation, intégration à une base de données existante), ou qui auront un impact sur le déroulement du projet (ex : délai, contraintes de confidentialité, ...). Les contraintes peuvent également être réglementaires ou législatives (ex : RGPD, documentation aux normes ISO en vigueur, ...).

Attention : une technologie ne figure ici que si elle est **réellement imposée** par le client ou par l'environnement. Sinon, c'est un choix de conception, qui n'a pas sa place dans le cahier des charges.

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

Ce qui sera remis au client : application, code source, documentation utilisateur, package installable, ...

l'application directement, il comprendra rien au code source, la doc n'est pas nécessaire non plus car l'appli devra déjà être assez clair.

## 6.2. Échéances

Les différentes échéances intermédiaires et finales du projet, sous forme d'un calendrier ou d'un diagramme de type Gantt.

¯\_(ツ)_/¯

## 6.3. Retours vers le client

Les moments prévus pour les démos et les échanges avec le client afin d'obtenir son feedback.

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

Maquettes détaillées, exemples de données, schémas, comptes rendus ou transcripts des échanges avec le client, ...