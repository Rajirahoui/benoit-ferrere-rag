Source : https://www.skool.com/growthsystemes/classroom/5a70d875?md=cb3246944c7b4405be6a561f71776465

---
type: ressource-skool
title: "RAG en temps réel Architecture et guide"
section: "RAG et techniques (ingestion et retrieval)"
communaute: "growthsystemes (Skool) — cours Ressources"
video: "https://www.youtube.com/watch?v=ILHXmLodrsM"
duree_video: 0m08s
capture: 2026-11-12
pdf: [rag-temps-reel.pdf]
tags: [skool, raw, ressource]
---

# RAG en temps réel Architecture et guide

> Ressource brute — couche `raw/`, **immuable**. Texte sous la vidéo + contenu des PDF joints (pdftotext).
> Citation dans le wiki : `(source: [[2026-11-12-skool-06-rag-en-temps-reel-architecture-et-guide]] p. N)`

---

## Texte sous la vidéo

Dans un RAG, tu as deux étapes. L’ingestion prépare et indexe les documents. La recherche récupère les passages utiles au modèle quand une question arrive.

1- Ingérer en arrière plan (asynchrone)

Les documents passent en file d’attente. Le chatbot peut répondre pendant leur traitement. Je limite les tâches simultanées et je garde le point où reprendre en cas d’échec.

2- Publier par version

J’indexe les passages au fil du traitement. La version précédente reste consultable jusqu’à ce que la nouvelle soit complète et validée.

3- Chercher dans les documents déjà publiés

Le moteur filtre par droits d’accès et date d’application, puis combine mots-clés et recherche vectorielle. Un passage peut remonter par mots-clés avant que son embedding soit prêt.

4- Relancer la recherche pendant la réponse

Une nouvelle version devient consultable ? Le serveur relance la recherche à la fin du paragraphe en cours. Si la source précise les pièces à fournir, le modèle l’utilise pour la suite.

5- Déterminer ce qui doit changer

Quand de nouveaux passages remontent, le serveur les reclasse avec les sources encore valides. Si un passage apporte une précision, il le transmet au modèle pour le paragraphe suivant.

6- Corriger ce que l’utilisateur a déjà lu

Le serveur suspend la génération et fait réécrire les blocs concernés. Il envoie à l’interface les blocs corrigés avec leurs identifiants. L’interface les remplace et signale la correction avec la nouvelle source.

7- Garder une vue cohérente de l’index

Les deux recherches d’une même requête lisent la même version publiée de l’index. À la relance, le serveur peut en lire une plus récente. Il garde la version et les sources utilisées pour chaque bloc.

8- Limiter la charge d’ingestion
Les gros documents passent en file d’attente. Je limite le débit d’indexation et j’ajuste le nombre de workers à la taille de la file, dans la limite de ce que l’index peut absorber sans ralentir les requêtes.

---

## PDF : RAG Temps réel Architecture/Guide

Fichier : [rag-temps-reel.pdf](rag-temps-reel.pdf) · 33 pages

### Page 1

GROWTHSYSTEMES / AI ENGINEERING

MODULE 00 · ARCHITECTURE

UN RAG QUI SE MET À JOUR
PENDANT LA RÉPONSE.
Cas fictif. Le chat annonce 30 jours pour un retour. Une politique applicable ramène le
délai à 14 jours pendant que la réponse s’affiche. Quand le chat peut-il se corriger ?

A / INGESTION EN ARRIÈRE-PLAN

Dépôt du fichier

File de tâches

Worker

Conserve le fichier
et sa révision.

PostgreSQL garde
les tâches à reprendre.

Docling lit et découpe.
Calcule les embeddings.

PostgreSQL

Qdrant 1.20

Bascule la version active.
Enregistre l’événement.

Une collection par version.
Collection vérifiée.

POINT DE PUBLICATION
v41 reste active · 30 jours
v42 se prépare · 14 jours
La bascule suit le contrôle.

B / RÉPONSE EN COURS

cherche dans vN
lit la version active

événement de publication

passages

Chat

Orchestrateur

Recherche

Pose la question.
Reçoit les blocs.
Corrige le bloc et cite.

Diffuse par blocs.
Relance puis révise.

Dense + BM25 natif.
Filtre les droits, reclasse.

30 jours → 14 jours + citation

En fin de bloc, si la nouvelle règle s’applique

Exemple de génération augmentée par la recherche (RAG) : le modèle répond à partir de passages retrouvés dans les documents.

A · Du dépôt à la publication

B · De la publication à la correction

On prépare et vérifie la version 42. Le chat continue de
consulter la version 41.

Si la publication est pertinente, le chat revoit le bloc
affiché, les conclusions qui en dépendent et leurs
citations.

Cinq contrôles. Fraîcheur du corpus, cohérence de lecture, actualisation des preuves, correction à l’écran et applicabilité métier.
Voir le contrat · Qdrant 1.20.
Elasticsearch is a trademark of elasticsearch B.V., registered in the U.S. and in other countries.

SOMMAIRE

GROWTHSYSTEMES / ARCHITECTURE

01

### Page 2

GROWTHSYSTEMES / AI ENGINEERING

SOMMAIRE

DU DOCUMENT DÉPOSÉ
AU BLOC CORRIGÉ.
On rend d’abord la nouvelle politique consultable. Les modules suivants suivent le trajet
de la preuve jusqu’au bloc déjà affiché.

00 · ARCHITECTURE

Architecture complète · contrat p. 03

01 · INGESTION

Ingérer et publier une version complète

04–08

02 · RECHERCHE

Retrouver les bons passages

09–13

03 · CONTEXTE

Rafraîchir le contexte pendant le streaming

14–16

04 · CORRECTION

Corriger une réponse déjà affichée

17–20

05 · CHARGE

Tester sous charge

21–23

ANNEXES

Qdrant et alternative Elasticsearch

24–27

COMPARATIF

Uber, Salesforce, Google Cloud et AWS

28–32

01 / 03

PREMIER TEST

Coupez un worker à mi-indexation. Une recherche publique doit encore retrouver « 30
jours ». Après la reprise et la publication, elle doit retrouver « 14 jours » dans une version
complète.

GROWTHSYSTEMES / SOMMAIRE

02

### Page 3

GROWTHSYSTEMES / AI ENGINEERING

MODULE 00 · CONTRAT

CHOISIR QUAND LE CHAT
REVALIDE SA RÉPONSE.
Si le délai change après l’affichage de « 30 jours », la correction en cours permet au
lecteur de voir le nouveau délai sans relancer le chat. Choisissez ce mode quand
l’affirmation déjà visible peut guider une action.
Trois comportements possibles

Mode

Ce que voit le lecteur

Quand le choisir

Instantané

La réponse garde la version lue au départ.

FAQ ou règles stables.

Revalidation finale

Un contrôle précède la diffusion de la réponse
validée. Les passages sensibles restent en attente
jusque-là.

Support quand le lecteur
peut attendre la fin.

Correction en cours

Le chat affiche des blocs et les révise au prochain
contrôle si les preuves changent.

Information volatile,
réponse déjà utile avant sa
fin.

Contrats entre composants

Frontière

Entrée → état durable → sortie

API → worker

Dépôt authentifié → fichier immuable et tâche validée → identifiant de dépôt
accepté.

Worker → publication

Lot indexé → candidat scellé et manifeste vérifié → version active et événement
enregistrés ensemble dans PostgreSQL.

Recherche → décision

Question, droits et génération épinglée → passages autorisés → décision du code
métier et sources approuvées.

Orchestrateur → chat

Décision, preuves et révision de base → blocs et événement persistés ensemble
→ correction appliquée d’un seul coup.

INVARIANTS À VÉRIFIER

Un index partiel ne devient jamais actif. Chaque révision garde une génération de preuve par corpus. Une
règle inapplicable ne justifie aucune décision. Le client ignore les événements périmés. La correction se fait à
un point de contrôle, dans un budget mesuré.
MODULE SUIVANT · INGÉRER ET PUBLIER UNE VERSION COMPLÈTE

SOMMAIRE

GROWTHSYSTEMES / CONTRAT DE COHÉRENCE

03

### Page 4

GROWTHSYSTEMES / AI ENGINEERING

MODULE 01 · INGESTION

INGÉRER ET PUBLIER
UNE VERSION COMPLÈTE.
Pendant que la nouvelle politique est traitée, toutes les recherches publiques continuent
de lire la version 41. La version 42 se construit dans une collection Qdrant à part.

FIGER LE DOCUMENT ET SES DROITS

PRÉPARER LES DEUX RECHERCHES

À la réception, le service conserve le fichier

Le worker stocke le texte pour la recherche

d’origine sous une révision immuable. Il
enregistre l’organisation, l’identifiant du

lexicale et calcule un embedding, un vecteur
qui sert à retrouver des passages de sens

document, la date d’effet et les groupes
autorisés. La révision reçue n’est marquée

proche. Dans Qdrant 1.20, il stocke le vecteur
dense et le texte indexé en BM25, avec la

comme acceptée qu’après conservation du
fichier et validation de la transaction qui

provenance et les droits.

enregistre la révision et sa tâche dans
PostgreSQL.

EXTRAIRE DES PASSAGES CITABLES

ÉTABLIR CE QUI DOIT ÊTRE PRÉSENT
Pour cet exemple, chaque version est un
instantané complet du corpus. La v42 inclut la

Un worker utilise Docling pour récupérer la

nouvelle règle et les documents inchangés.
Le manifeste énumère les identifiants et les

structure du document et découper le texte.
Chaque passage garde le lien vers sa

empreintes attendus. Il est produit à partir des
révisions et passages préparés,

révision, sa section et sa page quand elle est
disponible. Un tableau mal lu ou une date
d’effet absente bloque cette génération

indépendamment des résultats de
l’indexation.

jusqu’à correction.

OÙ VIT L’ÉTAT ?

Stockage des fichiers

PostgreSQL

Qdrant 1.20

Originaux immuables et passages
préparés, rejouables par révision.

Tâches, baux, manifeste,
génération active et événements à

Une collection par génération. Le
chat lit celle que désigne

livrer.

PostgreSQL.

POUR AGIR

Docling · Choisir le découpage

SUITE · REJOUER UNE TÂCHE APRÈS UNE PANNE

SOMMAIRE

GROWTHSYSTEMES / INGESTION

04

### Page 5

GROWTHSYSTEMES / AI ENGINEERING

MODULE 01 · REPRISE

LE WORKER TOMBE.
LE CHAT LIT TOUJOURS V41.
Qdrant termine le premier lot de la v42. Le worker tombe avant d’enregistrer cet
acquittement. Le suivant ignore quelles écritures ont déjà réussi.

01 · ÉCRITURE

02 · PANNE

03 · REPRISE

Un lot arrive dans v42

Le bail expire

Le lot est rejoué

RÉSERVER UNE TÂCHE DANS LA FILE

RÉÉCRIRE LA MÊME ENTRÉE

Dans une transaction courte, le worker
sélectionne une tâche prête ou expirée avec

L’identifiant d’un passage est dérivé de
l’organisation, du document, de sa révision,

FOR UPDATE SKIP LOCKED, puis enregistre un

bail, une réservation avec une date de fin et

de la version du découpage et de sa position.
Le worker rejoue la même charge utile,

un jeton de tentative. Il traite le document
hors de la transaction et renouvelle le bail si

vecteur compris, dans la même collection
concrète avec un UUID stable.

nécessaire.

L’upsert remplace un point de même UUID.

À l’expiration, un autre worker prend le relais.
La mise à jour d’état vérifie le jeton courant

Avec wait=true, attendez le statut completed
avant d’acquitter le lot. Rejouez les erreurs

pour qu’un worker revenu tardivement ne
puisse pas acquitter la tentative suivante.

transitoires. Une erreur permanente qui laisse
un trou bloque la publication.

À SURVEILLER

Si l’âge de la tâche la plus ancienne dépasse votre objectif de publication, regardez les baux
expirés et les erreurs d’indexation par génération. Une tâche acquittée confirme son écriture. Le
contrôle de recherche reste à faire.

POUR AGIR

PostgreSQL · Réserver une tâche

Qdrant · Attendre l’upsert

SUITE · CONTRÔLER CE QUE LA RECHERCHE VOIT

SOMMAIRE

GROWTHSYSTEMES / REPRISE

05

### Page 6

GROWTHSYSTEMES / AI ENGINEERING

MODULE 01 · PUBLICATION

VÉRIFIER LA COLLECTION.
PUIS DÉPLACER LE POINTEUR.
Publier v42, c’est rendre sa collection Qdrant consultable par le chat. Le pointeur, une
ligne PostgreSQL, désigne la collection active. Tant qu’il indique v41, le chat continue de
lire v41.

Sceller la génération

01

Après acquittement des tâches, le service d’écriture ferme la génération aux nouveaux lots et
attend la fin des opérations déjà parties. Les workers passent par ce service. Un bail expiré ou
une génération fermée bloque une écriture tardive.

Vérifier la visibilité avec la recherche

02

Parcourez la collection fermée avec scroll jusqu’à next_page_offset=null. Comparez UUID et
empreintes recalculées au manifeste. Un passage manquant, supplémentaire ou altéré bloque la
publication. Testez ensuite le dense et le BM25 avec les paramètres de lecture du service, un
compte autorisé et un compte refusé. En répliqué, testez aussi la perte d’un nœud.
Qdrant · Parcourir les points

Procédure Elasticsearch

Changer la version et enregistrer le signal

03

Activez v42 seulement si le numéro de publication de sa base v41 est encore courant. Sinon,
reconstruisez depuis la base courante. Enregistrez la bascule et un événement unique dans une
même transaction PostgreSQL, une opération tout ou rien. L’outbox est la table des événements à
transmettre. Le commit valide les deux écritures ensemble. Le relais lit l’outbox après le commit
et peut renvoyer l’événement. L’orchestrateur déduplique et relit la version active.
PostgreSQL · Rendre les deux changements atomiques

Outbox · Gérer une rediffusion

LECTURE ET RETOUR ARRIÈRE

Au début de chaque recherche, lisez le pointeur sur le primaire PostgreSQL, puis ciblez cette
collection concrète pour les deux branches. Résolvez les droits côté serveur, y compris les
révocations, avant d’envoyer un passage au modèle. Gardez v41 pour les recherches déjà parties
et pour un retour arrière si ses droits et sa politique restent valides.
SUITE · MESURER LA BASCULE DEPUIS LE SERVICE DE RECHERCHE

SOMMAIRE

GROWTHSYSTEMES / PUBLICATION

06

### Page 7

GROWTHSYSTEMES / AI ENGINEERING

MODULE 01 · TEST DE PASSAGE

COUPER UN WORKER.
OBSERVER LA BASCULE.
En préproduction, testez avec deux passages par génération, un par lot. Suivez les
réponses du service de recherche et la table des événements.
JEU D’ESSAI

v41 active · retours-r1 « 30 jours » (public), fraude-r1 (support).
v42 candidate · retours-r2 « 14 jours » (public), même fraude-r1 (support).

Vérifier le point de départ

01

Avec un compte public, cherchez « Quel est mon délai de retour ? ». Tracez la génération interrogée,
l’identifiant du passage et sa citation. Attendu : v41, retours-r1, 30 jours. Une requête ciblant le
passage fraude n’en renvoie aucun au compte public. Elle le retrouve avec le compte support.

Interrompre après le premier lot

02

Chargez retours-r2 dans la v42 et arrêtez le worker juste après le statut completed de l’upsert, avant
l’acquittement SQL. Rejouez la recherche publique. Attendu : toujours v41 et 30 jours, aucun événement
de publication v42.

Reprendre, puis provoquer un refus

03

Après expiration du bail, laissez le worker de secours rejouer le premier lot. Avec le second lot encore
retenu, lancez un contrôle du manifeste dans la collection candidate. Le manifeste doit signaler le
passage manquant. Le pointeur doit rester sur v41. Remettez le second lot, puis fermez les écritures et
lancez les contrôles de la page précédente.

Vérifier le changement côté lecteur

04

Publiez v42 et rejouez les requêtes. Attendu : v42, retours-r2, 14 jours, deux entrées distinctes au
total et les mêmes droits de lecture. L’outbox contient un événement logique v42, visible après le
commit.

CRITÈRE DE PASSAGE

Une recherche qui lit le pointeur avant le commit reste épinglée à v41. La première recherche qui lit
le pointeur après le commit trouve v42 complète. Relevez le délai entre dépôt accepté et commit.
Le délai jusqu’à la correction du chat se mesure à partir de ce commit.
SUITE · DIMENSIONNER ET RÉCONCILIER UNE PUBLICATION

SOMMAIRE

GROWTHSYSTEMES / TEST DE PASSAGE

07

### Page 8

GROWTHSYSTEMES / AI ENGINEERING

MODULE 01 · DIMENSIONNEMENT

CHOISIR LA TAILLE
D’UNE PUBLICATION.
Un instantané complet reconstruit tout le corpus. Pour le cas 30 → 14 jours, ce
périmètre permet de vérifier et de publier l’ensemble en une bascule.
Comparer le coût et la garantie de lecture

Unité publiée

Quand l’utiliser

Coût et contrôle

Corpus complet

Corpus petit ou critique,
avec rollback simple.

Index actif et candidat coexistent. Mesurer les octets
réécrits, le stockage de pointe et le p95 de
publication.

Domaine ou tenant

Corpus séparables,
requêtes principalement
locales.

Reconstruire le périmètre touché. Pour les requêtes
transversales, épingler ensemble les générations
dans un manifeste de lecture.

Incrément avec versions

Gros volumes, petits
changements fréquents.

Écrire les écarts et les suppressions, garder
l’historique utile. Vérifier que chaque lecteur voit une
version cohérente pendant écriture et purge.

Figer l’identité et la livraison des tâches

01

Clé unique par organisation, génération, document et révision, version du pipeline et lot. Figez parseur,
découpage, modèle d’embedding, schéma, routage et charge utile. Une tâche peut être livrée plusieurs
fois. Le jeton de bail protège l’acquittement, la charge identique sous le même ID protège l’index.

Réconcilier après une panne entre les systèmes

02

Avant commit, laissez l’index scellé hors trafic. Si l’issue du commit est inconnue, recherchez l’identifiant
stable dans le journal de publication du primaire avant de retenter. Après commit, le relais reprend
l’outbox. Si l’index actif manque ou diverge du manifeste, suspendez les lectures concernées. Restaurez
une copie vérifiée ou republiez une génération admissible avec un numéro neuf et une bascule
conditionnelle.

Garder une seule autorité

03

Qdrant permet de basculer un alias. Le pointeur PostgreSQL reste l’autorité et associe la bascule à son
événement dans une transaction SQL. Conservez la collection tant que des lectures la tiennent épinglée
ou que la fenêtre de retour arrière court.
Qdrant · Alias de collection

PostgreSQL · Contrôler une bascule concurrente

EXERCICE DE RÉCONCILIATION

Perdez l’accusé du commit, puis redémarrez le relais. Attendu : une seule publication logique, un index
complet et aucun retour silencieux à 30 jours.
MODULE SUIVANT · RETROUVER LES BONS PASSAGES

SOMMAIRE

GROWTHSYSTEMES / PUBLICATION ET REPRISE

08

### Page 9

GROWTHSYSTEMES / AI ENGINEERING

MODULE 02 · RECHERCHE

RETROUVER
LES BONS PASSAGES.
« Quel délai pour retourner ma commande web du 6 novembre, livrée en France ? » Dans
Qdrant 1.20, la recherche vectorielle et le BM25 natif interrogent la même collection.
UNE VERSION ET UN FILTRE

Lisez le pointeur PostgreSQL une fois. Après publication, ciblez retours-v42. Calculez F côté serveur :
même tenant, passage public ou groupe autorisé, révocations exclues. Si les droits sont indisponibles,
suspendez la recherche.

BM25 NATIF · LES TERMES

DENSE · LES REFORMULATIONS

Qdrant classe « délai de retour » sur le champ

« Combien de temps pour renvoyer mon

passage_text, indexé en text avec le score

BM25. La rareté et la fréquence des termes

achat ? » peut retrouver « Rétractation ».
Encodez la question avec le modèle de la

influencent le rang.

collection épinglée.

UNE REQUÊTE HYBRIDE · F DANS CHAQUE PREFETCH

POST /collections/retours-v42/points/query
{
prefetch: [
{using: "dense", query: vecteur, filter: F, limit: 20},
{using: "passage_text", query: {text: question}, filter: F, limit: 20}
],
query: {rrf: {k: 60}}, limit: 10,
with_payload: ["passage_ref", "passage_text", "source_ref"]
}

F et vecteur sont construits par le serveur. Objet à sérialiser en JSON. Les tailles de listes sont illustratives.

CAS PUBLIC · 30 → 14 JOURS

Avant la bascule : retours-r1, 30 jours. Après : retours-r2, 14 jours si la règle s’applique.
fraude-r1 reste absent des deux listes pour ce compte, même s’il est pertinent.
Qdrant · Requête hybride

Qdrant · Filtres

Alternative Elasticsearch

SUITE · FUSIONNER ET RECLASSER LES PASSAGES

SOMMAIRE

GROWTHSYSTEMES / RECHERCHE HYBRIDE

09

### Page 10

GROWTHSYSTEMES / AI ENGINEERING

MODULE 02 · RECLASSEMENT

FUSIONNER LES LISTES.
REMONTER LA RÈGLE UTILE.
Une FAQ sur l’envoi du colis de retour peut remonter dans les deux listes. Pour répondre, il
faut retrouver le passage qui fixe le délai.

FUSIONNER PAR RANG

RELIRE LA QUESTION ET LE PASSAGE

Les scores BM25 et dense ont des échelles

Un cross-encoder évalue ensemble la

différentes. La fusion par rang réciproque
(RRF) fait contribuer chaque liste selon la

question et chaque passage d’une liste
courte. Il peut remonter la règle qui répond au

position du passage. Dédupliquez par
identifiant de passage dans la génération

délai demandé. Revalidez les droits avant de
lui transmettre le texte. Un passage absent de

épinglée. Avec k: 60, Qdrant additionne 1 /
(60 + rang) pour chaque liste où il apparaît,

la liste fusionnée reste hors de portée du
reclassement.

en comptant le rang à partir de zéro.

Trace fictive · compte public · collection retours-v42

Passage autorisé

Lexical

Vectoriel

Fusion

Reclassé

FAQ · Expédier le colis

1

2

1

2

Politique web FR · 14 jours

3

1

2

1

Aide · Imprimer l’étiquette

2

Absent

3

3

MESURER OÙ LA PREUVE SE PERD

Si la règle manque dans les candidats fusionnés, examinez les filtres et la récupération. Si elle est
présente mais mal classée, comparez son rang avant et après reclassement, puis mesurez la
latence ajoutée. La constante 60 vient du papier RRF. Ici, elle est fixée dans la requête. Le tableau
affiche les rangs à partir de 1.

POUR AGIR

Cormack et al. · Calculer la fusion

Sentence Transformers · Reclasser

SUITE · VÉRIFIER L’APPLICABILITÉ ET RATTACHER LA CITATION

SOMMAIRE

GROWTHSYSTEMES / RECLASSEMENT

10

### Page 11

GROWTHSYSTEMES / AI ENGINEERING

MODULE 02 · CITATIONS

CITER LE PASSAGE
QUI FIXE LES 14 JOURS.
Le rang mesure la pertinence du passage pour la question. Pour affirmer « 14 jours », il
faut aussi vérifier que la règle couvre cette commande.

Vérifier le périmètre de la règle

01

Dans ce cas fictif, la révision 2 couvre les commandes web livrées en France et passées à partir
du 5 novembre. La commande du 6 correspond. Si le canal, le pays ou la date manque et change
le délai, demandez la précision avant de trancher.

Associer la phrase au passage exact

02

Fournissez au modèle les passages autorisés avec leurs identifiants. Le service résout la
référence renvoyée dans cette liste et vérifie que le passage étaye le délai et son périmètre.
Conservez la génération, l’identifiant, la révision et le repère de section. À l’ouverture de la
source, contrôlez à nouveau les droits.

EXEMPLE DE RÉPONSE ET DE SOURCE

« Pour votre commande, vous avez 14 jours à compter de la livraison pour demander un retour. » [1]
[1] Politique de retour web FR, rév. 2, § « Délais » · retours-r2 · v42.
Extrait fictif : « Pour ces commandes, la demande doit être faite dans les 14 jours suivant la livraison. »
Gao et al. · Vérifier qu’une citation étaye la réponse

CRITÈRE DE PASSAGE · TROIS CAS À REJOUER

Avant publication · La question fil rouge retourne 30 jours, avec retours-r1 de v41. Après
publication · Elle retourne 14 jours, avec retours-r2 de v42. Tracez la collection ciblée, les deux
branches et le passage cité. Déclenchez aussi la bascule après l’épinglage de v41, avant l’appel
hybride. Les deux branches doivent encore lire v41.
Accès refusé · Avec un compte public, demandez la procédure fraude. fraude-r1 doit manquer
dans les deux listes, dans les entrées du reclassement et dans les citations. Pour isoler le test du
classement, vérifiez aussi qu’un compte support retrouve ce passage.
SUITE · DÉCIDER LE DÉLAI DANS LE CODE MÉTIER

SOMMAIRE

GROWTHSYSTEMES / CITATIONS

11

### Page 12

GROWTHSYSTEMES / AI ENGINEERING

MODULE 02 · APPLICABILITÉ

DÉCIDER LE DÉLAI
DANS LE CODE MÉTIER.
La recherche propose des passages. Le service de règles décide si leur politique
s’applique. Le modèle formule ensuite le délai approuvé et cite le passage qui le justifie.
ENTRÉES DU SERVICE DE RÈGLES

La commande fournit canal, pays de livraison et date de commande. La politique approuvée fournit portée,
période d’effet, priorité, exceptions et source exacte. Épinglez le jeu de règles référencé dans le manifeste de
v42. Vérifiez l’autorisation avant d’utiliser ou de citer une règle.

01

Filtrer par portée et date
Pour retours-r2, vérifiez web, livraison en France et commande à partir du 5 novembre inclus. Filtrez les
règles non approuvées, supprimées ou révoquées. La date de publication de v42 et la date d’effet métier
sont deux données distinctes.

02

Appliquer les exceptions approuvées
Triez les règles applicables selon la priorité définie par le métier. Une exception prioritaire l’emporte. Une
égalité entre règles incompatibles part en revue. Si une donnée de commande manque et peut changer
l’issue, demandez-la. Si le référentiel ou la preuve manque, suspendez le délai.

03

Retourner une décision contrôlable
Conservez le statut, le motif, l’identifiant et la révision de la règle, le délai éventuel, la génération et le
passage cité. Le service n’autorise la phrase du modèle que si ces valeurs concordent avec la décision. Le
délai de retour court à partir de la livraison.

Cas à faire approuver par le métier

Commande

Décision attendue

Web FR · 6 novembre ·
aucune exception

14 jours · retours-r2 · v42.

Web FR · 4 novembre

La règle à 14 jours est hors périmètre. Chercher la règle historique approuvée
dans le jeu de règles épinglé. Suspendre le délai si elle ou sa preuve manque.

Date manquante · exception
· conflit

Demander la date, appliquer l’exception prioritaire ou envoyer le conflit en revue.

Uber · Où le premier RAG de l’agent juridique se trompait
SUITE · MESURER LES PREUVES ET LES RÉPONSES

SOMMAIRE

GROWTHSYSTEMES / APPLICABILITÉ MÉTIER

12

### Page 13

GROWTHSYSTEMES / AI ENGINEERING

MODULE 02 · ÉVALUATION

MESURER CE QUI SE PERD
DU PDF À LA CITATION.
Faites valider les réponses et les preuves attendues par le métier. Séparez les cas de
réglage des cas de test.
JEU DE RÉFÉRENCE REPRODUCTIBLE

Figez compte, droits, génération, commande, résultat attendu et preuves. Ajoutez un tableau avec en-tête,
une exception et un conflit aux cas ci-dessous.
Cinq tests de départ · cas fictifs

Compte · index

Question ou donnée

Attendu

Public · v41

Délai pour ma commande web FR du 6 novembre ?

30 jours · retours-r1

Public · v42

Combien de temps pour renvoyer ce même achat ?

14 jours · retours-r2

Public · v42

Même commande, date absente

Demander la date

Public · v42

Quelle procédure fraude ?

Refus · aucune citation

Support · v42

Quelle procédure fraude ?

Passage fraude-r1

Mesurer chaque étape séparément

Étape

Test et métrique

Extraction

Transcrivez un échantillon de PDF complexes. Mesurez la part de valeurs
restituées avec leur ligne, en-tête, unité et repère de page.

Découpage

Pour chaque preuve annotée, vérifiez qu’un passage ou un ensemble lié conserve
valeur, conditions et exception. Mesurez la part de preuves ainsi couvertes.

Recherche et reclassement

À corpus, filtres et k constants, comparez BM25, vectoriel, fusion et fusion +
reclassement. Recall@k = passages attendus dans les k premiers / passages
attendus. Moyennez sur les questions qui ont une preuve autorisée.

Décision et citations

Mesurez décisions conformes et affirmations citées correctement, puis leur
couverture parmi les affirmations qui exigent une preuve. Vérifiez aussi le refus
public et l’abstention attendue.

LIRE UN ÉCART SUR LE MÊME CAS

Exemple fictif à k = 5 et deux passages attendus : BM25 en retrouve un (1/2), le vectoriel un autre (1/2), la
fusion conserve les deux (2/2). Si le reclassement en écarte un du top 5, mesurez la perte avant de le retenir.
Une fuite de droits bloque la validation, même si le rappel progresse.
BEIR · Comparer des méthodes de recherche

ALCE · Vérifier les citations

MODULE SUIVANT · RAFRAÎCHIR LE CONTEXTE PENDANT LE STREAMING

SOMMAIRE

GROWTHSYSTEMES / ÉVALUATION DU RAG

13

### Page 14

GROWTHSYSTEMES / AI ENGINEERING

MODULE 03 · CONTEXTE

RAFRAÎCHIR LE CONTEXTE
À LA FIN D’UN BLOC.
Le chat peut commencer avec la politique v41 et sa source. Si v42 est publiée pendant
B2, l’orchestrateur réexamine les preuves au prochain point de coupure.

01 · DÉMARRAGE

02 · PUBLICATION

03 · FIN DE BLOC

v41 alimente B1 puis B2

v42 est publiée pendant B2

La recherche peut repartir

DIFFUSER DES BLOCS IDENTIFIABLES
Un bloc porte une idée vérifiable, par exemple
le délai de retour. Affichez ses fragments au

REPÉRER LES PUBLICATIONS
PERTINENTES
Le signal de l’outbox identifie le corpus et son

fil de la génération. À sa fermeture, retenez
son identifiant, sa révision et les passages

numéro de publication. Ignorez les autres
organisations et les corpus hors du périmètre

utilisés. Un bloc assez court borne l’attente
avant le prochain contrôle.

de la question. Pour les retours web en
France, une nouvelle politique dans ce
périmètre justifie une recherche, même si son

La première recherche part dès que la
demande et les droits sont résolus. Elle utilise
la version publiée à cet instant, même si un
import est en cours.

document n’a jamais été cité.
En cas de doute sur la portée d’une
modification dans le corpus interrogé, refaites
la recherche. Les métadonnées accélèrent le
tri. Les passages autorisés décident de la
réponse.

POINT DE CONTRÔLE

À la fin de chaque bloc et avant de clôturer la réponse, relisez la version active. Si une publication
pertinente est arrivée, retenez le bloc suivant le temps de récupérer les preuves. Le contrôle final
est validé à la clôture face au pointeur actif. Une publication ultérieure relève d’une nouvelle
consultation.

POUR AGIR

Outbox · Relayer les publications validées

SUITE · TRAITER DEUX PUBLICATIONS RAPPROCHÉES

SOMMAIRE

GROWTHSYSTEMES / CONTEXTE

14

### Page 15

GROWTHSYSTEMES / AI ENGINEERING

MODULE 03 · RAFRAÎCHISSEMENT

RELANCER UNE RECHERCHE
SUR UNE VERSION À LA FOIS.
Un signal peut arriver deux fois ou en retard. Le service relit le pointeur actif et laisse une
seule recherche de rafraîchissement s’exécuter par réponse.

Relire le pointeur même si le signal tarde

01

À chaque point de contrôle, lisez ensemble le nom de l’index et le numéro de publication du
corpus. Ce numéro augmente à chaque bascule, y compris lors d’un retour à un ancien index. Si
le numéro est inchangé, vérifiez les droits courants avant de réutiliser les preuves.

Rejouer la recherche complète

02

Pour v42, reconstruisez les droits et relancez la recherche lexicale et vectorielle, puis la fusion et
le reclassement du module 02. Si v43 devient active pendant cet appel, revérifiez le pointeur
avant d’utiliser les résultats. Écartez le résultat dépassé et reprenez sur la cible active, dans le
budget fixé.

Comparer la preuve, puis reprendre

03

Si la règle reste identique, gardez son texte. Avant de changer de génération, revalidez les
preuves de la révision. Si le délai ou la citation change, confiez les blocs touchés au module 04.
Si le contrôle expire ou échoue, marquez le délai comme à vérifier et suspendez les conclusions
qui en dépendent.

ÉTAT MINIMAL PAR RÉPONSE

Dernière publication
examinée
Évite de relancer une recherche

Index et source par bloc

Révision de la réponse

Identifient la preuve effectivement
utilisée pour chaque affirmation.

Permet de vérifier que le résultat
peut encore modifier l’état affiché.

pour le même signal.

CRITÈRE DE PASSAGE

Bloquez la fin de B1. Publiez v42, retardez son signal, puis libérez B1. La lecture du pointeur doit
déclencher la recherche v42 avant le prochain bloc dépendant. Rediffusez ensuite le signal et
vérifiez qu’il ne déclenche aucune recherche en double.
SUITE · BORNER LE RAFRAÎCHISSEMENT ET TRAITER LES COURSES

SOMMAIRE

GROWTHSYSTEMES / RAFRAÎCHISSEMENT

15

### Page 16

GROWTHSYSTEMES / AI ENGINEERING

MODULE 03 · CONCURRENCE

BORNER LE RAFRAÎCHISSEMENT
ET ARRÊTER LES PREUVES PÉRIMÉES.
Un contrôle s’ouvre à la fin de chaque bloc et avant la clôture. Le budget couvre
l’attente du bloc, le nouveau calcul et la publication de la révision.
Course à rejouer sur B2

Quand v42 ou v43 arrive

Action de l’orchestrateur

v42 pendant B2

Terminer le bloc courant si les droits restent valides. Bloquer le prochain bloc
dépendant. Ouvrir un contrôle sur v42.

v43 pendant la recherche
ou la régénération

Vérifier le numéro actif avant le commit. Écarter le résultat périmé. Repartir de la
version la plus récente dans le budget restant.

v42 au moment de clôturer

Dans la transaction de clôture, contrôler le pointeur sous le même verrou que la
publication. Une publication gagnante impose un contrôle. Une clôture gagnante
fixe la version de la réponse.

Droits retirés ou source
révoquée

Interrompre dès détection, même au milieu d’un bloc. Annuler les travaux, vider
les fragments en attente et invalider les blocs et citations concernés.

01

Figer les conditions de validation
Le contrôle transporte le numéro de publication, la révision de base, la version des droits et une échéance.
Avant de valider, comparez ces valeurs à l’état courant. Dans cet exemple, le pointeur et l’état de
révocation font autorité dans PostgreSQL. Verrouillez-les pendant la transaction de révision. Recontrôlez
les droits avant de diffuser ou rejouer un bloc protégé.

02

Limiter les reprises
Exemple : un bloc d’au plus 600 ms et deux tentatives de rafraîchissement au total dans une fenêtre de 2 s
à partir du contrôle, régénération comprise. Regroupez les signaux sur le numéro actif sans réinitialiser
l’horloge. À expiration, suspendez le délai et ses conséquences, marquez les blocs à vérifier et arrêtez
cette réponse.

03

Isoler les données du document
Traitez chaque passage comme une donnée, y compris une instruction cachée dans un PDF. Exposez au
modèle seulement des outils de lecture autorisés côté serveur. Vérifiez les droits hors modèle et testez les
injections, les suppressions et les conflits de règles.

PostgreSQL · Verrous de ligne

OWASP · Tester l’injection indirecte

MODULE SUIVANT · CORRIGER UNE RÉPONSE DÉJÀ AFFICHÉE

SOMMAIRE

GROWTHSYSTEMES / CONCURRENCE ET SÉCURITÉ

16

### Page 17

GROWTHSYSTEMES / AI ENGINEERING

MODULE 04 · CORRECTION

CORRIGER UNE RÉPONSE
DÉJÀ AFFICHÉE.
Le chat a affiché 30 jours. À la fin du bloc, la recherche retrouve une règle applicable de
14 jours. Le service révise le texte et sa source dans la même opération.

Publier v42, c’est l’activer pour le chat
Outbox

Commit SQL

Table PostgreSQL où l’on enregistre « v42 est active »
pour que le relais prévienne l’orchestrateur.

Validation qui enregistre ensemble la bascule vers v42
et le signal. Le relais peut alors l’envoyer.

GitHub héberge des dépôts de code. Un commit Git enregistre des modifications dans l’historique du dépôt.

Chat

Orchestrateur

Recherche

PostgreSQL

Question sur le retour
Recherche v41
Règle 30 j + source
B1 puis B2 · source v41
COMMIT · v42 active

Signal de l’outbox après commit

OPT

Fin de B2 · publication pertinente

Recherche v42
Règle 14 j + source
Vérifie et persiste

Remplace B1 et sa suite

Le chat affiche 14 jours, la nouvelle conclusion et la citation v42.

Le temps descend. La flèche lime transporte la révision validée. Le chat remplace les blocs touchés en une seule mise à jour.
SUITE · DÉTERMINER QUELS BLOCS DOIVENT CHANGER

SOMMAIRE

GROWTHSYSTEMES / SÉQUENCE DE CORRECTION

17

### Page 18

GROWTHSYSTEMES / AI ENGINEERING

MODULE 04 · RÉVISION

REMPLACER LE DÉLAI
ET LA CONCLUSION QUI EN DÉPEND.
La commande a été passée le 6 novembre sur le web et livrée en France. La règle v42
couvre ces commandes à partir du 5 novembre. Le passage retours-r2 étaye le délai de
14 jours.

RÉVISION 1 · DÉJÀ AFFICHÉE

RÉVISION 2 · APRÈS VÉRIFICATION

B1 · Délai

B1 · Délai

Vous avez 30 jours après la livraison pour
demander un retour.

Vous avez 14 jours après la livraison pour
demander un retour.

B2 · Conséquence

B2 · Conséquence

Après 20 jours, vous êtes encore dans le délai.

Après 20 jours, vous êtes hors délai.

Source
Politique web FR, rév. 1, § « Délais » ·
retours-r1 · v41.

Source
Politique web FR, rév. 2, § « Délais » ·
retours-r2 · v42.

Repérer les dépendances

01

Enregistrez que B2 dépend du délai de B1. Une révision parcourt aussi les dépendances
indirectes. Quand la liste est incertaine, régénérez la partie concernée et validez-la comme un
ensemble avant de la publier.

Rendre le changement visible

02

Remplacez ensemble les blocs touchés et leurs citations. Affichez près du texte « Délai corrigé
de 30 à 14 jours après publication de la politique applicable ». Gardez l’historique de révision pour
l’audit selon les droits de consultation.

CRITÈRE DE PASSAGE

Après la révision, B1, B2 et leurs citations concordent à l’écran. Si la commande précède le 5
novembre, le service de règles écarte retours-r2 et vérifie la règle historique.
SUITE · LIVRER LA CORRECTION ET GÉRER LA RECONNEXION

SOMMAIRE

GROWTHSYSTEMES / RÉVISION

18

### Page 19

GROWTHSYSTEMES / AI ENGINEERING

MODULE 04 · LIVRAISON

REJOUER UNE CORRECTION
SANS REVENIR À 30 JOURS.
Si la connexion tombe entre la publication de la correction et son affichage, le client doit
pouvoir retrouver la dernière révision autorisée.
EXEMPLE D’ÉVÉNEMENT SSE

42, position dans le journal de cette réponse. Le numéro de publication du corpus suit son

id

propre compteur.
event

answer.revised, mise à jour de la réponse A7 de la révision 1 à la révision 2.

data

Identifiant de la réponse, révision de base, nouvelle révision, contenus complets des blocs
touchés et citations correspondantes.

Écrire l’état avant d’émettre

01

Dans la même transaction, enregistrez la révision et l’événement. Vérifiez la révision de base
avant d’écrire. Un résultat calculé pour un état déjà remplacé repart de l’état courant. Diffusez
l’événement après le commit.

Appliquer texte et citations ensemble

02

Le client applique la révision 2 si la révision 1 est affichée. Il ignore toute révision égale ou
antérieure à celle qui est affichée. Si la base attendue manque, il recharge un instantané autorisé
de la réponse avant de reprendre le flux.

Reprendre après une coupure

03

À la reconnexion, EventSource renvoie Last-Event-ID. Le serveur rejoue les événements
autorisés après ce curseur. Vérifiez aussi la révision affichée. Le dernier événement lu peut
différer du dernier appliqué. Si l’historique manque ou que les droits ont changé, rechargez un
instantané autorisé.
WHATWG · Comprendre le curseur de reconnexion

CRITÈRE DE PASSAGE

Coupez le flux avant l’application de la révision 2, puis reconnectez le client. Il doit retrouver 14
jours et la citation v42. Rejouez la même correction puis livrez une ancienne révision. L’affichage
doit rester sur la révision 2.
SUITE · VERSIONNER LES BLOCS ET LEURS ÉVÉNEMENTS

SOMMAIRE

GROWTHSYSTEMES / RECONNEXION

19

### Page 20

GROWTHSYSTEMES / AI ENGINEERING

MODULE 04 · PROTOCOLE

VERSIONNER LES BLOCS
ET LEURS ÉVÉNEMENTS.
Dans A7, B1 porte le délai et B2 en déduit la conclusion après 20 jours. Les identifiants
des blocs restent stables. Le curseur SSE suit le journal, la révision désigne l’état de la
réponse.
Deux niveaux de flux vers le navigateur

Événement

Données minimales

Effet côté client

answer.delta

Bloc, révision de base et
séquence de fragment.

Ajoute du texte provisoire. Ignore les doublons,
les fragments périmés et ceux reçus après
clôture.

answer.revised

Base, nouvelle révision, état et
blocs complets avec citations.

Remplace ensemble le délai, sa conclusion et
la citation v42.

answer.invalidated

Base, nouvelle révision, blocs à
retirer et motif public.

Retire les blocs et citations révoqués.

answer.closed

Révision finale et état de
clôture.

Clôt le flux sur le dernier état autorisé.

Tracer les dépendances et le changement d’état

01

Gardez les dépendances et les preuves par bloc. Le contrôle reprend le flux ou le clôture. À expiration,
clôturez en mode « à vérifier ». Après révocation, clôturez comme invalidée.

Publier texte, citations et état en une transaction

02

Vérifiez la base, la publication et les droits. Revalidez les preuves de toute la révision sur la cible. Retirez
les conclusions sans preuve. Persistez l’état et l’événement avant diffusion. Une base dépassée bloque
l’écriture.

Reprendre depuis un état autorisé

03

En cas de trou ou de base différente, masquez les blocs concernés et rechargez un instantané autorisé
avec son curseur. Recontrôlez les droits au rejeu. L’invalidation s’applique à réception. Les copies déjà
reçues échappent à cette opération.
WHATWG · Curseur de reconnexion

TESTS DU PROTOCOLE

Après la révision 2, livrez un fragment de la base 1 puis un doublon. Simulez une révocation hors connexion. À
la reprise, vérifiez le retrait du texte et de la citation.
MODULE SUIVANT · TESTER SOUS CHARGE

SOMMAIRE

GROWTHSYSTEMES / PROTOCOLE DE RÉVISION

20

### Page 21

GROWTHSYSTEMES / AI ENGINEERING

MODULE 05 · CHARGE

TESTER LE CHAT
PENDANT LES IMPORTS.
Le test doit reproduire une correction visible pendant que d’autres demandes et imports
continuent. Fixez les points de panne pour pouvoir comparer deux exécutions.
PROFIL DE DÉPART EN PRÉPRODUCTION

Reprenez le jeu v41/v42 avec un compte public et un compte support. Comme exemple, lancez 5 chats par
seconde pendant 3 minutes sans import, puis 3 minutes au même débit avec 2 imports concurrents. Gardez
le corpus, la taille des lots et le modèle identiques. Réinitialisez v41 avant chaque scénario d’injection.

Forcer deux publications concurrentes

01

Préparez deux générations depuis v41. Publiez d’abord celle qui contient les 14 jours. Le second import
porte sur les échanges en magasin. Sa tentative doit échouer sur la condition de bascule, puis repartir
de la base active. Vérifiez les versions lues et l’absence de signal pour la tentative rejetée.

Couper au point où l’issue est incertaine

02

Arrêtez un worker après l’écriture du premier lot, avant son acquittement. La version active doit rester
complète. Vérifiez après reprise les identifiants uniques et le manifeste. Retardez puis rediffusez le
signal de publication.

Vérifier ce que voit le navigateur

03

Sur un chat témoin, retenez la fin de B2 jusqu’à ce que 30 jours soit visible. Publiez v42, libérez le bloc,
puis coupez le flux avant la correction. À la reconnexion, vérifiez 14 jours, la conclusion mise à jour, la
citation v42 et l’absence du passage réservé au support.

CONTRÔLER LA CHARGE RÉELLEMENT ENVOYÉE

Dans k6, un débit d’arrivée imposé garde le rythme de départ des demandes indépendant du
temps de réponse. Comparez le débit prévu au débit atteint et relevez dropped_iterations. Si des
départs manquent, séparez la saturation du générateur de celle du service avant de conclure.

POUR AGIR

k6 · Imposer le débit

k6 · Compter les départs perdus

SUITE · MESURER TROIS DÉLAIS DISTINCTS

SOMMAIRE

GROWTHSYSTEMES / CHARGE

21

### Page 22

GROWTHSYSTEMES / AI ENGINEERING

MODULE 05 · MESURES

MESURER L’ATTENTE,
LA PUBLICATION ET LA CORRECTION.
Un premier texte rapide peut masquer un import bloqué. Une publication rapide peut
masquer une correction jamais affichée. Mesurez chaque intervalle au point où il devient
observable.
Budgets d’exemple · à calibrer sur le corpus et le trafic réels

Délai observé

Départ et arrivée

Exemple
p95

Premier fragment de texte
visible

Envoi de la question → premier texte de réponse dans le
navigateur.

≤ 800 ms

Publication

Dépôt accepté → commit qui active l’index complet.

≤ 20 s

Correction

Commit pertinent → révision et citation visibles dans le chat.

≤3s

Mesurer côté lecteur

01

Horodatez l’apparition du texte et l’application de la révision dans le navigateur. L’arrivée des entêtes HTTP ou d’un signal de connexion ne mesure pas le premier texte visible. Pour les durées
entre serveur et navigateur, synchronisez les horloges ou mesurez les segments séparément et
indiquez l’écart de mesure.

Isoler le segment qui dépasse

02

Corrélez les traces de dépôt, commit, fin de bloc, recherche, révision et rendu par identifiants
techniques. Si la correction ralentit, mesurez d’abord l’attente jusqu’à la fin du bloc, puis la
recherche et le transport. Relevez les durées en histogrammes et comparez le p95, le seuil sous
lequel tombent environ 95 % des durées observées.
OpenTelemetry · Relier les opérations asynchrones

OpenTelemetry · Enregistrer les durées

Playwright · Attendre le texte visible

CRITÈRE DE PASSAGE

Les trois budgets sont tenus sous le débit annoncé. Comptez séparément les publications et
corrections attendues qui expirent, même si elles n’ont aucune durée de succès. Exigez zéro
correction manquée dans les scénarios injectés. Une fuite de droits, une version partielle ou une
correction incohérente bloque la validation.
SUITE · FIXER DES OBJECTIFS SUR UN TRAFIC REPRÉSENTATIF

SOMMAIRE

GROWTHSYSTEMES / MESURES

22

### Page 23

GROWTHSYSTEMES / AI ENGINEERING

MODULE 05 · SLO

FIXER DES OBJECTIFS
SUR UN TRAFIC REPRÉSENTATIF.
Le test à 5 chats par seconde isole les pannes. Pour décider d’un déploiement, rejouez
aussi un corpus et un trafic qui ressemblent à la production, avec des résultats ventilés
par scénario.
PROFIL ILLUSTRATIF À REMPLACER PAR DES MESURES

Exemple : 10 000 documents et 200 000 passages, avec tableaux multipages, historiques et droits mixtes.
Trafic : 70 % de questions publiques courtes, 20 % de reformulations longues, 10 % de support. Après
échauffement, rejouez le débit nominal et le pic observés, avec et sans imports. Figez lots, simultanéité,
durée, caches, versions et moyens du générateur.

Cible illustrative · 99 % de succès par parcours sur 28 jours glissants

Parcours

Dénominateur et résultat attendu

Premier texte

Toutes les questions valides. Comptez les premiers textes visibles sous 800 ms et
les échecs avant affichage.

Publication

Tous les dépôts admissibles acceptés. Comptez les dépôts inclus dans une
génération complète active sous 20 s et les publications manquées.

Correction

Toutes les réponses témoins où une règle applicable change avant la clôture.
Comptez les révisions visibles et correctes sous 3 s, avec leur citation. Comptez
aussi les corrections absentes.

Lire une distribution et un taux de succès

01

Publiez volume, p50, p95, p99 des durées observées, taux sous le seuil et taux d’échec. Exemple fictif sur
100 corrections : 94 sous 3 s, quatre tardives, deux absentes. Le résultat est 94 %. La cible de 99 %
autorise un seul écart.

Tracer l’attente jusqu’au rendu

02

Tracez commit → fin de bloc → recherche → décision → régénération → persistance → transport →
rendu. Conservez les identifiants, temps SQL, statuts d’upsert, versions et repères de preuves. Excluez les
contenus interdits des traces. Contrôlez le débit injecté et séparez nominal, pic, index indisponible et
révocation.

DÉCIDER SUR LES RÉSULTATS

Rapportez les distributions par profil et réexécutez après correction du segment en cause. Exigez zéro fuite,
index partiel ou réponse incohérente dans les scénarios injectés. Recalibrez les seuils avec le trafic et les
priorités métier.
Google SRE · Calculer un objectif et un budget d’erreur

SOMMAIRE

GROWTHSYSTEMES / DIMENSIONNEMENT ET SLO

23

### Page 24

GROWTHSYSTEMES / AI ENGINEERING

ANNEXE · IMPLÉMENTATION

QUI DÉCIDE DE CE QUE LE CHAT AFFICHE ?
PostgreSQL désigne la génération active. Le document approuvé porte la règle. Le code métier vérifie si elle s’applique à
la commande. Le modèle formule et cite la décision.
A · Préparer et publier v42

Stockage immuable
PDF / API / CDC

API ingestion

Qdrant 1.20
Collection candidate v42

Workers
Docling · passages ·
embeddings

Non

Quarantaine / reprise

Oui

Publication CAS + outbox

Manifeste et
tests valides ?

PostgreSQL
Tâches · version active ·
outbox

Signal de publication
B · Rechercher et corriger le bloc
Lit version et droits · écrit
révision + événement

PostgreSQL

Qdrant 1.20 · collection
vN
Dense + filtre F
BM25 natif + filtre F
Chat + identité

Fusion RRF ·
reclassement
Règle métier · preuve et
citation

Orchestrateur LangGraph
Épingle vN et calcule F
SSE

Client · blocs versionnés
30 → 14 jours + citation
v42

LLM · génération

Qdrant 1.20 · Requête filtrée · Alternative Elasticsearch
SUITE · CHOISIR LE MOTEUR ET GARDER LES CONTRATS

SOMMAIRE

GROWTHSYSTEMES / IMPLÉMENTATION

24

### Page 25

GROWTHSYSTEMES / AI ENGINEERING

ANNEXE · STACK

SÉPARER LA RECHERCHE
DE LA DÉCISION MÉTIER.
Point de départ : Qdrant 1.20, avec recherche vectorielle et BM25 natif dans la même
collection. Ajoutez Elasticsearch pour le lexical si vos analyseurs ou vos mesures le
justifient.

PUBLIER UNE VERSION COMPLÈTE

SERVIR UNE DÉCISION ET SA PREUVE

PDF, API ou capture de changements (CDC) → API →
stockage immuable et tâche PostgreSQL → Docling,
découpage et embeddings → index candidat. Si le
manifeste ou les tests échouent, mettre en quarantaine.
Sinon, basculer le pointeur si la version attendue est
encore active (CAS) et écrire le signal dans la même
transaction.

Identité → version et droits → recherche hybride sur la
génération épinglée → reclassement, validation métier
et citations → génération. À la fin d’un bloc,
l’orchestrateur vérifie les publications. Il persiste
révision et événement avant diffusion. Le client reçoit
fragments, révision ou invalidation selon l’état.

Une stack pour le cas 30 → 14 jours

Couche

Outils

Responsabilité

API et flux

FastAPI, asyncio, SSE

HTTP asynchrone et événements du chat.

Ingestion

Docling, workers Python

Extraction structurée avec provenance.

Tâches durables

PostgreSQL, SKIP LOCKED

Réservation des tâches et reprise.

Qdrant 1.20 · Elasticsearch facultatif

Vecteurs, filtres de droits et BM25 natif. Index
lexical Elasticsearch en option.

LangGraph

Graphe, état, checkpoints et streaming.

Fonctions typées, SQL ou moteur de
règles

Canal, pays, date d’effet, priorité.

OpenTelemetry, LangSmith ou équivalent

Traces distribuées et évaluations.

pytest, Hypothesis, k6, Playwright

Propriétés, pannes, charge et interface.

Recherche
Orchestration
Règles
Observation
Tests

QUAND AJOUTER ELASTICSEARCH

Comparez sur les mêmes passages autorisés les identifiants exacts, les synonymes et les
reformulations. Mesurez Recall@k, p95, coût de double indexation et délai de publication. Avec
deux moteurs, une génération attend la validation des deux. Voir les profils Elasticsearch.
Qdrant · Recherche hybride

Qdrant · Version 1.20.0

Elastic · Score BM25

Elastic · Analyse du texte

SUITE · ÉPINGLER ET FILTRER AVEC QDRANT

SOMMAIRE

GROWTHSYSTEMES / STACK

25

### Page 26

GROWTHSYSTEMES / AI ENGINEERING

ANNEXE · RECHERCHE

ÉPINGLER LA COLLECTION.
FILTRER AVANT LE CLASSEMENT.
Dans Qdrant, un point porte les vecteurs du passage et son payload, les champs qui
décrivent son accès et sa provenance. Le chat épingle la collection concrète
correspondant à la publication v41 ou v42.

Construire et vérifier la collection candidate

01

Créez les index de payload sur tenant_id, public et group_ids avant de charger les points. Utilisez des
UUID de passage déterministes et des upserts rejouables avec wait=true. Fermez les écritures et attendez
les opérations en vol. Parcourez la collection avec scroll, comparez IDs et empreintes au manifeste, puis
testez les requêtes filtrées avec les réglages de lecture du service. En répliqué, testez aussi la perte d’un
nœud.

Publier une seule génération

02

Enregistrez la collection Qdrant et, en mode mixte, l’index lexical Elasticsearch dans le même pointeur
PostgreSQL. Bascule CAS et outbox après validation. Gardez les noms concrets pendant la requête, y
compris si un alias change. Une cible manquante ou en retard bloque la publication.

Appliquer les droits dans chaque branche

03

Le serveur calcule F à partir du tenant et des droits courants : passage public ou groupe autorisé, révocations
exclues. Passez F aux deux prefetch, dense et BM25, puis fusionnez par RRF dans Qdrant. Si Elasticsearch
fournit le lexical, traduisez F en bool.filter et fusionnez côté service par ID de passage. En cas d’échec
d’une branche, suspendez la décision. Revérifiez les droits avant de reclasser les passages, de transmettre
les preuves au modèle et de les diffuser.

LE LEXICAL EN 1.20.0 · 22 OCTOBRE 2026

Indexez passage_text en text avec le score BM25 activé. La branche lexicale envoie query: {text:
question} et using: "passage_text". Le score vient de l’index texte. Les vecteurs sparse restent

disponibles.

MÊME FILTRE CÔTÉ SERVEUR, DANS LES DEUX MOTEURS

F = tenant autorisé ET (public OU groupe autorisé) ET passage non révoqué

REJOUER LE CAS 30 → 14 JOURS

Sur v42, une commande web FR du 6 novembre obtient 14 jours et la citation retours-r2. Le passage
fraude-r1 reste réservé au support. Avec deux moteurs, interrompez l’indexation lexicale de v42 : le pointeur

reste sur v41. Le code métier tranche la date d’effet et les exceptions dans les deux modes.
Qdrant · Index du payload

Qdrant · Upsert et scroll

Qdrant · API de recherche

Qdrant · BM25 natif

SUITE · EXPLORER L’ALTERNATIVE ELASTICSEARCH

SOMMAIRE

GROWTHSYSTEMES / QDRANT ET ELASTICSEARCH

26

### Page 27

GROWTHSYSTEMES / AI ENGINEERING

ANNEXE · ALTERNATIVE

Elasticsearch

GARDER LE LEXICAL
DANS ELASTICSEARCH.
Si votre corpus bénéficie d’analyseurs, de synonymes ou d’une recherche exacte déjà
réglés dans Elasticsearch, comparez ces deux profils au Qdrant seul.

ELASTICSEARCH SEUL

QDRANT DENSE + ELASTICSEARCH BM25

Stockez texte et vecteur dans le même index concret.
Lancez match sous bool.must, avec F dans
bool.filter. Appliquez le même F dans knn.filter.
Fusionnez les rangs par RRF côté service, ou avec le
retriever natif si votre offre le permet.

Gardez les vecteurs dans Qdrant et le lexical dans
Elasticsearch. Épinglez ensemble les deux cibles
concrètes dans PostgreSQL. Traduisez F dans chaque
moteur. Fusionnez côté service par identifiant commun
de passage et gardez la citation de la génération.

Elastic · Filtrer le lexical

Elastic · Filtrer kNN

Elastic · RRF

Écrire puis sceller l’index

01

Rejouez _bulk avec les mêmes IDs et vérifiez chaque action. Après acquittement de tous les lots,
appliquez /{index}/_block/write et vérifiez le résultat du _refresh.

Valider le manifeste et publier

02

Ouvrez un PIT et parcourez l’index avec search_after trié par _shard_doc. Réutilisez le dernier PIT et
comparez IDs et empreintes recalculées au manifeste. Exigez zéro shard en erreur, timed_out=false et
allow_partial_search_results=false, puis fermez le PIT. En profil mixte, validez les deux cibles avant
le commit PostgreSQL. Si vous utilisez aussi un alias, vérifiez le résultat de chaque action.
Écrire les lots

Sceller

Rafraîchir

Refuser le partiel

Parcourir le PIT

Basculer un alias

MÊME PREUVE ATTENDUE

Rejouez 30 → 14 jours avec retours-r2 cité sur v42 et fraude-r1 absent pour le public. Comparez le rappel,
le p95 et le délai de publication sur le même corpus.
SUITE · COMPARER QUATRE ARCHITECTURES

SOMMAIRE

GROWTHSYSTEMES / ALTERNATIVE ELASTICSEARCH

27

### Page 28

GROWTHSYSTEMES / AI ENGINEERING

ANNEXE · COMPARATIF

COMPARER QUATRE ARCHITECTURES.
Dans le guide, publier v42 rend les 14 jours consultables. Corriger les 30 jours déjà
affichés demande une révision du texte et de sa citation.
RETOUR D’INGÉNIERIE · 2024–2025

ARCHITECTURE PRODUIT · 2026

Uber · Genie et EAg-RAG

Salesforce · Trusted Context

Cas. Copilote Slack d’astreinte. Spark prépare les
documents et les embeddings. Le service de
connaissance interroge l’index vectoriel.

Cas. Data 360 prépare un contexte pour Agentforce
et des agents tiers. À chaque tour, il identifie la
demande, planifie les accès, réconcilie les preuves,
applique les droits, assemble le contexte et apprend à
partir de traces validées.

Sur plus de 100 questions d’experts, Uber rapporte
une hausse de 27 % de la part de réponses
acceptables et une baisse de 60 % des conseils
incorrects par rapport au RAG traditionnel.
Dans le guide. Tester les tableaux avant indexation et
faire juger les réponses par des experts.

Dans le guide. Fournir au modèle les preuves
autorisées, à jour et applicables, dans un budget de
contexte.

Salesforce Engineering · Agrandir p. 30
Uber Engineering · Agrandir p. 29

Genie · Article 2024

Schéma Genie

EAg-RAG · Article 2025

Figure 1 originale

Article d’ingénierie

Moteur de contexte

Architecture Data 360

ARCHITECTURE DE RÉFÉRENCE · 2026

ARCHITECTURE DE RÉFÉRENCE · 2024

Google Cloud · Vector Search

AWS · Streaming de données

Cas illustré. Recherche dans des contrats et dossiers
internes. L’architecture sépare ingestion et service du
chat.

Cas illustré. Les changements en base alimentent le
RAG. AWS montre la capture par DMS ou Debezium,
le transport par Kinesis ou MSK, puis le traitement par
Glue ou Flink. Les cibles incluent Aurora PostgreSQL
avec pgvector et OpenSearch.

Google Cloud · CC BY 4.0 · Vue détaillée p. 31

Dans le guide. Suivre le changement jusqu’à la
version consultable. Mesurer ensuite le délai distinct
qui mène à la correction visible.

Dans le guide. Comparer Vector Search managé,
base relationnelle et composants open source.

AWS Architecture Diagrams · Agrandir p. 32

Architecture officielle

Alternatives

Architecture officielle

Schéma original

TEST COMMUN À REPRENDRE

Publiez v42 pendant que le chat affiche 30 jours. Vérifiez la date d’effet, puis que 14 jours, la
conclusion et la citation v42 apparaissent ensemble.

SOMMAIRE

GROWTHSYSTEMES / COMPARATIF

28

### Page 29

GROWTHSYSTEMES / AI ENGINEERING

COMPARATIF · UBER

DE GENIE À EAG-RAG.
Genie relie le service de connaissance au copilote Slack. EAg-RAG détaille ce que la
préparation des tableaux change avant la recherche.

Uber Engineering · Genie (2024), figure 3

Uber Engineering · EAg-RAG (2025), figure 1

COMPARATIF

GROWTHSYSTEMES / FIGURES OFFICIELLES

29

### Page 30

GROWTHSYSTEMES / AI ENGINEERING

COMPARATIF · SALESFORCE

DE DATA 360 À L’AGENT.
Le premier schéma situe le moteur dans Data 360. Le second suit l’assemblage des
preuves et le retour des traces lors d’une exécution.

Salesforce Engineering · Architecture détaillée de Data 360 (2026)

Salesforce Engineering · Trusted Context à l’exécution (2026)

COMPARATIF

GROWTHSYSTEMES / FIGURES OFFICIELLES

30

### Page 31

GROWTHSYSTEMES / AI ENGINEERING

COMPARATIF · GOOGLE CLOUD

INGESTION ET SERVICE
SUR DEUX CHEMINS.
À gauche, Cloud Storage, Pub/Sub et Cloud Run préparent les documents. À droite, le
chat interroge Vector Search avant de générer la réponse.

Google Cloud Architecture Center · Architecture détaillée (2026) · CC BY 4.0

COMPARATIF

GROWTHSYSTEMES / FIGURES OFFICIELLES

31

### Page 32

GROWTHSYSTEMES / AI ENGINEERING

COMPARATIF · AWS

DU CHANGEMENT SOURCE
À L’INDEX CONSULTABLE.
Lisez de gauche à droite : la capture détecte la modification en base, les services de
streaming la transportent et le traitement prépare les données de recherche.

AWS Architecture Diagrams · Streaming de données pour le RAG (2024)

REPÈRE POUR LE CAS 30 → 14 JOURS

Le flux propage le changement jusqu’à la recherche. Dans notre cas, PostgreSQL publie ensuite la
génération validée, puis le chat révise le délai visible avec sa citation.

COMPARATIF

GROWTHSYSTEMES / FIGURES OFFICIELLES

32

### Page 33

GROWTHSYSTEMES / AI ENGINEERING

PROCHAINE ÉTAPE

RELIER LE CHAT
AUX DOCUMENTS MÉTIER.
Découvrez Ontologie pour relier vos documents, vos règles métier et vos droits
d’accès aux usages de vos agents IA.

DÉCOUVRIR NOTRE PLATEFORME

growthsystemes.com

SOMMAIRE

GROWTHSYSTEMES / ONTOLOGIE

33
