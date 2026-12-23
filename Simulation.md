Une simulation est une copie du planning, visible de vous seul. Vous essayez, vous comparez, puis vous décidez.

## Faire une simulation

1. Cliquez sur **Menu**, à gauche, puis sur **Simuler**.
2. Modifiez le planning comme d'habitude. Les pointillés montrent la position actuelle des activités déplacées.
3. Cliquez sur **Comparer** pour voir l'effet sur la fin de chaque projet et sur les conflits.
4. Choisissez **Appliquer** ou **Abandonner**.

![Une simulation en cours](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/simulation.png)

En appliquant, vous changez le planning de tout le monde. PlanWil en garde d'abord une copie dans les [sauvegardes](Exports-et-sauvegardes), et Ctrl + Z annule le tout en une fois.

Pendant votre simulation, vos collègues peuvent continuer à travailler : leurs modifications sont conservées. Si vous avez changé la même valeur, PlanWil vous prévient et c'est la vôtre qui est gardée.

Une simulation n'est pas enregistrée : fermer PlanWil l'efface.

## Résoudre les conflits automatiquement

1. Dans la vue du moyen, cliquez sur **Résoudre automatiquement**.
2. Choisissez la règle : **garder l'ordre actuel**, ou **selon la priorité des projets**, que vous classez.
3. Si le moyen a des [configurations](Le-moyen-et-les-conflits#configurations), cochez au besoin **Regrouper les configurations** pour enchaîner les activités d'une même configuration.
4. Cliquez sur **Calculer une solution**.

![Comparaison avec le planning actuel](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/comparer.png)

Le résultat s'ouvre dans une simulation : rien ne change pour vos collègues tant que vous n'appliquez pas.

PlanWil respecte les liens et les indisponibilités du moyen. Il ajoute les tâches de changement de configuration nécessaires, et recalcule celles qui ne sont pas commencées. Il n'avance aucune activité et ne déplace pas celles qui sont commencées ou passées. Un conflit entre deux activités déjà commencées reste donc à régler à la main.

La solution proposée est correcte, mais pas forcément la meilleure. Essayez les deux règles et comparez.
