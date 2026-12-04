# Lot 738 — Audit de la sauvegarde du manuel et de l’exposition GitHub

Date : 4 décembre 2026  
Branche : `ai/rag-corpus-integrity-lot-635`  
HEAD de départ audité : `61729ebe56d9178c372db11d9319fc31461e489f`

## Périmètre

Audit statique de l'arbre Git, de la configuration d'actifs Cloudflare, du Worker du site, du chargeur BIBLIO, du registre public du corpus et des fichiers du manuel. Aucun fichier n'a été déplacé, supprimé ou modifié. Aucun réglage de visibilité du dépôt, déploiement ou changement d'accès n'a été effectué.

## Vérifications et constats

### 1. Dépôt et fichiers PDF

- L'API GitHub confirme que `bridrandomtv-spec/ALLEMAND` est un dépôt **public**.
- L'arbre au HEAD audité contient 1 491 entrées et **293 PDF** : 264 sous `docs/archive/documents/` et 29 à la racine.
- `.assetsignore` exclut `docs/archive` et `dzexams-*.pdf` du bundle d'actifs Cloudflare.
- Le test `tests/corpus-public-pdf-access.test.mjs` vérifie que le catalogue ne recrée plus de liens GitHub Raw et que les extraits PDF ne sont plus publiés dans les fiches.
- Ces mesures protègent le rendu du catalogue et le bundle Cloudflare, mais **ne révoquent pas l'accès aux fichiers présents dans le dépôt public**. Les URL GitHub/Raw directes restent un chemin d'accès distinct.

### 2. Sauvegarde dite « private »

- Le seul fichier de `docs/private/` dans l'arbre est `docs/private/buch_pages_full.json`.
- Son blob Git est `3114e3024995b7c7a9f22fcbdfc78218742f2084` ; taille dans l'arbre Git : 197 523 octets.
- Le JSON contient **212 pages**, de la page 5 à la page 223 du manuel 2AS « Vorwärts mit Deutsch », avec **533 lignes de texte**. Son champ `_meta` décrit explicitement un manuel complet.
- `.assetsignore` contient `docs/private` : le fichier est exclu du bundle statique Cloudflare, mais ce mécanisme ne rend pas le chemin privé dans GitHub.
- Puisque le dépôt est public, l'appellation du dossier `private` ne constitue pas une mesure de confidentialité. Le fichier est présent dans l'historique et l'arbre Git public au HEAD audité.

### 3. Différence avec le fichier utilisé par l'application

- `biblio.js` charge `assets/bdd/buch_pages.json`, et non `docs/private/buch_pages_full.json`.
- Le fichier actif `assets/bdd/buch_pages.json` contient les métadonnées des pages et uniquement les corps de cinq pages gratuites (5, 6, 7, 10, 25). Les pages verrouillées ont des lignes vides ; le champ de phase 7 indique que les corps payants résident dans `public.lesson_content` sous RLS.
- Le Worker protège les fichiers `buch_3as_*.json`, mais pas `buch_pages.json`. Dans l'état observé, l'accès direct à ce dernier expose les cinq corps gratuits et des métadonnées, pas le corps complet du manuel. Ce point n'est donc pas qualifié de contournement du paywall sur la base du contenu actuel.
- Le fichier de sauvegarde complet n'est pas référencé par le chargeur BIBLIO observé. Son risque est l'exposition du contenu dans le dépôt public, pas un chemin d'exécution nécessaire à l'application.

## Évaluation

**Risque élevé à traiter séparément :** le manuel complet est stocké dans un dépôt public malgré son emplacement nommé `docs/private` et son exclusion du bundle Cloudflare. La protection de l'application n'empêche pas un accès direct au dépôt.

**Aucune décision sur les droits n'est déduite du seul nom ONPS ou de la présence du fichier.** Les autorisations, licences, règles de rétention et preuve de droit doivent être établies avant toute republication, migration ou suppression.

## Actions recommandées — non exécutées

1. Obtenir une décision explicite sur le maintien, le retrait ou le déplacement de cette sauvegarde hors du dépôt public.
2. Vérifier les droits et la rétention applicables au manuel, ainsi que les éventuelles obligations de conservation de l'historique Git.
3. Si le propriétaire autorise le retrait, planifier séparément la suppression du fichier de l'arbre courant et l'évaluation de l'historique public ; une simple suppression dans un commit ne révoque pas les anciennes versions déjà publiées.
4. Garder les PDF et le manuel hors de toute ingestion RAG tant que les droits ne sont pas confirmés.
5. Ajouter à l'avenir un contrôle CI explicite qui échoue si un fichier de sauvegarde documentaire complet est ajouté sous un répertoire nommé `private` dans un dépôt public, sans prétendre que ce contrôle CI remplace la gouvernance des droits.

## CI et état PR au relevé

- HEAD `61729ebe56d9178c372db11d9319fc31461e489f` : les quatre workflows pull_request sont terminés avec succès (CI principale et trois workflows PostgreSQL isolés).
- Ce résultat concerne le HEAD de départ du présent audit ; les commits documentaires du Lot 738 déclencheront leur propre validation.
- PR #23 ouverte, brouillon, non fusionnée.

## Garanties

Aucun changement de code applicatif, aucun retrait/déplacement de fichier, aucun changement de visibilité GitHub, aucune réécriture d'historique, aucune modification `main`, aucun déploiement, aucune écriture Supabase/Auth/RLS/schéma/abonnement/paiement, aucun OCR, ingestion ou embedding.
