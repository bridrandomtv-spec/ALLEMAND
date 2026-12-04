# Lot 736 — audit ciblé des artefacts et de la publication RAG

Date : 04/12/2026. PR #23, branche `ai/rag-corpus-integrity-lot-635`.

## Sources vérifiées au HEAD de référence

Les fichiers ont été relus depuis GitHub sur la branche de la PR :
- `assets/bdd/corpus_rag_chunks.json` (blob `ffb64550a305e00ecbbe4569a56fca9742e64302`) : version 1, documents=[], chunks=[].
- `assets/bdd/corpus_rag_manifest.json` (blob `444abe37d4966797776b55df601ef8fca58d0082`) : document_count=0, chunk_count=0, skipped=[].
- `assets/bdd/corpus_rag_vectors.json` (blob `7c8fa30b79ed8938ecb43a3702fdb431c8d030df`) : modèle `@cf/google/embeddinggemma-2`, dimension 256, vectors=[].
- `tools/ingest_corpus_rag.py` (blob `16c346b2f5312b076d4c783345ac6e644eceb694`).
- `tools/build_corpus_rag_vectors.py` (blob `b8e714c0e37064f1b72d4ef42cfd766ed7f371aa`).
- Tests `tests/test_ingest_corpus_rag.py` et `tests/test_build_corpus_rag_vectors.py` (blobs respectivement `7a55369741dc2b0612849e6a5b4470073ff5cfbe`, `8f6d7c9d739d7367313a544c680101b839dae08d`).

## Constats

### Garde-fous d'ingestion observés
- Le générateur exige un compagnon de métadonnées et une ligne d'inventaire des droits confirmés; licence compagnon et inventaire doivent correspondre.
- Les PDF sans droits validés sont ignorés avant extraction/OCR.
- Les chunks et le manifeste sont entièrement sérialisés en fichiers temporaires avant activation.
- Identifiants de document construits à partir du SHA-256 complet; déduplication des PDF byte-identiques.
- Le générateur vectoriel vérifie le hash chunks-manifeste, la cohérence des compteurs, les IDs/chunks, la provenance et la licence avant appel d'embedding.
- Mode vectoriel par défaut dry-run; l'exécution exige `--execute`, `--confirm-cloudflare-billing` et credentials, et refuse le corpus autorisé vide.
- L'artefact vecteurs unique est écrit en temporaire puis remplacé atomiquement; garde contre l'écrasement des sources chunks ou manifeste.

### Risque restant — activation de deux fichiers
Dans `ingest()`, l'activation active successivement :
1. `chunks_tmp.replace(chunks_path)`
2. `manifest_tmp.replace(manifest_path)`

Si le processus s'arrête après l'étape 1 et avant l'étape 2, les chunks actifs peuvent correspondre à une nouvelle génération et le manifeste à l'ancienne. La validation SHA côté vector builder/Worker devrait détecter l'incohérence et échouer fermé, mais la disponibilité RAG peut être interrompue jusqu'à rétablissement du couple cohérent.

### Couverture de tests observée
Les tests couvrent le gating des droits, la cohérence de hash, compteurs, IDs dupliqués/absents, corpus non autorisé, OCR évité, dry-run, et garde contre collision de chemin de sortie.
Aucun test explicite de fault-injection n'a été trouvé dans le test d'ingestion pour simuler l'arrêt entre les deux `replace` et vérifier les états actifs résultants.

## Recommandation / suite

Avant ingestion réelle, traiter ce risque avec une stratégie de publication par génération immuable et pointeur actif atomique, ou documenter une acceptation explicite du risque de disponibilité. Une correction demanderait de vérifier les consommateurs Worker et le mode de distribution statique avant choix d'architecture. Ne pas effectuer de migration de format sans revue dédiée.

## Limites et interdictions respectées
- Audit de lecture seulement; aucun test local ou de fault-injection exécuté dans ce lot.
- Aucun PDF consulté, OCR, ingestion, embedding, API Cloudflare/Workers AI ou dépense.
- Aucun réglage Cloudflare, déploiement, fusion, modification main ou Supabase/Auth/RLS/schéma/abonnement/paiement.
- PR #23 reste draft/open/non-merged. La CI précédemment vérifiée sur le SHA `93f28756a77254aa2ed329c2486796b174f2fa49` est 4/4 green; les commits documentaires ultérieurs doivent être validés séparément.
