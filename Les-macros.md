Une macro-activité regroupe des sous-activités, que vous pouvez replier pour alléger l'affichage.

![Une macro-activité repliée](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/macro-repliee.png)

## Créer une macro-activité

Survolez une activité. Deux boutons apparaissent :

- **+** lui ajoute une sous-activité. La première reprend ses dates, sa durée et son occupation du moyen.
- **⇥** la range dans l'activité du dessus.

Si vous rangez une activité sous une autre, celle du dessus perd ses propres dates et sa réservation du moyen : elles viennent désormais de ses sous-activités.

## Changer la hiérarchie de plusieurs lignes

![Plusieurs lignes sélectionnées](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/selection-multiple.png)

1. Sélectionnez les lignes : Maj + clic pour une plage, Ctrl + clic une par une.
2. Faites Alt + → pour les ranger dans l'activité du dessus, ou Alt + ← pour les sortir.

**Regrouper dans une nouvelle macro** crée une macro-activité autour de la sélection.

## Comment elle se comporte

- Elle va du début de sa première sous-activité à la fin de la dernière.
- La déplacer, ou changer sa date de fin, déplace toutes ses sous-activités.
- Un lien posé sur elle vaut pour toutes ses sous-activités.
- Repliée, sa barre montre encore quand le moyen est occupé, et passe en rouge en cas de conflit.
- Il y a un seul niveau : une macro-activité ne peut pas en contenir une autre.

**Dégrouper** retire la macro-activité et garde ses sous-activités. **Tout supprimer** efface l'ensemble.

Le pliage est propre à chaque poste : replier chez vous ne change rien pour vos collègues.

## Choisir le niveau affiché

En tête du tableau, à côté de « Activité » ou « Projet » :

| Bouton | Tous les projets | Un projet | Le moyen |
| --- | --- | --- | --- |
| **1** | Les projets seulement | Les activités et macro-activités | Les macro-activités |
| **2** | Avec les activités et macro-activités | | |
| **Tous** | Avec les sous-activités | Avec les sous-activités | Avec leur détail |

Les boutons n'apparaissent que s'il y a quelque chose à replier. Les flèches devant chaque ligne restent utilisables une par une.
