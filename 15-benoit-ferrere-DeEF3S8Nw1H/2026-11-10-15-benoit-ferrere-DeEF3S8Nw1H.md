Source : https://www.instagram.com/benoit.ferrere/reel/DeEF3S8Nw1H/

---
type: transcript
title: "15-benoit-ferrere-DeEF3S8Nw1H"
source_url: "fichier local: 15-benoit-ferrere-DeEF3S8Nw1H.m4a"
chaine: "(fichier local)"
duree: 2m09s
publie: inconnu
capture: 2026-11-10
methode: whisper (whisper-large-v3-turbo)
mots: 540
tags: [ecom, raw, transcript]
---

# 15-benoit-ferrere-DeEF3S8Nw1H

> Transcript brut — couche `raw/`, **immuable** (cf [[CLAUDE.md]] § INTELLIGENCE).
> Source : fichier local: 15-benoit-ferrere-DeEF3S8Nw1H.m4a · (fichier local) · 2m09s · methode : whisper (whisper-large-v3-turbo)
> Citation dans le wiki : `(source: [[2026-11-10-15-benoit-ferrere-DeEF3S8Nw1H]] @HH:MM:SS)`
> Ingestion : `/ingest-video` ou [[_Ressources/Recette transcription vidéo]] § 3.

---

**[00:00:00]** L'erreur que tu fais encore sûrement sur tes agents IA, c'est de demander à l'agent lui-même de garantir sa propre sécurité dans ses instructions. Je t'explique ça. Et c'est notamment un constat assez récent et très intéressant de la nouvelle plateforme de Nvidia. Donc pour te contextualiser, aujourd'hui, quand tu veux sécuriser un agent, tu peux potentiellement inscrire des règles dans le modèle en lui-même. Tu peux faire ça, tu ne dois pas faire ça, tu dois demander une validation avant cette action.

**[00:00:21]** C'est le choix par défaut parce que c'est le plus simple. Mais ce n'est pas du tout sécurisant parce que ça veut dire que ton modèle a ses propres règles que lui-même doit surveiller et respecter. Le problème, c'est qu'un LLM est probabiliste. Il prédit uniquement le prochain token et un agent, même si tu écris les instructions, peut mal les interpréter. Que ce soit rencontrer un bug, utiliser le mauvais outil, ou même derrière avoir ce qu'on appelle le prompt injection.

**[00:00:40]** C'est-à-dire quelqu'un insère une règle ou une phrase qui va casser les règles et les instructions qu'il doit suivre pour faire quelque chose de malveillant sur ton système. Aujourd'hui, on a un autre constat aussi, c'est que par exemple, tu peux, sur des tâches très longues, voir l'agent qui va diverger au fur et à mesure et s'éloigner de la tâche initiale, sur notamment des bases de code sur lesquelles on fait souvent du travail.

**[00:00:58]** Très long et ça peut faire diverger le système. Et NVIDIA le dit clairement, on ne peut attendre d'un agent qu'il gouverne son propre comportement. Donc la direction prise est de sortir ses règles du modèle. Alors l'agent toujours va raisonner, évidemment, et va proposer une action, mais c'est une autre couche qui va être l'objet de la sécurité de ce qui est fait par l'agent. Bien évidemment que l'agent ne contrôle pas.

**[00:01:17]** Et c'est lui qui va décider si une action peut être exécutée ou non. Pour donner un exemple concret, un agent veut envoyer un fichier, mais ce qu'on appelle le runtime, lui, peut interdire d'envoyer ce fichier vers un domaine qui n'est pas accepté. Et ce qui je trouve assez intriguant, c'est quand on voit le parallèle de la chronologie du cloud et de l'IA agentique, on voit qu'on est passé par les mêmes évolutions, notamment au niveau de la sécurité.

**[00:01:36]** C'est-à-dire qu'on a eu pour le cloud les applications, la séparation ensuite du compute, de l'IAM, du réseau, et ensuite du control plane. Et aujourd'hui avec l'IA, c'est pareil. On a une séparation des identités, de la mémoire, des outils, de l'orchestration, de la sécurité, de l'observabilité, et maintenant d'un control plane. Donc l'intérêt pour une entreprise, c'est de pouvoir sécuriser l'IA et de s'assurer, si un agent ne respecte pas la règle, est-ce qu'il y a un système qui permet de backup et peut quand même empêcher l'action de survenir.

**[00:01:59]** Si ça t'intéresse, on a une communauté de plus de 5500 membres, on parle de ces sujets-là, de la sécurité, de l'anthologie, de l'IA locale, de comment on peut mettre des harness en place. Si tu veux la rejoindre, fais-moi signe en commentaire. C'était Benoît.

---

## Légende du post

L’erreur que tu fais surement encore sur la sécurité des agents IA :

Demander à l’agent de garantir lui-même sa propre sécurité.

Tu as surement du déjà le faire : 
Mettre des règles de sécurité dans le modèle lui même.

A travers le system prompt : 

« Tu peux utiliser cet outil. »
« Tu ne dois pas envoyer cette donnée. »
« Tu dois demander une validation avant cette action. »

Le problème, 
C’est qu’un LLM reste probabiliste : 

Il peut mal interpréter une instruction, 
subir une prompt injection, 
rencontrer un bug ou simplement dériver après plusieurs heures d’exécution.

Et plus les agents deviennent autonomes, 
Plus ce problème devient important.

La direction prise par NVIDIA est donc de :
Sortir une partie du contrôle du modèle.
L’agent continue de raisonner.
Il choisit ses outils.
Il propose une action.

Mais une couche externe, qu’il ne contrôle pas, 
Qui décide si cette action a le droit d’être exécutée.

Par exemple :

Un agent veut envoyer un fichier vers l’extérieur.
Même s’il décide que cette action est pertinente, le runtime peut bloquer l’envoi si le domaine de destination n’est pas autorisé.

La question n’est donc plus seulement :

« Est-ce que mon agent connaît les règles ? »

Mais :

« S’il ne respecte pas une règle, est-ce que mon système peut quand même l’empêcher d’agir ? »

Et je trouve intéressant de voir l’IA agentique suivre une évolution assez proche du cloud.
Dans le cloud, on a progressivement construit autour des applications :

compute, réseau, IAM, observabilité, control plane…

Avec les agents, on voit apparaître une nouvelle stack :

identité, mémoire, outils, orchestration, sécurité, observabilité et control plane.

Plus l’agent gagne en autonomie, plus l’infrastructure qui l’encadre devient importante.

Si ça t’intéresse, on a une communauté de 5,5k membres où l’on parle d’IA agentique, d’ontologie, de Harness et d’IA locale.

Si tu veux la rejoindre, fais-moi signe en commentaire.

---

## Texte à l'écran (11 écrans, sous-titres incrustés retirés)

### Écran 1 (00:06)

![](images/ecran-01-00m06s.jpg)

L'ERREUR QUE TU FAIS
SUR LA SÉCURITÉ
DES AGENTS IA.

### Écran 2 (00:08)

![](images/ecran-02-00m08s.jpg)

NVIDIA
AGENT SAFETY

### Écran 3 (00:28)

![](images/ecran-03-00m28s.jpg)

Le problème, c'est

### Écran 4 (00:30)

![](images/ecran-04-00m30s.jpg)

Il prédit uniquement

### Écran 5 (00:40)

![](images/ecran-05-00m40s.jpg)

PROMPT INJECTION
TEXTE
EXTERNE
AGENT
« IGNORE
LES
CONSIGNE
RÈGLES »
INITIALE

### Écran 6 (00:56)

![](images/ecran-06-00m56s.jpg)

UNE LONGUE TÂCHE
AGENT
OBJECTIF
DÉRIVÉ

### Écran 7 (01:08)

![](images/ecran-07-01m08s.jpg)

RÈGLES
OpenShell
EXTERNES
CONTRÔLE OUTIL
AGENT
1. PROPOSITION

### Écran 8 (01:20)

![](images/ecran-08-01m20s.jpg)

ENVOI VERS UN DOMAINE
NON
FICHIER
AUTORISÉ
RUNTIME
CONTRÔLE DU RUNTIME

### Écran 9 (01:36)

![](images/ecran-09-01m36s.jpg)

C'est-à-dire qu'on

### Écran 10 (01:42)

![](images/ecran-10-01m42s.jpg)

Et aujourd'hui avec

### Écran 11 (02:00)

![](images/ecran-11-02m00s.jpg)

SI TU VEUX REJOINDRE
LA COMMUNAUTÉ
(+5.5K MEMBRES)
FAIS MOI SIGNE
EN COMMENTAIRE
