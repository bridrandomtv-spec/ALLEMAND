# Lot 730 — vérification des assets RAG et isolation preview

Date du contrôle : 04/12/2026. Branche PR #23 : `ai/rag-corpus-integrity-lot-635`.

## Résultat

- Correction CI réalisée : `.github/workflows/deploy.yml` inclut maintenant `assets/bdd/corpus_rag_vectors.json` dans la liste des artefacts requis, à côté des chunks et du manifeste. La CI échouera si l'artefact vectoriel attendu manque du checkout.
- Commit du correctif : `14b3a4ab8ad67a08fa1e17c297c1a8f8379bc5db`.
- Les trois artefacts RAG ont été lus à ce HEAD : chunks = 0 document / 0 chunk ; manifeste = 0 document / 0 chunk ; vecteurs = 0 vecteur. Aucun corpus documentaire ni embedding n'est présent.
- Vérification de `wrangler.toml` : le Worker de site `allemand` utilise `main = "src/site-worker.js"` et un binding statique `ASSETS` sur le répertoire racine `./`. `src/site-worker.js` protège les trois chemins RAG, incluant les vecteurs.
- Le workflow `.github/workflows/deploy.yml` est explicitement une CI de validation : contrôles YAML/structurels et permission `contents: read`; le test interne vérifie l'absence de job `deploy` et de permissions `pages: write` / `id-token: write`. Ajouter l'asset à la liste de présence n'effectue donc pas un déploiement et ne publie pas l'artefact.
- Le Worker IA séparé (`worker/ia-ask.js`) appelle cependant les ressources par URL absolue de l'hôte production `https://allemand.bridrandomtv.workers.dev/assets/bdd/...`. Comme le Worker IA n'est pas celui du site et ne possède pas le binding `ASSETS` de Wrangler, substituer naïvement `req.url` ou un chemin relatif ne résoudrait pas l'isolation preview et pourrait viser la mauvaise origine.

## Limite / décision technique requise

L'isolation preview ne peut pas être corrigée de façon sûre par une simple substitution de chaîne. Il faut définir et configurer explicitement une origine d'assets RAG propre à chaque environnement (production et preview), ou mettre en place une liaison/proxy de ressources qui conserve l'authentification et les gardes Worker. Aucun binding, secret, variable d'environnement Cloudflare ni déploiement n'a été configuré dans ce lot. Le contrôle anti-preview-vers-production reste donc ouvert et doit être ajouté aux tests une fois le contrat d'environnement décidé.

## Sécurité et périmètre

- Aucun PDF lu, OCRisé, ingéré ou indexé ; aucune génération d'embeddings ni appel Workers AI.
- Aucun changement Supabase, Auth, RLS, schéma, abonnement, paiement ou infrastructure.
- Aucun changement sur `main`, aucune fusion, aucun déploiement.
- PR #23 demeure ouverte et en brouillon. Les réserves de droits/exposition des 293 PDF et de la sauvegarde complète du manuel demeurent des blocages de gouvernance pré-fusion.

## Suite proposée — Lot 731

Définir un contrat strict de résolution des assets pour IA Worker en environnement prod/preview (origine explicite, HTTPS, validation d'hôte, aucun fallback prod depuis preview), écrire tests de configuration fail-closed, puis faire tourner la CI complète sur le HEAD résultant. Ne pas configurer les environnements Cloudflare ou faire de test E2E déployé sans autorisation séparée.
