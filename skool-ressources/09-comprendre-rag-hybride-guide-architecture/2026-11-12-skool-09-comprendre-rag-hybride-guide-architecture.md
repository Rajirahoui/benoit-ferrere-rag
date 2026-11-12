Source : https://www.skool.com/growthsystemes/classroom/5a70d875?md=728bfc0e033d4aec830c1ccff015a026

---
type: ressource-skool
title: "Comprendre RAG Hybride (Guide & Architecture)"
section: "RAG et techniques (ingestion et retrieval)"
communaute: "growthsystemes (Skool) — cours Ressources"
video: "https://www.youtube.com/watch?v=0dzEWmalujo"
duree_video: 0m08s
capture: 2026-11-12
pdf: [guide-hybrid-rag.pdf]
tags: [skool, raw, ressource]
---

# Comprendre RAG Hybride (Guide & Architecture)

> Ressource brute — couche `raw/`, **immuable**. Texte sous la vidéo + contenu des PDF joints (pdftotext).
> Citation dans le wiki : `(source: [[2026-11-12-skool-09-comprendre-rag-hybride-guide-architecture]] p. N)`

---

## Texte sous la vidéo

_(aucun texte sous la vidéo)_

---

## PDF : Guide RAG Hybride + Architecture

Fichier : [guide-hybrid-rag.pdf](guide-hybrid-rag.pdf) · 15 pages

### Page 1

GROWTHSYSTEMES / GUIDE

HYBRID RAG

GUIDE OPÉRATIONNEL

HYBRID RAG
RETROUVER LA CLAUSE
ACTIVE AUTORISÉE.
Un agent support cherche B24-A. Citer B24-B peut envoyer un client
vers la mauvaise règle de paiement.

01

02

03

Une référence, un montant,
une règle qui ne doit pas
changer.

Une formulation métier, un
synonyme, un besoin exprimé
autrement.

Les documents que cette
personne peut réellement
consulter.

MOTS

SENS

DROIT

Benoit Ferrere
Systèmes IA de production

01

### Page 2

LE CAS FIL ROUGE

B24-A / B24-B

B24-A PEUT PERDRE
FACE À B24-B.
LE PIÈGE D’UNE RÉPONSE PLAUSIBLE

Question : « Quelle règle s’applique à l’article B24-A du contrat client ?
»
RECHERCHE DE SIMILARITÉ SEULE

HYBRID RAG

B24-B ressemble à B24-A.

B24-A reste visible.

Les deux clauses parlent de délai et de
pénalités. B24-B est proche, mais
répond à une autre référence.

Le système conserve la référence B24A, vérifie le périmètre puis compare le
contenu des passages candidats.

RÉPONSE PLAUSIBLE

RÉPONSE CITÉE

mauvais article : B24-B

B24-A, version active

Une réponse peut être parfaitement formulée et pourtant s’appuyer sur le mauvais contrat.

GROWTHSYSTEMES / HYBRID RAG

02

### Page 3

LA LIMITE FONDAMENTALE

RECHERCHE VECTORIELLE

LE SENS NE CONTIENT PAS
TOUTES LES CONTRAINTES.
LE SENS NE PORTE PAS TOUTES LES RÈGLES

La recherche vectorielle transforme la question et le texte en
vecteurs. Elle rapproche le sens, sans décider de chaque règle
métier.

Les vecteurs rapprochent « pénalité » et « indemnité ». Sous
l’image, le point important : ils ne choisissent ni B24-A, ni le client,
ni le droit de consulter.

CITATION : QUERY-DOCUMENT RELEVANCE, ARXIV:2508.21038

03

### Page 4

AVANT LES MOTS TECHNIQUES

RAG

UN RAG CHERCHE
AVANT DE RÉPONDRE.
COMMENT LA RÉPONSE EST PRÉPARÉE

Le modèle ne lit pas tout le corpus. Il reçoit quelques passages
sélectionnés, aussi appelés chunks, puis rédige à partir d’eux.
UTILISATEUR

« QUELLE RÈGLE S’APPLIQUE À B24-A ? »
1. CHUNKS CANDIDATS

2. CONTEXTE FINAL

La recherche remonte des passages qui
peuvent aider.

Seuls les passages retenus sont transmis
au modèle avec leur source.

B24-B · délai de paiement

Contrat client v4 · art. B24-A · p. 18

B24-A · pénalités de retard

B24-A · échéance

Annexe · indemnisation

Le fil rouge compare B24-A et B24-B : garder le bon article, dans la
bonne version, pour la bonne personne.

GROWTHSYSTEMES / RAG

04

### Page 5

PREMIER SIGNAL

RECHERCHE LEXICALE

BM25 GARDE
LES MOTS QUI COMPTENT.
QUAND LES MOTS DOIVENT RESTER IDENTIQUES

BM25 est un classement lexical : il place les documents selon les
mots de la question qu’ils contiennent, sans laisser une simple
répétition dominer le résultat.
UTILISATEUR

« QUEL PLAFOND S’APPLIQUE À B24-A ? »

MOTS TROUVÉS
+ RARETÉ
+ LONGUEUR
RAISONNABLE
BM25 CLASSE

DOCUMENTS
AVEC « B24-A »

DOCUMENTS
QUI PARLENT
DE PLAFOND

B24-A
PERTINENT

CE QUE LE
MOTEUR LIT

Un mot rare compte davantage. Répéter dix
fois le même mot ajoute peu de poids. Un
document long ne gagne pas juste parce
qu’il contient plus de texte.

TEXTE INDEXÉ

MÉTADONNÉES

Article B24-A · plafond · paiement

tenant · rôle · version

Les métadonnées limitent le corpus avant le score. BM25 classe le texte restant.

FORMULE BM25, VERSION LISIBLE

SCORE = Σ

MOT TROUVÉ × RARETÉ
RÉPÉTITION PLAFONNÉE + LONGUEUR

Cette lecture vient des travaux Okapi de Stephen Robertson : un terme rare pèse plus, ses
répétitions saturent, et la longueur ajuste la comparaison entre documents.

SOURCE : ROBERTSON, BM25 ET IDF

05

### Page 6

DEUXIÈME SIGNAL

RECHERCHE VECTORIELLE

UNE DEMANDE PEUT
CHANGER DE FORMULATION.
QUAND LA FORMULATION CHANGE

01 · TRANSFORMER LA
PHRASE

UNE PHRASE
DEVIENT
UN VECTEUR.

QUESTION

« Que risque le
fournisseur en
retard ? »

Le moteur transforme la
question et chaque passage
en vecteurs, des listes de
nombres. Ils placent des
formulations proches dans le
même espace.

LA DISTANCE
RAPPROCHE LE
SENS.

La question rejoint le groupe «
pénalités, retard, échéance ».
B24-A devient proche même
si la phrase ne reprend aucun
mot identique.

SOURCE : NVIDIA HYBRID SEARCH

→

[ 0,18 · 0,42 ·
0,07 · … ]

dimension 2

02 · COMPARER LES VOISINS

VECTEUR

annexe
réparation

QUESTION
B24-A
retard
B24-B
indemnité

groupe proche
retard · pénalité

groupe distant
réparation

dimension 1

06

### Page 7

LES DEUX SIGNAUX ENSEMBLE

HYBRID SEARCH

HYBRID SEARCH
GARDE LES DEUX.
LA MÊME QUESTION PRODUIT DEUX LISTES

Une liste lexicale protège B24-A. Une liste vectorielle protège la
formulation métier. Elles ne résolvent pas la même erreur.

LISTE LEXICALE
01

B24-A · pénalités

02

B24-A · échéance

03

B24-B · pénalités

FUSIONNER LES RANGS

LISTE VECTORIELLE
mot exact

01

02

03

B24-B · délai et indemnité
B24-A · conséquences
de retard

sens

Annexe · réparation

CANDIDAT RENFORCÉ

L’hybride garde deux listes de candidats complémentaires avant la
décision.

SOURCE : NVIDIA HYBRID SEARCH

07

### Page 8

AVANT LA PERTINENCE

DROITS ET PÉRIMÈTRE

LA RECHERCHE COMMENCE
PAR LE DROIT.
UNE RECHERCHE COMMENCE PAR UNE LIMITE

Avant de comparer les textes, le système détermine quels documents
cette personne est autorisée à voir.

CONTR AT CLIEN T · ACTIF
RÉF. C-2025- 04

ACME FRANCE

STATUT ACTIF

ARTICLE B24-A
PÉNALITÉS DE
RETARD
Ce contrat est conclu pour ACME
FRANCE . Son tenant isole les
documents des autres
organisations.
Le rôle JURIDIQUE peut consulter
cette clause et les documents
reliés.
La clause applicable est la
VERSION 4 , issue du CONTRAT
SIGNÉ .

TENANT

Empêche un passage d’un autre
client d’entrer dans la recherche.

PERMISSION

Détermine qui a le droit de voir ce
passage.

VERSION

Écarte une clause remplacée.

SOURCE

Différencie un contrat signé d’un
brouillon.

CONTRÔL E : B24-A · VERSION ACTIVE · P. 18

SOURCE : QDRANT FILTERING

08

### Page 9

ARCHITECTURE HYBRID RAG

DÉCISIONS DANS L’ORDRE

D’ABORD LE CORPUS.
ENSUITE LE CLASSEMENT.
LE SCHÉMA DE CONSTRUCTION

Chaque étape réduit une erreur ou rend son origine vérifiable.
01 · DÉFINIR LE CORPUS

PERSONNE

+

TENANT

+

DROIT

+

VERSION

Ne garder que le contrat
actif et autorisé.

02A · LEXICAL

02B · VECTORIEL

Référence exacte.

Formulation proche.

B24-A

03 · DÉCIDER

retard de paiement

RANGS → CONTEXTE → CITATION
RRF, puis reranking si le rang mesuré l’exige.

LECTURE MÉTIER

B24-A reste actif, autorisé et cité.

GROWTHSYSTEMES / ARCHITECTURE HYBRID RAG

LECTURE INGÉNIERIE

Mesurer la couche où B24-A disparaît.

09

### Page 10

FUSION DES SIGNAUX

RRF

RRF FUSIONNE
LES RANGS.

DEUX RANGS, UNE LISTE DE CANDIDATS

Le score lexical et le score vectoriel ne racontent pas la même chose.
Les additionner ou les moyenner revient à comparer deux unités
différentes.
LEXICAL

VECTORIEL

Score 14,2

Score 0,92

01

B24-A · pénalités

01

B24-B · indemnité

02

B24-B · pénalités

03

B07 · garantie

03

B06 · clause plafond

04

B31 · délai

04

B31 · conséquence

05

Annexe · remise

05

B12 · intérêts

06

B19 · plafond

06

B18 · coût

AU LIEU DE COMPARER LES SCORES

Comparer les positions.
B24-A EST VISIBLE DANS LES DEUX LISTES

02

B24-A · retard

RANG 1 pèse plus que
RANG 2

Chaque liste ajoute une petite part
selon la position du candidat.

CANDIDAT RENFORCÉ

RRF peut faire remonter B24-A s’il est déjà présent dans les deux
listes.
Vérifier ce gain de rang sur un jeu de questions métier. La constante RRF et le nombre de candidats restent des
hypothèses à tester.

SOURCE : ELASTIC RRF, NVIDIA HYBRID SEARCH

10

### Page 11

PRÉCISION FINALE

RERANKING

LE RERANKER
RÉORDONNE.
TRIER APRÈS AVOIR RÉCUPÉRÉ

Il relit la question avec chaque passage candidat et les trie par
pertinence précise avant d’envoyer un contexte court au modèle.
B24-B · délai de paiement

01 · B24-A pénalités

B24-A · pénalités pour retard

02 · B24-A échéance

Annexe · indemnisation

B24-A · échéance

→
QUESTION +
PASSAGE

03 · B24-B délai

04 · Annexe

Un reranker améliore l’ordre des candidats. Il ne peut pas faire
apparaître un document absent de la recherche initiale.
Ajoute-le si les bons passages sont déjà présents mais mal placés. Mesure le gain de citation correcte face à la
latence supplémentaire.

SOURCE : NVIDIA QUERY TO ANSWER, BAAI BGE RERANKER

11

### Page 12

CE QUE CHAQUE COUCHE PROUVE

CONTRAT DE RECHERCHE

UN DOCUMENT ABSENT
NE PEUT PAS ÊTRE SAUVÉ.
LA DERNIÈRE LIMITE DU RERANKING

Le reranking peut améliorer un ordre. Il ne corrige ni une référence
perdue, ni un filtre absent, ni un document qui n’est jamais entré dans
les candidats.

RÉFÉRENCE

B24-A doit apparaître dans la
récupération.

PÉRIMÈTRE

B24-A doit être autorisé pour
cette personne.

ORDRE

B24-A doit gagner sa place dans
le contexte final.

SOURCE

La réponse cite « Contrat client
v4, art. B24-A, p. 18 »

GROWTHSYSTEMES / HYBRID RAG

Vérifier la présence de B24-A parmi les candidats
avant de regarder la réponse du modèle.

Appliquer tenant, rôle, version et source avant les
classements lexical et vectoriel.

Utiliser RRF ou reranking seulement si le
problème observé est un mauvais ordre.

La citation localise le passage. La trace explique
pourquoi il a été retenu.

12

### Page 13

CONSTRUIRE SANS EMPILER

CHOIX D’ARCHITECTURE

UNE COUCHE A
UN ÉCHEC À TRAITER.

AJOUTER SEULEMENT CE QUI CORRIGE UNE ERREUR

ÉCHEC 01

ÉCHEC 02

ÉCHEC 03

B24-A N’APPARAÎT
PAS.

Le système comprend la
question, mais perd une
référence, un numéro ou
un terme réglementaire.

SIGNAL À AJOUTER :
lexical

LE BON PASSAGE
EST MAL CLASSÉ.

Les candidats sont
utiles, mais un passage
secondaire dépasse le
passage qui répond
réellement.

COUCHE À TESTER :
RRF ou reranking

UNE RÉPONSE SORT
DU PÉRIMÈTRE.

Le contenu est
pertinent, mais
appartient à un autre
client, une ancienne
version ou un rôle non
autorisé.

RÈGLE À APPLIQUER :
droits avant
recherche

GROWTHSYSTEMES / ARCHITECTURE HYBRID RAG

Vérifier B24-A parmi les
candidats.

Uniquement si le mauvais
ordre est mesuré.

Conserver la trace du
filtre.

13

### Page 14

POUR ALLER PLUS LOIN

RESSOURCES & ARTICLES

RESSOURCES
& ARTICLES.

SOURCES QUI EXPLIQUENT LES MÉCANISMES

Chaque ressource approfondit une décision de cette architecture.

01

02

03

04

05

NVIDIA
RAG Blueprint · Hybrid Search
Combiner recherche lexicale, vectorielle et fusion dans un pipeline RAG.
Elastic
· Reciprocal Rank Fusion
Fusionner deux classements selon leur rang.
Qdrant · Filtering

Exprimer les limites métier avant la recherche vectorielle.

NVIDIA
· Query to Answer
Récupérer les candidats, reranker, générer une réponse citée.
BAAI · BGE Reranker

Évaluer la pertinence d’une question et d’un passage ensemble.

GROWTHSYSTEMES / RESSOURCES & ARTICLES

LIRE

LIRE

LIRE

LIRE

LIRE

14

### Page 15

GROWTHSYSTEMES

DÉCISION SUIVANTE

UNE RECHERCHE UTILISÉE POUR
DÉCIDER
DOIT RESTER VÉRIFIABLE.
SYSTÈMES IA DE PRODUCTION

DÉCOUVRIR NOTRE PLATEFORME

growthsystemes.com

BENOIT FERRERE / GROWTHSYSTEMES

15
