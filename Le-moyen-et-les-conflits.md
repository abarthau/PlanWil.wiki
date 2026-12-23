![Conflits, ordre de passage et indisponibilités](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/conflits.png)

## Macro-activités et détail

La vue du moyen réunit les sous-activités sous le nom de leur macro-activité. Une activité sans macro-activité garde son propre nom.

Tous les noms restent lisibles en entier sous la bande noire : si la place manque, un projet occupe plusieurs lignes. Dans la bande elle-même, un nom peut être raccourci quand plusieurs projets se chevauchent.

Pour voir le détail, cliquez sur la barre d'une macro-activité, ici ou dans la bande noire. Ses sous-activités apparaissent dessous, en clair quand elles n'occupent pas le moyen. Un second clic les masque. Quand il y a plusieurs niveaux, la flèche devant chaque ligne ouvre le suivant. La flèche devant un projet ouvre ou ferme toutes ses macro-activités.

![Le détail d'une macro-activité](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/detail-moyen.png)

Les conflits et l'ordre de passage suivent la même règle. Cliquer sur un conflit ouvre directement l'activité concernée.

Glisser la barre d'une macro-activité déplace toutes ses sous-activités. Des pointillés entre deux blocs signalent des jours où elle n'occupe pas le moyen.

## Quand y a-t-il conflit ?

- Deux projets **différents**, sous-projets compris, occupent le moyen le même jour ouvré.
- Une activité occupe le moyen pendant une période où il est indisponible.
- Le moyen passe d'une [configuration](#configurations) à une autre sans tâche de changement entre les deux.

Deux activités d'un même projet en parallèle ne comptent pas comme un conflit.

Le nombre de conflits s'affiche dans une pastille rouge, à côté du moyen et de chaque projet concerné.

## Résoudre un conflit

![Résoudre les conflits dans une simulation](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/conflits.gif)

Dans la vue du moyen, chaque conflit propose de décaler l'un ou l'autre projet au prochain créneau où l'activité tient sans gêner personne. La date est indiquée sur le bouton. Le même choix se trouve dans le panneau d'une activité en conflit.

Décaler une activité repousse celles qui en dépendent : vérifiez qu'aucun nouveau conflit n'apparaît.

Pour régler tous les conflits d'un coup, voir [Simulation](Simulation).

## Voir seulement les activités en conflit

Cliquez sur **Conflits**, dans la liste de gauche. Cette ligne n'apparaît que s'il y a des conflits.

![La vue des conflits](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/vue-conflits.png)

- Les activités en conflit sont en couleurs vives, entourées de rouge.
- Leur contexte est estompé : leurs macro-activités, et les activités directement liées, avant ou après, même dans un autre projet.
- En bas, la liste des conflits avec les mêmes boutons que dans la vue du moyen.
- Vous pouvez déplacer les barres et modifier les dates comme ailleurs.
- Une activité sortie de conflit porte la mention **réglé** et reste affichée, pour que vous gardiez le fil. **Retirer les activités réglées**, en haut, les enlève.

Les projets et macro-activités repliés dans cette vue ne changent rien aux autres. Un export lancé d'ici propose tous les projets.

## Ignorer une indisponibilité

Une activité peut parfois avoir lieu pendant une période où le moyen est indisponible. Cliquez sur **Ignorer**, dans la liste des conflits, ou sur **Ignorer ce conflit** dans le panneau de l'activité.

- L'activité garde ses dates et le conflit n'est plus compté, pour tous les utilisateurs.
- Si plusieurs activités croisent la même période, **Ignorer pour les…** les traite ensemble.
- Les conflits ignorés restent listés sous **Ignorés**, avec un bouton **Ne plus ignorer**.
- La résolution automatique laisse l'activité pendant cette période.
- **Si les dates de l'indisponibilité changent, le conflit est de nouveau signalé** : la situation est à revoir.

Seul un conflit avec une indisponibilité peut être ignoré. Pour deux projets qui se gênent, déplacez l'une des activités, ou cochez **Réservation à confirmer**.

## Trouver un créneau

![Trouver un créneau et placer une activité](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/creneau.gif)

1. Dans la vue du moyen, cliquez sur **Trouver un créneau…**.
2. Indiquez la durée, et la date à partir de laquelle chercher.
3. PlanWil liste les premières périodes où le moyen est libre assez longtemps. Cliquez sur **Placer ici** pour y créer l'activité.

Pour une activité qui existe déjà, le même bouton se trouve dans son panneau de droite. Elle est alors déplacée, dans la limite de ses liens, et les activités qui en dépendent suivent si nécessaire.

## Réserver sans être sûr

Cochez **Réservation à confirmer** dans le panneau d'une activité qui occupe le moyen.

- Elle s'affiche en pointillés, dans toutes les vues et les exports.
- Elle ne crée pas de conflit et ne compte pas dans le taux d'occupation.
- Si elle en croise une autre, le croisement figure sous **À confirmer**, dans la vue du moyen, avec un bouton **Confirmer**.
- La résolution automatique l'ignore.
- La recherche de créneau l'évite, sauf si vous cochez **Ignorer les réservations à confirmer**.

Décochez la case quand c'est confirmé : les conflits éventuels apparaissent alors.

## Ordre de passage

La liste donne les réservations à venir, dans l'ordre, avec les périodes libres entre elles.

## Taux d'occupation

La dernière ligne de la vue donne la part des jours ouvrés où le moyen est utilisé. Voir [Analyses](Analyses).

## Indisponibilités

Notez ici les périodes où le moyen ne peut pas servir : maintenance, étalonnage, fermeture. Elles apparaissent en rayures grises, sur la bande du moyen et derrière les activités, dans toutes les vues et les exports, et sont évitées quand PlanWil cherche un créneau libre.

Pour une fermeture qui concerne plusieurs moyens, saisissez-la une fois puis cliquez sur **Appliquer à d'autres moyens…**. Voir [Plusieurs moyens](Plusieurs-moyens).

## Configurations

Une salle peut être en configuration réunion, formation ou réception ; une machine, équipée d'un outillage ou d'un autre. Passer de l'une à l'autre est une tâche en soi, qui occupe le moyen. PlanWil la demande, la propose en modèle, et l'aide à la planification peut regrouper les activités pour changer moins souvent.

![La bande des configurations, un conflit faute de tâche de changement, puis le regroupement des configurations](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/configurations.gif)

### Les déclarer

Dans la vue du moyen, sous **Indisponibilités**, cliquez sur **Ajouter une configuration** et nommez-la. Le tableau **Temps de changement** donne, en jours ouvrés, la durée de la tâche de changement de la configuration de la ligne à celle de la colonne. Les deux sens peuvent différer. 0 : le changement se fait dans la journée, sans tâche.

![Configurations et temps de changement](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/configurations.png)

### Les demander

Dans le panneau d'une activité qui occupe le moyen, choisissez sa **Configuration**. Pour une macro-activité, le choix vaut pour toutes ses activités qui occupent le moyen. **Indifférente** : l'activité n'impose rien.

**Pour tout un projet** : bouton **Options** du projet, **Configuration du moyen**. Toutes ses activités qui occupent le moyen prennent cette configuration, ses sous-projets aussi, et les nouvelles activités la prennent d'elles-mêmes. Dans leur panneau, la configuration est alors grisée, avec la mention « imposée par le projet ». Choisir **Au choix, activité par activité** rend la main : chaque activité garde sa configuration, que vous pouvez de nouveau changer.

![Le menu Options d'un projet, avec la configuration du moyen](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/configuration-projet.png)

Une bande colorée sous la frise du moyen, dans sa vue comme dans celle d'un projet ou des conflits, montre dans quelle configuration il se trouve, jour après jour. Il reste dans une configuration jusqu'à la suivante ; les tâches de changement sont rayées. L'**Ordre de passage** indique aussi la configuration de chaque activité.

![La bande des configurations sous la frise du moyen, dans la vue d'un projet](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/configurations-bande.png)

### Les tâches de changement

Chaque passage d'une configuration à une autre demande une **tâche de changement**, sauf si le temps de changement vaut 0. Elle occupe le moyen, comme une activité.

- **Ajouter** : bouton **Modèles**, sous les activités d'un projet, rubrique **Changements de configuration**. Chaque modèle a la durée du tableau et se tient à jour avec lui.
- **Modifier** : dans son panneau, **Changement de configuration** indique de quelle configuration elle part et vers laquelle elle va.
- Sans tâche de changement entre deux configurations, PlanWil signale un **conflit**, dans la liste des conflits et dans la page **Conflits**. Le bouton **Ajouter la tâche de changement** la place juste après la configuration précédente, dans le projet de l'activité suivante, et repousse celle-ci s'il le faut.
- Il y a aussi conflit si la tâche part d'une autre configuration que celle du moyen, ou si deux configurations tombent le même jour.

### Changer moins souvent

Sous le tableau, PlanWil compte les changements à venir. **Regrouper les configurations…** ouvre l'aide à la planification avec la case **Regrouper les configurations** cochée. Elle est aussi proposée dans **Résoudre automatiquement…**.

![Regrouper les configurations](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/configurations-regrouper.png)

PlanWil enchaîne alors les activités d'une même configuration, par exemple toutes les formations, avant de passer à la suivante. **Regrouper ce qui est prévu à moins de N jours ouvrés d'écart** règle jusqu'où il va chercher : plus N est grand, moins il y a de changements, mais plus certains projets reculent.

Il place lui-même les tâches de changement nécessaires, et recalcule celles qui ne sont pas encore commencées. Comme pour les conflits, il n'avance aucune activité et ne touche pas à celles commencées ou passées. Le résultat s'ouvre dans une [simulation](Simulation) : la comparaison montre le nombre de changements avant et après, et la nouvelle date de fin de chaque projet. Vous appliquez, ou vous abandonnez.

### À savoir

- Les durées se comptent en jours ouvrés entiers : PlanWil planifie à la journée.
- Une réservation à confirmer n'est pas prise en compte pour les configurations.
- Supprimer une configuration la retire des activités et des projets qui la demandaient.
- Les tâches de changement ne prennent pas la configuration du projet : elles gardent leur passage de l'une à l'autre.

## Plusieurs moyens

Un planning gère un seul moyen. Pour un autre moyen, choisissez un autre dossier : PlanWil garde les deux dans les plannings récents. Voir [Plusieurs moyens](Plusieurs-moyens).
