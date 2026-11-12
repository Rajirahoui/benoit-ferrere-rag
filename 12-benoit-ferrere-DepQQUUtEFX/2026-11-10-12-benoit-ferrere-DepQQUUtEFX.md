Source : https://www.instagram.com/benoit.ferrere/reel/DepQQUUtEFX/

---
type: transcript
title: "12-benoit-ferrere-DepQQUUtEFX"
source_url: "fichier local: 12-benoit-ferrere-DepQQUUtEFX.m4a"
chaine: "(fichier local)"
duree: 2m54s
publie: inconnu
capture: 2026-11-10
methode: whisper (whisper-large-v3-turbo)
mots: 731
tags: [ecom, raw, transcript]
---

# 12-benoit-ferrere-DepQQUUtEFX

> Transcript brut — couche `raw/`, **immuable** (cf [[CLAUDE.md]] § INTELLIGENCE).
> Source : fichier local: 12-benoit-ferrere-DepQQUUtEFX.m4a · (fichier local) · 2m54s · methode : whisper (whisper-large-v3-turbo)
> Citation dans le wiki : `(source: [[2026-11-10-12-benoit-ferrere-DepQQUUtEFX]] @HH:MM:SS)`
> Ingestion : `/ingest-video` ou [[_Ressources/Recette transcription vidéo]] § 3.

---

**[00:00:00]** Voici quatre bases de données vectorielles à connaître et laquelle choisir selon ton cas d'usage. Pour comprendre, une base vectorielle, ça stocke des vecteurs, mais ça doit aussi pouvoir rechercher vite et efficacement ces vecteurs. Ça intervient notamment dans le système de RAG pour récupérer l'information, pour fournir dans le contexte du LLM. Avec notamment des rapprochements de vecteurs et des filtres pour certains.

**[00:00:17]** Et sur cette partie, il y a quatre solutions qui ressortent du lot et ont toutes des approches différentes sur la manière de résoudre ce problème de récupération d'informations. La première, c'est PGVector. C'est une extension de Postgres SQL qui ajoute la recherche vectorielle directement dans ta base de données relationnelle. Donc ça veut dire que tu peux conserver tes données métiers, tes jointures SQL, tes transactions et tes vecteurs dans le même système.

**[00:00:36]** Une petite subtilité à avoir, c'est qu'avec les recherches approximatives, comme notamment l'index HNSW, qui est une structure de graph qui accélère la recherche de vecteurs proches, lorsque tu combines dans PGVector cet index avec un filtre SQL, le filtre peut s'appliquer après la recherche approximative. Ce qui veut dire que tu risques donc de récupérer moins de résultats pertinents que prévu. Alors évidemment, il existe des solutions, comme le scan itératif, les index partiels ou le partionnement.

**[00:00:57]** Maintenant, passons au deuxième, c'est Quadrant. Personnellement, c'est mon préféré. Quadrant est spécialisé dans la recherche vectorielle, et son intérêt, c'est la manière dont il combine l'index dont je t'ai parlé, le HNSW, avec les index sur les métadonnées, pour rendre les recherches filtrées plus efficaces. Je trouve d'ailleurs personnellement qu'ils sont très bons et sont surtout très réactifs à intégrer les dernières nouveautés, par exemple TurboQuant, qui réduit et améliore la mémoire sur les DB vectoriels.

**[00:01:16]** Ça, c'était plutôt intéressant quand ils l'ont intégré. Il faut savoir que Quadrant prend en charge les vecteurs dense, les vecteurs sparses, et les multi-vecteurs dont j'ai parlé dans une ancienne vidéo, par exemple avec Colbert. Tu peux tester différents mécanismes de recherche, c'est intéressant aussi Quadrant. Donc, tu peux tester différentes stratégies pour la recherche de RAG, et tu peux même mettre des contraintes d'accès aux documents en entreprise.

**[00:01:30]** Le troisième, c'est Milvus. Il se distingue surtout par son architecture qui est distribuée, et ça permet de faire évoluer séparément les ressources utilisées, par exemple pour l'ingestion, et l'indexation, et la recherche dans du RAG. Donc, quand tu commences à gérer plusieurs centaines de millions de vecteurs, avec un trafic très important de modifications, de réindexage, cette architecture, elle devient très intéressante.

**[00:01:47]** Mais donc, cette flexibilité que tu as avec son architecture distribuée amène aussi des complexités opérationnelles, notamment dans un déploiement distribué. Le quatrième, c'est Pinecon, je pourrais en parler d'autres, mais celui-là, son positionnement est différent. C'est un service qui est managé. Tu vas déléguer toute l'infrastructure, la disponibilité, et une partie d'optimisation de recherche à Pinecon. Donc, ça te permet d'accélérer ton temps d'exploitation, mais tu dépends d'un fournisseur et de son modèle de tarification.

**[00:02:08]** Donc, comment choisir ? Eh bien, si tu as déjà PostgreSQL et que ça suffit déjà à ton besoin, tu vas pouvoir commencer par PG Vector. Si tu veux tester différentes stratégies et la recherche vectorielle, surtout avancer avec des filtres, regarde Quadrant, ça va t'intéresser beaucoup plus. Maintenant, pour une infrastructure distribuée à très grande échelle, Milvus peut faire très bien le travail. Et si tu veux déléguer complètement l'exploitation et possiblement aller très vite, tu n'as pas une conne.

**[00:02:26]** Évidemment, je n'ai pas parlé de ChromaDB, de Weaviate ou autre, donc les c'est d'autres bases vectorielles. Moi, je voulais vous présenter les quatre avec leurs différentes approches. Alors, évidemment, ça ne va pas magiquement améliorer la qualité de ce que ton RAG récupère, ça n'a même rien à voir, mais ça te permet d'avoir des armes que tu as à disposition pour te battre pour améliorer le RAG et le LLM et la récupération de contexte.

**[00:02:41]** Parce qu'évidemment, une base plus rapide, qui retrouve moins souvent les documents, ce ne sera pas forcément le meilleur choix. Si t'intéresses, on a une communauté de plus de 5700 membres, on parle de ces sujets-là, que ce soit l'IA gentil, l'infrastructure, l'anthologie, les harnesses et l'IA local. Si tu veux la rejoindre, fais-moi signe en commentaire. C'était Benoît.

---

## Légende du post

4 bases de données RAG que tu dois connaître.
En entreprise, je regarderais d’abord ce que ton équipe devra maintenir une fois le RAG en production.

Parce que tu choisis aussi une manière de gérer tes données, tes coûts et tes incidents.

1- PostgreSQL avec pgvector.

Si ton application tourne déjà sur Postgres, garder les vecteurs avec tes données métier évite une synchronisation supplémentaire.
Un contrat modifié, supprimé ou devenu confidentiel doit aussi être traité correctement côté recherche.
Avant d’ajouter une autre base, vérifie ce qui te limite réellement : les filtres, la latence ou le volume.

2- Qdrant.

Personnellement, c’est mon préféré.

Intéressant quand la recherche elle-même demande plus de travail : combiner plusieurs stratégies, filtrer par client, retrouver les bons passages malgré des contraintes fortes.

Mais ces possibilités demandent des tests. Un filtre qui ne conserve qu’une petite partie des documents peut changer les performances de ta recherche.

3- Milvus.

Je le regarderais quand les besoins d’ingestion, d’indexation et de recherche évoluent différemment.

Pouvoir dimensionner ces ressources séparément devient utile à grande échelle.

En revanche, exploiter un cluster demande des compétences et du temps. 
Anticiper une charge hypothétique peut te faire payer cette complexité trop tôt.

4- Pinecone.

Si ton équipe doit livrer vite et dispose de peu de temps pour l’exploitation, le managé peut se justifier.

Compare la facture au coût d’une infrastructure exploitée en interne, avec le temps humain inclus. Regarde aussi ce qu’impliquerait un changement de fournisseur.

Pour choisir, je testerais les quatre sur les mêmes questions métier, avec les vrais filtres d’accès et des données qui évoluent.

Puis je comparerais les passages utiles retrouvés, la latence et le coût sous charge.

Si ça t’intéresse, on a une communauté 100 % gratuite de plus de 5,7k membres où l’on parle d’IA agentique, de RAG, d’infrastructure, d’ontologie, de Harness et d’IA locale.
Si tu veux la rejoindre, fais-moi signe en commentaire.

---

## Texte à l'écran (18 écrans, sous-titres incrustés retirés)

### Écran 1 (00:00)

![](images/ecran-01-00m00s.jpg)

4 BASE DE DONNEES RAG
QUE TU DOIS CONNAITRE
Pinecone
Milvus
Qdrant
PostgreSQL

### Écran 2 (00:10)

![](images/ecran-02-00m10s.jpg)

RAG / LE POINT DE DÉPART
00
Retrouver le bon contexte
Une question devient un vecteur
Embedding
Documents vers le contexte du LLM
Représentation simplifiée. Proximité ne signifie pas réponse correcte.
GROWTHSYSTEMES
4 BASES / RAG

### Écran 3 (00:18)

![](images/ecran-03-00m18s.jpg)

4 BASES, 4 APPROCHES
Milvus
PostgreSQL
Pinecone

### Écran 4 (00:24)

![](images/ecran-04-00m24s.jpg)

01 / POSTGRESQL + PGVECTOR
01
Les vecteurs restent dans
PostgreSQL
UN MÊME SYSTÈME
VECTEURS
DONNÉES MÉTIER
01 A actif
02 B clos
03 A actif
Extension pgvector
Données relationnelles et recherche vectorielle
pgvector ajoute la recherche vectorielle à PostgreSQL.
GROWTHSYSTEMES
4 BASES / RAG

### Écran 5 (00:42)

![](images/ecran-05-00m42s.jpg)

01 / INDEX APPROXIMATIF
01
HNSW : chercher par couches
NIVEAU 2
Peu de vecteurs
Même vecteur B
NIVEAU 1
Plus de voisins
NIVEAU O
Tous les vecteurs
Requête
Pointillés : descente
Vert : parcours
Trait : voisinage
Parcours simplifié. La recherche reste approximative.
GROWTHSYSTEMES

### Écran 6 (00:56)

![](images/ecran-06-00m56s.jpg)

01 / RECHERCHE + FILTRE SQL
01
Le filtre peut arriver après
CANDIDATS TROUVÉS PAR L'INDEX
FILTRE SQL : client = A
Exemple illustratif. Le nombre final dépend des données et des réglages.
GROWTHSYSTEMES
4 BASES / RAG

### Écran 7 (00:58)

![](images/ecran-07-00m58s.jpg)

2 / QDRANT
Qdrant
Personnellement, c'est mon

### Écran 8 (01:06)

![](images/ecran-08-01m06s.jpg)

02 / HNSW + INDEX PAYLOAD
02
Trouver le bon voisin, avec un
2 • FILTRE
1 • GRAPHE
3 • INDEX ADAPTÉ
Requête
Entrée
Relier les points du même client
Liens ajoutés à la construction de l'index payload.
Schéma simplifié. Le planificateur adapte la recherche à la sélectivité
4 BASES / RAG
GROWTHSYSTEMES

### Écran 9 (01:10)

![](images/ecran-09-01m10s.jpg)

02 / REPRÉSENTATION DES VECTEURS
02
TurboQuant : des vecteurs plus
GOOGLE RESEARCH / PUBLICATION
TurboQuant: Redefining Al
Amir Zandieh, Research Scientist, and Vahab Mirrokni, VP and Google Fellow, Google Research
Quantifier pour réduire le stockage
Application : recherche vectorielle et cache KV.
Source: Google Research, 24 mars 2026.
GROWTHSYSTEMES
4 BASES / RAG

### Écran 10 (01:18)

![](images/ecran-10-01m18s.jpg)

02 / PLUSIEURS REPRÉSENTATIONS
02
Un document, plusieurs
DENSE : UN VECTEUR
0.10
0.70
-0.21
0.40
-0.20
0.91
Une liste de nombres pour représenter le contenu.
SPARSE : PEU DE VALEURS NON NULLES
0.35
0.80
Indices [1, 4] → valeurs [0.80, 0.35]
MULTIVECTEUR : PLUSIEURS VECTEURS
0.22
0.76
-0.34
0.12
-0.42
0.18
0.31
0.65
-0.56
-0.23
0.09
0.81
Exemple ColBERT : un vecteur par token.
Valeurs illustratives, dimensions réduites pour la lecture.
GROWTHSYSTEMES
4 BASES / RAG

### Écran 11 (01:26)

![](images/ecran-11-01m26s.jpg)

02 / FILTRES MÉTIER
02
Le contexte dépend aussi des
UTILISATEUR DU CLIENT A
Le bon document, pour le bon utilisateur
Le filtre traduit la règle métier
Les autorisations doivent être contrôlées par l'application côté serveur.
GROWTHSYSTEMES
4 BASES / RAG

### Écran 12 (01:44)

![](images/ecran-12-01m44s.jpg)

03 / MILVUS DISTRIBUÉ
03
Plus de charge, plus de
100 000
INGESTION
RECHERCHE
Proxy • route et agrège
Streaming Nodes • par shard
Données récentes
Écritures → WAL
RECHERCHE HISTORIQUE
Stockage
Segments + index
Query Node 1
Query Node 2
Query Node 3
Data Nodes ×2
Indexation
Cluster dimensionné • les deux flux continuent
Scénario illustratif, pas un benchmark. Capacité selon le matériel, les données

### Écran 13 (01:48)

![](images/ecran-13-01m48s.jpg)

03
Distribué implique de
PLUS DE SOUPLESSE
Des responsabilités opérationnelles
Sécurité
Maintenance
Supervision
Dimensionner selon la charge réelle
La complexité dépend aussi du mode de déploiement choisi.
GROWTHSYSTEMES
4 BASES / RAG

### Écran 14 (01:54)

![](images/ecran-14-01m54s.jpg)

04 / PINECONE
04
Déléguer l'exploitation du
TON APPLICATION / API
PÉRIMÈTRE MANAGÉ
INDEX
Recherche
Disponibilité
Stockage
Moins d'infrastructure à opérer
Tu conserves la maîtrise des données et de l'évaluation
Service managé. Cela ne garantit pas la qualité de ton RAG.
4 BASES / RAG
GROWTHSYSTEMES

### Écran 15 (02:08)

![](images/ecran-15-02m08s.jpg)

LE CHOIX / TON CONTEXTE
04
Partir du besoin, puis choisir
PostgreSQL + pgvector
Déjà PostgreSQL, besoin compatible
Qdrant
Filtres et stratégies de recherche
Milvus
Architecture distribuée, grande échelle
Pinecone
Déléguer l'exploitation
Ce sont des points de départ, pas des catégories exclusives.
GROWTHSYSTEMES
4 BASES / RAG

### Écran 16 (02:28)

![](images/ecran-16-02m28s.jpg)

Donc, sujets, d'autres

### Écran 17 (02:34)

![](images/ecran-17-02m34s.jpg)

LE CRITÈRE / À MESURER
La vitesse ne suffit pas
RAPIDE ET PERTINENT ?
Latence
Documents utiles
Évaluer le RAG sur de vraies questions
Embeddings, filtres, index, reranking : mesurer l'ensemble
La pertinence se mesure sur tes données.
GROWTHSYSTEMES
4 BASES / RAG

### Écran 18 (02:46)

![](images/ecran-18-02m46s.jpg)

GROWTHSYSTEMES / COMMUNAUTÉ
On en parle ensemble
+5,7k
MEMBRES / 100 % GRATUIT
Harness • IA locale
FAIS-MOI SIGNE EN COMMENTAIRE
GROWTHSYSTEMES
4 BASES / RAG
