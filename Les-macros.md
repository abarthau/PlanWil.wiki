Une macro-activité regroupe des sous-activités, que vous pouvez replier pour alléger l'affichage. Une sous-activité peut en contenir d'autres, sur **cinq niveaux** au plus.

![Cinq niveaux d'activités](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/niveaux.png)

Chaque niveau a sa teinte, de plus en plus marquée en descendant, dans toutes les apparences et dans les exports.

## Créer une macro-activité

Survolez une activité. Des boutons apparaissent :

- **+** lui ajoute une sous-activité. La première reprend ses dates, sa durée et son occupation du moyen.
- **⇥** la range dans l'activité du dessus.
- **⇤** la remonte d'un niveau.

Si vous rangez une activité sous une autre, celle du dessus perd ses propres dates et sa réservation du moyen : elles viennent désormais de ses sous-activités.

Dans le panneau de droite, **Fait partie de** range l'activité où vous voulez dans le projet. Tout ce qu'elle contient la suit.

## Changer la hiérarchie de plusieurs lignes

![Plusieurs lignes sélectionnées](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/selection-multiple.png)

1. Sélectionnez les lignes : Maj + clic pour une plage, Ctrl + clic une par une.
2. Faites Alt + → pour les ranger dans l'activité du dessus, ou Alt + ← pour les remonter d'un niveau.

**Regrouper dans une nouvelle macro** crée une macro-activité autour de la sélection.

## Comment elle se comporte

- Elle va du début de sa première sous-activité à la fin de la dernière.
- La déplacer, ou changer sa date de fin, déplace tout ce qu'elle contient.
- Un lien posé sur elle vaut pour tout ce qu'elle contient.
- Repliée, sa barre montre encore quand le moyen est occupé, et passe en rouge en cas de conflit.

![Une macro-activité repliée](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/macro-repliee.png)

**Dégrouper** retire la macro-activité et remonte ses sous-activités d'un niveau. **Tout supprimer** efface l'ensemble.

Le pliage est propre à chaque poste : replier chez vous ne change rien pour vos collègues.

## Changer de projet

Sélectionnez une ou plusieurs activités, puis choisissez un projet dans **Changer de projet**, dans le panneau de droite. Elles vont à la fin de ce projet, au premier niveau, avec tout ce qu'elles contiennent. Leurs dates et leurs liens sont gardés. Ctrl + Z annule.

## Choisir le niveau affiché

En tête du tableau, à côté de « Activité », un bouton par niveau :

| Bouton | Tous les projets | Un projet |
| --- | --- | --- |
| **1** | Les projets seulement | Le premier niveau d'activités |
| **2**, **3**… | Un niveau de plus à chaque fois | Un niveau de plus à chaque fois |
| **Tous** | Tout est déplié | Tout est déplié |

Il y a autant de boutons que de niveaux dans le planning. Un sous-projet compte pour un niveau. Dans la vue du moyen : **1** pour les macro-activités, **Tous** pour leur détail.

## Sous-projets

![Un projet et ses sous-projets](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/sous-projets.png)

Pour découper un gros projet, créez des sous-projets : chacun a ses activités, sa couleur, sa photo et son menu **Options**.

- **Créer** : menu **Options** du projet, **Ajouter un sous-projet…**.
- **Ranger un projet existant** : dans ses options, choisissez le projet dans **Sous-projet de**. « Aucun » en refait un projet à part.
- **Voir l'ensemble** : ouvrez le projet principal. Sa barre, ses dates et son avancement couvrent ses sous-projets. La déplacer les déplace aussi.

À savoir :

- Il n'y a qu'un niveau de sous-projets. Un projet qui en contient ne peut pas devenir lui-même un sous-projet.
- Pour le moyen, un sous-projet est un projet comme un autre : si deux sous-projets l'occupent le même jour, il y a conflit.
- Dupliquer ou supprimer un projet le fait aussi pour ses sous-projets. Ctrl + Z annule.
- Un modèle de projet ne garde pas les sous-projets.

## Jalons

Une activité de durée 0 est un jalon. Son nom est précédé d'un losange et prend une couleur à part. Voir [Jalons](Jalons).
