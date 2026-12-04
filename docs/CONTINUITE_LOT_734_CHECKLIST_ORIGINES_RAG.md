# Lot 734 — checklist de configuration des origines RAG (documentaire)

Date : 04/12/2026. PR #23, branche `ai/rag-corpus-integrity-lot-635`.

## Intention et limites

Cette checklist formalise les contrôles avant une éventuelle activation RAG en preview puis production. Elle n'est pas une procédure de déploiement et n'autorise aucun changement de variable, secret, binding, routage Cloudflare ou mise en production.

## Variable examinée

- Worker concerné : Worker IA distinct, `worker/ia-ask.js`.
- Variable runtime : `RAG_ASSET_ORIGIN`.
- Valeur attendue : origine HTTPS seule du Worker de site qui sert les assets documentaires de l'environnement visé (ex. `https://<site-worker>.<account>.workers.dev`), sans chemin, port, query, fragment ou credentials.
- Validateur actuellement codé : HTTPS obligatoire, hostname suffixé `.workers.dev`, bare `workers.dev` rejeté; credentials, chemin non racine, port explicite, query et fragment refusés.
- Les noms de variables Cloudflare ne sont pas des secrets en soi, mais leur valeur configure la destination des fetchs RAG; traiter toute modification comme une opération d'environnement sensible.

## Checklist avant configuration (review uniquement)

1. Identifier précisément le Worker IA preview et le Worker site preview qui servent ses assets.
2. Confirmer par une preuve de configuration/URL que l'origine candidate appartient à la preview et non au site production.
3. Vérifier que l'origine candidate respecte les contraintes du validateur dans `resolveRagAssetUrl`.
4. Confirmer que les chemins attendus sont servis : `/assets/bdd/corpus_rag_chunks.json`, `/assets/bdd/corpus_rag_manifest.json`, et, uniquement si le drapeau vectoriel est activé, `/assets/bdd/corpus_rag_vectors.json`.
5. Vérifier que le contenu des trois artefacts correspond à l'environnement; aucun mix preview/production.
6. En preview seulement, effectuer après autorisation des tests de disponibilité/fetch authentifiés et de non-régression; ce lot n'en a pas exécuté.
7. Maintenir `RAG_VECTOR_ENABLED` désactivé tant qu'un corpus vectoriel cohérent, licencié et entièrement validé n'est pas disponible.
8. Pour la production, exiger une autorisation séparée, revue des droits documentaires, validation E2E, et preuve de rollback; ne pas copier automatiquement la valeur preview.

## Réponses fail-closed / dégradées documentées

- Origine absente/invalide pour chunks ou manifeste : chemin RAG documentaire refuse fermé (503), aucun fallback silencieux vers l'origine production.
- Origine vectorielle invalide/indisponible : le chemin vectoriel est abandonné et BM25 peut continuer, selon les contrôles du Worker.
- Le corpus actuellement versionné est vide (chunks/manifeste 0, vecteurs 0); aucun index réel n'est activé ni généré dans ce lot.

## État de réalisation

- Checklist écrite seulement.
- Aucun réglage Cloudflare lu ou modifié; aucune variable configurée.
- Aucun E2E, fetch de production, déploiement, OCR, ingestion ou embedding réel.
- PR #23 demeure draft/open/non-merged; `main` inchangée.
- Réserves droits/exposition : 293 PDF et sauvegarde intégrale du manuel restent des décisions pré-fusion non résolues.

## Suite

Observer et confirmer la CI déclenchée sur le HEAD documentaire `84233bd49d33497231a921bbeb41490c9f43366f`. La validation Actions du code précédent ne doit pas être présentée comme validation du HEAD actuel.
