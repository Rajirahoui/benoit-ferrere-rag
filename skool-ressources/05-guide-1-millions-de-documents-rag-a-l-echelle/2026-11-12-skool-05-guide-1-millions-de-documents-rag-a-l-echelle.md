Source : https://www.skool.com/growthsystemes/classroom/5a70d875?md=6ee228bb8ed5464f857da97a05ae961b

---
type: ressource-skool
title: "Guide : 1 Millions de documents - RAG à l'échelle?"
section: "Ressources"
communaute: "growthsystemes (Skool) — cours Ressources"
video: "https://www.youtube.com/watch?v=NgGvKlGC8fk"
duree_video: 0m07s
capture: 2026-11-12
pdf: [scaler-rag-1-million-documents.pdf]
tags: [skool, raw, ressource]
---

# Guide : 1 Millions de documents - RAG à l'échelle?

> Ressource brute — couche `raw/`, **immuable**. Texte sous la vidéo + contenu des PDF joints (pdftotext).
> Citation dans le wiki : `(source: [[2026-11-12-skool-05-guide-1-millions-de-documents-rag-a-l-echelle]] p. N)`

---

## Texte sous la vidéo

_(aucun texte sous la vidéo)_

---

## PDF : Guide  - RAG pour 1M de documents

Fichier : [scaler-rag-1-million-documents.pdf](scaler-rag-1-million-documents.pdf) · 22 pages

### Page 1

GROWTHSYSTEMES

SCALER UN RAG
SUR 1 MILLION
DE DOCUMENTS
GUIDE SYSTÈMES IA DE PRODUCTION

Ingestion, indexation, retrieval, cache et monitoring sans
reconstruire le système à chaque erreur.

CADRE OPÉRATIONNEL

Benoit Ferrere

GROWTHSYSTEMES / GUIDE RAG

INGESTION · INDEX · RETRIEVAL
CACHE · EVALS · TRACING

01

### Page 2

UN MILLION DE FICHIERS
N’EST PAS LE VOLUME RÉEL
REFRAMING

01

Le système paie les chunks, les versions, les permissions, les replicas et les requêtes.

Compte les unités qui travaillent, pas les fichiers stockés.

Un fichier peut produire des dizaines de chunks, plusieurs versions et plusieurs écritures d’index.

CHUNK

Regroupement de texte créé pour la
recherche. Sa taille dépend du
document et du besoin.

EMBEDDING

Vecteur qui encode des
caractéristiques apprises pour
comparer deux textes.

REPLICA

Copie d’une partition de données
sur un autre serveur pour la
disponibilité ou le débit.

1M

20 à 100 M

×N

Un chiffre métier. Peu utile
seul pour dimensionner le
retrieval.

Hypothèses : 20 ou 100
chunks moyens par
document, à mesurer sur le
corpus.

Index actif, candidat,
rollback, réplication et
snapshots.

DOCUMENTS

SCÉNARIOS DE POINTS

VERSIONS ET REPLICAS

documents × chunks moyens × variantes
vectorielles

= VOLUME OPÉRATIONNEL

APPROCHE NAÏVE

Dimensionner sur le nombre de PDF
Réindexer sur chaque changement
Mélanger contenu et permissions

INSIGHT

DÉCISION PRODUCTION

Mesurer points et requêtes
Versionner sans dupliquer inutilement
Filtrer les permissions au moment de la
recherche

Une modification de permission ne doit pas provoquer 100 millions
de nouveaux embeddings.

Sources : calcul Growthsystemes · Qdrant, multitenancy

02

### Page 3

ARCHITECTURE D’UN RAG À L’ÉCHELLE
ARCHITECTURE

02

Préparer les documents, construire l’index et répondre aux utilisateurs sont trois
responsabilités séparées.

PIPELINE DOCUMENTAIRE

PIPELINE D’INDEXATION

WORKERS

Lit, OCRise et normalise les
sources hors requête.

Transforme les documents en chunks, embeddings
et objets recherchables. Le bloc « Memory pipeline »
du schéma désigne cette chaîne, pas une mémoire
de chatbot.

Chaque worker traite un document ou
un lot indépendant. Plusieurs workers
avancent en parallèle sans confondre
leurs états.

Pourquoi séparer : un document peut échouer, être repris ou réindexé sans bloquer les
questions utilisateurs. Le chemin utilisateur filtre, cherche, reranke et répond sur un index
déjà prêt.

INVARIANT

Aucun parsing, OCR ou embedding pendant la requête utilisateur.

Sources : NVIDIA RAG Blueprint · Schéma Growthsystemes fourni

03

### Page 4

LE CLIENT NE DOIT JAMAIS ATTENDRE L’OCR
INGESTION HORS REQUÊTE

03

Les travaux longs, variables et faillibles restent hors du chemin synchrone.

Le serving lit un état prêt. Il ne fabrique pas cet état.
L’isolation protège latence, disponibilité et budget.

PARSING

Extraire texte, titres, tableaux et
structure d’un fichier.

OCR

Lire les caractères présents dans
une image ou un scan.

INDEX

Structure optimisée pour retrouver
vite les passages utiles.

ASYNCHRONE

Stockage

›

Parsing / OCR

›

Chunking

›

Index

REQUÊTE

Question

›

Permissions

›

Recherche

›

Réponse

CE QUI VARIE

Format et qualité des documents

CE QUI DOIT RESTER STABLE
Latence du chemin de requête

Durée OCR et parsing
Coût d’embedding

Version du corpus interrogé
Permissions évaluées

Disponibilité des fournisseurs

Provenance des passages

ACTION

Expose un statut documentaire : reçu, traité, prêt, en erreur ou
supprimé.

Sources : NVIDIA, continuous ingestion · Unstructured, chunking

04

### Page 5

UNE ERREUR NE RELANCE PAS LE MILLION
PIPELINE REPRENABLE

04

Chaque étape produit un état durable, vérifiable et rejouable.

Exemple : le document 742 381 échoue pendant l’embedding.

Son OCR, son parsing et ses 36 premiers chunks sont déjà validés. Le worker reprend au chunk en
erreur, pas au document 1.

OCR
sortie durable

›

CHUNKS 1 À 36
indexés

CLÉ DÉTERMINISTE

source_id · document_hash

INVARIANT

Rejouer la même opération produit
le même état final, sans doublon.

›

›

timeout embedding

IDEMPOTENCE

Identifiant calculé depuis le
document, son contenu, l’étape et la
configuration. Même entrée, même
clé.

1. Entrée identifiée

›

CHUNK 37

2. Sortie persistée
output_uri · checksum

REPRISE
chunk 37
seulement

CHECKSUM

Empreinte vérifiée après écriture
pour détecter une sortie incomplète
ou corrompue.

›

3. Reprise enregistrée
étape · position · statut

Même clé, même effet durable, aucun doublon.

Sources : Temporal, activities · Amazon SQS, DLQ · S3, delivery semantics

05

### Page 6

LE MÊME PDF DEUX FOIS NE CRÉE PAS DEUX
FOIS LE TRAVAIL
PIPELINE VERSIONNÉ

05

La pipeline reconnaît un contenu identique et isole une modification locale.
SHA-256

Fonction qui transforme un contenu
en empreinte. Même contenu,
même empreinte.

HASH DOCUMENT

Dit si le fichier logique a changé
depuis son dernier traitement.

PDF REÇU UNE DEUXIÈME FOIS
SHA-256 = A71F
Hash déjà connu : aucune relance de parsing,
OCR, chunking ou embedding.

HASH CHUNK

Dit quel passage précis peut être
réutilisé ou doit être recalculé.

PDF MIS À JOUR
A

inchangé

B2

modifié

C

inchangé

D

nouveau

Réutiliser A et C. Indexer seulement B2 et D.

0 TRAVAIL

La granularité exige des frontières de chunks stables.

Si l’ajout d’une phrase décale tous les chunks, la comparaison devient fragile. Utilise texte normalisé,
section et identifiant stable. Sinon, retraite le document entier de façon sûre.

LE CONTENU CHANGE

Comparer les hashes de chunks puis upserter les
passages ajoutés ou modifiés.

CLÉ D’ÉTAPE

LES PERMISSIONS CHANGENT

Mettre à jour l’ACL et les métadonnées. Aucun
nouvel embedding.

SHA-256(source_id + document_hash + pipeline_version + étape)

Sources : Unstructured, identifiants déterministes · LlamaIndex, document hashing · Qdrant, upsert

06

### Page 7

LE NOMBRE DE CHUNKS ET LEUR DIMENSION
FONT L’ÉCHELLE
VOLUME ET COÛT

06

Un million de PDF peut devenir 20 ou 100 millions de vecteurs. Les octets du corpus
source et l’index actif sont deux coûts différents.

vecteurs × dimensions × 4 octets en Float32

TAILLE BRUTE

DIMENSION

FLOAT32

Nombre de valeurs du vecteur.
Doubler la dimension double sa
taille brute.

INDEX ACTIF

Format courant où chaque valeur
occupe 4 octets.

Vecteurs, graphes ANN, payloads et
replicas servis par le moteur. Il
coûte plus que le vecteur brut.

DIMENSION

20 M VECTEURS

100 M VECTEURS

768

61,44 Go

307,20 Go

1024

81,92 Go

409,60 Go

1536

122,88 Go

614,40 Go

3072

245,76 Go

1 228,80 Go

4096

327,68 Go

1 638,40 Go

COÛT DES PDF SUR SCALEWAY

Paris, Standard Multi-AZ, 0,01606 € par
Go et par mois au 05/08/2026.

0,5 Mo par PDF

500 Go ≈ 8,03 €/mois

10 Mo par PDF

10 To ≈ 160,60 €/mois

25 Mo par PDF

25 To ≈ 401,50 €/mois

Ces scénarios illustrent le stockage objet des sources, hors calcul, OCR, trafic, moteur vectoriel, index, replicas et snapshots. Mesure le volume réel.

Plus de dimensions ne garantit pas plus de pertinence.

Choisis le modèle sur ton jeu d’évaluation. La requête et les chunks doivent être encodés par le même
modèle et dans le même espace vectoriel. Sinon leurs distances ne sont pas cohérentes.

DÉCISION

Même modèle d’embedding à l’ingestion et à la requête. Nouvelle
dimension, nouvel index.

Sources : Qdrant, types de vecteurs · NVIDIA, changement de modèle · Scaleway Storage Pricing

07

### Page 8

BATCHER LE CALCUL, ISOLER LE RISQUE
EMBEDDINGS ET PARTITIONNEMENT

07

Le tenant, le volume et la sensibilité déterminent le placement.

Une file distribue les lots à plusieurs workers.

Chaque worker prend un lot indépendant, génère ses embeddings puis écrit des identifiants stables.
Ajouter des workers augmente le débit sans mélanger les tenants.

BATCH

Lot de travaux exécutés ensemble
pour réduire le coût unitaire.

TENANT

Client ou organisation dont les
données doivent rester isolées.

PARTITION

Zone de stockage et de calcul
dédiée à un périmètre.

PARALLÈLE

Queue

›

Workers

›

Lots modèle +
dimension

›

Upsert

CONTRÔLE

Quota tenant

›

Rate limit API

›

Retry ciblé

›

DLQ

TAILLE DU LOT

Mesurée selon mémoire,
limite du fournisseur et
latence acceptable.

ACTION

ÉCRITURE STABLE

Un chunk garde le même ID.
Un retry met à jour, il ne
duplique pas.

PLACEMENT

Mutualisé pour petits tenants,
partition ou collection dédiée
si volume ou risque l’exige.

Batch par modèle et dimension. Observe débit, erreurs, saturation
et retard par worker.

Sources : Qdrant, partitions · Qdrant, bulk upload

08

### Page 9

CONSTRUIRE À CÔTÉ, BASCULER EN UNE
OPÉRATION
RÉINDEXATION SANS COUPURE

08

Un index candidat devient actif après validation, jamais pendant sa construction.

ALIAS LECTURE

HORS TRAFIC

INDEX ACTIF

DOUBLE
ÉCRITURE
VALIDER
BASCULE
ATOMIQUE

sert le trafic
version N
rollback connu

ALIAS

Nom stable qui pointe vers la
version d’index à servir.

1. CONSTRUIRE

Backfill, double écriture et
suivi du retard.

INDEX CANDIDAT

DOUBLE ÉCRITURE

Envoyer les changements vers
l’ancien et le nouvel index pendant
la transition.

2. VALIDER

Comptage, échantillons, ACL,
qualité et latence.

backfill borné
version N+1
tests de parité

ROLLBACK

Revenir rapidement à la version
précédente si la validation échoue.

3. BASCULER

Alias atomique, surveillance,
rollback si seuil dépassé.

Rollback = remettre l’alias sur N.

La copie N reste intacte pendant la fenêtre de validation.

INVARIANT

Aucune requête ne lit un index partiellement construit.

Sources : Elastic Aliases · Qdrant Collections

09

### Page 10

LA SÉCURITÉ FILTRE AVANT LA PERTINENCE
RÉDUIRE AVANT CHERCHER

09

Le moteur cherche uniquement dans le corpus que l’identité peut consulter.

IDENTITÉ

PÉRIMÈTRE

FILTRES

RECHERCHE

user · service · session

tenant · groupes · rôles

ACL · type · date · état

lexical · dense · rerank

ACL

Liste qui décide qui peut voir quelle
ressource.

MÉTADONNÉES

Informations de contexte : tenant,
type, date, statut et origine.

FAIL CLOSED

Une ACL absente, périmée ou ambiguë bloque le
passage. Aucune dégradation possible sur la
sécurité.

BM25

Recherche par mots, fréquence et
rareté. Forte sur les termes exacts.

DENSE

FAIL CLOSED

Bloquer par défaut quand
l’autorisation ne peut pas être
prouvée.

ACL DÉCOUPLÉE

Le texte et son embedding restent stables. Le
filtre d’autorisation évolue séparément.

Recherche par proximité de sens
grâce aux embeddings.

RRF

Fusionne deux classements par leur
position plutôt que par des scores
incompatibles.

Filtrer réduit aussi le coût.

Moins de partitions lues, moins de candidats, reranking plus court et contexte plus propre.

INVARIANT

Chaque chunk porte provenance, tenant, permissions, version
source et version index.

Sources : Qdrant, multitenancy · Recommandation Growthsystemes

10

### Page 11

POURQUOI COMBINER FILTRES, BM25 ET
EMBEDDINGS
RECHERCHE HYBRIDE

10

La pertinence vient de signaux complémentaires. Aucun signal unique ne couvre
permissions, termes exacts et proximité de sens.

Un seul vecteur dense par document
ne peut pas représenter toutes les
combinaisons possibles de
pertinence. Le dense reste utile, mais
il doit être évalué comme un signal
parmi d’autres.

1. PERMISSIONS ET
MÉTADONNÉES

Réduire au corpus autorisé, au
bon tenant, type, état et
intervalle de dates.

2. BM25

3. DENSE

4. RRF

Retrouver codes, noms
propres, références et
formulations exactes.

Retrouver paraphrases,
intentions proches et
vocabulaire différent.

Fusionner les deux listes par
leur rang, sans comparer
directement des scores
incompatibles.

RRF signifie Reciprocal Rank Fusion.

Chaque document gagne des points selon sa position dans chaque liste. Un document bien classé par
BM25 et par le dense remonte. RRF fusionne des classements, il ne relit pas le texte.

ACTION

Teste séparément identifiants exacts, jargon métier, synonymes
et questions longues.

Sources : Google DeepMind, LIMIT, figure 1, CC BY 4.0 · Elastic, hybrid search · Papier original RRF

11

### Page 12

RRF FUSIONNE. LE RERANKER RÉORDONNE.
RERANKING ET CONTEXTE

11

Le reranker relit la même requête avec chaque candidat déjà trouvé, puis change leur
ordre.

REQUÊTE : « Quelle procédure autorise un remboursement supérieur à 10 000 € ? »

AVANT RERANKING

APRÈS RERANKING

Retrieval : pile de candidats

Lecture requête + candidat

01

Procédure finance : seuil 10 000 €,
validation directeur

02

FAQ remboursements

03

Guide notes de frais

FAQ remboursements

04

Procédure cartes bancaires

Procédure finance : seuil 10 000 €,
validation directeur

05

Contrat fournisseur

01

Guide notes de frais

02

Procédure cartes bancaires

03

Contrat fournisseur

04

05

RETRIEVAL

Trouve un ensemble assez large
pour ne pas rater la preuve.

RÉORDONNE
LES MÊMES
CANDIDATS
›

RERANKING

Attribue un nouveau score aux
candidats avec la requête complète.

CONTEXTE FINAL

Garde peu de passages,
dédupliqués, sourcés et divers.

Absent de la première pile = impossible à sauver.

Un reranker améliore l’ordre. Il ne retrouve jamais un document que BM25 ou le dense n’ont pas proposé.

DÉCISION

Élargir les candidats avant reranking, puis borner le contexte final
selon les tests.

Sources : NVIDIA, query to answer · BERT passage re-ranking

12

### Page 13

METTRE LE CACHE AU PLUS PRÈS DU
TRAVAIL COÛTEUX
CACHES À L’ÉCHELLE

12

Chaque cache économise une étape différente. Sa clé et son invalidation doivent
décrire exactement cette étape.
NIVEAU

CLÉ MINIMALE

INVALIDER QUAND

GAIN

Parsing

source_hash + parser_version

source ou parser change

évite OCR et extraction

Embedding

chunk_hash + modèle + dimension

texte ou modèle change

évite le calcul vectoriel

Retrieval

tenant + droits + index + query

ACL, index ou filtre change

évite la recherche

Réponse

retrieval + prompt + modèle + contexte

un composant change

évite recherche et génération

NAMESPACE

Préfixe qui sépare tenants,
environnements et versions dans un
cache partagé.

ÉCRIRE

Stocker valeur, version, date
et provenance. Refuser une
clé incomplète.

À L’ÉCHELLE

TTL

Durée maximale d’une entrée. C’est
une sécurité secondaire, pas une
preuve de fraîcheur.

INVALIDER

Publier un événement lors
d’un changement. Le TTL
limite les entrées oubliées.

INVALIDATION

Suppression déclenchée par un
changement de source, d’ACL,
d’index ou de configuration.

MESURER

Hit rate, âge, latence
économisée, octets et
réponses rejetées car
périmées.

Cache partagé, namespace par tenant, invalidation par événement
et TTL de sécurité.

Sources : RedisVL, cache et embeddings · RFC 9111

13

### Page 14

RAPIDE MAIS INTERDIT RESTE UN INCIDENT
CACHE SÛR

13

La clé doit représenter le droit de voir, la version interrogée et la configuration qui a
produit la réponse.
tenant + permission_fingerprint + acl_version + index_version + retriever_version + query +
filters + top_k
EMPREINTE DE PERMISSIONS

Résumé stable des droits de
l’utilisateur au moment de la
requête.

VERSION D’INDEX

Corpus exact utilisé pour produire le
résultat.

CACHE RETRIEVAL

TOP K

Nombre de candidats gardés à une
étape donnée, choisi par mesure.

CACHE RÉPONSE

IDs et hashes de chunks
version index

tout le cache retrieval
prompt et policy

filtres complets
scores et rangs

modèle
contexte conversationnel

Permission modifiée : invalidation immédiate.

La durée de vie ne remplace jamais une version de permission. Une entrée ambiguë est recalculée.

TENANT

Empêche le mélange de
clients.

INVARIANT

PERMISSIONS

Empêche la réutilisation entre
groupes.

VERSIONS

Empêche une réponse
périmée.

Si la clé ne prouve pas l’autorisation et la fraîcheur, le cache doit
manquer.

Sources : RFC 9111 · Recommandation Growthsystemes

14

### Page 15

RECONSTRUIRE CHAQUE DÉCISION
TRACER UNE RÉPONSE

14

Une réponse utile doit rester explicable après le changement du corpus ou du modèle.

ENTRÉE

RETRIEVAL

CONTEXTE

SORTIE

tenant · identité ·

filtres · index ·

chunks · versions ·

modèle · prompt ·

query · permissions

candidats · scores

citations · dedup

réponse · coût · latence

TRACE

Ensemble d’étapes instrumentées et
reliées pour suivre une opération.

PROVENANCE

Source, version et passage qui
soutiennent une affirmation.

DEBUG TECHNIQUE

LATENCE

Temps consommé par chaque
étape, pas seulement le total.

AUDIT MÉTIER

Quel filtre a éliminé le document ?
Quel index a été lu ?
Quels passages ont été envoyés ?

Qui a posé la question ?
Qu’avait-il le droit de voir ?
Quelle source soutient la réponse ?

Où la latence est-elle née ?

Quelle version faisait autorité ?

INVARIANT

Un identifiant de trace relie la requête, la recherche, la génération
et le retour utilisateur.

Sources : OpenTelemetry GenAI · NVIDIA Observability

15

### Page 16

UN CORPUS PEUT VIEILLIR EN SILENCE
SANTÉ DE L’INGESTION

15

Le pipeline reste disponible pendant que suppressions, nouveaux documents ou
formats cassés accumulent du retard.

SAIN

DÉGRADÉ

INDISPONIBLE

Backlog stable, erreurs
bornées, fraîcheur sous
objectif.

Formats en erreur, DLQ
en hausse, suppressions
retardées.

Index incohérent, ACL
non vérifiable ou serving
sans provenance.

BACKLOG

Travaux encore en attente. Son
volume et son âge révèlent le
retard.

DLQ

File isolée des travaux non traités
après les tentatives prévues, à
diagnostiquer ou rejouer.

FLUX

travaux en attente et âge du plus ancien

FRAÎCHEUR

Délai entre un changement source
et sa disponibilité dans la recherche.

INTÉGRITÉ

documents sans chunks

débit par étape et format
nouvelles tentatives et DLQ

chunks sans document parent
sorties vides

temps jusqu’à l’état prêt

suppressions non propagées

Disponibilité ne signifie pas fraîcheur.

Expose l’état dégradé avant que l’utilisateur ne confonde silence et exactitude.

ACTION

Fixe un objectif de fraîcheur par source et mesure le retard de
bout en bout.

Sources : NVIDIA Observability · Amazon SQS, DLQ

16

### Page 17

CHAQUE PUSH DOIT PROUVER QU’IL NE
CASSE PAS LE RAG
QUALITÉ ET CI/CD

16

Un RAG peut répondre tout en récupérant de moins bonnes preuves. Sépare retrieval,
génération et comportement système.

Golden dataset = définition versionnée de ce que « bon »
signifie.

Chaque cas contient une question réelle, le tenant, les permissions, les documents ou chunks attendus,
une réponse de référence et les cas où le système doit refuser.

PUSH

code + config

›

INDEX TEST

corpus versionné

›

GOLDEN DATASET

questions critiques

RECALL@10

NDCG@10

MRR

FIDÉLITÉ

Parmi les preuves attendues, quelle part apparaît dans
les 10 premiers résultats ? 1 sur 2 = 0,5.
À quel rang arrive la première preuve utile ? Rang 4 =
0,25.

BLOQUER IMMÉDIATEMENT
chunk interdit retourné
preuve critique absente

citation obligatoire manquante

BOUCLE

›

GATE CI

compare baseline

Les preuves les plus utiles arrivent-elles assez haut ? Il
compare l’ordre, pas seulement leur présence.
Quelle part des affirmations est soutenue par le contexte
fourni au LLM ? 3 sur 4 = 0,75.

COMPARER AU BASELINE
qualité du retrieval
fidélité et refus correct
latence p95 et coût

Les échecs réels de production deviennent les prochains cas du
golden dataset.

Sources : Ragas, Pytest et CI · NVIDIA, évaluer un RAG · Langfuse Datasets

17

### Page 18

ACTIVER UNE TECHNIQUE POUR UN ÉCHEC
MESURÉ
ADVANCED RAG

17

Chaque couche gagne un type de requête et ajoute coût, latence et surface de
debug.

TECHNIQUE

ACTIVER SI

ÉVITER SI

PREUVE ATTENDUE

HyDE

requêtes courtes ou
abstraites

termes exacts
dominants

gain de recall sur
cas ciblés

intention ambiguë

budget de requêtes
serré

couverture accrue
sans bruit

questions multiétapes

question atomique

complétude et
traçabilité

lexical enrichi utile

index sparse trop
coûteux

nDCG sur jargon
métier

interaction fine entre
tokens

latence ou stockage
contraints

gain net après coût

corpus longs et
hiérarchiques

documents courts

gain sur questions
globales

Imagine un document réponse, puis cherche des
textes qui lui ressemblent.

Multi-query
Reformule une question en plusieurs recherches
complémentaires.

Décomposition
Découpe une question complexe en sousquestions vérifiables.

SPLADE
Étend la recherche par mots avec des termes
appris par un modèle.

ColBERT
Compare finement les mots de la question avec
ceux du document.

RAPTOR
Organise des résumés en arbre pour naviguer du
global au détail.

Ajoute une seule variable à la fois.

Sinon le gain, la régression et le coût deviennent impossibles à attribuer.

RÈGLE

Baseline simple, hypothèse précise, test ciblé, seuil de gain,
rollback.

Sources : HyDE · SPLADE · ColBERT · RAPTOR

18

### Page 19

LE MODÈLE N’EST PAS LE PREMIER LEVIER
COMPLEXITÉ SOUS PREUVE

18

Les filtres, les données, le retrieval et l’évaluation produisent souvent le premier gain
mesurable.
BASELINE

Version simple qui sert de point de comparaison stable.

GAIN NET

Amélioration de qualité après prise en compte du coût,
de la latence et des nouveaux échecs.

BASELINE

BM25

›

Dense

›

Hybride

PREUVE

Qualité

+

Coût

+

Latence

GARDER

Gain reproductible sur les cas
qui comptent.

RÉVISER

Gain local, coût trop élevé ou
nouveaux échecs.

RETIRER

Aucun gain net face à la
baseline.

Quand le document ne suffit plus, ajoute des relations
gouvernées.

Ontologie devient utile pour temporalité, responsabilités, dépendances et règles qui ne tiennent pas dans
un chunk isolé.

INSIGHT

La complexité doit acheter une capacité mesurée, pas une
impression d’intelligence.

Sources : BEIR · Recommandation Growthsystemes

19

### Page 20

12 INVARIANTS AVANT LE PASSAGE À
L’ÉCHELLE
CHECKLIST PRODUCTION

19

Un invariant est une règle qui doit rester vraie malgré panne, retry, changement de
version ou pic de charge.
01

Ingestion hors requête

02

Reprise ciblée

04

Identifiants déterministes

06

Bascule atomique

08

Cache versionné

10

État dégradé explicite

12

Aucun travail documentaire dans le serving.

03

Une nouvelle tentative ne crée aucun doublon.

Retour à la seule étape invalidée.

05

Fraîcheur et qualité visibles.

Sécurité avant pertinence
ACL fail closed avant retrieval.

Tenant, permissions et index dans la clé.

11

Suppression prouvée

Tombstone puis accusé de chaque index.

Index candidat validé avant trafic.

09

Quarantaine

Un document cassé ne bloque pas le flux.

Document, version, chunk et point traçables.

07

Étapes idempotentes

Réponse reconstruisible

Trace, chunks, citations et versions.

Complexité sous preuve

Chaque couche bat la baseline.

Priorité : ferme les risques irréversibles.

ACL, suppression, duplication et cutover avant optimisation de ranking.

DEMAIN

Choisis trois requêtes réelles et reconstruis chaque réponse de la
source au modèle.
20

### Page 21

PARCOURS DE LECTURE PRIMAIRE
RESSOURCES ET ARTICLES

20

Commence par le pipeline, puis l’index, le retrieval, l’évaluation et la trace.
PIPELINE

NVIDIA RAG Blueprint

OUVRIR

REPRISE

Temporal Activity Definition

OUVRIR

INDEX

Elastic Aliases et Qdrant Collections

OUVRIR

HYBRIDE

Elastic Hybrid Search et RRF

OUVRIR

CACHE

RedisVL Extensions

OUVRIR

EVALS

RAGAS Metrics

OUVRIR

TRACING

OpenTelemetry GenAI

OUVRIR

ADVANCED

HyDE, SPLADE, ColBERT et RAPTOR

OUVRIR

ORDRE

Mesure une baseline sur tes données avant d’adopter une
architecture ou un benchmark fournisseur.
21

### Page 22

GROWTHSYSTEMES

UN RAG À L’ÉCHELLE A BESOIN D’UN
CONTEXTE OPÉRATIONNEL GOUVERNÉ.
DE LA RECHERCHE AU CONTEXTE OPÉRATIONNEL

Ontologie relie documents, données, règles, responsabilités et événements
pour donner aux systèmes IA un contexte exploitable, contrôlable et traçable.

DÉCOUVRIR ONTOLOGIE
growthsystemes.com

GROWTHSYSTEMES / ONTOLOGIE

22
