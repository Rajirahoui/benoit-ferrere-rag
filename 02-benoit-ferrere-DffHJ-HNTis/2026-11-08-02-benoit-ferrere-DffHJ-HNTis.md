Source : https://www.instagram.com/benoit.ferrere/reel/DffHJ-HNTis/

---
type: transcript
title: "Video by benoit.ferrere"
source_url: "https://www.instagram.com/benoit.ferrere/reel/DffHJ-HNTis/"
chaine: "Benoit Ferrere"
duree: inconnue
publie: 2026-11-08
capture: 2026-11-10
methode: whisper (whisper-large-v3-turbo)
mots: 673
tags: [ecom, raw, transcript]
---

# Video by benoit.ferrere

> Transcript brut — couche `raw/`, **immuable** (cf [[CLAUDE.md]] § INTELLIGENCE).
> Source : https://www.instagram.com/benoit.ferrere/reel/DffHJ-HNTis/ · Benoit Ferrere · inconnue · methode : whisper (whisper-large-v3-turbo)
> Citation dans le wiki : `(source: [[2026-11-08-02-benoit-ferrere-DffHJ-HNTis]] @HH:MM:SS)`
> Ingestion : `/ingest-video` ou [[_Ressources/Recette transcription vidéo]] § 3.

---

**[00:00:00]** Ton rag possède un mauvais rappel, quelle technique tu dois utiliser pour améliorer ce rappel ? Est-ce que tu dois faire du hide, du query rewriting ou de la décomposition ? Évidemment avec les mêmes scores de départ tu peux avoir plusieurs causes différentes. Donc avant de choisir la technique il faut voir quelle information manque et à quel endroit tu la perds. Pour cette vidéo on va prendre plusieurs situations pour comprendre comment poser ce diagnostic et surtout choisir la technique adaptée à ton cas d'usage.

**[00:00:19]** La première situation c'est ton moteur ne retrouve donc pas la partie des passages pertinents pour ta question. Ici l'une des métriques intéressantes qui va te permettre de définir ou non ce diagnostic c'est le recall. Ici on va le définir à 10, c'est-à-dire que le rappel va être la part de passage pertinent connue que ton moteur retrouve. Et si on le définit à 10 ça veut dire qu'on regarde seulement les 10 premiers résultats.

**[00:00:36]** Donc sur une question tu as identifié 5 passages pertinents, tu en retrouves 3 dans ces 10 résultats, donc 3 sur 5 ça fait 60% de rappel. Il faudra vérifier que le passage attendu existe dans l'index et que les filtres permettent de le récupérer ou qu'ils n'ont pas évincé la donnée. Ensuite regarde la requête qui est envoyée. L'utilisateur par exemple peut demander et pour la version d'entreprise donc avec aucune information sans rappeler évidemment le produit ou reformuler avec l'historique pour obtenir une question qui est autonome.

**[00:01:00]** La deuxième situation, tu trouves une preuve mais pas toute celle nécessaire à générer une réponse qui est fière. Ici le contexte récolte de Ragaz peut t'aider à repérer les informations manquantes. Donc par exemple ton utilisateur compare 2 offres dans les 10 premiers résultats, ton moteur retrouve des passages sur la première mais rien sur la seconde. Sur cette question, une métrique qui serait intéressante c'est le hit.

**[00:01:17]** Ce qui veut dire que si au moins un passage est pertinent alors la métrique vaudra 1 sinon 0. Donc les passages sur la première offre vont suffire à obtenir 1 alors qu'il manque toute la seconde partie ou seconde info pour faire la comparaison. Si tu compares les prix, est-ce que tu as celui de chaque offre ? C'est ça qu'on va vérifier avec la couverture, c'est-à-dire avoir les preuves nécessaires pour chaque partie de la réponse.

**[00:01:33]** Ici tu pourrais faire ce qu'on appelle de la décomposition de questions, lancer une recherche pour chaque offre puis réunir les résultats. Évidemment si tu mesures le contexte récolte, il faut partir d'une réponse de référence et l'évaluateur dans la métrique de Ragaz va découper en affirmations puis va mesurer quelle part est appuyée par les passages récupérés. La troisième situation que je te propose c'est que les bons passages sont récupérés mais tout en bas de la liste.

**[00:01:51]** Donc ici on a un problème d'ordre des éléments. Les métriques qui vont être intéressantes ici c'est le MRR ou le NDCG. Alors le MRR c'est la moyenne de l'inverse du rang du premier résultat pertinent, c'est-à-dire que le premier a un point, le deuxième un demi-point et ainsi de suite. Le NDCG lui évalue l'ensemble du classement par rapport à un ordre idéal. Il récompense donc les résultats pertinents placés en haut en tenant compte des niveaux de pertinence si tes annotations les distinguent.

**[00:02:13]** Tu devras comparer les candidats avant la sélection et les passages finalement envoyés au modèle. Avec notamment un oracle de classement, tu vas pouvoir utiliser les annotations pour construire le meilleur ordre possible parmi les candidats. Et si cet ordre idéal améliore fortement le résultat de tes métriques, tu auras de quoi travailler avec notamment du re-ranking ou la sélection du contexte que tu feras en amont avant de l'injecter.

**[00:02:32]** Si ça t'intéresse, on a une communauté de plus de 6000 membres où l'on parle de ces sujets-là. Fais-moi signe en commentaire et je t'envoie le lien.

---

## Légende du post

Ton RAG a un mauvais rappel. Tu testes HyDE, le query rewriting ou la décomposition ?

Pour choisir, prends une question à laquelle ton RAG répond mal et suit le trajet de l’info, de l’index jusqu’aux passages envoyés au modèle.

L’ingénierie vient du diagnostic, à partir des métriques.
En comprenant ce quelle mesure et leurs combinaisons.
Qui détermine ou concentrer tes efforts.

Pour en comprendre je te propose un exercice avec 3 situations : 

Situation 1. Ton moteur rate des passages pertinents

Tu connais 5 passages utiles pour une question. Ton moteur en retrouve 3 dans les 10 premiers résultats. Ton Recall@10 est de 60 %.
Vérifie que les deux autres passages sont indexés et qu’aucun filtre ne les écarte. Puis regarde la requête. Si l’utilisateur demande « Et pour la version entreprise ? », récupère le nom du produit dans l’historique pour que la question se suffise à elle-même.

Situation 2. Tu as des preuves pour une partie de la réponse

Ton utilisateur veut comparer deux offres. Tu retrouves le prix de la première. Ton Hit@10 vaut déjà 1, alors qu’il te manque le second prix pour répondre.
Le Context Recall de Ragas découpe une réponse de référence en affirmations et mesure la part que les passages récupérés permettent de justifier. Ici, tu peux tester une recherche par offre, puis réunir les preuves.

Situation 3. Les bons passages sont trop bas dans la liste

Le prix de la deuxième offre est au rang 8. Tu n’envoies que les 5 premiers passages au modèle.
Pour le MRR, un premier résultat pertinent au rang 1 vaut 1. Au rang 2, il vaut 0,5. Tu fais la moyenne sur tes questions. Le nDCG compare ton classement à un ordre idéal et récompense les passages les plus pertinents placés en haut.

Pour voir ce qu’un reranking pourrait t’apporter, reprends les mêmes candidats et classe-les dans l’ordre idéal d’après tes annotations. Donne les 5 premiers au modèle. Si sa réponse s’améliore, tu sais où travailler avant de toucher à ta recherche.

Si tu veux creuser ce genre de cas, on a une communauté de plus de 6 000 membres où l’on parle de RAG, de harness, d’ontologie et d’installa

---

## Texte à l'écran (19 écrans, sous-titres incrustés retirés)

### Écran 1 (00:04)

![](images/ecran-01-00m04s.jpg)

3 SITUATIONS DE RAG
ET COMMENT ÉVALUER
MODELE
BASE DE DONNÉES → CHUNKS RÉCUPÉRÉS
3 • MAL CLASSÉS
1 • ABSENTS
2 • INCOMPLETS
HORS SUJET
A PASSAGE TROUVE
A PRIX TROUVE
¡ ? B ABSENT
B SANS CONDITIONS
3 PASSAGE UTILE

### Écran 2 (00:08)

![](images/ecran-02-00m08s.jpg)

UN SCORE, PLUSIEURS CAUSES
BASE DE DONNÉES
MODÈLE
CHUNKS RÉCUPÉRÉS
C contexte
A C
3 • MAL CLASSÉS
2 • INCOMPLETS
1 • ABSENTS
HORS SUJET
PASSAGE TROUVÉ
HORS SUJET
B CONDITIONS MANQUANTES
B NON RÉCUPÉRÉ
3 PASSAGE UTILE
Context Recall
MRR • nDCG
RecalI@K

### Écran 3 (00:24)

![](images/ecran-03-00m24s.jpg)

SITUATION 1
DES PASSAGES MANQUANTS
QUESTION : TARIFS DE L'OFFRE ENTREPRISE ?
RÉSULTATS RÉCUPÉRÉS
PASSAGES ATTENDUS
Introuvables
2 passages restent absents
Des passages nécessaires restent absents

### Écran 4 (00:30)

![](images/ecran-04-00m30s.jpg)

SITUATION 1
RECALL@10 : LES 10 PREMIERS
K = 10
Pertinents retrouvés dans le top 10
Tous les pertinents attendus
On ne regarde que les 10 premiers résultats

### Écran 5 (00:36)

![](images/ecran-05-00m36s.jpg)

SITUATION 1
3 RETROUVÉS SUR 5 ATTENDUS
QUESTION : TARIFS DE L'OFFRE ENTREPRISE ?
TOP 10 RÉCUPÉRÉ
5 PASSAGES ATTENDUS
3 retrouvés
2 passages restent absents
Recall = retrouvés / tous les pertinents

### Écran 6 (00:48)

![](images/ecran-06-00m48s.jpg)

SITUATION 1
INDEX ET FILTRES
PASSAGE B
FILTRE
INDEX
Prix entreprise
89 € / mois

### Écran 7 (00:56)

![](images/ecran-07-00m56s.jpg)

SITUATION 1
COMPLÉTER LA REQUÊTE
HISTORIQUE
REQUÊTE AUTONOME
Produit : Atlas CRM
Quel prix pour
ET LA VERSION
ENTREPRISE ?
PRODUIT CONSERVÉ
Réécrire avec le contexte utile

### Écran 8 (01:14)

![](images/ecran-08-01m14s.jpg)

SITUATION 2
QUESTION : COMPARER LES PRIX DE A ET B
OFFRE B
OFFRE A
AU MOINS
Prix inconnu
49 € / mois
UN PERTINENT
Passage retrouve
Aucun passage
Hit = 1
PREUVE ABSENTE
PREUVE DISPONIBLE
Hit = 1 ne garantit pas une réponse complète

### Écran 9 (01:18)

![](images/ecran-09-01m18s.jpg)

SITUATION 2
AU MOINS UN PERTINENT ?
AUCUN PERTINENT
AU MOINS 1 PERTINENT
Hit@K : un résultat binaire

### Écran 10 (01:22)

![](images/ecran-10-01m22s.jpg)

SITUATION 2
COUVRIR CHAQUE PARTIE
QUESTION : COMPARER LES PRIX DE A ET B
OFFRE A
OFFRE B
COUVERTURE
Prix inconnu
49 € / mois
1/2
Passage retrouve
Aucun passage
Incomplète
PREUVE DISPONIBLE
PREUVE ABSENTE
Il faut une preuve pour chaque offre

### Écran 11 (01:36)

![](images/ecran-11-01m36s.jpg)

SITUATION 2
UNE RECHERCHE PAR OFFRE
QUEL PRIX POUR A ?
QUEL PRIX POUR B?
Une recherche par sous-question

### Écran 12 (01:44)

![](images/ecran-12-01m44s.jpg)

SITUATION 2
CONTEXT RECALL
RÉFÉRENCE
A : 49 € / MOIS
Justifié par le passage A V
A coûte 49 € / mois.
B coûte 89 € / mois.
B : 89 € / MOIS
Aucune preuve récupérée
Context Recall : 1 affirmation appuyée sur 2

### Écran 13 (01:48)

![](images/ecran-13-01m48s.jpg)

SITUATION 3
LES BONS PASSAGES TROP BAS
RÉSULTATS CLASSÉS
BON PASSAGE
Autre passage
Autre passage
RANG 5
Autre passage
Trop bas
Autre passage
Prix B • 89 €
Présent dans la liste, mais mal classé

### Écran 14 (02:02)

![](images/ecran-14-02m02s.jpg)

SITUATION 3
MRR : LE PREMIER PERTINENT
RÉSULTATS CLASSÉS
PREMIER PERTINENT
Autre passage
Prix B • 89 €
Autre passage
Autre passage
Autre passage
MRR : moyenne des inverses du premier rang

### Écran 15 (02:04)

![](images/ecran-15-02m04s.jpg)

SITUATION 3
IDÉAL
RÉEL
Pub
Prix A • 49 €
Prix A • 49 €
Prix B • 89 €
Contact
Tarifs pro
Pub
Prix B • 89 €
Contact
Tarifs pro

### Écran 16 (02:14)

![](images/ecran-16-02m14s.jpg)

SITUATION 3
TESTER LE MEILLEUR ORDRE
CONTEXTE ENVOYE
50 CANDIDATS DISPONIBLES
Passage 1
Passage 8 • pertinent
Passage 10
Passage 15
Passage 16 • pertinent
Quels passages arrivent au modèle ?

### Écran 17 (02:20)

![](images/ecran-17-02m20s.jpg)

SITUATION 3
TESTER LE MEILLEUR ORDRE
MEILLEUR TOP 5
50 CANDIDATS DISPONIBLES
Passage 3 • pertinent
Passage 8 • pertinent
Passage 16 • pertinent
Passage 32 • pertinent
Passage 45 • pertinent
L'oracle réordonne uniquement les candidats présents

### Écran 18 (02:30)

![](images/ecran-18-02m30s.jpg)

SITUATION 3
RÉORDONNER AVANT LE LLM
IDÉAL
Prix A • 49 €
Prix A • 49 €
Prix B • 89 €
Prix B • 89 €
Tarifs pro
Tarifs pro
Pub
Pub
Contact
Contact

### Écran 19 (02:32)

![](images/ecran-19-02m32s.jpg)

SI TU VEUX REJOINDRE
NOTRE COMMUNAUTÉ
DE 6 000 MEMBRES
FAIS-MOI SIGNE
EN COMMENTAIRE
