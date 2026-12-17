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
