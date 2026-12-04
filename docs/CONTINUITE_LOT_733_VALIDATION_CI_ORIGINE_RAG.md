# Lot 733 — validation CI du routage RAG par environnement

Date : 04/12/2026. PR #23, branche `ai/rag-corpus-integrity-lot-635`.

## Contrôle CI sur le HEAD documentaire

HEAD contrôlé : `f5e407e86be74066cbdd18f1efb9efda7354b33a`.

Les quatre workflows GitHub Actions liés au pull request ont terminé avec succès :
- CI principale `47354253506` : success.
  - Validation structurelle & pédagogique : success.
  - Tests autonomes — Professeur IA : success.
  - Les étapes Worker IA / contrôles d’accès, JWT, protection des devoirs/annales, QUST-Darija/Arabizi, ontologie et régression RAG/professeur sont toutes success.
- PostgreSQL — découverte Messenger `47354253460` : success.
- PostgreSQL — ملتقى الطلاب `47354253444` : success.
- PostgreSQL — consentement Messenger `47354253538` : success.

## Conclusion technique

Les tests CI de Lot 732 sont maintenant validés sur le HEAD documentaire actuel. Les tests de routage vectoriel et de rejet d’origines invalides restent simulés; ils ne démontrent pas le comportement d’un Worker Cloudflare réellement déployé.

Le contrat `RAG_ASSET_ORIGIN` est documenté et couvert par des tests. Cette variable n’a pas été configurée dans les paramètres Cloudflare. Le corpus chunks/manifeste/vecteurs reste vide; aucun document ni embedding réel n’a été publié ou généré.

## Périmètre et réserves

- PR #23 ouverte, draft, non fusionnée.
- Aucun changement de `main`, aucun déploiement, aucune configuration Cloudflare ou production.
- Aucun changement Supabase/Auth/RLS/schéma/abonnement/paiement.
- Les blocages de gouvernance du dépôt public (293 PDF sans droits confirmés et sauvegarde intégrale du manuel) persistent.

## Suite

Préparer une checklist explicite de configuration des variables pour environnements preview/production, avec contrôle du domaine d’assets et des effets d’un champ absent. La checklist sera documentaire; les paramètres réels, le déploiement et l’E2E restent hors périmètre sans autorisation.
