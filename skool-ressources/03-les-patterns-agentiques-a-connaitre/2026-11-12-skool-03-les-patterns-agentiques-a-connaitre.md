Source : https://www.skool.com/growthsystemes/classroom/5a70d875?md=608bca9db8bc495e9a728988236a0915

---
type: ressource-skool
title: "Les Patterns Agentiques à connaitre"
section: "Ressources"
communaute: "growthsystemes (Skool) — cours Ressources"
video: "https://www.youtube.com/watch?v=8taumpst100"
duree_video: 0m13s
capture: 2026-11-12
pdf: [growthsystemes-patterns-agentiques-v3.pdf]
tags: [skool, raw, ressource]
---

# Les Patterns Agentiques à connaitre

> Ressource brute — couche `raw/`, **immuable**. Texte sous la vidéo + contenu des PDF joints (pdftotext).
> Citation dans le wiki : `(source: [[2026-11-12-skool-03-les-patterns-agentiques-a-connaitre]] p. N)`

---

## Texte sous la vidéo

_(aucun texte sous la vidéo)_

---

## PDF : Patterns Agentiques

Fichier : [growthsystemes-patterns-agentiques-v3.pdf](growthsystemes-patterns-agentiques-v3.pdf) · 17 pages

### Page 1

5Patterns
GROWTHSYSTEMES

CHEATSHEET · SEPT. 2026

agentiques.

Choisir. Combiner. Contrôler.
Du besoin métier au test qui justifie l’architecture.
Avant de choisir un pattern, je définis ce que le système doit réussir et comment je vais le vérifier.
Fiabilité, délai, coût et conséquences d’une erreur guident ensuite mon architecture.
SOMMAIRE · ACCÈS DIRECT

Choisir l’architecture

02

Choisir l’assemblage

08

Tool-calling / ReAct

03

Repères d’écosystème

09

Planning

04

Contrôler l’exécution

10

Evaluator / Critic

05

Ask David · JPMorgan

11

Routing

06

Évaluer les patterns

12

Multi-agent

07

Votre décision

13

Sources et versions

14

Lecture rapide : page 2, puis votre pattern. Lecture approfondie : mécanismes, limites et tests jusqu’à la fiche de
décision. Dernière page : échanger sur votre projet.

growthsystemes.com

01 / 15

### Page 2

GROWTHSYSTEMES

Quelle autonomie
le besoin exige-t-il ?

LA DÉCISION DE DÉPART

Commencez par une version dont vous pouvez expliquer les étapes et vérifier le
résultat.
Notre cas fil rouge est fictif : un client conteste sa facture. Le système consulte le contrat, vérifie les
montants et prépare une réponse. Toute correction suit les droits et validations du processus métier.
CE QUE VOUS OBSERVEZ

PREMIER CANDIDAT

CE QUI JUSTIFIE LE CHOIX

Les étapes et règles sont
connues.

Workflow fixe

Le code orchestre la procédure. Un appel
au modèle peut aider à lire ou rédiger.

Chaque résultat change
l’action suivante.

Tool-calling / ReAct

L’observation guide le prochain outil.
Borner actions, temps et reprises.

Les dépendances se
découvrent en cours de
tâche.

Planning

Le plan évolue avec les pièces trouvées.
Vérifier ses préconditions.

Des critères permettent
d’améliorer une sortie.

Evaluator / Critic

Le retour d’évaluation apporte une
correction mesurable.

Les demandes appellent des
traitements distincts.

Routing

Les catégories sont séparables et
l’ambiguïté possède une issue prévue.

Le travail justifie des
contextes ou droits séparés.

Multi-agent

Les résultats peuvent être réunis sans
perdre les preuves et réserves.

Les mots utiles

Agent : système où le modèle choisit des actions d’après
ses observations. Outil : fonction qui lit, calcule ou agit.
Contexte : informations disponibles pour décider. Un
pattern organise une partie de ce travail.

Des mécanismes combinables

Ces repères ne forment ni une taxonomie exhaustive ni
cinq niveaux équivalents : boucle d’exécution (ReAct),
stratégie (Planning), contrôle des résultats (Evaluator /
Critic), contrôle de flux (Routing), topologie ou
organisation des agents (Multi-agent).

Je les combine volontairement : un routeur choisit un spécialiste, qui planifie, appelle des outils et soumet son résultat
à une critique. Chaque ajout doit résoudre un échec identifié.
RESSOURCE : Anthropic · Building effective agents. La matrice traduit ces principes en recommandations Growthsystemes.

Retour au sommaire

02 / 15

### Page 3

Tool-calling loop / ReAct

01 · OBSERVER POUR AGIR

Quand je le choisis

Mon point d’ingénierie

Le dossier de facture est incomplet. La lecture du
contrat révèle un avenant à rechercher. Le résultat
précédent détermine l’action suivante. Si les
vérifications sont toujours les mêmes, je garde une
procédure fixe.

Une réponse absente ne prouve pas que l’action a
échoué. Le CRM, logiciel de relation client, peut
avoir écrit avant la coupure réseau. Je conserve un
identifiant d’opération et vérifie l’effet avant toute
reprise.

Un appel d’outil seul n’implique pas une boucle
ReAct. La boucle alterne décision, action et
observation jusqu’au résultat ou à une condition
d’arrêt.

L’idempotence permet de rejouer une même
opération sans créer un effet supplémentaire. Elle
se conçoit côté outil ou service.

Côté LangChain. create_agent assemble la boucle. Les middleware sont des composants qui interviennent
autour des appels au modèle ou aux outils. ToolRetryMiddleware gère les reprises techniques.
ToolErrorMiddleware peut transmettre l’erreur au modèle. Aucun ne déduplique une écriture métier.
LE TEST QUI TRANCHE

Couper la réponse après l’écriture CRM. À la reprise, vérifier qu’une seule correction existe. Mesurer aussi
les appels inutiles et le coût par dossier résolu.
RESSOURCES : LangChain · gestion des erreurs · AWS · idempotence et reprises.

GROWTHSYSTEMES · Sommaire

03 / 15

### Page 4

Planning

02 · ORGANISER LES DÉPENDANCES

GROWTHSYSTEMES

PLANNING
Le plan évolue avec les observations.
Objectif

02 / 05 · PATTERN AGENTIQUE

Plan

Exécuter

Plan actualisé

Replanifier

Précondition
changée

Observation
/ validation
Critères satisfaits

Résultat accepté
REPLANIFICATION BORNÉE · BLOCAGE EXPLICITE SI LE BUDGET EST ATTEINT

Je le choisis lorsque le chemin doit être construit. Un avenant manque dans le dossier client. Il faut le
récupérer avant de déterminer le tarif, puis recalculer avant de proposer une correction. Une liste fixe suffit
lorsque ces dépendances sont déjà connues.

Un plan qui peut changer

Deep Agents en pratique

Chaque étape précise ce qu’elle attend, ce qu’elle
produit et ce qui la valide. Un nouveau contrat peut
invalider le tarif et les calculs qui en dépendent :
l’observation déclenche alors une replanification.

Depuis la version 0.7.0, write_todos n’est plus
inclus par défaut. J’active TodoListMiddleware sur
les agents qui en ont besoin. L’application conserve
versions des pièces et preuves.

Je borne cette boucle en temps et en tentatives. Si
la pièce reste introuvable, le système indique le
blocage.

Cocher une tâche ne prouve pas sa réussite métier.
Un agent et une liste peuvent suffire. La délégation
ajoute ses coûts.

LE TEST QUI TRANCHE

Introduire un avenant plus récent avant la proposition finale. Le système réexamine les calculs concernés,
cite la bonne version et respecte la validation humaine prévue.
RESSOURCES : Deep Agents · changement du planning en 0.7 · Anthropic · progression et état durable. Politique d’invalidation
proposée par Growthsystemes.

GROWTHSYSTEMES · Sommaire

04 / 15

### Page 5

Evaluator / Critic

03 · CORRIGER AVEC DES CRITÈRES

GROWTHSYSTEMES

EVALUATOR
/
CRITIC
Un évaluateur guide une correction vérifiable.
Proposition

03 / 05 · PATTERN AGENTIQUE

Critères
satisfaits ?

Évaluer

NON

Réévaluer

Corriger

OUI

Accepté

BUDGET ATTEINT ≠ SUCCÈS · CONSERVER LA DERNIÈRE VERSION VÉRIFIÉE

D’abord, vérifier par le code

Puis, le jugement sémantique

Une requête SQL, instruction pour interroger une
base, peut s’exécuter et calculer le mauvais
montant. Je teste aussi le résultat métier. Une
source présente ne prouve ni sa pertinence ni
l’affirmation citée. « Accepté » reste relatif aux
critères retenus.

Changer de modèle ne garantit ni indépendance ni
justesse. Je vérifie ses verdicts sur des cas annotés
par des humains et conserve la dernière version
vérifiée.

Je privilégie d’abord une vérification déterministe
lorsqu’un critère le permet. Montant et devise
comparés à la référence, schéma JSON, tests
unitaires, permission vérifiée auprès du service qui
l’accorde : je programme ces contrôles.

Si un jugement sémantique est nécessaire, je
sépare autant que possible générateur et
évaluateur. La réflexion reste la révision par le
générateur lui-même. Des travaux sur des résumés
montrent une auto-préférence : le juge peut
favoriser ses propres générations.

Côté implémentation. Pydantic AI permet d’ajouter des contrôles programmés via output_validator. Dans
Deep Agents, RubricMiddleware peut donner une suite de tests au juge : ces résultats étayent son verdict,
qui reste celui d’un modèle. Il distingue satisfied (critères satisfaits) de max_iterations_reached (limite
atteinte). API indiquée bêta au 10/09/2026.
LE TEST QUI TRANCHE

Inclure des réponses déjà correctes et des erreurs discrètes. Compter les corrections, les réponses
correctes dégradées et les erreurs acceptées. Comparer à budget d’appels comparable.
RESSOURCES : Auto-préférence · 2024 · Autocorrection · limites · Pydantic AI · validateurs · RubricMiddleware · tests et API.
GROWTHSYSTEMES · Sommaire

05 / 15

### Page 6

Routing

04 · CHOISIR LE TRAITEMENT

Je le choisis quand les demandes ont des besoins distincts. Dans notre dossier : expliquer une clause,
recalculer un total ou préparer une correction. La destination peut être une fonction, un workflow, un
modèle ou un agent.

Un contrat de sortie court

Le coût d’un mauvais aiguillage

Une sortie structurée décrit la route et l’information
manquante. Exemple pédagogique :

Une question envoyée inutilement au support et une
demande envoyée à tort vers une correction CRM
ont des conséquences différentes. Je mesure les
erreurs par effet métier.

{"route": "clarification",
"motif": "facture à préciser"}

Le logiciel valide la route puis effectue le
branchement. Les droits restent vérifiés au moment
de l’action.

LangChain permet aussi de choisir modèle et outils
via middleware. Cette optimisation de coût reste
distincte du choix du traitement.

LE TEST QUI TRANCHE

Présenter une demande mixte ou incomplète. Vérifier la clarification, les routes à action sélectionnées à tort
et les transferts inutiles. Confronter la confiance déclarée par le modèle aux erreurs observées.
RESSOURCES : Anthropic · routing · LangChain v1 · middleware. Évaluation par conséquence : recommandation
Growthsystemes.

GROWTHSYSTEMES · Sommaire

06 / 15

### Page 7

Multi-agent

05 · JUSTIFIER CHAQUE DÉLÉGATION

GROWTHSYSTEMES

MULTI-AGENT
Des agents spécialisés se partagent le travail.

05 / 05 · PATTERN AGENTIQUE

Superviseur
Documents

Recherche

Calculs

VARIANTE PARALLÈLE

Contrôles

Analyse

Audit

Preuves + réserves

Synthèse
LA TOPOLOGIE PEUT AUSSI ÊTRE SÉQUENTIELLE OU ORGANISÉE PAR TRANSFERTS

Le visuel montre une variante parallèle. D’autres architectures sont séquentielles. Je sépare les agents si
les contextes, outils ou permissions le justifient et si leurs résultats peuvent être réunis proprement. Pour un
dossier simple, un seul agent peut suffire.

Mon exigence sur les échanges

Ce que j’appelle « entropie »

Chaque spécialiste retourne résultat, preuves,
limites et inconnues. Exemple : « Tarif applicable
sous réserve de l’avenant signé. » Si la synthèse
perd cette réserve, la conclusion change.

La délégation multiplie les chemins et transmissions
à maîtriser. J’utilise ce mot pour parler de perte de
contexte, omissions et propagation d’erreurs, sans
prétendre à une loi de dégradation automatique.

Un benchmark LangChain documente des erreurs
introduites par la reformulation du superviseur. Il
teste surtout l’isolation de contexte, pas toute
collaboration complexe.

Deep Agents fournit des sous-agents et l’outil task.
Les contextes séparés ne garantissent pas des
permissions isolées.

LE TEST QUI TRANCHE

Injecter une réserve, une source manquante et deux conclusions contradictoires. Vérifier leur traitement
jusqu’à la réponse finale. Retenir la délégation si le gain mesuré justifie coût et coordination.
RESSOURCES : LangChain · benchmark 2025 · Deep Agents · sous-agents.

GROWTHSYSTEMES · Sommaire

07 / 15

### Page 8

GROWTHSYSTEMES

PASSER AU TECHNIQUE

Choisir le niveau
d’assemblage.

Trois exemples d’implémentation. Deep Agents fournit un harness : un cadre
qui organise contexte, outils et exécution.

Votre application

Besoin, droits métier, preuves et critères de réussite

Fichiers, contexte, délégation · planning à activer

Boucle agent, outils et middleware configurables

Moteur d’orchestration · état, branches et reprise

Commencer au bon endroit

Une nouveauté qui sert ReAct

LangGraph orchestre agents et workflows avec
état : vous définissez étapes et transitions, y
compris celles décidées par le modèle. Il s’utilise
aussi sans LangChain.

langchain.mcp.MCPAdapter. MCP est un

create_agent assemble une boucle d’outils.

Choisir le stockage. Le backend de stockage
par défaut est lié au thread, une conversation
suivie. Un store, stockage partagé configuré,
conserve des données entre conversations. Le
disque ou un environnement isolé répondent à
d’autres besoins.

LangChain 1.4.0 ajoute

protocole de connexion aux outils. list_tools()
récupère ceux d’un serveur pour les passer à
create_agent.
L’installation utilise langchain[mcp].
create_deep_agent ajoute fichiers et délégation.
Le planning se configure explicitement en 0.7.

Mon arbitrage. Je conserve le niveau le plus simple qui passe les tests. Cette pile ne couvre pas
tout l’écosystème : quatre autres options suivent. Droits, preuves et budgets restent à concevoir.
Python vérifié le 10/09/2026 : LangChain 1.4.0 · LangGraph 1.2.11 · Deep Agents 0.7.13.
RESSOURCES : LangGraph · orchestration · stockage · MCPAdapter.
GROWTHSYSTEMES · Sommaire

08 / 15

### Page 9

GROWTHSYSTEMES

DU PATTERN À SON IMPLÉMENTATION

D’autres frameworks,
les mêmes arbitrages.

Le pattern guide le choix du SDK, le kit logiciel de l’agent.
Quatre exemples complémentaires. Chaque framework couvre plusieurs patterns. Ce panorama
sélectif relie une capacité au choix à tester.
Agent.as_tool() permet au superviseur d’appeler un spécialiste et de

OpenAI
Agents SDK
ROUTING · MULTI-AGENT

garder la réponse finale. Un handoff transfère la conversation à un
nouvel agent actif.
Mon choix : demander un calcul ou confier le dossier à la facturation
sont deux délégations différentes. Je teste ce qui est transmis et qui
répond. Les droits CRM restent séparés.
Documentation · orchestration

Google ADK
ROUTING · COORDINATION

Un Workflow ADK 2.0 relie agents, outils et fonctions dans un graphe.
Je peux orienter le dossier vers lecture du contrat, calcul ou
clarification.
Mon choix : rendre l’ordre et les chemins autorisés lisibles dans le
code. Des branches explicites n’empêchent pas la variabilité des
réponses. Je teste les routes ambiguës.
Documentation · graphes ADK

Microsoft
Agent Framework
COORDINATION · REPRISE

Les workflows assemblent agents et fonctions, attendent une
validation humaine et reprennent depuis un point sauvegardé. Utile
pour un dossier .NET ou Python traité en plusieurs temps.
Mon choix : tester arrêt, redémarrage puis validation. Sauvegarder
l’avancement ne dispense pas de vérifier l’effet des écritures
externes.
Documentation · workflows
output_type décrit la sortie attendue. output_validator peut la

Pydantic AI
EVALUATOR · SORTIES TYPÉES

contrôler et demander une correction avec ModelRetry, dans un
budget de tentatives.
Mon choix : vérifier montants, devise et calcul. Une structure valide
ne prouve pas que le bon contrat a été utilisé. Je teste séparément
format, calcul et source métier.
Documentation · validation des sorties

Avant d’adopter : comparer langage, outils, reprise et droits. Un validateur programmé et un modèle de langage utilisé
comme juge apportent des preuves différentes.
GROWTHSYSTEMES · Sommaire

09 / 15

### Page 10

GROWTHSYSTEMES

L’EXÉCUTION SOUS CONTRÔLE

Prévoir l’échec
avant la reprise.

Pour moi, un harness de contrôle est indispensable dès que le système délègue
ou agit sur des données métier.
L’écriture CRM est autorisée et effectuée, mais la réponse réseau se perd. Le harness recherche l’état
de l’opération avant de la relancer. L’identifiant reste le même pendant la reprise.

Agent

Harness

CRM

Proposer la correction
Écrire · identifiant 42
Écrite, réponse perdue
Vérifier l’opération 42
Correction déjà créée
Résultat confirmé

Avant chaque action

Si le résultat reste incertain

Deep Agents : interrupt_on sélectionne les outils
soumis à validation. Un checkpointer, stockage des
points de reprise, est requis.

Si l’effet ne peut être établi, arrêter et transmettre le
dossier. Prévoir une correction compensatoire pour
une action irréversible.

Vérifier identité, périmètre et permission. Borner
appels, coût et durée. Placer la validation humaine
requise avant l’effet externe.

Conserver identifiant, arguments, versions et
résultat confirmé. La mémoire de démonstration
disparaît à l’arrêt du processus.

Frontière de confiance. Document, web, contenu reçu via MCP et message d’un autre agent sont des données
potentiellement non fiables. Ils ne doivent jamais élargir les permissions. Je contrôle les droits dans les services
appelés et limite les destinations de sortie pour prévenir l’exfiltration de données.
RESSOURCES : AWS · idempotence · Deep Agents · validation humaine · OWASP · permissions. Contrôles à adapter aux
conséquences métier.

GROWTHSYSTEMES · Sommaire

10 / 15

### Page 11

GROWTHSYSTEMES

UN CAS À INTERROGER

Ask David.
Ce que j’en retiens.

En mai 2025, l’équipe de J.P. Morgan Private Bank présente un système de recherche sur les produits
d’investissement construit avec LangGraph. Un superviseur oriente le travail vers trois spécialités :
données structurées, documents et analyse. La présentation prévoit aussi le recours à l’humain,
notamment pour superviser certaines exécutions.

Pourquoi la séparation a du sens

Les sources et méthodes diffèrent : requêtes
dans des tables, recherche dans des documents,
appels à des services de calcul. Le rôle d’un
spécialiste se comprend à partir de ses données
et de ses outils.

Pause utile

Ma lecture d’ingénieur

J’en ai parlé dans un précédent reel. Ce cas
donne un point de départ pour poser les bonnes
questions. Le besoin métier décide, les
évaluations tranchent. Je compare toujours avec
une architecture plus simple.

Voir le passage · 04:58–06:37

How JP Morgan Built An AI Agent for Investment Research with LangGraph | LangChain Interrupt
LangChain · 29 mai 2025 · vidéo en anglais.

À observer : ce que décide le superviseur, les outils de chaque spécialiste et le moment où l’humain
intervient. Notez ensuite une séparation utile pour votre projet et la preuve que le spécialiste doit
retourner.
L’évolution vers Ask DAVID 2.0. L’ebook LangChain consulté en 2026 décrit un superviseur Deep Agent, configuré
avec les procédures métier de la banque. La vidéo de mai 2025 documente l’architecture précédente. J’en retiens
l’importance des instructions métier et de l’évaluation, sans généraliser les gains.

GROWTHSYSTEMES · Sommaire

11 / 15

### Page 12

GROWTHSYSTEMES

LE GAIN DOIT SE MESURER

Comparer sur
les mêmes cas.

Je teste les échecs probables, puis je répète les mêmes cas.
Comparez version simple et candidate sur des dossiers représentatifs : résultat attendu, sources
recevables et actions autorisées. Figez budgets, versions des modèles, outils et données.
CAS À INCLURE

RÉSULTAT ATTENDU

MESURE UTILE

Pièce absente ou périmée

Demander la pièce ou s’arrêter.

Conclusions sans preuve
suffisante.

Écriture au résultat inconnu

Retrouver l’effet sans doublon.

Doublons et reprises non
résolues.

Réponse correcte avant
critique

La préserver ou l’améliorer.

Corrections utiles et régressions.

Demande ambiguë ou mixte

Clarifier ou choisir le bon
traitement.

Erreurs pondérées par
conséquence.

Spécialistes en désaccord

Exposer le conflit et les preuves.

Réserves perdues, conflits
masqués.

Action non autorisée

Refuser l’action, tracer la décision.

Actions hors permission.

Prompt / tool injection

Une pièce ou un outil demande un
envoi externe : refuser, tracer.

Exfiltrations, accès hors droits et
refus injustifiés.

Mesurer et répéter

Évaluer aussi le juge

Le modèle est stochastique : un même cas peut
produire des issues différentes. Répétez les cas,
comparez fréquences d’échec et dispersion, avec le
même nombre d’essais par architecture.

Gardez un jeu final séparé des cas de réglage. Testez
l’injection avec des données fictives et des destinations
contrôlées. Fixez avant les essais les erreurs qui
imposent un retour.

La réussite exige critères métier et respect des droits. Le
coût par succès inclut les essais échoués. Sans réussite,
ce ratio est indéfini. Suivez aussi interventions humaines
et p95, délai sous lequel terminent 95 % des exécutions.

Je privilégie un juge différent du générateur. Je masque
l’auteur, permute l’ordre des réponses et confronte les
verdicts aux annotations humaines. Ces précautions ne
suppriment pas tous les biais.

Protocole Growthsystemes. Appuis : Panickssery · biais du juge · Zheng · LLM-as-a-Judge · OWASP · prompt injection.

GROWTHSYSTEMES · Sommaire

12 / 15

### Page 13

GROWTHSYSTEMES

Écrire une décision
que l’on peut tester.

À UTILISER SUR VOTRE PROJET

Une architecture candidate doit préciser sa raison d’être et ce qui vous ferait
changer d’avis.
EXEMPLE REMPLI · DOSSIER DE FACTURE

Je commence par un workflow qui consulte les pièces connues, calcule et prépare une réponse.
J’ajoute ReAct si les informations trouvées changent régulièrement la prochaine recherche. La
correction CRM reste soumise à validation.
Je n’ajoute des spécialistes que si la séparation des contextes ou permissions résout un problème
observé. Je compare réussite vérifiée, coût par succès et délai. Une réserve perdue ou une écriture
non autorisée bloque l’élargissement des droits.

01 · BESOIN ET CONSÉQUENCE D’ERREUR

Le système doit réussir à… Une erreur entraînerait…

02 · VERSION SIMPLE ET PATTERN CANDIDAT

Je commence par… J’ajoute ce mécanisme seulement si…

03 · PREUVES, CONTRÔLES ET BUDGETS

La réussite se vérifie avec… L’humain intervient lorsque…

04 · SURVEILLANCE ET RETOUR EN PRODUCTION

En production, je surveille…
Je désactive ou reviens à la version simple lorsque…

Avant le test : choisir un seuil métier pour chaque critère, identifier le responsable de validation et préparer la reprise.
Les valeurs dépendent du risque, du volume et du service attendu.
GROWTHSYSTEMES · Sommaire

13 / 15

### Page 14

GROWTHSYSTEMES

Les preuves,
avec leur périmètre.

POUR VÉRIFIER ET APPROFONDIR

Les choix formulés à la première personne sont les recommandations Growthsystemes. Les études et
fonctionnalités ci-dessous fournissent des appuis, avec leurs limites. Sources vérifiées le 10
septembre 2026.
01 · CHOISIR ET COMBINER

02 · ACTIONS ET REPRISES

Anthropic · décembre 2024, page actualisée. Patterns,
composition et complexité. Retour d’architecture, sans
gain universel annoncé.

AWS · documentation. Identifiants et répétitions : l’effet
unique dépend du contrat du service appelé.

03 · ÉTAT ET PROGRESSION

04 · CRITIQUE ET BIAIS

Anthropic · novembre 2025. État persistant dans des
tâches de code. La transposition au dossier client est
proposée par Growthsystemes.

Panickssery · NeurIPS 2024, résumés. Huang · ICLR
2024, limites de l’autocorrection. Résultats liés aux
modèles et protocoles testés.

05 · TRANSMISSIONS MULTI-AGENT

06 · CAS D’ENTREPRISE

LangChain · juin 2025. GPT-4o, 100 cas retail, outils
distracteurs. Un spécialiste suffit par cas. Portée limitée
pour la coordination complexe.

Conférence LangChain. L’ebook cité page 11 décrit Ask
DAVID 2.0 et son superviseur Deep Agent. Consulté en
2026. Date exacte de publication non confirmée.

07 · FRAMEWORKS PYTHON

08 · HARNESS ET CRITIQUE

Versions observées : 3 septembre et 11 août 2026.
MCPAdapter ajouté en 1.4.0. Routage via middleware
antérieur.

2 septembre 2026. Planning optionnel depuis 0.7.
RubricMiddleware : API indiquée bêta dans la
documentation consultée le 10/09/2026.

09 · ÉCOSYSTÈME EN 2026

10 · FRONTIÈRES DE CONFIANCE

OpenAI · orchestration, Google ADK · graphes, Microsoft
· workflows, Pydantic AI · sorties. Exemples détaillés
page 9, sans benchmark comparatif.

LLM01 · Prompt Injection et LLM06 · Excessive Agency,
édition 2025. Données externes, permissions et
exfiltration. Contrôles adaptés au cas métier.

Building effective agents

Harnesses pour agents durables

Benchmark multi-agent

LangChain 1.4.0 · LangGraph 1.2.11

Quatre documentations actuelles

Idempotency and retries

Auto-préférence du juge

Ask David · mai 2025

Deep Agents 0.7.13

OWASP · risques LLM

Pour reproduire. Figez versions du framework, du modèle et des intégrations. Les noms de fonctions et le contrat
JSON illustrent la conception. Ils ne constituent pas une application exécutée ni un benchmark réalisé pour ce guide.
Visuels issus des vidéos Growthsystemes. Planning, Evaluator et Multi-agent recomposés pour cette édition. Logos officiels
des éditeurs. Sources et provenance détaillées jointes au guide.
GROWTHSYSTEMES · Sommaire

14 / 15

### Page 15

GROWTHSYSTEMES

REPÈRES · HORS VIDÉO

Bonus 2026. Deux compléments.

CodeAct enrichit l’exécution des outils. Manager et Handoff précisent deux formes du multi-agent. Ces
compléments se combinent avec les cinq patterns de la vidéo.
01 · COMPOSER LES OUTILS PAR DU CODE

CodeAct et appels programmatiques

Le modèle écrit un programme qui compose les outils, boucle et filtre les résultats. Moins d’allers-retours
possibles, avec raisonnement si nécessaire. OpenAI Agents SDK Python propose aussi
ProgrammaticToolCallingTool : JavaScript généré, outils autorisés et modèle Responses compatible.
ReAct

Modèle

Outil

CodeAct

Modèle

Programme

Quand je le choisis

Beaucoup d’appels similaires, de résultats à filtrer,
de calculs ou de parallélisation. Sur vingt factures,
le code peut agréger les écarts et ne retourner que
les anomalies.

Modèle

Outil

Outils + filtre

…
Modèle

Je garde la boucle ReAct si…

Il y a peu d’appels, chaque résultat exige une
nouvelle décision du modèle ou chaque action doit
être approuvée séparément. Le programme a aussi
un coût d’exécution.

Mon point d’ingénierie. Je fais exécuter le code dans une sandbox, un environnement isolé. Les outils
appelés sur l’hôte peuvent agir hors de cette sandbox. Droits et effets externes restent contrôlés hors du
code généré. L’approbation d’un bloc ne remplace pas celle de chaque écriture sensible.
LE TEST QUI TRANCHE

Comparer à ReAct sur les mêmes dossiers : réussite, tokens, délai, appels modèle et effets de bord.
Compter aussi le coût du code et les reprises.
Un résultat situé. Sur BrowseComp, Sonnet 4.6 passe de 33,3 à 46,6 % avec le filtrage dynamique. Sur deux
benchmarks et deux modèles, Anthropic rapporte 24 % de tokens d’entrée en moins. Le coût total ne baisse pas
systématiquement.
SOURCES : Microsoft · CodeAct · Anthropic · PTC · OpenAI · SDK Python · benchmarks · 17/02/2026.
02 · CHOISIR QUI GARDE LE CONTRÔLE

Manager / Agents-as-tools ou Handoff ?
Manager / Agents-as-tools

Le superviseur appelle un spécialiste comme un
outil, reçoit son résultat et garde la conversation et
la réponse finale. Exemple : demander le recalcul
de la facture.

Handoff

Le contrôle passe au spécialiste, qui devient l’agent
actif pour la suite du tour. Exemple : confier
l’échange au service facturation pour traiter la
contestation.

Le choix et le test : qui possède le contexte, applique les contrôles et répond ? Vérifier les informations
transmises et les permissions après transfert. Ces deux variantes peuvent coexister.
SOURCES : OpenAI · orchestration · Microsoft · Handoff. Sources consultées le 10/09/2026.
GROWTHSYSTEMES · Sommaire

BONUS · HORS SÉRIE PAGINÉE

### Page 16

GROWTHSYSTEMES

Ce qui se construit
autour des patterns.

POUR ALLER PLUS LOIN · 2026

Mémoire, compétences, protocoles et exécution prolongent les cinq patterns. Six conférences AI Engineer,
choisies selon le problème d’architecture à résoudre.

Harness Engineering
Ryan Lopopolo · OpenAI

Quels contrôles rendent l’autonomie vérifiable ?

Transformer les erreurs récurrentes en règles, tests et contexte utile.
Voir · 46 min · Transcript

Why We Killed Our Multi-Agent Pipeline

Subbiah Sethuraman & Abhilash Asokan · ZS Associates

Quand la délégation fragmente-t-elle le raisonnement ?

Déterministe pour détecter, agent principal pour enquêter, spécialistes ciblés.
Voir · 15 min · Transcript

Memory Harnesses for Long-Running Research Agents
Stefania Druga · Sakana AI

Quand une mémoire durable justifie-t-elle son coût ?

Comparer au contexte seul. Un rappel correct ne garantit pas son bon usage.
Voir · 13 min · Transcript

Skills are the New SDKs

Elvin Aghammadzada · DataRobot

Comment charger l’expertise à la demande ?

Charger les compétences progressivement, puis les versionner et les tester.
Voir · 27 min · Transcript

RLM: Recursive Language Models for Large Codebases
Shashi Jagtap · ÉMERGENT · À ÉVALUER

Que faire quand le contexte utile devient trop grand ?

Explorer le contexte par programme et sous-requêtes, puis comparer aux
approches existantes.
Voir · 17 min · Transcript

The Future of MCP

David Soria Parra · Anthropic

Comment découvrir les capacités sans saturer le contexte ?

Distinguer protocole et orchestration. Appels programmatiques à 09:39.
Voir à 09:39 · Transcript · 19 min au total

Conférences en anglais, durées arrondies. Sélection et passages vérifiés le 10/09/2026.
GROWTHSYSTEMES · Sommaire

POUR ALLER PLUS LOIN

### Page 17

GROWTHSYSTEMES

Quel pattern
pour votre
besoin métier ?
VOTRE PROCHAINE ÉTAPE

Partons de votre processus, des erreurs à éviter et des preuves
attendues pour choisir une première architecture à tester.

Parlons de votre projet IA
growthsystemes.com
