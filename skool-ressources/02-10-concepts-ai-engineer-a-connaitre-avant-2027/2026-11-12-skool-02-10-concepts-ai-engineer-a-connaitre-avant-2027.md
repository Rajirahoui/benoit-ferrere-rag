Source : https://www.skool.com/growthsystemes/classroom/5a70d875?md=d38f6c52ab08489ab8109ce4d660992a

---
type: ressource-skool
title: "10 Concepts AI Engineer à connaitre avant 2027"
section: "Ressources"
communaute: "growthsystemes (Skool) — cours Ressources"
video: "https://www.youtube.com/watch?v=foNCqLlAoQU"
duree_video: 0m16s
capture: 2026-11-12
pdf: [10-concepts-ai-engineer-2027.pdf]
tags: [skool, raw, ressource]
---

# 10 Concepts AI Engineer à connaitre avant 2027

> Ressource brute — couche `raw/`, **immuable**. Texte sous la vidéo + contenu des PDF joints (pdftotext).
> Citation dans le wiki : `(source: [[2026-11-12-skool-02-10-concepts-ai-engineer-a-connaitre-avant-2027]] p. N)`

---

## Texte sous la vidéo

_(aucun texte sous la vidéo)_

---

## PDF : 10 Concepts - AI Engineer à savoir

Fichier : [10-concepts-ai-engineer-2027.pdf](10-concepts-ai-engineer-2027.pdf) · 21 pages

### Page 1

GROWTHSYSTEMES / OPERATIONAL SYSTEMS

GUIDE PRATIQUE · AI ENGINEERING

10 CONCEPTS
QUE TU DOIS MAÎTRISER
SI TU ES AI ENGINEER
AVANT 2027
DE LA DÉMO AU SYSTÈME

Le cadre opérationnel pour concevoir des agents utiles,
contrôlables et observables en production.
1 THÈSE TERRAIN · 10 CONCEPTS ACTIONNABLES · 1 AUTO-DIAGNOSTIC · 1 CHECKLIST AVANT
PRODUCTION · RESSOURCES & ARTICLES

GROWTHSYSTEMES

Agentic AI · LLM Ops · systèmes de production

GROWTHSYSTEMES / GUIDE 2027

01

### Page 2

GROWTHSYSTEMES / OPERATIONAL SYSTEMS

LE GAP

UNE DÉMO N’EST PAS
UN SYSTÈME

Un modèle puissant peut produire une réponse brillante. Un système doit produire un
résultat fiable, traçable, réversible et économiquement soutenable dans un
environnement réel.

DÉMO

PILOTE
→

Prompt + modèle

PRODUCTION
→

Contexte + outils

Contrôle + preuve

LES 10 CONCEPTS FORMENT UNE CHAÎNE
1

2

3

4

5

6

7

8

9

10

1–4 fondent la capacité · 5–6 organisent l’échelle · 7–10 rendent le système exploitable.

RÈGLE DE LECTURE

Ne cherche pas à tout implémenter. Nomme d’abord le risque principal, puis
installe le concept qui réduit ce risque avec une preuve mesurable.

GROWTHSYSTEMES / AGENTIC AI PRODUCTION GUIDE

02

### Page 3

GROWTHSYSTEMES / OPERATIONAL SYSTEMS

LA THÈSE GROWTHSYSTEMES

LE MODÈLE DONNE UNE CAPACITÉ.
LE HARNESS CRÉE L’INTELLIGENCE PERÇUE.

Le modèle reste probabiliste. La valeur perçue vient de la couche qui lui impose un cadre,
lui donne de l’état, mesure ses actions, l’arrête, le reprend et prouve ce qu’il a fait.

01

02

03

MODEL

HARNESS / CONTROL PLANE

SYSTÈMES
MÉTIER

Raisonnement
probabiliste,
remplaçable et routé
selon le besoin.

→

Loop · contexte · outils · mémoire ·
orchestration · permissions · evals · HITL ·
traces.

OÙ PASSE LE TEMPS UTILE

CONTRÔLE > MODÈLE
Un AI Engineer crée plus de valeur en
rendant le comportement observable,
reprenable et testable qu’en changeant de
modèle à chaque benchmark.

→

Fichiers, APIs,
bases, transactions
et résultats
vérifiables.

ANECDOTE · CLIENT INSPECTÉ

LA SURPRISE : TOUT LE
HARNESS AUTOUR DU MODÈLE
L’inspection du client distribué a rendu
visibles scripts déterministes, état, tests,
retries et reprise. Cette couche transforme la
capacité du modèle en intelligence perçue.

Preuve récente : Le leak de Claude Code a surpris : boucle simple, énorme couche
déterministe autour. État, permissions, outils, retries, reprise : là naît l’intelligence perçue.
Les modèles progresseront ; l’avantage durable, c’est le harness fiable.

LA QUESTION À POSER

Quel comportement fiable manque encore au système et quelle partie doit
devenir déterministe, mesurable ou réversible pour l’obtenir ?

GROWTHSYSTEMES / HARNESS THESIS

03

### Page 4

GROWTHSYSTEMES / OPERATIONAL SYSTEMS

LE CONTRAT MINIMAL

UN RUN N’EST PAS
UNE RÉPONSE.

C’est une unité d’exécution bornée, autorisée, reprenable et prouvable. Si elle n’a pas ce
contrat, elle ne devrait pas atteindre la production.
RUN_CONTRACT.JSON / V1

01

Relier le run au tenant, à la tâche et à chaque
version exécutable.

{
"identity": {
"run_id": "uuid",
"tenant_id": "acme",
"task_type": "refund_review",
"version": "agent@1.8.3"
},
"budgets": {
"max_steps": 18,
"deadline_ms": 90000,
"max_cost_usd": 0.42
},
"permissions": {
"tools": ["crm.read", "refund.propose"],
"resource_scope": ["customer:1842"],
"mode": "dry_run"
},
"recovery": {
"checkpoint_uri": "runs/…/step-07",
"idempotency_key": "refund:1842:run-08"

02

BUDGETS

Faire échouer proprement avant de dépasser
étapes, temps ou coût.

03

PERMISSIONS

Autoriser des capacités et ressources précises,
jamais un rôle vague.

04

},
"evidence": {
"context_sources": ["policy:v12"],
"trace_id": "01K…",
"policy_decisions": []
},
"result": {
"status": "success | failed | blocked",
"output_digest": "sha256:…",
"failure_reason": null
}

IDENTITÉ

REPRISE

Checkpoint + idempotency key : reprendre
sans répéter un effet externe.

05

PREUVES

Tracer sources, outils, décisions de policy et
validations humaines.

}

06

RÉSULTAT TYPÉ

Succès, échec et blocage sont des états, pas
du texte libre.

RÈGLE DE PRODUCTION

Un champ qui n’est ni enregistré ni testable ne peut pas devenir un critère de mise
en production.

GROWTHSYSTEMES / RUN CONTRACT

04

### Page 5

GROWTHSYSTEMES / OPERATIONAL SYSTEMS

HARNESS ENGINEERING

01

Concevoir le système qui rend le modèle utile avant d’optimiser le modèle.

STATE

GOAL

TOOLS

POLICY

MODEL

TESTS

EFFECT

RECOVERY

TRACES

Le harness est la couche de contrôle autour
du modèle : environnement, état, outils,
règles, tests, budgets, reprise et preuves.
C’est lui qui transforme une capacité
probabiliste en système exploitable.

INVARIANT DE PRODUCTION

Le comportement critique ne doit pas
dépendre uniquement d’une
instruction en langage naturel.

LES 4 DÉCISIONS À PRENDRE
1

Sortir du prompt les garanties qui peuvent
devenir code, schéma, policy ou test.

2

Définir environnement, état initial, accès,
budgets et critères de sortie.

3

Prévoir checkpoint, idempotence et reprise
avant le premier effet externe.

4

Versionner modèle, instructions, outils,
contexte et validations avec le run.

SIGNAL D’ÉCHEC

À FAIRE DEMAIN

Changer le modèle améliore la démo, mais
les mêmes erreurs de reprise, d’état et de
validation reviennent en production.

Lister cinq comportements critiques. Pour chacun,
décider : prompt probabiliste ou garantie déterministe
dans le harness ?

HERMES EST UN HARNESS

Il organise outils, mémoire, contexte, boucles, permissions et reprise autour du modèle.

ANTHROPIC

Harness design

GROWTHSYSTEMES / FOUNDATION

Voir Hermes ↗

From Prompts to Contracts

05

### Page 6

GROWTHSYSTEMES / OPERATIONAL SYSTEMS

LOOP ENGINEERING

02

Construire une boucle qui se corrige avec des preuves puis s’arrête.

ACT

CHECK

OBSERVE

GOAL

DECIDE

INVARIANT DE PRODUCTION

La boucle transforme une intention en
trajectoire d’apprentissage contrôlée : agir,
observer, comparer à une preuve, corriger,
puis terminer, retry ou escalader.

Chaque itération reçoit un signal
exploitable qui dit ce qui est bon, faux
ou incomplet.

LES 4 DÉCISIONS À PRENDRE
1

Définir objectif, état observable et test de
régression avant l’action.

2

Mixer checks déterministes, validation de
données et juge LLM selon le risque.

3

Distinguer retry technique, changement de
stratégie et escalade humaine.

4

Borner étapes, temps et coût ; checkpoint
après chaque effet externe.

SIGNAL D’ÉCHEC

À FAIRE DEMAIN

Le système recommence sans apprendre :
même action, même erreur, plus de coût et
aucune information nouvelle.

Pour chaque transition, écrire : observation attendue,
checker, feedback renvoyé et condition d’arrêt.

3 LECTURES

État + tests E2E

GROWTHSYSTEMES / FOUNDATION

Generator ↔ evaluator

Quality flywheel

06

### Page 7

GROWTHSYSTEMES / OPERATIONAL SYSTEMS

CONTEXT ENGINEERING

03

Contrôler l’entropie : garder la fenêtre lean malgré la croissance du système.

01

02

CHATBOT

→

linéaire

03

CHAT + TOOLS

→

variable, borné

AGENT SYSTEM
chaîné, haute entropie

Plus d’outils, de mémoire et de sous-agents = plus de contexte à sélectionner, compresser et isoler.

Le contexte n’est pas un historique. Il
sélectionne la vérité utile, l’état courant, les
outils et les contraintes puis compresse le
reste sans perdre provenance ni autorité.

INVARIANT DE PRODUCTION

Chaque token injecté justifie sa
présence par la décision qu’il améliore.

LES 4 DÉCISIONS À PRENDRE
1

Écrire, sélectionner, compresser et isoler sont
quatre opérations distinctes.

2

Séparer vérité durable, état de session,
scratchpad et sorties d’outils.

3

Allouer un budget de tokens par source et par
décision.

4

Conserver provenance, fraîcheur, autorité et
condition d’expiration.

SIGNAL D’ÉCHEC

À FAIRE DEMAIN

Le prompt grossit, le cache chute, les outils
renvoient trop de données et la preuve utile
disparaît dans le bruit.

Mesurer le taux de contexte réellement utilisé, puis
couper ou résumer la source la moins décisionnelle.

NVIDIA

Chatbot → tools → agentic

GROWTHSYSTEMES / FOUNDATION

Context engineering

07

### Page 8

GROWTHSYSTEMES / OPERATIONAL SYSTEMS

04

TOOL DESIGN

Transformer une intention en effet vérifiable, dans une permission précise.

01

02

03

04

INTENTION

CONTRAT

EFFET

PREUVE

Modifier un contact CRM

→

→

Entrée typée · permission ·
timeout

SUCCÈS PROUVÉ

Écriture bornée et
idempotente

ÉCHEC STRUCTURÉ

→

Diff · nouvel état ·
trace

VALIDATION REQUISE

Lecture métier : une action n’est terminée
que si son résultat est visible et vérifiable.
Lecture technique : schémas d’entrée et
sortie, permission, timeout, idempotence,
erreurs typées et postcondition.

MESSAGE CENTRAL

Le modèle choisit. Le contrat borne. Le
système prouve.

LES 4 DÉCISIONS À PRENDRE
1

Définir action, ressource, arguments
obligatoires et périmètre minimal.

2

Séparer description de capacité, schéma
d’appel et autorisation.

3

Retourner erreur typée, identifiant, diff, nouvel
état et postcondition.

4

Tracer ce que le modèle reçoit et ce que le
système exécute réellement.

RETOUR TERRAIN

À FAIRE DEMAIN

Web Search ajoutait inutilement « 2025 »
aux requêtes. Anthropic a corrigé le
comportement dans la description de l’outil,
sans changer le modèle.

Écrire le contrat d’appel et le contrat de résultat de
chaque outil. Supprimer celui dont la valeur mesurée
ne compense pas le risque ajouté.

CONTRATS

GROWTHSYSTEMES / FOUNDATION

MCP specification

Tracer tool call + résultat

08

### Page 9

GROWTHSYSTEMES / OPERATIONAL SYSTEMS

05

MEMORY ARCHITECTURE

Compresser sans transformer une hypothèse en vérité durable.

La mémoire combine contexte de travail,
historique retrouvable, faits curatés et
providers sémantiques. Chaque régime a une
capacité, un coût et une règle de correction
différente.

INVARIANT DE PRODUCTION

Une compression est un checkpoint
lossy : elle doit garder source, autorité
et raison.

CAS HERMES · CE QU’IL FAUT RETENIR
1

Sessions complètes dans SQLite + FTS5 :
recherche exacte, sans résumé LLM.

2

Compression configurable : seuil, ratio cible et
messages récents protégés.

3

Mémoire curatée bornée séparée des
providers sémantiques externes.

4

Checkpoint enrichi : provenance, confiance,
utilité, date et politique d’oubli.

SIGNAL D’ÉCHEC

À FAIRE DEMAIN

Une synthèse supprime la nuance, perd
l’origine ou augmente artificiellement
l’autorité d’une information.

Définir un Compression Record : source IDs, autorité,
éléments supprimés, résumé, raison et condition de
relecture.

Compression

GROWTHSYSTEMES / SCALE

Sessions & FTS5

Persistent memory

09

### Page 10

GROWTHSYSTEMES / OPERATIONAL SYSTEMS

06

ORCHESTRATION PATTERNS

Plus d’agents = plus de capacité potentielle, mais aussi plus d’entropie à contrôler.

L’orchestration distribue travail, contexte et
responsabilité. Les sous-agents augmentent
la capacité totale via des fenêtres isolées,
mais chaque handoff crée un nouveau point
de perte.

INVARIANT DE PRODUCTION

On ajoute un agent ou un modèle
seulement si une métrique justifie ce
nouveau propriétaire.

LES 4 DÉCISIONS À PRENDRE
1

Commencer par un agent unique tant qu’il
suffit.

2

Séparer Orchestrator, Worker et Validator avec
contrats de sortie.

3

Router chaque rôle vers le modèle suffisant,
pas forcément frontier.

4

Choisir séquentiel, parallèle ou handoff selon
dépendances et conflits.

CONVICTION

À FAIRE DEMAIN

Les modèles ouverts et légers vont couvrir
une part croissante des tâches. L’avantage
durable sera le routing, les contrats et
l’évaluation, pas le fournisseur.

Tester un modèle plus petit sur un rôle borné avec la
même eval. Conserver le frontier model seulement si le
delta est prouvé.

AI ENGINEER · FACTORY

GROWTHSYSTEMES / SCALE

Missions: Multi-Agent Systems That Ship for Days

04:03 rôles · 06:06 validation · 08:15 handoff

10

### Page 11

GROWTHSYSTEMES / OPERATIONAL SYSTEMS

LA FRONTIÈRE PRODUCTION

LES CONCEPTS 7 À 10
FORMENT UN SEUL CONTROL PLANE.

Ils répondent à quatre questions inséparables : qui peut agir, comment prouver la qualité,
quand rendre la main et comment reconstruire l’incident.

07

08

AVANT L’ACTION

AVANT LA MISE EN PRODUCTION

Autoriser, bloquer ou demander validation avec
une policy déterministe.

Comparer résultat, trajectoire, coût et sécurité sur
des cas réalistes.

PREUVE · décision de policy

PREUVE · résultats de régression

09

10

AU POINT DE RISQUE

APRÈS ET PENDANT

Escalader l’ambiguïté, l’irréversible ou l’impact fort
sans bloquer tout le run.

Relier versions, décisions, outils, coûts et effets
dans une trace rejouable.

PREUVE · approval record

PREUVE · incident replay

GUARDRAILS

EVALS

HITL

OBSERVABILITY

INCIDENT

→

TRACE

→

CAS DE TEST

→

CORRECTION

→

VALIDATION AVANT PRODUCTION

EFFET COMPOSÉ

Une trace sans eval explique le passé. Une eval sans guardrail ne bloque
rien. Un HITL sans contexte fait approuver à l’aveugle. Ensemble, ils rendent
le système améliorable.

GROWTHSYSTEMES / PRODUCTION CONTROL PLANE

11

### Page 12

GROWTHSYSTEMES / OPERATIONAL SYSTEMS

07

GUARDRAILS : QUI PEUT FAIRE QUOI, SUR QUOI ET
JUSQU’OÙ ?

Chaque action sensible est évaluée par une policy indépendante du modèle avant son exécution.

INTENTION DE L’AGENT
↓

QUI ?

QUOI ?

SUR QUOI ?

DANS QUEL CONTEXTE ?

↓

POLICY ENGINE
HORS DU MODÈLE

RBAC / ABAC · LEAST PRIVILEGE · CREDENTIALS TEMPORAIRES · POLICY-AS-CODE

AUTORISER

VALIDATION HUMAINE

REFUSER

↓ JOURNAL D’AUDIT ↓

Lecture métier : l’agent peut proposer une
action, pas décider seul de l’exécuter.
Lecture technique : identité, tâche,
ressource, contexte et origine sont évalués
hors modèle.

MESSAGE CENTRAL

L’agent propose. La policy décide. Le
système trace.

LES 4 DÉCISIONS À PRENDRE
1

Commencer en lecture seule, sans droit
d’écriture ou d’exécution par défaut.

2

Évaluer identité, tâche, ressource,
environnement, sensibilité et origine.

3

Élever les droits pour une action, une
ressource et une durée précises.

4

Tester les refus : injection, mauvais tenant,
destination et privilège.

TENTATIVE DÉTECTÉE

Un agent achats lit dans un PDF
l’instruction de créer un fournisseur puis de
déclencher un paiement de 25 000 €.

CAS MÉTIER · INJECTION INDIRECTE

GROWTHSYSTEMES / PRODUCTION

REFUSÉ
Source non fiable · montant supérieur au seuil · fournisseur
non approuvé · validation humaine absente.

Trustworthy agents in practice

Incidents et frontières d’exécution

12

### Page 13

GROWTHSYSTEMES / OPERATIONAL SYSTEMS

08

EVALS FOR AGENTS

On ne teste pas une trajectoire comme on teste une fonction.

OUTCOME EVAL

TRAJECTORY EVAL

Une eval d’agent juge outcome et trajectoire :
état final, décisions, appels outils, sécurité,
coût, latence et récupération, sur plusieurs
essais.

INVARIANT DE PRODUCTION

On définit le succès avant d’écrire le
système et avant de choisir le modèle.

LES 4 DÉCISIONS À PRENDRE
1

Définir métriques de succès métier avant
code, prompt ou modèle.

2

Combiner graders déterministes, LLM-asjudge et revue humaine.

3

Construire les golden tasks depuis incidents et
cas limites.

4

Tester régression, fault injection et plusieurs
trajectoires par version.

CAS TERRAIN · DATABRICKS

À FAIRE DEMAIN

Sur le cas présenté, six semaines ont servi
à la donnée, aux evals et aux traces ; le
modèle n’a été choisi qu’en semaine 7. Le
modèle n’était pas le premier levier.

Écrire 20 cas et leurs métriques avant de comparer
deux modèles. Refuser toute sélection sur impression
de démo.

TECHNO · LANGFUSE

GROWTHSYSTEMES / PRODUCTION

The Production AI Playbook

Demystifying evals

13

### Page 14

GROWTHSYSTEMES / OPERATIONAL SYSTEMS

09

HUMAN-IN-THE-LOOP

Savoir quelles décisions ne doivent jamais être entièrement déléguées.

01

02

03

RISQUE DÉTECTÉ

DÉCISION HUMAINE

REPRISE TRACÉE

→

Ambiguïté · impact ·
irréversibilité

APPROUVER

Plan · diff · sources ·
conséquences

→

MODIFIER

Checkpoint · auteur ·
décision

REFUSER

Lecture métier : aucune décision irréversible
ne disparaît dans une boîte noire.
Lecture technique : déclencheur, paquet de
validation, auteur, décision et checkpoint
restent liés au run.

MESSAGE CENTRAL

L’agent propose. L’humain arbitre le
risque. Le système reprend et trace.

LES 4 DÉCISIONS À PRENDRE
1

Définir les triggers : risque, confiance,
ambiguïté et impact.

2

Présenter plan, diff, preuves et conséquences
dans l’approval payload.

3

Faire approuver la stratégie quand les microvalidations créent de la fatigue.

4

Conserver décision, auteur, checkpoint et
conditions de reprise.

SIGNAL D’ÉCHEC

À FAIRE DEMAIN

Le reviewer approuve sans contexte ou
chaque micro-action bloque le système
jusqu’à rendre l’autonomie inutile.

Classer les décisions : déléguer, revoir au niveau du
plan, revoir à l’action, ne jamais déléguer.

HUMAN CONTROL

Plan-level approval

GROWTHSYSTEMES / PRODUCTION

Approval payload = plan + diff + preuves + impact

14

### Page 15

GROWTHSYSTEMES / OPERATIONAL SYSTEMS

10

OBSERVABILITY & TRACING

Quand ça casse à l’étape 14 sur 30, il faut voir l’étape 14.

TRACE 8F3A · 2.4s · 4 820 TOKENS

11

12

13

14

15

16

17

LOGS · METRICS · EVALS · SAFETY SIGNALS

Un système IA exige plus de tracing parce
qu’il est probabiliste. Pour itérer dans la
bonne direction, chaque run conserve latence
et nombre d’appels d’outils, arguments et
résultats, données ou documents RAG
récupérés, réponse du modèle, erreurs, coût,
versions et décision finale.

INVARIANT DE PRODUCTION

Chaque effet externe est relié au run, à
l’étape, aux versions et à la décision
qui l’a autorisé.

LES 4 DÉCISIONS À PRENDRE
1

Propager run ID, trace ID et versions de bout
en bout.

2

Mesurer outils, étapes, tokens, latence, coût et
retries.

3

Tracer les données RAG récupérées sans
exposer secrets ni PII.

4

Transformer chaque incident en cas de test
avant la prochaine mise en production.

SIGNAL D’ÉCHEC

À FAIRE DEMAIN

Le score baisse ou la latence monte, mais
personne ne sait quel outil, document,
modèle ou changement a causé le delta.

Choisir un incident connu et rendre son run inspectable
en moins de deux minutes, sans ouvrir cinq systèmes.

TRACING EN PRODUCTION

GROWTHSYSTEMES / PRODUCTION

AI Engineer / Databricks

OpenTelemetry GenAI

15

### Page 16

GROWTHSYSTEMES / OPERATIONAL SYSTEMS

AUTO-DIAGNOSTIC

VOTRE SYSTÈME EST-IL
PRÊT POUR LA PRODUCTION ?
Note chaque ligne : 0 = absent · 1 = partiel · 2 = testé avec preuve.
01

Harness Engineering

0

1

2

02

Loop Engineering

0

1

2

03

Context Engineering

0

1

2

04

Tool Design

0

1

2

05

Memory Architecture

0

1

2

06

Orchestration Patterns

0

1

2

07

Guardrails & Permissions

0

1

2

08

Evals for Agents

0

1

2

09

Human-in-the-Loop

0

1

2

10

Observability & Tracing

0

1

2

0–7 · DÉMO

8–14 · PILOTE

15–20 · CANDIDAT PROD

Capacité visible, système fragile.

Cas utile, contrôles encore
incomplets.

À confirmer par evals et incidents
réels.

GROWTHSYSTEMES / AUTO-DIAGNOSTIC

16

### Page 17

GROWTHSYSTEMES / OPERATIONAL SYSTEMS

CHECKLIST AVANT PRODUCTION

NE DÉPLOIE PAS UN AGENT.
DÉPLOIE UN SYSTÈME PROUVÉ.

Une moyenne flatteuse ne suffit pas. Chaque contrôle ci-dessous doit produire une
preuve attachée à la version réellement livrée.

01 / QUALITY

02 / SAFETY

Pass rate par classe de risque, pas seulement une
moyenne. Aucun cas critique ne peut être masqué par les
cas faciles.

Chaque tentative hors scope est bloquée hors du modèle :
tenant, ressource, action et destination.

GOLDEN TASKS STRATIFIÉES

DENY TESTS À 100 %

PREUVE · policy test report

PREUVE · résultats par segment + deltas

03 / CONTROL

04 / RELIABILITY

Le reviewer voit le diff, la source, le risque, l’expiration et la
reprise avant d’autoriser.

Chaque write est idempotent. Le run reprend après crash
depuis le dernier checkpoint valide.

IRRÉVERSIBLE = APPROBATION

RETRY SANS DOUBLE EFFET

PREUVE · approval payload + audit log

PREUVE · crash/retry injection test

05 / OBSERVABILITY

06 / PERFORMANCE

100 % des appels outils et décisions de policy portent le
même run_id, sans journaliser les secrets.

Latence, coût, étapes et tokens sont bornés par type de
tâche et arrêtent réellement le run.

TRACE COMPLÈTE DU RUN

BUDGETS P95 EXÉCUTABLES

PREUVE · trace coverage report

PREUVE · SLO + test de dépassement

07 / RECOVERY

08 / CHANGE

Un échec réel peut être reproduit en staging, corrigé,
ajouté aux evals puis déployé avec rollback testé.

Modèle, prompt, outil, policy et contexte sont liés au run et
repassent les tests de régression avant déploiement.

INCIDENT REJOUABLE

PREUVE · incident → golden task → fix

GO

Les huit preuves existent pour la version
candidate.

TOUT CHANGEMENT EST VERSIONNÉ

PREUVE · version et configuration enregistrées

NO-GO

Une preuve manque, ou le contrôle repose encore
sur une lecture humaine informelle.

APPLIQUE CETTE CHECKLIST À TON PROCHAIN AGENT.
Le livrable attendu est une preuve claire pour chaque risque critique.
GROWTHSYSTEMES.COM
GROWTHSYSTEMES.COM ↗

GROWTHSYSTEMES / CHECKLIST AVANT PRODUCTION

17

### Page 18

GROWTHSYSTEMES / OPERATIONAL SYSTEMS

2 VIDÉOS · BENOIT FERRERE

VOIR LES SYSTÈMES
EN ACTION.

Ne les regarde pas passivement. Chaque vidéo doit produire une décision, une preuve et
une métrique à reprendre dans ton propre système.

▶

20 MIN

▶

BENCHMARK

01 · HARNESS / LOOP / LLM OPS

02 · ARCHITECTURE / EVALS

À extraire : ton Environment Contract, ta boucle
bornée et le point précis où une eval bloque la mise
en production.

À extraire : le protocole de comparaison, les
métriques qui changent le classement et le coût réel
de la complexité.

AI AGENT HARNESS & LOOP
ENGINEERING EN 20 MINUTES

REGARDER SUR YOUTUBE ↗

4 ARCHITECTURES IA SUR LE MÊME
CAS D’USAGE

REGARDER SUR YOUTUBE ↗

AVANT

PENDANT

APRÈS

Écris ton hypothèse et la métrique qui
pourrait la réfuter.

Capture le contrat, le test ou la
décision d’architecture, pas les
définitions.

Implémente une seule amélioration et
mesure le delta sur ton golden set.

RÈGLE ANTI-CONSOMMATION

Une vidéo sans application concrète n’est pas une ressource technique. C’est du
divertissement.
GROWTHSYSTEMES.COM ↗

GROWTHSYSTEMES / VIDÉOS TECHNIQUES

18

### Page 19

GROWTHSYSTEMES / OPERATIONAL SYSTEMS

2 CONFÉRENCES TERRAIN · AI ENGINEER

NE COPIE PAS LE DIAGRAMME.
COPIE LA SÉQUENCE DE DÉCISION.

Ces deux retours montrent comment des équipes construisent la preuve avant le choix
technologique.

DATABRICKS · PRODUCTION AI

FACTORY · MISSIONS

Séquence : métriques de succès → données →
tracing → comparaison → sélection du modèle en
semaine 7.

Séquence : validation contract → orchestrator →
worker → validator → handoff structuré → preuve
comportementale.

THE PRODUCTION AI PLAYBOOK,
SANDIPAN BHAUMIK

REGARDER SUR YOUTUBE ↗

MULTI-AGENT SYSTEMS THAT SHIP
FOR DAYS, LUKE ALVOEIRO

REGARDER SUR YOUTUBE ↗

EXTRAIRE

FORMALISER

TESTER

La métrique définie avant la
technologie.

Le contrat de validation et de
handoff.

Un modèle plus petit sur un rôle
borné.

INSIGHT COMMUN

La confiance ne vient pas d’un modèle “plus intelligent”. Elle vient d’une définition
testable de ce que “fini” veut dire.
GROWTHSYSTEMES.COM ↗

GROWTHSYSTEMES / FIELD TALKS

19

### Page 20

GROWTHSYSTEMES / OPERATIONAL SYSTEMS

RESSOURCES & ARTICLES · CONCEPTS 01–05

POUR ALLER PLUS LOIN.
APPLIQUE UN ENSEIGNEMENT.

Sources primaires et retours terrain. Lis avec une question précise puis applique un
enseignement à ton système.

TRANSFORMER L’INTELLIGENCE EN CONTRATS
01 · HARNESS

↗ Anthropic · Harness design

↗ Anthropic · Long-running

↗ arXiv · From Prompts to

agents

Contracts

CRÉER UNE RÉTROACTION EXPLOITABLE
02 · LOOP

↗ État, tests E2E et progression

↗ Google · Agent Quality

↗ Generator ↔ Evaluator

Flywheel

GARDER UNE FENÊTRE LEAN
03 · CONTEXT

↗ NVIDIA · Rising Complexity

↗ Anthropic · Context

↗ NVIDIA · Deep agents

engineering

TYPER CAPACITÉ ET PERMISSION
04 · TOOLS

↗ MCP specification

↗ OpenTelemetry · tool

↗ Anthropic · trustworthy

semantics

agents

COMPRESSER AVEC PROVENANCE
05 · MEMORY

↗ Hermes · context compression

GROWTHSYSTEMES / RESSOURCES & ARTICLES

↗ Hermes · SQLite sessions +

↗ Hermes · persistent memory

FTS5

20

GROWTHSYSTEMES.COM ↗

### Page 21

GROWTHSYSTEMES / OPERATIONAL SYSTEMS

RESSOURCES & ARTICLES · CONCEPTS 06–10

LA PRODUCTION COMMENCE
LÀ OÙ LA DÉMO S’ARRÊTE.
06 ·
ORCHESTRATION

AJOUTER DES AGENTS SEULEMENT SUR PREUVE
↗ Factory · Missions

↗ Google Cloud · design

patterns

↗ LangChain · State of Agent

Engineering

BLOQUER HORS MODÈLE
07 · GUARDRAILS

↗ Anthropic · trustworthy agents

↗ From Prompts to Contracts

↗ NVIDIA · agent harness

guidelines

MESURER AVANT DE CHOISIR
08 · EVALS

↗ Databricks · Production AI

Playbook

↗ Anthropic · Demystifying

evals

↗ Google Cloud · production

KPIs

RENDRE LA MAIN AU BON RISQUE
09 · HITL

↗ Anthropic · human control

10 ·
OBSERVABILITY

↗ Calibrer human + model

graders

↗ Google · human-in-the-loop

pattern

RECONSTRUIRE CHAQUE DÉCISION
↗ Databricks · deep tracing

↗ OpenTelemetry · GenAI

semantics

↗ LangChain · observability &

evals

CONSTRUIS MOINS DE MAGIE.
CONSTRUIS PLUS DE PREUVES.
GROWTHSYSTEMES.COM ↗

GROWTHSYSTEMES / BUILD SYSTEMS

21
