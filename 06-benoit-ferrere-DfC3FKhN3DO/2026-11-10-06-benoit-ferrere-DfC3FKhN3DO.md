Source : https://www.instagram.com/benoit.ferrere/reel/DfC3FKhN3DO/

---
type: transcript
title: "06-benoit-ferrere-DfC3FKhN3DO"
source_url: "fichier local: 06-benoit-ferrere-DfC3FKhN3DO.m4a"
chaine: "(fichier local)"
duree: 2m01s
publie: inconnu
capture: 2026-11-10
methode: whisper (whisper-large-v3-turbo)
mots: 484
tags: [ecom, raw, transcript]
---

# 06-benoit-ferrere-DfC3FKhN3DO

> Transcript brut — couche `raw/`, **immuable** (cf [[CLAUDE.md]] § INTELLIGENCE).
> Source : fichier local: 06-benoit-ferrere-DfC3FKhN3DO.m4a · (fichier local) · 2m01s · methode : whisper (whisper-large-v3-turbo)
> Citation dans le wiki : `(source: [[2026-11-10-06-benoit-ferrere-DfC3FKhN3DO]] @HH:MM:SS)`
> Ingestion : `/ingest-video` ou [[_Ressources/Recette transcription vidéo]] § 3.

---

**[00:00:00]** OpenAi a sorti Decision API et c'est intéressant parce que deux semaines plus tôt, la startup TypeSave AI a lancé JEV qui a la même approche. Mais qu'est-ce que c'est exactement ces modèles de décision et pourquoi ça a commencé à prendre autant d'importance ? Premièrement, aujourd'hui, quand tu utilises un LLM pour prendre une décision dans ton application, tu vas lui demander généralement de générer une réponse. Un exemple très simple, c'est la classification de tickets entre un support technique, une facturation et le commercial.

**[00:00:22]** Le modèle qui vient faire cette classification va générer du texte, éventuellement un JSON pour structurer sa réponse, pour la rendre plus fiable, puis ton application doit exploiter ce résultat généré par le LLM. Sauf que, évidemment, tu n'as pas forcément besoin de générer un texte énorme pour prendre cette décision. Et c'est toute l'idée derrière JEV, sorti le 15 septembre, TypeSave AI a développé ce qu'ils appellent un System 1 model.

**[00:00:40]** Au lieu de produire une réponse token par token, JEV évalue des questions en parallèle et retourne directement des valeurs typées. Tu lui donnes un état initial, puis des questions structurées, et il va te permettre de sortir une réponse avec une probabilité d'erreur. Par exemple, quel service doit traiter ce ticket ? Est-ce urgent ? Quels sont les niveaux de priorité ? Avec trois types de résultats, plus, null ou score, pour noter selon une grille.

**[00:00:59]** Et JEV d'ailleurs utilise une nouvelle méthode d'entraînement qui s'appelle le RLCD, pour Renforcement Learning for Calibrated Decision. Maintenant, OpenAI arrive avec son Decision API, annoncé le 29 septembre et disponible en bêta depuis le 6 octobre. C'est la même logique. Derrière, tu fournis du contexte, tu définis des questions, et tu récupères des décisions structurées. Mais ici, OpenAI s'appuie sur une version spécialisée de GPT-6 Luna, et ils annoncent évidemment des performances jusqu'à 10 fois moins de latence qu'avec Luna sur leur Response API, donc l'interface pour pouvoir communiquer avec leur modèle sur leur serveur.

**[00:01:26]** Ils ont mis en place et entraîné. Évidemment, OpenAI prend en charge les images. Alors récemment, TypeSafe AI sur la version 1.14 aussi, avec une entrée typée avec des images, et même de nouveaux types, permettant de retourner une zone précise dans une image. Mais ces capacités vont être augmentées, et vont arriver au fur et à mesure avec TypeSafe, où la Decision API de OpenAI l'avait déjà. Donc on commence à distinguir des modèles qui génèrent du contenu, et ceux qui prennent des décisions structurées, directement exploitables, par tes logiciels.

**[00:01:50]** Et pour construire des agents IA, cette distinction peut changer la manière dont on orchestre les actions. Ça t'intéresse ? On a une communauté où on parle de ces sujets-là, que ce soit l'IA agentique, les modèles de décision, l'anthologie, les harnesses, ou l'IA local. Si tu veux la rejoindre, fais-moi signe en commentaire.

---

## Légende du post

C’est quoi Decisions API d’OpenAI ? copie de TypeSafe AI sortit 2 semaines après ?

Dans ton application,
Un LLM peut lire un ticket client et générer un JSON pour l’envoyer au bon service.

Mais pour choisir entre facturation, technique et commercial,
Tu connais déjà les réponses possibles.

Ce qui t’intéresse, c’est le choix et l’incertitude associée.
Prenons ce ticket : « J’ai été facturé deux fois. »

Avec Decisions API, tu fournis ce message dans le contexte partagé.
Puis tu définis les questions auxquelles le modèle doit répondre.

Les réponses restent associées au nom de chaque question.

Quel service doit le traiter ?
Avec « choice », tu imposes les options autorisées.

Est-ce urgent ?
Avec « predicate », tu récupères une probabilité que la condition soit vraie.

Quelle priorité lui donner ?
Avec « score », tu définis une échelle ordonnée et ses critères.

Le résultat peut se situer entre deux niveaux.

Ces questions sont indépendantes.

Si une décision dépend d’une réponse précédente, ton code doit organiser les appels.

Et c’est toujours ton application qui agit :
Envoyer le ticket à la facturation, demander une validation humaine ou déclencher un outil.
Une probabilité élevée ne garantit pas que le classement est correct.

Le seuil de validation dépend aussi du coût d’une erreur sur tes cas réels.

Côté TypeSafe AI,

Jev évalue des questions en parallèle à partir d’un état partagé, avec des sorties typées : Choice, Noul et Score.
Noul correspond à une probabilité de oui/non.
Son entraînement utilise le RLCD : Reinforcement Learning for Calibrated Decisions.

Précision la vidéo a était tourné avant Jev 1.14.0,
Qui prend maintenant aussi en charge les images (expérimental)

Le type « box » peut retourner une zone dans l’image.
OpenAI accepte aussi les images avec Decisions API, via le modèle gpt-6-luna.
Par exemple, pour estimer si une photo montre un produit abîmé.

On a une communauté gratuite de plus de 5,9k membres où l’on parle d’IA agentique, d’ontologie et d’IA locale.
Si tu veux la rejoindre, fais-moi signe en commentaire.

---

## Texte à l'écran (28 écrans, sous-titres incrustés retirés)

### Écran 1 (00:00)

![](images/ecran-01-00m00s.jpg)

OPENAI DECISIONS API
CE QUE TU DOIS
SAVOIR EN 2 MIN
CHOICE
FACTURATION
TECHNIQUE
OpenAl
COMMERCIAL
UN CONTEXTE • DES QUESTIONS • UNE DÉCISION

### Écran 2 (00:06)

![](images/ecran-02-00m06s.jpg)

Générer pour décider ?
GÉNÉRATION
TEXTE / JSON
"ticket id": "A",
"issue": "double charge"
LLM • GÉNÈRE
FACTURÉ DEUX FOIS
ENTRÉE → DÉCISION → ACTION

### Écran 3 (00:18)

![](images/ecran-03-00m18s.jpg)

Un même ticket de facturation
GÉNÉRATION
TICKET A
LLM • GÉI
FACTURÉ DEUX FOIS
ENTRÉE → DÉCISION → ACTION

### Écran 4 (00:22)

![](images/ecran-04-00m22s.jpg)

Texte → résultat structuré
TION
TEXTE / JSON
"ticket_id": "A",
"department": "billi
"issue": "double cha
LLM • GÉNÈRE
UX FOIS
ENTRÉE → DÉCISION → ACTION

### Écran 5 (00:24)

![](images/ecran-05-00m24s.jpg)

Un ticket • une sortie structurée
TEXTE / JSON
"ticket_id": "A",
"department": "billing",
"issue": "double charge"
ÈRE
ENTRÉE → DÉCISION → ACTION

### Écran 6 (00:28)

![](images/ecran-06-00m28s.jpg)

Le code exploite la sortie
CODE DE L'APPLICATION
FILE FACTURATION
La sortie du modèle est exploitée par les règles du logiciel
ENTRÉE → DÉCISION → ACTION

### Écran 7 (00:30)

![](images/ecran-07-00m30s.jpg)

La catégorie suffit-elle ?
TEXTE / JSON
"ticket_id": "A",
"department": "billing",
"issue": "double charge"
ENTRÉE → DÉCISION → ACTION

### Écran 8 (00:36)

![](images/ecran-08-00m36s.jpg)

Jev • modèle de décision
FAC
TE
JEV
CON
UX FOIS
SYSTEM ONE MODEL
JEV • TYPESAFE AI
ENTRÉE → DÉCISION → ACTION

### Écran 9 (00:40)

![](images/ecran-09-00m40s.jpg)

Un contexte • trois questions
URGENT ?
SERVICE ?
PRIORITÉ ?
SERVICE • CHOICE
JEV
FACTURATION
URGENCE • NOUL
JEV
PROBABILITÉ
FACTURÉ DEUX FOIS
SYSTEM ONE MODEL
PRIORITÉ • SCORE
GRILLE ORDONNÉE
OPENAI
JEV • TYPESAFE AI
ENTRÉE → DÉCISION → ACTION

### Écran 10 (00:46)

![](images/ecran-10-00m46s.jpg)

Le même ticket en contexte
JEV
TICKET A
JEV
FACTURÉ DEUX FOIS
SYSTEM ON
JEV • TYPESAFE AI
ENTRÉE → DÉCISION → ACTION
Tu lui donnes

### Écran 11 (00:52)

![](images/ecran-11-00m52s.jpg)

Trois questions indépendantes
PRIORITÉ ?
URGENT ?
SERVICE ?
SERVICE • CHOICE
JEV
FACTURATION
URGENCE • NOUL
JEV
P(OUI)
PROBABILITÉ
FACTURÉ DEUX FOIS
SYSTEM ONE MODEL
PRIORITÉ • SCORE
GRILLE ORDONNÉE
OPENA
JEV • TYPESAFE AI
ENTRÉE → DÉCISION → ACTION

### Écran 12 (00:56)

![](images/ecran-12-00m56s.jpg)

Jev • trois types de résultats
NOUL
SCORE
CHOICE
FACTURATION
OUI / NON
TECHNIQUE
PROBABILITÉ
COMMERCIAL
GRILLE ORDONNÉE
JEV • TYPESAFE AI
ENTRÉE → DÉCISION → ACTION

### Écran 13 (01:02)

![](images/ecran-13-01m02s.jpg)

RLCD • entraînement de Jev
FAC
Reinforcement Learning
TE
COI
JX FO
MÉTHODE D'ENTRAÎNEMENT DE JEV
JEV • TYPESAFE AI
ENTRÉE → DÉCISION → ACTION

### Écran 14 (01:04)

![](images/ecran-14-01m04s.jpg)

Decisions API
Decisions
Turn text and images into decisions your application can use, 10x faster than the Responses API.
• The Decisions API is now generally available. Review what's new since the public beta.
The Decisions API evaluates text, images, and JSON and returns typed answers about 10x faster than the Responses API.
Get the probability that a condition is true, a choice from a fixed set, or a score against a rubric. Use those answers to
classify content, route requests, and prioritize work in your application.
Try the Decisions API in the Playground to experiment with questions and inputs before writing code.
• Send requests to POST /v1/decisions using
gpt -6-luna, the only currently supported model.
Disponibilité générale • 22 octobre 2026
OpenAl • Decisions
OpenAl arrive avec

### Écran 15 (01:06)

![](images/ecran-15-01m06s.jpg)

Decisions API
The Decisions API evaluates text, images, and JSON and returns typed answers al
Get the probability that a condition is true, a choice from a fixed set, or a score ag
classify content, route requests, and prioritize work in your application.
Try the Decisions API in the Playground to experiment with questions and inputs t
1 Send requests to
POST /v1/decisions using gpt-6-luna, the only currently support
Disponibilité générale • 22 octobre 2026
OpenAl • Decisions
OpenAl arrive avec

### Écran 16 (01:08)

![](images/ecran-16-01m08s.jpg)

Decisions API
The Decisions API evaluates text, images, and JSON and returns typed answers a
Get the probability that a condition is true, a choice from a fixed set, or a score ac
classify content, route requests, and prioritize work in your application.
Try the Decisions API in the Playground to experiment with questions and inputs
• Send requests to
POST /v1/decisions using gpt-6-luna, the only currently suppor
Disponibilité générale • 22 octobre 2026
OpenAl Decisions

### Écran 17 (01:10)

![](images/ecran-17-01m10s.jpg)

Le contrat de l'API
Field
Purpose
The model that evaluates the request. Currently, only
Shared evidence for the questions: a text string or an ‹
What to evaluate, including each question's type, instr
CHOICE • PREDICATE • SCORE
OpenAl • Decisions

### Écran 18 (01:14)

![](images/ecran-18-01m14s.jpg)

Le contrat de l'API
Shared evidence for the questions: a text string or an ordered a
What to evaluate, including each question's type, instructions, ¿
answers array. Give each question a uniqu
Use it to
CHOICE • PREDICATE • SCORE
OpenAl • Decisions

### Écran 19 (01:16)

![](images/ecran-19-01m16s.jpg)

OpenAl
: FOIS
DECISIONS API
ENTRÉE → DÉCISION → ACTION

### Écran 20 (01:20)

![](images/ecran-20-01m20s.jpg)

Latence • annonce OpenAl
JUSQU'À 10× PLUS RAPIDE
VS GPT-6 LUNA VIA RESPONSES
Annonce OpenAl • conditions du fournisseur
ED
Pas une mesure sur tes propres requêtes
ENTRÉE → DÉCISION → ACTION

### Écran 21 (01:24)

![](images/ecran-21-01m24s.jpg)

Le code choisit la destination
CODE DE L'APPLICATION
FILE FACTURATION
La sortie du modèle est exploitée par les règles du logiciel
ENTRÉE → DÉCISION → ACTION

### Écran 22 (01:28)

![](images/ecran-22-01m28s.jpg)

L'image comme entrée
Check an image for visible damage
Use a predicate question to check a product photo for visible damage. This request combines the image with
instructions to look for a crack, tear, or dent.
Dent
Cancellation
Answer relevance
Resume animation
Does this item have a dent?
0.00
Check an image for visible damage
IMAGE + QUESTION → PROBABILITÉ
OpenAl • Decisions
Evidemment, OpenAl

### Écran 23 (01:30)

![](images/ecran-23-01m30s.jpg)

Jev 1.14 • images et zones
JEV
BOX • EXPÉRIMENTAL
SYSTEM ONE MODEL
JEV • TYPESAFE AI
ENTRÉE → DÉCISION → ACTION

### Écran 24 (01:38)

![](images/ecran-24-01m38s.jpg)

Image + question → réponse typée
-H "Authorization: Bearer $OPENAI API_KEY"
-H "Content-Type: application/json" \
-data-binary @- ‹‹JSON
"model": "gpt-6-luna",
"input": If
"role": "user",
"content":
("type": "input text", "text": "Inspect the product in this photo."},
"type": "input image"
"image_url": "data: image/png;base64, $IMAGE_BA
"questions": [{
"type": "predicate",
"name": "visible_damage",
19
"instructions": "Does the product have visible damage, such as a crack,
IMAGE + QUESTION → PROBABILITÉ
OpenAl • Decisions

### Écran 25 (01:42)

![](images/ecran-25-01m42s.jpg)

Image + question → réponse typée
"model": "gpt-6-luna",
"input": [€
"role": "user",
"content": [
("type" :
"text": "Inspect the product in this photo."},
"input text",
("type": "input_image", "image url": "data:image/png;base64, SIMAGE_BA
"questions": [
"type": "predicate",
"name": "visible_damage"
"instructions": "Does the product have visible damage, such as a crack,
IMAGE + QUESTION → PROBABILITÉ
OpenAl • Decisions

### Écran 26 (01:44)

![](images/ecran-26-01m44s.jpg)

Décision typée → action du logiciel
CODE DE L'APPLICATIOM
CHOICE
FACTURATION
TECHNIQUE
OpenAl
COMMERCIAL
CODE DE L'APPLICATION
DECISIONS API
La sortie du modèle est exploitée par les règles du logiciel
ENTRÉE → DÉCISION → ACTION

### Écran 27 (01:50)

![](images/ecran-27-01m50s.jpg)

Orchestrer les actions
AGENT IA
CODE DE L'APPLICATION
UNE DÉCISION ALIMENTE UNE RÈGLE
La sortie du modèle est exploitée par les règles du logiciel
ENTRÉE → DÉCISION → ACTION

### Écran 28 (02:00)

![](images/ecran-28-02m00s.jpg)

REJOINS NOTRE
COMMUNAUTÉ
(+5,9K MEMBRES)
FAIS-MOI SIGNE
EN COMMENTAIRE
