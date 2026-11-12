Source : https://www.instagram.com/benoit.ferrere/reel/DerF8-cthM_/

---
type: transcript
title: "10-benoit-ferrere-DerF8-cthM_"
source_url: "fichier local: 10-benoit-ferrere-DerF8-cthM_.m4a"
chaine: "(fichier local)"
duree: 2m46s
publie: inconnu
capture: 2026-11-10
methode: whisper (whisper-large-v3-turbo)
mots: 716
tags: [ecom, raw, transcript]
---

# 10-benoit-ferrere-DerF8-cthM_

> Transcript brut — couche `raw/`, **immuable** (cf [[CLAUDE.md]] § INTELLIGENCE).
> Source : fichier local: 10-benoit-ferrere-DerF8-cthM_.m4a · (fichier local) · 2m46s · methode : whisper (whisper-large-v3-turbo)
> Citation dans le wiki : `(source: [[2026-11-10-10-benoit-ferrere-DerF8-cthM_]] @HH:MM:SS)`
> Ingestion : `/ingest-video` ou [[_Ressources/Recette transcription vidéo]] § 3.

---

**[00:00:00]** Rag versus graphrag, quelles sont les différences et surtout quand est-ce que le graphe devient plus intéressant ? Donc pour comprendre, dans un rag classique, tu découpes tes documents en chunks, c'est-à-dire en passages, tu crées des embeddings, des vecteurs, puis tu recherches ces passages pertinents au moment de la question de l'utilisateur. Mais même avec une recherche hybride et un re-ranker, tu vas retrouver principalement des passages découpés, mais pas forcément les relations entre eux.

**[00:00:20]** Et c'est là où le graphrag intéresse sur cette approche. Maintenant, imaginons une situation où tu as 2000 rapports d'incidents. Dans un document, le fournisseur A est impliqué dans l'incident B. Dans un autre, cet incident est affecté à trois clients. Maintenant, pour savoir quels clients ont été impactés par ce fournisseur, il faut retrouver les deux informations et faire le lien entre eux dans les documents. Voilà un petit peu pour contextualiser le contexte dans lequel le graphrag est pertinent.

**[00:00:39]** Mais maintenant, comment on découpe ces phases dans la gestion et dans la récupération ? Pendant la gestion, tu peux soit mettre un LLM qui va extraire les entités des documents, le fournisseur, l'incident et les clients, puis leurs relations. Tu peux évidemment restreindre son espace de possibilité pour avoir des modèles plus propres que tu as travaillé. Ou évidemment, tu peux construire toi-même avec un langage. Il y a différentes manières d'approcher et construire le graph.

**[00:00:57]** Tu construis un graph qu'on appelle de connaissances, avec des nœuds pour les entités, des liens pour les relations, et tu relis ces informations au passage source. Et au moment de la recherche, donc la partie rétrivole de n'importe quel rag, tu vas partir d'un fournisseur, tu vas suivre les incidents associés, puis retrouver les clients concernés et les documents qui justifient évidemment ces liens. Petit aparté ici, par exemple, le graphrag de Microsoft, lui, utilise un algorithme qui s'appelle Layden pour regrouper les entités fortement connectées en communauté, puis générer un résumé de chaque groupe.

**[00:01:22]** Donc tu as plusieurs mécanismes de recherche intéressants à creuser, mais derrière, c'est toujours le même principe, nœuds, entités, relations, entre éléments associés dans le document. Par exemple, le local search explore des entités, leurs relations et leurs passages source. Et le global search, lui, utilise des résumés pour répondre à des questions sur l'ensemble du corpus en ayant les liens. Donc par exemple, quels problèmes reviennent dans les rapports d'incidents ?

**[00:01:41]** Pour le mettre en place, tu peux soit regarder Microsoft Graphrag, Lightrag ou Neo4j, ou même derrière NebulaDB, si tu veux construire des graphes en DB, si tu veux combiner la recherche vectorielle et le parcours de graphes. Et point important ici, le graphrag ne veut pas dire forcément installer une de ces technos. Tu peux évidemment, comme Microsoft le fait, stocker par défaut ces structures en fichiers parquet. Alors maintenant la question, est-ce que Graphrag est forcément plus performant qu'un RAG ?

**[00:02:00]** Oui, mais il y a une nuance. Sur des questions qui demandent de relier plusieurs documents, ou d'analyser un corpus entier, tu peux améliorer ce qu'on appelle la couverture des informations, ce qui va être pris en compte dans ta recherche et envoyé au LL. Mais il y a un benchmark qui s'appelle le GraphragBench, qui a présenté et montré que, certaines fois, le RAG sur des questions factuelles très simples était meilleur que le Graphrag.

**[00:02:17]** Donc c'est pas forcément noir ou blanc, il y a une nuance. Et tu ajoutes évidemment dans le Graphrag des coûts d'extraction, de maintenance et le risque de créer de fausses relations, parce qu'évidemment tu peux le faire avec un modèle, mais tu peux aussi le faire via des langages pour te permettre de créer ces relations. Donc avant d'ajouter un Graph, il faut que tu regardes ce que ton RAG n'arrive pas à faire, toujours avoir l'ingénierie de le faire.

**[00:02:33]** Et si bien sûr le problème vient de relations entre les données, là, le Graphrag est intéressant. Si ça t'intéresse, on a une communauté de plus de 5700 membres où on parle de ces sujets-là, l'IA gentil, le Graphrag, le RAG, le RAG hybride, ou même l'anthologie, de Harness et de IA local. Si tu veux la rejoindre, fais-moi signe en commentaire.

---

## Légende du post

RAG VS GRAPH RAG ? LEQUEL CHOISIR ?

2 manières de rechercher l’information,
Utile pour des cas spécifiques.

Le RAG permet au modèle de s’appuyer sur tes données pour répondre. 

Dans l’approche vectorielle classique, 
Tu recherches des passages pertinents dans tes documents, puis tu les fournis au LLM.

Le GraphRAG ajoute une structure : des entités et leurs relations. 
Avec la primitive la plus intuitive pour nous les humains : objet lié à autre objet.

Tu peux alors retrouver des informations en suivant les liens

Prenons un fournisseur impliqué dans un incident. 
Un autre rapport indique les clients concernés par cet incident.

Une recherche par similarité peut retrouver des passages (chunks). 
Le graphe permet de représenter explicitement le chemin :

Fournisseur → Incident → Clients impactés.

Pour retrouver une procédure, un RAG classique peut suffire. 
Pour analyser les liens entre plusieurs documents non.

Il demande aussi un travail de maintenance pour construire des relations fiables.

(automatiquement ou par NLP/ RDF)

Le parallèle avec notre plateforme Ontologie est : 
Le sens qu’on donne aux données avant de les exploiter.

Le cas que je fait toujours : 

« Client » peut désigner une société pour la finance, un contact pour le commercial et un compte pour le support. Si tu relis ces données sans clarifier ces différences, tu risques de construire des liens qui ne veulent pas dire la même chose selon les équipes.

L’ontologie définit les concepts métiers, leurs relations et les règles associées. 

Le graphe de connaissance représente les entités concrètes : ce fournisseur, cet incident, ces clients.

Le GraphRAG exploite ensuite cette structure pour retrouver les informations utiles à une réponse.

Ce sont des rôles complémentaires. 

C’est un processus itératif et sain car ton entreprise est vivante.
Et ses documents aussi.

C’est ce travail sur le sens qui me passionne avec notre plateforme : Ontologie.

Si ça t’intéresse, on a une communauté 100 % gratuite de plus de 5,8k membres où l’on parle d’IA agentique, d’ontologie, de Harness et d’IA locale.
Si tu veux la rejoindre, fai

---

## Texte à l'écran (18 écrans, sous-titres incrustés retirés)

### Écran 1 (00:02)

![](images/ecran-01-00m02s.jpg)

RAG VS GRAPH RAG ?
LEQUEL CHOISIR ?
RAG
GRAPH RAG

### Écran 2 (00:10)

![](images/ecran-02-00m10s.jpg)

01 / RAG
Retrouver les passages
PASSAGE 3
PASSAGE 1
PASSAGE 4
PASSAGE 2
0.24
-0.31 0.87
0.12
VECTEUR DU PASSAGE 2
QUESTION : passages pertinents
Documents • vecteurs • recherche
GROWTHSYSTEMES

### Écran 3 (00:14)

![](images/ecran-03-00m14s.jpg)

02 / LA LIMITE
Les morceaux sont là.
FOURNISSEUR A
INCIDENT B
INCIDENT B
TROIS CLIENTS
La relation reste à reconstituer.
Recherche hybride + reranking
GROWTHSYSTEMES

### Écran 4 (00:34)

![](images/ecran-04-00m34s.jpg)

03 / 2 000 RAPPORTS
Qui est impacté ?
FOURNISSEUR A
INCIDENT B
CLIENT 3
CLIENT 2
CLIENT 1
Exemple fictif • relations documentées
GROWTHSYSTEMES

### Écran 5 (00:36)

![](images/ecran-05-00m36s.jpg)

Voilà un petit peu

### Écran 6 (00:38)

![](images/ecran-06-00m38s.jpg)

GraphRag

### Écran 7 (00:52)

![](images/ecran-07-00m52s.jpg)

04 / INGESTION
Extraire. Structurer.
• Fournisseur
• Incident
• Client
Types et relations autorisés
Un schéma contraint l'extraction
Construction par LLM ou règles
GROWTHSYSTEMES
Le graphe doit conserver ses sources

### Écran 8 (01:02)

![](images/ecran-08-01m02s.jpg)

05 / GRAPHE DE CONNAISSANCE
Des liens justifiables.
FOURNISSEUR A
INCIDENT B
CLIENT 3
CLIENT 1
CLIENT 2
Nœuds = entités • liens = relations
GROWTHSYSTEMES

### Écran 9 (01:12)

![](images/ecran-09-01m12s.jpg)

06 / RETRIEVAL
Suivre les relations.
FOURNISSEUR A
INCIDENT B
Deux sauts • retour aux documents
GROWTHSYSTEMES

### Écran 10 (01:18)

![](images/ecran-10-01m18s.jpg)

07 / MICROSOFT GRAPHRAG
Voir les communautés.
COMMUNAUTE 1
GROWTHSYSTEMES
Leiden • regroupement des entités

### Écran 11 (01:22)

![](images/ecran-11-01m22s.jpg)

Donc tu

### Écran 12 (01:38)

![](images/ecran-12-01m38s.jpg)

08 / DEUX ÉCHELLES
Du détail à l'ensemble.
GLOBAL SEARCH
Résumés des communautés
GROWTHSYSTEMES
Entités et passages • synthèse du corpus

### Écran 13 (01:54)

![](images/ecran-13-01m54s.jpg)

09 / MISE EN PLACE
Plusieurs approches.
FRAMEWORKS
Microsoft
Microsoft GraphRAG
LightRAG
BASES DE GRAPHES
NebulaGraph
• ArangoDB
NebulaGraph
Neo4j
ArangoDB
GROWTHSYSTEMES
Frameworks et bases de graphes : rôles distincts

### Écran 14 (01:56)

![](images/ecran-14-01m56s.jpg)

Alors maintenant

### Écran 15 (02:12)

![](images/ecran-15-02m12s.jpg)

10 / LE COMPROMIS
La question décide.
RELIER DES DOCUMENTS
Le graphe peut élargir le contexte.
FAITS SIMPLES
Un RAG peut mieux répondre.
Évaluer sur tes questions réelles.
GraphRAG-Bench • résultats selon la tâche
GROWTHSYSTEMES

### Écran 16 (02:24)

![](images/ecran-16-02m24s.jpg)

11 / CE QUE TU AJOUTES
Le graphe a un coût.
01 Extraction
02
Maintenance
03
Fausses relations
Une relation extraite doit être vérifiée.
GROWTHSYSTEMES
Complexité • qualité des données • fraîcheur

### Écran 17 (02:28)

![](images/ecran-17-02m28s.jpg)

Donc avant

### Écran 18 (02:40)

![](images/ecran-18-02m40s.jpg)

COMMUNAUTÉ GRATUITE
On en parle ensemble.
5‚7k
MEMBRES
IA agentique - RAG • ontologie
Fais-moi signe en commentaire.
GROWTHSYSTEMES
Growthsystemes • communauté gratuite
