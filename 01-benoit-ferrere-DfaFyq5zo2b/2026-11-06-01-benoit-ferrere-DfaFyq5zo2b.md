Source : https://www.instagram.com/benoit.ferrere/reel/DfaFyq5zo2b/

---
type: transcript
title: "Video by benoit.ferrere"
source_url: "https://www.instagram.com/benoit.ferrere/reel/DfaFyq5zo2b/"
chaine: "Benoit Ferrere"
duree: inconnue
publie: 2026-11-06
capture: 2026-11-10
methode: whisper (whisper-large-v3-turbo)
mots: 892
tags: [ecom, raw, transcript]
---

# Video by benoit.ferrere

> Transcript brut — couche `raw/`, **immuable** (cf [[CLAUDE.md]] § INTELLIGENCE).
> Source : https://www.instagram.com/benoit.ferrere/reel/DfaFyq5zo2b/ · Benoit Ferrere · inconnue · methode : whisper (whisper-large-v3-turbo)
> Citation dans le wiki : `(source: [[2026-11-06-01-benoit-ferrere-DfaFyq5zo2b]] @HH:MM:SS)`
> Ingestion : `/ingest-video` ou [[_Ressources/Recette transcription vidéo]] § 3.

---

**[00:00:00]** Le recall, la précision, le MRR ou le NDCG, ici on va parler de ces métriques et t'expliquer comment elles fonctionnent. Donc évidemment, qu'est-ce que ces métriques mesurent dans la recherche de ton RAC ? Et le fameux oracle, à quoi il sert ? On va décortiquer ça. Dans un RAC, tu récupères des passages pour les donner à ton modèle pour qu'il génère une réponse. Ici, on va évaluer précisément l'étape de recherche des documents, des chunks de passage, avant même la réponse générée.

**[00:00:20]** Pour ce faire, il faut évidemment que tu aies des questions de référence et surtout les passages jugés pertinents pour chacune. Prenons une question sur la résiliation d'un contrat. Dans notre exemple ici, on a trois passages qui sont pertinents. Ce seraient des passages par exemple de préavis, de frais ou même des exceptions qui seraient dans un document. On veut vérifier qu'il remonte bien dans la sélection de recherche.

**[00:00:37]** Ton système renvoie cinq résultats, le préavis arrive en deuxième, le frais en quatrième et les exceptions sont complètement absentes de ces cinq résultats. Déjà pour commencer, la liste qui arrive généralement en recherche, on appelle ça le top cas, qui signifie les cas premiers résultats qui sont obtenus dans une liste. Donc par exemple, top 5, ce sont les cinq premiers résultats. Et donc dans Recol5, le arroba 5 indique qu'on évalue à cette limite.

**[00:00:57]** La première métrique, comme tu l'as pu le voir, c'est le Recol ou Rappel en français. Sur ces trois passages, pertinents, identifiés, tu en as retrouvé deux. Donc ici, tu auras un Recol sur cinq éléments. Donc on prend une liste de cinq. Deux éléments sur trois qui sont récupérés, soit environ 67% des éléments récupérés. Ça répond à la question, quelle part de ce qu'il fallait retrouver effectivement présent dans la liste et la taille définie ?

**[00:01:15]** Ça ne suffit pas à dire combien de résultats inutiles tu as ajouté dans les cinq passages. Mais la deuxième métrique permet de le définir et c'est la précision. Donc une précision sur cinq va dire que sur cinq éléments, tu as deux pertinents comme je l'expliquais. Soit on a une précision sur cinq de 40%. Tu peux évidemment augmenter le nombre de résultats et retrouver les exceptions. Ton rappel va donc monter. Mais si tu ajoutes beaucoup de passages inutiles, la précision, elle, elle peut baisser.

**[00:01:34]** Donc c'est un compromis entre les deux. Et attention, ici, on a une autre métrique qui est tout jacente, qui s'appelle le Hit, qui peut être pertinent dans certaines évaluations. Mais ici, lui, il calcule le au moins un des éléments est présent dans les cinq résultats. Et si par exemple, un seul élément est présent dans les cinq, alors c'est noté un ou zéro. Donc ça veut dire uniquement au moins un, mais ça ne veut pas dire que les quatre sont pertinents ou non.

**[00:01:50]** Et c'est ici toute la nuance. Maintenant que tu as une précision et que tu sais que les bons passages sont là dans cette liste, est-ce qu'ils arrivent tout en haut de la liste ? Parce qu'évidemment, dans un LLM, le sens des éléments et la hauteur dans laquelle ils sont remontés a une pertinence pour la réponse générée. La troisième métrique le permet de le faire, c'est le MRR. Ici, on va regarder le rang du premier résultat pertinent et on prend son inverse.

**[00:02:08]** C'est-à-dire qu'ici, si un élément pertinent arrive en deuxième, il sera divisé par deux, c'est-à-dire un divisé par deux, donc zéro cinq. S'il est à troisième, on est sur un sur trois, le premier, ça serait évidemment un. Le MRR sur cinq est la moyenne de ses valeurs sur tes questions. Il est donc utile pour savoir si un bon résultat arrive vite dans la liste et au sommet, mais il ne récompense pas le fait de retrouver ensuite tous les autres.

**[00:02:28]** La quatrième métrique ici, c'est le NDCG. Tu attribues des niveaux de pertinence au passage, puis tu calcules un score qui donne davantage de poids aux premières positions. Et tu divises ce score par celui du classement idéal, construit avec tes jugements de pertinence. Donc un va signifier que tu as atteint ce classement idéal à la limite évalue. Ça te permet de distinguer un passage qui répond précisément à la question d'un passage seulement lié au sujet.

**[00:02:48]** Et je te parlais d'un oracle dans tout ça. Ici, ce n'est pas une métrique unique. Ici, on parle d'un classement oracle. Tu peux prendre par exemple 50 candidats récupérés avant le classement final, avec tes annotations. Tu les réordonnes parfaitement. Tu fais un jeu idéal. Puis tu recalcules ton score sur les cinq premiers. C'est entre guillemets le meilleur résultat hypothétique d'un reclassement de ces candidats que tu pourrais atteindre.

**[00:03:07]** Ce qui te permet de juger, de savoir sur quel état tu peux avancer et pouvoir avoir une cible et un objectif sur tes métriques. Si ça t'intéresse, on a une communauté de 6000 membres où l'on parle de ces sujets-là, que ce soit le RAG, comment évaluer évidemment une pipeline d'ingestion de RAG ou même de rétrivol, évidemment. Ou encore, implémenter des harnesses ou de l'IA locales sur une infrastructure souveraine. Fais-moi sinon commentaire et je t'envoie le lien.

---

## Légende du post

4 métriques à connaître pour évaluer la recherche de ton RAG : recall, précision, MRR et nDCG.

Pour comprendre,
Dans un RAG, tu recherches des passages dans tes documents pour les transmettre au modèle avant qu’il génère sa réponse.

Ici, on évalue ce que cette recherche retrouve et dans quel ordre. Le top K désigne les K premiers résultats renvoyés.

Prenons une question sur la résiliation d’un contrat. 

(Tu as identifié trois passages nécessaires : le préavis, les frais et les exceptions)

Ton système renvoie cinq résultats. Le préavis arrive en deuxième position, les frais en quatrième, et les exceptions sont absentes.

Le recall@5 mesure la part des passages pertinents retrouvés. Ici, tu en récupères deux sur trois, soit environ 67 %.

La précision@5 mesure la part des résultats renvoyés qui sont pertinents. Ici, deux sur cinq, soit 40 %.

Tu peux donc avoir un bon rappel tout en transmettant beaucoup de contenu inutile au modèle.

Maintenant, il faut regarder l’ordre.

Le premier résultat pertinent arrive au rang 2. Son rang réciproque vaut 1/2, soit 0,5. Le MRR est la moyenne de ces valeurs sur tes questions. Il permet de savoir si un premier passage utile remonte rapidement dans la liste.

Le nDCG utilise les niveaux de pertinence que tu attribues aux passages et donne davantage de poids aux premières positions. Il compare le classement obtenu au classement idéal construit avec ces annotations.

En bonus, le Hit@K vaut 1 si au moins un passage pertinent est présent, sinon 0. Il ne dit pas combien d’autres passages nécessaires manquent.

Note : un classement oracle réordonne idéalement les candidats déjà récupérés. Il permet d’estimer ce qu’un meilleur reclassement pourrait apporter. Si les exceptions sont absentes de ces candidats, le reclassement ne pourra pas les retrouver.

Si ça t’intéresse, on a une communauté de +6k membres où l’on parle de ces sujets-là : RAG, harness, ontologie ou installer une IA locale.
Fais-moi signe en commentaire et je t’envoie le lien.

---

## Texte à l'écran (18 écrans, sous-titres incrustés retirés)

### Écran 1 (00:00)

![](images/ecran-01-00m00s.jpg)

4 MÉTRIQUES POUR
ÉVALUER TON RAG
RECHERCHE
ÉVALUATION
RECALL
PERTINENT
PRÉCISION
HORS SUJET
MRR
PERTINENT
RÉSULTATS
AGENT RAG

### Écran 2 (00:14)

![](images/ecran-02-00m14s.jpg)

ÉVALUER LA RECHERCHE
CHUNKS
RECHERCHE
Contrats
Préavis
Top K chunks
Réponse
Frais
On évalue d'abord la recherche

### Écran 3 (00:20)

![](images/ecran-03-00m20s.jpg)

Pour ce faire

### Écran 4 (00:34)

![](images/ecran-04-00m34s.jpg)

3 PASSAGES PERTINENTS
QUESTION : RÉSILIER MON CONTRAT ?
EXCEPTION
PRÉAVIS
FRAIS
49 € de frais
Notifier 30 jours
Déménagement
PERTINENT
PERTINENT
PERTINENT
Exemple illustratif • 3 passages de référence

### Écran 5 (00:52)

![](images/ecran-05-00m52s.jpg)

TOP K = K RÉSULTATS
Publicité
Préavis • 30 jours
Sommaire
5 résultats
Frais • 49 €
Contact
Tous comptent, pertinents ou non

### Écran 6 (01:06)

![](images/ecran-06-01m06s.jpg)

RECALL@5
RÉFÉRENCES : 3
Publicité
Préavis v
Préavis • 30 jours
Frais v
Sommaire
Exception absente
Frais • 49 €
Contact
Retrouvés / tous les passages pertinents

### Écran 7 (01:18)

![](images/ecran-07-01m18s.jpg)

PRECISION@5
Publicité
2 utiles
3 résultats inutiles
Pertinents / résultats récupérés
La deuxième

### Écran 8 (01:22)

![](images/ecran-08-01m22s.jpg)

PRÉCISION @5
Publicité
Préavis • 30 jours
2/5
Sommaire
= 40 %
Frais • 49 €
3 résultats inutiles
Contact
Pertinents / résultats récupérés

### Écran 9 (01:28)

![](images/ecran-09-01m28s.jpg)

PLUS DE RÉSULTATS ?
Top 5
Recall : 67 %
Précision : 40 %
Plus de passages peut aussi ajouter du bruit

### Écran 10 (01:34)

![](images/ecran-10-01m34s.jpg)

PLUS DE RÉSULTATS ?
Top 10
Recall : 100 %
Précision : 30 %
Plus de passages peut aussi ajouter du bruit

### Écran 11 (01:50)

![](images/ecran-11-01m50s.jpg)

BONUS : HIT@5
DEUX CAS POSSIBLES
Publicité
Préavis • 30 jours
Au moins un pertinent
Sommaire
Frais • 49 €
Aucun pertinent
Hit@5 : oui ou non, pas une proportion

### Écran 12 (01:58)

![](images/ecran-12-01m58s.jpg)

LE RANG COMPTE
Publicité
Préavis • 30 jours
RANG 2
Sommaire
Premier pertinent
Frais • 49 €
Contact
Seul le premier résultat pertinent compte

### Écran 13 (02:08)

![](images/ecran-13-02m08s.jpg)

MRR : LE PREMIER PERTINENT
PREMIER PERTINENT
Autre résultat
1/2
BON PASSAGE
= 0,5
Autre résultat
Autre résultat
Autre résultat
Le rang augmente → le score baisse

### Écran 14 (02:18)

![](images/ecran-14-02m18s.jpg)

UNE MOYENNE PAR QUESTION
QUESTION 1 QUESTION 2 QUESTION 3 QUESTION 4
1/1 = 1
1/5 = 0‚20
1/2 = 0,50
1/3 = 0,33
MRR sur

### Écran 15 (02:20)

![](images/ecran-15-02m20s.jpg)

UNE MOYENNE PAR QUESTION
QUESTION 1 QUESTION 2 QUESTION 3 QUESTION 4
1/3 = 0,33 1/5 = 0,20
1/2 = 0,50
MRR@5 × 0,51
Aucun pertinent dans le Top 5 → 0

### Écran 16 (02:40)

![](images/ecran-16-02m40s.jpg)

EXEMPLE 2 • 5 DOCUMENTS
IDÉAL
RECLASSE
Réponse exacte
Réponse exacte
Passage utile
Passage utile
Lié au sujet
Lié au sujet
Hors sujet
Hors sujet
Contact
Contact
0 hors sujet • 1 lié • 2 utile • 3 réponse précise

### Écran 17 (03:02)

![](images/ecran-17-03m02s.jpg)

LE CLASSEMENT ORACLE
50 CANDIDATS
MEILLEUR TOP 5
Candidat 3
Candidat 8
Candidat 16
Candidat 32
Candidat 45
Absent des candidats ? Impossible à inventer

### Écran 18 (03:24)

![](images/ecran-18-03m24s.jpg)

SI TU VEUX REJOINDRE
NOTRE COMMUNAUTÉ
DE 6 000 MEMBRES
FAIS-MOI SIGNE
EN COMMENTAIRE
