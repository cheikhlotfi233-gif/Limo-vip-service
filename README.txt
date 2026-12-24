LIMO VIP SERVICE — ADMIN V8

CONTENU
- index.html : application d'administration V8.
- logo-lvs.png : logo original conservé.
- manifest.webmanifest + icon-192.png + icon-512.png : installation PWA.
- service-worker.js : cache des ressources principales pour un usage hors ligne après premier chargement.

NOUVEAUTÉS V7 CONSERVÉES
1. Cartes et panneaux avec relief 3D, ombres et états de survol.
2. Mode clair / mode sombre avec mémorisation du choix sur l'appareil.
3. Écran de connexion avant l'accès au tableau de bord.
4. Rubrique Accès privé et bouton de déconnexion.
5. PWA préparée pour iPhone et ordinateur.

IMPORTANT — AUTHENTIFICATION
L'écran de connexion est une barrière de démonstration côté navigateur uniquement. Toute paire e-mail/mot de passe non vide permet d'ouvrir la session locale. Le mot de passe saisi n'est ni enregistré ni envoyé. Ce mécanisme ne constitue PAS une protection réelle et ne doit pas être utilisé pour protéger des données sensibles. Avant mise en production, mettre en place un backend, une authentification serveur, des sessions sécurisées et des permissions. Ne jamais placer de secrets dans le HTML.

DONNÉES
Les chiffres, graphiques et contenus métier restent des exemples de démonstration. Les réservations du site ne sont pas encore synchronisées. Il faut connecter le formulaire public, le backend et la base de données pour recevoir les demandes en temps réel.

TEST LOCAL
Pour un aperçu rapide, ouvrir index.html dans un navigateur. Certaines fonctions PWA (service worker et installation) nécessitent un hébergement HTTPS ou localhost.

DÉPLOIEMENT
Publier le contenu complet de ce dossier sur un hébergement HTTPS (par exemple Render Static Site ou Netlify), en conservant les fichiers à la même racine.

INSTALLATION SUR IPHONE
1. Ouvrir l'URL HTTPS du site dans Safari.
2. Appuyer sur le bouton Partager.
3. Choisir « Sur l’écran d’accueil ».
4. Activer « Ouvrir comme app web » si l’option apparaît, puis appuyer sur Ajouter.

ORDINATEUR
Dans Chrome ou Edge, ouvrir le site HTTPS puis utiliser l'icône Installer dans la barre d'adresse ou le menu du navigateur.


VERSION V8 — CORRECTIONS MOBILE
- Navigation mobile : les 7 rubriques restent visibles avec des libellés courts.
- Cartes KPI : grille 2 colonnes sur iPhone.
- En-tête Performance : titre et description empilés.
- Barre de navigation positionnée au-dessus de la zone de sécurité iPhone.
- Espacement inférieur réservé pour éviter que la barre masque le contenu.
- Corrections limitées aux écrans mobiles ; le style desktop est conservé.


CORRECTIONS V8 — MOBILE
1. Affichage des sept rubriques dans la navigation iPhone avec des libellés courts.
2. Cartes KPI disposées sur deux colonnes sur mobile.
3. Titre et description Performance empilés verticalement.
4. Barre de navigation relevée au-dessus de la zone de sécurité iPhone.
5. Espace inférieur ajouté pour que la navigation ne masque pas le contenu.
6. Largeur et débordement horizontal maîtrisés sur les petits écrans.
7. Les ajustements sont limités aux écrans de 700 px et moins ; la présentation desktop reste inchangée.

TESTS EFFECTUÉS
- Vérification de la structure HTML.
- Vérification syntaxique du JavaScript intégré.
- Analyse syntaxique CSS.
- Vérification des sept libellés mobiles et du cache V8.
- La validation visuelle finale doit être effectuée dans Preview sur iPhone (375, 390 et 430 px) avant tout déploiement.
