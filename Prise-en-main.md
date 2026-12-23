Vous préférez un pas à pas ? Suivez l'[exemple complet](Exemple-complet).

![Créer des activités, les lier et réserver le moyen](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/planifier.gif)

## Créer un projet

1. Cliquez sur **+ Nouveau projet**, tapez son nom et cliquez sur **Créer le projet**.
2. Dans « Ajouter une activité », tapez un nom puis Entrée. Recommencez pour chaque activité.
3. Réglez les durées dans la colonne **Jours**.
4. Activez la colonne **Moyen** pour les activités qui occupent le moyen partagé.

![Un projet et le panneau d'une activité](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/projet.png)

Une nouvelle activité prend le même niveau que la ligne du dessus. La zone de saisie indique où elle ira ; le bouton **⇤** à sa gauche la fait remonter d'un niveau.

### Lier à la précédente

La case **liée à la précédente**, à côté de la zone de saisie, lie chaque nouvelle activité à celle du dessus. Elle est décochée au premier niveau, et cochée pour les sous-activités.

Vous l'avez oubliée ? Cochez-la après coup, sans rien taper : l'activité sélectionnée, ou la dernière, est liée à celle du dessus, et la flèche apparaît.

- Une activité dont vous avez choisi les dates ne bouge pas. Si elle commence avant la fin de la précédente, le lien reçoit un délai négatif, modifiable dans le panneau de droite.
- Une activité qui vient d'être créée, sans date choisie, se place juste après la précédente.

## Coller une liste depuis Excel

![Coller une liste depuis Excel](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/coller-excel.gif)

1. Dans Excel, copiez vos cellules, une ligne par activité.
2. Dans le projet, cliquez dans « Ajouter une activité » et faites Ctrl + V. Ou passez par **Options**, **Coller une liste depuis Excel…**.
3. Vérifiez l'aperçu, puis cliquez sur **Ajouter**.

Le nom suffit. PlanWil reconnaît aussi la durée, le début, la fin, l'avancement, les notes, le responsable et l'occupation du moyen, d'après les titres des colonnes ou leur contenu. Les dates sont lues au format français (12/01/2027).

Pour créer des sous-activités, mettez des espaces devant leur nom, décalez-les d'une colonne, ou ajoutez une colonne « Niveau ». Une liste contient 500 lignes au plus.

La liste collée reste dans PlanWil : rien ne lie ensuite le planning au fichier Excel.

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
| Le début, puis aussitôt la fin | garde le début et recalcule les jours |
| Les jours | garde le début et recalcule la fin |

Une durée de 0 crée un **jalon**, placé en fin de journée.

À la souris, glissez la barre pour la déplacer, ou son bord droit pour changer la durée. Maj + glisser entraîne aussi toutes les activités qui suivent.

## Responsable, avancement et notes

Cliquez sur une activité pour ouvrir son panneau. Vous pouvez y noter son **responsable**, régler l'**avancement** et écrire des **notes**.

Le responsable est un simple nom : PlanWil propose ceux déjà utilisés dans le planning, et le vôtre. Il apparaît dans l'infobulle de l'activité, dans la page [À faire](A-faire), qui peut n'afficher que les activités d'une personne, dans les exports Excel et CSV, et, si vous le cochez dans **Personnaliser**, dans le [reporting](Revue-et-reporting). Personne n'est prévenu : c'est une indication pour l'équipe. L'avancement du projet, affiché à côté de son nom, tient compte de la durée de chaque activité.

![Le panneau d'une activité : responsable, et configuration imposée par le projet](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/responsable.png)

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

Pour voir la liste ou retirer une proposition : cliquez sur l'état du planning, tout en bas à gauche, puis **Activités enregistrées**.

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
