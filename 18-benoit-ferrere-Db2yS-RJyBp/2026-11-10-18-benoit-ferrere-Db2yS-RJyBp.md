Source : https://www.instagram.com/benoit.ferrere/reel/Db2yS-RJyBp/
Type : reel en musique sans voix, le contenu est dans la légende (recopiée ci-dessous)

Client : “Mon RAG confond ARTICLE 24-B avec l'ARTICLE 24-A” Comment tu le corriges ?

Tu recherches une clause juridique précise, un SKU ou un identifiant produit.

Le RAG peut retrouver quelque chose de sémantiquement proche, mais pas toujours exact.

Pour améliorer la récupération (retrieval), 

Tu as surement déjà utiliser le Hybrid RAG:

Laisse moi le découper en 4 blocs pour toi : 

1- Combiner lexical et les vecteurs

La recherche vectorielle comprend le sens.

Mais pour des IDs, 
références produit, 
numéros de contrats 
ou termes techniques précis, 

la recherche lexicale est meilleure.

Dans la pratique,
On ne choisit pas entre BM25 et embeddings.

On combine les deux :

Lexical → correspondance exacte.
RAG → proximité sémantique.

Best of both world.

2- Fusionner les résultats correctement (RRF)

Problème suivant : 

BM25 et la recherche vectorielle, ne produisent pas les mêmes scores.

Et ne sont donc pas comparables.

Une approche très utilisé : Reciprocal Rank Fusion

on regarde la position du document dans les deux classements.

Moteur 1 : 

BM25 → top candidats

Moteur 2 : 

Vector Search → top candidats

Puis : 

RRF → classement fusionné

3- Récupérer large, puis reranker

Erreur fréquente :
retrieval top 5 → directement dans le LLM.

Ca suppose que ta recherche,
est parfait dés le premier classement.

Rarement le cas.

Mon approche :

Hybrid Search → top 20-30
Cross-Encoder → reranking → top 5 à 10

Un reranker comme BGE Reranker analyse la requête et chaque passage ensemble.
Le retrieval cherche vite. Le reranker choisit précisément.
Le LLM ne reçoit que le meilleur contexte.

4- Filtrer avant de chercher

Si tu recherches dans trop de données inutiles,
Tu augmentes mécaniquement le bruit.

Avant même la recherche vectorielle : 

permissions → tenant → source → type → date → catégorie

Puis :

BM25 + vectoriel → RRF → reranking

Au final :
requête → permissions → metadata filtering → BM25 + vector search → RRF → reranking → top passages → LLM

Le plus gros levier est souvent la manière dont tu récupères et classes l’information avant que le LLM ne la voie.

Commente « HYBRID RAG » et je t’envoie le guide avec le schéma d’architecture.

---

## Texte à l'écran (2 écrans, sous-titres incrustés retirés)

### Écran 1 (00:00)

![](images/ecran-01-00m00s.jpg)

CONFOND L'ARTICLE 24-B
AVEC L'ARTICLE 24-A."
COMMENT TU LE CORRIGES ?
RAG SERIES 1

### Écran 2 (00:04)

![](images/ecran-02-00m04s.jpg)

LIS LA DESCRIPTION
ET ENREGISTRE POUR PLUS TARD
