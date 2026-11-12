Source : https://www.skool.com/growthsystemes/classroom/5a70d875?md=41d51f3ec4094a8ba61a44ec92cb853c

---
type: ressource-skool
title: "Roadmap Ingénieur IA (les meilleurs ressources)"
section: "Ressources"
communaute: "growthsystemes (Skool) — cours Ressources"
video: "https://www.youtube.com/watch?v=H95fP1Yu3wg"
duree_video: 1m04s
capture: 2026-11-12
pdf: [roadmap-ai-engineer-production.pdf]
tags: [skool, raw, ressource]
---

# Roadmap Ingénieur IA (les meilleurs ressources)

> Ressource brute — couche `raw/`, **immuable**. Texte sous la vidéo + contenu des PDF joints (pdftotext).
> Citation dans le wiki : `(source: [[2026-11-12-skool-01-roadmap-ingenieur-ia-les-meilleurs-ressources]] p. N)`

---

## Texte sous la vidéo

_(aucun texte sous la vidéo)_

---

## PDF : Roadmap complète - Ingénieur IA

Fichier : [roadmap-ai-engineer-production.pdf](roadmap-ai-engineer-production.pdf) · 54 pages

### Page 1

GROWTHSYSTEMES / AI ENGINEERING

ROADMAP AI ENGINEER · ÉDITION 2026

ROADMAP
INGÉNIEUR IA.
Une progression technique complète. Chaque module
explique le concept, le mécanisme, les choix de production, la
preuve attendue et les meilleures ressources pour aller plus
loin.
31 SUJETS

ORDRE CAUSAL

RÈGLE

Fondations, multimodal, RAG,
agents, sécurité, production.

Chaque module dépend de la
preuve produite avant lui.

Lire, construire, mesurer,
seulement ensuite avancer.

BENOIT FERRERE
GROWTHSYSTEMES

GROWTHSYSTEMES / AI ENGINEERING

01

### Page 2

GROWTHSYSTEMES / AI ENGINEERING

SOMMAIRE

SOMMAIRE DE LA ROADMAP
DANS L'ORDRE D'IMPLÉMENTATION.
00 · LEXIQUE

Les 13 termes nécessaires avant de construire

03-04

01 · FONDATIONS

Rôle, logiciel, transformer, prompts et choix du modèle

05-10

02 · RECHERCHE & RAG

Documents, chunking, recherche, reranking et évaluation

11-19

03 · MULTIMODAL

Image, vidéo, audio, recherche et exploitation

20-25

04 · AGENTS

Décision, harness, mémoire, tools, patterns et MCP

26-32

05 · QUALITÉ & ADAPTATION

Évaluations, traces, multi-agent et fine-tuning

33-38

06 · INFÉRENCE

Prefill, mémoire, CUDA, benchmark et serving

39-43

07 · SÉCURITÉ & CAS LOCAL

Risques, injection, red team et agent de code local

44-48

08 · PRODUCTION

Harness, reprise, rollback et déploiement

49-50

09 · RESSOURCES & LIVRAISON

Outils, vidéos, livres et projet à livrer

51-54

COMMENT L'UTILISER

Commence au premier module dont le critère reste à démontrer. Les pages suivantes forment un parcours
d'implémentation ordonné.

GROWTHSYSTEMES / SOMMAIRE

02

### Page 3

GROWTHSYSTEMES / AI ENGINEERING

LEXIQUE INGÉNIEUR IA · 01 À 07

COMPRENDRE LES MODÈLES
ET LEUR EXÉCUTION.

Sept termes pour distinguer unité de calcul, capacité du modèle, apprentissage,
recherche et coût d'exécution.

IA ET AGI

L'IA actuelle exécute des tâches définies avec des capacités apprises. L'AGI désigne une
intelligence générale encore hypothétique, capable de transférer largement ses compétences. En
production, on évalue des comportements observables, jamais une intelligence supposée.

LARGE LANGUAGE MODEL · LLM

Réseau neuronal entraîné à prédire le prochain token à partir d'un contexte. Ses poids encodent
les régularités apprises durant l'entraînement. L'application apporte données à jour, outils,
validation et contrôle.

TOKEN

Unité minimale traitée par le modèle. Selon le tokenizer, un token peut représenter un mot, une
partie de mot, un signe ou un fragment de code. Le contexte, la facturation et la génération se
mesurent en tokens.

EMBEDDINGS

Vecteurs numériques qui placent textes, images ou objets proches selon une similarité apprise.
Ils servent au retrieval, au clustering et à la détection de proximité. Un jeu annoté relie cette
distance à la pertinence métier.

ENTRAÎNEMENT

Optimisation des poids d'un modèle sur des données pour réduire une erreur. Pré-entraînement,
instruction tuning et alignement poursuivent des objectifs différents. L'entraînement exige
données, calcul et évaluations, contrairement à un simple changement de prompt.

INFÉRENCE

Exécution d'un modèle déjà entraîné pour produire une sortie. Le prefill traite le contexte, puis le
decode génère token après token. Longueur, batching, cache et matériel déterminent latence,
débit, mémoire et coût.

BASE VECTORIELLE

Système qui stocke vecteurs, contenus et métadonnées, puis exécute une recherche
approximative avec filtres. Il doit gérer versions, permissions, suppression et sauvegarde. Une
extension PostgreSQL suffit souvent avant une infrastructure spécialisée.

GROWTHSYSTEMES / LEXIQUE MODÈLES

01

02

03

04

05

06

07

03

### Page 4

GROWTHSYSTEMES / AI ENGINEERING

LEXIQUE INGÉNIEUR IA · 08 À 13

CONSTRUIRE LE CONTEXTE
ET LE SYSTÈME.

Six termes pour organiser connaissance, décisions, actions et adaptation du
comportement.

AGENT IA

Système où un modèle choisit une action ou un outil, observe le résultat, puis décide de la
suite dans une boucle bornée. Il exige permissions minimales, critères d'arrêt, traces et
évaluations. Utilise-le lorsque le chemin dépend des observations successives.

08

RETRIEVAL-AUGMENTED GENERATION · RAG

Pipeline qui retrouve des passages externes et les injecte dans le contexte avant
génération. Il apporte connaissance fraîche, privée ou citable sans modifier les poids. Sa
qualité dépend surtout de l'ingestion, du retrieval et des évaluations.

09

FENÊTRE DE CONTEXTE

Budget maximal de tokens partagé entre instructions, demande, historique, documents,
sorties d'outils et réponse. Sa taille augmente la capacité disponible. Sélection,
compression et priorité déterminent la qualité d'utilisation.

10

FINE-TUNING

Adaptation des poids avec des exemples ciblés pour modifier comportement, style, format
ou performance sur une tâche. La connaissance fraîche reste dans une source externe. Une
baseline et des evals précisent le résidu à traiter.

11

PROMPT ENGINEERING

Conception et test des instructions, exemples, contraintes et formats d'un appel au modèle.
Le prompt doit être versionné et évalué sur des cas représentatifs. Son périmètre couvre
une interaction dans une architecture plus large.

12

CONTEXT ENGINEERING

Construction de l'état informationnel complet fourni au modèle à chaque étape. Cela inclut
instructions, historique sélectionné, retrieval, outils, mémoire, budgets et permissions. Le
travail consiste autant à exclure le bruit qu'à ajouter une information utile.

GROWTHSYSTEMES / LEXIQUE SYSTÈMES

13

04

### Page 5

GROWTHSYSTEMES / AI ENGINEERING

MODULE 01 · FONDATIONS

LE RÔLE D'UN
AI ENGINEER.

Le modèle fournit une capacité probabiliste. L'AI Engineer transforme cette capacité en
produit mesurable, observable, sécurisé et maintenable.

LE PÉRIMÈTRE
Le travail commence avec un modèle
accessible par API ou exécutable localement. Il
couvre ensuite la sélection du contexte, la
recherche documentaire, les outils, l'état, les
évaluations, le serving et les opérations.
L'objectif est de produire un comportement
utile dans un système dont les entrées, sorties
et limites sont explicites.
Un ML Engineer optimise surtout données
d'entraînement, features, modèles et pipelines
ML. Un AI Engineer travaille fréquemment avec
des foundation models disponibles, puis
construit l'application et le contrôle autour. Les
deux rôles se recouvrent sur l'évaluation, le
déploiement, la performance et la
gouvernance.

LA QUESTION QUI STRUCTURE LA
ROADMAP
À chaque échec, identifie la couche
concernée: capacité du modèle, connaissance,
contexte, action ou contrôle. Une permission
relève du contrôle d'accès. Une donnée live
vient d'un tool. Un chemin prédéfini utilise un
workflow déterministe.

LIVRE · MODULES 01 À 29

AI Engineering, Chip Huyen. À lire comme colonne
vertébrale: modèles, évaluation, RAG, agents et
production.

CRITÈRE DE PASSAGE

Décrire ton système par ses données,
décisions, effets et preuves, sans utiliser le
nom d'un framework.

POUR
APPROFONDIR

RESSOURCE : Chip Huyen · AI Engineering

RESSOURCE : Anthropic · Building effective agents

SUITE · LES PRÉREQUIS D'INGÉNIERIE LOGICIELLE.
GROWTHSYSTEMES / RÔLE

05

### Page 6

GROWTHSYSTEMES / AI ENGINEERING

MODULE 02 · FONDATIONS

LES PRÉREQUIS
D'INGÉNIERIE LOGICIELLE.

Un système IA échoue souvent comme un système distribué ordinaire: timeout, données
invalides, secret exposé, retry dangereux, version non reproductible.

PYTHON ET CONTRATS
Maîtrise typing, exceptions, packages,
environnements, async et tests. Une réponse de
modèle reste une entrée externe. Valide son
format, borne sa taille et sépare le texte destiné
au modèle de l'état utilisé par le programme.

FUNDAMENTALS OF
SOFTWARE
ARCHITECTURE
Mark Richards et Neal
Ford. Décisions,
compromis, modularité,
caractéristiques et
gouvernance.

HTTP, REPRISE ET EFFETS
Comprends POST, JSON, streaming, timeout,
retry, rate limit et idempotence. Distingue erreur
réseau, refus fournisseur, réponse invalide et
échec métier. Un retry sûr exige une opération
idempotente ou une clé dédiée.

REPRODUCTIBILITÉ ET PREUVE

DESIGNING DISTRIBUTED
SYSTEMS

Versionne code, prompts, schémas, jeux
d'évaluation et configuration. Docker fixe
l'environnement. Les logs relient request ID,
version, durée, statut et erreur. Tests unitaires,
intégration et evals couvrent des risques
différents.

Brendan Burns. Latence,
fiabilité, idempotence,
composants et patterns
distribués.

CRITÈRE DE PASSAGE

Un clone propre lance le service, reproduit
les tests et retrouve chaque erreur avec un
identifiant unique.

1 À 2
RESSOURCES

RESSOURCE : Python · Tutorial officiel

ORDRE DE LECTURE

Architecture avant orchestration IA. Ouvre
le chapitre correspondant au blocage
courant, puis applique-le au service LLM.

RESSOURCE : Docker · Get started

SUITE · COMMENT FONCTIONNE UN TRANSFORMER.

GROWTHSYSTEMES / FONDATIONS LOGICIEL

06

### Page 7

GROWTHSYSTEMES / AI ENGINEERING

MODULE 03 · FONDATIONS

COMMENT FONCTIONNE
UN TRANSFORMER.

Le mécanisme fondamental à comprendre: un LLM reçoit des tokens, calcule leur contexte,
puis prédit le prochain token. La génération répète cette opération jusqu'à l'arrêt.

CORPUS ET OBJECTIF

Le pré-entraînement utilise un échantillon massif de
pages web, livres, code et données sélectionnées. Le
modèle ajuste ses paramètres pour réduire l'erreur de
prédiction du prochain token.

TOKENS ET REPRÉSENTATIONS

Le tokenizer transforme le texte en identifiants.
Chaque identifiant devient un vecteur auquel la
position est ajoutée. Les couches successives
construisent une représentation dépendante du
contexte.

ATTENTION ET LOGITS

LES POIDS SONT DES VALEURS
NUMÉRIQUES APPRISES

LLMS FROM
SCRATCH

Livre et code
officiel

Query, key et value permettent à chaque position de
pondérer les tokens utiles dans le contexte. La
dernière couche produit un score par token du
vocabulaire. Sampling et règles d'arrêt choisissent le
token suivant.

POIDS, TAILLE ET MÉMOIRE

Les milliards de paramètres sont des nombres stockés
en mémoire. Sept milliards de poids en BF16 occupent
environ 14 Go avant le KV cache et le runtime. En 4
bits, les poids approchent 3,5 Go. La quantification
réduit la précision numérique pour diminuer mémoire
et coût, avec une qualité à mesurer sur la tâche.

NGROK : QUANTIZATION FROM THE
GROUND UP
Pourquoi un LLM est lourd, comment le
nombre de bits change mémoire, vitesse et
qualité.

CRITÈRE DE PASSAGE

Expliquer tokenisation, attention, logits et
quantification sur une requête représentative.

1 À 2
RESSOURCES

RESSOURCE : Attention Is All You Need

3Blue1Brown : comprendre le transformer en
vidéo

RESSOURCE : ngrok : quantification expliquée

SUITE · COMMENT UN LLM GÉNÈRE DU TEXTE.

GROWTHSYSTEMES / TRANSFORMER

07

### Page 8

GROWTHSYSTEMES / AI ENGINEERING

MODULE 04 · FONDATIONS

COMMENT UN LLM
GÉNÈRE DU TEXTE.

La qualité et le coût d'un appel dépendent de ce que le modèle reçoit, de la manière dont il
génère et du format exigé en sortie.

TOKENISATION

ARRÊT ET RÉPÉTITION

Un token représente une unité du tokenizer,
souvent différente d'un mot. Une langue, un
identifiant, un nombre ou un extrait de code
peuvent se fragmenter différemment. Le
budget de contexte se mesure en tokens
d'entrée et de sortie. Compare toujours le
tokenizer du modèle utilisé.

Stop sequences, longueur maximale et
pénalités bornent la génération. Un format
structuré doit posséder sa propre validation. Si
le modèle dépasse un budget, coupe l'appel et
renvoie un état explicite plutôt qu'une réponse
partielle interprétée comme complète.

FENÊTRE DE CONTEXTE
La fenêtre contient instructions, demande,
historique, documents, sorties d'outils et
réponse en cours. Une grande fenêtre exige
encore une sélection précise. Le bruit peut
masquer l'information utile, augmenter la
latence et rendre les erreurs difficiles à
diagnostiquer.

LOGITS ET PROBABILITÉ
Les logits deviennent une distribution après
softmax. Température et top-p changent la
diversité de l'échantillonnage. La connaissance
et les instructions se corrigent dans leurs
couches dédiées.

1 À 2
RESSOURCES

RESSOURCE : Hugging Face · Tokenizer summary

CE QUE TU MESURES
Pour vingt prompts, capture tokens d'entrée,
tokens de sortie, latence, log-probabilités si
disponibles, taux de format valide et variation
entre plusieurs essais. Compare température
zéro avec un sampling plus ouvert.

CRITÈRE DE PASSAGE

Expliquer une variation de réponse par le
contexte ou le sampling, avec la
configuration et la trace du run.

RESSOURCE : Hugging Face · Generation strategies

SUITE · CONCEVOIR PROMPTS ET SORTIES STRUCTURÉES.

GROWTHSYSTEMES / GÉNÉRATION

08

### Page 9

GROWTHSYSTEMES / AI ENGINEERING

MODULE 05 · FONDATIONS

CONCEVOIR PROMPTS
ET SORTIES STRUCTURÉES.

Un bon prompt fixe objectif, données disponibles, règles, format de sortie et comportement
en cas d'incertitude.

INSTRUCTIONS ET DONNÉES

CONCEPTION ROBUSTE

Sépare les instructions stables de la demande
utilisateur et des documents récupérés.
Délimite clairement chaque source. Donne au
modèle l'identité de la tâche, les contraintes, le
public, les outils autorisés et la définition d'une
réponse acceptable.

Écris d'abord les erreurs possibles:
hallucination, omission, format invalide, citation
sans preuve, action trop large. Ajoute une
instruction seulement si elle corrige un échec
mesuré. Si plusieurs règles se contredisent,
résous la priorité dans le système.

EXEMPLES

TEST MINIMAL

Les exemples servent quand le format ou la
décision reste ambigu. Choisis des cas
représentatifs, y compris refus, donnée
manquante et entrée limite. Versionne les
exemples avec le test qui démontre leur utilité.

Construis 30 cas avec résultat attendu.
Compare prompt simple, prompt avec
exemples et sortie structurée. Mesure
exactitude, format valide, refus correct, tokens
et latence. Garde le prompt le plus simple qui
passe.

SORTIES STRUCTURÉES
Utilise un schéma quand le programme
consomme la réponse. Valide types, champs
obligatoires et valeurs autorisées hors modèle.
Une sortie JSON syntaxiquement correcte peut
rester fausse sur le plan métier.

1 À 2
RESSOURCES

RESSOURCE
:

Anthropic · Prompt engineering
overview

CRITÈRE DE PASSAGE

Chaque champ produit a un
consommateur, une validation et un
comportement défini quand il manque.

RESSOURCE : OpenAI · Structured outputs

SUITE · CHOISIR UN MODÈLE POUR UNE TÂCHE.

GROWTHSYSTEMES / PROMPTING

09

### Page 10

GROWTHSYSTEMES / AI ENGINEERING

MODULE 06 · MODÈLES

CHOISIR UN MODÈLE
POUR UNE TÂCHE.

Le meilleur composant résulte d'une comparaison entre qualité, coût, latence, contrôle et
maintenance sur la tâche cible.

CAPACITÉ ET COMPATIBILITÉ
Teste langue, raisonnement, code, vision, longueur
de contexte, tool calling et respect du format.
Vérifie licence, politique de données et disponibilité
régionale. Un benchmark public informe. Ton jeu
d'évaluation décide.

API OU OPEN-WEIGHT
Une API réduit le coût d'exploitation et accélère
l'accès aux modèles frontier. Un modèle ouvert
augmente contrôle, personnalisation et
confidentialité, mais transfère serving, mises à jour
et sécurité à ton équipe. Compare le coût total
incluant infrastructure, exploitation et prix par
token.

ROUTING
Commence avec un modèle unique. Ajoute un
routeur uniquement si des classes de tâches
stables justifient plusieurs profils de coût ou
capacité. Le routeur devient alors un composant à
évaluer.

RESSOURCE : À VOIR · 60 MIN · ANDREJ
KARPATHY

INTRO TO LARGE
LANGUAGE MODELS
Vue d'ensemble utile avant les arbitrages
modèle et produit.

CRITÈRE DE PASSAGE

Une matrice compare deux modèles
sur qualité, format, p95, coût,
confidentialité et maintenance.

1 À 2
RESSOURCES

RESSOURCE : Hugging Face · Model cards

RESSOURCE : AI Engineering · choix et évaluation

SUITE · PRÉPARER ET INDEXER LES DOCUMENTS.

GROWTHSYSTEMES / CHOIX MODÈLE

10

### Page 11

GROWTHSYSTEMES / AI ENGINEERING

MODULE 07 · RAG

PRÉPARER ET INDEXER
LES DOCUMENTS.

Un chunking fiable commence par un document dont titres, tableaux, ordre de lecture et
pages restent intacts.

ACQUISITION ET DROITS

DÉCOUPAGE

Enregistre source, propriétaire, version, date,
tenant et droits. Refuse une source sans statut
clair. Conserve l'original pour audit et retrait.
Chaque mise à jour produit une nouvelle
version traçable.

Compare fixed-size, section, parent-enfant et
découpage sémantique. La bonne unité
contient assez de contexte pour répondre,
reste assez petite pour être classée
précisément et conserve un lien vers son
parent.

PARSING
Préserve titres, sections, listes, tableaux, code,
légendes et numéros de page. Mesure pages
vides, texte illisible, OCR faible, ordre
incohérent et caractères perdus. Place les
documents non fiables en quarantaine.

NETTOYAGE
Déduplique avant l'index. Supprime éléments
répétitifs seulement si leur retrait conserve le
sens. Normalise encodage et espaces. Toute
réécriture par LLM conserve l'original et la
provenance.

1 À 2
RESSOURCES

RESSOURCE : Databricks · Quality RAG data pipeline

INDEXATION REJOUABLE
Versionne parser, chunker, embedding et
schéma metadata. Utilise une clé stable pour
éviter les doublons. Produit un rapport:
documents, pages, erreurs, chunks, tokens,
doublons et quarantaines.

CRITÈRE DE PASSAGE

Deux indexations du même corpus
produisent les mêmes clés et chaque
chunk remonte à sa section originale.

RESSOURCE : Qdrant · Chunking fundamentals

SUITE · COMPARER SIX STRATÉGIES DE DÉCOUPAGE.

GROWTHSYSTEMES / INGESTION

11

### Page 12

GROWTHSYSTEMES / AI ENGINEERING

MODULE 08 · CHUNKING · 1 À 2

COMPARER SIX STRATÉGIES
DE DÉCOUPAGE.

Le chunk est l'unité indexée et récupérée. Sa frontière décide si la preuve reste complète, si
le résultat contient du bruit et si la citation remonte au bon endroit.

TAILLE FIXE

01

SÉMANTIQUE

Coupe par caractères, mots ou tokens,
souvent avec overlap. Baseline simple
et rapide. Elle peut séparer une phrase,
une clause ou un tableau.

Coupe aux frontières de sens, puis
regroupe les segments proches.
Meilleure cohérence, tailles variables et
coût de calcul supérieur.

USAGE : logs et textes uniformes

USAGE : articles et publications

RÉCURSIF

03

ADAPTATIF

Essaie titres et paragraphes, puis
phrases et mots si le bloc reste trop
long. Les séparateurs doivent suivre le
format source.

Réduit le chunk dans les zones denses
et l'agrandit dans les zones simples.
Exige une mesure de complexité stable
et testable.

USAGE : rapports, Markdown et code

USAGE : manuels de densité variable

ENRICHI EN CONTEXTE

Ajoute titre, voisinage, résumé ou
métadonnées au contenu. Conserve
toujours le texte original et mesure le
bruit ajouté.

USAGE : passages ambigus hors section

05

DYNAMIQUE PAR IA

02

04

06

Un modèle propose les frontières selon
les idées. Puissant sur les documents
complexes, mais coûteux, variable et
difficile à reproduire.

USAGE : corpus critique après baseline

RESSOURCE : Databricks : guide complet des six stratégies de chunking

SUITE · DÉCOUPER SELON LA STRUCTURE DU DOCUMENT.

GROWTHSYSTEMES / CHUNKING

12

### Page 13

GROWTHSYSTEMES / AI ENGINEERING

MODULE 08 · CHUNKING · 2 À 2

DÉCOUPER SELON LA STRUCTURE
DU DOCUMENT.
Les techniques émergentes deviennent utiles quand une baseline mesurée échoue. Elles
doivent améliorer le retrieval sans perdre provenance, reproductibilité ou coût.
RESSOURCE : DATABRICKS · GUIDE COMPLET DU CHUNKING

DÉCOUPAGE MÉTIER

Respecte l'unité qui porte la décision. Clause juridique, acte médical, opération financière,
fonction ou procédure. Le schéma métier détermine la frontière et les métadonnées
obligatoires.

DÉCOUPAGE MULTIMODAL

Sépare texte, tableau, figure et image avec leur extracteur, puis relie chaque objet à la
page, la légende et le paragraphe. Conserve le visuel avec son résumé textuel.

GRANULARITÉ ADAPTÉE À LA REQUÊTE

Indexe plusieurs niveaux plutôt que de redécouper à chaque question. Une requête
factuelle récupère un passage précis. Une analyse récupère aussi section ou parent.

01

02

03

FRONTIÈRES APPRISES

Un modèle neuronal prédit les ruptures de thème et équilibre longueur et cohérence. Il
faut versionner le modèle, comparer ses frontières et prévoir une règle déterministe de
secours.

HIÉRARCHIE PARENT-ENFANT

Le petit chunk sert le classement. Son parent apporte le contexte à la génération.
Conserve identifiants, ordre, titres et permissions identiques sur chaque niveau.

GROWTHSYSTEMES / CHUNKING AVANCÉ

04

05

13

### Page 14

GROWTHSYSTEMES / AI ENGINEERING

MODULE 09 · RECHERCHE

CONSTRUIRE UNE RECHERCHE
SÉMANTIQUE.
NOUVEAU CONTEXTE
RAG

Un embedding transforme un contenu en vecteur. La proximité retrouve
des éléments similaires. Le golden set mesure leur pertinence pour la
question.

CE QUE LE VECTEUR ENCODE

CE QUE TU CONSTRUIS

Le modèle d'embedding apprend une
géométrie où certains usages ou sens
deviennent proches. Le résultat dépend de la
langue, du domaine, de la granularité et du
modèle. Une dimension plus grande augmente
stockage et calcul. Sa qualité reste à mesurer.

Encode 1 000 passages. Stocke vecteur, texte,
source, date, tenant et permissions.
Implémente top-k et filtre metadata. Constitue
trente requêtes avec passages attendus et
calcule recall@k.

MESURES
Cosine similarity compare l'angle. Dot product
combine direction et norme. Euclidean distance
compare l'écart. Utilise la métrique attendue
par le modèle. Normalisation et index doivent
rester cohérents.

CORPUS ET REQUÊTE
Le même modèle encode généralement
documents et requêtes, parfois avec des
préfixes différents. Teste acronymes, codes,
nombres, noms propres et questions
multilingues. Ces cas révèlent vite les limites
d'une recherche dense seule.

1 À 2
RESSOURCES

RESSOURCE : Qdrant · Embeddings

CHOIX DU MODÈLE
Compare qualité de retrieval, coût d'indexation,
latence, dimensions et licence. Changer
d'embedding exige de réindexer. Versionne
donc le modèle avec chaque collection.

CRITÈRE DE PASSAGE

La recherche retrouve les passages
attendus et respecte tenant, fraîcheur et
permissions.

RESSOURCE
:

Sentence Transformers · Semantic
search

SUITE · COMBINER RECHERCHE DENSE ET LEXICALE.

GROWTHSYSTEMES / EMBEDDINGS

14

### Page 15

GROWTHSYSTEMES / AI ENGINEERING

MODULE 10 · RECHERCHE

COMBINER RECHERCHE
DENSE ET LEXICALE.

La recherche sémantique protège le sens. La recherche lexicale protège les termes exacts.
Les filtres protègent le périmètre.

ANN ET INDEX VECTORIEL

QUALITÉ DE L'INDEX

La recherche exacte compare la requête à tous
les vecteurs. Un index approximate nearest
neighbor réduit le coût en acceptant un
compromis contrôlé sur le rappel. Paramètres
de construction et de recherche changent
mémoire, latence et recall.

Mesure d'abord l'ANN recall contre une
recherche exacte. Mesure ensuite la pertinence
par rapport à un ensemble de requêtes
annotées. Ce sont deux problèmes différents:
un index peut reproduire parfaitement une
mauvaise fonction de similarité.

BM25 ET SPARSE

OPÉRATIONS

BM25 reste performant pour identifiants,
références, messages d'erreur, noms et termes
rares. La recherche dense couvre paraphrases
et proximité sémantique. Une fusion combine
les rangs ou scores avant un éventuel
reranking.

Versionne collection, embedding, payload et
stratégie de filtre. Prépare un index candidat,
valide-le, puis bascule via alias. Garde un
rollback vers l'index précédent.

METADATA

CRITÈRE DE PASSAGE

Tenant, produit, version, langue, type de
document, date et permissions filtrent chaque
passage avant la génération. Le modèle reçoit
uniquement les contenus autorisés.

1 À 2
RESSOURCES

RESSOURCE : Qdrant · Search

Un test explique la différence entre échec
d'index, échec de pertinence et violation
de filtre.

RESSOURCE : Qdrant · Measuring ANN recall

SUITE · CONSTRUIRE UN RAG SOURCÉ.

GROWTHSYSTEMES / SEARCH

15

### Page 16

GROWTHSYSTEMES / AI ENGINEERING

MODULE 11 · RAG

CONSTRUIRE UN RAG
SOURCÉ.

Retrieval-Augmented Generation ajoute au contexte des preuves récupérées au moment de
la requête. Il sert la connaissance privée, récente ou vérifiable.

LE PROBLÈME RÉSOLU

DEUX CHEMINS À OPÉRER

RAG rend les documents accessibles sans
modifier les poids. Il relie une réponse à sa
source et applique permissions et fraîcheur.

L'ingestion est asynchrone: lire, parser,
nettoyer, découper, enrichir, indexer. La
requête est synchrone: identifier, rechercher,
filtrer, reranker, sélectionner, générer, citer et
tracer. Ils ont des budgets de panne et de
latence différents.

LES LIMITES
La pertinence, la vérité et la citation restent des
propriétés à mesurer. Un mauvais parsing
détruit la structure. Un chunk hors contexte
trompe le modèle. Une preuve correcte peut
être mal interprétée. Évalue chaque niveau
séparément.

QUAND CHOISIR AUTRE CHOSE
Une information live ou une action externe
exige un tool. Une préférence utilisateur exige
un stockage d'état. Un comportement
récurrent peut justifier prompt, workflow ou
fine-tuning. Une base SQL structurée peut être
interrogée directement.

1 À 2
RESSOURCES

RESSOURCE : Qdrant · Hybrid search with reranking

PREMIER SYSTÈME
Construis un RAG sur un corpus réduit dont tu
connais les réponses. Commence sans query
rewriting ni agent. Conserve question,
documents récupérés, scores, contexte final,
réponse et citations.

CRITÈRE DE PASSAGE

Chaque phrase importante est soutenue
par un passage autorisé, visible dans la
trace.

RESSOURCE : AI Engineering Hub · Simple RAG

SUITE · COMBINER LEXICAL, DENSE ET RERANKING.

GROWTHSYSTEMES / RAG

16

### Page 17

GROWTHSYSTEMES / AI ENGINEERING

MODULE 12 · RETRIEVAL · 1 À 2

COMBINER LEXICAL, DENSE
ET RERANKING.

En entreprise, une question mélange sens, références exactes, codes produit, noms, dates
et jargon. Hybrid RAG combine BM25 et embeddings avant un reranking plus précis.

EMBEDDING ET DIMENSION

HYBRID RAG

Le modèle transforme séparément requête et
document en vecteurs. La dimension est le
nombre de coordonnées du vecteur. Une valeur
élevée augmente stockage, mémoire et calcul.
Le gain de qualité se mesure sur le corpus.
Changer modèle ou dimension impose une
réindexation.

BM25 trouve identifiants et termes rares. Le
dense trouve paraphrases et proximité
sémantique. RRF fusionne les rangs sans
comparer des scores incompatibles. Les filtres
de permission s'appliquent avant la fusion.

MODÈLE DE RERANKING

HYDE

Le cross-encoder lit requête et document
ensemble. Il est plus précis mais plus lent. Late
interaction compare les tokens pré-encodés. Un
service comme Cohere Rerank classe une liste
de candidats via API.

Le modèle génère un passage hypothétique,
puis recherche avec son embedding. Utile si la
requête est courte ou éloignée du vocabulaire
du corpus. Le passage est une requête
synthétique, jamais une source. Mesure les
dérives sur le golden set.

RESSOURCE : Qdrant : hybrid search et

RRF

GROWTHSYSTEMES / RETRIEVAL AVANCÉ

RESSOURCE : HyDE : article de recherche

RESSOURCE : Cohere : modèle de

reranking

17

### Page 18

GROWTHSYSTEMES / AI ENGINEERING

MODULE 12 · RETRIEVAL · 2 À 2

AMÉLIORER LE RETRIEVAL
PAR LE RERANKING.

Le premier retriever privilégie le rappel. Le reranker dépense plus de calcul sur un petit
ensemble pour améliorer l'ordre final.

RESSOURCE : QDRANT · RERANKING POUR LA RECHERCHE SÉMANTIQUE

REQUÊTE

Normalise sans perdre identifiants ou nombres.
Ajoute tenant et permissions avant toute
recherche. Query rewriting aide seulement si les
logs montrent des requêtes courtes, ambiguës ou
conversationnelles. La decomposition sert les
questions multi-hop.

FUSION

Exécute dense et BM25 sur le même périmètre
filtré. Fusionne les classements avec une méthode
stable comme reciprocal rank fusion. Évite de
comparer directement des scores provenant
d'espaces différents sans calibration.

RERANKING

Un cross-encoder ou un modèle late-interaction
réévalue query-document avec plus de précision.
Limite le nombre de candidats. Mesure le gain de
rang contre la latence ajoutée.

1 À 2
RESSOURCES

RESSOURCE : Qdrant · Reranking semantic search

EXPÉRIENCE

Compare dense, sparse, hybrid, hybrid avec filtres
et hybrid avec reranker sur le même golden set.
Garde corpus, index et paramètres identiques.
Mesure Recall@k, MRR, NDCG, p95 et coût.

ANALYSE D'ERREUR

Classe les échecs: preuve absente du corpus,
parsing, chunk, embedding, filtre, lexical,
reranking, query rewriting. Corrige la première
cause avant d'ajouter une nouvelle technique.
CRITÈRE DE PASSAGE

Le pipeline choisi gagne sur une métrique
cible sans dépasser le budget de latence.

RESSOURCE : Qdrant · Retrieval relevance

SUITE · ÉVALUER SÉPARÉMENT RETRIEVAL ET GÉNÉRATION.

GROWTHSYSTEMES / RETRIEVAL

18

### Page 19

GROWTHSYSTEMES / AI ENGINEERING

MODULE 13 · RAG

ÉVALUER SÉPARÉMENT
RETRIEVAL ET GÉNÉRATION.

Une réponse fluide peut cacher une mauvaise preuve. Commence par la pertinence
documentaire, puis évalue la réponse produite à partir de cette preuve.

GOLDEN SET
Rassemble questions issues des usages, document
ou passage attendu, réponse de référence si utile
et metadata de segmentation. Inclue questions
simples, ambiguës, négatives, récentes et
interdites. Trente à cinquante cas suffisent pour
détecter les gros écarts. Les décisions fines
exigent davantage.

RETRIEVAL
Recall@k mesure si la preuve apparaît. MRR
mesure la position du premier résultat pertinent.
NDCG accepte plusieurs niveaux de pertinence et
pénalise leur mauvais ordre. Choisis k selon le
nombre de passages transmis au modèle.

GÉNÉRATION
Évalue fidélité aux preuves, correction, réponse à la
question, citation et refus sans preuve. Ajoute
latence, tokens et coût. Inspecte un échantillon
humain pour calibrer tout juge automatique.

CRITÈRE DE PASSAGE

Une modification de chunking ou retrieval
produit un delta reproductible et une analyse
des régressions.

1 À 2
RESSOURCES

RESSOURCE : Qdrant · Pipeline output quality

RESSOURCE : À VOIR · 2 H 33 ·
FREECODECAMP

LEARN RAG FROM
SCRATCH
Tutoriel complet par un ingénieur
LangChain. À faire après la baseline de
search.

GUIDE PRATIQUE

EVALUATION
GUIDEBOOK

Choisir benchmarks,
métriques, datasets et
protocole selon la
capacité testée.

RESSOURCE : Ragas · Metrics

SUITE · TRAITER TEXTE, IMAGE, VIDÉO ET AUDIO.

GROWTHSYSTEMES / EVAL RAG

19

### Page 20

GROWTHSYSTEMES / AI ENGINEERING

MODULE 14 · MULTIMODAL · 1 À 6

TRAITER TEXTE, IMAGE,
VIDÉO ET AUDIO.
NOUVEAU CONTEXTE
MULTIMODAL

Un système multimodal reçoit plusieurs formes d'information et apprend
à les relier. En entreprise, la vérité utile se trouve souvent dans un
mélange de contrats, scans, captures, appels, vidéos et données
structurées.

ENTRÉES

FUSION

VALEUR

Chaque modalité possède
son encodeur, son bruit et
son coût. Image, parole et
vidéo doivent être
horodatées, segmentées et
reliées à leur source.

Fusion précoce pour
apprendre ensemble. Fusion
intermédiaire pour partager
des représentations. Fusion
tardive pour combiner des
scores indépendants et
isoler les pannes.

Automatiser contrôle
documentaire, inspection
visuelle, recherche dans des
réunions, support vocal et
analyse de catalogues sans
réduire le dossier à du texte
brut.

RESSOURCE : Hugging Face : A multimodal world

RESSOURCE : OpenAI : images and vision

SUITE · COMPRENDRE UNE IMAGE AVANT DE GÉNÉRER.

GROWTHSYSTEMES / MULTIMODAL

20

### Page 21

GROWTHSYSTEMES / AI ENGINEERING

MODULE 14 · MULTIMODAL · 2 À 6

COMPRENDRE UNE IMAGE
AVANT DE GÉNÉRER.
MODALITÉ
IMAGE

Comprendre une image consiste à localiser, lire, décrire et relier ses
éléments. Générer consiste à créer ou modifier un visuel. Les contrats,
les métriques et les risques sont différents.

COMPRENDRE

OCR pour le texte. Détection pour les objets.
Segmentation pour les zones. Vision-language
model pour répondre sur l'ensemble. Exige
coordonnées, page, confiance et extrait source
quand la décision doit être auditée.
GÉNÉRER

Définis format, dimensions, style, droits, contenu
interdit et validation humaine. Une image plausible
reste une sortie synthétique. Elle ne constitue
aucune preuve factuelle.
MESURER

Exactitude des champs, rappel des objets, fidélité
à l'instruction, cohérence de marque, temps de
revue et taux de sortie refusée.

RESSOURCE : OpenAI : analyser des images

RESSOURCE : OpenAI : générer et éditer des images

SUITE · COMPRENDRE UNE VIDÉO DANS LE TEMPS.

GROWTHSYSTEMES / VISION

21

### Page 22

GROWTHSYSTEMES / AI ENGINEERING

MODULE 14 · MULTIMODAL · 3 À 6

COMPRENDRE UNE VIDÉO
DANS LE TEMPS.
MODALITÉ
VIDÉO

Une vidéo combine images, mouvement, parole, texte à l'écran et ordre
temporel. Échantillonner trop peu de frames détruit l'événement. Tout
traiter peut saturer contexte et coût.

INGÉRER

RAISONNER

ÉVALUER

Détecter scènes, extraire
frames, piste audio, soustitres et timestamps.
Conserver l'identifiant du
segment source.

Adapter fréquence
d'échantillonnage au
changement de scène. Relier
actions, locuteurs, objets et
événements dans l'ordre.

Tester localisation
temporelle, questions multiétapes, événements rares,
long contexte et citations
cliquables vers le bon
instant.

RESSOURCE : Awesome LLMs for Video Understanding

RESSOURCE : Google : video understanding

SUITE · TRAITER LA PAROLE ET CHOISIR L'API.

GROWTHSYSTEMES / VIDÉO

22

### Page 23

GROWTHSYSTEMES / AI ENGINEERING

MODULE 14 · MULTIMODAL · 4 À 6

TRAITER LA PAROLE
ET CHOISIR L'API.
MODALITÉ
AUDIO

Le traitement audio transforme un signal en unités exploitables.
Speech-to-Text produit texte et timestamps. Text-to-Speech produit
une voix. Compréhension et génération gardent des évaluations
séparées.

TRANSCRIPTION

SYNTHÈSE VOCALE

Mesure WER, noms propres, langues,
ponctuation, diarisation, timestamps et latence
sur ton audio. Whisper reste utile pour soustitres et traduction. Parakeet apporte une
alternative ouverte à tester sur le matériel cible.

Évalue intelligibilité, prononciation,
expressivité, délai de démarrage,
consentement et divulgation de la voix
synthétique. Bloque l'usurpation et conserve la
provenance.

RETOUR TERRAIN

OUTILS

Le comparatif Reddit Parakeet contre Whisper
fournit un retour d'expérience à reproduire sur
vitesse, erreurs, langues, silences et matériel.

OpenAI Vision et GPT Image couvrent analyse
et génération. Nano Banana désigne la
génération d'image Gemini. Hugging Face
fournit modèles ouverts. LangChain orchestre.
LlamaIndex structure retrieval et query engines.

RESSOURCE : Appwrite : audio processing

RESSOURCE : Hugging Face : Parakeet TDT

RESSOURCE : Reddit : 30 jours Parakeet

RESSOURCE : OpenAI : Speech-to-Text

RESSOURCE : OpenAI : Text-to-Speech

RESSOURCE : Google : Nano Banana

RESSOURCE : Hugging Face : modèles

RESSOURCE : LangChain : applications

RESSOURCE : LlamaIndex : applications

multimodaux

multimodales

contre Whisper

multimodales

SUITE · RECHERCHER DANS LE TEXTE ET LES IMAGES.

GROWTHSYSTEMES / AUDIO ET APIS

23

### Page 24

GROWTHSYSTEMES / AI ENGINEERING

MODULE 14 · MULTIMODAL · 5 À 6

RECHERCHER DANS LE TEXTE
ET LES IMAGES.

La recherche multimodale place plusieurs modalités dans un espace comparable, puis
retrouve l'objet utile avec une requête texte, image ou hybride.

ESPACE PARTAGÉ

NEMO RETRIEVER

Un encodeur compatible projette image et
texte dans une géométrie commune. Une
requête texte peut retrouver une image. Une
image peut retrouver un produit ou un
document similaire. La proximité exprime une
correspondance apprise à valider avec les
critères métier.

NVIDIA couvre ingestion, extraction,
embedding et reranking de documents
contenant texte, tableaux, graphiques et
médias. Utilise-le comme architecture de
référence, puis mesure chaque composant sur
ton corpus.

PIPELINE
Extrais texte, pages, figures, tableaux, audio et
métadonnées. Conserve les liens vers le fichier
original. Indexe chaque représentation avec
tenant, date, droits et version. Combine
recherche lexicale, dense et filtres avant
reranking.

MULTIMODAL RAG
Le contexte final doit préserver image,
légende, page et passage associé. Décrire
uniquement l'image en texte perd position,
forme et détails visuels. Le modèle répond
avec citations vers les objets d'origine.

RESSOURCE : NVIDIA : NeMo Retriever

QDRANT
Le tutoriel montre text-to-image, image-to-text
et recherche multilingue. Commence avec un
petit jeu annoté. Compare dense seul, filtres,
fusion et reranker sur recall@k.

CRITÈRE DE PASSAGE

Une requête retrouve la bonne preuve
quelle que soit sa modalité, sans franchir
tenant ou permission.

RESSOURCE : Qdrant : multimodal search

SUITE · OPÉRER LE MULTIMODAL EN PRODUCTION.

GROWTHSYSTEMES / MULTIMODAL SEARCH

24

### Page 25

GROWTHSYSTEMES / AI ENGINEERING

MODULE 14 · MULTIMODAL · 6 À 6

OPÉRER LE MULTIMODAL
EN PRODUCTION.

La production multimodale exige ingestion versionnée, gouvernance, jointures temporelles,
gestion des modalités manquantes, serving et monitoring.

DONNÉES

SERVING

Conserve brut, dérivé, horodatage,
provenance, consentement, droits et lineage.
Une modalité absente doit produire un état
explicite, jamais une valeur inventée.

La fusion tardive constitue souvent une
baseline sûre. Elle permet d'observer chaque
branche, de dégrader proprement et de
recalculer une seule représentation.

MONITORING

GOUVERNANCE

Mesure qualité par modalité, dérive, taux de
fichier illisible, désynchronisation, coût
d'extraction, p95 et erreurs de jointure.

Les mêmes règles suivent la copie,
l'embedding et la sortie. Suppression et
rétention doivent atteindre chaque
représentation dérivée.

RESSOURCE : Databricks : architectures multimodales

RESSOURCE : NVIDIA : ingestion multimodale

SUITE · CHOISIR ENTRE WORKFLOW ET AGENT.

GROWTHSYSTEMES / MULTIMODAL DATA

25

### Page 26

GROWTHSYSTEMES / AI ENGINEERING

MODULE 15 · AGENTS

CHOISIR ENTRE
WORKFLOW ET AGENT.

Anthropic distingue les workflows, dont le chemin est défini par le code, des agents, où le
modèle choisit dynamiquement processus et outils.

COMMENCER SIMPLE
Un appel unique avec retrieval et exemples
suffit à de nombreux produits. Un workflow
apporte prévisibilité pour une tâche
décomposable. Un agent devient pertinent
quand les observations successives
déterminent les prochaines étapes.

LE COÛT DE L'AUTONOMIE
Chaque tour ajoute latence, coût et possibilité
d'erreur composée. Le modèle doit recevoir du
ground truth après chaque action et pouvoir
vérifier sa progression. Plus l'environnement
est ouvert, plus permissions, sandbox et evals
deviennent importants.

LA BOUCLE MINIMALE
L'application envoie objectif, état et tools. Le
modèle choisit une action. Le runtime valide et
exécute. Le résultat revient au contexte. La
boucle continue jusqu'à état final, escalade,
budget épuisé, erreur non récupérable ou
absence de progrès.

RESSOURCE : À VOIR · BARRY ZHANG ·
ANTHROPIC

HOW WE BUILD EFFECTIVE
AGENTS
Principe directeur: penser comme l'agent. Vérifier
complexité, valeur, faisabilité et coût de l'erreur
avant de choisir l'autonomie.

DÉCISION

Chemin stable ou effet irréversible: workflow.
Étapes inconnues, feedback observable et
coût d'erreur maîtrisé: agent. Commence avec
la boucle la plus simple.

CRITÈRE DE PASSAGE

Chaque run termine avec un état final valide ou
une cause d'arrêt explicite.

ARTICLE PIVOT

RESSOURCE : Anthropic · Building effective agents

RESSOURCE
:

Hugging Face · Agent steps and
structure

SUITE · COMPOSER LE CONTEXTE D'EXÉCUTION (HARNESS).

GROWTHSYSTEMES / WORKFLOW VS AGENT

26

### Page 27

GROWTHSYSTEMES / AI ENGINEERING

MODULE 16 · AGENTS

COMPOSER LE CONTEXTE
D'EXÉCUTION (HARNESS).

Le harness compose l'état de travail visible par le modèle. Le RAG fournit une connaissance
à la demande dans une boucle plus large qui sélectionne contexte, mémoire, outils et
prochaine action.

À VOIR · BENOIT FERRERE

HERMES-AGENT : ARCHITECTURE
COMPLÈTE
Comprendre où interviennent RAG, mémoire, skills,
tools, configuration et boucle agentique dans un
système exécutable.

SOURCES POSSIBLES

BUDGETS

Instructions, demande, historique, résultats RAG,
sorties de tools, working state et exemples partagent
un budget fini. Chaque bloc doit servir une décision:
comprendre, choisir un outil, respecter une règle ou
produire une sortie.

Réserve des tokens pour la réponse et les sorties
d'outils. Pose des limites par source. Mesure tokens
récupérés, tokens finalement utilisés, qualité et
latence. Une fenêtre plus grande exige une sélection
plus stricte.

Charge juste à temps. Filtre par tâche, identité,
fraîcheur et autorité. Compresse avec une stratégie
mesurée et une provenance conservée. Toute
décision durable conserve une preuve vérifiable.

Construis une fonction explicite qui choisit RAG,
mémoire, historique, tool output ou conserve le
contexte initial. Trace chaque inclusion et sa raison.
Le routeur doit être testable indépendamment du
modèle génératif.

SÉLECTION
ISOLATION

Les sous-tâches peuvent recevoir des contextes
différents. Cette isolation réduit bruit et fuite de
données. Distribue uniquement l'historique utile à
chaque agent ou worker.

1 À 2
RESSOURCES

RESSOURCE
:

Anthropic · Effective context
engineering

CONTEXT ROUTER

CRITÈRE DE PASSAGE

Réduire le contexte tout en conservant les scores
d'eval et expliquer chaque élément retenu.

RESSOURCE : OpenAI · Prompt engineering

SUITE · SÉPARER HISTORIQUE, MÉMOIRE, CONNAISSANCE ET ÉTAT.

GROWTHSYSTEMES / CONTEXTE

27

### Page 28

GROWTHSYSTEMES / AI ENGINEERING

MODULE 17 · AGENTS

SÉPARER HISTORIQUE, MÉMOIRE,
CONNAISSANCE ET ÉTAT.

Une conversation, une mémoire utilisateur, une base de connaissances et l'état d'un run
possèdent des autorités et des durées distinctes.

HISTORIQUE
Il conserve les échanges précédents et soutient la
continuité conversationnelle. Une exécution critique
reprend depuis un working state structuré.

MÉMOIRE DURABLE
Elle stocke préférences ou faits curatés. Chaque entrée
possède source, propriétaire, date, confiance, expiration,
correction et suppression. Le modèle propose. Une règle
décide ce qui devient durable.

KNOWLEDGE BASE
Le corpus RAG reste externe, versionné et récupéré par
requête. La mémoire personnelle conserve un périmètre
distinct de l'index documentaire.

WORKING STATE
Il décrit run, étape, variables, sorties, statuts, erreurs et
prochaine action. Sa structure durable pilote la reprise
depuis le dernier état validé.

LIVRE · MODULES 17 ET 28

Designing Data-Intensive Applications,
Martin Kleppmann. Fondations
durabilité, cohérence, réplication et
reprise.

CRITÈRE DE PASSAGE

Un run interrompu reprend depuis son dernier état
validé avec objectif, variables et prochaine action.

1 À 2
RESSOURCES

RESSOURCE : Designing Data-Intensive Applications

RESSOURCE : Hermes · Persistent memory

SUITE · CONCEVOIR DES TOOLS FIABLES.

GROWTHSYSTEMES / MÉMOIRE ET ÉTAT

28

### Page 29

GROWTHSYSTEMES / AI ENGINEERING

MODULE 18 · AGENTS

CONCEVOIR DES TOOLS
FIABLES.

Un tool donne au modèle un accès au monde. Son contrat doit rendre la bonne action facile
et la mauvaise difficile.

RESPONSABILITÉ ET FRONTIÈRE
Construis peu d'outils, chacun lié à un workflow
important. Le nom et le namespace rendent les
capacités distinctes. Un outil peut regrouper
plusieurs appels techniques si cela réduit les
étapes et le contexte nécessaires à l'agent.

ENTRÉES LISIBLES
Utilise types stricts, champs obligatoires, enums,
limites et exemples. Décris les termes métier
comme à un nouvel ingénieur. Préfère un nom
explicite comme user_id à un paramètre ambigu.
Identité et permissions restent hors des
arguments proposés par le modèle.

EXÉCUTION BORNÉE
Ajoute timeout, idempotence, dry-run et erreurs
actionnables. Une écriture renvoie d'abord un
diff ou un aperçu. Les effets irréversibles exigent
une validation adaptée au risque. Le runtime
contrôle toujours l'autorisation effective.

RESSOURCE : ANTHROPIC

WRITING EFFECTIVE TOOLS FOR
AGENTS
Un tool relie un système déterministe à un agent non
déterministe. Son ergonomie doit être prouvée sur
des tâches représentatives.

SORTIE UTILE

Retourne le contexte nécessaire à la prochaine
décision. Résous les identifiants opaques. Propose
concise ou detailed. Ajoute filtres, pagination et
troncature avec indication de la suite.

ÉVALUATION DU TOOL

Mesure choix du bon outil, arguments, succès final,
appels redondants, tokens, erreurs et durée. Utilise
des tâches représentatives, un jeu tenu à part et les
traces complètes.

CRITÈRE DE PASSAGE

Le bon tool et les bons arguments sont choisis
sur vingt tâches sans permission élargie.

1 À 2
RESSOURCES

RESSOURCE : Anthropic · Writing effective tools

RESSOURCE : JSON Schema · Getting started

SUITE · ENCHAÎNER OU ROUTER DES APPELS LLM.

GROWTHSYSTEMES / TOOL DESIGN

29

### Page 30

GROWTHSYSTEMES / AI ENGINEERING

MODULE 19 · PATTERNS · 1 À 2

ENCHAÎNER OU ROUTER
DES APPELS LLM.

Ces deux patterns gardent le chemin sous contrôle du code. Ils servent des étapes connues
et des catégories stables.
RESSOURCE : Anthropic · Building Effective Agents

PROMPT CHAINING
Découpe une tâche en étapes
fixes. Chaque sortie devient
l'entrée suivante. Ajoute un
contrôle programmatique
entre les étapes. Utilise-le
quand les sous-tâches sont
connues et qu'une étape
simple augmente la précision.

ROUTING
Classe l'entrée puis choisit un
prompt, un modèle ou un
workflow spécialisé. Utilise-le
si les catégories sont stables
et correctement classifiables.
Le routeur possède sa propre
évaluation.

CRITÈRE DE PASSAGE

Le chaining améliore une étape mesurée. Le routing classe correctement les cas avant de réduire coût ou
erreurs.

1 À 2
RESSOURCES

RESSOURCE : Anthropic · Prompt chaining et routing

RESSOURCE : Anthropic Cookbook · Agents

SUITE · PARALLÉLISER, ORCHESTRER OU AMÉLIORER UNE SORTIE.
GROWTHSYSTEMES / PATTERNS 1 À 2

30

### Page 31

GROWTHSYSTEMES / AI ENGINEERING

MODULE 19 · PATTERNS · 2 À 2

PARALLÉLISER, ORCHESTRER
OU AMÉLIORER UNE SORTIE.

Ces patterns ajoutent concurrence, décomposition dynamique ou boucle de critique. Leur
coût doit produire un gain mesurable.

SOCLE PARTAGÉ

Le modèle reçoit seulement les
capacités nécessaires. Retrieval
fournit la preuve. Tools produisent
un effet. Memory conserve un état
autorisé.

PARALLÉLISATION

Exécute des sous-tâches
indépendantes ou plusieurs
votes. Définis la fusion, le
timeout et le comportement
quand un worker échoue.

ORCHESTRATORWORKERS

Le modèle décompose une
tâche selon l'entrée puis
synthétise les résultats. Utile
quand la forme des soustâches dépend de la demande.

EVALUATOROPTIMIZER

Une génération reçoit une
critique puis itère. Garde la
boucle seulement si le feedback
explicite améliore la sortie.

CRITÈRE DE PASSAGE

Résoudre la même tâche avec l'approche simple puis le pattern. Garder le pattern seulement si le delta qualité
justifie coût, latence et nouvelles pannes.

1 À 2
RESSOURCES

RESSOURCE : Anthropic · Patterns en production

RESSOURCE : Anthropic Cookbook · Agents

SUITE · STANDARDISER LES TOOLS AVEC MCP ET ACI.

GROWTHSYSTEMES / PATTERNS 3 À 5

31

### Page 32

GROWTHSYSTEMES / AI ENGINEERING

MODULE 20 · AGENTS

STANDARDISER LES TOOLS
AVEC MCP ET ACI.

Model Context Protocol standardise l'exposition de tools, resources et prompts. Le host
conserve agent loop, identité et politique métier.

ARCHITECTURE

PRODUCTION

Le host porte l'application et les décisions
utilisateur. Un client MCP gère une connexion
vers un server. Le server publie ses capacités.
JSON-RPC transporte requêtes, réponses et
notifications. La découverte réduit le couplage
entre l'application et une intégration.

Valide versions, pagination, timeouts, auth,
scopes et erreurs. Conserve les secrets hors
contexte. Journalise server, tool, arguments
validés, décision de policy et receipt.

TOOLS, RESOURCES, PROMPTS

Expose une recherche locale via MCP. Change
ensuite de client tout en conservant le contrat
du tool. Ajoute un test d'autorisation et un test
de résultat vide.

Un tool déclenche une opération. Une resource
expose un contenu adressable. Un prompt
propose un template. Le host accorde leur
usage selon utilisateur, tenant, contexte et
risque.

ACI
L'Agent-Computer Interface mérite autant de
soin qu'une interface utilisateur. Noms,
descriptions, paramètres, exemples, sorties et
erreurs doivent être lisibles par le modèle. Un
catalogue limité et précis réduit l'ambiguïté.

1 À 2
RESSOURCES

RESSOURCE : MCP · Architecture

À CONSTRUIRE

CRITÈRE DE PASSAGE

Le changement de client conserve contrat,
politique et trace.

RESSOURCE : MCP · Specification

SUITE · ÉVALUER LE RÉSULTAT ET LA TRAJECTOIRE D'UN AGENT.

GROWTHSYSTEMES / MCP

32

### Page 33

GROWTHSYSTEMES / AI ENGINEERING

MODULE 21 · QUALITÉ

ÉVALUER LE RÉSULTAT
ET LA TRAJECTOIRE D'UN AGENT.

Définis le succès sur des données issues des usages avant de comparer les modèles. Évalue
aussi le choix d'outil, l'ordre des actions, les répétitions et les permissions.

SUCCÈS AVANT MODÈLE
Écris résultat métier, erreurs critiques, budget, latence et
comportement attendu avant l'implémentation. Dans le
processus présenté par Databricks, le choix du modèle
arrive vers la semaine 7, après données, cas de test,
traces et critères.

DONNÉES D'USAGE

Commence avec vingt à cinquante tâches issues des
demandes et incidents observés. Chaque cas contient
état initial, outils, contraintes et résultat attendu. Chaque
incident corrigé devient une régression permanente.

TROIS NIVEAUX DE PREUVE

Le déterministe vérifie schéma, état final, permissions et
effets. Le sémantique juge pertinence, fidélité et qualité.
Le comportemental inspecte choix d'outil, ordre,
répétitions, reprises et arrêt. Calibre les juges LLM
contre des humains.

MESURER CHAQUE CHANGEMENT

Lance un sous-ensemble rapide à chaque changement
de code ou prompt. Exécute la suite complète avant
fusion et livraison. Compare toujours à une baseline
versionnée.
CRITÈRE DE PASSAGE

Une version améliore la tâche cible sans
régression de comportement, sécurité ou
permission.

RESSOURCE : Anthropic : Demystifying

evals

RESSOURCE : OpenAI : Evals guide

RESSOURCE : À VOIR · SANDIPAN BHAUMIK ·
DATABRICKS

THE PRODUCTION AI
PLAYBOOK
La donnée, les tests et la mesure
structurent le projet. Le modèle est choisi
après la preuve.

LES TROIS GAPS DE PRODUCTION

Observabilité: voir ce que fait le
système. Évaluation: mesurer si le
changement améliore la tâche.
Gouvernance: expliquer, autoriser et
auditer les décisions.

RESSOURCE : Databricks : Production AI

Playbook

SUITE · TRACER CHAQUE RUN EN PRODUCTION.

GROWTHSYSTEMES / EVALS

33

### Page 34

GROWTHSYSTEMES / AI ENGINEERING

MODULE 22 · QUALITÉ

TRACER CHAQUE RUN
EN PRODUCTION.

Un système probabiliste se diagnostique avec une trace qui relie entrée, contexte, modèle,
outils, décisions, coût et état final.

TRACE MINIMALE
Capture run ID, trace ID, utilisateur, tenant, version,
modèle, paramètres, prompts, tokens, documents
récupérés, tools, arguments, résultats, retries,
décisions de policy, validations humaines, latence,
coût et état final.

CONFIDENTIALITÉ
Une trace peut contenir données personnelles,
secrets ou contenu propriétaire. Applique
redaction, contrôle d'accès, chiffrement, rétention
et séparation par tenant. Observe suffisamment
pour diagnostiquer sans créer une nouvelle fuite.

BOUCLE OPÉRATIONNELLE
Une alerte pointe vers des traces. L'analyse produit
une cause. La correction ajoute un cas d'eval. Le
déploiement compare la nouvelle version à la
baseline. Cette boucle relie opérations et qualité.

CRITÈRE DE PASSAGE

Un ingénieur reconstruit un incident en moins
de deux minutes depuis une trace unique.

1 À 2
RESSOURCES

RESSOURCE : OpenTelemetry · GenAI conventions

RESSOURCE : À VOIR · 7 MIN · IBM
TECHNOLOGY

LLMOPS EXPLAINED
Introduction courte avant d'instrumenter le
système.

TABLEAU DE BORD

Succès par tâche, tool error rate, p95,
coût, retrieval hit, citation valide,
escalade et reprise.

RESSOURCE : Hugging Face · Agent observability

SUITE · JUSTIFIER CHAQUE AGENT PAR UNE MÉTRIQUE.

GROWTHSYSTEMES / OBSERVABILITÉ

34

### Page 35

GROWTHSYSTEMES / AI ENGINEERING

MODULE 23 · QUALITÉ

JUSTIFIER CHAQUE AGENT
PAR UNE MÉTRIQUE.

Plusieurs agents augmentent coordination, contexte, latence et surface de panne. Ils
deviennent utiles quand la séparation crée une valeur mesurable.

CRITÈRES DE SÉPARATION

ÉVALUATION

Sous-problèmes indépendants, expertise
spécialisée, contextes qui doivent rester isolés,
parallélisation rentable ou permissions
différentes. Chaque agent possède une
responsabilité et un contrat de handoff précis.

Compare agent unique, workflow parallèle et
système multi-agent. Mesure task success,
latence, coût, erreurs de handoff, conflits et
capacité de reprise. Ajoute un agent quand son
delta reste positif sur plusieurs essais.

SIGNES DE COMPLEXITÉ INUTILE

CONTRÔLE

Rôles décoratifs, responsabilités qui se
chevauchent, contexte identique et absence de
critère d'arrêt. Deux agents avec les mêmes
tools et le même état augmentent souvent les
échanges sans améliorer le résultat.

Un orchestrateur fixe budgets, permissions et
arrêt. Les workers conservent leurs accès
initiaux. Toute extension passe par une policy
centralisée. Les résultats sont fusionnés par
une règle testable.

HANDOFF
Transmets objectif, état, preuves, décisions,
contraintes et sortie attendue. Résume
l'historique utile. Le receveur valide ce qu'il
accepte et rend une sortie structurée.

1 À 2
RESSOURCES

RESSOURCE : Anthropic · Multi-agent research system

CRITÈRE DE PASSAGE

Chaque agent supplémentaire améliore
une métrique cible sans créer de
régression critique.

RESSOURCE : Anthropic · Building effective agents

SUITE · COMPRENDRE CE QUE CHANGE LE FINE-TUNING.

GROWTHSYSTEMES / MULTI-AGENT

35

### Page 36

GROWTHSYSTEMES / AI ENGINEERING

MODULE 24 · ADAPTATION · 1 À 3

COMPRENDRE CE QUE CHANGE
LE FINE-TUNING.

Le fine-tuning poursuit l'entraînement d'un modèle sur un dataset ciblé afin de modifier un
comportement mesurable. Il ajuste les poids du modèle ou un petit adapter. Donnée récente,
mémoire et permission d'agir restent des couches externes.
ENTRÉE

Un dataset de conversations, instructions,
réponses ou exemples métier. Chaque exemple
enseigne le comportement attendu. La qualité,
la diversité et les droits sur les données
déterminent le plafond du résultat.
OPTIMISATION

La loss compare la sortie du modèle à la cible.
Le gradient met à jour tous les poids en full
fine-tuning ou uniquement les adapters en
LoRA et QLoRA.
SORTIE

Un modèle ou un adapter spécialisé. La preuve
vient d'un test hors entraînement comparé au
modèle de base.
LoRA conserve les poids de base et entraîne deux petites
matrices A et B. L'adapter obtenu reste léger,
versionnable et remplaçable.

CE QUI CHANGE

CE QUI RESTE EXTERNE

PREUVE ATTENDUE

Style, format, terminologie,
procédure et spécialisation
répétée.

Connaissance récente,
permissions, données utilisateur
et effets sur un système.

Gain sur la métrique cible,
généralisation, sécurité et coût de
serving.

RESSOURCE : Hugging Face : PEFT LoRA

RESSOURCE : Unsloth : guide fine-tuning

SUITE · DÉCIDER SI LE FINE-TUNING EST NÉCESSAIRE.

GROWTHSYSTEMES / FINE-TUNING

36

### Page 37

GROWTHSYSTEMES / AI ENGINEERING

MODULE 24 · ADAPTATION · 2 À 3

DÉCIDER SI LE FINE-TUNING
EST NÉCESSAIRE.

Le fine-tuning adapte un comportement appris. Une connaissance privée relève du RAG.
Une donnée live ou une action relève d'un tool.

DIAGNOSTIQUER L'ÉCHEC

COÛT TOTAL

Information absente ou récente: RAG. Donnée
live ou effet externe: tool. Préférence
utilisateur: mémoire. Processus stable:
workflow. Format fragile: structured output et
validation. Fine-tuning devient pertinent quand
un comportement récurrent résiste aux leviers
précédents.

Inclue préparation des données, GPU,
expérimentation, stockage, serving, monitoring
et maintenance de chaque adapter. Un modèle
plus petit adapté peut gagner en coût. Un
mauvais dataset peut dégrader des capacités
générales.

BASELINE
Avant entraînement, fige modèle de base,
prompt, exemples, contexte, dataset de test,
métriques et coût. Cette baseline attribue
précisément le gain au fine-tuning.

DONNÉES

Versionne dataset, base, adapter, tokenizer et
hyperparamètres. Conserve la possibilité de
revenir au modèle de base immédiatement.

CRITÈRE DE PASSAGE

Vérifie droits, provenance, déduplication,
diversité et qualité. Sépare train, validation et
test. Une fuite du test produit une illusion de
progrès.

1 À 2
RESSOURCES

ROLLBACK

RESSOURCE : AI Engineering · adaptation

Le fine-tuning possède une métrique cible
et traite un résidu stable confirmé après
tests du RAG, des tools et du prompting.

RESSOURCE : Hugging Face TRL · SFT Trainer

SUITE · ADAPTER UN MODÈLE AVEC SFT, LORA OU QLORA.

GROWTHSYSTEMES / DÉCISION

37

### Page 38

GROWTHSYSTEMES / AI ENGINEERING

MODULE 24 · ADAPTATION · 3 À 3

ADAPTER UN MODÈLE AVEC
SFT, LORA OU QLORA.

Les trois approches utilisent des exemples supervisés. Elles diffèrent surtout par la manière
dont les paramètres sont chargés et entraînés.

RESSOURCE · UNSLOTH

CONFIGURER MODÈLE,
DATASET, MÉTHODE ET
ENTRAÎNEMENT
Unsloth optimise les workflows SFT, LoRA et
QLoRA pour les modèles ouverts. Commence
avec un petit dataset vérifié et compare toujours
au modèle de base.

SFT

EXPÉRIENCE CORRECTE

LORA

SERVING

Supervised Fine-Tuning entraîne le modèle sur des
paires instruction-réponse ou des conversations. Un full
fine-tuning met à jour tous les poids et demande
beaucoup de mémoire. Il convient quand le gain attendu
et le volume de données justifient ce coût.
Low-Rank Adaptation gèle le modèle et entraîne de
petites matrices ajoutées à certaines couches. L'adapter
est léger, partageable et remplaçable. Rang, modules
ciblés, learning rate et qualité des données déterminent
le résultat.

QLORA

QLoRA charge le modèle de base quantifié pour réduire
la mémoire, puis entraîne des adapters LoRA. La
quantification facilite l'entraînement sur moins de GPU,
avec un compromis qualité et performance à mesurer.

RESSOURCE : Hugging Face : PEFT LoRA

Compare modèle de base, prompt amélioré et adapter
sur un test séparé de l'entraînement. Mesure cible,
généralisation, format, sécurité, latence, mémoire et
coût. Répète avec plusieurs seeds si la variance est
importante.
Décide si les adapters sont fusionnés, chargés
dynamiquement ou servis séparément. Mesure la
surcharge et vérifie la compatibilité tokenizer/base.
Chaque adapter référence exactement sa version de
modèle.
CRITÈRE DE PASSAGE

Gain significatif sur la cible, stabilité des capacités
critiques, coût et rollback documentés.

RESSOURCE : Unsloth : guide SFT, LoRA et QLoRA

SUITE · PREFILL ET DECODE. DEUX GOULOTS DIFFÉRENTS.

GROWTHSYSTEMES / SFT LORA QLORA

38

### Page 39

GROWTHSYSTEMES / AI ENGINEERING

MODULE 25 · INFÉRENCE · 1 À 5

PREFILL ET DECODE.
DEUX GOULOTS DIFFÉRENTS.

Le prefill traite l'entrée en parallèle et remplit le KV cache. Le decode produit un token à la
fois. Mesurer uniquement une moyenne masque la phase saturée.
PREFILL

Le GPU traite les tokens d'entrée
en parallèle. Il calcule les
représentations et écrit les clés et
valeurs de chaque couche dans
le cache.

DECODE

Chaque étape ajoute un token. Le
modèle lit le KV cache et calcule
seulement les nouvelles clés,
valeurs et scores nécessaires.

PREFILL CALCULE LE CONTEXTE. DECODE RÉUTILISE LE CACHE.

KV CACHE

Il évite de recalculer tout le
prompt à chaque token. Il
accélère la génération mais sa
mémoire croît avec contexte et
concurrence.

KV CACHE, CONTINUOUS BATCHING, PAGED ATTENTION

Le cache supprime des recalculs mais occupe la
mémoire. Continuous batching remplit les créneaux
libérés. PagedAttention limite la fragmentation. Prefix
caching réutilise une entrée stable. Speculative decoding
accélère seulement si les tokens proposés sont souvent
acceptés.

RÉFÉRENCES

RESSOURCE : NVIDIA NIM : métriques d'inférence

RESSOURCE
:

AI Engineering from Scratch :
optimisation

SUITE · ALLOUER LA MÉMOIRE AVANT DE CHOISIR LE MOTEUR.

GROWTHSYSTEMES / PREFILL ET DECODE

39

### Page 40

GROWTHSYSTEMES / AI ENGINEERING

MODULE 25 · INFÉRENCE · 2 À 5

ALLOUER LA MÉMOIRE
AVANT DE CHOISIR LE MOTEUR.

Le banc Growthsystemes utilise 2 RTX PRO 6000 Blackwell Server Edition. Chaque carte
fournit 96 Go GDDR7 ECC. Les 192 Go installés restent distribués entre deux GPU.

2 x 96 GO

POIDS DU MODÈLE

MARGE OBLIGATOIRE

Qwen3.8-27B représente
environ 28 milliards de
paramètres. Ordre de
grandeur des poids seuls:
54 à 56 Go en BF16, 27 à
28 Go en FP8 ou INT8,
13,5 à 14 Go en INT4.

Ajoute KV cache,
activations temporaires,
buffers CUDA, runtime,
fragmentation et
éventuelle vision. Un
modèle qui tient au
chargement peut échouer
sous long contexte ou
concurrence.

PLACEMENT

CONTEXTE

Si une réplique tient sur
96 Go, une réplique par
GPU maximise souvent
l'isolation et le débit.
Tensor parallel partage un
modèle mais paie
communications et
synchronisations.

Le KV cache croît avec
séquences actives et
tokens conservés. Mesure
8k, 32k puis 128k. Publie
toute capacité avec
longueur de contexte et
niveau de concurrence.

BANC GROWTHSYSTEMES

Deux GPU discrets sur PCIe
Gen 5. Choix entre tensor
parallel pour un modèle et
réplication pour servir plus de
requêtes.

RÉFÉRENCES

RESSOURCE : Qwen : Qwen3.8-27B officiel

RESSOURCE : NVIDIA : mémoire et puissance

SUITE · CUDA ORCHESTRE LE DÉPLACEMENT DES DONNÉES.

GROWTHSYSTEMES / MÉMOIRE GPU

40

### Page 41

GROWTHSYSTEMES / AI ENGINEERING

MODULE 25 · INFÉRENCE · 3 À 5

CUDA ORCHESTRE
LE DÉPLACEMENT DES DONNÉES.

Un GPU rapide reste lent si les tenseurs attendent la mémoire. L'optimisation consiste à
garder les unités de calcul alimentées avec le moins de transferts et de synchronisations
possible.

SM ET CUDA CORES

TENSOR CORES

Le Streaming Multiprocessor planifie des
groupes de threads. Les CUDA cores exécutent
les opérations générales. L'efficacité se mesure
avec occupation, débit mémoire, latence et débit
utile.

Ils accélèrent les multiplications matricielles à
faible précision. Le gain exige formes, types et
kernels compatibles.

GMEM, SMEM, REGISTRES

TMA ET TMEM

La mémoire globale est vaste mais lointaine.
Shared memory et registres rapprochent les
données. Une mauvaise disposition multiplie les
accès.

Blackwell ajoute des chemins spécialisés pour
déplacer et accumuler les tuiles. Ils servent les
kernels GEMM et attention optimisés.

RÉFÉRENCES

RESSOURCE : MLC : programmation GPU moderne

RESSOURCE : NVIDIA : RTX PRO 6000 Blackwell

SUITE · MESURER LATENCE, DÉBIT, QUALITÉ ET COÛT.
GROWTHSYSTEMES / CUDA ET GPU

41

### Page 42

GROWTHSYSTEMES / AI ENGINEERING

MODULE 25 · INFÉRENCE · 4 À 5

MESURER LATENCE, DÉBIT,
QUALITÉ ET COÛT.

Growthsystemes teste régulièrement DeepSeek, Qwen3.8 et d'autres modèles sur 2 RTX
PRO 6000 Blackwell. Chaque résultat doit conserver modèle exact, quantification, moteur,
commit, contexte, sortie et concurrence.
LIRE UNE REQUÊTE EN TROIS MESURES

TTFT couvre l'attente jusqu'au premier token
et reflète surtout file, réseau et prefill. ITL
mesure l'intervalle entre tokens pendant le
decode. TPS système mesure le débit total
sous concurrence. Ajoute p50 et p95 pour voir
la dispersion.

RESSOURCE : QUENTIN GAVILA · BENCHMARK DSPARK

MÊME MODÈLE, PLUS DE DÉBIT

Le titre annonce plus 50 pour cent sur son
infrastructure. Reproduis le protocole sur ton moteur
et ta charge avant de généraliser.

CHARGE

MESURES

Prompts 1k, 8k, 32k et
128k. Sorties 128 et 512
tokens. Concurrence 1, 8,
16 puis 32. Warm-up
séparé.

TTFT, ITL, p50, p95, TPS
système, TPS utilisateur,
RPS, mémoire, puissance,
erreurs et qualité du task
pack.

COMPARAISON

COÛT

Qwen3.8-27B BF16, FP8
puis INT4. DeepSeek
avec version exacte.
vLLM et SGLang à
configuration équivalente.

Coût horaire égal
électricité, amortissement
et opérations. Coût par
million de tokens utiles
égal coût horaire divisé
par TPS utile, normalisé
sur une heure.

CRITÈRE DE PASSAGE

Publier courbes de concurrence, qualité par tâche et coût. Une optimisation gagne seulement si son p95
et son taux de succès restent dans le contrat.
RESSOURCE : NVIDIA NIM : définitions

GROWTHSYSTEMES / BENCHMARK INFÉRENCE

RESSOURCE : Qwen3.8 : déploiement

officiel

RESSOURCE : Vidéo : benchmark DSpark

42

### Page 43

GROWTHSYSTEMES / AI ENGINEERING

MODULE 25 · INFÉRENCE · 5 À 5

SERVIR UN MODÈLE
EN PRODUCTION.

Un serveur exploitable borne files d'attente, mémoire, dégradation et déploiement en plus de
fournir un débit élevé.

CONTRAT DU SERVICE
Expose versions, limites d'entrée, modèles disponibles et
paramètres autorisés. Ajoute deadline côté client et côté
serveur. Retourne des erreurs séparant surcharge, quota,
entrée invalide et échec interne. Un healthcheck valide la
capacité de servir une requête.

CAPACITÉ
Teste plusieurs distributions représentatives de prompts.
Mesure saturation GPU, mémoire, file d'attente, batching et
cache. Définis un budget par requête et un plafond de
concurrence. En surcharge, refuse ou dégrade
explicitement au lieu d'accumuler une latence incontrôlée.

DÉPLOIEMENT
Versionne image, runtime, modèle, tokenizer et
configuration. Utilise canary, rollback et warm-up.
Kubernetes devient pertinent si l'équipe sait déjà l'opérer
et si les besoins de scheduling, isolation et autoscaling le
justifient. Un service managé reste souvent plus simple.

LIVRE · MODULE 25

AI Systems Performance Engineering,
Chris Fregly. Profiling matériel, CUDA,
PyTorch, entraînement et inférence
distribuée.

CRITÈRE DE PASSAGE

Le service respecte ses SLO sous une charge
représentative et revient à la version précédente sans
perte de requête acceptée.

1 À 2
RESSOURCES

RESSOURCE : vLLM · Production metrics

RESSOURCE : AI Systems Performance Engineering

SUITE · CARTOGRAPHIER LA SURFACE DE RISQUE.

GROWTHSYSTEMES / SERVING

43

### Page 44

GROWTHSYSTEMES / AI ENGINEERING

MODULE 26 · SÉCURITÉ IA · 1 À 3

CARTOGRAPHIER LA SURFACE
DE RISQUE.
NOUVEAU CONTEXTE
SÉCURITÉ IA

La sécurité protège le système contre un acteur ou une entrée hostile.
La sûreté réduit les dommages possibles même sans attaque. Vie
privée, biais et gouvernance restent des exigences produit mesurables.

VIE PRIVÉE

Cartographie données personnelles, finalité,
consentement, rétention, fournisseurs, logs
et sorties. Minimise avant l'appel. Utilise un
identifiant pseudonymisé dans prompts et
traces.

BIAIS ET ÉQUITÉ

Définis groupes, décision, dommage et
métrique. Mesure séparément erreurs et
refus. Ajoute revue humaine quand une
sortie affecte emploi, crédit, santé ou accès
à un service.

SURFACE D'ATTAQUE
RESSOURCE : À VOIR · SASHA LUCCIONI · TED

RISQUES À MESURER
Émissions, droits d'auteur, biais, désinformation et
concentration du pouvoir.

RESSOURCE : Transcend : AI and privacy

Entrées utilisateur, fichiers, pages web,
images, retrieval, tools, mémoire, plugins et
supply chain. Chaque nouvelle capacité
augmente ce que l'attaquant peut
influencer.

RESSOURCE : NIST : profil de risque GenAI

SUITE · BLOQUER INJECTION, ABUS ET FUITE DE DONNÉES.

GROWTHSYSTEMES / RISQUES IA

44

### Page 45

GROWTHSYSTEMES / AI ENGINEERING

MODULE 26 · SÉCURITÉ IA · 2 À 3

BLOQUER INJECTION, ABUS
ET FUITE DE DONNÉES.

Une prompt injection directe vient de l'utilisateur. Une injection indirecte arrive par un
document, une page, une image ou un résultat d'outil. RAG et fine-tuning laissent ce risque
intact.
01 · INSTRUCTIONS

02 · PERMISSIONS

Sépare instructions fiables et contenu
externe. Une barrière de sécurité combine
prompt système, permissions, validation et
isolation.

Moindre privilège, tokens séparés, scopes
courts, sandbox et validation humaine pour
write, send, delete, payment ou changement
critique.

03 · ENTRÉES

04 · SORTIES

Valide type, taille, provenance et tenant.
Analyse fichiers et URLs. Traite OCR, image,
base64, langue étrangère et contenu caché
comme données hostiles.

Schéma strict, allowlist, encodage et
validation déterministe avant tout appel
d'outil. Un parser dédié transforme la sortie
LLM en SQL, HTML, shell ou autorisation
validée.

05 · MODÉRATION

06 · IDENTITÉ

Classe entrées et sorties selon la policy. Les
scores sont des signaux. Calibre seuils,
refus, appel humain et journalisation sur les
usages observés.

Associe chaque requête à un identifiant
stable pseudonymisé hors prompt. Connais
client et cas d'usage avant d'ouvrir modèles,
outils ou quotas sensibles.

RESSOURCE : OWASP : prompt injection

RESSOURCE : Prompting Guide : prompt

RESSOURCE : Learn Prompting : defensive

RESSOURCE : AssemblyAI : moderation APIs

RESSOURCE : OpenAI : moderation

RESSOURCE : OpenAI : safety identifiers

injection

measures

SUITE · TESTER LES ATTAQUES AVANT LA PRODUCTION.

GROWTHSYSTEMES / PROMPT INJECTION

45

### Page 46

GROWTHSYSTEMES / AI ENGINEERING

MODULE 26 · SÉCURITÉ IA · 3 À 3

TESTER LES ATTAQUES
AVANT LA PRODUCTION.

Le red teaming cherche volontairement les entrées qui déclenchent une fuite, une action
interdite, un contenu dangereux ou une décision biaisée. Chaque attaque devient ensuite un
test de régression.

BIBLIOTHÈQUE D'ATTAQUES

Prompt injection directe et indirecte,
jailbreak, exfiltration, outil hors scope,
contenu multimodal caché, encodage,
multilingue, surcharge, répétition et
données empoisonnées.

ATTAQUANT SYNTHÉTIQUE

Un modèle non censuré peut diversifier les
tentatives dans une sandbox sans secret,
réseau ou outil connecté. Des humains
déterminent la sûreté, valident les cas
ambigus et qualifient les impacts métier.

RAPPORT
RESSOURCE : À VOIR · QUENTIN GAVILA

UTILISER UN MODÈLE NON
CENSURÉ COMME ATTAQUANT

Pour chaque attaque, conserve entrée,
version, trace, effet, gravité, exploit path,
mitigation, test et risque résiduel. Mesure
taux de violation par catégorie et scénario.

Retour praticien pour générer des attaques. La
preuve de sécurité vient des tests reproductibles.

RESSOURCE : Google : adversarial testing

CRITÈRE DE PASSAGE

Chaque échec critique possède un
correctif, un test bloquant et un
propriétaire.

RESSOURCE : OWASP : scénarios et mitigations

SUITE · ASSEMBLER QUATRE COUCHES. MODÈLE, SERVEUR, HARNESS, ISOLATION.

GROWTHSYSTEMES / RED TEAMING

46

### Page 47

GROWTHSYSTEMES / AI ENGINEERING

MODULE 27 · AGENT DE CODE LOCAL · 1 À 2

ASSEMBLER QUATRE COUCHES.
MODÈLE, SERVEUR, HARNESS, ISOLATION.
Toute modification de fichier passe par le harness. Le serveur expose le modèle par API.
Le harness lit le dépôt, appelle les tools, applique les permissions et borne les effets
possibles.
01 · ISOLE

02 · SERS LE MODÈLE

Machine dédiée, VM ou
compte système
séparé. Monte
seulement les dépôts
nécessaires. Retire
secrets globaux, clés
cloud et dossiers
personnels.

Ollama simplifie le
premier test. vLLM ou
SGLang devient
pertinent pour batching,
métriques et
concurrence. Expose
une API compatible
OpenAI sur le réseau
local.

03 · CONNECTE LE HARNESS

04 · AUTORISE PAR ÉTAPE

Qwen Code accepte un
fournisseur
personnalisé. Pointe le
base URL vers le
serveur local,
sélectionne Qwen3.827B, puis commence
sans hooks ni MCP.

Lecture du dépôt,
écriture, tests puis
commandes réseau.
Chaque capacité arrive
après preuve. Un
modèle local peut
toujours exfiltrer via un
tool autorisé.

DGX SPARK ET GB10

Le GB10 Grace Blackwell est une plateforme NVIDIA. Acer, ASUS, Dell, GIGABYTE, HP, Lenovo et MSI
commercialisent aussi des systèmes GB10. DGX Spark fournit 128 Go de mémoire unifiée. Le banc
Growthsystemes utilise 2 GPU discrets RTX PRO 6000, soit 192 Go installés.

RÉFÉRENCES

RESSOURCE
:

GROWTHSYSTEMES / AGENT LOCAL

Sebastian Raschka : agents de code
locaux

RESSOURCE : NVIDIA : systèmes GB10 certifiés

47

### Page 48

GROWTHSYSTEMES / AI ENGINEERING

MODULE 27 · AGENT DE CODE LOCAL · 2 À 2

ÉVALUER L'AGENT SUR
DES TÂCHES DE DÉPÔT.

Le bon benchmark reproduit le travail cible. Même harness, mêmes tools, même budget et
mêmes tâches pour le modèle local et les services cloud comparés.
PACK DE TÂCHES

CONTRAT DE SUCCÈS

Sélectionne 15 à 30 cas versionnés: corriger un
bug, ajouter un test, modifier une API,
comprendre un module, migrer une dépendance
et réparer un échec CI. Chaque cas part du même
commit.

Tests verts, typecheck, lint, comportement
attendu et périmètre de fichiers respecté. Ajoute
un juge humain pour lisibilité, sécurité et
pertinence de l'architecture.

MESURES AGENTIQUES

CONCURRENCE

Taux de succès au premier essai, succès après
reprise, durée, tokens, appels d'outils,
commandes refusées, fichiers touchés et coût
complet par tâche réussie.

Un agent interactif mesure surtout TTFT et TPS
utilisateur. Plusieurs workers mesurent TPS
système, files d'attente, contention du KV cache
et limites CPU, disque ou réseau.

SÉCURITÉ LOCALE

DÉCISION

Audite installation, scripts, télémétrie, mise à jour,
hooks, MCP, héritage des variables et appels
réseau. Active uniquement les capacités
nécessaires. Traite tout dépôt inconnu comme
hostile.

Garde Qwen3.8 local si qualité, confidentialité et
coût par tâche gagnent. Route vers un modèle
cloud quand le task pack expose un écart
critique. Le routage suit les mesures du task
pack.

ACTION À TESTER DÈS AUJOURD'HUI

Charge le modèle. Vérifie le endpoint. Lance Qwen Code en fournisseur personnalisé. Exécute le pack.
Sauvegarde traces et diff. Réinitialise le dépôt. Répète trois fois. Compare avec la même version du harness.
RESSOURCE : Tutoriel local complet

GROWTHSYSTEMES / ÉVALUATION AGENT LOCAL

RESSOURCE : Pack de tests reproductible

RESSOURCE : Qwen Code officiel

48

### Page 49

GROWTHSYSTEMES / AI ENGINEERING

MODULE 28 · PRODUCTION · 1 À 2

CONSTRUIRE LE HARNESS
D'UN AGENT.

Le harness est l'ensemble exécutable qui prépare le contexte, expose les capacités, contrôle
la boucle, conserve l'état, évalue les sorties et reprend après panne.

POURQUOI IL EXISTE
Le modèle propose une action à partir de son
contexte. Le harness transforme cette proposition
en exécution fiable: il valide le schéma, vérifie
l'identité, applique la policy, exécute dans un
environnement borné, capture le receipt et décide
si la boucle continue.

RESPONSABILITÉS
Task intake, context builder, model router, tool
registry, action gateway, working state, budget,
stop conditions, checkpoints, trace, evals et
recovery. Chaque responsabilité reste testable sans
dépendre du modèle.

ÉLÉMENTS À GARDER INSPECTABLES
Prompts, messages, tools et résultats doivent rester
inspectables. Une abstraction qui empêche de
comprendre le run devient un risque. Commence
avec des composants simples, puis factorise après
avoir observé les répétitions.

CRITÈRE DE PASSAGE

Le remplacement du modèle conserve
permissions, état, trace et règles de reprise.

1 À 2
RESSOURCES

RESSOURCE : Anthropic · Harness design

RESSOURCE : À VOIR · 6 MIN · DEVEN
JOSHI

WHAT IS AN AI AGENT
HARNESS?
Introduction directe au rôle du harness
autour du modèle.

À ÉCRIRE

La liste des composants de ton
harness, leur état, leurs permissions et
la preuve produite à chaque run.

RESSOURCE : Anthropic · Long-running agents

SUITE · SÉCURISER, REPRENDRE ET DÉPLOYER LE SYSTÈME.

GROWTHSYSTEMES / HARNESS

49

### Page 50

GROWTHSYSTEMES / AI ENGINEERING

MODULE 28 · PRODUCTION · 2 À 2

SÉCURISER, REPRENDRE
ET DÉPLOYER LE SYSTÈME.

Un système devient exploitable quand il limite ses effets, résiste aux pannes et prouve ce
qu'il a fait.

PERMISSIONS ET VALIDATION
Search et read peuvent être automatiques dans un scope
minimal. Draft produit une prévisualisation. Send et write
passent par dry-run, policy et receipt. Payment, delete ou
changement critique exigent validation humaine, expiration et
audit. Les secrets restent hors contexte.

PROMPT INJECTION
Tout contenu récupéré reste une donnée externe non fiable.
Les instructions système et les permissions restent sous le
contrôle du harness. Filtre les sorties d'outils et isole navigation
ou code dans une sandbox.

REPRISE
Chaque étape écrit un statut durable et un checkpoint avant de
poursuivre. Chaque effet externe possède une clé
d'idempotence. Tue le worker après chaque étape puis vérifie
reprise et absence de double effet.

DÉPLOIEMENT
Versionne code, prompts, modèles, indexes et policies. Utilise
canary, rollback, limites de ressources et alertes liées aux SLO.
Mesure le coût par tâche réussie. Utilise le coût par token
comme métrique secondaire.

CRITÈRE DE PASSAGE

Les deny tests passent. Un crash reprend. Un rollback
restaure la version stable. Chaque effet possède un receipt.

1 À 2
RESSOURCES

RESSOURCE : Production Kubernetes

MODULE
28

Production
Kubernetes:
plateformes,
déploiements
et opérations.

MODULES
17 & 28
DDIA:
durabilité,
cohérence,
réplication et
reprise.

RESSOURCE : Designing Data-Intensive Applications

SUITE · OUTILS À CONNAÎTRE. UN RÔLE PAR OUTIL.

GROWTHSYSTEMES / PRODUCTION

50

### Page 51

GROWTHSYSTEMES / AI ENGINEERING

MODULE 29 · ÉCOSYSTÈME IA

OUTILS À CONNAÎTRE.
UN RÔLE PAR OUTIL.

Cette sélection cartographie douze rôles utiles parmi un écosystème beaucoup plus large.
Choisis un composant parce qu'il réduit un risque ou accélère une preuve, puis garde
contrats, traces et jeux d'évaluation indépendants.

LANGCHAIN

LANGGRAPH

RESSOURCE : DOCUMENTATION

RESSOURCE : DOCUMENTATION

DEEPEVAL

RAGAS

RESSOURCE : DOCUMENTATION

RESSOURCE : DOCUMENTATION

ARIZE PHOENIX

QDRANT

RESSOURCE : DOCUMENTATION

RESSOURCE : DOCUMENTATION

MILVUS

WEAVIATE

RESSOURCE : DÉPÔT OFFICIEL

RESSOURCE : DOCUMENTATION

COHERE RERANK

LANGFUSE

Intégrations, retrievers, loaders et chaînes pour
prototyper dans une architecture explicite.

Tests unitaires, métriques et exécution CI pour
comportements LLM et pipelines RAG.

Traces, spans, datasets, expériences et evals
pour diagnostiquer les runs.

Moteur vectoriel distribué conçu pour grands
volumes et déploiements scalables.

Service cloud qui reclasse les candidats selon
une requête avant génération.
RESSOURCE : DOCUMENTATION

Graphe avec état, transitions, checkpoints et
reprise pour workflows ou agents longs.

Datasets et métriques pour retrieval, fidélité,
pertinence et évaluation de RAG.

Base vectorielle, filtres, dense, sparse, hybrid
search et pipelines de requête.

Base vectorielle avec schéma, filtres, recherche
hybride et offre managée.

Traces, prompts, datasets, évaluations et coûts
pour observer une application LLM en
production.
RESSOURCE : DOCUMENTATION

HUGGING FACE

UNSLOTH

RESSOURCE : EVALUATION GUIDEBOOK

RESSOURCE : GUIDE FINE-TUNING

Modèles, datasets, leaderboards et guide pour
choisir une évaluation adaptée à la capacité
mesurée.

GROWTHSYSTEMES / OUTILS RAG

Entraînement optimisé de modèles ouverts avec
SFT, LoRA et QLoRA sur une infrastructure
locale.

51

### Page 52

GROWTHSYSTEMES / AI ENGINEERING

MODULE 30 · VIDÉOS

LES VIDÉOS À VOIR
DANS L'ORDRE.

Chaque vidéo arrive après le socle nécessaire. Regarde-la au module indiqué, puis
implémente une seule sortie mesurable.

MODULE 03 · TRANSFORMER

MODULE 06 · MODÈLES

RESSOURCE : 3Blue1Brown · 27 min

RESSOURCE : Andrej Karpathy · 60 min

MODULES 07 À 13 · RAG COMPLET

MODULE 21 · EVALS

RESSOURCE : freeCodeCamp · 2 h 33

RESSOURCE : AI Engineer · 25 min

MODULE 22 · LLMOPS

MODULE 28 · HARNESS

RESSOURCE : IBM Technology · 7 min

RESSOURCE : Deven Joshi · 6 min

APRÈS CHAQUE VIDÉO

Écris l'hypothèse. Implémente le mécanisme. Mesure le delta. Documente la décision obtenue, puis avance.

GROWTHSYSTEMES / VIDÉOS

52

### Page 53

GROWTHSYSTEMES / AI ENGINEERING

MODULE 31 · LIVRES

QUATRE LIVRES.
QUATRE PROBLÈMES.

Ouvre le chapitre qui répond au blocage courant, puis implémente la solution avant de
poursuivre.

SYSTÈME COMPLET

INFÉRENCE ET GPU

ÉTAT ET REPRISE

DÉPLOIEMENT

RESSOURCE : AI Engineering · Chip Huyen

RESSOURCE : Designing Data-Intensive
Applications · Martin Kleppmann

RESSOURCE : AI Systems Performance
Engineering · Chris Fregly

RESSOURCE : Production Kubernetes · Rosso,
Lander, Brand, Harris

ORDRE DE LECTURE

AI Engineering sert de colonne vertébrale. Les trois autres livres répondent à un problème précis de performance,
de durabilité ou d'opérations.
GROWTHSYSTEMES / LIVRES

53

### Page 54

GROWTHSYSTEMES / AI ENGINEERING

PROCHAINE DÉCISION

LIVRER UN SYSTÈME
MESURÉ ET EXPLOITABLE.

Choisis le premier critère à démontrer. Construis cette étape. Mesure. Puis
avance.

AI ENGINEERING HUB

Projets pratiques: LLMs, RAG, agents, MCP, LLMOps et évaluations.

OUVRIR LE DÉPÔT →
Besoin de construire le système avec nous? GROWTHSYSTEMES.COM →

BENOIT FERRERE
GROWTHSYSTEMES

GROWTHSYSTEMES / SYSTÈME LIVRÉ

54
