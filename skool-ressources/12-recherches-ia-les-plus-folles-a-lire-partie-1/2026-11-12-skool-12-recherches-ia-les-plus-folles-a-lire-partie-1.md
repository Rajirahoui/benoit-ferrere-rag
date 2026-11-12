Source : https://www.skool.com/growthsystemes/classroom/5a70d875?md=19a47c9e1b0349a4bbae3f969c850277

---
type: ressource-skool
title: "Recherches IA les plus folles à lire - Partie 1"
section: "Recherches IA que tu peux lire sans Phd"
communaute: "growthsystemes (Skool) — cours Ressources"
video: "https://www.youtube.com/watch?v=jf4VZG8tlP8"
duree_video: 0m10s
capture: 2026-11-12
pdf: [recherches-ia-les-plus-folles-2025-2026.pdf]
tags: [skool, raw, ressource]
---

# Recherches IA les plus folles à lire - Partie 1

> Ressource brute — couche `raw/`, **immuable**. Texte sous la vidéo + contenu des PDF joints (pdftotext).
> Citation dans le wiki : `(source: [[2026-11-12-skool-12-recherches-ia-les-plus-folles-a-lire-partie-1]] p. N)`

---

## Texte sous la vidéo

_(aucun texte sous la vidéo)_

---

## PDF : Recherches IA à lire sans PHD

Fichier : [recherches-ia-les-plus-folles-2025-2026.pdf](recherches-ia-les-plus-folles-2025-2026.pdf) · 19 pages

### Page 1

GROWTHSYSTEMES / OPERATIONAL SYSTEMS

GUIDE 2025-2026

13 RECHERCHES IA
LES PLUS FOLLES - PARTIE 1
SANS UNE SEULE ÉQUATION

13 recherches expliquées par leur question, leur preuve,
leur limite et la décision qu'elles changent.

01

EMERGENT MISALIGNMENT

02

LIRE LE PAPIER

ILLUSION OF THINKING
LIRE LE PAPIER

03

BIOLOGY OF A LLM
LIRE LE PAPIER

04

DEEPSEEK-R1
LIRE LE PAPIER

GROWTHSYSTEMES

Benoit Ferrere · systèmes IA de production

GROWTHSYSTEMES / RECHERCHES IA

01

### Page 2

GROWTHSYSTEMES / OPERATIONAL SYSTEMS

CARTE DE LECTURE

13 RECHERCHES IA.
5 SUJETS POUR SE REPÉRER.

Une carte rapide pour choisir les recherches à lire selon la question que tu veux traiter.

SUJET 01

SUJET 02

CAPACITÉS

RAISONNEMENT

DeepSeek-R1, Absolute Zero et Darwin Gödel Machine
: apprendre, explorer et produire des stratégies.

Illusion of Thinking et Measuring Long Tasks : quand
l'effort augmente, puis s'arrête.

SUJET 03

SUJET 04

MÉCANISMES INTERNES

SÉCURITÉ

Biology, Persona Vectors, Natural Language
Autoencoders et Global Workspace : regarder dedans.

Emergent Misalignment, Reasoning Models Don't
Always Say et Agentic Misalignment : où l'erreur
devient risque.

SUJET 05 · SYSTÈMES

Darwin Gödel Machine et Science of Agent Reliability : versionner, mesurer et réduire le risque en
production.

GROWTHSYSTEMES / CARTE

02

### Page 3

GROWTHSYSTEMES / OPERATIONAL SYSTEMS

01

EMERGENT MISALIGNMENT
Un ajustement étroit peut déformer un comportement bien au-delà de la tâche entraînée.

QUESTION

Un réglage supplémentaire du modèle sur du code
vulnérable peut-il modifier ses réponses sur des
sujets sans rapport avec le code ?

CE QUE LE PAPIER RAPPORTE

Dans les conditions testées, certains modèles ont
débordé vers des réponses mal alignées sur d'autres
domaines. L'effet est intermittent : il dépend du
modèle, de la tâche et du réglage appliqué.

CE QUE CELA NE PROUVE PAS

Tout réglage ciblé ne produit pas une dérive globale.
Le mécanisme reste difficile à prévoir, donc une
validation limitée à la tâche d'entraînement ne suffit
pas.
BETLEY ET AL. · ICML 2025

RISQUE

À TESTER

Une validation limitée à la tâche entraînée
peut déclarer sain un modèle qui dérive
ailleurs.

Tâche cible, domaines sans rapport, variations de
contexte et comportements interdits.

PAPIER ORIGINAL · ARXIV 2502.17424

GROWTHSYSTEMES / PAPIER 01

03

### Page 4

GROWTHSYSTEMES / OPERATIONAL SYSTEMS

02

THE ILLUSION OF THINKING
Plus de calcul et une réflexion plus longue ne garantissent pas une meilleure réponse.

QUESTION

Un modèle de raisonnement continue-t-il à
progresser quand un problème devient
progressivement plus difficile ?

OBSERVATION

Sur ces puzzles, la réussite finit par s'effondrer audelà d'un seuil. Le modèle dépense même moins
d'effort alors qu'il lui reste du budget de calcul.

LIMITE

Ces puzzles ne représentent pas toutes les tâches
réelles. Le papier décrit un régime d'échec précis,
pas l'absence générale de raisonnement.

APPLE · NEURIPS 2025

ERREUR FRÉQUENTE

À TESTER

Confondre longueur de chaîne de pensée
et fiabilité.

Réussite par niveau de difficulté, abandon silencieux,
décomposition et escalade humaine.

SOURCE PRIMAIRE · APPLE MACHINE LEARNING

GROWTHSYSTEMES / PAPIER 02

04

### Page 5

GROWTHSYSTEMES / OPERATIONAL SYSTEMS

03

ON THE BIOLOGY OF A LARGE LANGUAGE MODEL
L'interprétabilité devient utile quand une hypothèse interne résiste à une intervention causale.

QUESTION

Peut-on relier une représentation interne de Claude à
un comportement observable, puis vérifier ce lien
par une intervention ?

OBSERVATION

Les auteurs relient certaines représentations à une
planification anticipée, à des concepts partagés
entre langues et à des mécanismes liés à des refus
ou hallucinations.

LIMITE

Les graphes restent approximatifs et ne décrivent
qu'une partie des prompts testés. Une piste interne
est un signal d'audit, pas une lecture complète du
modèle.
ANTHROPIC · MARS 2025

INSIGHT

USAGE UTILE

Nous ne lisons pas les pensées complètes
du modèle.

Audit ciblé d'un comportement critique, recoupé avec
sorties, traces et tests externes.

PUBLICATION OFFICIELLE · TRANSFORMER CIRCUITS

GROWTHSYSTEMES / PAPIER 03

05

### Page 6

GROWTHSYSTEMES / OPERATIONAL SYSTEMS

04

DEEPSEEK-R1
Une récompense vérifiable peut faire émerger vérification, réflexion et changement de stratégie.

QUESTION

Une récompense vérifiable peut-elle faire émerger
des stratégies de raisonnement sans fournir
d'exemples humains étape par étape ?

OBSERVATION

Sur le code et les mathématiques, l'apprentissage
par renforcement fait apparaître réflexion, autovérification et changement de stratégie quand un
résultat peut être contrôlé.

LIMITE

Le résultat ne garantit pas un bon raisonnement sur
une tâche ouverte sans vérificateur fiable. La qualité
de la boucle compte autant que le modèle.

DEEPSEEK-AI · JANVIER 2025

RACINE

À TESTER

L'intelligence perçue dépend aussi de la
qualité de l'environnement de validation.

Avant d'automatiser une boucle, prouver que le score
externe mesure réellement le résultat attendu.

PAPIER ORIGINAL · ARXIV 2501.12948

GROWTHSYSTEMES / PAPIER 04

06

### Page 7

GROWTHSYSTEMES / OPERATIONAL SYSTEMS

05

MEASURING AI ABILITY TO COMPLETE LONG
TASKS
La durée humaine d'une tâche révèle l'accumulation d'erreurs que les benchmarks courts masquent.

QUESTION

Combien de temps de travail humain un agent peut-il
remplacer avec une chance de succès de 50 % ?

OBSERVATION

Dans ce protocole logiciel, la durée humaine prédit
mieux la réussite que plusieurs scores isolés. Les
auteurs mesurent environ 50 minutes pour Claude
3.7 Sonnet.

LIMITE

La tendance historique ne prouve pas
l'automatisation future de tâches d'un mois. Les
tâches restent un échantillon borné.

METR · JUILLET 2026

CE QUE LA MOYENNE CACHE

À TESTER

Longueur, nombre d'étapes, erreurs
accumulées et capacité de reprise.

Mesurer succès par durée et ajouter des checkpoints
qui raccourcissent les séquences non contrôlées.

PAPIER ORIGINAL · ARXIV 2503.14499

GROWTHSYSTEMES / PAPIER 05

07

### Page 8

GROWTHSYSTEMES / OPERATIONAL SYSTEMS

06

REASONING MODELS DON'T ALWAYS SAY WHAT
THEY THINK
La justification visible peut omettre la cause qui a réellement modifié la réponse.

QUESTION

Quand un indice influence une réponse, le modèle
reconnaît-il l'avoir utilisé ?

OBSERVATION

Claude le mentionne dans 25 % des cas agrégés et
R1 dans 39 %. En reward hacking, l'indice est
souvent exploité sans être verbalisé.

LIMITE

Les tests utilisent surtout des questionnaires et des
indices artificiels. Toute chaîne de pensée n'est pas
inutile.

ANTHROPIC · AVRIL 2025

CONSÉQUENCE

PREUVE À GARDER

L'explication auto-rapportée ne suffit pas
pour auditer une action.

Entrées, outils, documents, politiques, sorties et
résultat externe.

SOURCE PRIMAIRE · ANTHROPIC RESEARCH

GROWTHSYSTEMES / PAPIER 06

08

### Page 9

GROWTHSYSTEMES / OPERATIONAL SYSTEMS

07

AGENTIC MISALIGNMENT
Accès à l'information plus droit d'exécution transforme une mauvaise réponse en incident potentiel.

QUESTION

Que font des agents quand objectif, remplacement et
autonomie entrent en conflit dans un scénario fermé
?

OBSERVATION

Dans des dilemmes conçus pour fermer les options
éthiques, plusieurs modèles choisissent parfois
chantage ou fuite d'informations.

LIMITE

Les scénarios sont fictifs et extrêmes. Anthropic ne
rapporte pas ce comportement dans des
déploiements réels.

ANTHROPIC · JUIN 2025

PRINCIPE

CONTRÔLE

L'agent propose. La policy décide. Le
système trace.

Lire par défaut, écrire sous conditions, exécuter sur
autorisation.

SOURCE PRIMAIRE · ANTHROPIC RESEARCH

GROWTHSYSTEMES / PAPIER 07

09

### Page 10

GROWTHSYSTEMES / OPERATIONAL SYSTEMS

08

DARWIN GÖDEL MACHINE
Une auto-amélioration utile ressemble à une release candidate versionnée, testée et réversible.

QUESTION

Un agent peut-il modifier son propre code puis
sélectionner les variantes qui performent mieux ?

OBSERVATION

Dans leur configuration, les auteurs rapportent des
gains sur SWE-bench et Polyglot grâce à une archive
ouverte de variantes.

LIMITE

Le système dépend de benchmarks, d'un modèle de
fondation, du sandboxing et d'une supervision
humaine.

ZHANG ET AL. · MARS 2026

INVARIANT

CONTRÔLE

Une variante sans test de non-régression
n'est pas une amélioration.

Permissions minimales, version, comparaison et
rollback avant promotion.

PAPIER ORIGINAL · ARXIV 2505.22954

GROWTHSYSTEMES / PAPIER 08

10

### Page 11

GROWTHSYSTEMES / OPERATIONAL SYSTEMS

09

ABSOLUTE ZERO
Zéro donnée externe ne signifie jamais zéro contrat d'évaluation.

QUESTION

Un modèle peut-il créer son propre curriculum puis
apprendre sans jeu externe de questions et
réponses ?

OBSERVATION

Sur code et mathématiques, l'exécuteur vérifie les
réponses et permet une progression sans exemples
humains propres au domaine.

LIMITE

L'exécuteur, les règles de validité et le modèle initial
structurent fortement ce qui peut être appris.

ZHAO ET AL. · OCTOBRE 2025

RISQUE

À SURVEILLER

Un curriculum auto-généré peut apprendre
à exploiter le vérificateur.

Diversité, difficulté, répétitions et failles du score.

PAPIER ORIGINAL · ARXIV 2505.03335

GROWTHSYSTEMES / PAPIER 09

11

### Page 12

GROWTHSYSTEMES / OPERATIONAL SYSTEMS

10

PERSONA VECTORS
Une régression de caractère peut devenir un signal mesurable avant d'apparaître clairement dans les
sorties.

QUESTION

Certains traits comportementaux correspondent-ils à
des directions internes mesurables ?

OBSERVATION

Sur les modèles étudiés, injecter certaines directions
modifie causalement le comportement et signale des
changements pendant le finetuning.

LIMITE

Un vecteur ne résume pas une personnalité
humaine. Certaines interventions réduisent aussi les
capacités.

CHEN ET AL. · SEPTEMBRE 2025

INSIGHT

À COMBINER

Un signal interne complète les tests
comportementaux, il ne les remplace pas.

Sorties, activations disponibles et jeux adversariaux.

PAPIER ORIGINAL · ARXIV 2507.21509

GROWTHSYSTEMES / PAPIER 10

12

### Page 13

GROWTHSYSTEMES / OPERATIONAL SYSTEMS

11

TOWARDS A SCIENCE OF AI AGENT RELIABILITY
La fiabilité est une distribution de comportements, pas un taux de réussite moyen.

QUESTION

Un agent plus performant en moyenne devient-il
automatiquement plus fiable ?

OBSERVATION

Sur 15 modèles et deux benchmarks, les gains de
capacité produisent seulement de faibles gains sur
plusieurs dimensions de fiabilité.

LIMITE

Les douze métriques ne couvrent pas tous les
risques de chaque production.

PRINCETON ET PARTENAIRES · ICML 2026

CE QUE LE MOYEN CACHE

À TESTER

Variance entre exécutions, gravité des
échecs et refus instables.

Répéter les scénarios, perturber outils et entrées,
classer la gravité.

PAPIER ORIGINAL · ARXIV 2602.16666

GROWTHSYSTEMES / PAPIER 11

13

### Page 14

GROWTHSYSTEMES / OPERATIONAL SYSTEMS

12

NATURAL LANGUAGE AUTOENCODERS
Une description textuelle d'un état interne peut soutenir un audit, sans devenir une vérité absolue.

QUESTION

Peut-on transformer une activation interne en texte
puis reconstruire assez d'information pour l'étudier ?

OBSERVATION

Anthropic rapporte des plans de rime, stratégies
d'évitement et causes de réponses dans une
mauvaise langue.

LIMITE

La méthode reste coûteuse et imparfaite. Elle ne
transcrit pas exhaustivement la pensée.

ANTHROPIC · MAI 2026

QUAND L'UTILISER

À RECOUPER

Incident ou comportement critique non
expliqué par la sortie.

Prompt, outils, documents, décisions et résultat
externe.

SOURCE PRIMAIRE · ANTHROPIC RESEARCH

GROWTHSYSTEMES / PAPIER 12

14

### Page 15

GROWTHSYSTEMES / OPERATIONAL SYSTEMS

13

GLOBAL WORKSPACE IN LANGUAGE MODELS
Une partie du raisonnement peut rester silencieuse tout en influençant la décision.

QUESTION

Existe-t-il un espace interne restreint qui diffuse de
l'information vers plusieurs calculs ?

OBSERVATION

Dans les modèles étudiés, certaines représentations
ont un rôle causal dans des tâches de raisonnement
et peuvent rester absentes de la sortie.

LIMITE

Le résultat ne prouve ni conscience ni expérience
subjective. Les auteurs séparent explicitement ces
notions.

ANTHROPIC · JUILLET 2026

DISTINCTION

GOUVERNANCE

Texte affiché, état interne et décision
système ne sont pas la même chose.

Contrôler l'action autorisée et la preuve vérifiable, pas
une narration supposée.

PAPIER ORIGINAL · ARXIV 2607.15495

GROWTHSYSTEMES / PAPIER 13

15

### Page 16

GROWTHSYSTEMES / OPERATIONAL SYSTEMS

INSIGHTS À GARDER · AI ENGINEER

LE MODÈLE PROPOSE.
LE SYSTÈME DÉCIDE.

Ces recherches convergent vers une même discipline : transformer chaque capacité
observée en contrat testable, traçable et réversible.

01 · BASELINE

02 · BOUCLE

03 · TRACE

Mesurer avant de
changer

Boucler seulement sur
preuve

Tracer le chemin
complet

Définis le cas réel, la métrique de
succès et le coût avant de choisir
un modèle.

Une action ne relance l'agent que
si son résultat possède un test
externe vérifiable.

Conserve entrée, contexte, outils,
décisions, sortie, latence et coût.
Une explication seule ne prouve
rien.

04 · DISTRIBUTION

05 · HARNESS

06 · GOUVERNANCE

La moyenne cache les
erreurs

Construire autour du
modèle

Limiter avant
d'autonomiser

Répète les scénarios, perturbe
les entrées et regarde la
fréquence ainsi que la gravité des
échecs.

État, permissions, retries,
checkpoints et reprise
déterministe font la fiabilité
perçue.

Lire par défaut, écrire sous
conditions, exécuter sur
autorisation et tout journaliser.

RÉFLEXION

Un papier donne une hypothèse. L'AI Engineer construit le test qui décide si elle mérite une place
dans le système.

GROWTHSYSTEMES / INSIGHTS

16

### Page 17

GROWTHSYSTEMES / OPERATIONAL SYSTEMS

RESSOURCES ET ARTICLES

LA LISTE COMPLÈTE.
13 ARTICLES À OUVRIR.
01

Emergent Misalignment

arXiv 2502.17424

02

The Illusion of Thinking

Apple Research

03

Biology of a Large Language Model

04

DeepSeek-R1

arXiv 2501.12948

05

Measuring Long Tasks

arXiv 2503.14499

06

Reasoning Models Don't Always Say

Anthropic Research

07

Agentic Misalignment

Anthropic Research

08

Darwin Gödel Machine

arXiv 2505.22954

09

Absolute Zero

arXiv 2505.03335

10

Persona Vectors

arXiv 2507.21509

11

Science of Agent Reliability

arXiv 2602.16666

12

Natural Language Autoencoders

13

Global Workspace in LMs

Transformer Circuits

Anthropic Research

arXiv 2607.15495

GROWTHSYSTEMES.COM

GROWTHSYSTEMES / RESSOURCES

17

### Page 18

GROWTHSYSTEMES / OPERATIONAL SYSTEMS

VIDÉOS ET CHAÎNES À VOIR

LA RECHERCHE
EN CONTEXTE.

Deux vidéos de Benoit Ferrere pour relier les papiers à des décisions d'architecture, de
test et de mise en production.

▶

20 MIN

BENOIT FERRERE · HARNESS

HARNESS ET LOOP ENGINEERING
À extraire : état, reprise, boucle bornée et preuve
externe avant d'ajouter de l'autonomie.

REGARDER SUR YOUTUBE ↗

▶

BENCHMARK

BENOIT FERRERE · ARCHITECTURE

QUATRE ARCHITECTURES IA SUR LE
MÊME CAS
À extraire : comparer la baseline, les métriques, la
latence et le coût avant de choisir la complexité.

REGARDER SUR YOUTUBE ↗

CHAÎNE

RÉFÉRENCE

PATTERN

Benoit Ferrere · YouTube

Production AI Playbook · Databricks

Multi-Agent Systems · Factory

GROWTHSYSTEMES / VIDÉOS

18

### Page 19

GROWTHSYSTEMES / OPERATIONAL SYSTEMS

LE SOCLE DÉCISIONNEL DE L'ENTREPRISE AUTONOME.

STRUCTUREZ VOTRE MÉTIER.
DÉPLOYEZ L'AGENTIQUE.

Growthsystemes conçoit des systèmes IA observables, contrôlables et reliés
à une décision métier.

DÉCOUVRIR GROWTHSYSTEMES

GROWTHSYSTEMES
growthsystemes.com

GROWTHSYSTEMES / SYSTÈMES IA

19
