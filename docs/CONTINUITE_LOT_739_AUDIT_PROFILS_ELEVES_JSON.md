# Lot 739 — Audit des profils élèves dans les ressources JSON publiques

Date : 4 décembre 2026  
Branche : `ai/rag-corpus-integrity-lot-635`  
HEAD audité : `79ff5f10860bc030302938e6fc0622716571db4d`

## Périmètre

Audit en lecture seule de l'inventaire des 63 fichiers JSON de `assets/bdd/`, avec examen ciblé de `eleves.json`, `live.json`, `parents.json`, `access_config.json`, `onboarding.json`, `questions_eleve.json`, `config.json` et `reservation.json`. Vérification des consommateurs `prof.js`, `live.js` et `parents.js`. Aucun contenu individuel sensible n'est reproduit dans ce rapport.

## Constats

### 1. `eleves.json` — données de démonstration explicitement identifiées

- 32 fiches d'élèves.
- Les matricules observés portent le marqueur `DZ-DEMO`; les courriels utilisent le domaine réservé `demo.invalid`.
- Les noms sont des libellés génériques de type « Eleve 01 » et les coordonnées sont structurées comme données de test.
- Les métadonnées déclarent un stockage local dans `localStorage`, sans transmission serveur.
- `prof.js` télécharge néanmoins le fichier depuis `assets/bdd/eleves.json`. La ressource est donc distribuée publiquement comme fixture de démonstration, même si les modifications du tableau sont stockées localement.
- Évaluation : jeu de démonstration reconnaissable ; aucune preuve d'identifiants réels dans l'échantillon audité. Conserver une signalisation explicite de données fictives et éviter toute réutilisation de données réelles dans cette ressource.

### 2. `live.json` — profils de classe sans certification de fictionnalité

- 32 profils comportent des noms en arabe, des matricules structurés, des villes et des indicateurs de statut/connexion/participation.
- Contrairement à `eleves.json`, les métadonnées ne signalent pas explicitement un jeu de démonstration et les matricules ne portent pas de marqueur `DEMO`.
- Les métadonnées indiquent que les flux audio/vidéo ne sont pas enregistrés et que le chat est local. Cela ne qualifie pas pour autant les profils statiques distribués dans le JSON.
- `live.js` télécharge directement `assets/bdd/live.json` et affiche les données de profil/participation.
- Évaluation : **fictionnalité non certifiée, risque de confidentialité à lever**. Les données peuvent être des fixtures synthétiques, mais leur apparence réaliste et l'absence d'étiquette ne permettent pas de l'affirmer.

### 3. `parents.json` — maquette parentale et données de démonstration

- Le fichier contient des fiches enfant, des éléments de suivi, des messages, des fiches de professeurs et des moyens/tarifs de paiement.
- Les exemples examinés utilisent des identifiants de type `P01` et des valeurs de présentation ; les métadonnées déclarent un stockage strictement local.
- `parents.js` charge néanmoins le JSON public depuis `assets/bdd/parents.json`.
- Évaluation : maquette vraisemblable, mais le statut de données synthétiques devrait être explicite. Les moyens de paiement et contacts déjà signalés dans les audits précédents restent soumis à leur propre validation de publication.

### 4. Ressources déjà inventoriées

- `config.json` : coordonnées de paiement déjà signalées au Lot 715 ; pas de modification.
- `reservation.json` : contacts et moyens de paiement associés au parcours public, dont la finalité doit rester confirmée.
- `access_config.json`, `onboarding.json` et `questions_eleve.json` : fichiers de configuration/contenu ; aucun nouvel identifiant direct de personne n'a été établi dans le contrôle ciblé.
- Le comptage de l'arbre Git au HEAD audité confirme 63 fichiers JSON dans `assets/bdd/`.

## Décisions et actions recommandées — non exécutées

1. Obtenir une confirmation écrite que les 32 profils de `live.json` sont entièrement fictifs et générés pour la maquette.
2. Si ce sont des fixtures, ajouter une mention explicite dans les métadonnées et un marqueur cohérent aux identifiants ; si ce sont des données réelles, suspendre leur publication et faire traiter leur retrait selon une autorisation distincte.
3. Maintenir la même exigence de fictionnalité explicite pour les jeux `eleves.json` et `parents.json`.
4. Ajouter un contrôle CI qui refuse les jeux de données de démonstration non étiquetés ou contenant des identifiants réels non autorisés, sans confondre cela avec une preuve de conformité juridique.
5. Ne pas interpréter `localStorage` comme une protection d'accès : les fichiers JSON statiques restent téléchargeables par les visiteurs ayant accès au dépôt/site public.

## Garanties et limites

Audit Git en lecture seule. Aucun profil ni coordonnée n'a été recopié dans le rapport. Aucun fichier de données, script applicatif ou contrôle d'accès n'a été modifié. Aucun changement de `main`, aucune fusion, aucun déploiement, aucune configuration Cloudflare, aucune action Supabase/Auth/RLS/schéma/abonnement/paiement. Aucune suppression ou réécriture de l'historique Git.

## Suite proposée — Lot 740

Vérifier les autres jeux de démonstration (notamment fixtures de classe et profils), établir une convention unique de données synthétiques, puis ajouter des tests statiques ciblés après validation de la portée. La qualification de `live.json` comme fictif ou réel reste une décision humaine.
