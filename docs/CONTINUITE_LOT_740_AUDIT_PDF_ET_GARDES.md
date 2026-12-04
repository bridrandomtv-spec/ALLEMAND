# Lot 740 — Audit des PDF publics et des contrôles d'accès

Date : 4 décembre 2026  
Branche : `ai/rag-corpus-integrity-lot-635`  
HEAD audité : `363d582433edb4c42f004e5ff9e459ae984690c2`

## Résumé exécutif

Le dépôt GitHub est toujours public. Au HEAD audité, 293 fichiers PDF sont présents dans l'arbre Git : 264 dans `docs/archive/documents/` et 29 à la racine. Les règles `.assetsignore` excluent ces chemins du bundle d'actifs Cloudflare, mais ne restreignent pas l'accès au dépôt GitHub ni aux objets Git accessibles publiquement.

L'inventaire des droits contient exactement 293 lignes correspondant aux 293 PDF. Les 293 lignes restent non confirmées et aucun fichier compagnon de preuve attendu n'est présent dans l'arbre audité. Aucun droit n'a été inféré.

## 1. Exposition réelle des PDF

- Métadonnées GitHub : dépôt `bridrandomtv-spec/ALLEMAND`, visibilité `public`.
- Arbre Git récursif du HEAD audité : 1 493 entrées, non tronqué.
- Total PDF : 293.
- `docs/archive/documents/` : 264 PDF.
- Racine : 29 PDF ; les 29 correspondent au motif `dzexams-*.pdf`.
- `.assetsignore` contient `docs/archive` et `dzexams-*.pdf`, ainsi que `docs/private`.

Conclusion : ces règles empêchent l'inclusion dans le bundle statique Cloudflare. Elles ne constituent pas un contrôle d'accès GitHub. Les fichiers restent dans le dépôt public et leurs chemins GitHub/Raw restent une surface d'exposition directe.

Le manuel complet `docs/private/buch_pages_full.json` signalé au Lot 738 demeure présent dans l'arbre courant. Le préfixe `private` et l'exclusion d'actifs ne rendent pas un fichier privé dans un dépôt public.

## 2. Inventaire des droits et preuves

Rapprochement effectué entre l'arbre Git et `docs/inventaire_pdf_droits.csv` :

| Contrôle | Résultat |
|---|---:|
| PDF dans l'arbre Git | 293 |
| Lignes d'inventaire | 293 |
| PDF sans ligne d'inventaire | 0 |
| Lignes sans PDF correspondant | 0 |
| Droits confirmés | 0 |
| Droits vides/non confirmés | 293 |
| Fichiers compagnons attendus présents | 0 |
| Fichiers compagnons attendus absents | 293 |

Les 293 lignes portent le statut « à vérifier — aucune preuve compagnon trouvée ». La présence d'une URL source, d'un nom de site ou d'une licence supposée ne vaut pas preuve de droits.

## 3. Contrôles du Worker et des actifs

### Worker du site — `src/site-worker.js`

La liste `PROT` protège côté serveur certains scripts et ressources JSON payantes : devoirs, compositions, annales, artefacts RAG, JSON de livres 3AS et traductions. Le contrôle exige un Bearer JWT, puis vérifie l'accès à `lesson_content` via le RLS existant. En l'absence de configuration, le Worker échoue fermé.

Les PDF eux-mêmes ne figurent pas dans les chemins `PROT`. Ils ne sont pas servis par ce Worker dans la configuration d'actifs auditée parce que `.assetsignore` les exclut. Ce n'est pas une protection des objets PDF dans GitHub.

### Tests existants

- `tests/site-worker-content-guard.test.mjs` vérifie les chemins protégés, le décodage des URL, l'absence de JWT, le refus sans entitlement RLS et le service après contrôle.
- `tests/corpus-public-pdf-access.test.mjs` vérifie le retrait des extraits PDF du catalogue public, la suspension des liens de PDF dans le catalogue et les règles d'exclusion Cloudflare.
- Ces tests ne peuvent pas rendre privé un dépôt GitHub public et ne prouvent pas la révocation des accès directs aux objets Git.

## 4. Validation de l'admission RAG

Le validateur `tools/validate_pdf_rights_inventory.py` impose notamment :
- un PDF présent et un chemin sûr dans le dépôt ;
- un chemin compagnon exactement cohérent avec le nom du PDF ;
- `rights_confirmed=true` ;
- une licence dans la liste autorisée ;
- un compagnon JSON présent, lisible, confirmant lui-même les droits et portant la même licence.

Les tests dédiés couvrent l'absence de compagnon, les incohérences, les licences non autorisées, les chemins dangereux, les doublons et les valeurs de confirmation invalides.

Le mécanisme est conçu pour refuser les documents sans preuve suffisante. Avec zéro droit confirmé, il n'existe aucune base pour démarrer l'ingestion RAG, l'OCR ou les embeddings.

## 5. Risques et décisions nécessaires

**Risque critique de publication :** les 293 PDF et le manuel complet sont dans un dépôt public, alors que les droits des PDF sont non confirmés.

Décisions humaines nécessaires avant toute remédiation :
1. déterminer si chaque PDF peut légalement rester dans un dépôt public ;
2. déterminer si le dépôt doit rester public ou si certains contenus doivent être déplacés vers un emplacement privé ;
3. autoriser explicitement toute suppression, tout déplacement ou toute modification de visibilité ;
4. décider séparément du traitement de l'historique Git : supprimer un fichier dans un commit ultérieur ne supprime pas ses anciennes versions déjà publiées ;
5. après décision sur les droits et le stockage, concevoir un accès authentifié pour les documents autorisés et vérifier le parcours E2E Preview avec JWT.

## 6. Actions non effectuées

Aucun PDF ni JSON n'a été supprimé, déplacé ou modifié. Aucun changement de visibilité du dépôt, aucune réécriture de l'historique Git, aucune fusion, aucun déploiement, aucune modification de `main`, aucune opération Cloudflare, Supabase/Auth/RLS/schéma/abonnement/paiement. Aucun OCR, aucune ingestion, aucun embedding et aucun appel IA payant.

## 7. État CI et PR

Au début de ce lot, le HEAD `363d582433edb4c42f004e5ff9e459ae984690c2` a obtenu 4/4 workflows réussis : CI principale, PostgreSQL — découverte Messenger, PostgreSQL — ملتقى الطلاب et PostgreSQL — consentement Messenger.

La PR #23 demeure ouverte, en brouillon et non fusionnée. Le présent rapport et la mise à jour de continuité déclencheront de nouveaux workflows ; leurs résultats devront être vérifiés sur le nouveau HEAD.

## Lot 741 proposé

Poursuivre l'audit du contrôle des PDF côté GitHub/Cloudflare et établir une matrice de remédiation par emplacement (dépôt Git, bundle Cloudflare, Worker, stockage privé), sans appliquer de retrait ou de changement de visibilité avant autorisation explicite.
