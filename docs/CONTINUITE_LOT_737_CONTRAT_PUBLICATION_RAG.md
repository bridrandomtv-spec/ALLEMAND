# Lot 737 — Contrat de publication et cohérence des artefacts RAG

Date : 4 décembre 2026  
Branche : `ai/rag-corpus-integrity-lot-635`  
HEAD audité : `8e0e27ae2b5e849978d0e7b8bb8c53c341752958`

## Périmètre

Revue statique du producteur d'artefacts `tools/ingest_corpus_rag.py`, du consommateur `worker/ia-ask.js`, des tests d'ingestion et des trois artefacts RAG suivis dans Git. Aucun PDF n'a été extrait, aucun OCR/embedding n'a été lancé, aucune variable Cloudflare n'a été consultée ou modifiée et aucun appel Workers AI n'a été effectué.

## Constats confirmés

1. **Double validation des droits avant extraction** : un PDF n'est traité que si son compagnon JSON porte `droits_confirmes: true` et une licence admise, puis si une ligne correspondante de l'inventaire central confirme le chemin, le compagnon, le droit et la même licence. Les chemins ambigus et lignes d'inventaire dupliquées font échouer le contrôle.
2. **Identité et déduplication** : l'identifiant documentaire repose sur le SHA-256 complet du PDF ; les PDF de contenu identique sont ignorés.
3. **Publication des chunks et du manifeste non atomique** : le producteur sérialise les deux fichiers temporaires avant de remplacer les fichiers actifs, mais effectue ensuite deux remplacements successifs (`chunks` puis `manifest`). Un arrêt entre ces opérations peut laisser deux générations différentes.
4. **Comportement du Worker face à cette fenêtre** : il télécharge les chunks et le manifeste, calcule le SHA-256 du texte brut des chunks et le compare à `manifest.chunks_sha256`. Une paire incohérente est refusée avec `503 access-unavailable`. Il vérifie aussi les nombres de documents/chunks. La fenêtre de publication provoque donc une indisponibilité temporaire, pas une acceptation silencieuse d'une paire incohérente.
5. **Couplage des vecteurs** : le chemin vectoriel exige les empreintes des chunks et du manifeste source, le modèle attendu, la dimension 256, la normalisation L2 et des identifiants de chunks admissibles. Les vecteurs restent facultatifs derrière `RAG_VECTOR_ENABLED === 'true'`.
6. **Origine distante** : `RAG_ASSET_ORIGIN` doit être une origine HTTPS `*.workers.dev` propre, sans identifiants, port, chemin, query ou fragment. L'absence ou l'invalidité de la variable ne déclenche aucun fallback vers la production. Les lectures d'artefacts refusent les redirections et bornent la taille des réponses.
7. **État des artefacts au HEAD audité** : chunks = 0 document / 0 chunk ; manifeste = 0 document / 0 chunk ; vecteurs = 0 vecteur. Aucun contenu documentaire n'a donc été publié dans ces artefacts.
8. **Couverture de test** : les tests contrôlent notamment l'exigence d'inventaire, les incohérences de droits/licences, l'identité et l'intégrité du manifeste. Aucun test de panne injectée entre le remplacement des chunks et celui du manifeste n'a été identifié dans `tests/test_ingest_corpus_rag.py`.

## Décision technique recommandée — non exécutée

Avant toute ingestion autorisée, préférer une publication par générations immuables :
- écrire chunks, manifeste et vecteurs sous un identifiant de génération unique ;
- valider les empreintes et les comptes sur cette génération complète ;
- basculer un unique pointeur actif après validation ;
- conserver la génération précédente pour retour arrière et nettoyage différé ;
- faire lire au Worker une seule génération déterminée au début de la requête.

Cette évolution implique de revoir conjointement le producteur, le constructeur vectoriel, le Worker, les tests et le contrat d'hébergement. Ne pas changer le format à la volée ni lancer l'ingestion dans le cadre de ce lot.

## État CI au moment de l'audit

Sur ce HEAD, les trois workflows PostgreSQL sont réussis et le job « Validation structurelle & pédagogique » est réussi. La CI principale `47355851759` est encore en cours dans l'étape d'audit PDF ; les tests Worker/RAG n'ont pas encore commencé. Aucun succès complet n'est revendiqué pour ce HEAD.

## Hors périmètre / risques toujours ouverts

- Les 293 PDF restent dans le dépôt GitHub public ; le retrait des liens d'interface ne révoque pas les URL Raw directes connues.
- Les droits documentaires restent à confirmer par preuves ; aucune décision de retrait ou de confidentialité du dépôt n'est prise ici.
- Le test E2E avec JWT utilisateur réel sur un environnement preview n'est pas réalisé.
- La valeur effective de `RAG_ASSET_ORIGIN` dans Cloudflare n'a pas été consultée et reste à valider par environnement, après autorisation.
- Les artefacts RAG sont vides ; aucun corpus n'est prêt à être exploité.

## Garanties

Aucun changement de `main`, aucune fusion, aucun déploiement, aucune configuration Cloudflare, aucune modification Supabase/Auth/RLS/schéma/abonnement/paiement, aucune suppression ou extraction de PDF, aucun OCR, aucune ingestion et aucun embedding.
