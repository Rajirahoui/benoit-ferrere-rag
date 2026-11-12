Source : https://www.instagram.com/benoit.ferrere/reel/DfFAHB0NZLv/

---
type: transcript
title: "20-benoit-ferrere-DfFAHB0NZLv"
source_url: "fichier local: 20-benoit-ferrere-DfFAHB0NZLv.m4a"
chaine: "(fichier local)"
duree: 1m50s
publie: 2026-10-29
capture: 2026-11-12
methode: whisper (whisper-large-v3-turbo)
mots: 444
tags: [ecom, raw, transcript]
---

# 20-benoit-ferrere-DfFAHB0NZLv

> Transcript brut — couche `raw/`, **immuable** (cf [[CLAUDE.md]] § INTELLIGENCE).
> Source : fichier local: 20-benoit-ferrere-DfFAHB0NZLv.m4a · (fichier local) · 1m50s · methode : whisper (whisper-large-v3-turbo)
> Citation dans le wiki : `(source: [[2026-11-12-20-benoit-ferrere-DfFAHB0NZLv]] @HH:MM:SS)`
> Ingestion : `/ingest-video` ou [[_Ressources/Recette transcription vidéo]] § 3.

---

**[00:00:00]** J'aimerais faire part dans cette vidéo d'une réflexion que j'ai eue très récemment, c'est qu'on est en train de déployer des agents IA dans des entreprises qui ne comprennent parfois même pas leurs propres données. Et c'est terrible, et je pense que ça va amplifier une dette beaucoup plus coûteuse qu'on ne l'imagine. C'est la dette de sens. J'explique tout ça dans cette vidéo. Alors, chez un de nos clients, ils avaient une seule facture, qui pouvait correspondre à 2, 3, parfois jusqu'à 10 enregistrements dans l'ERP.

**[00:00:20]** Et pourquoi cela ? Parce qu'en fait, au fil des migrations et des développements et des prestataires, certaines informations avaient été dupliquées ou réutilisées pour correspondre à leur système et leur applicatif. Maintenant, demande à un agent combien de factures ont été émises. Il doit compter quoi ? 10 enregistrements, une facture, quel statut doit-il exclure ? Sans définition explicite, même le meilleur modèle ne va pas pouvoir deviner la bonne règle métier.

**[00:00:39]** C'est ce que j'appelle moi personnellement la crise de sens. Et c'est là qu'intervient la couche sémantique. Son objectif, c'est de rendre explicite ce sens sur tes données, indépendamment des applications qui les stockent ou tes systèmes. Mais évidemment, comment tu l'as construit ? Ça, c'est déjà un point assez intéressant. Tu pars d'un cas d'usage métier. Tu vas identifier des entités. Le plus simple, c'est facture client contrat. Tu vas définir leurs relations, leurs règles et leurs calculs de chaque terme

**[00:00:58]** et ce que chaque terme signifie précisément. Ensuite, tu relis ces concepts au champ de ton ERP et de ton CRM. C'est ce qu'on va appeler la phase de mapping des éléments. Évidemment, ces définitions doivent être validées par le métier, testées et gouvernées dans le temps. Et avec notre plateforme et notre thèse, notamment l'anthologie opérationnelle, tu peux aller encore plus loin que cette représentation sémantique,

**[00:01:16]** en représentant aussi des actions possibles sur ces entités. Donc demain, quand tu changes ton ERP, ton CRM dans ton entreprise, tu adaptes tes mappings plutôt que de reconstruire tes définitions d'une facture dans chaque application. Et c'est là l'intérêt, c'est que la couche sémantique ne va pas rendre ton LLM plus intelligent au final, elle va surtout lui éviter d'avoir à interpréter ce que ton entreprise n'a jamais formalisé.

**[00:01:35]** Ou ce qui a été retenu ou mémorisé par certaines personnes dans ton équipe au fur et à mesure qu'ils ont développé les éléments. Ça t'intéresse, on a une communauté où on parle de ces sujets-là, d'anthologie, rag hybride, rag graph rag, ou même encore comment implémenter l'IA local sur une infrastructure souveraine. Si ça t'intéresse, fais-moi signe en commentaire et je t'envoie le lien.

---

## Légende du post

On déploie des agents IA dans des entreprises qui ne comprennent parfois même plus leurs propres données.

Et je pense qu’on risque d’amplifier une dette déjà présente : La dette de sens.

Chez l’un de nos clients,
Une seule facture pouvait correspondre à 2, 3, parfois 10 enregistrements dans l’ERP.

Créé au fil des migrations et des développements, des informations avaient été dupliquées ou réutilisées.

Maintenant, demande à un agent combien de factures ont été émises.

Il doit compter quoi ?
Les lignes ? Les factures distinctes ? Quels statuts doit-il exclure ?
Même avec un accès aux données, il lui manque la définition de ce qu’il doit compter.

C’est ce que j’appelle ici une crise de sens.

Donc, comment rendre ce sens exploitable ?

Tu pars de questions métiers précises.
Puis tu définis les objets concernés : facture, client, contrat.
Leurs relations, leurs règles de calcul et ce qui permet d’identifier une même facture à travers plusieurs enregistrements.

Ensuite, tu relies ces concepts aux champs de tes systèmes.
C’est le mapping.

La couche sémantique rend ces définitions explicites et réutilisables, indépendamment des applications qui stockent les données.

Et si ton ERP change,

Tu adaptes les correspondances avec le nouveau système, en vérifiant que les règles métier restent valides.

Ces définitions doivent aussi avoir un responsable côté métier, être testées et évoluer quand les usages changent.

(Reco livre : Designing and Implementing Semantic Data Layers, de Dave Wells.)

Avec une ontologie opérationnelle, tu peux aussi représenter les actions possibles sur ces objets.

Leur exécution reste soumise aux droits et aux contrôles de ton application.

Note : formaliser le sens ne corrige pas tes doublons ou les erreurs dans les données sources.

On a une communauté gratuite de plus de 5,9k membres où l’on parle d’ontologie, d’IA agentique, de RAG hybride, de GraphRAG et d’IA locale.
Si tu veux la rejoindre, fais-moi signe en commentaire.

---

## Texte à l'écran (19 écrans, sous-titres incrustés retirés)

### Écran 1 (00:06)

![](images/ecran-01-00m06s.jpg)

MA REFLEXION SUR L'IA
ON EST DANS UNE CRISE DE SENS
AGENTS IA → DONNÉES → ENTREPRISE

### Écran 2 (00:10)

![](images/ecran-02-00m10s.jpg)

LA DETTE DE SENS
DÉPLOYER → DONNÉES → QUEL SENS ?

### Écran 3 (00:15)

![](images/ecran-03-00m15s.jpg)

UNE FACTURE
1 FACTURE → ERP

### Écran 4 (00:18)

![](images/ecran-04-00m18s.jpg)

PLUSIEURS ENREGISTREMENTS
1 FACTURE → 10 ENREGISTREMENTS

### Écran 5 (00:28)

![](images/ecran-05-00m28s.jpg)

LES SYSTÈMES ÉVOLUENT
1 FACTURE → 10 ENREGISTREMENTS
MIGRATIONS · DÉVELOPPEMENTS

### Écran 6 (00:30)

![](images/ecran-06-00m30s.jpg)

COMBIEN DE FACTURES ?
1 FACTURE → 10 ENREGISTREMENTS → AGENT IA
1 ? 10 ?
STATUT ?

### Écran 7 (00:34)

![](images/ecran-07-00m34s.jpg)

UNE RÈGLE MANQUE
1 FACTURE → 10 ENREGISTREMENTS → AGENT IA
1 ? 10 ?
STATUT ?

### Écran 8 (00:38)

![](images/ecran-08-00m38s.jpg)

DÉFINIR AVANT DE COMPTER
QUELLE RÈGLE MÉTIER ?
1 FACTURE → 10 ENREGISTREMENTS → AGENT IA
STATUT ?

### Écran 9 (00:48)

![](images/ecran-09-00m48s.jpg)

RENDRE LE SENS EXPLICITE
DÉFINITION MÉTIER → DONNÉES

### Écran 10 (00:54)

![](images/ecran-10-00m54s.jpg)

PARTIR DU MÉTIER
CLIENT · FACTURE · CONTRAT
IDENTIFIER LES ENTITÉS

### Écran 11 (01:00)

![](images/ecran-11-01m00s.jpg)

RELATIONS · RÈGLES
CLIENT — FACTURE — CONTRAT
DÉFINIR LES RELATIONS

### Écran 12 (01:06)

![](images/ecran-12-01m06s.jpg)

RELIER AUX CHAMPS
FACTURE
FACTURE_ID → ERP
RÉF. FACTURE → CRM

### Écran 13 (01:10)

![](images/ecran-13-01m10s.jpg)

VALIDER · TESTER · GOUVERNER
FACTURE
FACTURE_ID → ERP
RÉF. FACTURE → CRM
MÉTIER ✓

### Écran 14 (01:18)

![](images/ecran-14-01m18s.jpg)

ONTOLOGIE OPÉRATIONNELLE
FACTURE → ACTION POSSIBLE

### Écran 15 (01:22)

![](images/ecran-15-01m22s.jpg)

LES SYSTÈMES CHANGENT
FACTURE
INVOICE_ID → ERP B
RÉF. FACTURE → CRM

### Écran 16 (01:26)

![](images/ecran-16-01m26s.jpg)

LA DÉFINITION RESTE
FACTURE
INVOICE_ID → ERP B
RÉF. FACTURE → CRM
MAPPINGS ADAPTÉS

### Écran 17 (01:34)

![](images/ecran-17-01m34s.jpg)

EXPLICITER LE CONTEXTE
FACTURE
INVOICE_ID → ERP B
RÉF. FACTURE → CRM

### Écran 18 (01:38)

![](images/ecran-18-01m38s.jpg)

LE SAVOIR DE TON ÉQUIPE
SAVOIR MÉTIER → EXPLICITE → AGENT IA
TRANSMETTRE LE CONTEXTE

### Écran 19 (01:44)

![](images/ecran-19-01m44s.jpg)

REJOINS NOTRE COMMUNAUTÉ (+5,9K MEMBRES)
FAIS-MOI SIGNE EN COMMENTAIRE
