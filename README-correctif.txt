Correctif C50 Tracker V10.2

Cause de l'erreur : la variable h n'etait pas declaree dans l'affichage Historique. Le probleme pouvait apparaître juste apres la sauvegarde alors que la transaction IndexedDB avait deja reussi.

1. Depuis l'application actuelle, exporter une sauvegarde JSON avant mise a jour.
2. Sur GitHub lfr71/C50-tracker, remplacer index.html et sw.js par ceux du ZIP.
3. Commit changes sur main, attendre GitHub Pages, puis fermer et rouvrir l'application de l'ecran d'accueil.
4. Verifier V10.2. Consulter Historique AVANT de retenter la sauvegarde : la cible peut deja avoir ete enregistree.
5. Faire une modification d'une cible existante et verifier qu'aucun doublon n'est cree.

L'icone est conservee. La base IndexedDB conserve le meme nom et schema. Ne pas supprimer l'application sans sauvegarde.
