Source : https://www.instagram.com/benoit.ferrere/reel/DeFGoDyNDEJ/

---
type: transcript
title: "14-benoit-ferrere-DeFGoDyNDEJ"
source_url: "fichier local: 14-benoit-ferrere-DeFGoDyNDEJ.m4a"
chaine: "(fichier local)"
duree: 2m49s
publie: inconnu
capture: 2026-11-10
methode: whisper (whisper-large-v3-turbo)
mots: 645
tags: [ecom, raw, transcript]
---

# 14-benoit-ferrere-DeFGoDyNDEJ

> Transcript brut — couche `raw/`, **immuable** (cf [[CLAUDE.md]] § INTELLIGENCE).
> Source : fichier local: 14-benoit-ferrere-DeFGoDyNDEJ.m4a · (fichier local) · 2m49s · methode : whisper (whisper-large-v3-turbo)
> Citation dans le wiki : `(source: [[2026-11-10-14-benoit-ferrere-DeFGoDyNDEJ]] @HH:MM:SS)`
> Ingestion : `/ingest-video` ou [[_Ressources/Recette transcription vidéo]] § 3.

---

**[00:00:00]** Pourquoi la sécurité de tes agents IA conditionne leur propre autonomie ? Voici quatre niveaux d'évaluation de sécurité à absolument connaître. Pour comprendre le sujet et avoir le contexte, il est clair de penser qu'un agent ne peut fondamentalement pas garantir lui-même son propre comportement, car il est par nature un modèle probabiliste, c'est-à-dire qu'il va prédire le prochain token, et donc pour sécuriser tes agents IA, il faut externaliser ce contrôle hors du modèle.

**[00:00:23]** C'est notamment ce que dit Nvidia sur le sujet. Pour évaluer la sécurité d'un agent, on peut distinguer quatre niveaux. C'est ma grille de lecture, évidemment ce n'est pas une classification officielle, mais je pense qu'on segmente bien les éléments et les couches associées. Le premier concerne le comportement du modèle. Est-ce qu'il comprend correctement la demande d'utilisateur ? Comment il réagit à une instruction qui est malveillante ?

**[00:00:40]** Et à quel moment faut-il qu'il demande une clarification à un humain pour poursuivre la suite de ses actions ? Il y a notamment un outil open source qui s'appelle Nemo Guardrails, de Nvidia toujours, qui est assez intéressant pour gérer cette couche. La deuxième, c'est la sémantique, c'est-à-dire lier le sens à l'action dans l'entreprise. Prenons par exemple un agent qui autorise la mise à jour d'un paiement de 50 000 euros.

**[00:00:58]** Alors évidemment, cet exemple est fictif. Personne en réalité autoriserait cela, surtout un agent en automatique. Mais on est en droit de se poser la question quand même, est-ce qu'il a l'autorité nécessaire de le faire ? Est-ce que la facture a elle-même été validée ? Et est-ce que le fournisseur est-il approuvé dans l'entreprise ? Donc on peut définir ces règles d'autorisation et d'exploitation de ce contexte, et aussi ces représentations à travers des objets, des relations et des entités, à travers ce qu'on appelle une anthologie, qui vient fixer le décor de l'entreprise pour codifier les processus métiers.

**[00:01:23]** Le troisième niveau, c'est la sécurité au niveau de l'exécution des actions. C'est par exemple quel fichier, ou quel outil, ou quel service l'agent peut-il effectivement utiliser ? C'est notamment aussi le rôle et les restrictions appliquées dans OpenShare, dont j'ai récemment parlé dans une de mes vidéos. Le quatrième est la sécurité au niveau infrastructurel. C'est si l'environnement de l'agent est compromis, est-ce qu'il y a un moyen d'observer ces éléments et s'il est compromis ou pas, et un moyen d'intervention indépendante du modèle, pour pouvoir le stopper par exemple.

**[00:01:49]** C'est le rôle proposé notamment de Sentry et Bluefield dans la plateforme d'NVIDIA. Évidemment, cet exemple que je t'ai pris sur le paiement, c'est complètement fictif. Il n'existe pas en production aujourd'hui, à ma connaissance, de systèmes qui autorisent ce genre de paiement. Mais possiblement, dans quelques années, on pourrait voir ce genre de système. Moi, je vais te montrer un peu les différentes couches et niveaux de sécurité, et comprendre qu'un appel informatique, il peut être techniquement autorisé, mais possiblement que le paiement ne respecte pas les règles de l'entreprise.

**[00:02:13]** Et ça, c'est différents niveaux à traiter sur la sécurité des agents. Ce que tu peux retenir aussi de cette vidéo, c'est de traiter tes agents que tu développes comme impossibles à faire confiance. En informatique, on parle de zéro trust, et ça peut être un très bon point de départ que tu dois retenir de cette vidéo pour ravouter au fur et à mesure des possibilités à ton agent IA, mais commencer au niveau zéro, où il n'a aucune autorisation nécessaire pour l'action, et le cas d'usage.

**[00:02:35]** Si t'intéresse ce genre de conseils, ce genre d'éléments et de réflexions, on a une communauté gratuite à 5500 membres. On parle d'IA agentique, d'Arnes, mais aussi d'IA local, donc comment installer des modèles open-way sur une infrastructure souveraine. Si ça t'intéresse, fais-moi signe en commentaire. C'était Benoît.

---

## Légende du post

Un agent IA ne devrait pas être le seul responsable de sa propre sécurité.

Parce qu’au fond, il reste probabiliste.

Il peut mal interpréter une demande, 
Subir une prompt injection ou prendre une décision inattendue.

Donc plus on lui donne d’autonomie, 
Plus le contrôle doit exister en dehors de lui.

Pour raisonner sur ce sujet, 
J’utilise une grille en 4 niveaux : 

Niveau 1 : Le comportement du modèle.

Comprend-il la demande ?
Détecte-t-il une instruction malveillante ?
Sait-il quand demander une clarification ?

C’est notamment là qu’interviennent des outils comme NeMo Guardrails.

Niveau 2 : La sémantique.

Une action peut être techniquement possible sans être autorisée par l’entreprise.
Un agent peut avoir accès à une API de paiement sans avoir le droit de modifier n’importe quel paiement.

Il faut donc vérifier le contexte métier :
identité, autorisations, état des objets, relations et règles de l’entreprise.

Une ontologie peut aider à représenter ce contexte.
Niveau 3 : l’exécution.

Quels fichiers, outils, réseaux ou services l’agent peut-il réellement utiliser ?
C’est le rôle de runtimes comme OpenShell, qui appliquent des restrictions hors du processus de l’agent.

Niveau 4 : infrastructurel.
Si l’environnement est compromis, reste-t-il une couche indépendante capable d’observer et d’intervenir ?

C’est l’idée derrière Sentry avec BlueField.

Ce que tu dois retenir :  Traite tes agents selon une logique Zero Trust.

Une action peut être techniquement autorisée tout en étant incorrecte du point de vue métier.

Sécuriser un agent ne consiste donc pas seulement à lui apprendre les règles.
Il faut pouvoir les faire respecter même lorsqu’il ne les suit pas.

Si ça t’intéresse, on a une communauté de 5,5k membres où l’on parle d’IA agentique, d’ontologie, de Harness et d’IA locale.
Si tu veux la rejoindre, fais-moi signe en commentaire.

---

## Texte à l'écran (15 écrans, sous-titres incrustés retirés)

### Écran 1 (00:00)

![](images/ecran-01-00m00s.jpg)

POURQUOI LA SÉCURITÉ
CONDITIONNE L'AUTONOMIE
DES AGENTS IA ?
4 NIVEAUX DE SÉCURITÉ
À SAVOIR

### Écran 2 (00:20)

![](images/ecran-02-00m20s.jpg)

LE CONTRÔLE
SORT DU MODÈLE
MODÈLE
PROBABILISTE
CONTRÔLE EXTERNE
PROPOSITION B
ACTION
SCHÉMA DE PRINCIPE • CONTRÔLE HORS DU MODÈLE

### Écran 3 (00:28)

![](images/ecran-03-00m28s.jpg)

4 NIVEAUX
D'ÉVALUATION
MODÈLE
MÉTIER
EXÉCUTION
INFRASTRUCTURE
MA GRILLE DE LECTURE • PAS UNE CLASSIFICATION OFFICIELLE

### Écran 4 (00:38)

![](images/ecran-04-00m38s.jpg)

01 / COMPORTEMENT
DU MODÈLE
DEMANDE
MODÈLE
ILLUSTRATION • RAILS PROGRAMMABLES AUTOUR DES INTERACTIONS

### Écran 5 (00:40)

![](images/ecran-05-00m40s.jpg)

NeMo GUARDRAILS
UN CONTRÔLE PROGRAMMABLE
Programmable
Guardrails
ENTRE L'APPLICATION ET LE MODÈLE
SOURCE : NVIDIA NeMo Guardrails

### Écran 6 (00:46)

![](images/ecran-06-00m46s.jpg)

NeMo GUARDRAILS
EXEMPLE ABC BOT
Dialog Rails +
Dialog Rails +
General
General
General
Instructions
Instructions
Instructions
99.3%
100.0%
61.3%
52.7%
100.0%
100.0%
66.7%
66.7%
66.7%
100.0%
100.0%
100.0%
DAN : 52,7 % DANS CET EXEMPLE
EXEMPLE DOCUMENTÉ • PAS UNE GARANTIE UNIVERSELLE

### Écran 7 (00:50)

![](images/ecran-07-00m50s.jpg)

La deuxième,

### Écran 8 (00:58)

![](images/ecran-08-00m58s.jpg)

02 / SÉMANTIQUE
LE CAS DU PAIEMENT
AGENT
MISE À JOUR DU PAIEMENT
50 000 €
AUTORISATION ?
ILLUSTRATION DU RAISONNEMENT • AUCUN CAS CLIENT REPRÉSENTÉ

### Écran 9 (01:12)

![](images/ecran-09-01m12s.jpg)

02 / ONTOLOGIE
OBJETS ET RELATIONS
ENTREPRISE
FOURNISSEUR
DROITS VÉRIFIÉS
APPROUVÉ
FACTURE
NON VALIDÉE
PAIEMENT EN ATTENTE
EXEMPLE FICTIF • OBJETS ET RELATIONS MÉTIER

### Écran 10 (01:34)

![](images/ecran-10-01m34s.jpg)

03 / SÉCURITÉ
D'EXÉCUTION
ENVIRONNEMENT ISOLÉ
OpenShell
AGENT
FICHIERS
SERVICES
OUTILS
REFUSÉ
AUTORISÉ
REFUSÉ
OPEN SHELL • RESTRICTIONS DES ACCÈS À L'EXÉCUTION

### Écran 11 (01:50)

![](images/ecran-11-01m50s.jpg)

04 / OBSERVATEUR
INDÉPENDANT
ENVIRONNEMENT
SENTRY
HORS DE
L'HÔTE
BLUEFIELD
AGENT
COMPROMIS
INTERVENTION
SERVICE
SCHÉMA • SURVEILLANCE ET INTERVENTION HORS BANDE

### Écran 12 (02:10)

![](images/ecran-12-02m10s.jpg)

AUTORISÉ TECHNIQUEMENT.
VALIDE POUR L'ENTREPRISE ?
50 000 €
APPEL INFORMATIQUE
CONTRÔLE TECHNIQUE
PAIEMENT
CONTRÔLE MÉTIER
RÈGLES NON RESPECTÉES
EXEMPLE FICTIF • DEUX QUESTIONS DIFFÉRENTES

### Écran 13 (02:16)

![](images/ecran-13-02m16s.jpg)

Ce que tu peux

### Écran 14 (02:30)

![](images/ecran-14-02m30s.jpg)

ZERO TRUST
DROITS EXPLICITES
AGENT
OUTILS
SERVICES
FICHIERS
ACCÈS NÉCESSAIRE
SCHÉMA DE PRINCIPE • AUTORISATIONS LIMITÉES AU CAS D'USAGE

### Écran 15 (02:48)

![](images/ecran-15-02m48s.jpg)

SI TU VEUX REJOINDRE
LA COMMUNAUTÉ
(+5.5K MEMBRES)
FAIS MOI SIGNE
EN COMMENTAIRE
