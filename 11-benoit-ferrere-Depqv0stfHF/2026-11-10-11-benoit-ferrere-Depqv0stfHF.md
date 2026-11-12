Source : https://www.instagram.com/benoit.ferrere/reel/Depqv0stfHF/

---
type: transcript
title: "11-benoit-ferrere-Depqv0stfHF"
source_url: "fichier local: 11-benoit-ferrere-Depqv0stfHF.m4a"
chaine: "(fichier local)"
duree: 1m45s
publie: inconnu
capture: 2026-11-10
methode: whisper (whisper-large-v3-turbo)
mots: 407
tags: [ecom, raw, transcript]
---

# 11-benoit-ferrere-Depqv0stfHF

> Transcript brut — couche `raw/`, **immuable** (cf [[CLAUDE.md]] § INTELLIGENCE).
> Source : fichier local: 11-benoit-ferrere-Depqv0stfHF.m4a · (fichier local) · 1m45s · methode : whisper (whisper-large-v3-turbo)
> Citation dans le wiki : `(source: [[2026-11-10-11-benoit-ferrere-Depqv0stfHF]] @HH:MM:SS)`
> Ingestion : `/ingest-video` ou [[_Ressources/Recette transcription vidéo]] § 3.

---

**[00:00:00]** C'est quoi le mixture of experts et pourquoi tu peux faire tourner des modèles très lourds sur peu de mémoire GPU ? Dans un transformeur classique, tu retrouves des blocs appelés les feed-forward. Ce sont des réseaux qui transforment les représentations des tokens après le mécanisme d'attention. Dans un modèle dense, ces blocs sont tous utilisés à chaque passage. Avec une architecture mixture of experts, ou MOE, le principe est différent.

**[00:00:19]** Au lieu d'avoir un seul réseau feed-forward dans certaines couches, tu les remplaces par plusieurs sous-réseaux qu'on appelle des experts, et tu ne les exécutes pas tous absolument. Tu ajoutes un mécanisme appelé router, c'est un petit réseau qui va calculer un score pour chaque expert, puis sélectionner uniquement ceux à activer. Et ce choix se fait pour chaque token dans chaque couche MO. Deux tokens différents ne vont donc pas forcément mobiliser les mêmes experts.

**[00:00:40]** Prenons un modèle qu'il est, QoN 3.5 A17B, sorti en février 2026. Dans ces couches MOE, il possède 512 experts, mais le router n'en sélectionne que 10, auxquels s'ajoute un expert qui est partagé, toujours actif. Ça veut dire que dans tes 397 milliards de paramètres au total, tu as seulement 17 milliards de paramètres actifs. Et plus récemment, tu retrouves cette logique sur NemoTron 3.5 Lighting, en août 2026, 30 milliards de paramètres, mais seulement 3 milliards actifs.

**[00:01:02]** Mais il y a deux nuances à comprendre, c'est que ces experts ne sont pas des LLM qui sont indépendants, spécialisés manuellement dans le code ou les mathématiques, ils apprennent leurs spécifications pendant l'entraînement. Et surtout, 17 milliards de paramètres actifs ne veut pas dire que tu as besoin de charger que 17 milliards en mémoire. Tu vas devoir toujours stocker l'ensemble des experts ou le charger au moment nécessaire.

**[00:01:20]** Et si tu les répartis sur plusieurs GPU, tu ajoutes des communications entre eux, ce qui peut réduire les gains de performance. Donc le mixture of experts ne fait pas disparaître le coût des gros LLM. Il permet d'augmenter leur capacité sans augmenter proportionnellement le calcul pour chaque token. La mémoire nécessaire et la manière dont tu répartis les experts reste des contraintes qui sont importantes. Ça t'intéresse ?

**[00:01:37]** On a une communauté de plus de 5700 membres où l'on parle de ces sujets-là, que ce soit l'anthologie, l'inférence, le airness ou l'IA local. Si tu veux la rejoindre, fais-moi signe en commentaire. Merci.

---

## Légende du post

C’est quoi le MoE ? Mixture of Experts (en 2 min).

Prenons comme exemple : 

Qwen3.5-397B-A17B un modèle qui possède cette architecture.

Il possède 397 milliards de paramètres au total.
Pour le déployer, tu dois comprendre ce que chacun de ces chiffres implique.

Ce qui change sur le Mixture of Experts,

C’est que dans certaines couches du Transformer, le réseau feed-forward est remplacé par plusieurs sous-réseaux : les experts.

Et pour chaque token, un routeur calcule des scores et sélectionne une partie des experts. Leurs résultats sont ensuite combinés avec des poids.

Et cette sélection recommence dans chaque couche MoE.

Donc deux tokens d’une même phrase peuvent donc mobiliser des experts différents.

Sur ce modèle LLM, chaque couche MoE possède 512 experts routés.
10 sont sélectionnés par token, auxquels s’ajoute un expert partagé, toujours actif.

C’est ce fonctionnement qui permet d’augmenter la capacité du modèle sans faire travailler tous ses paramètres à chaque passage.

Et quand on parle d’experts, il faut éviter de les imaginer comme une équipe de LLM avec un développeur, un mathématicien et un traducteur.

Ce sont des sous-réseaux dont la spécialisation s’apprend pendant l’entraînement.

Pour l’infrastructure, le compromis est que :

Un expert inactif maintenant peut servir au token suivant.
Ses poids doivent rester disponibles.

Tu peux les charger à la demande pour économiser de la mémoire GPU, 
Mais les transferts peuvent ralentir la génération.

Si tu répartis les experts sur plusieurs GPU, leurs communications ont aussi un coût.

Donc « 17B actifs » ne suffit pas à prévoir la vitesse ni la facture.

Il faut continuer de regarder la qualité sur tes tâches et la latence sous charge, avec la mémoire et les interconnexions disponibles.

Si ça t’intéresse, on a une communauté 100 % gratuite de plus de 5,8k membres où l’on parle d’IA agentique, de Harness, d’ontologie et d’IA locale.
Si tu veux la rejoindre, fais-moi signe en commentaire.

---

## Texte à l'écran (13 écrans, sous-titres incrustés retirés)

### Écran 1 (00:00)

![](images/ecran-01-00m00s.jpg)

C'EST QUOI LE MOE ?
MIXTURE OF EXPERTS (EN 2 MIN)

### Écran 2 (00:04)

![](images/ecran-02-00m04s.jpg)

MOE / DÉCOMPOSITION
DANS UN TRANSFORMER
Le bloc feed-forward
TRANSFORMER DENSE
Représentation du token
Attention
Attention → transformation du token

### Écran 3 (00:16)

![](images/ecran-03-00m16s.jpg)

MÊME ARCHITECTURE
Un bloc dense devient plusieurs experts
TRANSFORMER MoE
TRANSFORMER DENSE
Représentation du token
Représentation du token
Attention
Attention
Feed-forward
Feed-forward
Même structure de Transformer

### Écran 4 (00:30)

![](images/ecran-04-00m30s.jpg)

MOE / DÉCOMPOSITION
LE ROUTEUR
Un score pour chaque expert
Même couche MoE • exemple top-2
TOKEN A
ROUTEUR
0,58
EXPERT 1

### Écran 5 (00:34)

![](images/ecran-05-00m34s.jpg)

MOE / DÉCOMPOSITION
UNE DÉCISION PAR TOKEN
Le chemin peut changer
Même couche MoE • exemple top-2
TOKEN A
ROUTEUR
0,31
0,58
0,07
0,04
EXPERT 1
EXPERT 4
EXPERT 2
EXPERT 3

### Écran 6 (00:38)

![](images/ecran-06-00m38s.jpg)

MOE / DÉCOMPOSITION
UNE DÉCISION PAR TOKEN
Le chemin peut changer
Même couche MoE • exemple top-2
ROUTEUR
0,53
EXPERT 2
Un expert sélectionné transforme ce token

### Écran 7 (00:42)

![](images/ecran-07-00m42s.jpg)

MOE / DÉCOMPOSITION
QWEN3.5-397B-A17B
512 experts routés
Chaque case = un expert routé
Source : fiche officielle Qwen • février 2026

### Écran 8 (01:00)

![](images/ecran-08-01m00s.jpg)

MOE / DÉCOMPOSITION
NEMOTRON 3.5 LIGHTNING
ЗОВ-АЗВ
Architecture hybride • NVIDIA • août 2026

### Écran 9 (01:04)

![](images/ecran-09-01m04s.jpg)

MOE / DÉCOMPOSITION
DES SOUS-RÉSEAUX
La spécialisation s'apprend
UN MÊME MODÈLE
EXPERT 3
EXPERT 1
EXPERT 2
Pas de spécialité attribuée à la main
Les experts sont des réseaux feed-forward
Un expert * un LLM indépendant

### Écran 10 (01:10)

![](images/ecran-10-01m10s.jpg)

MOE / DÉCOMPOSITION
CALCUL * MÉMOIRE
Activer moins ne supprime pas les poids
17B actifs
Tous les poids

### Écran 11 (01:22)

![](images/ecran-11-01m22s.jpg)

MOE / DÉCOMPOSITION
EXPERTS RÉPARTIS
Les communications ont un coût
GPU 1
GPU 2
Les données circulent entre GPU
Le transfert peut réduire le gain de calcul

### Écran 12 (01:26)

![](images/ecran-12-01m26s.jpg)

MOE / DÉCOMPOSITION
PLUS DE CAPACITÉ
Un calcul sélectif par token
CAPACITÉ DU MODÈLE
Une fraction activée par token
Plus de capacité.
Calcul ciblé.
Mémoire et communications restent à gérer.

### Écran 13 (01:38)

![](images/ecran-13-01m38s.jpg)

ON EN PARLE ENSEMBLE
5,8k
COMMUNAUTÉ 100 % GRATUITE
Harness • IA locale
FAIS-MOI SIGNE EN COMMENTAIRE
* Effectif actualisé depuis le tournage
