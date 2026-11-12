Source : https://www.instagram.com/benoit.ferrere/reel/DfCdPmytoWe/

---
type: transcript
title: "07-benoit-ferrere-DfCdPmytoWe"
source_url: "fichier local: 07-benoit-ferrere-DfCdPmytoWe.m4a"
chaine: "(fichier local)"
duree: 2m02s
publie: inconnu
capture: 2026-11-10
methode: whisper (whisper-large-v3-turbo)
mots: 549
tags: [ecom, raw, transcript]
---

# 07-benoit-ferrere-DfCdPmytoWe

> Transcript brut — couche `raw/`, **immuable** (cf [[CLAUDE.md]] § INTELLIGENCE).
> Source : fichier local: 07-benoit-ferrere-DfCdPmytoWe.m4a · (fichier local) · 2m02s · methode : whisper (whisper-large-v3-turbo)
> Citation dans le wiki : `(source: [[2026-11-10-07-benoit-ferrere-DfCdPmytoWe]] @HH:MM:SS)`
> Ingestion : `/ingest-video` ou [[_Ressources/Recette transcription vidéo]] § 3.

---

**[00:00:00]** Est-ce qu'utiliser JEV avec ton RAC peut améliorer la qualité des documents qu'il récupère et les réponses générées par ton LLM ? Et surtout, où tu peux l'intégrer dans le RAC ? Donc le RAC classique, on ne le fait pas, c'est que tu récupères des documents, tu les découpes en chunk, puis tu crées des embeddings, des vecteurs. Et au moment de la question de l'utilisateur, la base vectorielle retrouve les passages les plus similaires, avec des rapprochements.

**[00:00:16]** Mais la similarité n'a pas un lien avec la pertinence de ce qu'il récupère. Un utilisateur peut demander et poser une question sur les conditions de résiliation d'un contrat, et tu peux retrouver un passage qui parle de résiliation, mais qui ne concerne un autre type de contrat. C'est là qu'un modèle comme JEV est intéressant. JEV ne va pas générer de texte, il va prendre le contexte, évaluer des questions précises et retrouver des décisions structurées avec des probabilités.

**[00:00:32]** C'est un modèle de TypeSafe AI sorti récemment. Tu peux l'intégrer à trois endroits dans un RAC, notamment le premier pendant l'ingestion. Tu peux l'utiliser pour classifier tes documents, identifier leurs catégories, vérifier s'ils remplissent certains critères avant leur indexation dans la base vectorielle. Ça ne remplace pas les phases de parsing ni les phases d'embedding. Le deuxième endroit où tu peux l'intégrer est probablement le plus intéressant, c'est pendant le retrieval.

**[00:00:49]** Ton moteur vectoriel récupère, disons, 20 passages candidats, plus tu es fait évaluer par un JEV. Il faut savoir que c'est très très rapide d'utiliser le modèle JEV parce qu'il n'y a pas la phase de décode. Avec une question du type, est-ce que ce passage contient réellement l'information nécessaire pour répondre à la question ? Et JEV va te retourner une probabilité pour chaque passage évalué. Tu peux ensuite filtrer ou reclasser les candidats avant de transmettre les meilleurs éléments au LLM.

**[00:01:08]** On ajoute donc une étape à la partie retrieval de jugement après la récupération. Le troisième endroit, c'est après cette génération. Tu peux vérifier si les affirmations produites par ton LLM sont justifiées par les sources récupérées. On retrouve ici le principe d'évaluation de RAG, notamment au niveau du faithfulness, mais cette fois avec un modèle conçu pour des décisions structurées plutôt que pour générer une justification complète.

**[00:01:27]** Attention ici, la probabilité que sorte JEV, par exemple 0.95, ne signifie pas automatiquement que ton passage est pertinent dans 95% des cas. C'est une généralité, faites que tu as fait là et qu'il ne faut pas faire. Il faut évidemment faire sens d'ingénierie et de calibration sur tes propres données et mesurer les erreurs. Il faut savoir aussi que tu peux utiliser un réranker classique pour réordonner les éléments pour que ce soit plus efficace et possiblement moins coûteux pour toi en API.

**[00:01:46]** Ce qui est intéressant, c'est que JEV peut avouter un nouveau point de décision dans ta pipeline de RAG, et l'intérêt, c'est que tu peux distinguer la récupération d'une information, l'évaluation de sa pertinence et la vérification de la réponse finale. Si ça t'intéresse, on a une communauté de plus de 5700 membres où l'on parle de ces sujets-là, l'IAG antique, l'anthologie, les harness. Si tu veux la rejoindre, fais-moi signe en commentaire.

**[00:02:02]** Merci.

---

## Légende du post

Jev RAG vs RAG : qu’est-ce qui change pour tes documents et les réponses de ton LLM ?

Dans un RAG,
Tes documents sont découpés en passages, puis représentés par des embeddings : des vecteurs.
Ta question est aussi transformée en vecteur.

La base vectorielle retrouve ensuite les passages les plus proches pour alimenter le LLM.

Mais cette proximité ne garantit pas la pertinence.

Exemple parlant : 

Tu demandes les conditions de résiliation de ton contrat.
Un passage parle bien de résiliation,
Mais concerne un autre type de contrat.

Donc où peut intervenir Jev ?

Pour comprendre, ce modèle de TypeSafe AI ne génère pas de texte.

Il évalue le contexte selon tes critères et retourne des décisions structurées, avec des probabilités.

Tu peux l’intégrer dans un RAG à trois endroits :

1- Pendant l’ingestion.

Pour classifier tes documents et vérifier certains critères avant leur indexation.

(Ça ne remplace ni le parsing, ni les embeddings)

2- Après la récupération.

Ton moteur retrouve, par exemple, 20 passages candidats.

Tu soumets chaque passage et la question à Jev :

« Ce passage contient-il l’information nécessaire pour répondre ? »

Ton code utilise ensuite ces résultats pour filtrer ou reclasser les passages,
Puis transmettre le contexte sélectionné au LLM.

Et si aucun passage ne convient,
Tu peux prévoir une abstention dans les règles de ton application.

3- Après la génération.

Pour vérifier si les affirmations de la réponse sont justifiées par les sources récupérées.
C’est la faithfulness : la fidélité aux sources.

Ça ne garantit pas que les sources elles-mêmes sont vraies.

Précision sur Jev :
Une sortie à 0,95 ne prouve pas que le modèle a raison dans 95 % des cas.

Note : Un RAG peut déjà utiliser un reranker pour réordonner ses résultats.
Il ne voit que les passages déjà récupérés.

Jev est une possibilité pour ajouter ces jugements selon tes critères.

On a une communauté gratuite de plus de 5,9k membres où l’on parle d’IA agentique, d’ontologie et de harness.
Si tu veux la rejoindre, fais-moi signe en commentaire.

---

## Texte à l'écran (24 écrans, sous-titres incrustés retirés)

### Écran 1 (00:00)

![](images/ecran-01-00m00s.jpg)

JEV RAG VS RAG ?
LES DIFFÉRENCES
TypeSafe Al
BASE VECTORIELLE
JEV

### Écran 2 (00:06)

![](images/ecran-02-00m06s.jpg)

RAG • RAG + JEV
INDEXATION DES DOCUMENTS
JEV - OPTIONNEL
CHUNKS
RAG
PASSAGES RETROUVÉS
| A - FACTURATION
LLM - GÉNÉRE
QUESTION
CONTEXTE
BASE VECTORIELLE
QUESTION
RAG + JEV
Réeller le contrat A ?
PASSAGES RETROUVÉS
| B • RÉSILIATION
| A - RESILIATION
A - FACTURATION
LLM - GÉNÉRE
QUESTION
JEV - VÉRIFIE
JEV - ÉVALUE
BASE VECTORIELLE
QUESTION
Une même question, les mêmes documents
RAG / RAG + JEV

### Écran 3 (00:08)

![](images/ecran-03-00m08s.jpg)

D'abord : indexer les documents
INDEXATION DES DOCUMENTS
CONTRATS
JEV • OPTIONNEL
EMBEDDINGS
PARSE
CHUNKS
DOCUMENTS
RAG
Documents → découpage → embeddings → index
RAG / RAG + JEV

### Écran 4 (00:12)

![](images/ecran-04-00m12s.jpg)

La question a aussi son embedding
PARSE
NEV - OPTIONNE
EMBEDD
DOCUME
RAG
Résilier le contrat A ?
PASSAGES R
| B • RÉSIL
A • RÉSIL
LA. FACTU
Le modèle transforme la question en vecteur
RAG / RAG + JEV
Et au moment

### Écran 5 (00:14)

![](images/ecran-05-00m14s.jpg)

La question a aussi son embedding
OPTIONNE
RAG
Résilier le contrat A ?
PASSA
EMBEDDING
QUESTION
BASE VECTORIELLE
QUESTION
Qdrant
Le modèle transforme la question en vecteur
RAG / RAG + JEV

### Écran 6 (00:22)

![](images/ecran-06-00m22s.jpg)

Même exemple : résilier le contrat A
PASSAGES RETROUVES
RERANKER POSSIBLE
B • RÉSILIATION
A • RÉSILIATION
| A • FACTURATION
NG
CONTEX
BASE VECTORIELLE
SELECTIO
Qdrant
SIMILAIRE * PERTINENT
PASSAGES RETROUVÉS
| B • RÉSILIATION
A • RÉSILIATION •
| A • FACTURATION
ÉVAI LIC
Le contrat B ne répond pas à la question sur A
RAG / RAG + JEV

### Écran 7 (00:26)

![](images/ecran-07-00m26s.jpg)

Jev évalue, le LLM génère
PASSAGES RETROUVÉS
B • RÉSILIATION
A • RÉSILIATION
A • FACTURATION
JEV • ÉVALUE
REGLES DU CODE
DÉCISIONS STRUCTURÉES
Une décision structurée, sans réponse rédigée
RAG / RAG + JEV

### Écran 8 (00:36)

![](images/ecran-08-00m36s.jpg)

Trois points d'intégration
INDEXATION DES DOCUMENTS
DOCUMENTS
JEV - OPTIONNEL
PARSE
CHUNKS
RAG
PASSAGES RETROUVÉS RERANKER POS
A - FACTURATION
LLM - GÉNÉRE
QUESTION
CONTEXTE
BASE VECTORIELLI
QUESTION
RAG + JEV
Réeller le contrat A 7
PASSAGES RETROUVÉS
| B • RÉSILIATION
• A - RESILIATION
| A - FACTURATION
LLM - GÉNÈRE
QUESTION
JEV - VÉRIFIE
JEV - ÉVALUE
RÉGLES DU CODE
BASE VECTORIELLE
QUESTION
Ingestion • récupération • vérification
RAG / RAG + JEV

### Écran 9 (00:38)

![](images/ecran-09-00m38s.jpg)

1 - Pendant l'ingestion
INDEXATION DES DOCUMENTS
CONTRATS
DOCUMENTS
JEV • OPTIONNEL
EMBEDDINGS
PARSE
DOCUMENTS
CHUNKS
RAG
Catégoriser et vérifier les critères avant l'indexation
RAG / RAG + JEV

### Écran 10 (00:46)

![](images/ecran-10-00m46s.jpg)

2 • Après la récupération
INDEXATION DES DOCUMENTS
RAG
Iller le contrat 4 ?
PASSAGES RETROU
Exemple oral : 20 candidats ; trois sont représentés
RAG / RAG + JEV
Le deuxième

### Écran 11 (00:50)

![](images/ecran-11-00m50s.jpg)

2 • Après la récupération
PASSAGES RETROUVÉS
B • RÉSILIATION
A • RÉSILIATION
JEV
A • FACTURATION
JEV • ÉVALUE
SE VECTORIELLE
• Qdrant
Exemple oral : 20 candidats ; trois sont représentés
RAG / RAG + JEV

### Écran 12 (01:02)

![](images/ecran-12-01m02s.jpg)

Le passage permet-il de répondre ?
QUESTION + PASSAGE
PASSAGES RETROUVÉS
B • RESILIATION
A • RESILIATION
JEV
A • FACTURATION
JEV • ÉVALUE
REGLES DU CODE
Une question précise, appliquée à chaque passage
RAG / RAG + JEV

### Écran 13 (01:04)

![](images/ecran-13-01m04s.jpg)

Reclasser, puis filtrer
PASSAGES RETROUVÉS
B • RESILIATION
JEV • ÉVALUE
L'ordre change ; les passages écartés sortent du contexte
RAG / RAG + JEV

### Écran 14 (01:08)

![](images/ecran-14-01m08s.jpg)

Sinon : bloquer la génération
PREUVE SUFFISANTE ?
OE
JEV
EV • ÉVALUE
JE
LLM • GÉNÈRE
RÈGLES DU CODE
ARSTENTIOM
Cas sans passage utile → abstention
RAG / RAG + JEV
On ajoute donc

### Écran 15 (01:10)

![](images/ecran-15-01m10s.jpg)

Sinon : bloquer la génération
JEVI
JE
JEV • ÉVALUE
LLM • GÉNÈRE
RÈGLES DU CODE
ABSTENTION
PAS DE CONTEXTE SUFFISANT
Cas sans passage utile → abstention
RAG / RAG + JEV

### Écran 16 (01:12)

![](images/ecran-16-01m12s.jpg)

3 • Après la génération
AFFIRMATIO
JEV
JEV •
V • ÉVALUE
LLM • GÉNÈRE
RÈGLES DU CODE
FIDÉLITÉ * VE
ABSTENTION
PAS DE CONTEXTE SUFFISANT
Comparer les affirmations aux mêmes sources
RAG / RAG + JEV
Le troisième endroit,

### Écran 17 (01:20)

![](images/ecran-17-01m20s.jpg)

Faithfulness • fidélité aux sources
LES MEMES SOURCES
AFFIRMATION + SOURCE
RÉPONSE
JEV
LLM • GÉNÈRE
JEV • VÉRIFIE
RÉPONSE
ODE
FIDÉLITÉ * VÉRITÉ GARANTIE
Une source fausse reste une source fausse
RAG / RAG + JEV

### Écran 18 (01:28)

![](images/ecran-18-01m28s.jpg)

Une probabilité doit être calibrée
0,95 * 95 % DE RÉUSSITE
À CALIBRER SUR TES DONNÉES
Exemple oral • aucune mesure présentée
0,95 reprend l'exemple oral, pas un résultat mesuré
RAG / RAG + JEV

### Écran 19 (01:36)

![](images/ecran-19-01m36s.jpg)

Tester sur tes propres données
RÉFÉRENCE
CAS RÉELS
COMPARER • MESURER LES ERREURS
ABSTENTION
Confronter aux références et mesurer les erreurs
RAG / RAG + JEV

### Écran 20 (01:40)

![](images/ecran-20-01m40s.jpg)

Le RAG peut déjà avoir un reranker
SAGES RETROUVÉS
RERANKER POSSIBLE
B • RESILIATION
A • RÉSILIATION
• FACTURATION
CONTEXTE
SÉLECTIONNÉ
Jev est une option ; le reranking n'est pas exclusif à Jev
RAG / RAG + JEV
Il faut savoir

### Écran 21 (01:42)

![](images/ecran-21-01m42s.jpg)

Le RAG peut déjà avoir un reranker
EMBEDDINGS
PASSAGES RETROUVÉS
RERANKER POSSIBLE
B • RÉSILIATION
A • RESILIATION
A • FACTURATION
CONTEXTE
SÉLECTIONNÉ
Jev est une option ; le reranking n'est pas exclusif à Jev
RAG / RAG + JEV

### Écran 22 (01:46)

![](images/ecran-22-01m46s.jpg)

Récupérer • évaluer • vérifier
EMBEDDINGS
DOCUMENTS
PASSAGES RETROUVES
RERANKER POSSIBLE
B • RÉSILIATION
| A • RÉSILIATION
| A • FACTURATION
LLM -
CONTEXTE
SÉLECTIONNÉ
Trois fonctions distinctes dans le même système
RAG / RAG + JEV
Ce qui est

### Écran 23 (01:50)

![](images/ecran-23-01m50s.jpg)

Récupérer • évaluer • vérifier
EMBEDDINGS
JEV • OPTIONNEL
DOCUMENTS
PASSAGES RETROUVÉS RERANKER POSSIBLE
| B • RÉSILIATION
| A • RESILIATION
| A • FACTURATION
RÉPONSE
LLM • GÉNÈRE
CONTEXTE
BASE VECTORIELLE
SÉLECTIONNÉ
@ Qdrant
PASSAGES RETROUVÉS
JEV • ÉVALUE
LLM • GÉNÈRE
RÉPONSE
JEV - VÉRIFIE
RÉGLES DU CODE
BASE VECTORIELLE
ABSTENTION
Trois fonctions distinctes dans le même système
RAG / RAG + JEV

### Écran 24 (01:56)

![](images/ecran-24-01m56s.jpg)

REJOINS NOTRE
COMMUNAUTÉ
(+5,7K MEMBRES)
FAIS-MOI SIGNE EN
COMMENTAIRE
