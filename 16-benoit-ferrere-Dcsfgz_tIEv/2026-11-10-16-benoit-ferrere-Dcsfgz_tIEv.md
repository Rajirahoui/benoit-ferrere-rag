Source : https://www.instagram.com/benoit.ferrere/reel/Dcsfgz_tIEv/
Type : reel en musique sans voix, le contenu est dans la légende (recopiée ci-dessous)

J’ai réduit la latence de mon RAG de 200 ms à 25 ms.

En optimisant chaque couche :
Requête > cache > embedding > retrieval > reranking > contexte > LLM > streaming

Les 5 couches pour que tu aies les mêmes résultats

1- Cache

La réponse la plus rapide est celle qu’on ne fait pas :
cache exact → cache d’embedding → cache sémantique

Le cache exact répond si la requête existe déjà. 
Le cache sémantique reconnaît des formulations différentes d’une même intention.

La requête est transformée en embedding puis comparée aux précédentes. Si la similarité dépasse un seuil calibré, une réponse validée est renvoyée.

On évite : retrieval > reranking > contexte > LLM.

Le cache doit être isolé par droits, tenant, langue, version du corpus, prompt et modèle. Sinon, il accélère surtout les mauvaises réponses.

2- Retrieval

Avant même de chercher les documents les plus proches, 
On peut réduire l’espace de recherche avec les métadonnées :

tenant, produit, langue, date, type de document, permissions.

Moins de candidats = moins de calcul et de bruit. La recherche hybride combine vectoriel et lexical.

3- Reranking

Inutile de reranker 100 documents si 15 suffisent.
top_k → top_n → documents finaux
Trouver le minimum qui conserve la qualité.

4- Contexte + LLM

Plus le contexte envoyé au LLM est long, 
Plus la génération coûte du temps.

Je réduis donc :
Le nombre de documents ;
Les passages redondants ;
La taille des chunks ;
Les informations inutiles dans le prompt.

Puis router vers le modèle le plus rapide adapté.

5- Parallélisation

Certaines opérations indépendantes, peuvent être exécutées en parallèle.

Cela ne réduit pas à tout les coups la durée totale du pipeline, 
Mais réduit fortement la latence perçue par l’utilisateur.

Il n’y a pas une optimisation unique pour accélérer un RAG.

C’est la d’où vient l’ingénierie : 
Mesurer la latence de chaque couche et attaquer le chemin critique.

Commente « LATENCE » et je t’envoie les 5 couches et les optimisations à tester.

---

## Texte à l'écran (2 écrans, sous-titres incrustés retirés)

### Écran 1 (00:00)

![](images/ecran-01-00m00s.jpg)

TON RAG : 200 MS.
MON RAG : 25 MS.
MÊMES DONNÉES. MÊME MODÈLE.
UNE SEULE LIGNE CHANGE.

### Écran 2 (00:06)

![](images/ecran-02-00m06s.jpg)

LIS LA DESCRIPTION
ET ENREGISTRE POUR PLUS TARD
