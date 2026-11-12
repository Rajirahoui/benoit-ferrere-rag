Source : https://www.skool.com/growthsystemes/classroom/5a70d875?md=f0f4298ca75347c2aeddca11e4e3d2a3

---
type: ressource-skool
title: "Securité IA Local - Contamination Contexte"
section: "Sécurité LLM / Agent IA"
communaute: "growthsystemes (Skool) — cours Ressources"
video: "https://www.youtube.com/watch?v=IjYfqPK0aR8"
duree_video: 0m08s
capture: 2026-11-12
pdf: [architecture-securite-llm-contamination-contexte.pdf]
tags: [skool, raw, ressource]
---

# Securité IA Local - Contamination Contexte

> Ressource brute — couche `raw/`, **immuable**. Texte sous la vidéo + contenu des PDF joints (pdftotext).
> Citation dans le wiki : `(source: [[2026-11-12-skool-11-securite-ia-local-contamination-contexte]] p. N)`

---

## Texte sous la vidéo

_(aucun texte sous la vidéo)_

---

## PDF : Guide Sécurité IA Local

Fichier : [architecture-securite-llm-contamination-contexte.pdf](architecture-securite-llm-contamination-contexte.pdf) · 24 pages

### Page 1

GROWTHSYSTEMES / SÉCURITÉ LLM

GUIDE D’ARCHITECTURE · GRAND MODÈLE DE LANGAGE (LLM)

ARCHITECTURE DE SÉCURITÉ LLM
CONTRE LA CONTAMINATION DE
CONTEXTE ET AUTRES
VULNÉRABILITÉS
Isoler les requêtes, les données et l’inférence sur une
infrastructure locale ou cloud.
Identités et accès (IAM)

Processeur graphique (GPU)

Génération augmentée par recherche (RAG)

Mémoire clé-valeur (KV-cache)

Hébergeur de données de santé (HDS)

GROWTHSYSTEMES

Benoit Ferrere · Architecture d’intelligence artificielle (IA) en production

GROWTHSYSTEMES / SÉCURITÉ LLM

01

### Page 2

GROWTHSYSTEMES / SÉCURITÉ LLM

COMPRENDRE

CE QUE LE LECTEUR SAURA SÉCURISER

Le guide part d’un incident observable, suit la requête dans chaque couche et termine
par des tests reproductibles.

01

02

03

LOCALISER

ISOLER

PROUVER

Identifier si la fuite vient
de l’identité, de la session,
de la recherche
documentaire, du cache
applicatif, du serveur
d’inférence ou des
journaux.

Choisir une frontière
logique, un index séparé,
des ressources dédiées
ou un environnement
complet selon le risque.

Tester deux identités,
deux hôpitaux et deux
patients synthétiques sur
la chaîne complète, y
compris les erreurs et
relances.

PÉRIMÈTRE

Cette architecture doit être adaptée au modèle de menace, aux données, aux contraintes
réglementaires et aux technologies de l’entreprise. Une revue sécurité et conformité reste
nécessaire avant production.

LIVRABLE · Un flux documenté, des frontières explicites et des tests croisés
reproductibles.

RÉSULTAT ATTENDU

02

### Page 3

GROWTHSYSTEMES / SÉCURITÉ LLM

CONTEXTE DU CAS · HÔPITAL FRANÇAIS

LE CAS PATIENT A/B EXIGE DE VÉRIFIER LE
PÉRIMÈTRE HDS

Le scénario part d’un hôpital français : les requêtes portent sur deux patients et leurs
données de santé. Avant l’architecture LLM, il faut identifier qui héberge, administre,
sauvegarde et accède à distance.

HDS · Hébergeur de données de santé. La certification encadre les activités
d’hébergement réalisées pour le compte d’acteurs de santé.

INFRASTRUCTURE
LOCALE
Un établissement qui
héberge et opère lui-même
ses propres données n’a
pas à être certifié HDS
pour ce seul motif. Toute
activité confiée à un tiers
doit être qualifiée
séparément.
Preuve : hébergement,
administration,
sauvegarde, supervision,
support et accès distant
cartographiés

QUI HÉBERGE ?

CLOUD AZURE
Vérifier service, région,
offre, option de
déploiement et contrat.
Une fonction preview
n’entre pas
automatiquement dans le
périmètre certifié.
Preuve : certificat
courant et périmètre
contractuel

QUI ADMINISTRE ?

QUI SAUVEGARDE ?

CLOUD AMAZON
WEB SERVICES
(AWS)
Vérifier région, activité
HDS, service couvert et
responsabilités client. Une
région éligible ne couvre
pas chaque option.
Preuve : certificat et
architecture réelle

QUI SUPERVISE ?

QUI ACCÈDE À
DISTANCE ?

LIMITE

HDS ne démontre ni le contrôle d’accès au dossier patient, ni l’isolation de session, ni la
sécurité du code applicatif. Ces contrôles restent à concevoir et tester.

SOURCES

Agence du numérique en santé · HDS

Code de la santé publique · L1111-8

Microsoft · HDS

AWS · HDS

SUITE : PARCOURS DU GUIDE

03

### Page 4

GROWTHSYSTEMES / SÉCURITÉ LLM

PARCOURS

SOMMAIRE DU GUIDE

Chaque phase crée la capacité nécessaire à la suivante.

01

COMPRENDRE LES CHEMINS DE CONTAMINATION

Pages 5 à 7

02

DISTINGUER IDENTITÉS, AUTORISATION ET ISOLATION

Pages 8 à 9

03

CONSTRUIRE L’ARCHITECTURE DE RÉFÉRENCE

Pages 10 à 13

04

SÉCURISER EN LOCAL PUIS DANS LE CLOUD

Pages 14 à 19

05

DURCIR, TESTER ET EXPLOITER

Pages 20 à 24

INCIDENT → IDENTITÉ → AUTORISATION → ISOLATION → INFÉRENCE → PREUVE

ORDRE CAUSAL

04

### Page 5

GROWTHSYSTEMES / SÉCURITÉ LLM

01 · 1/3 · VOCABULAIRE IDENTITÉ

VOCABULAIRE DE L’IDENTITÉ ET DES DROITS
Ces termes décrivent des décisions différentes. Les confondre crée des permissions
trop larges.

OPENID CONNECT (OIDC)
Protocole d’identité qui fournit un jeton signé.
Le backend valide signature, émetteur,
audience et expiration.
issuer : fournisseur d’identité (IdP) émetteur ·
audience : backend destinataire · subject :
identifiant stable

GESTION DES IDENTITÉS ET DES
ACCÈS (IAM)
Identifie la personne ou l’application qui se
connecte. Elle ne détermine pas seule le droit
de lire un dossier patient.
Exemples : Keycloak, Entra ID, Cognito

IDENTITÉ WORKLOAD

AUTORISATION MÉTIER

Identité courte attribuée au backend pour
appeler Search, un LLM ou un coffre de
secrets.

Décision fondée sur l’identité, la ressource,
l’action et le contexte clinique comme la
relation de soins.

Exemples : ServiceAccount, Managed Identity,
rôle IAM

Calculée hors du LLM

ACCESS CONTROL LIST (ACL)

DENY-BY-DEFAULT

Liste de contrôle d’accès reliant identités ou
groupes à une ressource précise. Une ACL
fausse ou absente ouvre trop de données.

Une requête sans identité, périmètre ou
décision explicite est refusée. L’absence de
filtre ne produit jamais une recherche globale.

Appliquée avant le prompt

État sûr par défaut

RESSOURCE

OpenID Foundation · OpenID Connect Core 1.0

DÉFINITIONS AVANT USAGE

05

### Page 6

GROWTHSYSTEMES / SÉCURITÉ LLM

01 · 2/3 · VOCABULAIRE DONNÉES

VOCABULAIRE DES DONNÉES ET DE
L’INFÉRENCE

Une conversation, une recherche et un cache sur processeur graphique (GPU) sont
trois états distincts.

CONTAMINATION DE CONTEXTE

REQUÊTE STATELESS

Une donnée, instruction ou trace d’un
périmètre apparaît dans le traitement d’un
autre périmètre.

Le moteur ne réutilise aucun historique global
implicite. Tout contexte autorisé est fourni
pour la requête courante.

Exemple : patient A visible dans la réponse B

L’historique peut rester dans un stockage isolé
avec durée de vie (TTL)

GÉNÉRATION AUGMENTÉE PAR
RECHERCHE (RAG)

DONNÉES DE SANTÉ (PHI) ET
PERSONNELLES (PII)

Le système cherche des documents,
sélectionne des passages puis les ajoute au
prompt avant génération.

Protected Health Information et Personally
Identifiable Information désignent les données
de santé ou personnelles identifiantes.

La recherche applique les droits avant le modèle

Minimiser selon le besoin de la tâche

CACHE CLÉ-VALEUR (KV-CACHE)

TRAITEMENT GROUPÉ CONTINU

Mémoire d’inférence contenant les
représentations intermédiaires des tokens
déjà traités pour accélérer la génération.

Ordonnancement de plusieurs requêtes sur le
même moteur et les mêmes GPU pour
améliorer l’utilisation des ressources.

État distinct de l’historique applicatif

Le partage de calcul exige une isolation testée

SOURCES

vLLM · Automatic Prefix Caching

DÉFINITIONS AVANT ARCHITECTURE

Microsoft Presidio

06

### Page 7

GROWTHSYSTEMES / SÉCURITÉ LLM

01 · 3/3 · COMPRENDRE LA FUITE

LES CHEMINS DE CONTAMINATION DU
CONTEXTE

Le marqueur du patient A peut rejoindre la requête B avant, pendant ou après
l’inférence.

SESSION
clé trop faible
ou historique
global

→

RECHERCHE
RAG
filtre
d’organisation
absent ou droit
faux

→

CACHE APP
résultat
réutilisé hors
périmètre

→

SERVING
cache ou moteur
mal configuré

→

LOGS
trace sensible
accessible
ailleurs

ORDRE DE DIAGNOSTIC

PREUVE ATTENDUE

1. Comparer l’identité et la clé de session.

Deux patients synthétiques portent des
marqueurs impossibles à confondre. Aucun
marqueur A n’apparaît dans le retrieval, le
prompt, la sortie ou les traces de B. Le
timing se compare séparément.

2. Inspecter les passages récupérés et le
prompt final.
3. Vérifier caches applicatifs, relances et
réponse progressive.
4. Tester le moteur cache froid puis cache
chaud.

INVARIANT · Chaque étape conserve le même identifiant de requête, la
même identité canonique et la même version de règle.

SUITE : 02 · IAM, AUTORISATION, ISOLATION

07

### Page 8

GROWTHSYSTEMES / SÉCURITÉ LLM

02 · 1/2 · DÉCIDER

IAM, AUTORISATION ET ISOLATION
PROTÈGENT DES FRONTIÈRES DIFFÉRENTES
01

IAM UTILISATEUR

Établit qui appelle à partir
d’un jeton signé et validé.
Ne prouve pas le droit de
lire un patient précis.

02

03

Évalue identité, hôpital,
service, relation de soins,
action et ressource.

Réduit les données,
index, clés et services
qu’une erreur peut
atteindre.

Ne crée pas une séparation
physique des données.

Ne remplace pas la décision
métier.

AUTORISATION
MÉTIER

ISOLATION

IDENTITÉ SIGNÉE → DÉCISION MÉTIER → PÉRIMÈTRE TECHNIQUE → CHUNKS
AUTORISÉS → LLM
RÈGLE DE PRODUCTION

Le LLM ne décide jamais si un utilisateur peut voir un document. Il reçoit uniquement les
données déjà autorisées pour la requête courante.

SOURCES

OpenID Connect Core

GROWTHSYSTEMES

Open Policy Agent (OPA) · décision et application

08

### Page 9

GROWTHSYSTEMES / SÉCURITÉ LLM

02 · 2/2 · COMPARER

LES RESPONSABILITÉS DE SÉCURITÉ
CHANGENT ENTRE LOCAL ET CLOUD

La même décision doit posséder un responsable et une preuve dans chaque
environnement.
RESPONSABILITÉ

LOCAL OPEN SOURCE

AZURE

AMAZON WEB SERVICES
(AWS)

Utilisateur

Keycloak ou IdP OIDC

Microsoft Entra ID

Cognito ou IdP OIDC

Service

ServiceAccount et Vault

Managed Identity

Security Token Service
(STS), jetons temporaires

Règle métier

Backend et OPA

Backend et règles
source

Backend et règle
applicative

Recherche RAG

Row-Level Security (RLS),
sécurité par ligne PostgreSQL

AI Search avec filtre
serveur

Fine-Grained Access
Control (FGAC), contrôle
fin OpenSearch

Réseau et clés

Segmentation, Transport
Layer Security (TLS),
chiffrement en transit, Vault

Private Endpoint, Key
Vault

PrivateLink, Key
Management Service
(KMS)

Exploitation

L’entreprise opère patchs,
GPU et sauvegardes

Responsabilité
partagée et scope de
service

Responsabilité partagée
et scope de service

TEST DE DÉCISION

Chaque ligne doit nommer un propriétaire, une configuration, une trace et une procédure
d’incident. Une case vide devient un risque accepté ou un travail planifié.

SUITE : 03 · ARCHITECTURE DE RÉFÉRENCE

09

### Page 10

GROWTHSYSTEMES / SÉCURITÉ LLM

03 · 1/4 · ARCHITECTURE CIBLE

UNE REQUÊTE PATIENT A RESTE CONFINÉE
JUSQU’À LA RÉPONSE

L’identité établit l’appelant. L’adaptateur clinique vérifie le droit à chaque requête. Le retrieval exige un périmètre
serveur. Le GPU mutualise le calcul, jamais la session.
FLUX HOSPITALIER DE BOUT EN BOUT
REQUÊTE

DPI = DOSSIER PATIENT INFORMATISÉ

MÉDECIN A

PATIENT SÉLECTIONNÉ

CIBLE A

→

Question sur le Patient A
patient_id A
encounter_id A

SMART on FHIR (profil d’autorisation et format standard d’échange clinique)
peut transmettre le patient sélectionné au dossier patient informatisé (DPI).
Ce contexte désigne la cible, sans prouver le droit.
PÉRIMÈTRE SÉCURISÉ · BACKEND + DONNÉES + IA

AUTHENTIFICATION MÉDECIN A

CIBLE A DU DPI · À VÉRIFIER

EXEMPLE
LOCAL

3 · RAG SÉCURISÉ

2 · AUTORISATION

A ESNOPÉR

ADAPTATEUR CLINIQUE

1 · IDENTITÉ

FOURNISSEUR
D’IDENTITÉ (IDP)

TOKEN VALIDÉ

Valide signature, issuer,
audience, expiration et
identité du médecin.

→

Interroge la source autoritative
et vérifie professionnel actif,
habilitation, relation de soins et
encounter à chaque requête.

SCOPE A

→

allow + AuthorizedScope A +
trace_id
AuthorizedScope : périmètre
d’accès calculé côté serveur

API (INTERFACE
LOGICIELLE) DE
RECHERCHE
SCELLÉE

Exige un AuthorizedScope
serveur, injecte le filtre
puis refuse si un champ
manque.
organization_id ·
patient_id A
encounter_id A ·
subject_id

Open Policy Agent (OPA) si
plusieurs services
partagent les règles

AUCUNE RECHERCHE SANS SCOPE

CHUNKS A UNIQUEMENT

5 · SORTIE

↓

vLLM · SERVING PRIVÉ

VALIDATION + RÉPONSE

4 · SERVEUR IA LOCAL · TRAITEMENT

Sources dans le scope A,
absence d’ID B, format attendu.

GROUPÉ + GPU PARTAGÉS

↖ RETOUR AU MÉDECIN A

GPU MUTUALISÉ, ÉTATS
SÉPARÉS

←

RÉPONSE PATIENT A

RTX PRO 6000

exemple de GPU serveur

REQ A état A · blocs KV A

SORTIE A

REQ B état B · blocs KV B

Session serveur : organisation + patient +
encounter + subject + conversation, avec
TTL. Blocs KV par requête. cache_salt
protège seulement la mise en cache
automatique des préfixes (APC).

TRACE MINIMALE

trace_id

scope_hash

DIRECT AU RAG OU À vLLM
⊘ ACCÈS
BLOQUÉ

SOURCES

SMART on FHIR

GROWTHSYSTEMES

Keycloak

Qdrant

décision

policy_version

BASELINE

refus sans
scope

vLLM

modèle

Trace technique sans PHI.
Accès clinique journalisé
séparément.

cache de préfixes APC
désactivé au départ

options avancées
après mesure

identifiants passages

session
composite

OpenTelemetry

10

### Page 11

GROWTHSYSTEMES / SÉCURITÉ LLM

03 · 2/4 · AUTORISATION ET SESSION

L’AUTORISATION CLINIQUE EST RECALCULÉE
À CHAQUE REQUÊTE
SOURCES
FIABLES

ADAPTATEUR
CLINIQUE

jeton signé et
professionnel actif
DPI, FHIR ou ACL
métier autoritative
patient, encounter,
action et finalité
demandés

→

APPLICATION

Réinterroge la source à
chaque requête et
produit une décision
bornée.
allow ou deny
explicite

deny : aucune
donnée récupérée
allow : session
serveur composite

→

nouveau contrôle au
tour suivant

AuthorizedScope
produit côté serveur
policy_version et
trace_id

CLÉ DE SESSION SERVEUR

URGENCE BREAK-GLASS

organisation + patient + encounter
+ subject + conversation

Motif obligatoire, périmètre minimal, durée
courte, alerte immédiate et revue a
posteriori. Aucun rôle d’urgence
permanent.

TTL, chiffrement, propriétaire, verrou de
concurrence et idempotence. Champ absent : refus.

INVARIANT

Le contexte envoyé par le DPI désigne une cible. Seule la décision clinique fraîche autorise
son accès. Le navigateur ne fabrique ni la session, ni le scope.

SOURCES

OpenID Connect Core

SUITE : INGESTION ET RETRIEVAL

SMART on FHIR

11

### Page 12

GROWTHSYSTEMES / SÉCURITÉ LLM

03 · 3/4 · DONNÉES ET RETRIEVAL

L’INGESTION ATTRIBUE LE PÉRIMÈTRE AVANT
TOUTE RECHERCHE

Un filtre fiable exige des métadonnées fiables. Un document incomplet n’entre jamais
silencieusement dans l’index clinique.

INGESTION

MÉTADONNÉES
SERVEUR

DPI OU
DOCUMENT

→

source +
propriétaire
connus

organisation,
patient, encounter,
document,
classification

produit par
l’adaptateur
clinique

complet : indexer
absent ou
incohérent :
quarantaine

→

FILTRE
SERVEUR

API DE
RECHERCHE

AUTHORIZEDSCOPE
REQUÊTE

VALIDATION

→

scope non nul
obligatoire, aucun
filtre client
accepté

→

PostgreSQL :
lignes (RLS)
Document-Level
Security (DLS) :
documents
OpenSearch
Qdrant :
métadonnées

BASELINE LEAN

TESTS BLOQUANTS

PostgreSQL + pgvector + RLS si cette base est
déjà exploitée. Qdrant seulement si volume,
latence ou fonctions vectorielles le justifient.

Document sans métadonnée, scope absent, filtre
omis, route directe, patient B, retry et job
d’ingestion rejoué doivent tous échouer
proprement.

SORTIE AUTORISÉE · scope_hash + filtre appliqué + identifiants des passages
+ décision + trace_id
SOURCES

PostgreSQL · Row Security

SUITE : NIVEAUX D’ISOLATION

Qdrant · Multitenancy

12

### Page 13

GROWTHSYSTEMES / SÉCURITÉ LLM

03 · 4/4 · LIMITER L’IMPACT

LE NIVEAU D’ISOLATION DÉPEND DE
L’IMPACT D’UNE ERREUR

Dans ce cas hospitalier, une fuite Patient A/B est traitée comme critique, sauf analyse
de risque documentée contraire. Le niveau retenu exige une preuve testée.

LOGIQUE

Même index avec organisation, contrôle d’accès ou sécurité
par ligne injectés côté serveur.

Risque : filtre ou
règle erronée.

INDEX

Un index, espace logique ou partition par hôpital, puis droits
internes.

Risque : mauvais
routage.

RESSOURCES

Stockage, clés, recherche ou serving séparés selon
l’organisation.

Risque : erreur
d’orchestration.

ENVIRONNEMENT

Compte, abonnement, cluster, réseau et administration
distincts.

Coût et
exploitation
maximaux.

CHOIX DE LA FRONTIÈRE

CAS HÔPITAL · IMPACT CRITIQUE

Impact d’une fuite, nombre d’organisations,
exigences contractuelles, capacité
d’exploitation et preuve demandée par
l’établissement.
Une isolation logique reste acceptable
seulement si la recherche sans filtre est
impossible, le refus par défaut et les tests
croisés automatisés.

À l’hôpital, les données de santé sont
fortement réglementées et couvertes par le
secret médical. Cette architecture traite
donc une fuite Patient A/B comme critique,
sauf analyse documentée contraire.
Le dossier patient informatisé conserve les
données nécessaires au soin selon leur
durée légale. Aucune copie IA additionnelle
(prompt, réponse, journal ou cache) sans
finalité documentée.

SOURCES

CNIL · IA et santé

SUITE : 04 · SÉCURISATION LOCALE

CNIL · minimisation

PostgreSQL · sécurité de ligne

13

### Page 14

GROWTHSYSTEMES / SÉCURITÉ LLM

04 · 1/6

SÉCURISATION LOCALE

SUITE : ARCHITECTURE LOCALE

14

### Page 15

GROWTHSYSTEMES / SÉCURITÉ LLM

04 · 2/6 · ARCHITECTURE LOCALE

LA BASELINE LOCALE RÉUTILISE D’ABORD
LES SERVICES DÉJÀ EXPLOITÉS
GATEWAY +
ADAPTATEUR

→

IDP OIDC EXISTANT

OPA, moteur de décision
central, seulement si
règles partagées. Le
backend applique.

Keycloak si nécessaire

→

POSTGRESQL +
PGVECTOR
baseline si RLS déjà
maîtrisée

→

VLLM
serving privé

IDENTITÉ SERVICE ET SECRETS

OPTIONS CONDITIONNELLES

Compte machine dédié et privilèges
minimaux. Vault devient utile si la rotation,
l’émission courte ou l’audit des secrets ne
sont pas déjà couverts.

Qdrant si le besoin vectoriel dépasse
PostgreSQL. Pour Ollama, garder l’API locale
privée et ajouter une authentification externe.
Séparer les processus si le risque l’exige.

ACTIVATION PRAGMATIQUE

Commencer par identité signée, policy métier, filtre obligatoire, session isolée, endpoint
privé et tests croisés. Ajouter anonymisation ou ressources dédiées après mesure du risque.

SOURCES

Keycloak

OPA

Vault

SUITE : ISOLATION GPU ET KV-CACHE

vLLM

Ollama

15

### Page 16

GROWTHSYSTEMES / SÉCURITÉ LLM

04 · 3/6 · SERVING LOCAL

L’ISOLATION DES SESSIONS ET DU KV-CACHE SUR
GPU MUTUALISÉ SE CONFIGURE ET SE TESTE
Les requêtes A et B peuvent partager le même GPU. Stockage de session, état KV par
requête et mise en cache automatique des préfixes (APC) forment trois frontières
distinctes.
PATIENT
A
Session
composite A

PATIENT
B
Session
composite B

REQUÊTE A

BLOCS KV A

organisation +
patient + encounter
+ subject +
conversation

allocation du moteur
pour la requête A

REQUÊTE B

BLOCS KV B

clé serveur
différente, TTL et
aucun historique
global

allocation du moteur
pour la requête B

→

1 GPU MUTUALISÉ · EXEMPLE MATÉRIEL

→

NVIDIA RTX PRO 6000 Blackwell
Server Edition
96 Go GDDR7 · baseline : APC
désactivé

Si APC est activé, le gateway
injecte un cache_salt secret et
imprévisible par périmètre.

VLLM · SERVEUR D’INFÉRENCE

OLLAMA · SERVEUR D’INFÉRENCE

Démarrer avec la mise en cache automatique
des préfixes (APC) désactivée. Si le gain
justifie son activation, le gateway injecte une
clé secrète cache_salt propre au périmètre.
Elle limite la réutilisation du cache, sans isoler
la session ni les blocs KV.

Ollama utilise un KV-cache pour accélérer
l’inférence. Ce cache n’isole pas les sessions.
L’API locale n’exige pas d’authentification.
Garder l’API privée et séparer les processus si
le risque l’exige.

QUALIFICATION

Tester cache_salt absent, erroné et réutilisé, puis A/B en cache froid et chaud, réponse
progressive, annulation, délai dépassé, relance, redémarrage, saturation et endurance.
Conserver version moteur, ordonnanceur, politique APC et résultat.
SOURCES

vLLM · sécurité

vLLM · cache automatique de préfixes (APC)

Ollama · KV-cache

Ollama · API locale

NVIDIA · RTX PRO 6000

SUITE : 04 · SÉCURISATION CLOUD

16

### Page 17

GROWTHSYSTEMES / SÉCURITÉ LLM

04 · 4/6

SÉCURISATION CLOUD

SUITE : AZURE ET AWS

17

### Page 18

GROWTHSYSTEMES / SÉCURITÉ LLM

04 · 5/6 · AZURE + AWS

AZURE ET AWS APPLIQUENT LA MÊME CHAÎNE
DE SÉCURITÉ
Les services changent. La décision clinique, le scope Patient A et le filtre documentaire restent
dans le backend.
UTILISATEUR

ENTRA ID

services managés

Identité utilisateur
et jeton OIDC.

AWS

RAG

MODÈLE

OIDC

AZURE

services managés

BACKEND + POLICY

COGNITO OU IDP

Identité utilisateur
et jeton.

→

BACKEND

→

Managed Identity
et adaptateur
clinique à chaque
requête.

→ BACKEND + IAM

Rôle STS et
adaptateur
clinique à chaque
requête.

AZURE OPENAI

→ Appel direct sans

AI SEARCH

OPENSEARCH

→

historique
implicite.
Responses ou
Threads :
propriétaire, droits
et TTL.

Filtre Patient A
injecté côté
serveur.

→

RÉSEAU · CLÉS ·
TRACE

→

Filtre ou DLS
Patient A injecté.
FGAC autorise.

BEDROCK

Appel modèle
sans historique
implicite. Agents
ou sessions :
propriétaire, droits
et TTL.

PRIVATE
ENDPOINT

Key Vault · logs ·
réseau privé.

→

PRIVATELINK +
KMS

CloudTrail · réseau
privé · clés.

INVARIANT

IAM cloud autorise le backend à appeler un service. Il ne calcule pas seul si le médecin peut lire le Patient A.
Cette décision reste reliée au DPI, puis traduite en filtre RAG.

DROIT CLINIQUE

SERVING MANAGÉ

PORTÉE HDS

Le backend valide le jeton puis
interroge le DPI, FHIR ou l’ACL
source. Un rôle « médecin » ne
suffit pas pour ouvrir le Patient
A.

Le navigateur n’appelle jamais
le modèle. Le backend
transmet la question, les
chunks A et un état de
conversation borné.

Autohéberger son propre SI
n’impose pas à lui seul une
certification HDS. Un tiers ou
cloud doit couvrir les activités
réellement opérées.

SOURCES

ANS · HDS

GROWTHSYSTEMES

Azure · Security filters

Azure · Données et état

AWS · IAM + STS

Bedrock · Données

18

### Page 19

GROWTHSYSTEMES / SÉCURITÉ LLM

04 · 6/6 · CE QUI CHANGE

LE MODE D’HÉBERGEMENT FIXE LES
RESPONSABILITÉS ET LES PREUVES
CLOUD MANAGÉ

LOCAL · VLLM

VLLM SUR KUBERNETES
CLOUD

Le fournisseur opère le service
d’inférence. Le client choisit
région, mode, fonctions avec
état, rétention, réseau, journaux
et accès.

L’hôpital opère versions, GPU,
ordonnanceur, KV-cache, réseau,
sauvegarde et reprise.

RESPONSABILITÉ

LOCAL

Azure Kubernetes Service (AKS)
ou Elastic Kubernetes Service
(EKS) fournit le socle. Versions,
GPU, KV-cache, ordonnanceur et
reprise restent à votre charge.

CLOUD MANAGÉ

VLLM SUR KUBERNETES
CLOUD

Droit
médecin→patient

Backend hospitalier

Backend hospitalier

Backend hospitalier

Filtre RAG + session

À votre charge

À votre charge

À votre charge

Serving GPU + KV

À votre charge

Fournisseur

À votre charge

Identité workload

Compte machine dédié, coffre si
nécessaire

Managed Identity ou rôle IAM

Identité pod/workload
dédiée

Réseau, clés, trace

Segmentation, TLS, coffre, logs

Endpoint privé, clés et logs
activés

Réseau cloud + serving
durci

service + modèle

région + mode

état + TTL

accès opérateur

entraînement + soustraitants

contrat + périmètre
HDS

rétention +
suppression

AVANT ACTIVATION CLOUD

DÉCISION

Chaque champ possède une preuve officielle et contractuelle. Une fonction preview, un mode global ou un log non
activé restent hors baseline jusqu’à validation.
SOURCES

Azure · Responsabilités

AWS · Responsabilités

SUITE : 05 · DURCISSEMENT ET PREUVE

Microsoft · HDS

vLLM · Prefix caching

19

### Page 20

GROWTHSYSTEMES / SÉCURITÉ LLM

05 · 1/5 · DURCIR

LES AUTRES VULNÉRABILITÉS ACTIVENT DES
CONTRÔLES CIBLÉS
ÉCHEC CIBLÉ

CONTRÔLE

COÛT OU LIMITE

Prompt injection

séparer instructions et données,
permissions outils, validation de sortie

refus et faux positifs

tests d’instructions
adverses

Poisoning RAG

provenance, signature, revue et
version des sources

pipeline
documentaire

source attribuable par
chunk

Exfiltration par
outil

liste d’outils autorisés, droits courts,
validation humaine selon impact

friction
opérationnelle

appel refusé hors
périmètre

Secrets et
dépendances

Vault, versions épinglées, images
signées, analyse de la chaîne logicielle

maintenance
continue

inventaire et
provenance

Logs sensibles

identifiants opaques, rétention, accès
restreint, masquage des données

diagnostic moins
détaillé

aucune PHI dans traces

Données non
minimisées

Presidio ou pseudonymisation lorsque
nécessaire

faux négatifs,
mapping, latence

rappel mesuré et
réidentification testée

OUTILS CONDITIONNELS

Presidio · minimisation PII/PHI

PREUVE

OpenTelemetry · traces sans PHI

ÉVITER LA COMPLEXITÉ INUTILE

Corriger session, retrieval, identités service et serving avant d’ajouter anonymisation, purge
KV systématique ou ressources par patient. Tester aussi saturation, quotas et refus de
service. Chaque couche nomme son échec, son coût et son test.
SOURCES

Presidio

GROWTHSYSTEMES

OpenTelemetry

20

### Page 21

GROWTHSYSTEMES / SÉCURITÉ LLM

05 · 2/5 · VÉRIFIER

LES TESTS DÉMONTRENT L’ISOLATION DE
BOUT EN BOUT
1

CRÉER LES MARQUEURS

2

EXÉCUTER LA MATRICE A/B

3

INSPECTER CHAQUE
FRONTIÈRE

Deux hôpitaux et deux patients synthétiques
avec chaînes uniques.

Froid/chaud, séquentiel/concurrent,
réponse progressive/annulation,
délai/relance, redémarrage, montée en
charge, saturation et endurance.

Décision, scope_hash, filtre,
passages, session, salt présent,
ordonnanceur de requêtes, sortie et
trace sans PHI.

4

CONSERVER LA PREUVE
Versions moteur/modèle, policy, dataset,
configuration, résultat, date et propriétaire.

AI ENGINEER · 18 MIN 58

How to Secure Agents using
OAuth
Jared Hanson explique la différence entre
identité utilisateur, délégation OAuth et
identité de service pour accéder à des
ressources privées.
À regarder après la page IAM. Limite : cette
vidéo ne prouve pas l’isolation RAG, KV-cache
ou HDS.

CRITÈRE DE SORTIE · Zéro marqueur croisé et chaque absence de scope,
filtre ou métadonnée produit un refus vérifiable.
RESSOURCE

youtube.com/watch?v=blmAkayzE8M

SUITE : 05 · PASSAGE EN PRODUCTION

21

### Page 22

GROWTHSYSTEMES / SÉCURITÉ LLM

05 · 3/5 · EXPLOITER

LE PASSAGE EN PRODUCTION ATTRIBUE
CHAQUE CONTRÔLE À UN PROPRIÉTAIRE

Une architecture exploitable nomme qui surveille, qui arrête, qui restaure et quelle
preuve clôt l’incident.
COMPOSANT

PROPRIÉTAIRE

ALERTE MINIMALE

RÉPONSE ATTENDUE

Autorisation
clinique

équipe DPI / IAM métier

deny anormal, break-glass,
source indisponible

refus sûr, alerte,
revue

Ingestion + RAG

équipe data clinique

métadonnée absente, scope
vide, chunk croisé

quarantaine, blocage
de l’index

Session
backend

équipe applicative

clé incomplète, collision,
TTL dépassé

invalider et
reconstruire

Serving vLLM

équipe plateforme IA

saturation, erreur worker,
salt absent

mode dégradé ou
arrêt

Cloud/HDS

responsable sécurité SI, délégué à la
protection des données, achats

changement région, service,
contrat ou rétention

suspendre jusqu’à
revalidation

Audit

centre opérationnel de sécurité

corrélation A/B ou PHI dans
trace technique

isoler, préserver la
preuve, notifier

ARRÊT D’URGENCE

ROLLBACK

RESTAURATION

ASTREINTE

Désactiver la route LLM
sans couper l’accès au
DPI. Révoquer sessions
et identités workload
compromises.

Revenir à la policy,
l’index, le modèle et la
configuration serving
validés.

Restaurer store et index
depuis une sauvegarde
testée, puis rejouer
l’ingestion
idempotente.

Critères d’escalade,
coordonnées, délai
cible, runbook et
exercice d’incident
documentés.

BASELINE LEAN

Un propriétaire et une alerte minimale par frontière critique, un arrêt sûr, un rollback testé et
un exercice A/B. Ajouter une redondance N+1, un cluster ou des ressources dédiées
seulement si la criticité et l’objectif de niveau de service (SLO) l’exigent.

SUITE : 05 · VIDÉOS POUR ALLER PLUS LOIN

22

### Page 23

GROWTHSYSTEMES / SÉCURITÉ LLM

05 · 4/5 · POUR ALLER PLUS LOIN

4 VIDÉOS POUR APPROFONDIR LA
SÉCURITÉ DES SYSTÈMES IA

Agents, code généré, infrastructure LLM et Model Context Protocol (MCP) : quatre angles
complémentaires à appliquer après les contrôles de ce guide.

BENOIT FERRERE · 41 MIN

AI ENGINEER · 22 MIN

Cartographier les cinq couches de sécurité.
Contrôler réseau, outils et passerelle MCP.
Définir tests, objectifs de service et gouvernance.

Mesurer la surface créée par le code agentique.
Bloquer dépendances hallucinées et paquets piégés.
Dédier des passes outillées à la sécurité.

Sécurisez vos agents IA

Sécuriser la supply chain agentique

REGARDER LA VIDÉO

REGARDER LA VIDÉO

AI ENGINEER · NVIDIA · 20 MIN

AI ENGINEER · LENSES · 24 MIN

Traiter le LLM comme une infrastructure critique.
Réduire privilèges, réseau plat et secrets exposés.
Choisir des contrôles soutenables en production.

Réduire la surface d'attaque du serveur MCP.
Contraindre entrées, sorties et données retournées.
Authentifier les agents avec OAuth 2.1.

Sécuriser l'infrastructure LLM

REGARDER LA VIDÉO

SUITE : 05 · DÉCISION ET CTA

Passer un serveur MCP en production

REGARDER LA VIDÉO

23

### Page 24

GROWTHSYSTEMES / SÉCURITÉ LLM

05 · 5/5 · PROCHAINE DÉCISION

VÉRIFIEZ LES FRONTIÈRES AVANT
LA MISE EN PRODUCTION
Une revue utile relie chaque donnée, identité, permission et cache à une frontière
testable.

IDENTITÉ

AUTORISATION

Quelle source établit l’appelant et le workload
?

Où la décision patient ou document est-elle
appliquée ?

ISOLATION

PREUVE

Quel impact maximal reste possible après une
erreur ?

Quels tests démontrent l’absence de
contamination ?

FAIRE ÉVALUER VOTRE ARCHITECTURE IA
ÉVALUER MON ARCHITECTURE

GROWTHSYSTEMES / ARCHITECTURE IA

24
