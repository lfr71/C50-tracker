C50 Tracker V11 - Mise a jour GitHub Pages

1. Depuis l'application actuelle : Historique > Exporter JSON avant mise a jour.
2. Sur github.com/lfr71/C50-tracker remplacer index.html et sw.js par ceux du ZIP.
3. Commit changes sur main, attendre GitHub Pages, puis fermer et rouvrir l'application de l'ecran d'accueil. Verifier V11.
4. Tester Historique > Consulter, Modifier, Supprimer ; tester Armes > Modifier ; tester Progression > arme, distance, critere.

La base IndexedDB conserve le nom c50-tracker-v4 et ses cles. Les anciennes analyses utilisent savedAt comme date de creation ; updatedAt est utilise s'il existe. Les anciennes donnees sans date de modification distincte ne sont pas inventees. La modification d'une arme met a jour les champs descriptifs des analyses rattachees, mais ne modifie pas les calibres deja attribues individuellement aux impacts.

Les graphiques sont calcules sur les analyses existantes, sans valeurs fictives. Une cible = un point. La progression doit etre interpretee a distance et conditions comparables. Detection automatique toujours experimentale.
