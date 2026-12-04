# Lot 731 — contrat d’origine assets RAG par environnement

Date : 04/12/2026. PR #23, branche `ai/rag-corpus-integrity-lot-635`.

## Correctif réalisé

- `worker/ia-ask.js` introduit `resolveRagAssetUrl(env, filename)` pour composer les URLs de chunks, manifeste et vecteurs à partir de `RAG_ASSET_ORIGIN`.
- Contrôles fail-closed : variable absente/non-string, URL invalide, protocole autre que HTTPS, credentials, chemin/query/fragment/port, hostname non `.workers.dev` ou hostname bare `workers.dev` → refus. Chunks/manifeste échouent en 503 sans fetch des assets ; le vecteur non résolu n'est pas demandé et reste dans le chemin de repli lexical.
- Le Worker IA ne contient plus d'URL RAG absolue de production codée en dur dans ces trois appels.
- Le commentaire de déploiement dans le Worker documente la variable obligatoire et le principe d'origine dédiée à la preview.
- `tests/worker-ai-auth.test.mjs` : ajout de tests pour (a) origine preview distincte de production, (b) origine manquante, (c) URL non HTTPS / domaine non Workers.dev.
- Le test harness attribue l'origine de production comme valeur de test par défaut, sans modifier une configuration réelle.

## Commits de code

- `e0fe775425c557dfd3115c8afe81e99bf5dea302` — résolution par environnement initiale.
- `52a1c6809b6dffc8f5de917e9f85304caf47c539` — appels chunks/manifeste/vecteurs dirigés par la variable.
- `2a5762ae50e18e836a2d14af6298afe6ce2ef25c` — tests ciblés.
- `7de0e1088b8e91ce8200f5efad7b5747d377abaa` — correction de la déclaration de fetch vecteur.
- `435e56d58b0eb5264177de47a1006989dc565bed` — documentation du binding requis.

## Vérification de statut

Au contrôle sur le HEAD `435e56d58b0eb5264177de47a1006989dc565bed` :
- PR #23 : ouverte, brouillon, non fusionnée.
- Base `main` : `fadae5ee13fa89c47dd6a567d6db4c15df34a19c`; comparaison 420 commits ahead / 0 behind.
- GitHub a retourné aucun workflow run lié au HEAD et aucun statut combiné. Le correctif n'est donc pas déclaré CI-validé.
- `mergeable` était signalé `false` au contrôle ; vérifier les détails GitHub avant de parler d'intégrabilité.

## Configuration et réserves

- Aucune variable Cloudflare `RAG_ASSET_ORIGIN` n'a été réellement configurée. Pour un déploiement, l'opérateur doit renseigner l'origine HTTPS du Worker site dans chaque environnement (production, preview) séparément. Sans cela, le RAG documentaire échoue fermé; aucun fallback production.
- Aucun déploiement ou E2E sur environnement Cloudflare n'a été exécuté.
- Le corpus chunks/manifeste/vecteurs est toujours vide (Lot 730) ; pas de document ni d'embedding réel.
- Les blocages pré-fusion droits/exposition des 293 PDF et sauvegarde complète du manuel restent ouverts.

## Périmètre protégé

Pas de changement `main`, fusion, déploiement, configuration Cloudflare, Supabase/Auth/RLS/schéma, abonnement/paiement, OCR, ingestion ou génération vectorielle.

## Suite — Lot 732

Faire vérifier le diff et exécuter CI sur le HEAD. Puis compléter le test de branchement vectoriel sur origine preview, y compris scénario RAG_VECTOR_ENABLED, et établir une check-list de configuration Worker par environnement. Aucun déploiement sans autorisation explicite.
