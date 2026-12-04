# Lot 743 — Cohérence des droits, chargeurs et protections Worker

Date : 4 décembre 2026  
PR : #23 — `ai/rag-corpus-integrity-lot-635`  
HEAD audité : `ab5fe15c629785705db054bc4cda8700e0f9785c`  
Périmètre : audit statique du dépôt et des tests, sans requête à la production.

## 1. État de la PR et CI à l'entrée

- PR #23 : ouverte, brouillon, non fusionnée, mergeable.
- HEAD : `ab5fe15c629785705db054bc4cda8700e0f9785c`.
- CI de ce HEAD : 4/4 workflows terminés avec succès :
  - CI — ALLEMAND : run `47399751414`
  - PostgreSQL — ملتقى الطلاب : run `47399751440`
  - PostgreSQL — découverte Messenger : run `47399751422`
  - PostgreSQL — consentement Messenger : run `47399751556`

Cette réussite valide les workflows exécutés ; elle ne prouve pas à elle seule que toutes les ressources sensibles sont correctement protégées.

## 2. Contrat de référence

`assets/bdd/access_config.json` fixe notamment :
- `paid_views = ["corpus", "biblio"]` ;
- les séances gratuites 1 et 2 de l'unité 1 pour 2AS et 3AS ;
- la règle CONTENT-1 : tout le reste des livres doit passer par le chargeur authentifié, garde Worker et RLS `lesson_content`.

`access.js` calcule les autorisations UI. Les méthodes `canAccessLesson`, `canAccessUnit`, `canAccessBac` et `canAccessView` sont des contrôles client : elles ne rendent pas les fichiers statiques privés. La seule garde serveur de fichiers statiques observée est la liste explicite `PROT` dans `src/site-worker.js`.

## 3. Écarts d'accès prioritaires

### P1 — BAC : contrôle d'interface sans garde serveur

Constats :
- `ACCESS.canAccessBac()` exige un entitlement backend côté interface.
- `bdd.js` charge `assets/bdd/bac.json` et `examen.js` charge `bac_archive.json` puis `bac.json` directement.
- Aucun de ces deux chemins ne figure dans `PROT`.
- `examen.js` ne vérifie pas `ACCESS.canAccessBac()` avant de charger les deux JSON.

Données observées :
- `bac.json` : 79 fiches, environ 416 Ko ; métadonnées `provenance_verifiee:false`, sujets et corrigés présents.
- `bac_archive.json` : 68 fiches ; attribution ONEC non vérifiée et aucune référence primaire par fiche selon ses métadonnées.

Impact : si ces archives sont réservées aux abonnés, le paywall UI ne constitue pas une protection des fichiers. Le sujet combine aussi un enjeu de droits/provenance, déjà relevé aux lots 706/740. Aucun accès direct à la production n'a été tenté.

### P1 — Livres 2AS : contrat CONTENT-1 non appliqué aux fichiers bruts

Constats :
- `buch.js` charge sans JWT `buch_2as.json`, `buch_l2.json` et `buch_l3.json`.
- `rag.js` charge également `buch_lN.json` sans JWT.
- Ces trois chemins ne sont pas dans `PROT`.
- Le contrôle `canAccessUnit()` autorise une unité dès qu'elle contient au moins une séance gratuite.
- `buch_2as.json` contient toute la structure de Lektion 1, avec 4 textes, 17 entrées de vocabulaire, 6 tableaux et 71 exercices ; or la configuration n'annonce que les séances 1 et 2 gratuites.
- `buch_l2.json` et `buch_l3.json` contiennent les unités complètes et sont aussi chargés directement.

Impact : écart entre la vitrine gratuite déclarée (deux séances) et le contenu livré par fichier ; risque de disponibilité de contenu au-delà de la tranche gratuite. L'interface et les garde-fous de l'agent IA ne remplacent pas la protection du fichier.

### P1/P2 — Bibliothèque : couverture Worker incomplète

`biblio.js` envoie des en-têtes issus de `CONTENT1.authHeaders()` pour ses sources, mais le Worker n'applique pas de contrôle à un chemin simplement parce qu'un JWT est présent.

Sources chargées par la bibliothèque :
- `buch_pages.json`
- `devoirs.json`
- `grammaire.json`
- `corpus_index.json`
- `darja.json`
- `sharh.json`
- `biblio_multimatieres.json`
- `traductions_livre.json`

Dans `PROT`, seuls `devoirs.json` et `traductions_livre.json` de cette liste sont protégés. Les autres ressources ne sont donc pas soumises à cette garde Worker, alors que la vue `biblio` est déclarée payante dans `access_config.json`.

Éléments qui réduisent le risque pour certains fichiers :
- `buch_pages.json` contient 212 entrées d'index, mais seuls 5 corps de page sont non vides et libres ; 207 pages sont verrouillées et sans corps.
- `buch3as_pages.json` est un index de métadonnées, les corps des pages étant indiqués comme retirés.

Éléments nécessitant une décision explicite de classification :
- `grammaire.json` : 86 fiches.
- `corpus_index.json` : 490 entrées.
- `darja.json` : 98 entrées, métadonnées indiquant du contenu original.
- `biblio_multimatieres.json` : 1 213 entrées.
- `sharh.json` : explications pédagogiques en fusha.

Conclusion : la vue payante et la couverture de ses ressources ne sont pas alignées. Il faut classer chaque source (libre, payante, interne) avant d'étendre `PROT`, afin de ne pas bloquer du contenu que le propriétaire souhaite laisser gratuit.

### P1 — 3AS interactif : garde Worker sans JWT dans le chargeur

- `PROT` couvre `buch_3as_l4.json` à `buch_3as_l8.json` via la règle `buch_3as_.*.json`.
- `buch.js` les charge avec `fetch()` sans fournir les en-têtes d'authentification.
- Le Worker renverra donc normalement 401 sur ces requêtes, même pour un abonné, si le flux ne fournit pas un JWT ailleurs.

Impact : risque de panne fonctionnelle pour le parcours interactif 3AS, pas une preuve de fuite par ce chemin. À corriger par cohérence du chargeur et à tester en Preview uniquement après autorisation.

### P1 — Plan de projet confidentiel servi publiquement

- `projet.js` charge `assets/bdd/plan_projet.json` directement.
- Le JSON se décrit comme « Document confidentiel » et contient notamment des coordonnées de contact ainsi que des éléments de stratégie, tarifs, revenus et feuille de route.
- Le chemin n'est pas dans `PROT`.

Impact : contradiction entre classification interne et mode de publication. Le caractère intentionnel ou non de la publication doit être tranché par le propriétaire. Aucune suppression ni modification n'a été effectuée.

## 4. Points correctement alignés ou à préserver

- Les chemins RAG `corpus_rag_chunks.json`, `corpus_rag_manifest.json`, `corpus_rag_vectors.json` sont dans `PROT`.
- `devoirs.json`, `compositions.json`, `annales.json` sont dans `PROT`; les chargeurs `bdd.js` et `devoirs_unite.js` tentent d'envoyer les en-têtes `CONTENT1`.
- `traductions_livre.json` est dans `PROT` et le chargeur Biblio envoie les en-têtes.
- `buch_pages.json` ne contient actuellement que les cinq corps explicitement libres ; les autres pages n'exposent pas de corps dans cet index.
- Les index 3AS `buch3as_pages.json` ont des lignes vides pour les pages verrouillées ; les corps sont déclarés dans `lesson_content`.

## 5. Risque de course dans la configuration d'accès

`access.js` lance `loadCfg()` sans attendre sa résolution. Entre l'initialisation du module et le chargement de `access_config.json`, `canAccessView()` lit `cfg === null` et utilise une liste `paid_views` vide. Si un appelant interroge la méthode avant le chargement de la configuration, la vue peut être considérée comme non payante provisoirement. Il faut auditer les appelants et prévoir un état « configuration non chargée = refus » pour toute décision payante. Constat statique, sans démonstration d'exploitation.

## 6. Matrice de statut

| Ressource | Contrat / intention | Chargeur observé | Dans PROT | Résultat |
|---|---|---|---|---|
| BAC JSON | Paywall BAC | bdd.js / examen.js, sans JWT dans examen.js | Non | P1, garde serveur absente |
| Livres 2AS | CONTENT-1, séances 1–2 seulement gratuites | buch.js / rag.js sans JWT | Non | P1, contenu livré hors contrat |
| Livres interactifs 3AS | Payant | buch.js sans JWT | Oui | P1, risque 401 abonné |
| Devoirs / compositions / annales | Payant | JWT tenté | Oui | Alignement partiel, tests à compléter |
| Traductions | Biblio payante | JWT tenté | Oui | Alignement Worker présent |
| Grammaire / corpus / darja / sharh / multimatieres | Vue Biblio payante, classification à confirmer | biblio.js avec JWT | Non | P1/P2, exposition statique possible |
| Pages 2AS index | Corps libres limités | biblio.js / buch.js | Non | 5 corps libres, 207 vides/verrouillés |
| Pages 3AS index | Métadonnées uniquement | rag.js / buch.js | Non | Corps absents de l'index |
| Plan projet | Métadonnées « confidentiel » | projet.js sans JWT | Non | P1, publication incohérente |

## 7. Actions recommandées — non appliquées

1. Décider la classification officielle de chaque ressource Biblio et BAC : libre, payante, confidentielle, droits confirmés ou non.
2. Ajouter des tests de couverture qui comparent automatiquement les ressources déclarées payantes aux chemins protégés par `PROT` et aux chargeurs.
3. Définir une stratégie de refus fermé tant que `access_config.json` n'est pas chargé.
4. Réduire le chargement du livre 2AS à la tranche gratuite autorisée ou déplacer le reste derrière le flux authentifié/RLS.
5. Corriger le chargeur 3AS pour transmettre le JWT aux ressources protégées, puis valider sur Preview.
6. Décider du retrait du bundle public ou de la reclassification de `plan_projet.json`, sans suppression/historique avant autorisation.
7. Auditer les droits et la provenance des 79 + 68 fiches BAC avant toute réutilisation/ingestion.

## 8. Limites et actions non effectuées

Audit statique du dépôt GitHub et des tests uniquement. Aucun accès production, aucun test d'exploitation réel, aucune consultation de secrets/variables Cloudflare, aucune requête Supabase réelle, aucune migration/écriture Auth/RLS/schéma, aucun OCR/ingestion/embedding/Workers AI, aucune suppression/déplacement, aucune modification de fichier de contenu, aucun changement de visibilité, aucune réécriture d'historique, aucun merge ni déploiement. Aucun correctif applicatif n'a été appliqué dans ce lot.

## 9. Suite proposée

Lot 744 : construire des tests locaux de cohérence automatique `access_config → ACCESS → chargeurs → PROT`, sans modifier les ressources ni toucher à la production. Puis établir un plan de correction priorisé soumis séparément à autorisation.

