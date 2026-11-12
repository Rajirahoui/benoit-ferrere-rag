Carrousels texte de benoit.ferrere sur le RAG, vus sur la page du post 05 (URL non relevée).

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
