# Lot 741 — Matrice de remédiation GitHub / Cloudflare / Worker / stockage

Date : 4 décembre 2026  
Branche : `ai/rag-corpus-integrity-lot-635`  
HEAD de départ audité : `a540be5ec36458f84a91df991ea6abcd4b09f0cb`

## Résumé exécutif

La revue confirme quatre plans de contrôle distincts qui ne doivent pas être confondus :

1. GitHub public conserve les objets PDF et la sauvegarde complète du manuel ; `.assetsignore` ne les rend pas privés.
2. Le bundle statique Cloudflare exclut les chemins PDF et `docs/private` selon les règles du dépôt et la configuration Wrangler versionnée. La configuration effectivement déployée n'a pas été consultée.
3. Le Worker du site applique JWT + lecture RLS à une liste ciblée de scripts et JSON ; les PDF ne figurent pas dans cette liste car ils sont exclus du bundle.
4. Aucun stockage documentaire privé avec livraison authentifiée n'a été établi ou validé dans ce lot. Il reste une cible d'architecture, pas une capacité considérée comme opérationnelle.

La CI du HEAD audité est 4/4 réussie. Cela valide les workflows exécutés, pas les droits d'auteur, la confidentialité des objets GitHub ni le parcours E2E en environnement Preview.

## 1. État de la PR et CI

- PR #23 : ouverte, brouillon, non fusionnée, mergeable.
- Base : `main`.
- HEAD : `a540be5ec36458f84a91df991ea6abcd4b09f0cb`.
- 442 commits et 72 fichiers modifiés dans la PR au relevé.
- Workflows pull_request sur ce SHA :
  - CI — ALLEMAND : `47396446013` — success.
  - PostgreSQL — ملتقى الطلاب : `47396446009` — success.
  - PostgreSQL — découverte Messenger : `47396446058` — success.
  - PostgreSQL — consentement Messenger : `47396446051` — success.
- Résultat : 4/4 success sur le SHA exact.

## 2. Matrice des contrôles et remédiations

| Couche | État vérifié | Risque / limite | Remédiation à préparer | Autorisation nécessaire |
|---|---|---|---|---|
| Dépôt GitHub public | Le dépôt reste public ; les 293 PDF et `docs/private/buch_pages_full.json` sont dans l'arbre Git audité aux Lots 738–740. | Accès direct GitHub/Raw et aux objets historiques ; aucun contrôle Worker ne s'applique à ces objets. | Décider du statut de chaque contenu ; choisir dépôt privé ou retrait/déplacement vers un stockage privé ; traiter séparément l'historique déjà publié. | Oui : visibilité, retrait/déplacement, réécriture éventuelle de l'historique. |
| Bundle Cloudflare statique | `wrangler.toml` déclare `[assets]`, `directory = "./"`, `binding = "ASSETS"`. `.assetsignore` contient `docs/archive`, `dzexams-*.pdf` et `docs/private`. | Les règles versionnées n'attestent pas de la configuration réellement déployée ni du résultat d'un déploiement Preview/production. | Préparer un contrôle de build/Preview listant les actifs inclus et vérifiant l'absence de chemins exclus ; ne rien déployer pendant la phase d'audit. | Autorisation explicite avant Preview utilisant des ressources ou variables réelles ; déploiement production interdit sans autorisation distincte. |
| Worker du site | `src/site-worker.js` protège des scripts et JSON ciblés via Bearer JWT et requête `lesson_content` avec RLS existant ; échec fermé si variables absentes ou entitlement non visible. | La garde ne protège que les chemins listés dans `PROT`. Elle ne privatise pas GitHub. Les PDF ne sont pas dans `PROT` car exclus du bundle. | Conserver une liste explicite de chemins protégés ; compléter les tests de correspondance chemin/actif et de refus fail-closed si la liste change. | Toute modification applicative ou des contrôles nécessite un lot séparé et une revue ; aucune modification ici. |
| Worker IA / origine RAG | `worker/ia-ask.js` valide statiquement une origine HTTPS `*.workers.dev`, refuse identifiants, port, chemin, query, fragment et absence de configuration ; pas de fallback automatique production. | La valeur effective de `RAG_ASSET_ORIGIN` dans les environnements Cloudflare n'a pas été lue. Les tests statiques ne prouvent pas la séparation réelle Preview/production. | Après autorisation, vérifier séparément les variables de chaque environnement et tester une requête JWT Preview de bout en bout, sans utiliser l'origine de production. | Oui : consultation/configuration d'environnement et tests E2E réels. |
| Stockage privé documentaire | Aucun bucket privé ou flux de livraison documentaire authentifié n'a été établi comme opérationnel dans ce lot. | Ne pas supposer qu'un chemin exclu du bundle est automatiquement protégé ou disponible via un stockage privé. | Concevoir un stockage privé avec politique de lecture, identité utilisateur, URL signée courte durée ou proxy Worker, journalisation et révocation ; choisir après confirmation des droits. | Oui : choix d'architecture, provisioning, permissions et éventuelles données. |
| Pipeline d'ingestion RAG | Le script exige un compagnon JSON, `droits_confirmes=true`, licence autorisée et ligne cohérente dans l'inventaire CSV. Les artefacts restent vides selon les Lots 736–737. | Aucun droit PDF n'est confirmé dans l'inventaire audité ; publication chunks/manifeste en deux remplacements reste une fenêtre d'indisponibilité possible. | Garder ingestion/OCR/embeddings désactivés jusqu'à preuves ; traiter ensuite le contrat de publication atomique (générations immuables + pointeur actif). | Oui pour toute ingestion/OCR/embedding réel ou modification du pipeline. |

## 3. Preuves techniques revues

### 3.1 Wrangler et exclusions

Le fichier `wrangler.toml` indique :
- `main = "src/site-worker.js"` ;
- `[assets]` avec `directory = "./"` et `binding = "ASSETS"`.

Le fichier `.assetsignore` contient exactement les règles pertinentes :
- `docs/archive`
- `dzexams-*.pdf`
- `docs/private`

Cela confirme l'intention d'exclure ces chemins du bundle statique. Cela ne supprime pas les fichiers de Git et ne limite pas les accès au dépôt public.

### 3.2 Garde du Worker

La liste `PROT` de `src/site-worker.js` comprend notamment :
- scripts d'unités et scripts de devoirs ;
- `assets/bdd/devoirs.json`, `compositions.json`, `annales.json` ;
- `corpus_rag_chunks.json`, `corpus_rag_manifest.json`, `corpus_rag_vectors.json` ;
- certains JSON de livres 3AS et traductions.

Le Worker normalise le chemin avant le contrôle, exige un Bearer JWT, puis effectue une requête de lecture sur `lesson_content` avec le JWT utilisateur. Il ne sert l'actif qu'après une ligne non gratuite visible via le RLS existant. Configuration absente : 503 ; absence d'accès : refus. Aucun changement de schéma ou de politique Supabase n'est requis par le mécanisme audité.

Les tests `tests/site-worker-content-guard.test.mjs` couvrent les chemins protégés encodés, l'absence de JWT, le refus sans entitlement, l'autorisation après RLS et le comportement fail-closed. Ils simulent les réponses REST ; ils ne constituent pas un E2E avec session réelle.

### 3.3 Origine RAG et publication

Le Worker IA refuse une origine RAG invalide ou absente et ne bascule pas automatiquement vers la production. Cela constitue un garde-fou statique utile, mais ne prouve pas la valeur effective des secrets/variables Cloudflare par environnement.

Le producteur `tools/ingest_corpus_rag.py` exige les preuves de droits avant extraction et écrit les fichiers temporaires avant remplacement. Les chunks puis le manifeste sont toutefois remplacés séparément ; une interruption entre les deux peut laisser des générations différentes. Le Worker échoue alors fermé, avec risque d'indisponibilité. Les artefacts réels restent vides ; aucune ingestion n'a été lancée.

## 4. Plan d'action séquencé — audit uniquement jusqu'en 2027

### Priorité 0 — décisions de gouvernance (bloquantes)
1. Confirmer les droits et la provenance des 293 PDF, document par document.
2. Confirmer le statut de la sauvegarde complète du manuel et les droits de conservation/publication.
3. Décider si le dépôt doit rester public.
4. Autoriser explicitement, ou refuser, toute action de retrait, déplacement, privatisation ou réécriture de l'historique.

### Priorité 1 — preuve technique non destructive
1. Préparer un inventaire reproductible des chemins exclus/inclus dans un build statique local.
2. Compléter la matrice des routes Worker et vérifier que chaque ressource sensible est soit exclue, soit protégée.
3. Établir le protocole E2E Preview : utilisateur gratuit, utilisateur avec entitlement, JWT absent/expiré, RLS indisponible, origine RAG manquante/invalide.
4. Ne lancer ces essais réels qu'après accord sur l'environnement et les variables consultées.

### Priorité 2 — architecture future, non exécutée
1. Choisir un stockage privé documentaire.
2. Définir l'autorisation de lecture et la révocation.
3. Concevoir la publication RAG par génération immuable et bascule atomique.
4. N'autoriser OCR, ingestion ou embeddings qu'après validation humaine des droits et approbation explicite.

## 5. Actions non effectuées

Aucun fichier PDF, JSON ou applicatif n'a été supprimé, déplacé ou modifié. Aucun changement de visibilité GitHub, aucune réécriture d'historique, aucun merge, aucun déploiement Cloudflare, aucun changement de `main`, aucune consultation/modification de variables Cloudflare réelles, aucune écriture ou migration Supabase, aucun changement Auth/RLS/schéma/abonnement/paiement. Aucun OCR, ingestion, embedding ou appel Workers AI n'a été lancé.

## 6. Conclusion et prochain lot

La CI est verte sur le HEAD audité, mais les risques de publication GitHub et l'absence de preuve de droits restent non résolus. La priorité n'est pas d'ajouter des contrôles cosmétiques au Worker : c'est d'obtenir les décisions de gouvernance, puis de prouver le comportement des environnements et le parcours E2E.

**Lot 742 proposé :** audit des routes sensibles et des chemins d'actifs, avec matrice exhaustive `chemin → mode de livraison → garde → test`, toujours sans changement applicatif ni accès aux secrets/variables réelles.
