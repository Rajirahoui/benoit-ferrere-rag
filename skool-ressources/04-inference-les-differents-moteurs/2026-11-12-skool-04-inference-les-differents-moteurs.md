Source : https://www.skool.com/growthsystemes/classroom/5a70d875?md=af36347cbc1f443db76c5f2be41334cc

---
type: ressource-skool
title: "Inférence & les différents moteurs"
section: "Ressources"
communaute: "growthsystemes (Skool) — cours Ressources"
video: "https://www.youtube.com/watch?v=oPZrp2eXow4"
duree_video: 1m22s
capture: 2026-11-12
pdf: [Moteurs-inference-LLM.pdf]
tags: [skool, raw, ressource]
---

# Inférence & les différents moteurs

> Ressource brute — couche `raw/`, **immuable**. Texte sous la vidéo + contenu des PDF joints (pdftotext).
> Citation dans le wiki : `(source: [[2026-11-12-skool-04-inference-les-differents-moteurs]] p. N)`

---

## Texte sous la vidéo

_(aucun texte sous la vidéo)_

---

## PDF : Moteurs Inférences LLM

Fichier : [Moteurs-inference-LLM.pdf](Moteurs-inference-LLM.pdf) · 18 pages

### Page 1

Growthsystemes

MOTEURS
D’INFÉRENCE
LLM
GUIDE TECHNIQUE · SEPTEMBRE 2026

Fonctionnement et cas d’usage
Ollama

llama.cpp

vLLM

SGLang

Pourquoi le premier token tarde, ce qui
remplit la VRAM et comment plusieurs
requêtes partagent un GPU.

PANORAMA MATÉRIEL VÉRIFIÉ LE 11 SEPTEMBRE 2026

TensorRT-LLM

Comprendre les mécanismes avant de
choisir un moteur. Du modèle local au
service d’inférence partagé.

### Page 2

Growthsystemes

MODE D’EMPLOI

Sommaire
LE PARCOURS

Comprendre ce que fait le moteur, puis choisir ce qu’il faut mesurer
sur votre application.
01

02

03

04

05

06

07

08

09

10

Vocabulaire
Prefill, decode et VRAM

03
04–05

Écosystème et matériel
Ollama
llama.cpp

06–07
08
09

vLLM
SGLang

10–11
12–13

TensorRT-LLM
Comparer sur votre charge

14–15
16

Pour aller plus loin

17–18

Ce que vous saurez expliquer

Le cas suivi

Pourquoi le premier token tarde, pourquoi la
mémoire augmente avec les contextes et
comment des requêtes différentes partagent
les mêmes ressources.

Un assistant interne passe d’une demande
isolée à plusieurs demandes simultanées, puis
à de longs documents et à des instructions
répétées. Ce scénario est pédagogique, sans
benchmark client inventé.

02

### Page 3

Growthsystemes

VOCABULAIRE

Les mots du guide
LES REPÈRES

Chaque terme décrit une ressource, un calcul ou une contrainte
observable.

Inférence
Poids
Token
Contexte
GPU / VRAM
KV cache
Quantification
Batch / débit

Utiliser un modèle entraîné pour calculer une sortie à partir d’une entrée. Ici,
un LLM, ou grand modèle de langage, produit une réponse textuelle. Ses
poids ne sont pas réentraînés à chaque demande.
Les valeurs numériques apprises pendant l’entraînement. « 8B » désigne
environ huit milliards de paramètres. Leur nombre et leur précision
déterminent une grande partie de l’espace nécessaire pour charger le
modèle.
Une unité manipulée par le modèle : souvent un morceau de mot, parfois un
signe. Un token n’équivaut pas à un mot. L’entrée, appelée prompt, et la
réponse suivent le découpage propre au modèle.
Les tokens que le modèle peut prendre en compte : instructions, documents,
historique et génération en cours. Un long contexte demande du calcul et
des états mémoire, même si la question finale est courte.
Le GPU est un processeur adapté aux calculs parallèles. Sa mémoire dédiée,
la VRAM, accueille notamment les poids et les états des requêtes. Sa
capacité indique ce qui tient en mémoire. Sa bande passante indique à
quelle vitesse les données peuvent circuler.
Les clés et valeurs, Keys et Values, calculées pour l’attention. Ce mécanisme
relie un token aux positions pertinentes du contexte. Conserver ces états
évite de les recalculer à chaque étape. Le cache ne contient pas des
réponses prêtes à copier.
Représenter certains nombres avec moins de bits. Cela peut réduire
mémoire et transferts, avec une qualité et une vitesse à vérifier. Un format 4
bits ne divise pas automatiquement toute la consommation du service par
quatre.
Un batch regroupe du travail pour plusieurs requêtes. Le débit mesure la
quantité produite par unité de temps. La latence mesure l’attente d’une
requête. Améliorer le débit total peut augmenter l’attente individuelle.
03

### Page 4

Growthsystemes

FONDATIONS

Prefill et decode
EXÉCUTION

Une réponse qui commence tard et une réponse qui s’écrit
lentement n’ont pas forcément le même problème.

Lire le contexte

Produire la suite

L’ordonnanceur choisit quelles requêtes
avancent sur le GPU. Le modèle reçoit l’entrée
en tokens. Pendant le prefill, il traite les
positions de cette entrée et calcule les états
qui serviront à l’attention. Ces états sont
conservés dans le KV cache. Les positions du
prompt peuvent être calculées en parallèle,
avec un masque causal qui empêche de
regarder les tokens suivants.

Le decode fait avancer la réponse. À chaque
étape standard, le token précédent et les états
déjà conservés permettent de calculer le
suivant. Puis les nouveaux états rejoignent le
cache.

Un long document ajoute donc du calcul avant
la première réponse. Cette phase sollicite
souvent fortement la capacité de calcul du
GPU. Un préfixe déjà en cache peut éviter une
partie de ce travail.
Application

À faible batch, cette phase est souvent limitée
par la vitesse de lecture de la mémoire. La
réponse d’une requête reste une chaîne de
dépendances, même si le GPU traite plusieurs
requêtes ensemble. Le régime change avec le
batch, le modèle et la longueur du contexte.

Ordonnanceur
Prompt

GPU + modèle

Attente possible
Admission

Premier token

PREFILL

Tokens suivants

DECODE ↻

Ordre simplifié, modèle déjà chargé. Les distances ne mesurent pas la durée.

Le délai avant le premier token inclut plus que le prefill. File d’attente, réseau, préparation et
éventuel chargement à froid comptent aussi. Découper le prefill en morceaux peut préserver les
générations en cours. Le décodage spéculatif propose plusieurs tokens puis les vérifie, avec un
gain qui dépend de leur taux d’acceptation.
NVIDIA · Métriques de latence · Prefill et decode

04

### Page 5

Growthsystemes

FONDATIONS

Ce qui remplit la VRAM
MÉMOIRE

Le modèle reste le même. Les requêtes changent la quantité d’états
à conserver.

Même capacité,
quatre états

Scénario illustratif. Largeurs non mesurées
sur la carte.

1. Modèle chargé
RTX PRO 6000 Blackwell
Server Edition

96 Go

Mémoire GDDR7 ECC · GPU NVIDIA Blackwell

Les poids occupent une place relativement stable
tant que le même modèle reste chargé avec la même
précision. À titre de calcul, 8 milliards de paramètres
en flottants sur 16 bits (FP16), à deux octets par
paramètre, représentent environ 16 Go de poids
seuls.
Il faut encore de l’espace pour le KV cache, les
calculs temporaires et les allocations du moteur. Le
contexte initial remplit déjà une partie du KV pendant
le prefill. La génération l’allonge ensuite. Plusieurs
requêtes actives cumulent leurs besoins, avec des
variations selon l’architecture du modèle et la
politique de cache.
Le poids du modèle ne suffit donc pas à
dimensionner le service. Un assistant qui lit un
dossier de trente pages ne demande pas les mêmes
ressources qu’une question courte. Le nombre de
requêtes admises dépend aussi de ce contexte et de
la longueur de sortie.

2. Prompt traité
3. Réponse plus longue
4. Autre requête active
Poids

KV utilisé

Travail et moteur

Pool KV libre
Non réservé

Réservé ≠ utilisé

Le moteur peut réserver un espace KV, ou
pool, au démarrage. L’outil de suivi nvidiasmi peut afficher une occupation stable
pendant que les tokens le remplissent.

Un prompt long démarre
plus haut

À modèle et politique identiques, plus de
tokens d’entrée exigent plus d’états KV.
Réutiliser un préfixe ou ne conserver que
les positions récentes peut modifier cette
relation.
NVIDIA · Fiche RTX PRO 6000 Server
vLLM · Budgets mémoire
05

### Page 6

Growthsystemes

CARTOGRAPHIE

Les familles d’outils
ÉCOSYSTÈME

Un moteur exécute le modèle. D’autres fonctions gèrent les fichiers,
les requêtes ou le déploiement. Un même outil peut en réunir
plusieurs.

Exécuter près
de la machine

Ollama
llama.cpp
MLX-LM

Servir une
charge partagée

Exécuter sur processeur généraliste (CPU) ou GPU,
avec fichiers de modèles GGUF.
Faire fonctionner des modèles de langage dans
l’environnement Apple avec MLX.
Ordonnancer les requêtes et gérer leur KV cache
pour utiliser le matériel.

TensorRT-LLM

Distribuer
et exploiter

Gérer et charger les modèles, avec une interface
d’appel pour les applications (API).

Optimiser l’exécution et réutiliser les préfixes dans
les charges répétitives.
Optimiser les calculs et le service d’inférence des
LLM sur matériel NVIDIA.

Triton Inference Servir des modèles via plusieurs moteurs
d’exécution. À distinguer du langage Triton, qui sert
Server
à écrire des programmes de calcul GPU.
NVIDIA NIM

Distribuer des services d’inférence configurés. Le
moteur sous-jacent dépend du produit et de sa
version.

Ces groupes décrivent des usages.
Ils ne forment pas des catégories étanches.
llama.cpp propose aussi un serveur. Ollama
peut traiter des demandes parallèles. vLLM et
SGLang exposent des API. Les outils proches
de la machine ne sont pas réservés à un usage
personnel.
MLX-LM · Triton · Architecture · NIM · Présentation

Pour un service partagé, la question devient :
quel matériel, quel modèle, quels contextes et
quelle latence sous charge ? Le panorama
suivant donne les repères matériels avant de
détailler les moteurs.
06

### Page 7

Growthsystemes

MATÉRIEL · 11/09/2026

Panorama GPU
CAPACITÉ, ÉCHELLE ET COÛT

Sept repères individuels. Les systèmes à plusieurs GPU et les déploiements 2026
restent distingués.
GPU / configuration

Mémoire GPU

Location USD/h*

NVIDIA L4

24 Go

0,49 · 1×

RTX PRO 6000

96 Go GDDR7

2,09 · 4,3×

H100 SXM

80 Go HBM3

3,49 · 7,1×

H200 SXM

141 Go HBM3e

4,59 · 9,4×

B200

180 Go HBM3e

6,79 · 13,9×

B300

288 Go nominaux**

7,89 · 16,1×

AMD MI355X

288 Go HBM3E

Non comparé

CARTES PCIe

Repère compact
Blackwell Server Edition
ACCÉLÉRATEURS DE CENTRE DE DONNÉES

Génération Hopper
Hopper, mémoire accrue
Blackwell, configuration HGX
Blackwell Ultra
Architecture CDNA 4

* Runpod · Pods, Secure Cloud, à l’heure, relevé le 11/09/2026. Ratios calculés avec L4 = 1. Offres avec CPU/RAM
différents, stockage en supplément. Le tarif « RTX Pro 6000 » n’explicite pas son édition. Ce sont des prix de location,
pas d’achat ni de performance par token.
** B300 : 288 Go nominaux NVIDIA, mais 270 Go exposés sur l’offre CoreWeave. Vérifier la mémoire utilisable de
l’offre choisie.

Déploiements 2026

Changer d’échelle

Rubin : 288 Go HBM4. Production et racks chez
partenaires confirmés en août 2026. MI455X :
432 Go HBM4. Lancé en juillet avec Helios en
production. L’accès cloud public à la demande
n’est pas établi ici pour ces deux références.

GB200 Superchip : deux GPU et un CPU Grace.
GB300 NVL72 : un rack de 72 GPU et 36 CPU. Ne
pas comparer leur mémoire agrégée à celle d’une
carte, ni additionner RAM CPU et mémoire GPU
comme un espace sans coût de communication.

H100 · MI355X · Rubin · MI455X · GB300

07

### Page 8

Growthsystemes

MOTEURS · 1/5

Ollama

MODÈLES, EXÉCUTION ET API

Démarrer un modèle et le rendre
accessible à une application.
Pour essayer un assistant interne, le premier obstacle
est souvent pratique : récupérer le bon modèle, le
charger et lui envoyer une requête. Ollama rassemble
ces opérations derrière une commande et une interface
de programmation, ou API. Le développeur peut tester
depuis le terminal, puis appeler le même service depuis
son application.

Le modèle a un cycle de vie

Une requête arrive pour un modèle donné. S’il est déjà
résident en mémoire, l’exécution peut commencer
après admission. Sinon, Ollama doit le charger. Ce
démarrage à froid peut expliquer une première
demande bien plus lente que les suivantes. La durée de
maintien en mémoire dépend de la configuration et des
paramètres de la requête.
Une fois le modèle disponible, il reste à traiter le prompt
et à générer la réponse. Ollama simplifie le lancement,
mais le coût du contexte et de la génération demeure.
Un prompt plus long et des requêtes simultanées
demandent davantage de mémoire.

Quand l’utiliser

Prototypage, expérimentation locale, outil individuel ou
service interne dont la charge reste compatible avec la
machine. Ollama peut traiter plusieurs demandes en
parallèle selon les ressources et sa configuration. Il ne
faut donc pas le représenter comme un système
obligatoirement « une requête à la fois ».
Comparer une requête à froid, une à chaud, puis
plusieurs demandes représentatives. Pour un service
partagé, vérifier l’attente, les erreurs sous charge, la
protection de l’accès et la supervision. Ces contraintes
déterminent son adéquation à l’entreprise.

Un appel, deux
situations
Appel / commande
Modèle déjà
en mémoire ?
Non

Oui

Charger si possible
Exécuter
Réponse progressive
Si la capacité manque, une demande
peut attendre ou être refusée. Le
chargement n’a pas lieu à chaque
appel.
$ ollama run llama3.2

Exemple de commande, pas un benchmark
exécuté.
Ollama · FAQ, mémoire et requêtes
parallèles
08

### Page 9

Growthsystemes

MOTEURS · 2/5

llama.cpp
EXÉCUTION PORTABLE

Adapter le modèle à la machine
disponible.
llama.cpp exécute des modèles en C/C++ sur différents
matériels : CPU, GPU ou ordinateurs Apple. Il permet de
régler le compromis entre mémoire, calcul et qualité,
notamment quand la VRAM est limitée.

Fichier, précision, exécution

Un cas hybride

GGUF contient les poids et les métadonnées de
chargement. Quantifier certains poids réduit leur
nombre de bits, donc l’espace et les données à
déplacer. Le gain dépend des programmes de calcul
GPU, ou kernels, disponibles. La qualité peut changer.

GGUF

Choisir un fichier plus petit exige de vérifier les tâches
qui comptent. Une différence peu visible en
conversation générale peut compter dans une
extraction de données ou un raisonnement métier.
Comparer le modèle quantifié à une référence sur les
mêmes exemples.

Mémoire système
Une partie des couches

Partager CPU et GPU

Quand tout le modèle ne tient pas sur le GPU, une
partie des couches peut y être déportée. Le reste utilise
le CPU et la mémoire système. Les calculs suivent les
dépendances du réseau, sans produire deux réponses
séparées.
Le gain est limité si le travail restant sur CPU ou les
transferts dominent. CPU seul et déport complet sur
GPU sont aussi possibles. Sur les machines Apple à
mémoire unifiée, CPU et GPU partagent la mémoire. Le
budget diffère donc d’un GPU à VRAM dédiée.

CPU

Activations

GPU

VRAM
Couches déportées
Pointillés : placement des poids. Trait
plein : passage d’activations, les
résultats intermédiaires d’une couche.
llama.cpp · Matériel et quantification
Serveur et batching

llama.cpp propose aussi un serveur avec batching
continu. Pour un usage local ou partagé, tester prefill,
génération et qualité avec le fichier, le moteur matériel
et la répartition utilisés.
09

### Page 10

Growthsystemes

MOTEURS · 3/5 · 1/2

vLLM

ORDONNANCER LES REQUÊTES

Renouveler le travail sans attendre la
réponse la plus longue.
Dans l’assistant partagé, une demande attend dix mots
et une autre plusieurs paragraphes. Si le service
constitue un groupe fixe et attend que toutes ses
réponses soient terminées avant de le renouveler, il
retarde des demandes déjà en file.

Le batching continu

L’ordonnanceur, le composant qui choisit le travail à
exécuter, peut réévaluer le groupe aux frontières
d’exécution. Il retire les requêtes terminées et admet du
nouveau travail quand le budget de tokens et la
mémoire le permettent. Les réponses gardent chacune
leur état, même quand leurs calculs sont regroupés sur
le GPU.
Dans l’exemple, A termine alors que B et C continuent.
D peut rejoindre le service sans attendre leur fin. D doit
toutefois traiter son entrée avant de produire ses
tokens. Selon la politique, ce prefill peut être découpé
et entrelacé avec les générations en cours.
Le batching continu vise une meilleure utilisation du
service. Il ne rend pas automatiquement chaque
requête plus rapide. À forte concurrence, le débit global
peut augmenter pendant que le délai individuel se
dégrade.

Où vLLM devient utile

API de modèles, assistants partagés et nombreuses
demandes de longueurs variables. Vérifier la
compatibilité du modèle, du matériel et de la précision.
Puis mesurer attente et débit avec des arrivées
représentatives.

Une ligne par requête

Itérations symboliques. Aucune durée
ni capacité maximale mesurée.
1

2

3

A

decode

fin

·

B

decode

decode

decode

C

decode

decode

decode

D

attente

prefill

decode

D est admise sous réserve de
capacité. Son prefill n’est pas
instantané et peut occuper plusieurs
étapes.

Le compromis

Admettre plus de travail peut
augmenter les tokens produits par
seconde au total. L’utilisateur, lui,
observe son délai avant le premier
token et la régularité de sa réponse.
vLLM · Inference and serving
Ordonnancement et optimisation

La page suivante détaille la gestion du KV par blocs,
complémentaire de cet ordonnancement.
10

### Page 11

Growthsystemes

MOTEURS · 3/5 · 2/2

Le KV cache paginé
VLLM · MÉCANISME

La longueur finale d’une réponse n’est pas connue au moment où
elle commence.
Réserver à chaque requête une grande zone
contiguë, dimensionnée pour son maximum,
peut gaspiller de la mémoire. À l’inverse,
agrandir cette zone au fil de la génération peut
compliquer l’allocation. Le KV paginé organise
les états en blocs plutôt qu’en un grand espace
contigu par requête.
Une table associe les blocs logiques d’une
séquence aux blocs physiques disponibles. Le
calcul d’attention utilise cette correspondance
pour retrouver les clés et valeurs, même si les
blocs sont dispersés.

La pagination rend l’allocation plus souple. Elle
ne réduit pas à zéro la mémoire nécessaire à
chaque token. Le dernier bloc peut être
partiellement rempli et les tables ont elles aussi
un coût.
Des blocs peuvent être libérés à la fin d’une
requête, ou retenus pour réutilisation selon la
politique du moteur. « Paginé » ne signifie pas
qu’un transfert vers le disque ou le CPU est
obligatoire à chaque étape.

Trois blocs logiques, trois emplacements physiques
A · logique 1

1

2 : A1

3

B · logique 1

4 : B1

5

6

7 : A2

8

9

A · logique 2

Blocs physiques, emplacement illustratif

A1 et A2 désignent deux blocs de la même requête. B1 appartient à une autre requête. Aucun partage de blocs n’est
représenté ici.

À vérifier sous charge : requêtes actives, attente et erreurs de capacité, puis effet de contextes
plus longs. Le batching choisit le travail qui avance. La pagination organise les états nécessaires.
Aucun des deux ne crée de mémoire supplémentaire.
vLLM · Efficient Memory Management for Large Language Model Serving with PagedAttention

11

### Page 12

Growthsystemes

MOTEURS · 4/5 · 1/2

SGLang

EXPLOITER LES PRÉFIXES RÉPÉTÉS

Réutiliser le calcul d’un début de prompt
commun.
Les demandes de l’assistant interne changent, mais ses
consignes, ses descriptions d’outils et certains
documents reviennent. Recalculer ce même début de
contexte à chaque appel consomme du temps de
prefill. SGLang peut réutiliser les états d’un préfixe déjà
traité lorsque les conditions sont compatibles.

Retrouver la partie commune

Le mécanisme RadixAttention organise des séquences
de tokens dans un arbre de préfixes. Les portions
partagées forment le tronc. À la première différence, les
séquences divergent en branches. Le moteur cherche
le plus long préfixe disponible dans le cache, puis
calcule la partie manquante.
La réutilisation porte sur des états calculés pour les
mêmes tokens. Deux phrases de même sens ne
suffisent pas. Un changement tôt dans le prompt peut
supprimer une grande partie du préfixe commun. Un
modèle différent ou un cache évincé empêchent aussi
de reprendre simplement ces états.

Une économie conditionnelle

L’intérêt est élevé lorsque des préfixes longs reviennent
fréquemment. Il est plus faible si chaque demande
commence différemment. Conserver les préfixes
consomme de la mémoire qui ne peut pas être utilisée
simultanément pour une infinité d’autres états.

Exemple de charge
Un assistant conserve des consignes
stables et reçoit plusieurs questions
sur le même dossier. Les débuts
identiques peuvent partager des états.
Les questions et les réponses restent
propres à chaque demande.

Moins de prefill répété.
Une réponse toujours
à générer.

Au-delà du cache
SGLang fournit un ensemble logiciel
pour le service d’inférence. Il intègre
aussi ordonnancement, kernels et
autres optimisations selon le modèle et
la plateforme. Le prefix caching n’est
pas son exclusivité : vLLM le propose
également.
La page suivante montre le point exact
où deux prompts cessent de partager
le même calcul.
LMSYS · SGLang et RadixAttention
SGLang · Documentation

Mesurer séparément les demandes avec cache
disponible et celles qui recalculent l’entrée. Suivre le
délai initial, le taux de réutilisation et l’effet de la
concurrence. Une démonstration qui répète toujours le
même prompt peut surestimer le gain de l’application
réelle.
12

### Page 13

Growthsystemes

MOTEURS · 4/5 · 2/2

L’arbre des préfixes
SGLANG · MÉCANISME

Les requêtes A et B partagent des consignes et un document. C ne
partage que les consignes.
Instructions communes
Mêmes tokens pour A, B et C

Document commun

Mêmes tokens pour A et B

Question A

Question B

Autre document
puis question C

Lime : préfixes dont les états peuvent être réutilisés. Les blocs condensent des suites de tokens, pas des documents
retrouvés par similarité.

Lors d’une nouvelle demande

Quand la mémoire se remplit

Le moteur parcourt les tokens depuis le début
et retrouve un préfixe compatible encore
présent. Pour B, il peut reprendre les états des
consignes et du document. Il calcule ensuite la
question B, puis génère sa réponse. Pour C,
seule la partie avant le changement de
document est réutilisable.

Les états retenus ne sont pas gratuits. Le
moteur doit arbitrer entre conservation et
éviction. Un préfixe utile hier peut ne plus être
disponible au prochain appel. Il faudra alors le
recalculer.

Il ne suffit pas que deux prompts contiennent
le même document à des positions différentes.
Le mécanisme décrit ici repose sur un début
de séquence identique. Des variations de
format ou de tokens en amont peuvent
changer le résultat de cette recherche.

Un préfixe retrouvé en cache ne dispense pas
de générer la nouvelle réponse. Le gain porte
principalement sur le travail d’entrée évité. Sa
valeur dépend de la fréquence des préfixes
communs, de leur longueur et de la pression
mémoire.

Test utile : exécuter la même famille de demandes avec préfixes stables, puis avec des débuts
variables. Comparer cache froid et chaud, taux de réutilisation et délai avant le premier token.
Conserver un jeu d’exemples qui ressemble à la production.
LMSYS · RadixAttention · vLLM · Automatic Prefix Caching

13

### Page 14

Growthsystemes

MOTEURS · 5/5 · 1/2

TensorRTLLM

OPTIMISER L’EXÉCUTION NVIDIA

Réduire le coût des calculs et des
échanges entre opérations.
Le modèle tient en mémoire et les demandes sont
correctement ordonnancées. Il reste à exécuter
efficacement les calculs sur le GPU. TensorRT-LLM
fournit des kernels et des mécanismes de service
optimisés pour le matériel NVIDIA.

Le kernel, unité de travail

Un kernel est un programme exécuté sur le GPU pour
réaliser une opération ou un groupe d’opérations. Son
organisation influence les lectures mémoire, les calculs
et les écritures. Le moteur peut choisir des
implémentations adaptées aux formes de tenseurs, au
modèle et au GPU.
Les poids et les états sont des tableaux numériques,
appelés tenseurs. Selon les opérations, regrouper des
calculs dans un kernel évite certains résultats
intermédiaires écrits puis relus en mémoire. La page
suivante illustre ce principe de fusion.

Précision et compatibilité
Une précision réduite peut diminuer le volume de
données et exploiter des capacités matérielles
spécifiques. Le format choisi doit être pris en charge
par le modèle, les kernels et le GPU. La qualité reste à
évaluer sur les tâches visées.
Le résultat dépend de la combinaison modèle, matériel
et logiciel. Un chiffre obtenu sur Blackwell avec une
précision donnée ne s’applique pas automatiquement à
une autre carte ou à un autre modèle.

Quand le tester
Infrastructure NVIDIA, charge connue,
objectif de débit ou de latence qui
justifie le travail de compatibilité et de
mesure. Le coût d’exploitation et de
mise à jour entre dans le choix.

Un service complet

Le moteur comporte aussi batching en
cours d’exécution, gestion du KV et
autres optimisations. Il ne faut pas en
faire une simple étape de compilation
manuelle obligatoire pour tous les
modèles.
Figer les versions et mesurer le
service complet. Un gain de calcul
peut être masqué par l’attente, les
transferts ou un autre composant de
l’application.
NVIDIA · TensorRT-LLM Overview

14

### Page 15

Growthsystemes

MOTEURS · 5/5 · 2/2

Fusionner des opérations
TENSORRT-LLM · MÉCANISME

Le GPU passe aussi du temps à déplacer des résultats entre les
calculs.
Dans une exécution séparée, une opération A
produit un résultat intermédiaire. Une autre
opération B le consomme. Si ce résultat est
écrit en mémoire globale puis relu, ces
échanges ajoutent du trafic, en plus du coût de
lancement des kernels.

Toutes les opérations ne peuvent pas être
fusionnées avantageusement. Dépendances,
taille des intermédiaires et ressources locales
du GPU limitent ce qui peut être regroupé. Une
fusion plus grande peut elle-même augmenter
la pression sur ces ressources.

Quand les opérations sont compatibles, un
kernel fusionné peut conserver une partie des
intermédiaires plus près du calcul et réduire
ces échanges. L’objectif est de dépenser
moins de temps et de bande passante pour
obtenir le résultat.

Moins d’étapes visibles ne prouve pas une
exécution plus rapide. Le gain doit être mesuré
sur le modèle, les tailles d’entrée et la
concurrence utilisés.

OPÉRATIONS SÉPARÉES

Opération A

Intermédiaire
écrit puis relu

Opération B

FUSION LORSQUE COMPATIBLE

Kernel combiné A + B · moins d’échanges intermédiaires
Comparaison conceptuelle. La largeur des voies ne représente ni durée ni accélération mesurée.

Pourquoi la précision compte

Le contrôle à conserver

Un format numérique plus compact peut
réduire les octets lus pour les poids ou les
états. Son gain dépend du support matériel et
des kernels. Il ne faut pas additionner
mécaniquement ce gain à celui d’une fusion.

Mesurer qualité, délai initial et débit avec les
mêmes entrées, sorties et paramètres de
génération. Puis vérifier la stabilité du résultat
sous charge et après changement de version.

NVIDIA · GPT Attention et kernels · TensorRT-LLM

15

### Page 16

Growthsystemes

CHOISIR ET MESURER

Tester sur votre charge
UNE COMPARAISON UTILE

Le bon candidat répond à une contrainte observable. Un classement
global masque les conditions qui font varier le résultat.
Votre contrainte

Candidats à
examiner

Lancer et intégrer rapidement

Ollama

Test décisif

Démarrage à froid / à chaud, simplicité
d’intégration

Matériel hétérogène ou mémoire llama.cpp
limitée
MLX-LM sur Apple

Qualité quantifiée, mémoire, génération sur la
machine cible

Beaucoup de requêtes variables vLLM, SGLang

Attente et débit à différentes concurrences

Longs préfixes souvent répétés

SGLang, vLLM

Cache froid / chaud et taux de réutilisation

Optimiser une infrastructure
NVIDIA

TensorRT-LLM,
vLLM, SGLang

Qualité, latence et coût à versions fixées

Mesurer ce que l’utilisateur attend
TTFT, Time To First Token : délai entre l’envoi de la demande et le premier token reçu. Latence
inter-token : intervalle entre les tokens suivants. Latence totale : durée jusqu’à la réponse
complète. Le débit global compte les tokens produits par tout le service, pas seulement par une
requête.
Regarder la médiane et un percentile élevé, par exemple le p95, la valeur sous laquelle se trouvent
95 % des observations. Déclarer le nombre de demandes, leur contexte, leur sortie et leur rythme
d’arrivée. Une moyenne cache les utilisateurs qui attendent longtemps.

Garder la comparaison équitable

Fixer modèle, précision, matériel, paramètres de génération et distributions d’entrées / sorties.
Distinguer cache froid et chaud. Compter les requêtes échouées et les dépassements de délai. Un
test qui limite les sorties à dix tokens ne renseigne pas sur des réponses de cinq cents tokens.

Conserver le moteur le plus simple qui respecte la qualité, la
latence et le coût attendus.
Le prix horaire d’un GPU ne suffit pas. Le coût par réponse dépend du débit utile, des périodes
d’inactivité et du service autour du moteur. Avant de complexifier l’architecture, identifier ce qui
sature : calcul, mémoire, transferts ou file d’attente.
NVIDIA · Définitions des métriques d’inférence

16

### Page 17

Growthsystemes

POUR ALLER PLUS LOIN

Lire les métriques
d’une réponse
PAUSE UTILE

Une courte séquence pour relier le temps d’attente initial à la vitesse
de génération.

VOIR LE PASSAGE · 15:23
15:23 À 16:35 · 1 MIN 12 S

Mastering LLM Inference Optimization From Theory to
Cost Effective Deployment
Mark Moyou, NVIDIA · Chaîne AI Engineer

Pourquoi maintenant : les métriques de latence permettent de vérifier les choix de moteur étudiés
dans ce guide. La conférence les replace dans une démarche d’optimisation du service.
Observe : le délai jusqu’au premier token, puis l’intervalle entre les tokens suivants. Une
amélioration du premier ne suffit pas à conclure que toute la réponse sera plus rapide.
Reprends quand tu peux : choisir la métrique à examiner si un utilisateur dit « ça met longtemps à
commencer », puis celle à examiner s’il dit « le texte arrive trop lentement ».

Conférence 2024, publiée en 2025. Matériel et tarifs actualisés : page 07.
17

### Page 18

Construire vos
systèmes IA
PROCHAINE ÉTAPE

Relier modèles, applications et contraintes d’entreprise.
Découvrez l’approche Growthsystemes.

DÉCOUVRIR GROWTHSYSTEMES
growthsystemes.com
