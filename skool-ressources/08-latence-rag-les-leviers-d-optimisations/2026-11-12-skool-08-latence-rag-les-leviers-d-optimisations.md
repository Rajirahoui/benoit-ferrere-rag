Source : https://www.skool.com/growthsystemes/classroom/5a70d875?md=f4e946a661464d4a83b7fe147125e903

---
type: ressource-skool
title: "Latence RAG - Les leviers d'optimisations"
section: "RAG et techniques (ingestion et retrieval)"
communaute: "growthsystemes (Skool) — cours Ressources"
video: "https://www.youtube.com/watch?v=t0vhSUzh5sw"
duree_video: 0m08s
capture: 2026-11-12
pdf: [optimiser-latence-rag-growthsystemes.pdf]
tags: [skool, raw, ressource]
---

# Latence RAG - Les leviers d'optimisations

> Ressource brute — couche `raw/`, **immuable**. Texte sous la vidéo + contenu des PDF joints (pdftotext).
> Citation dans le wiki : `(source: [[2026-11-12-skool-08-latence-rag-les-leviers-d-optimisations]] p. N)`

---

## Texte sous la vidéo

_(aucun texte sous la vidéo)_

---

## PDF : Guide Optimisation latence RAG

Fichier : [optimiser-latence-rag-growthsystemes.pdf](optimiser-latence-rag-growthsystemes.pdf) · 28 pages

### Page 1

GUIDE D’INGÉNIERIE

2026

RAG / LATENCE / PRODUCTION

OPTIMISER LA LATENCE
D’UN RAG,
COUCHE PAR COUCHE

RAG = génération augmentée par recherche : retrouver des
sources, puis répondre avec elles. Mesurer chaque couche.
Réduire le chemin critique. Garder qualité, fraîcheur et
permissions sous contrôle.

200 MS → 25 MS
RÉSULTAT LOCAL ANNONCÉ

Mesure annoncée dans la vidéo. Protocole non fourni. Ce chiffre ne constitue ni benchmark
universel ni garantie.

GROWTHSYSTEMES

Agentic AI · LLM Ops · systèmes de production

SUITE · LA LATENCE APPARTIENT AU CHEMIN COMPLET

OPTIMISATION LATENCE RAG

01 / 28

### Page 2

THÈSE

OUVERTURE

LA LATENCE APPARTIENT
AU CHEMIN COMPLET.

Le chemin critique est la suite d’étapes dépendantes qui détermine la durée complète. Mesure-le, puis
évite ou réduis le travail qui le compose.

MISS COMPLET

HIT ADMISSIBLE

Requête
↓

Auth + scope
↓

Embedding

Requête +
droits

→

Cache

→

Réponse
validée

↓

Retrieval filtré
↓

Reranking
↓

Un hit est une entrée trouvée puis réutilisée. Il reste admissible
uniquement si versions, droits, fraîcheur et qualité passent les
contrôles.

Contexte
↓

LLM
Un miss signifie qu’aucune entrée valide
ne sert la requête. Le pipeline complet
calcule alors la réponse.

INVARIANT

Le lookup, puis le calcul sur miss et l’écriture validée forment le mécanisme cache-aside.
Publie séparément hits, misses et trafic non éligible.
SOURCE · Redis - travail évité par cache-aside

SUITE · CE QUE TU VAS SAVOIR FAIRE

THÈSE / CHEMIN CRITIQUE

02 / 28

### Page 3

ACQUIS + SOMMAIRE

CARTE

CE QUE TU VAS
SAVOIR FAIRE.

Mesurer le chemin critique, optimiser 5 couches dans l’ordre, puis valider coût, sécurité et retour
arrière.
01 ·
06–18

02 ·
19–20

Réutiliser sous
droits, fraîcheur
et charge

CACHE
RETRIEVAL

RAIL MESURE
04–05

Tracer
Comparer
Choisir

03 · 21

04 ·
22–23

RERANKING
CONTEXTE + LLM

↓

Réduire les
candidats
admissibles
RAIL PROD
25–27

↓
Borner le tri
approfondi

↓

Valider
Chiffrer
Revenir

Réduire tokens
et temps modèle

↓

05 · 24

ACTION · 28

A : Finance ACME

P95

95e percentile

PARALLÉLISME + STREAMING
B : reformulation

Réduire chemin
critique et TTFT

C : Support ACME

D : autre tenant

95 % des requêtes terminent sous ce seuil. Les 5 % restantes constituent les cas lents à
diagnostiquer.

ACL

Règles qui déterminent quels documents un utilisateur peut consulter. Elles filtrent les
candidats avant toute proximité.

TTL

Délai d’expiration. Dans RedisVL il est glissant : chaque candidat retourné par check() le
relance, avant validation métier. La fraîcheur absolue exige version, invalidation ou âge
maximal.

Access Control List

Time To Live

KNN

k nearest neighbors

TTFT

Time To First Token

Retourne les k vecteurs les plus proches après filtre des droits. ANN (Approximate
Nearest Neighbor) accélère cette recherche par approximation.
Temps entre l’envoi de la requête et le premier token reçu. Il mesure l’attente visible,
distincte de la durée totale.

SUITE · UNE TRACE AVANT TOUTE OPTIMISATION

CARTE / 5 COUCHES

03 / 28

### Page 4

MESURE

RAIL 1

UNE TRACE
AVANT TOUTE OPTIMISATION.

Une trace associe un identifiant à chaque requête. Chaque processus mesure ses durées avec sa propre
horloge monotone. Les spans distribués propagent trace, parent, timestamps et statut ; leurs horloges
murales restent synchronisées avec une tolérance de skew documentée.
EXEMPLE SYNTHÉTIQUE · VALEURS ILLUSTRATIVES SANS LIEN AVEC LE 200 MS → 25 MS

AUTH

2 ms

CACHE

4 ms

EMBEDDING

8 ms

RETRIEVAL

18 ms

RERANK

26 ms

GÉNÉRATION

142 ms

HORS COUCHES, MAIS DANS LA
TRACE

DNS · TLS · réseau · API gateway · sérialisation · attente d’une connexion · files ·
contention

Ces temps peuvent dominer sans appartenir au cache, au retrieval ou au LLM. Instrumente-les comme
spans enfants ou métriques de file, puis traite celui dont la durée mesurée allonge le chemin critique.

P50

P95

P99

TTFT

TOTAL

Médiane. Une requête
sur deux est plus
rapide.

(95e percentile) 95 %
des requêtes terminent
sous ce seuil, 5 % audessus.

Met en évidence les
cas extrêmes. Spans et
erreurs en
diagnostiquent ensuite
la cause.

(Time To First Token)
Envoi jusqu’au premier
token reçu.

Envoi jusqu’à la
réponse terminée.

from asyncio import CancelledError
from time import perf_counter
async def measure(spans, trace_id, parent, step, call):
start = perf_counter(); status = "error"
try:
result = await call(); status = "ok"
except CancelledError:
status = "cancelled"; raise
except Exception: raise
finally:
spans.append({"trace_id": trace_id, "parent": parent, "step": step,
"start": start, "end": perf_counter(), "status": status})
return result

À FAIRE

Un span mesure une étape. Segmente hit et miss, puis nomme le froid observé : démarrage du processus, connexion/pool,
index, cache de page, modèle ou cache applicatif. Compare au chaud sous même charge. Calcule P50, P95 et P99 par span ;
n’additionne jamais des horloges monotones de machines différentes.
Protocole de validation page 25

SOURCES · OpenTelemetry - traces · DNS, TLS, connexions et files · Prometheus - histogrammes et quantiles

[MESURE] → 01 CACHE → 02 RETRIEVAL → 03 RERANKING → 04 CONTEXTE + LLM → 05 PARALLÉLISME → PRODUCTION

SUITE · QUEL LEVIER TESTER EN PREMIER ?

MESURE / DISTRIBUTIONS

04 / 28

### Page 5

DÉCISION

RAIL 1

QUEL LEVIER
TESTER EN PREMIER ?

Maintenant que chaque étape est tracée, repère le span dominant situé sur le chemin critique. Relie cette
cause à un levier, puis choisis l’expérience réversible qui retire le plus de travail de ce chemin.

QU’EST-CE QUI DOMINE ?
TRAVAIL RÉPÉTÉ

TROP DE CANDIDATS

TRI COÛTEUX

Réutiliser une réponse exacte, puis
une reformulation validée

Filtrer par champs, isoler l’index,
combiner deux recherches

Réduire candidats d’entrée et
passages de sortie du reranker

TOKENS / LLM

ATTENTES SÉQUENTIELLES

PREMIER CONTENU TARDIF

Contexte, modèle, sortie

Exécuter ensemble les branches
indépendantes sous limite

Streaming contrôlé

FORME D’UNE EXPÉRIENCE

Si j’active une seule variante sur un groupe contrôlé défini avant le test, alors la métrique
ciblée s’améliore sans dépasser les budgets de qualité, droits, fraîcheur, coût et saturation.

DÉCISION D’INGÉNIERIE

Une optimisation part d’une trace, d’une hypothèse et d’un retour arrière. Si DNS, TLS, gateway,
pool, file ou auth domine, le premier levier se trouve hors des 5 couches. Le cache n’est pas
automatiquement premier : faible répétition, personnalisation ou réautorisation peuvent coûter plus
que le calcul évité.

[MESURE] → 01 CACHE → 02 RETRIEVAL → 03 RERANKING → 04 CONTEXTE + LLM → 05 PARALLÉLISME → PRODUCTION

SUITE · TRAVAIL ÉVITABLE → 5 CACHES, 5 TRAVAUX ÉVITÉS

DÉCISION / PREMIER TEST

05 / 28

### Page 6

CACHE

01 · 1 À 13

5 CACHES.
5 TRAVAUX ÉVITÉS.

Le mot cache ne suffit pas. La clé, l’objet stocké et le chemin court-circuité changent.

TYPE

ENTRÉE

RÉUTILISE

ÉVITE

Réponse exacte

périmètre + versions + requête
normalisée

réponse complète déjà validée

pipeline RAG complet

Embedding

texte + modèle + révision

vecteur compatible

nouvel encodage

Réponse sémantique

vecteur + périmètre + seuil
calibré

réponse, sources et décision

retrieval, reranking,
contexte, LLM

Retrieval

requête + corpus + filtres
versionnés

IDs ou passages avec
provenance

recherche, fusion et
hydratation

Prompt fournisseur

préfixe stable + modèle
épinglé

calcul d’entrée déjà préparé

prétraitement du préfixe

RISQUE DOMINANT

RÉFÉRENCE À CONSERVER

Une clé incomplète mélange tenants, droits, versions
ou langues. Une clé trop détaillée multiplie les
entrées. Dimensionne dataset, index vectoriel,
overhead, buffers et marge OS ; maxmemory seul ne
suffit pas. Fixe éviction, quota tenant et admission ;
suis used_memory, RSS, cardinalité, évictions, rejets
et hit utile.

Garde le pipeline sans cache comme chemin de repli
et référence mesurée. Mémoire, rôle, historique,
tenant, langue et instant peuvent fragmenter les clés
jusqu’à faire tendre le hit utile vers zéro. Cache alors
des sous-résultats stables, pas la réponse complète.

SOURCES · Redis - cache de réponse · RedisVL - caches · OpenAI - prompt caching

MESURE → [01 CACHE] → 02 RETRIEVAL → 03 RERANKING → 04 CONTEXTE + LLM → 05 PARALLÉLISME → PRODUCTION

SUITE · D’ABORD LA RÉUTILISATION SANS APPROXIMATION

COUCHE 01 / TAXONOMIE

06 / 28

### Page 7

CACHE

01 · 2 À 13

D’ABORD LA RÉUTILISATION
SANS APPROXIMATION.

Le cache exact et le cache d’embeddings réutilisent un objet uniquement sous un contrat identique.

01

02

03

04

AUTH + SCOPE

CLÉ VERSIONNÉE

LOOKUP

PIPELINE

tenant, droits courants

→

corpus, prompt, modèle

→

hit ou miss

→

seulement sur miss

CLÉ DE RÉPONSE

tenant_hash : acl_scope_hash : authz_policy_version : language : corpus_version : prompt_version : answer_model
: params_hash : query_hash

CACHE EXACT

CACHE EMBEDDING

TTL + INVALIDATION

CONTRAT DU VECTEUR

Le TTL (Time To Live, durée de vie) expire
automatiquement l’entrée après un délai. Une nouvelle
version de corpus, prompt, modèle ou droits crée une
autre clé ou invalide immédiatement l’ancienne.

Modèle, révision, dimensions, normalisation et
métrique doivent correspondre. Ce cache ne renvoie
aucune réponse.

EXPIRATIONS SIMULTANÉES

Ajoute single-flight, soit un seul calcul par clé pendant que les autres attendent, timeout et jitter, variation contrôlée du
TTL. Le jitter ne remplace jamais l’invalidation.
SOURCE · Redis - cache-aside · RedisVL - extensions

MESURE → [01 CACHE] → 02 RETRIEVAL → 03 RERANKING → 04 CONTEXTE + LLM → 05 PARALLÉLISME → PRODUCTION

SUITE · QUAND LE CORPUS CHANGE, CE QUI DEVIENT OBSOLÈTE

COUCHE 01 / EXACT + EMBEDDING

07 / 28

### Page 8

CACHE

01 · 3 À 13

QUAND LE CORPUS CHANGE,
QU’EST-CE QUI DEVIENT OBSOLÈTE ?

L’ingestion modifie la preuve disponible. Les caches construits depuis l’ancien index restent rapides, mais
peuvent omettre un nouveau document, citer une ancienne version ou conserver un droit révoqué.

02 · INGESTION

01 · SOURCE

Document v12

→

contenu · ACL · état

Parse + chunks
embeddings ·
metadata

03 · INDEX ACTIF

→

Périmètre · R42
révision
interrogeable

05 · RÉPONSE

04 · RETRIEVAL

→

Requête + R42

→

IDs · versions · filtres

Preuves + R42
prompt · modèle ·
droits

AJOUT

MODIFICATION

L’ancienne réponse ne connaît pas le nouveau document.
Publier une nouvelle révision du périmètre, puis revalider les
réponses concernées.

Écrire les nouveaux chunks, activer leur révision, puis retirer
les caches dépendant de l’ancienne version.

SUPPRESSION

ACL

Poser un marqueur qui exclut immédiatement le document de
tout résultat. Le retrait physique peut suivre plus tard, puis les
caches dépendants sont invalidés.

Un droit change l’admissibilité sans modifier le texte.
Recontrôler les droits à chaque hit, sans attendre le TTL.

VALIDITÉ + DÉPENDANCES

Avec chaque retrieval et réponse cachés, stocke le scope, la révision, les IDs et versions des sources.
Versionne au plus petit périmètre stable : tenant, produit, langue, partition ou document. Une révision globale
protège la fraîcheur, mais refroidit tout le cache, concentre les misses et peut faire monter le P95 après
bascule.
ÂGE SERVI

RÉVISION

HIT OBSOLÈTE

ACL

âge de l’entrée au moment
du hit

demandée / réellement
servie

détecté après contrôle

hits refusés après contrôle

SOURCES · Redis - cache-aside · OpenAI - retrieval · LlamaIndex - ingestion

MESURE → [01 CACHE] → 02 RETRIEVAL → 03 RERANKING → 04 CONTEXTE + LLM → 05 PARALLÉLISME → PRODUCTION

SUITE · TTL, VERSION ET ÉVÉNEMENT, TROIS RÔLES DISTINCTS

COUCHE 01 / CORPUS + DÉPENDANCES

08 / 28

### Page 9

CACHE

01 · 4 À 13

TTL, VERSION ET ÉVÉNEMENT.
TROIS RÔLES DISTINCTS.

Le TTL d’inactivité nettoie. La révision choisit l’index visible. La bascule est atomique quand R+1 devient visible
d’un seul coup, après vérification. L’événement durable est persisté, rejouable et retire les entrées concernées.

01

02

03

TTL

RÉVISION

ÉVÉNEMENT

Dans RedisVL, chaque candidat
renvoyé par check() voit son TTL
relancé avant fresh et
reauthorize. Ce délai nettoie les
clés inutilisées, mais ne garantit ni
fraîcheur métier ni âge absolu. Au
lookup, rejette aussi l’entrée si
created_at + max_age, la
scope_revision ou une
dépendance invalidée échoue.

Une nouvelle scope_revision
(révision du périmètre) rend les
anciennes clés inaccessibles. Une
révision trop globale refroidit tout
le corpus.

Supprime les caches liés à un
document modifié. Un ajout exige
encore une révision car aucune
ancienne dépendance ne le
référence.

NETTOIE

BASCULE

CIBLE

01

02

03

04

CONSTRUIRE R+1

VÉRIFIER

ACTIVER R+1

INVALIDER

parse · chunks · embeddings

→

manifest · ACL · requête témoin

→

publication atomique

→

événement durable · nettoyage

ÉVÉNEMENT DISTRIBUÉ · PERSISTE → CONSOMME → INVALIDE → ACK

Au début de la requête, figer un scope_snapshot immuable : tenant, droits et révision. Réutiliser ce snapshot au lookup, retrieval et store.
L’outbox est écrite avec la mutation. Le consommateur déduplique event_id, refuse une ancienne version, persiste l’effet puis ACK.

REPRISE, ÉCHECS ET MULTI-RÉGION

PEL : messages livrés non acquittés. Reprends-les, borne les essais, puis place l’échec durable en DLQ, file de diagnostic et replay. Pattern
recommandé : un séquenceur unique par scope émet les epochs, versions ordonnées. Chaque région conserve le watermark, dernière
epoch contiguë appliquée ; le bail, autorisation temporaire de servir, est validé avec marge de skew, écart d’horloge ; l’ACK accuse
l’application. En partition : fail closed critique, fraîcheur bornée seulement si faible risque explicite.

SOURCE → INDEX PRÊT

PRÊT → INVALIDÉ

ÉVÉNEMENTS

P95 RÉCHAUFFEMENT

délai d’ingestion

délai de propagation

retard · doublons · échecs

latence après bascule

SOURCES · RedisVL - TTL · Redis - groupes Streams · reprise XAUTOCLAIM · AWS - transactional outbox

MESURE → [01 CACHE] → 02 RETRIEVAL → 03 RERANKING → 04 CONTEXTE + LLM → 05 PARALLÉLISME → PRODUCTION

SUITE · FIXER LE DÉLAI DE RÉVOCATION

COUCHE 01 / INVALIDATION + BASCULE ATOMIQUE

09 / 28

### Page 10

CACHE

01 · 5 À 13

FIXER LE DÉLAI
DE RÉVOCATION.

Une invalidation publiée n’est pas une révocation terminée. Le SLO est l’objectif interne mesuré. Il devient SLA
s’il est contractuel. Il couvre hit, miss et réponse déjà en vol dans chaque région.

= T4 − T0

REVOCATION_MS
T0

MUTATION

ACL ou source
commitée

T1

→

OUTBOX

événement
persistant

→

T4

T3

T2

CONSOMMÉ

→

worker actif

VERSION VISIBLE
autorité locale à
jour

→

FENCE APPLIQUÉE
aucune nouvelle
écriture
applicative

FENCE EN VOL

OBJECTIF + PROPRIÉTAIRE

Capture epoch et révision au départ. Recompare avant
hit et avant chaque libération de lot. T4 est la dernière
frontière d’écriture applicative : après elle, aucun nouvel
octet n’est remis au transport. Pour une route stricte,
bufferise toute la réponse puis revalide avant émission.

Fixe P95, P99 et maximum, un responsable, une alerte
et la réponse au dépassement. 500 ms reste un exemple
local à calibrer.

CRITIQUE

STANDARD + FAIBLE RISQUE

Fail closed : si watermark, bail d’autorité, marge de skew
ou fraîcheur ACL est inconnu ou expiré, aucun hit. Le
pipeline continue seulement après contrôle autoritatif.

Standard : version locale avec bail court et ACK
régional. Faible risque : staleness bornée et
documentée. Chaque classe fixe disponibilité pendant
partition, âge maximal, contrôle hit et dépassement.

MUTATION → FENCE

ÂGE MAX SERVI

REJETS VERSION

RETARD WORKER

P95 · P99 · max

au dernier ancien hit

par route et cause

PEL · DLQ · replay

TEST DE
RÉVOCATION

Chauffe une entrée, démarre un flux, retire son droit entre deux lots, puis mesure T0 → T4. Vérifie annulation,
aucun store et aucune nouvelle écriture applicative après T4. Les octets déjà remis au réseau avant T4 ne sont
pas rappelables.

MÉTHODE GROWTHSYSTEMES · protocole applicatif à tester de bout en bout ; briques : Redis Streams · transactional outbox

MESURE → [01 CACHE] → 02 RETRIEVAL → 03 RERANKING → 04 CONTEXTE + LLM → 05 PARALLÉLISME → PRODUCTION

SUITE · RÉCHAUFFER SANS SATURER LE PIPELINE

COUCHE 01 / SLA RÉVOCATION

10 / 28

### Page 11

CACHE

01 · 6 À 13

RÉCHAUFFER SANS
SATURER LE PIPELINE.

Une invalidation massive peut être correcte côté fraîcheur et provoquer une panne côté charge. Chaque miss
revient au chemin embedding, retrieval, reranking et LLM.

02

01

INVALIDATION

MISSES SIMULTANÉS

→

chaque requête
charge

partition froide

03

RAG COMPLET

→

04

SATURATION

→

retrieval + LLM

files · 429 · coût

CHEMIN NON CONTRÔLÉ

CHEMIN BORNÉ

N REQUÊTES = N CHARGEURS

UN CHARGEUR + BUDGET GLOBAL

Les misses s’alignent sur la même donnée. Les pools,
index et quotas fournisseur saturent, les retries
ajoutent de la charge et le P95 augmente.

Single-flight : un calcul par clé. Backpressure : ralentir
ou refuser l’entrée quand l’aval sature. Ajouter
concurrence globale, priorité et jitter.

RÉCHAUFFER

PRÉSERVER LA MARGE

DÉGRADER

Précharger progressivement les
clés prioritaires. Décaler les
partitions. Mesurer la couverture
chaude avant d’élargir.

Réserver de la capacité retrieval et
LLM au trafic non cachable. Ne
jamais consommer toute la
concurrence au warmup.

Route modèle plus légère,
contexte borné, mise en file ou
refus selon criticité. Aucun retour
à une donnée révoquée.

MISS RATE

LOADERS

429 + SATURATION

COÛT / MIN

par partition

en vol + file

retrieval et LLM

pendant warmup

TEST SOUS TRAFIC

Rejoue une invalidation de partition à charge réaliste. Le passage exige P95, erreurs, files et coût sous budgets pendant
toute la remontée.
SOURCES · Redis - cache stampede et single-flight · OpenAI - quotas RPM/TPM

MESURE → [01 CACHE] → 02 RETRIEVAL → 03 RERANKING → 04 CONTEXTE + LLM → 05 PARALLÉLISME → PRODUCTION

SUITE · LE CACHE SÉMANTIQUE EST UNE DÉCISION PRODUIT

COUCHE 01 / REFROIDISSEMENT

11 / 28

### Page 12

CACHE

01 · 7 À 13

LE CACHE SÉMANTIQUE
EST UNE DÉCISION PRODUIT.

La proximité fournit un candidat. Dans ce guide, une distance plus petite signifie plus proche et le
candidat passe si distance ≤ seuil calibré. Les filtres et contrôles décident ensuite.

QUESTION B

« Dépensé en cloud au T4
2025 ? »

PRODUIT

MODÈLE

→

Embedding

→

produit le vecteur

KNN + distance

→

Hit ou miss
applique seuil et
politiques

retourne les k vecteurs
admissibles les plus
proches

PLUS PROCHE

candidat

PLUS LOIN

À RETENIR

Le modèle d’embedding produit le vecteur. Le moteur vectoriel calcule la distance. Le produit
décide si la proximité autorise la réutilisation. Cette décision doit être calibrée sur ses
requêtes, sa langue, son domaine et sa métrique.

HIT

MISS

Périmètre courant, versions, seuil, complétude,
fraîcheur et provenance validés.

Calculer le vecteur retrieval seulement maintenant,
puis poursuivre le pipeline.

SOURCE · Redis - semantic cache · Redis est une marque déposée de Redis Ltd.

MESURE → [01 CACHE] → 02 RETRIEVAL → 03 RERANKING → 04 CONTEXTE + LLM → 05 PARALLÉLISME → PRODUCTION

SUITE · CALIBRER LE SEUIL SUR DES PAIRES ÉTIQUETÉES

COUCHE 01 / CACHE SÉMANTIQUE

12 / 28

### Page 13

CACHE

01 · 8 À 13

CALIBRER LE SEUIL
SUR DES PAIRES ÉTIQUETÉES.

Un label est une décision humaine : la réponse cachée peut-elle être renvoyée telle quelle ? Un positif exige
mêmes tenant, droits, versions, instant métier et politique. « Même sujet » ne suffit pas.

01

02

03

04

COLLECTER

ÉTIQUETER

CALIBRER

TESTER

Trafic réel, paraphrases
positives et non-matchs
difficiles.

Réutilisable ou non, avec
raison et segment de risque.

Tester plusieurs distances
sur un jeu réservé au
réglage.

Mesurer une fois sur un
holdout temporel jamais
utilisé pour choisir.

MATRICE DE CONFUSION

RÉUTILISABLE
NON RÉUTILISABLE

EXEMPLE ILLUSTRATIF · 200 PAIRES

HIT

MISS

TP

FN

gain valide

calcul inutile

FP

TN

faux hit dangereux

rejet correct

0,05

TP 82 · TN 99

FP 1 · FN 18

strict

0,10

TP 92 · TN 96

FP 4 · FN 8

candidat

0,15

TP 97 · TN 88

FP 12 · FN 3

large

Distance Redis cosinus : plus faible = plus strict. Choisis d’abord le
budget maximal de faux hits par route, puis maximise les hits valides
sous ce budget.

Précision = TP / (TP + FP) · Rappel = TP / (TP + FN)

FP × Cfaux hit + FN × Crecalcul + lookup + réautorisation

COÛT DE DÉCISION
NON-MATCHS ADMISSIBLES

négation

date

entité

chiffre

langue

homonyme

sans équivalent

version

SEUIL APRÈS ADMISSIBILITÉ

Calibre seulement parmi les candidats déjà dans le bon tenant, ACL et scope. Teste ces gates séparément de bout en bout, à tolérance
zéro. Recalibre après changement d’embedding, métrique, corpus ou trafic ; ne recopie jamais 0,10.

ROUTE GÉNÉRALE

ROUTE SENSIBLE

SURVEILLANCE

Fixe un plafond de faux hits, puis cherche
le seuil qui récupère le plus de hits valides
sous ce plafond.

Budget de faux hits proche de zéro. Exige
versions exactes, provenance valide et
réautorisation, sinon miss.

Suis top-1 servi, précision parmi les hits,
unsafe-served rate, coût et intervalles de
confiance par segment. Réétiquette et
recalibre sur dérive.

SOURCES · RedisVL - threshold optimization · scikit-learn - matrice de confusion · précision-rappel

MESURE → [01 CACHE] → 02 RETRIEVAL → 03 RERANKING → 04 CONTEXTE + LLM → 05 PARALLÉLISME → PRODUCTION

SUITE · UN LABEL DÉFINIT LA RÉUTILISATION ATTENDUE

COUCHE 01 / CALIBRATION

13 / 28

### Page 14

CACHE

01 · 9 À 13

UN LABEL DÉFINIT
LA RÉUTILISATION ATTENDUE.

Le label dépasse la proximité. Il répond : cette réponse peut-elle être renvoyée inchangée dans le même
périmètre métier ?

LABEL POSITIF

LABEL NÉGATIF

RÉUTILISABLE

RECALCUL OBLIGATOIRE

Mêmes tenant, ACL, corpus, fenêtre, langue, politique
et modèle. Réponse, citations et action admissible
restent inchangées.

Une date, un chiffre, une entité, une négation, un droit,
une source, une révision ou une personnalisation
change la réponse admissible.

01

ÉCHANTILLONNER
trafic réel + cas
limites

02

→

MOTIFS À CONSERVER
citation

ANNOTER

→

label + motif

date

nombre

03

04

REVOIR

ARBITRER

ambigu et haut
risque

entité

→

négation

05

langue

VERSIONNER

→

règle
documentée

dataset + guide

tenant

ACL

révision

personnalisation

TRAÇABILITÉ

DÉSACCORD

TEST FERMÉ + TRAFIC RÉEL

Identifiant de paire, annotateur,
motif, date, version du guide et
décision finale. Journalise chaque
changement de label.

Mesure l’accord entre annotateurs.
Une seconde revue cible les cas
ambigus et sensibles. L’arbitrage
reste séparé de l’annotation
initiale.

Le holdout temporel reste fermé.
Un jeu de paires équilibré n’est
pas la précision en production :
pondère par fréquence réelle des
routes, tenants et risques, puis
teste le top-1 complet avec cas
sans hit.

PERSONNALISATION COMPLEXE

Si mémoire, rôle, historique, instant et droits changent souvent l’équivalence, le hit utile peut tendre vers zéro. Cache alors
embeddings, retrievals ou sous-résultats immuables. Les refus tenant/ACL restent des tests end-to-end séparés : ils ne
règlent pas le seuil sémantique.

ACCORD

DÉSACCORDS

LABELS MODIFIÉS

LIVE TOP-1

inter-annotateurs

par segment

après revue

précision + unsafe rate

MESURE → [01 CACHE] → 02 RETRIEVAL → 03 RERANKING → 04 CONTEXTE + LLM → 05 PARALLÉLISME → PRODUCTION

SUITE · SIMILARITÉ ET DROITS SONT DEUX AXES

COUCHE 01 / LABELS

14 / 28

### Page 15

CACHE

01 · 10 À 13

SIMILARITÉ ET DROITS
SONT DEUX AXES.

ÉQUIVALENCE SÉMANTIQUE

Deux textes identiques de tenants différents restent proches. Aucun seuil ne remplace l’autorisation.

A↔B

A↔D

Proches + même périmètre

Proches + autre tenant

candidat au hit

interdit avant KNN

T4 2025 ↔ T4 2024

A↔C

Périmètre compatible + intention différente

Même tenant + droits différents

cas proche mais incompatible

interdit avant KNN

ADMISSIBILITÉ DU CANDIDAT

AVANT KNN

APRÈS KNN

tenant, périmètre ACL effectif, langue, corpus, prompt,
modèle, politique d’autorisation.

distance sous seuil, réponse complète, fraîcheur, statut
approuvé et chaque source encore admissible.

COÛT DE RÉAUTORISATION

CONDITION

Mesure acl_check_ms en P50/P95. Une base distante ou
plusieurs appels peuvent annuler le gain. Version ACL locale
si sa fraîcheur est garantie, sinon miss ou contrôle autoritatif.

Budget de faux hits défini : réponse non équivalente,
inadmissible ou périmée. Tolérance zéro pour ACL et intertenant.

SOURCE · Redis - préfiltre avant recherche vectorielle · RedisVL - filtres du cache

MESURE → [01 CACHE] → 02 RETRIEVAL → 03 RERANKING → 04 CONTEXTE + LLM → 05 PARALLÉLISME → PRODUCTION

SUITE · EMPÊCHER LE CACHE D’AMPLIFIER UNE RÉPONSE COMPROMISE

COUCHE 01 / SÉCURITÉ + SEUIL

15 / 28

### Page 16

CACHE

01 · 11 À 13

EMPÊCHER LE CACHE D’AMPLIFIER
UNE RÉPONSE COMPROMISE.

Le cache ne crée pas l’attaque. Il transforme une réponse compromise admise une fois en réponse rapide,
répétée et parfois largement diffusée.

01

SOURCE
COMPROMISE

03

02

→

injection ou fait
falsifié

RETRIEVAL

document
sélectionné

RÉPONSE
PLAUSIBLE

→

04

05

ADMISSION

→

sortie non
détectée

→

erreur persistée

AMPLIFICATION
hits répétés

INGESTION

GÉNÉRATION

PROVENANCE + QUARANTAINE

ISOLER LES INSTRUCTIONS

Allowlist des sources, identité du producteur, hash,
version, analyse et état d’approbation. Une source
sensible n’entre pas directement dans l’index actif.

Traiter le document comme donnée non fiable. Borner
outils et actions, exiger citations et vérifier que chaque
source est encore autorisée et active.

ADMISSION

RÉVOCATION

ÉCRIRE SOUS CONDITIONS

PURGER PAR DÉPENDANCE

Réponse terminée, traçable, validée, non
transactionnelle et conforme à la politique. Stocker
sources, versions, prompt, modèle, tenant et statut de
sûreté.

Bloquer une version compromise, retrouver les entrées
par source, purger, réévaluer et empêcher toute
réadmission avant correction.

→

quarantined

→

approved

→

cached

→

ÉTAT DE L’ENTRÉE

candidate

revoked

ADMISSIONS REFUSÉES

HIT SOURCE RÉVOQUÉE

TEMPS DE PURGE

REPLAYS COMPROMIS

par raison

objectif zéro

détection → T4

avant blocage

INCIDENT

Gèle lectures et écritures du périmètre, conserve les preuves, force le chemin de référence, purge par provenance puis
exécute les évaluations sécurité avant réactivation.
SOURCES · OWASP - Prompt Injection · OWASP - Data Poisoning et Vector Weaknesses
MESURE → [01 CACHE] → 02 RETRIEVAL → 03 RERANKING → 04 CONTEXTE + LLM → 05 PARALLÉLISME → PRODUCTION

SUITE · RÉFÉRENCE REDISVL VERSIONNÉE ET FILTRÉE

COUCHE 01 / CACHE POISONING

16 / 28

### Page 17

CACHE

01 · 12 À 13

RÉFÉRENCE REDISVL
VERSIONNÉE ET FILTRÉE.

RedisVL ajoute recherche vectorielle et filtres à Redis. Ce squelette 0.26.0 illustre vecteur partagé, hit,
repli et écriture, mais il n’est pas directement exécutable. Fraîcheur, droits, admission, provenance et
politique d’erreur restent à concevoir et tester.
from redis.exceptions import RedisError
from redisvl.exceptions import RedisSearchError, RedisVLError
from redisvl.extensions.cache.llm import SemanticCache
from redisvl.query.filter import Tag

0.10
Valeur démonstrative. Choisir le seuil sur
calibration, puis mesurer une seule fois sur
test.

vectorizer = build_pinned_vectorizer(embedding_version, normalize=True)
cache = SemanticCache(
name="rag_answer_cache_v3", redis_url=REDIS_URL,
vectorizer=vectorizer,
distance_threshold=0.10, ttl=3600,
filterable_fields=FILTER_SCHEMA)
assert_shared_vector_contract(cache, retriever)
def answer(query, principal):
snap = resolve_scope_snapshot(principal)
qvec = vectorizer.embed(query)

# un calcul

scope = build_versioned_scope(
snap, prompt_version, answer_model,

3600 s
TTL glissant d’inactivité : tout candidat
retourné par check() le relance avant fresh
et reauthorize. Version et âge absolu
portent la fraîcheur.

embedding_version, pipeline_contract_version,
calibration_version)
filt = and_all(Tag(k) == v for k, v in scope.items())
try:
hits = cache.check(vector=qvec,
filter_expression=filt, num_results=1,
return_fields=RETURN_FIELDS)
except (RedisSearchError, RedisError) as exc:
if classify_cache_failure(exc.__cause__ or exc) != "transient":
alert_contract("cache_lookup_contract", exc)
raise
metric("cache_lookup_transient", exc)
hits = []

# miss seulement si panne transitoire

except RedisVLError as exc:
alert_contract("cache_lookup_contract", exc)

VECTEUR UNIQUE
check(vector=) et store(vector=) évitent

deux encodages. Partage avec le retrieval
uniquement si modèle, version,
prétraitement, dimensions, type,
normalisation et métrique sont identiques.
Sinon conserve deux vecteurs et mesureles séparément.

raise

hit = hits[0] if hits else None
if hit and hit["vector_distance"] <= 0.10:
meta = hit["metadata"]
if fresh(hit, snap) and reauthorize(
principal, snap, meta["source_ids"],
meta["source_versions"]):
return hit["response"]

response, meta = run_rag_pipeline(
query, snap, query_vector=qvec)
if not cacheable(response, meta, snap):
return response

FRONTIÈRE DE PANNE
Inspecte la chaîne __cause__. Allowlist
transitoire : timeout, connexion hors auth,
cluster indisponible ou circuit ouvert → miss
mesuré, retry borné. ACL, index, syntaxe,
schéma, dimension ou requête → alerte et
propagation.

try: cache.store(prompt=query, response=response,
vector=qvec, metadata=meta, filters=scope)
except (RedisVLError, RedisError) as exc: report_store_error(exc)
return response

ADMISSION · RedisVL 0.26.0 · tester embedding, recherche, EXPIRE et store · publier uniquement une réponse terminée,
approuvée, fraîche et sourcée · Source épinglée

MESURE → [01 CACHE] → 02 RETRIEVAL → 03 RERANKING → 04 CONTEXTE + LLM → 05 PARALLÉLISME → PRODUCTION

SUITE · DU SQUELETTE AU CHEMIN DE PRODUCTION

COUCHE 01 / IMPLÉMENTATION

17 / 28

### Page 18

CACHE

01 · 13 À 13

DU SQUELETTE
AU CHEMIN DE PRODUCTION.

Le code précédent reste volontairement léger et pédagogique. Cette page montre les responsabilités à
développer, pas une application prête à déployer.

01

SNAPSHOT SCOPE +
VERSIONS

02

→

LOOKUP BORNÉ

HIT

→

FRESH + REAUTHORIZE
servir ou forcer miss

MISS

RUN_RAG + CACHEABLE

store sous le même snapshot

RESPONSABILITÉ

DÉCISION

SORTIE + MÉTRIQUE

ÉCHEC SÛR

fresh

âge, corpus et versions sources sous
SLA

raison +freshness_check_ms

miss forcé

reauthorize

tenant, ACL et sources autorisés au
hit

allow/deny +acl_check_ms

deny ou contrôle
autoritatif

cacheable

complet, approuvé, traçable, non
transactionnel

admis/refusé + motif

aucune écriture

provenance

sources, versions, droits, prompt,
modèle, politique

manifest d’entrée

refus si incomplet

outbox + worker

mutation et événement atomiques,
version monotone

event_id + lag + ACK

retry borné

DLQ

échecs durables après essais bornés

cause + replay

alerte, aucun ACK
prématuré

version store

epoch autoritatif, watermark et ACK

bail + âge + marge de skew

fail closed selon
classe

OUTBOX

WORKER IDEMPOTENT

DLQ

VERSION STORE

Écrite dans la transaction de
la source. Le relay publie
après commit. Un doublon
reste possible et attendu.

Déduplique event_id, refuse
une version ancienne,
persiste l’effet, puis ACK.

Cause, compteur, message
original, replay contrôlé et
alerte. Aucun ACK original
avant écriture durable.

Epoch émis par un
séquenceur unique au
scope, watermark contigu,
bail avec marge de skew et
ACK régional. Il rejette
l’entrée périmée avant toute
purge.

FRONTIÈRES À DÉVELOPPER ET TESTER

Le lookup reçoit timeout court et coupe-circuit. Seule une panne transitoire explicitement reconnue produit un miss : timeout, connexion ou
circuit ouvert. Index absent, syntaxe, requête, schéma, filtre, dimension et contrat déclenchent alerte puis propagation ; une exception
RedisSearchError n’est donc jamais masquée par défaut. Le store best effort signale encore chaque panne. Le vecteur alimente cache,
retrieval et store uniquement sous contrat identique. Si l’embedding partagé échoue, utilise un repli retrieval prévalidé ou une erreur
contrôlée. Ne masque jamais droits, intégrité, partition non autorisée, annulation ou programmation.
SOURCES · RedisVL 0.26.0 · Redis Streams · AWS - transactional outbox

MESURE → [01 CACHE] → 02 RETRIEVAL → 03 RERANKING → 04 CONTEXTE + LLM → 05 PARALLÉLISME → PRODUCTION

SUITE · MISS ADMISSIBLE → RÉDUIRE L’ESPACE DES CANDIDATS ADMISSIBLES

COUCHE 01 / CHEMIN PRODUCTION

18 / 28

### Page 19

RETRIEVAL

02 · 1 À 2

RÉDUIRE L’ESPACE
DES CANDIDATS ADMISSIBLES.

Les métadonnées définissent les documents autorisés à participer. La recherche vectorielle classe
ensuite ce sous-ensemble.

1 000 000 DOCUMENTS

exemple illustratif · corpus brut

↓

TENANT ACME

isolation client

↓

FINANCE + DROITS

périmètre courant

↓

FR + Q4 2025 + VERSION

metadata indexée

↓

KNN
k voisins vectoriels les plus proches parmi les candidats
admissibles

OBLIGATION

HYPOTHÈSE

SÉCURITÉ

LATENCE + RAPPEL

Index isolé par périmètre ou préfiltre fiable. Zéro
document hors ACL dans les résultats.

Le gain dépend de la part conservée et de la recherche
approximative (ANN). Mesure candidats visités, P95,
saturation, rappel des documents attendus et taux de
résultats hors ACL.

PROUVER LE PRÉFILTRE

Exige plan de requête ou garantie fournisseur, métriques avant/après filtre et canari hors ACL. Si le moteur ne garantit pas
le filtre avant ANN, indexe un périmètre isolé ou refuse fermé.
SOURCE · Redis - vector search · Redis - query syntax

MESURE → 01 CACHE → [02 RETRIEVAL] → 03 RERANKING → 04 CONTEXTE + LLM → 05 PARALLÉLISME → PRODUCTION

SUITE · LEXICAL + VECTORIEL SI LEURS ERREURS SE COMPLÈTENT

COUCHE 02 / PRÉFILTRE

19 / 28

### Page 20

RETRIEVAL

LEXICAL + VECTORIEL
SI LEURS ERREURS SE COMPLÈTENT.

02 · 2 À 2

Le lexical protège les identifiants et expressions exactes. Le vectoriel couvre les paraphrases. La fusion
ordonne leurs rangs.

REQUÊTE B

« dépenses infrastructure cloud T4 2025 »
LEXICAL

VECTORIEL

T4 2025, codes, noms propres
doc 7

RRF

doc 2

coûts cloud ↔ dépenses infrastructure
doc 9

doc 2

↓

score(d) = Σ 1 / (k_RRF + rangᵢ(d))

doc 5

doc 7

doc 2 · doc 7 · doc 5

RÈGLE

BM25 classe par mots exacts. La distance cosinus classe les vecteurs. RRF combine leurs
rangs : fixe k_RRF, top_k de chaque branche, déduplication et départage déterministe.
COMPARE

lexical seul

vectoriel seul

hybride

même corpus · filtre · charge · rappel · qualité · P95

SOURCE · RedisVL - Query API

MESURE → 01 CACHE → [02 RETRIEVAL] → 03 RERANKING → 04 CONTEXTE + LLM → 05 PARALLÉLISME → PRODUCTION

SUITE · CANDIDATS FUSIONNÉS → RERANKER LE MINIMUM QUI CONSERVE LA QUALITÉ

COUCHE 02 / HYBRIDE

20 / 28

### Page 21

RERANKING

03

RERANKER LE MINIMUM
QUI CONSERVE LA QUALITÉ.

Le retrieval fournit top_k candidats. Le reranker les relit plus finement, ajoute de la latence, puis garde
top_n passages pour le contexte.

TOP_K = 20

TOP_N = 5
02

01

02

03

04
07

05

06

07

08

09

10

11

12…20

RERANKER

→

timeout + annulation

→

05

11

03

(10, 3)

rapide, risque de rappel

MESURE

(20, 5)

candidat à tester

recall@k : attendus retrouvés

precision@n : part pertinente

(40, 5)

plus coûteux

qualité finale

P95

tokens

coût

REPLI

L’ACL reste un invariant avant retrieval, jamais une tâche du reranker. En timeout, utiliser un ordre retrieval prévalidé
uniquement pour les classes qualité autorisées. Sinon échouer fermé.
SOURCE · RedisVL - rerankers

MESURE → 01 CACHE → 02 RETRIEVAL → [03 RERANKING] → 04 CONTEXTE + LLM → 05 PARALLÉLISME → PRODUCTION

SUITE · TOP_N VALIDÉ → RÉDUIRE LES TOKENS SANS CASSER LA PREUVE

COUCHE 03 / TOP_K → TOP_N

21 / 28

### Page 22

CONTEXTE + LLM

04 · 1 À 2

RÉDUIRE LES TOKENS
SANS CASSER LA PREUVE.

Raccourcir le contexte exige une règle observable : dédupliquer, fusionner, filtrer, borner, puis vérifier la
couverture.

AVANT
APRÈS

Chunk A

A + provenance

Navigation répétitive

B fusionné + provenance

Chunk A bis

C + provenance

→

Chunk B

IDs source, versions et offsets conservés pour chaque
passage.

Nav HTML
Chunk C fragmenté
Redondance, fragments et contenu de navigation
augmentent tokens et bruit.

DÉCOUPAGE

DÉDUPLICATION

BUDGET

VALIDATION

Tester taille et
chevauchement entre
passages (overlap) sur
rappel, précision et
couverture.

Retirer doublons et
contenu répétitif de
navigation (boilerplate).

Fixer un plafond par classe
de requête et route
modèle.

Vérifier si la réponse est
soutenue par les sources
(groundedness) et ses
citations.

ÉVITE LE RACCOURCI

Des chunks plus petits peuvent augmenter leur nombre, fragmenter la preuve et dégrader le
retrieval. Toute taille reste expérimentale.
SOURCES · OpenAI - retrieval · AWS - métriques qualité RAG

MESURE → 01 CACHE → 02 RETRIEVAL → 03 RERANKING → [04 CONTEXTE + LLM] → 05 PARALLÉLISME → PRODUCTION

SUITE · ROUTER VERS LE MODÈLE MINIMAL VALIDÉ PAR LES ÉVALUATIONS

COUCHE 04 / CONTEXTE

22 / 28

### Page 23

CONTEXTE + LLM

04 · 2 À 2

ROUTER VERS LE MODÈLE
MINIMAL VALIDÉ PAR LES ÉVALUATIONS.

Ces trois modèles sont des candidats actuels, pas une hiérarchie prouvée. La route se décide seulement
après benchmark local : même runtime, matériel, batch, tokens, concurrence et état chaud. La taille seule
ne prédit pas le TTFT.

AUCUNE ROUTE PRÉVALIDÉE ICI
évaluer classe · qualité · TTFT · coût · fallback

CANDIDAT A · 3B ACTIFS / TOKEN

CANDIDAT B · 27B DENSE

nvidia/NVIDIA-Nemotron3.5-Lightning-30B-A3BNVFP4
Architecture MoE. Mesurer qualité,
TTFT, débit, mémoire et coût sur tes
classes ; aucune adéquation de route
n’est présumée.

CANDIDAT C · 5,1B ACTIFS / TOKEN

Qwen/Qwen3.8-27B
Modèle dense de 27B paramètres.
Mesurer sur le même runtime et
matériel ; dense ne signifie ni plus lent
ni meilleur par défaut.

openai/gpt-oss-120b
Architecture MoE. Évaluer comme
candidat open-weight sous les mêmes
budgets ; le fallback reste la route de
référence validée.

PROMPT CACHING FOURNISSEUR

PRÉFIXE STABLE

instructions · outils · exemples

VARIABLE

contexte RAG · question

Mesure les compteurs effectivement exposés par le modèle épinglé. Un cache de préfixe ne réutilise aucune réponse.

QUALITÉ
par route

TTFT

Time To First Token :
requête envoyée jusqu’au
premier token reçu

COÛT

routeur inclus

FALLBACK

route unique restaurable

SOURCES · Qwen3.8-27B · Nemotron 3.5 Lightning · gpt-oss-120b · OpenAI - prompt caching

MESURE → 01 CACHE → 02 RETRIEVAL → 03 RERANKING → [04 CONTEXTE + LLM] → 05 PARALLÉLISME → PRODUCTION

SUITE · DEUX MÉCANISMES, DEUX MESURES

COUCHE 04 / ROUTING + PROMPT CACHE

23 / 28

### Page 24

PARALLÉLISME + STREAMING

05

PARALLÉLISME ET STREAMING.
CHEMIN CRITIQUE ET TTFT.

Le parallélisme réduit le chemin critique quand le graphe de dépendances (DAG) contient des branches
indépendantes. Le streaming réduit le temps avant contenu visible.

AUTH + SCOPE
↓

PRÉFILTRE EXACT

↓

↓

↓

LEXICAL FILTRÉ

EMBEDDING → VECTORIEL FILTRÉ

mots exacts dans le périmètre

vecteur, puis ANN dans le même périmètre

↓

FUSION + SUITE

PARALLÉLISME

STREAMING

A
B

envoi

TTFT

tokens visibles

fin

C

Mesure chemin critique, files d’attente, débit, saturation et
travail annulé.

Mesure TTFT et durée totale séparément. Limite le débit si le
consommateur ralentit (backpressure), puis gère
déconnexion, modération et annulation.

GARDE-FOU

Les contrôles bloquants terminent avant émission. Une réponse partielle ou interrompue n’entre jamais dans le cache.
SOURCE · OpenAI - latency optimization

MESURE → 01 CACHE → 02 RETRIEVAL → 03 RERANKING → 04 CONTEXTE + LLM → [05 PARALLÉLISME] → PRODUCTION

SUITE · VARIANTE MESURÉE → UNE BAISSE DE P95 NE SUFFIT JAMAIS

COUCHE 05 / GRAPHE + TTFT

24 / 28

### Page 25

EXPÉRIENCE

RAIL 2

UNE BAISSE DE P95
NE SUFFIT JAMAIS.

La variante passe seulement si tous les budgets bloquants restent respectés. Décris le froid testé :
processus, pool, index, modèle ou cache applicatif vide. Chaud signifie état stabilisé défini. Le retour
arrière restaure la référence.
une variable

HYPOTHÈSE

DATASET

GROUPE TEST

version + labels + segments

COMPARAISON

CHARGE

mêmes requêtes + ordre contrôlé

ÉTAT

éligibilité figée avant le test

froid nommé, chaud stable, cible

namespace + capacité isolés

LATENCE

QUALITÉ

ACL / TENANT

FRAÎCHEUR

écart + intervalle de
confiance 95 %

équivalence, fidélité aux
sources et citations sous
budgets définis

tolérance zéro

sous budget

COÛT TOTAL

SATURATION

ROLLBACK

GO / NO-GO

sous plafond

files d’attente et erreurs
bornées

exécuté avec succès

un seul échec bloque

QUALITÉ OPÉRATIONNELLE

Équivalence : même réponse ou action valide sous le même contexte. Faithfulness : chaque
affirmation est supportée par les passages. Précision des citations : chaque citation soutient
son affirmation. Couverture : chaque affirmation vérifiable possède une preuve. Faux hit :
réutilisation non équivalente, inadmissible ou périmée. Faux miss : pipeline recalculé alors
qu’un hit valide existait.
SEGMENTER

ISOLER + APPARIER

TAILLE + ARRÊT + PASSAGE

Route, langue, risque, hit/miss, froid/chaud.
Un gain global ne masque pas un segment
dégradé.

Namespace, index, Redis, pools, files et
quotas aval isolés ou bornés par variante.
Randomise par unité sans interférence ;
sinon switchback ou séquentiel sous charge
stable, reset et warmup vérifiés.

Fixe avant test : effet minimal utile, N/durée,
alpha, puissance et règle d’arrêt. Aucun
peeking décisionnel. Bootstrap par
session/tenant si corrélé. GO si gain et
budgets passent par segment.

MÉTHODE · NIST - bootstrap · taille d’échantillon · AWS - métriques qualité RAG

MESURE → 01 CACHE → 02 RETRIEVAL → 03 RERANKING → 04 CONTEXTE + LLM → 05 PARALLÉLISME → [PRODUCTION]

SUITE · LE GAIN NET DÉCIDE SI LA COUCHE RESTE

RAIL 2 / GO-NO-GO

25 / 28

### Page 26

COÛT + PRIORISATION

RAIL 2

LE GAIN NET DÉCIDE
SI LA COUCHE RESTE.
GAIN NET MENSUEL = Q × (Cbaseline − Cvariante)

−

(infra + exploitation + incidents)

Q = requêtes mensuelles. Pour un cache : économie brute = Q × part éligible × hit utile × coût évité. Retrancher faux hits, réautorisation, stockage,
annotation, invalidation, réserve mémoire, évictions et réchauffement. Un bon hit rate peut perdre si les objets chers sont évincés ou si les hits évitent
peu de travail.

LEVIER

ÉCHEC CIBLÉ

ACTIVE SI

COÛT + PREUVE

RETOUR

Cache exact

pipeline répété

répétition + invalidation

lookup + mémoire / P95 + évictions

lecture contournée

Cache embedding

encodage répété

texte exact répété

lookup + mémoire / temps évité

calcul direct

Cache sémantique

intentions répétées

reformulations éligibles

embedding + KNN / faux hits + cardinalité

miss forcé

Cache retrieval

recherche répétée

corpus stable

lookup + invalidation / fraîcheur + P95

lecture contournée

Prompt caching

préfixe recalculé

préfixe stable

contrainte fournisseur / tokens réutilisés

prompt de référence

Préfiltre

trop de candidats

champs fiables

index filtre / rappel + P95

filtre de référence

Index isolé

bruit inter-partitions

partition stable

mémoire + exploitation / isolation + coût

alias index

Hybride

rappels complémentaires

erreurs différentes

double recherche + fusion / qualité + P95

moteur unique

Reranking

ordre insuffisant

gain qualité attendu

appel modèle / qualité + délai

ordre retrieval

Chunking

preuve fragmentée

rappel insuffisant

réindexation / rappel + tokens

ancien index

Budget contexte

contexte redondant

tokens inutiles

agrégation / qualité + tokens

budget précédent

Routing

modèle unique coûteux

tâches hétérogènes

routeur + évaluations / qualité + TTFT

route unique

Parallélisme

attentes séquentielles

branches indépendantes

concurrence / chemin + saturation

séquentiel

Streaming

contenu visible tardif

TTFT tardif

état de flux / TTFT + incidents

réponse mise en
mémoire

Transport + files

DNS, TLS, gateway, pool,
queue

span transverse dominant

connexions, limites / attente + erreurs

configuration précédente

ACTION · Filtre d’abord les lignes liées au span dominant. Classe-les ensuite par gain net, risque et effort. La page 25
décide du passage.

MESURE → 01 CACHE → 02 RETRIEVAL → 03 RERANKING → 04 CONTEXTE + LLM → 05 PARALLÉLISME → [PRODUCTION]

SUITE · UN LEVIER NON RÉVERSIBLE N’EST PAS PRÊT

RAIL 2 / 15 LEVIERS

26 / 28

### Page 27

ROLLBACK

RAIL 2

UN LEVIER NON RÉVERSIBLE
N’EST PAS PRÊT.

Le runbook traite le trafic, les requêtes en vol et l’état persistant. Une commande de désactivation couvre
seulement une partie du retour.

01

02

03

04

05

SIGNAL

RESPONSABLE +
BASCULE

TRAFIC

ÉTAT

VÉRIFIER

détourner, laisser

geler, conserver ou

référence restaurée

seuil bloquant
franchi

→

commande et délai
connus

→

finir ou annuler

→

purger

→

INTÉGRITÉ

DISPONIBILITÉ

VALEUR SUSPECTE

REDIS LENT OU INDISPONIBLE

Bloquer lectures et écritures affectées. Basculer vers la
dernière révision saine connue, ou fail closed. Mettre
source/index compromis en quarantaine.

Activer le coupe-circuit. Détourner lectures et écritures.
Limiter la concurrence vers retrieval et LLM pour éviter
l’amplification.

entrée obsolète → miss

faux hit → bloquer type + scope + version

retrait de droit → réautorisation

reranker timeout → ordre validé

surcharge parallèle → séquentiel

stream partiel → aucune écriture

TEST PÉRIODIQUE

Mesure le délai de propagation, le traitement des requêtes en vol, la métrique de retour et la condition de
réactivation.

RUNBOOK GROWTHSYSTEMES · résilience fondée sur Redis - cache-aside et single-flight

MESURE → 01 CACHE → 02 RETRIEVAL → 03 RERANKING → 04 CONTEXTE + LLM → 05 PARALLÉLISME → [PRODUCTION]

SUITE · RÉFÉRENCE RESTAURABLE → TON PREMIER TEST EN 7 ÉTAPES

RAIL 2 / REPRISE

27 / 28

### Page 28

ACTION

TON PREMIER TEST
EN 7 ÉTAPES.
01

Tracer une requête représentative

02

Segmenter hit, miss, froid, chaud et charge

03

Identifier l’étape mesurée dominante

04

Choisir un seul levier réversible

05

Fixer latence, qualité, droits, fraîcheur, coût, saturation, erreurs et rollback

06

Tester en observation, puis sur un petit groupe contrôlé

07

Garder, arrêter ou revenir à la référence selon les critères

CACHE

CALIBRATION

IMPLÉMENTATION

Redis cache-aside

RedisVL thresholds

RedisVL 0.26.0

INVALIDATION

OUTBOX

QUALITÉ RAG

Redis Streams

AWS pattern

AWS métriques

LLM

PROMPT

MESURE

OpenAI latency

OpenAI caching

Prometheus quantiles

PROCHAINE ACTION

MESURE TON PIPELINE, PUIS TESTE LE PREMIER LEVIER QUI RÉDUIT LE
CHEMIN CRITIQUE SANS DÉGRADER QUALITÉ, DROITS NI FRAÎCHEUR.
GROWTHSYSTEMES
growthsystemes.com

GROWTHSYSTEMES / ACTION

Redis is a registered trademark of Redis Ltd. Any rights therein are reserved to Redis Ltd.

28 / 28
