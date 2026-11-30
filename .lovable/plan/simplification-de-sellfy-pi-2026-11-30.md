# Simplification de Sellfy.pi

## À conserver
- L’authentification Pi et les profils/rôles associés.
- Le catalogue d’offres, une fiche par offre avec le bouton « S’abonner », Mes abonnements (statut et date d’expiration) et l’espace vendeur de création/gestion.
- Les paiements Pi manuels des abonnements, validés par le serveur.

## À retirer
- Les pages, routes, liens et fonctions marketplace, achats ponctuels, commissions/retraits, récompenses, niveaux, badges, missions, fraude et MCP.
- Les 25 tables hors abonnement et leurs types dédiés, avec suppression définitive des données. Garder `profiles`, `user_roles`, `subscription_plans`, `subscriptions` et `subscription_payments`.

## Détails techniques
- Remplacer le paiement générique de produit par un flux d’abonnement qui vérifie le plan et le paiement Pi côté serveur avant d’activer ou prolonger l’abonnement.
- Retirer les écritures client directes qui permettraient de créer ou prolonger un abonnement sans confirmation de paiement; conserver uniquement les actions de gestion autorisées.
- Simplifier l’accueil et la navigation; supprimer les fichiers dédiés aux services retirés et l’intégration MCP.
- Actualiser les types générés et les métadonnées du site, puis lancer les tests et vérifier la compilation et l’aperçu.

## Vérification
- Tests unitaires et compilation; contrôle des routes, du menu et des imports.
- Ne pas déclarer un paiement Pi réel vérifié sans effectuer un paiement authentique dans Pi Browser.