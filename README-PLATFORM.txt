LIMO VIP SERVICE — PLATFORM STARTER

Contenu : site client existant + /admin (interface Admin V8) + /partner (première maquette du portail partenaire).
Les liens Espace partenaire et Administration sont ajoutés au footer des pages publiques.

IMPORTANT : les interfaces Admin V8 et Partner sont encore des prototypes front-end. La connexion Admin V8 est explicitement une démonstration navigateur et la connexion Partenaire est également simulée. Aucune authentification réelle, base de données, synchronisation de réservations, upload sécurisé, signature électronique ou paiement n’est activé. Ne pas utiliser pour des données réelles ni publier comme plateforme sécurisée avant intégration backend.

Décisions fonctionnelles intégrées dans la conception : partenaires particuliers et sociétés acceptés ; commission ou mise à disposition ; LIMO VIP SERVICE fournit les chauffeurs ; le partenaire fournit le véhicule ; validation complète par Admin des documents et du véhicule avant activation ; prix final client fixé par Admin avec négociation du montant partenaire.

Déploiement statique : publier le contenu de ce dossier à la racine du site. Le fichier _redirects fournit les routes propres /admin et /partner pour Netlify. Sur Render ou un autre hébergeur, configurer les rewrites équivalents si nécessaire.
