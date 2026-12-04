# Lot 732 — tests supplémentaires de routage vectoriel et validation d’origine

Date : 04/12/2026. PR #23, branche `ai/rag-corpus-integrity-lot-635`.

## Travail réalisé
- Test ajouté : lorsque `RAG_VECTOR_ENABLED=true`, le fetch de `corpus_rag_vectors.json` doit provenir strictement de l’origine preview déclarée dans `RAG_ASSET_ORIGIN`. Le test valide également que le chemin vectoriel d'embedding est sollicité.
- Extension de la matrice d’origines invalides : HTTP, hostname externe, credentials, port explicite, chemin non racine, query string et hostname bare `workers.dev`.
- Les tests restent purement simulés : pas d’appel réseau ni d’environnement Cloudflare réel.

## Commits
- `26eeb8ca902eb1b0cdccaad4bd6c36acab34c964` — test de vecteurs sur preview.
- `61bf6942d1a21356d88c793f6ce006a2b87214fd` — extension des valeurs invalides.

## État CI / PR au contrôle
- HEAD code Lot 732 : `61bf6942d1a21356d88c793f6ce006a2b87214fd`.
- PR #23 : ouverte, brouillon, non fusionnée; comparaison main-base `fadae5ee13fa89c47dd6a567d6db4c15df34a19c`, 424 commits ahead / 0 behind.
- API workflow runs sur le commit exact n’a retourné aucun run. Les workflows déjà vus sur HEAD documentation Lot 731 étaient en cours, mais ils ne prouvent pas la validation du nouveau HEAD code. Ne pas déclarer les tests passés.
- `mergeable=false` a été rapporté par GitHub au contrôle.

## Limites et périmètre
- Les tests sont versionnés mais l’exécution locale n’a pas été faite dans un clone; la validation doit provenir des Actions GitHub au HEAD exact.
- Variable `RAG_ASSET_ORIGIN` pas configurée dans Cloudflare; aucun déploiement, E2E ni preview réel.
- Aucun OCR, ingestion, embedding, Supabase/Auth/RLS/schéma, abonnement/paiement, changement main ou fusion.
- Le blocage de gouvernance PDF (293 fichiers sans droits confirmés) et la sauvegarde complète du manuel public demeurent.

## Suite Lot 733
Observer les runs Actions du HEAD actuel, inspecter les résultats du job Worker IA et des tests RAG, corriger uniquement les erreurs avérées dans la branche, puis vérifier 4/4 CI. Après validation, préparer la checklist de variables par environnement, sans modifier les settings Cloudflare ni déployer.
