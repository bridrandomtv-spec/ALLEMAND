# Lot 742 — Inventaire des routes sensibles et des contrôles d'accès

Date : 4 décembre 2026  
HEAD audité : `0337a9ed5acd61fffd53ae88ca8be687221c5c85`  
PR : #23, branche `ai/rag-corpus-integrity-lot-635`

## 1. État PR et CI

- PR #23 ouverte, brouillon, non fusionnée ; base `main`.
- HEAD exact : `0337a9ed5acd61fffd53ae88ca8be687221c5c85`.
- 444 commits, 73 fichiers modifiés au relevé.
- CI sur ce SHA : 4/4 workflows `success` :
  - CI — ALLEMAND : `47397264873`
  - PostgreSQL — ملتقى الطلاب : `47397264763`
  - PostgreSQL — découverte Messenger : `47397264741`
  - PostgreSQL — consentement Messenger : `47397264790`

La CI verte valide les suites exécutées, mais ne prouve pas que tous les fichiers servis par `ASSETS` sont protégés par une garde serveur.

## 2. Résumé exécutif

La revue croisée de `src/site-worker.js`, des chargeurs frontaux, de `assets/bdd/access_config.json` et des tests révèle deux écarts importants :

1. Les JSON BAC `bac.json` et `bac_archive.json` sont chargés directement par les clients et ne sont pas couverts par `PROT`, alors que l'application expose `ACCESS.canAccessBac()` comme contrôle d'accès côté interface. Un utilisateur peut donc potentiellement récupérer les JSON directement, indépendamment de l'interface. Le contournement n'a pas été testé sur un environnement réel.
2. Les JSON de leçons 2AS `buch_2as.json`, `buch_l2.json`, `buch_l3.json` sont chargés sans JWT et ne sont pas couverts par `PROT`, alors que la note de `access_config.json` affirme que le reste du contenu des livres doit être servi via Worker + RLS.

Écart inverse : `buch_3as_l4.json` à `buch_3as_l8.json` sont couverts par `PROT`, mais les chargeurs observés dans `buch.js` et `rag.js` ne transmettent pas de JWT. Ils risquent donc de recevoir un 401/403 et de ne pas charger ces contenus.

Ces constats sont des écarts de contrôle et de cohérence à traiter, pas une preuve d'accès abusif sur un environnement de production.

## 3. Matrice chemin → mode de livraison → garde → test → constat

| Ressource | Chargeur observé | Garde Worker `PROT` | Test repéré | Constat |
|---|---|---|---|---|
| `assets/bdd/devoirs.json` | `bdd.js`, `devoirs_unite.js`, `biblio.js` | Oui | `site-worker-content-guard.test.mjs` | JWT + RLS vérifiés dans le Worker ; les chargeurs concernés transmettent un JWT. |
| `assets/bdd/compositions.json` | `bdd.js`, `devoirs_unite.js` | Oui | Oui | Garde Worker couverte. |
| `assets/bdd/annales.json` | `bdd.js` | Oui | Oui | Garde Worker couverte. |
| `assets/bdd/corpus_rag_chunks.json` | Worker/RAG | Oui | Oui | JWT + RLS simulés dans les tests. |
| `assets/bdd/corpus_rag_manifest.json` | Worker/RAG | Oui | Oui | JWT + RLS simulés dans les tests. |
| `assets/bdd/corpus_rag_vectors.json` | Worker/RAG | Oui | Oui | JWT + RLS simulés dans les tests. |
| `assets/bdd/bac.json` | `bdd.js`, `examen.js` | **Non** | Pas de test direct de garde identifié | Risque de récupération directe du corpus BAC malgré le contrôle UI `canAccessBac()`. |
| `assets/bdd/bac_archive.json` | `examen.js` | **Non** | Pas de test direct de garde identifié | Archive BAC servie statiquement sans garde Worker observée ; statut premium à confirmer. |
| `assets/bdd/buch_2as.json` | `buch.js`, `rag.js` | **Non** | Pas de test de garde identifié | Contenu de leçon 2AS récupérable directement si le fichier est présent dans le bundle. |
| `assets/bdd/buch_l2.json` | `buch.js`, `rag.js` | **Non** | Pas de test de garde identifié | Même écart pour Lektion 2. |
| `assets/bdd/buch_l3.json` | `buch.js`, `rag.js` | **Non** | Pas de test de garde identifié | Même écart pour Lektion 3. |
| `assets/bdd/buch_3as_l4.json` à `buch_3as_l8.json` | `buch.js`, `rag.js` | Oui via `/^\\/assets\\/bdd\\/buch_3as_.*\\.json$/` | Pas de test explicite des chargeurs sans JWT | Les chargeurs consultés ne transmettent pas de JWT : risque de blocage fonctionnel, pas d'exposition par ce chemin. |
| `assets/bdd/buch_pages.json` | `buch.js`, `rag.js`, `biblio.js` | Non | Tests PDF/rights, pas test de contenu page par page identifié | Le fichier actif indique que seuls quelques corps gratuits sont présents ; les corps payants sont annoncés comme retirés. Vérifier que le contenu réellement embarqué reste conforme. |
| `assets/bdd/traductions_livre.json` | `biblio.js` | Oui | Garde Worker générale | `biblio.js` transmet le JWT si `CONTENT1.authHeaders` existe. |
| `assets/bdd/grammaire.json`, `corpus_index.json`, `darja.json`, `sharh.json`, `biblio_multimatieres.json` | `biblio.js`, `corpus.js`, `rag.js` | Non | Pas de test spécifique identifié | Classification de droits nécessaire ; certains peuvent être des contenus publics ou des index sans corps premium. Ne pas conclure à une fuite sans vérifier les droits et les données. |
| `assets/bdd/config.json` | `billing.js`, `paywall.js` | Non | Aucun test d'exposition repéré | Contient les coordonnées de paiement CCP/BaridiMob et l'identité du titulaire ; ces données semblent intentionnellement affichées dans le parcours de paiement. Vérifier que leur publication est explicitement voulue et autorisée. |
| `assets/bdd/plan_projet.json` | `projet.js` | Non | Aucun test de confidentialité repéré | Métadonnées déclarent « Document confidentiel » et le fichier contient contacts et éléments de stratégie ; servi par un chargeur public. Exposition à clarifier en priorité. |
| `assets/bdd/reservation.json` | `reservation.js` | Non | Aucun test de confidentialité repéré | Données de réservation, contacts et tarifs chargées publiquement ; examiner la classification, sans présumer que les coordonnées de contact sont secrètes. |
| `assets/bdd/live.json` | `live.js` | Non | Audit Lot 739 | 32 fiches avec noms, matricules de type étudiant, villes et données de présence/connexion ; absence de marqueur explicite de jeu de données fictif. Statut réel/démo non certifié. |
| `assets/bdd/parents.json` | `parents.js` | Non | Audit Lot 739 | Fiches de démonstration, identifiants DZ-DEMO-P01 ; données synthétiques annoncées locales, mais le JSON lui-même est publiquement téléchargeable. Ajouter une preuve explicite de statut démo avant usage public. |
| `assets/bdd/eleves.json` | `prof.js` | Non | Audit Lot 739 | Identifiants DZ-DEMO et marqueurs démo ; le fichier est public mais le contenu est présenté comme fictif. |

## 4. Détails des écarts de contrôle

### 4.1 BAC — risque de contournement du verrouillage par accès direct

- `access.js` expose `canAccessBac()`, qui renvoie `entActive()` ; ce contrôle est côté client.
- `bdd.js` charge `assets/bdd/bac.json` et ajoute `CONTENT1.authHeaders()` si disponible, mais le Worker n'a pas de règle `PROT` pour ce chemin. Le JWT transmis ne crée donc aucune protection serveur pour ce fichier.
- `examen.js` charge directement `assets/bdd/bac_archive.json` et `assets/bdd/bac.json` sans en-tête JWT.
- `bac.json` contient 79 fiches ; les métadonnées déclarent la provenance non vérifiée.
- `bac_archive.json` annonce 68 sujets et une attribution ONEC non vérifiée.

**Conclusion :** si ces ressources sont réservées à un abonnement, l'interface seule ne suffit pas. Le chemin statique reste potentiellement accessible à toute personne connaissant l'URL. Aucun essai réel de contournement n'a été lancé.

### 4.2 Manuels 2AS — divergence avec la politique CONTENT-1

- `access_config.json` précise : « tout le reste des livres est servi uniquement via le chargeur authentifié (garde worker + RLS lesson_content) ».
- `buch.js` charge directement `buch_2as.json`, `buch_l2.json`, `buch_l3.json` sans JWT.
- `rag.js` charge également `buch_2as.json`, `buch_lN.json` et `buch_pages.json` sans en-tête JWT.
- Le Worker ne protège pas `buch_2as.json`, `buch_l2.json` et `buch_l3.json`.

**Conclusion :** la politique déclarée et la protection effective ne sont pas alignées. Déterminer si ces JSON contiennent uniquement les séances gratuites ou du contenu payant ; ne pas se fier au seul masquage de l'interface.

### 4.3 Manuels 3AS — garde serveur et client désynchronisés

- La regex Worker protège les chemins `/assets/bdd/buch_3as_*.json`.
- Les chargeurs examinés construisent les URL et appellent `fetch` sans `CONTENT1.authHeaders()`.
- Ces requêtes risquent donc de recevoir 401 sur le Worker, même pour un utilisateur abonné.

**Conclusion :** incohérence de fonctionnement à valider en tests unitaires isolés. Ne pas retirer la garde pour « réparer » le chargement ; il faut d'abord définir le contrat d'authentification attendu.

### 4.4 Plan de projet et jeux de données

- `plan_projet.json` se déclare confidentiel, et `projet.js` le charge depuis le chemin public `assets/bdd/plan_projet.json`.
- `live.json` contient 32 enregistrements avec nom complet, matricule, ville, statut de présence, indicateurs de connexion/participation ; l'absence d'une marque démo empêche de certifier qu'il s'agit de données fictives.
- `parents.json` est marqué local/démo dans sa documentation et utilise des identifiants DZ-DEMO, mais reste un fichier public téléchargeable.
- `eleves.json` est explicitement marqué DZ-DEMO et local.

**Conclusion :** la qualification « fictif » doit être prouvée et portée dans les métadonnées/CI. Le fichier déclaré confidentiel doit être traité selon une décision de publication explicite.

## 5. Tests existants et lacunes

Le fichier `tests/site-worker-content-guard.test.mjs` vérifie notamment :
- chemins encodés pour devoirs ;
- refus sans JWT ;
- refus sans entitlement RLS ;
- autorisation après résultat RLS positif ;
- refus si configuration Supabase Worker absente ;
- disponibilité d'un JSON public de grammaire.

Mais il ne vérifie pas :
- que chaque ressource premium déclarée par `ACCESS` ou `access_config.json` est couverte par `PROT` ;
- que `bac.json` et `bac_archive.json` ne sont pas accessibles sans JWT ;
- que `buch_2as.json`, `buch_l2.json`, `buch_l3.json` sont protégés si requis ;
- que les chargeurs 3AS transmettent bien le JWT exigé par le Worker ;
- que les ressources confidentielles ne sont pas incluses dans les actifs publics ;
- que les données marquées démo sont effectivement synthétiques.

Les tests actuels simulent la réponse REST de Supabase ; ils ne sont pas des tests E2E avec un compte réel.

## 6. Classement des priorités

| Priorité | Écart | Motif |
|---|---|---|
| P1 — gouvernance / accès | `plan_projet.json` public alors que sa métadonnée le qualifie de confidentiel | Décision explicite de publication ou retrait nécessaire. |
| P1 — contrôle serveur | `bac.json` / `bac_archive.json` non couverts par `PROT` malgré le contrôle UI BAC | Risque de contournement direct si les sujets sont réservés. |
| P1 — contrôle serveur | `buch_2as.json`, `buch_l2.json`, `buch_l3.json` non couverts et chargés sans JWT | Contradiction avec la politique CONTENT-1 déclarée. |
| P2 — fonctionnement | Chargeurs 3AS sans JWT sur des fichiers protégés | Risque de refus de chargement. |
| P2 — confidentialité | `live.json` sans statut démo certifié | Données nominatives et indicateurs de présence publiés. |
| P2 — gouvernance | `config.json` expose les coordonnées de paiement | Publication probablement intentionnelle, à confirmer formellement. |
| P3 — classification | autres JSON non classés | Nécessite une matrice de droits et d'usage, sans présumer de leur sensibilité. |

## 7. Actions non effectuées

Aucun fichier applicatif ou de données n'a été modifié. Aucun accès réel à une ressource protégée, aucun essai d'exploitation, aucune requête à un environnement de production, aucune consultation de secrets ou variables, aucun changement de Supabase/Auth/RLS/schéma, aucune suppression/déplacement, aucune modification de visibilité GitHub, aucune réécriture d'historique, aucun merge ni déploiement. Aucun OCR, ingestion ou embedding n'a été lancé.

## 8. Suite recommandée

**Lot 743 — Audit de cohérence des règles d'accès** :
1. rapprocher toutes les ressources déclarées premium/free dans `access_config.json`, `ACCESS`, les routes UI et `PROT` ;
2. dresser la liste exhaustive des JSON servis directement et identifier leur classification ;
3. préparer des tests unitaires locaux non destructifs pour BAC, 2AS et 3AS ;
4. proposer des correctifs séparés, sans les appliquer avant autorisation.

La priorité est de prouver que le contrôle d'accès est côté serveur pour chaque contenu réellement payant, et de distinguer les ressources publiques volontairement publiées des ressources confidentielles ou premium.
