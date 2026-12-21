C50 TRACKER V7 - INSTALLATION DEPUIS UN IPHONE

IMPORTANT : ne pas ouvrir index.html depuis Fichiers. Publier les 3 fichiers sur HTTPS.

1. Sur github.com, cree un compte si necessaire.
2. Cree un nouveau depot PUBLIC, par exemple c50-tracker.
3. Dans le depot, Add file > Upload files.
4. Envoie index.html, manifest.webmanifest et sw.js (pas le ZIP).
5. Clique Commit changes.
6. Settings > Pages > Build and deployment > Source: Deploy from a branch.
7. Choisis main et /(root), puis Save.
8. Ouvre l'adresse Pages indiquee dans Settings > Pages depuis Safari sur iPhone.
9. Partager > Sur l'ecran d'accueil > Ouvrir comme app web > Ajouter.

IMPORTANT : le code du depot public est visible de tous, mais les donnees des cibles restent en principe stockees localement dans le navigateur/app sur l'iPhone. Pas de synchronisation automatique entre appareils. Sauvegarde regulierement via Historique > Exporter toutes les donnees JSON.

TEST : ajouter une arme, enregistrer une cible avec au moins un impact, consulter Historique, fermer et rouvrir la web app. Verifier que l'arme et la cible sont toujours presentes.

LIMITES : detection automatique experimentale, score indicatif. Les donnees en local peuvent etre perdues si les donnees du site sont effacees.
