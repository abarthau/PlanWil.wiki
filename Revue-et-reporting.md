**Revue**, dans la liste de gauche, sert à préparer un point d'avancement. Vous passez sur chaque jalon et chaque activité de premier niveau, vous mettez à jour les dates et le commentaire, puis PlanWil en tire un reporting.

![Passer en revue, puis sortir le reporting](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/revue.gif)

## Passer en revue

Projet par projet, les jalons viennent d'abord, puis les activités de premier niveau. Les sous-activités n'y figurent pas.

1. En haut de la page, cochez un ou plusieurs projets, ou gardez **Tous les projets**. Cocher un projet coche aussi ses sous-projets ; vous pouvez ensuite en retirer.
2. Modifiez les dates et l'avancement si besoin. Pour un jalon : la date, la probabilité et la case **Atteint**.
3. Écrivez le **Commentaire d'avancement** : ce qui est fait, ce qui bloque, la suite.
4. Cliquez sur **Valider et suivant**, ou Ctrl + Entrée.

![La revue d'une activité](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/revue.png)

- Une coche indique ce qui a été vu aujourd'hui, par vous ou par un collègue. Elle disparaît le lendemain.
- **Valider** sans rien changer confirme que le commentaire est toujours bon. **Passer** avance sans rien marquer.
- Le commentaire de la revue précédente reste affiché sous le nouveau, avec sa date. Un seul est conservé.
- Les dates suivent les mêmes règles que dans le planning : les activités liées se décalent, et PlanWil demande votre avis si un jalon lié bouge.
- Pour une macro-activité, changer une date déplace toutes ses sous-activités. Sa durée et son avancement viennent d'elles.
- **Sans ce qui est terminé** retire les activités faites et les jalons atteints, sauf ceux que vous venez de voir.

Le commentaire se modifie aussi dans le panneau de droite du planning. Il est limité à 4 000 caractères et distinct des **Notes**, qui ne sont pas reprises dans le reporting.

## Mettre en forme le commentaire

La barre au-dessus du texte propose le gras, l'italique, le souligné, le rouge pour un point d'attention, les puces, la numérotation et le retrait. La dernière icône efface la mise en forme.

| Pour | Au clavier |
| --- | --- |
| Gras, italique, souligné | Ctrl + B, Ctrl + I, Ctrl + U |
| Commencer une liste à puces | `-` puis Espace, en début de ligne |
| Commencer une liste numérotée | `1.` puis Espace, en début de ligne |
| Changer le retrait dans une liste | Tab, Maj + Tab |
| Sortir d'une liste | Entrée sur une ligne vide |

La mise en forme est reprise dans le PDF, la copie, Excel et PowerPoint. Un texte collé depuis Word garde son gras, son italique, son souligné, son rouge et ses listes ; le reste est retiré.

## Corriger l'orthographe

Les mots inconnus sont soulignés en rouge. Cliquez dessus pour choisir une proposition, l'ignorer ou l'ajouter à votre dictionnaire. **Mots à vérifier**, sous le texte, passe de l'un à l'autre.

![Le correcteur orthographique](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/correcteur.png)

- **Aucun texte n'est envoyé.** Le dictionnaire français est dans `PlanWil.html`, et le correcteur du navigateur reste désactivé.
- Il vérifie chaque mot, pas les accords ni la grammaire : « les pièce » n'est pas signalé.
- Les noms de vos projets, activités et utilisateurs sont acceptés, comme les sigles, les références et les noms propres en cours de phrase.
- Les mots que vous ajoutez restent dans votre navigateur.
- La case **Orthographe** désactive le correcteur.

## Sortir le reporting

Cliquez sur **Reporting**, en haut de la page.

![Le reporting](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/reporting.png)

| Bouton | Résultat |
| --- | --- |
| **Copier** | Le tableau mis en forme, à coller dans un message ou un document Word |
| **Imprimer ou PDF** | Des pages A4 en paysage |
| **Excel** | Une ligne par élément, avec filtres et commentaire précédent |
| **PowerPoint** | Un tableau modifiable, sur une ou plusieurs diapositives par projet, avec votre modèle si vous en avez ajouté un |

### Personnaliser la sortie

Le bouton **Personnaliser** ouvre les réglages. L'aperçu change aussitôt.

![Personnaliser le reporting](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/reporting-reglages.png)

| Réglage | Choix |
| --- | --- |
| **Lignes** | Jalons, activités |
| **Garder** | Toutes les lignes, celles avec un commentaire, en retard, ou vues aujourd'hui |
| **Échéance** | Toutes, ou ce qui finit d'ici 2 semaines, 1 mois ou 3 mois, retards compris |
| **Ordre** | Celui du planning, par date de fin, ou par date avec les jalons mêlés aux activités |
| **Colonnes** | Dates, avancement, responsable, état, commentaire, commentaire précédent |
| **Titre** | Remplace « Reporting ». Dans PowerPoint, chaque diapositive garde le nom du projet |
| **Texte** | Petit, normal ou grand, sauf dans Excel |
| **Papier (PDF)** | A4 ou A3, paysage ou portrait |
| **En-tête** | Date du jour, nom de la personne, logo (PowerPoint) |
| **Planning joint** | Période ou début aujourd'hui, légende, liens, jalons, chemin critique, colonne des noms |
| **Ouvrir après l'export** | Excel et PowerPoint s'ouvrent juste après l'export. Voir [Où vont les fichiers](Exports-et-sauvegardes#où-vont-les-fichiers) |

- La colonne **Commentaire** prend toute la place que les autres laissent. Retirez une colonne pour l'élargir encore.
- Le nom et les dates restent sur une seule ligne. Seul un nom très long passe à la ligne, pour laisser assez de place au commentaire. En A4 portrait avec un grand texte, les dates peuvent aussi passer sur deux lignes : retirez une colonne pour l'éviter.
- Un projet sans aucune ligne retenue n'apparaît pas, son planning non plus.
- Ces réglages restent sur votre poste. **Réinitialiser** remet ceux d'origine.

### Favoris et aperçu

- **☆ Enregistrer comme favori…**, en haut du reporting, garde la configuration du moment sous un nom : réglages de **Personnaliser**, planning joint, projets choisis, case **Sans ce qui est terminé** et modèle PowerPoint. Un clic sur son nom la reprend. Les favoris restent sur votre poste.
![Aperçu avant l’export](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/reporting-apercu.png)

- **Aperçu** montre le PDF page par page, ou les diapositives PowerPoint, avant de les créer. Avec un modèle PowerPoint, son fond et ses couleurs n'apparaissent qu'à l'ouverture dans PowerPoint.
- Le bouton **PowerPoint** est grisé quand il n'y a aucune ligne à exporter, pendant la lecture du modèle PowerPoint, ou si ce modèle n'a pas pu être lu. Passez la souris dessus pour savoir pourquoi.

### Bon à savoir

- **Planning** ajoute une vue du planning avant le tableau : activités de niveau 1, plus de niveaux, toutes les activités, ou sans planning. À l'écran, à l'impression et dans PowerPoint, chaque projet a son planning, suivi aussitôt de sa synthèse (jalons, activités, commentaires). Ses sous-projets sont regroupés avec lui. Dans Excel, le planning est une feuille à part.
- **Copier** prend le tableau seul. Pour le planning, cliquez sur **Copier le planning**, puis collez l'image dessous.
- Avec plusieurs projets, **Copier son planning** et **Copier sa synthèse**, au-dessus de chacun, servent à composer un message projet par projet.
- Le reporting suit les projets choisis et la case **Sans ce qui est terminé**.
- Un commentaire qui n'a pas été revu aujourd'hui porte sa date.
- **Compléter** ouvre le premier élément sans commentaire.

Voir aussi [Jalons](Jalons) et [À faire](A-faire).
