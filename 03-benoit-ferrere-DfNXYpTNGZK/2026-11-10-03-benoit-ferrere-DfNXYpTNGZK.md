Source : https://www.instagram.com/benoit.ferrere/reel/DfNXYpTNGZK/

---
type: transcript
title: "03-benoit-ferrere-DfNXYpTNGZK"
source_url: "fichier local: 03-benoit-ferrere-DfNXYpTNGZK.m4a"
chaine: "(fichier local)"
duree: 3m04s
publie: inconnu
capture: 2026-11-10
methode: whisper (whisper-large-v3-turbo)
mots: 799
tags: [ecom, raw, transcript]
---

# 03-benoit-ferrere-DfNXYpTNGZK

> Transcript brut — couche `raw/`, **immuable** (cf [[CLAUDE.md]] § INTELLIGENCE).
> Source : fichier local: 03-benoit-ferrere-DfNXYpTNGZK.m4a · (fichier local) · 3m04s · methode : whisper (whisper-large-v3-turbo)
> Citation dans le wiki : `(source: [[2026-11-10-03-benoit-ferrere-DfNXYpTNGZK]] @HH:MM:SS)`
> Ingestion : `/ingest-video` ou [[_Ressources/Recette transcription vidéo]] § 3.

---

**[00:00:00]** Voici 4 métriques pour évaluer ton IA, et 2 métriques en bonus si ton système utilise aussi des images. On va les regarder avec un outil open source qui s'appelle RAGAS, une bibliothèque d'évaluation sur un système de RAG. Donc déjà le RAG consiste à rechercher des informations dans des sources pour les fournir au modèle avant qu'il réponde dans sa fenêtre de contexte. Parce qu'évidemment il faut évaluer ton modèle LLM parce qu'une mauvaise réponse peut venir de plusieurs endroits, une information absente, des passages mal sélectionnés, ou une réponse qui ajoute quelque chose que les sources ne disent pas.

**[00:00:21]** La première métrique c'est le contexte recall, et c'est la question de est-ce que ta recherche a ramené les informations qui sont nécessaires. Prenons une question sur les conditions de résiliation d'un contrat. Pour y répondre il faut connaître le préavis, les frais et les exceptions. Tu prépares une réponse de référence validée par ton métier avec ces 3 éléments, et la version de contexte recall fondée sur un LLM vérifie combien de ces affirmations sont couvertes par les passages récupérés.

**[00:00:41]** Si par exemple 2 éléments sur 3 sont couverts, tu obtiens donc 0,67 dans cet exemple simplifié. Ça permet de repérer un manque dans la recherche avant de demander au modèle de mieux rédiger. La deuxième métrique c'est le contexte précision, la pression du contexte, et elle permet de répondre à est-ce que le passage utile arrive-t-il avant les passages qui sont inutiles. Tu peux avoir retrouvé la clause de résiliation, mais l'avoir placée après plusieurs extraits sur celle par exemple pour la facturation ou les coordonnées de l'entreprise.

**[00:01:03]** Ragaz tient compte de ce classement en calculant une précision moyenne de position où se trouve le passage pertinent par rapport aux autres dans sa liste qui est remontée dans le contexte, c'est donc pas simplement le pourcentage de documents qui est utile dans la liste. Et le rappel regarde ce qui manque, et la précision regarde la qualité de la sélection et de son ordre. C'est deux choses à bien distinguer ici. Et maintenant même avec le bon passage, le modèle peut encore inventer une condition.

**[00:01:22]** Et c'est là qu'intervient la troisième métrique, le faithfulness ou la fidélité aux sources. Via un LLM on va décomposer la réponse en affirmation, puis on vérifie lesquelles sont appuyées par le contexte fourni. Si par exemple le contrat indique un préavis de 30 jours et que la réponse ajoute une gratuité jamais mentionnée ou change le nombre de jours, cette affirmation n'est pas justifiée. Et donc par exemple pour ce score, sur cette métrique on aurait trois affirmations qui sont appuyées sur quatre, va donner donc un score de 0.75.

**[00:01:43]** Attention ici, une réponse peut être fidèle à un document qui peut être lui obsolète. Et cette métrique contrôle uniquement l'appui sur les sources et non leur validité dans le monde réel. La quatrième métrique c'est le response relevancy, c'est la pertinence de la réponse. Est-ce que ta réponse traite effectivement de la question initiale ? Une présentation exacte de l'entreprise ne répond pas à une question sur les conditions de résiliation.

**[00:02:00]** La méthode documentée par Agass, elle reconstruit des questions possibles à partir de la réponse que tu as faite, et puis compare leur représentation numérique à celle de la question initiale. Et ces représentations, appelées embedding ici, permettent de mesurer leur proximité à ceux-ci. C'est un indicateur de pertinence, il ne va donc pas remplacer le contrôle de l'exactitude. Et maintenant les deux bonus pour du multimodal, donc permettent d'avoir plusieurs sources de données, images, textes, audio.

**[00:02:22]** On a multimodal faithfulness qui vérifie si les informations sont appuyées par le texte et les images fournies. Dans Agass, par exemple si une réponse qui décrit des valeurs dans un graphique doit être justifiée par ce graphique lui-même. Et la deuxième, multimodal relevance, évalue si la réponse est pertinente par rapport au contexte visuel et textuel. Évidemment pour mesurer en tant que LLM as Judd, ces deux métriques imposent un modèle qui doit comprendre les images.

**[00:02:40]** Il faut évidemment que tu calibres ton juge aussi, donc LLM as Judge. Tu dois évidemment confronter ces évaluations à des cas relus par des humains, notamment dans les graphiques et les documents difficiles à lire. Moi l'intérêt est donc de regarder où tu as un problème, où tu as une métrique qui est très faible, et de comparer, de pouvoir trouver et diagnostiquer le problème, et l'améliorer. Cet intérêt, si on a une communauté de plus de 5900 membres où l'on parle de ces choses-là, que ce soit comment évaluer un RAG, comment mettre en place une IA local open way sur l'infrastructure souveraine, fais-moi signe en commentaire et je t'envoie le lien.

---

## Légende du post

4 métriques pour évaluer ton RAG. Et comprendre où il se trompe.

Dans un RAG,
Ton agent retrouve des passages, puis les utilise pour répondre.

Mais une mauvaise réponse,
Peut venir de la recherche, du classement ou de la génération.
Et ces 3 points ont chacun leur métriques à croiser pour améliorer ton RAG.

Prenons une question sur la résiliation d’un contrat.

(En amont tu possèdes des réponses de références, validée par le métier)

1- Context Recall.
Est-ce que le contexte retrouvé contient les informations nécessaires pour couvrir cette référence ?

Si le préavis et les frais sont présents, mais pas les exceptions, il manque une partie de ce qu’il fallait retrouver.
(On vérifie la couverture des informations, pas seulement un nombre de documents)
Exemple : deux informations couvertes sur trois donnent un rappel de 2/3, soit ≈0,67.

2- Context Precision.
Les passages utiles arrivent-ils en premier ?

Retrouver la bonne clause en troisième position, derrière deux passages hors sujet, pénalise cette métrique.
Même si le nombre de passages pertinents reste identique.

3- Faithfulness.
Le juge décompose la réponse en affirmations, puis vérifie lesquelles sont appuyées par le contexte fourni.
Si ton agent annonce une résiliation gratuite sans passage qui le justifie, cette affirmation n’est pas fidèle aux sources.
Mais un ancien contrat peut justifier une règle devenue fausse.
La fidélité au document ne garantit donc pas sa validité actuelle.

4- Response Relevancy.
Est-ce que la réponse traite la question posée ?

Dans Ragas, un modèle reconstruit des questions à partir de la réponse.
Leurs embeddings sont comparés à celui de ta question initiale.
Ça ne vérifie pas l’exactitude des faits.

Bonus si tu traites du multimodale :

Il existe des variantes de fidélité et de pertinence évaluent aussi des contextes visuels.
Ces jugements restent dépendants du modèle et des consignes.
Il faut les confronter à des évaluations humaines sur tes cas métier.

Si ca t’intéresse, on a une communauté gratuite de plus de 5,9k membres où l’on parle d’IA agentique, d’ontologie et d’IA locale.

Si tu ve

---

## Texte à l'écran (24 écrans, sous-titres incrustés retirés)

### Écran 1 (00:00)

![](images/ecran-01-00m00s.jpg)

4 MÉTRIQUES
POUR ÉVALUER
TES AGENTS IA
(+2 BONUS)
RAG
EVALUATION

### Écran 2 (00:14)

![](images/ecran-02-00m14s.jpg)

PASSAGES
FACTURATION
RÉPONSE
COORDONNÉES O
RESILIATION
LLM
RÉPONSE
BASE
VECTORIELLE

### Écran 3 (00:22)

![](images/ecran-03-00m22s.jpg)

1 • CONTEXT RECALL

### Écran 4 (00:24)

![](images/ecran-04-00m24s.jpg)

RAGAS
Context Recall
consuming. To estimate context recall from the
reference, the reference is broken down into
claims, and each claim is analyzed to determine
whether it can be attributed to the retrieved context
or not. In an ideal scenario, all claims in the
reference answer should be attributable to the
Référence → affirmations → contexte retrouvé

### Écran 5 (00:26)

![](images/ecran-05-00m26s.jpg)

CONTEXTE
RÉFÉRENCE MÉTIER
RETROUVÉ
PRÉAVIS • 30 J
PRÉAVIS • 30 J
FRAIS PRÉVUS
FRAIS PRÉVUS
EXCEPTIONS
À VALIDER

### Écran 6 (00:38)

![](images/ecran-06-00m38s.jpg)

CONTEXTE
RÉFÉRENCE MÉTIER
RETROUVÉ
PRÉAVIS • 30 J
PRÉAVIS • 30 J
FRAIS PRÉVUS
FRAIS PRÉVUS
EXCEPTIONS
VALIDÉE MÉTIER

### Écran 7 (00:50)

![](images/ecran-07-00m50s.jpg)

2 • CONTEXT
PRECISION
La deuxième métrique,

### Écran 8 (00:52)

![](images/ecran-08-00m52s.jpg)

FACTURATION
COORDONNÉES
RÉSILIATION

### Écran 9 (00:54)

![](images/ecran-09-00m54s.jpg)

RAGAS
Context Precision
Context Precision is a metric that evaluates the
retriever's ability to rank relevant chunks higher than
irrelevant ones for a given query in the retrieved
context. Specifically, it assesses the degree to
which relevant chunks in the retrieved context are
placed at the top of the ranking.
Le rang des passages pertinents compte

### Écran 10 (01:12)

![](images/ecran-10-01m12s.jpg)

AVANT
APRÈS
RÉSILIATION
FACTURATION
COORDONNÉES
FACTURATION
RÉSILIATION
COORDONNÉES
1 / 3 UTILES
1 / 3 UTILES

### Écran 11 (01:20)

![](images/ecran-11-01m20s.jpg)

RÉPONSE
CONTEXTE
30 JOURS
30 JOURS
FRAIS PRÉVUS
FRAIS PREVUS
EXCEPTIONS
EXCEPTIONS
LLM

### Écran 12 (01:22)

![](images/ecran-12-01m22s.jpg)

3 • FAITHFULNESS
Et c'est là qu'intervient

### Écran 13 (01:40)

![](images/ecran-13-01m40s.jpg)

AFFIRMATIONS
CONTEXTE
30 JOURS
PREAVIS : 30 J
FRAIS PRÉVUS
FRAIS PRÉVUS
EXCEPTIONS
EXCEPTIONS
GRATUITÉ

### Écran 14 (01:46)

![](images/ecran-14-01m46s.jpg)

RÉPONSE APPUYÉE
ANCIEN CONTRAT
PRÉAVIS : 30 J
PRÉAVIS
30 JOURS
VERSION ACTUELLE
REMPLACÉ
60 JOURS
FIDÈLE * À JOUR

### Écran 15 (01:50)

![](images/ecran-15-01m50s.jpg)

4 • RESPONSE
RELEVANCY
La quatrième métrique,

### Écran 16 (01:52)

![](images/ecran-16-01m52s.jpg)

RAGAS
Response Relevancy
1. Generate a set of artificial questions (default is
3) based on the response. These questions are
designed to reflect the content of the response.
Reconstruire des questions depuis la réponse

### Écran 17 (01:56)

![](images/ecran-17-01m56s.jpg)

COMMENT RÉSILIER ?
L'ENTREPRISE
ADRESSE • ACTIVITÉ
EXACTE * PERTINENTE

### Écran 18 (02:02)

![](images/ecran-18-02m02s.jpg)

COMMENT RÉSILIER ?
QUESTIONS
QUEL PRÉAVIS ?
RÉPONSE
QUELS FRAIS ?
RÉPONSE

### Écran 19 (02:08)

![](images/ecran-19-02m08s.jpg)

COMMENT RÉSILIER ?
QUEL PREAVIS ?
QUELS FRAIS ?

### Écran 20 (02:16)

![](images/ecran-20-02m16s.jpg)

COMMENT RÉSILIER ?
QUESTIONS
QUEL PRÉAVIS ?
RÉPONSE
QUELS FRAIS ?
RÉPONSE
Et maintenant les

### Écran 21 (02:22)

![](images/ecran-21-02m22s.jpg)

CONTEXTE VISUEL
RÉPONSE
AFFIRMATION

### Écran 22 (02:44)

![](images/ecran-22-02m44s.jpg)

JUGE
REVUE HUMAINE
CAS DE RÉFÉRENCE

### Écran 23 (02:50)

![](images/ecran-23-02m50s.jpg)

APPUI
RECHERCHE
PERTINENCE
CLASSEMENT

### Écran 24 (02:56)

![](images/ecran-24-02m56s.jpg)

REJOINS NOTRE
COMMUNAUTÉ
(+5,9K MEMBRES)
FAIS-MOI SIGNE
EN COMMENTAIRE
