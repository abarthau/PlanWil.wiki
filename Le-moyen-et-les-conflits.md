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

## Plusieurs moyens

Un planning gère un seul moyen. Pour un autre moyen, choisissez un autre dossier : PlanWil garde les deux dans les plannings récents. Voir [Plusieurs moyens](Plusieurs-moyens).
