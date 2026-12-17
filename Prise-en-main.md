Vous préférez un pas à pas ? Suivez l'[exemple complet](Exemple-complet).

## Créer un projet

1. Cliquez sur **+ Nouveau projet**, tapez son nom et cliquez sur **Créer le projet**.
2. Dans « Ajouter une activité », tapez un nom puis Entrée. Recommencez pour chaque activité.
3. Réglez les durées dans la colonne **Jours**.
4. Activez la colonne **Moyen** pour les activités qui occupent le moyen partagé.

![Un projet et le panneau d'une activité](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/projet.png)

Avec l'option **liée à la précédente**, chaque nouvelle activité commence après la dernière.

## Partir d'un modèle

![Choix d'un modèle](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/nouveau-projet.png)

Dans la fenêtre **Nouveau projet**, choisissez un modèle et la date de début : toutes les activités sont créées avec leurs durées et leurs liens.

Pour créer vos propres modèles, ouvrez un projet et choisissez **Enregistrer comme modèle** dans le menu **Options**, à droite de son nom. Vos modèles sont proposés à tous les utilisateurs du planning. Enregistrer de nouveau un projet du même nom met le modèle à jour.

## Dates et durées

Les durées sont en jours ouvrés entiers. Les week-ends et les jours fériés français sont sautés ; cela se change dans les [Réglages](Les-reglages).

| Vous modifiez | PlanWil |
| --- | --- |
| Le début | déplace l'activité, sa durée ne change pas |
| La fin | déplace l'activité pour qu'elle finisse ce jour-là, sa durée ne change pas |
| Les jours | garde le début et recalcule la fin |

Une durée de 0 crée un **jalon**, placé en fin de journée.

À la souris, glissez la barre pour la déplacer, ou son bord droit pour changer la durée. Maj + glisser entraîne aussi toutes les activités qui suivent.

## Avancement et notes

Cliquez sur une activité pour ouvrir son panneau. Vous pouvez y régler l'**avancement** et écrire des **notes**. L'avancement du projet, affiché à côté de son nom, tient compte de la durée de chaque activité.

Une activité commencée n'est plus déplacée par la résolution automatique des conflits.

## Liens entre activités

Pour lier deux activités, glissez le rond à droite d'une barre jusqu'à une autre barre, ou passez par **Vient après** dans le panneau de droite. Vous pouvez y choisir :

- **quand elle est finie** : l'activité commence après la fin de la précédente ;
- **dès qu'elle commence** : les deux peuvent avancer en même temps ;
- un **délai** en jours ouvrés.

Quand une activité recule, celles qui en dépendent sont repoussées si nécessaire. Quand elle avance, les suivantes ne bougent pas. Pour supprimer les trous, ouvrez le menu **Options** du projet et choisissez **Resserrer les activités liées**.

### Lier deux projets

Une activité peut attendre une activité d'un autre projet. Deux façons de faire :

- affichez les deux projets (voir [Les vues](Les-vues)) et glissez le rond d'une barre à l'autre ;
- ou ouvrez l'activité et utilisez **Ajouter un lien** : la liste est rangée par projet.

![Un lien entre deux projets](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/liens-projets.png)

Un retard dans le premier projet repousse alors le second. Le chemin critique, la simulation et la résolution automatique des conflits en tiennent compte.

Quand l'autre projet n'est pas affiché, un petit carré à sa couleur signale le lien : à gauche de la barre, ce qu'elle attend ; à droite, ce qui l'attend. Cliquez dessus pour voir les deux projets.

![Le repère d'un lien vers un projet non affiché](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/lien-repere.png)

## Reprendre une activité déjà saisie

![Propositions à la saisie](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/base-activites.png)

PlanWil garde en mémoire toutes les activités du planning, même supprimées. Tapez quelques lettres : il propose celles qui correspondent, avec leur durée, l'occupation du moyen et leurs notes. Cliquez dessus, ou faites ↓ puis Entrée.

Pour voir la liste ou retirer une proposition : menu en bas à gauche, **Activités enregistrées**.

## Modèles d'activité et de macro-activité

Pour réutiliser une étape qui revient souvent, avec toutes ses sous-activités :

1. Cliquez sur l'activité ou la macro-activité.
2. Dans le panneau de droite, cliquez sur **Enregistrer comme modèle**.

Le modèle garde les durées, l'occupation du moyen, les notes et les liens entre sous-activités. Il ne garde ni les dates, ni l'avancement, ni les liens vers le reste du projet.

![Choisir un modèle d'activité](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/modeles-activite.png)

Pour l'ajouter à un projet, cliquez sur **Modèles**, sous la liste des activités, ou tapez son nom dans la case de saisie.

Les modèles sont communs à tous les utilisateurs du planning. Enregistrer de nouveau sous le même nom met le modèle à jour. Les projets où il a déjà servi ne changent pas.

## Photo et couleur

Cliquez sur la vignette à gauche du nom d'un projet pour choisir sa photo ou sa couleur. Le moyen peut aussi avoir une photo.
