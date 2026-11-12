Source : https://www.instagram.com/benoit.ferrere/reel/DepMD_ft8C2/

---
type: transcript
title: "19-benoit-ferrere-DepMD_ft8C2"
source_url: "fichier local: 19-benoit-ferrere-DepMD_ft8C2.m4a"
chaine: "(fichier local)"
duree: 1m50s
publie: 2026-10-18
capture: 2026-11-12
methode: whisper (whisper-large-v3-turbo)
mots: 441
tags: [ecom, raw, transcript]
---

# 19-benoit-ferrere-DepMD_ft8C2

> Transcript brut — couche `raw/`, **immuable** (cf [[CLAUDE.md]] § INTELLIGENCE).
> Source : fichier local: 19-benoit-ferrere-DepMD_ft8C2.m4a · (fichier local) · 1m50s · methode : whisper (whisper-large-v3-turbo)
> Citation dans le wiki : `(source: [[2026-11-12-19-benoit-ferrere-DepMD_ft8C2]] @HH:MM:SS)`
> Ingestion : `/ingest-video` ou [[_Ressources/Recette transcription vidéo]] § 3.

---

**[00:00:00]** Les 4 termes que beaucoup confondent, si tu es ingénierieur IA, tu dois les connaître. Je t'explique toutes les différences. Le premier terme, c'est le modèle. Alors, c'est un ensemble de paramètres définis pendant un entraînement et à l'inférence, c'est-à-dire à la génération, il reçoit le contexte et prédit le prochain token. Fondamentalement, il ne va pas bouger, c'est du contexte statique de par son entraînement et il ne va conserver aucun historique entre tes deux appels.

**[00:00:18]** Il ne peut pas à lui seul d'ailleurs exécuter une commande ou modifier un fichier. Le deuxième, c'est le harness ou le harnais en français, c'est tout le système logiciel qui entoure ton modèle pour lui permettre d'agir. Il gère notamment la boucle d'exécution, la primitive principale. Il gère les exécutions, les outils et le contexte, management. Par exemple, quand ton modèle demande à lire un fichier, c'est le harness qui exécute l'outil,

**[00:00:38]** récupère son résultat et le renvoie au modèle. Et tout ça d'infini dans une boue. Le troisième, c'est l'environnement. C'est tout ce sur quoi ton agent va pouvoir agir. Ton système de fichier, ton code, une base de données ou encore ton CRM ou ton logiciel. Attention tout de même à la distinction, l'outil qui permet de lire une base de données appartient au harness. Mais la base de données en elle-même qu'elle contient appartient à son environnement.

**[00:00:58]** Et enfin, tu as l'agent. C'est l'ensemble de ces éléments dont je t'ai cité. Un modèle orchestré par un harness qui interagit avec un environnement pour accomplir un objectif ou des tâches données. Prenons cloud code. Tu lui demandes de corriger un bug dans ton code. Le modèle décide des prochaines actions. Le harness va exécuter les commandes et renvoyer les résultats.

**[00:01:15]** Et ton environnement, ça pète ton dépôt de GitHub, tes fichiers et tes tests. Et il peut parcourir ces éléments. L'agent, c'est ce système qui enchaîne ses étapes pour atteindre ton objectif. On peut parler aussi de multi-agents. Donc ça veut dire que deux agents utilisant exactement le même modèle peuvent avoir des capacités différentes et des performances différentes. Notamment au niveau du harness. Simplement parce que la structure autour et la boucle autour est différente.

**[00:01:35]** Et leur accès à l'environnement ne sont pas les mêmes. J'espère que ça t'a amené un peu plus de clarté sur ces termes-là. Ça t'intéresse, on a une communauté de plus de 5700 monde où on parle de ce sujet-là. Que ce soit l'anthologie, le RAG, comment on définit ce que c'est un harness. Toutes ces définitions très simples et les fondamentaux aussi. Fais-moi un signe en commentaire et je t'envoie le lien. C'était Benoît.

---

## Légende du post

Voici les 4 termes IA très confondus que tu dois absolument connaître.
Je t’explique les différences.

1- Premier : le modèle.

C’est l’ensemble des paramètres définis pendant l’entraînement.
À l’inférence, il génère la réponse en recevant un contexte et prédit les prochains tokens.
Mais fondamentalement, il ne bouge pas.
Il n’a pas ton historique entre deux appels.
Et il ne peut pas, à lui seul, exécuter une commande ou modifier un fichier.

2- Deuxième : le Harness.

C’est tout le système logiciel qui entoure ton modèle pour lui permettre d’agir.
Il gère les instructions, les outils, le contexte et la boucle d’exécution.
Par exemple, quand ton modèle demande à lire un fichier,
c’est le Harness qui exécute l’outil, récupère son résultat et le renvoie au modèle.

3- Troisième : l’environnement.

C’est tout ce sur quoi ton agent peut agir.
Ton système de fichiers, ton code, une base de données ou encore ton CRM.
La distinction :
L’outil qui permet de lire une base de données appartient au Harness.
Mais la base et les données qu’elle contient appartiennent à l’environnement.

4- Et enfin, l’agent.

C’est l’ensemble de ces éléments.
Un modèle, orchestré par un Harness, qui interagit avec un environnement pour accomplir une tâche.
Prenons Claude Code.
Tu lui demandes de corriger un bug.
Le modèle décide des prochaines actions.

Le Harness exécute les commandes et renvoie les résultats.
Et ton environnement, c’est ton dépôt de code, tes fichiers et tes tests.
L’agent, c’est ce système qui enchaîne ces étapes pour atteindre ton objectif.
Et deux agents utilisant exactement le même modèle peuvent avoir des capacités et des performances très différentes.

Simplement parce que leur Harness et leur accès à l’environnement ne sont pas les mêmes.

Si ça t’intéresse, on a une communauté 100 % gratuite de 5 700 membres où l’on parle de ces sujets : IA agentique, RAG, Harness et IA locale.
Fais-moi signe en commentaire et je t’envoie le lien.

---

## Texte à l'écran (19 écrans, sous-titres incrustés retirés)

### Écran 1 (00:00)

![](images/ecran-01-00m00s.jpg)

4 TERMES IA CONFONDUS
A SAVOIR SI TU ES INGENIEUR IA

### Écran 2 (00:06)

![](images/ecran-02-00m06s.jpg)

01 / LE MODÈLE
Claude · GPT · Qwen · DeepSeek
Des paramètres appris
Les poids viennent de l'entraînement
Architecture simplifiée

### Écran 3 (00:10)

![](images/ecran-03-00m10s.jpg)

01 / LE MODÈLE
Du contexte au token
CONTEXTE FOURNI : Le · ciel · es
BLOC TRANSFORMER : ATTENTION → MLP
TOKEN SUIVANT : …

### Écran 4 (00:14)

![](images/ecran-04-00m14s.jpg)

01 / LE MODÈLE
Poids inchangés
CONTEXTE FOURNI : Le · ciel · est
BLOC TRANSFORMER : ATTENTION → MLP
TOKEN SUIVANT : bleu

### Écran 5 (00:16)

![](images/ecran-05-00m16s.jpg)

01 / LE MODÈLE
Un nouvel appel
APPEL 1 : Je m'appelle Léa.
CONTEXTE DE CET APPEL : Léa

### Écran 6 (00:20)

![](images/ecran-06-00m20s.jpg)

01 / LE MODÈLE
Une demande d'action
DEMANDE GÉNÉRÉE : { "tool": "write_file", "path": "auth.py", "content": "…" }
X Sans exécuteur
auth.py

### Écran 7 (00:32)

![](images/ecran-07-00m32s.jpg)

02 / LE HARNESS
Le système autour du modèle
HARNESS : MODÈLE · BOUCLE · INSTRUCTIONS

### Écran 8 (00:36)

![](images/ecran-08-00m36s.jpg)

02 / LE HARNESS
Une demande devient une action
MODÈLE → EXÉCUTEUR
read_file("auth.py")
auth.py

### Écran 9 (00:40)

![](images/ecran-09-00m40s.jpg)

02 / LE HARNESS
Le résultat relance le modèle
MODÈLE → EXÉCUTEUR
CONTENU : def authenticate(user):
auth.py

### Écran 10 (00:48)

![](images/ecran-10-00m48s.jpg)

03 / L'ENVIRONNEMENT
Le terrain sur lequel il agit
ENVIRONNEMENT : Fichiers · Code · Base de données · CRM

### Écran 11 (00:56)

![](images/ecran-11-00m56s.jpg)

03 / L'ENVIRONNEMENT
L'outil et la donnée sont distincts
HARNESS : OUTIL (Lire la base)
ENVIRONNEMENT : DONNÉES (Base de données)
Résultat
La base reste dans l'environnement

### Écran 12 (01:06)

![](images/ecran-12-01m06s.jpg)

04 / L'AGENT
Un système qui poursuit un objectif
AGENT : HARNESS (MODÈLE → Exécuter) + ENVIRONNEMENT

### Écran 13 (01:10)

![](images/ecran-13-01m10s.jpg)

04 / CLAUDE CODE
Un bug, une boucle d'action
Corriger le bug de connexion
MODÈLE · HARNESS
REPO GITHUB — auth.py : if user is None: allow_access()
TESTS : ÉCHEC

### Écran 14 (01:12)

![](images/ecran-14-01m12s.jpg)

04 / CLAUDE CODE
Le modèle décide
Corriger le bug de connexion
MODÈLE → read_file("auth.py") → HARNESS
REPO GITHUB

### Écran 15 (01:14)

![](images/ecran-15-01m14s.jpg)

04 / CLAUDE CODE
Le harness exécute
Corriger le bug de connexion
MODÈLE → HARNESS → REPO GITHUB

### Écran 16 (01:18)

![](images/ecran-16-01m18s.jpg)

04 / CLAUDE CODE
Les fichiers et les tests répondent
Corriger le bug de connexion
REPO GITHUB — auth.py : if user is None: allow_access()
TESTS : ÉCHEC

### Écran 17 (01:24)

![](images/ecran-17-01m24s.jpg)

04 / CLAUDE CODE
L'agent poursuit l'objectif
Corriger le bug de connexion
MODÈLE → HARNESS → REPO GITHUB
auth.py : if user is None: deny_access()
TESTS : OK

### Écran 18 (01:36)

![](images/ecran-18-01m36s.jpg)

04 / CE QUI CHANGE
Même modèle, capacités différentes
MÊME MODÈLE
LECTURE SEULE
OUTILS ET EXÉCUTION
La boucle compte

### Écran 19 (01:44)

![](images/ecran-19-01m44s.jpg)

SI TU VEUX REJOINDRE NOTRE COMMUNAUTÉ (+5.7K MEMBRES)
FAIS-MOI SIGNE EN COMMENTAIRE
