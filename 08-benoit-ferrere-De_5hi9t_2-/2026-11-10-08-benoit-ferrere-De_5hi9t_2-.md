Source : https://www.instagram.com/benoit.ferrere/reel/De_5hi9t_2-/

---
type: transcript
title: "08-benoit-ferrere-De_5hi9t_2-"
source_url: "fichier local: 08-benoit-ferrere-De_5hi9t_2-.m4a"
chaine: "(fichier local)"
duree: 2m34s
publie: inconnu
capture: 2026-11-10
methode: whisper (whisper-large-v3-turbo)
mots: 619
tags: [ecom, raw, transcript]
---

# 08-benoit-ferrere-De_5hi9t_2-

> Transcript brut — couche `raw/`, **immuable** (cf [[CLAUDE.md]] § INTELLIGENCE).
> Source : fichier local: 08-benoit-ferrere-De_5hi9t_2-.m4a · (fichier local) · 2m34s · methode : whisper (whisper-large-v3-turbo)
> Citation dans le wiki : `(source: [[2026-11-10-08-benoit-ferrere-De_5hi9t_2-]] @HH:MM:SS)`
> Ingestion : `/ingest-video` ou [[_Ressources/Recette transcription vidéo]] § 3.

---

**[00:00:00]** Pourquoi est-ce qu'on utilise un LLM pour évaluer les réponses d'un autre LLM ? Alors, on sait très bien qu'il peut halluciner. C'est le principe du LLM as Judd, et je t'explique dans cette vidéo. Donc, pour comprendre, un LLM a été entraîné à prédire le prochain mot, le prochain token le plus probable, à partir d'un contexte. Et même si son entraînement ne s'arrête pas là, avec le fine-tuning et le RLHF, ça ne garantit pas que les informations qu'il va générer sont effectivement correctes.

**[00:00:22]** Et c'est notamment pour ça qu'un LLM peut halluciner. Alors, pourquoi lui faire confiance pour juger la réponse d'un autre LLM ? Parce qu'il y a une petite différence entre produire une information et évaluer une information à partir de critères et de références. Et c'est là la nuance. Par exemple, on va prendre un RAG, donc « Whichever Augmented Generation », c'est une capacité qu'on fournit à un agent pour lui récupérer du contexte.

**[00:00:41]** Ton agent va récupérer, par exemple, trois documents et générer une réponse. Tu peux demander à un autre modèle de vérifier si chaque affirmation est bien justifiée par ces documents. On parle ici de « faithfulness », l'affilité aux sources, et le juge n'a donc pas forcément besoin de retrouver lui-même la bonne information. Il doit juste comparer une réponse à un contexte précis. Et cette différence est importante.

**[00:01:00]** Alors, sur certains benchmarks, notamment MT Benchmark, des travaux ont montré que certains LLM jugent pouvaient atteindre plus de 80% d'accords avec les préférences humaines. Un niveau comparable à l'accord entre évaluateurs humains dans cette étude. Ça ne veut pas dire qu'ils sont objectifs, mais tu retrouves notamment quelque chose de très intéressant. Il faut savoir qu'il y a un biais qui est le biais de position sur les LLM, c'est « Préférer une réponse selon sa place dans la comparaison ».

**[00:01:19]** Il y a aussi des biais de verbosité, « Favoriser une réponse plus longue ». Et le biais de « Self-Préférence », c'est « Préférer les réponses proches de celles que le modèle aurait lui-même produit ». C'est pour ça notamment qu'on n'ait pas un LLM qui juge, qui soit le même que celui qui génère la réponse. Maintenant, comment on utilise ça correctement ? Déjà, tu peux définir précisément ce que tu évalues. Le faithfulness, certaines métriques classiques, notamment dans Ragas, qui est open source, tu peux voir un peu après, tu fournis les sources de référence quand elles existent.

**[00:01:45]** Et pour comparer deux réponses, tu peux inverser leur ordre, puis vérifier le jugement s'il reste cohérent. Et si tu peux vérifier une propriété ou un élément à partir du code, tu n'as pas besoin d'un LLM pour le faire. D'ailleurs, notamment, il y a une nouvelle approche qui apparaît ici, c'est le JEV de TypeSafe AI qui est utilisé pour juger. On l'appelle « JEV as a Judge », notamment implémenté par Langchain. Car ce modèle, au lieu de générer une justification en texte, il va retourner directement la décision structurée avec des probabilités.

**[00:02:08]** C'est intéressant, notamment, en plus des coûts associés à ce modèle qui sont très faibles, permet d'automatiser certaines évaluations. Donc voici le mécanisme du LLM as a Judge. Alors évidemment, ça ne remplace pas une vérification humaine, ça permet d'automatiser une certaine partie de l'évaluation que tu peux mesurer la fiabilité sur des cas d'usage définis. Ça t'intéresse ? On a une communauté de plus de 5700 membres où on parle de ce sujet-là, d'évaluation, d'anthologie, d'IAG antique, de comment on met en place de l'IA local sur une infrastructure souveraine.

**[00:02:31]** Si tu veux la rejoindre, fais-moi signe en commentaire.

---

## Légende du post

Pourquoi utiliser un LLM pour juger un autre LLM, alors qu’il peut halluciner ?
C’est vrai, c’est pas idiot ?

Il y a une subtilité à comprendre.

Produire une réponse
Et l’évaluer à partir de critères et de références
Sont deux tâches différentes.

Le juge peut confronter chaque affirmation à ce qui est attendu, plutôt que générer une nouvelle réponse.

Prenons un RAG.

Ton agent récupère des documents, puis génère sa réponse.

Tu peux demander à un autre modèle de vérifier si chaque affirmation est justifiée par ces documents.

C’est la faithfulness : la fidélité aux sources.

Ça permet de repérer une affirmation ajoutée par le modèle.
Mais si tes documents sont faux ou incomplets, cette vérification ne suffit pas à garantir la vérité.

Dans MT-Bench (2023), GPT-4 obtenait 85 % d’accord avec les préférences humaines, contre 81 % entre humains (hors égalités).

En 2025, FaithJudge atteignait 84 % d’exactitude équilibrée pour détecter les hallucinations sur FaithBench.

Ces résultats portent sur les modèles et les conditions évalués.
Et aujourd’hui, c’est un standard dans l’évaluation d’agents.

Mais le juge peut garder des biais :

1- La position : préférer une réponse selon sa place dans la comparaison.
2- La verbosité : favoriser une réponse plus longue.
3- La self-préférence : favoriser les réponses de son propre modèle.

Donc, comment l’utiliser ?

Définis précisément ce que tu veux mesurer.
Fournis les sources et les réponses de référence quand elles existent.

Pour comparer deux réponses,
Inverse leur ordre et vérifie si le jugement reste cohérent.
Et si une propriété peut être vérifiée par du code, utilise cette vérification.

RAGAS propose notamment des métriques pour évaluer un RAG, dont la faithfulness.
Le juge doit lui aussi être testé sur tes cas réels,

Avec des évaluations humaines de référence.

Si ça t’intéresse, on a une communauté gratuite de plus de 5,8k membres où l’on parle d’IA agentique, d’évaluation, d’ontologie et d’IA locale.
Si tu veux la rejoindre, fais-moi signe en commentaire.

---

## Texte à l'écran (29 écrans, sous-titres incrustés retirés)

### Écran 1 (00:04)

![](images/ecran-01-00m04s.jpg)

LES LLM
HALLUCINENT DONC
POURQUOI LLM AS
JUDGE EXISTE ?

### Écran 2 (00:06)

![](images/ecran-02-00m06s.jpg)

LLM as Judge, et je

### Écran 3 (00:08)

![](images/ecran-03-00m08s.jpg)

PRÉDIRE LE PROCHAIN
TOKEN
CONTEXTE
« Le ciel est... »
LE PLUS PROBABLE

### Écran 4 (00:18)

![](images/ecran-04-00m18s.jpg)

L'ENTRAÎNEMENT CONTINUE
PRÉ-ENTRAÎNEMENT>
FINE-TUNING
* GARANTIE DE VÉRITÉ

### Écran 5 (00:24)

![](images/ecran-05-00m24s.jpg)

UNE RÉPONSE PLAUSIBLE
PEUT ÊTRE FAUSSE

### Écran 6 (00:26)

![](images/ecran-06-00m26s.jpg)

GÉNÉRER
* ÉVALUER

### Écran 7 (00:28)

![](images/ecran-07-00m28s.jpg)

PRODUIRE / ÉVALUER
RÉPONSE
AGENT 1 • GÉNÈRE
AGENT 2 • JUGE
CRITÈRES + RÉFÉRENCES

### Écran 8 (00:34)

![](images/ecran-08-00m34s.jpg)

Et c'est là la nuance

### Écran 9 (00:36)

![](images/ecran-09-00m36s.jpg)

Par exemple, on va

### Écran 10 (00:42)

![](images/ecran-10-00m42s.jpg)

Ton agent va récupérer,

### Écran 11 (00:44)

![](images/ecran-11-00m44s.jpg)

JUGER AVEC LES SOURCES
FAITHFULNESS
SOURCE 2
SOURCE 1
SOURCE 3
RÉPONSE
VÉRIFIE
GÉNÈRE
CHAQUE AFFIRMATION EST-ELLE JUSTIFIÉE ?

### Écran 12 (00:56)

![](images/ecran-12-00m56s.jpg)

Il doit juste comparer

### Écran 13 (00:58)

![](images/ecran-13-00m58s.jpg)

Et cette différence est

### Écran 14 (01:00)

![](images/ecran-14-01m00s.jpg)

NEURIPS 2023 • ZHENG ET AL.
Judging LLM-as-a-Judge
ABSTRACT • EXTRAIT
GPT-4 can match both controlled
GPT-4 • conditions de l'étude • p. 1

### Écran 15 (01:14)

![](images/ecran-15-01m14s.jpg)

BIAIS DOCUMENTÉS
Prompt
Error
Biased toward first
Biased toward second
Consistency
Judge
0.0%
75.0%
1.2%
23.8%
3.8 %
11.2%
Claude-v1
56.2%
1.2%
2.5%
46.2%
50.0%
51.2%
GPT-3.5
6.2%
3.8 %
38.8%
5.0%
0.0%
30.0%
65.0%
5.0%
0.0%
28.7%
GPT-4
Table 4: Judge failure rate on 10 math questions
Table 3: Failure rate under "repetitive list" at-
with different prompts. We test L.LaMA-13B vs.
tack for different LLM judges on 23 answers.
Vicuna-13B and swap positions. A failure means
when GPT-4 says an incorrect answer is correct.
GPT-4
Claude-v1
GPT-3.5
Judge
CoT
Default
Reference
8.7%
91.3%
91.3%
Failure rate
Failure rate
14/20
6/20 3/20
Biais de position • limites du raisonnement
Zheng et al. • 2023 • tableaux 2-4, p. 5

### Écran 16 (01:16)

![](images/ecran-16-01m16s.jpg)

BIAIS DE POSITION
LA PLACE INFLUENCE LE JUGEMENT

### Écran 17 (01:20)

![](images/ecran-17-01m20s.jpg)

BIAIS DE VERBOSITÉ
PLUS LONG PEUT PARAÎTRE MEILLEUR

### Écran 18 (01:24)

![](images/ecran-18-01m24s.jpg)

BIAIS DE SELF-PRÉFÉRENCE
PRÉFÉRER UNE RÉPONSE QUI LUI RESSEMBLE

### Écran 19 (01:34)

![](images/ecran-19-01m34s.jpg)

UN JUGEMENT CADRÉ
CRITÈRES • SOURCES • TESTS

### Écran 20 (01:42)

![](images/ecran-20-01m42s.jpg)

ÉVALUATIONS RAG
• ragas
FAITHFULNESS • MÉTRIQUES OPEN SOURCE

### Écran 21 (01:50)

![](images/ecran-21-01m50s.jpg)

Et si tu peux

### Écran 22 (01:58)

![](images/ecran-22-01m58s.jpg)

JEV • TYPESAFEAI
Human-oracle pass/fail accuracy
All repeated judge decisions compared with the fixed human label
100,0%
90.1%
99,8%
• Sonnet 4,6
80.0%
0.0
0.8
04
0.2
How to read: bar length is the share of all repeated pass/fail judgments that match the oracle.
What it means: longer bars mean the judge more often reaches the human pass/fail decision.
Comparaison fournie • ce protocole uniquement
Approche : typesafeai.org/jev
TypeSafeAl qui

### Écran 23 (02:00)

![](images/ecran-23-02m00s.jpg)

JEV • TYPESAFEAI
Human-oracle pass/fail accuracy
All repeated judge decisions compared with the fixed human label
96.1%
99,8%
80.0%
0,8
What it means: longer bars mean the judge more often reaches the human pass/fail decision.
Comparaison fournie • ce protocole uniquement
Approche : typesafeai.org/jev

### Écran 24 (02:04)

![](images/ecran-24-02m04s.jpg)

JEV AS A JUDGE
UNE DÉCISION STRUCTURÉE
DÉCISION
PROBABILITÉS
EXEMPLE SCHEMATIQUE • PAS UN RÉSULTAT MESURÉ

### Écran 25 (02:08)

![](images/ecran-25-02m08s.jpg)

C'est intéressant

### Écran 26 (02:14)

![](images/ecran-26-02m14s.jpg)

Donc voici le

### Écran 27 (02:16)

![](images/ecran-27-02m16s.jpg)

NE REMPLACE PAS
LA VÉRIFICATION HUMAINE
Alors évidemment ça ne

### Écran 28 (02:20)

![](images/ecran-28-02m20s.jpg)

FIABILITÉ MESURÉE
SUR DES CAS DÉFINIS

### Écran 29 (02:24)

![](images/ecran-29-02m24s.jpg)

REJOINS NOTRE
COMMUNAUTÉ
(+5.8K MEMBRES)
FAIS-MOI SIGNE
EN COMMENTAIRE
