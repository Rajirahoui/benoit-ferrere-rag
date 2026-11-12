Source : https://www.instagram.com/benoit.ferrere/reel/Dehag3gNjUg/

---
type: transcript
title: "13-benoit-ferrere-Dehag3gNjUg"
source_url: "fichier local: 13-benoit-ferrere-Dehag3gNjUg.m4a"
chaine: "(fichier local)"
duree: 2m30s
publie: inconnu
capture: 2026-11-10
methode: whisper (whisper-large-v3-turbo)
mots: 596
tags: [ecom, raw, transcript]
---

# 13-benoit-ferrere-Dehag3gNjUg

> Transcript brut — couche `raw/`, **immuable** (cf [[CLAUDE.md]] § INTELLIGENCE).
> Source : fichier local: 13-benoit-ferrere-Dehag3gNjUg.m4a · (fichier local) · 2m30s · methode : whisper (whisper-large-v3-turbo)
> Citation dans le wiki : `(source: [[2026-11-10-13-benoit-ferrere-Dehag3gNjUg]] @HH:MM:SS)`
> Ingestion : `/ingest-video` ou [[_Ressources/Recette transcription vidéo]] § 3.

---

**[00:00:00]** Est-ce que tu connais la différence entre un RAG, un CAG et un CAG ? Et oui, reste avec moi, ça existe bien ces termes. Je veux te faire part de cette réflexion et de l'ingénierie à avoir pour sélectionner la bonne approche selon ces cas d'usage. Déjà le premier, c'est le RAG, le Retrieval Augmented Generation. C'est une méthode qui permet de pouvoir récupérer de l'information qui n'est pas dans l'entraînement du modèle.

**[00:00:16]** Pendant l'ingestion, tu découpes tes documents en chunks, en passages, puis tu les indexes, tu les vectorises, généralement avec des modèles d'embedding. Tu vas les stocker dans une base vectorielle, que ce soit Quadrant, Milvus ou Wave8. Et à chaque question, ton modèle IA récupère les passages les plus pertinents pour les ajouter au contexte de ton LLM. C'est un intérêt pour les entreprises parce qu'ils ont beaucoup de données, souvent pas utilisées, et surtout, ils ont des documents qui évoluent, qui sont vivants.

**[00:00:39]** Le deuxième, c'est le CAG, CAG, Cash Augmented Generation. Ici, au lieu de rechercher tes documents à chaque question, tu charges directement ton corpus dans la fenêtre du contexte du LLM. Puis tu pré-calcules ce qu'on appelle le CAVCache, associé à l'inférence du modèle, ce qui permet que les prochaines requêtes, tu vas réutiliser ce cache sans refaire la recherche documentaire. Et donc, tu élimines la latence de la récupération du retrieval.

**[00:01:02]** Mais ça a une contrainte, c'est qu'il faut que ton corpus tienne dans la fenêtre de contexte qui est limitée. Et évidemment, s'il change, il faut actualiser ton cache, sinon tu auras tes erreurs de cache périmées. Le troisième, c'est le CAG, K-A-G, Knowledge Augmented Generation. Ici, là, on change de problématique où la similarité vectorielle n'est pas suffisante. Par exemple, tu aurais un fournisseur qui livre un composant en retard.

**[00:01:21]** Tu veux identifier tous les clients impactés à travers tes produits, les commandes et tes contrats. Évidemment, des vecteurs seuls ne représentent pas explicitement toutes ces dépendances entre éléments. Et avec le CAG, tu t'appuies sur un graphe de connaissances. Tu définis des entités, des relations et des règles métiers. Puis tu vas combiner la recherche documentaire et ce raisonnement structuré pour parcourir des relations.

**[00:01:40]** Et je te vois venir ici, si tu te connais un petit peu, tu connais le principe de l'anthologie. Mais l'anthologie a un tout autre niveau. On est ici sur une couche plus sémantique du concept associé à l'anthologie. Et bien sûr, construire et maintenir ce graphe a un coût aussi. Donc maintenant que je t'ai présenté ces trois méthodes, comment tu choisis ? Si tu as beaucoup de documents qui évoluent, priorise le RAN. Si tu as un corpus limité qui est stable et tu interroges régulièrement, utilise le CAG Cache Augmented Generation.

**[00:02:01]** Maintenant que tu as du besoin de complexes et des raisonnements assez difficiles avec plusieurs étapes, je te propose d'utiliser le CAG. Et point important à notifier quand je te le présente, c'est que ces approches ne sont pas forcément exclusives. Et ce qu'on a changé finalement, ce n'est pas ton modèle, mais c'est la manière dont on va récupérer des connaissances et dont on va accéder aux données pour les injecter dans le modèle.

**[00:02:19]** Si ça t'intéresse, on a une communauté de plus de 5700 membres. On parle de ce sujet-là, que ce soit l'anthologie, mettre en place des modèles IA local sur une infrastructure souveraine ou mettre en place aussi des harness. Fais-moi signe en commentaire et je t'envoie le lien. C'était Benoît. Merci.

---

## Légende du post

RAG vs CAG vs KAG : quelles différences ?
Ces trois approches répondent à la même question :

Comment donner à ton modèle les connaissances et le sens dont il a besoin ?

Mais ce qui les différencie c’est qu’ils ne rendent pas accessibles de la même manière.

1- Le RAG : Retrieval Augmented Generation

Tu découpes tes documents en passages, 
Tu les transformes en vecteurs et tu les indexes dans une base comme Qdrant, Milvus ou Weaviate.

À chaque question, tu rapproche puis récupère les passages pertinents pour les ajouter au contexte du modèle.

C’est le choix par défaut,
Quand tua as beaucoup de documents qui évoluent.
À condition de maintenir ton index à jour.

2- Le CAG : préparer le contexte pour le réutiliser.

Tu charges ton corpus dans le contexte du modèle et tu pré-calcules son cache K/V.
Les questions suivantes réutilisent ce travail, sans relancer une recherche documentaire à chaque fois.
Mais il y a une contrainte :
Ton corpus doit tenir dans la fenêtre de contexte.
Et si tes données changent, le cache doit être actualisé.

3- Le KAG : exploiter les relations entre les informations. (le sens)

Ca c’est mon préféré, voici un exemple pour comprendre : 

Un fournisseur livre un composant en retard.
Quels clients sont impactés, à travers quels produits et quelles commandes ?

Pour répondre à ce besoin, trouver des passages similaires ne suffit pas.

Tu dois pouvoir suivre des relations entre des entités, avec des règles métier.

Le KAG combine recherche documentaire et raisonnement structuré sur un graphe de connaissances.
Mais construire et maintenir ce graphe a aussi un coût.

Pour choisir, je regarde le besoin : 

Des documents nombreux et évolutifs ? Le RAG.
Un corpus limité et stable, interrogé régulièrement ? Le CAG.
Des dépendances à parcourir et un raisonnement en plusieurs étapes ? Le KAG.

Et ces approches peuvent se combiner.

Si ça t’intéresse, on a une communauté 100 % gratuite de plus de 5,7k membres où l’on parle de RAG, d’ontologie, de Harness et d’IA locale.
Si tu veux la rejoindre, fais-moi signe en commentaire.

---

## Texte à l'écran (19 écrans, sous-titres incrustés retirés)

### Écran 1 (00:02)

![](images/ecran-01-00m02s.jpg)

RAG vs CAG vs KAG
LES DIFFERENCES
KAG
RAG
CAG

### Écran 2 (00:10)

![](images/ecran-02-00m10s.jpg)

1- LE RAG
Documents
Base vectorielle
Contexte

### Écran 3 (00:12)

![](images/ecran-03-00m12s.jpg)

C'est une

### Écran 4 (00:30)

![](images/ecran-04-00m30s.jpg)

01 / RÉCUPÉRER
RAG
Contrats clients
Base vectorielle
Contrat autre client
Clause 8 • résilier
Procédure RH
CONTEXTE
Résilier ACME :
ACME • 90 jours
Clause 8 • résilier
Les passages sélectionnés alimentent la réponse

### Écran 5 (00:32)

![](images/ecran-05-00m32s.jpg)

C'est un

### Écran 6 (00:40)

![](images/ecran-06-00m40s.jpg)

2- LE CAG
UNE FOIS
Cache réutilisé
Corpus

### Écran 7 (01:00)

![](images/ecran-07-01m00s.jpg)

02 / RÉUTILISER
CAG
RETOURS SAV • PRÉPARÉS UNE FOIS
Retours SAV
Cache K/V
KEYS
VALUES
Contexte conservé
QUESTION 1
Quelle preuve ?
Qui valide ?
Quelle preuve ?
QUESTION 2
Réutiliser le cache pour la question suivante

### Écran 8 (01:04)

![](images/ecran-08-01m04s.jpg)

Morons

### Écran 9 (01:06)

![](images/ecran-09-01m06s.jpg)

Évidemment

### Écran 10 (01:10)

![](images/ecran-10-01m10s.jpg)

3- LE KAG
Client
Produit
Fournisseur
Objets métier reliés aux concepts

### Écran 11 (01:14)

![](images/ecran-11-01m14s.jpg)

Ici, on change de

### Écran 12 (01:18)

![](images/ecran-12-01m18s.jpg)

03 / RELIER ET RAISONNER
KAG
RETARD
Produit P
Fournisseur A
Composant X
Autre client
Commande 42
Client B
Suivre les dépendances du composant

### Écran 13 (01:38)

![](images/ecran-13-01m38s.jpg)

03 / RELIER ET RAISONNER
KAG
CONCEPTS & RELATIONS
Produit
Fournisseu
Client
RETARD
Produit P
Fournisseur A
Composant X
Autre client
Commande 42
Client B
OBJETS MÉTIER
Graphe + preuve
Commande 42
Client B concerné
Client B
Croiser le graphe et les preuves documentaires

### Écran 14 (01:48)

![](images/ecran-14-01m48s.jpg)

Et bien

### Écran 15 (01:56)

![](images/ecran-15-01m56s.jpg)

Si tu as un

### Écran 16 (02:00)

![](images/ecran-16-02m00s.jpg)

Cache Augmented
Generation

### Écran 17 (02:06)

![](images/ecran-17-02m06s.jpg)

Et point

### Écran 18 (02:08)

![](images/ecran-18-02m08s.jpg)

NA

### Écran 19 (02:28)

![](images/ecran-19-02m28s.jpg)

SI TU VEUX REJOINDRE
NOTRE COMMUNAUTE
(+5.7K MEMBRES)
FAIS MOI SIGNE
EN COMMENTAIRE
