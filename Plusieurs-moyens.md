Chaque moyen a son propre planning, dans son propre dossier. Cette page explique comment mettre en commun ce qui leur est commun : une fermeture annuelle, le logo, la semaine de travail…

## Voir tous les moyens

![Tous les moyens sur un seul écran](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/tous-les-moyens.gif)

**Tous les moyens**, dans le **Menu** à gauche ou sur la page d'accueil, affiche l'occupation de chaque moyen sur la même échelle de temps. Pour chacun, vous voyez :

- son taux d'occupation sur la période, et ses conflits à venir ;
- le premier créneau libre pour la durée que vous indiquez en haut.

Cliquez sur un nom pour ouvrir son planning. La liste contient les plannings déjà ouverts sur votre poste ; **Ajouter un dossier…** en ajoute un autre. Le navigateur peut demander l'autorisation de lire chaque dossier. Ces plannings sont seulement lus, et relus chaque minute.

## Noter une fermeture sur plusieurs moyens

![Appliquer une fermeture à d'autres moyens](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/commun-appliquer.png)

1. Ouvrez le planning d'un des moyens et affichez la vue du moyen.
2. Sous **Indisponibilités**, ajoutez la période : motif, début et fin.
3. Cliquez sur **Appliquer à d'autres moyens…**.
4. À gauche, cochez la fermeture. Laissez décoché ce qui est propre à ce moyen, comme un étalonnage.
5. À droite, cochez les plannings à mettre à jour. Le navigateur demande l'autorisation de modifier chaque dossier : acceptez.
6. Vérifiez ce qui change sous chaque planning, et les conflits que cela crée, puis cliquez sur **Appliquer**.

La liste contient les plannings déjà ouverts sur votre poste. Pour un autre, cliquez sur **Ajouter un dossier…**.

## Quand une date change

Modifiez la période dans le planning où vous l'avez saisie, puis cliquez de nouveau sur **Appliquer à d'autres moyens…**. Vos choix précédents sont déjà cochés, et la période est mise à jour, sans doublon.

Si vous l'avez supprimée, cochez **Retirer aussi les arrêts supprimés** pour la retirer des autres plannings.

**La copie n'est pas permanente** : tant que vous n'appliquez pas de nouveau, les autres plannings ne changent pas. Choisissez donc un planning de référence, où vous saisissez toujours les fermetures communes.

## Reprendre depuis un autre planning

![Reprendre les éléments d'un autre planning](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/commun-reprendre.png)

**Reprendre d'un autre moyen…** fait l'inverse : vous choisissez un planning, puis ce que vous copiez dans celui qui est ouvert. Le planning copié est seulement lu. Ctrl + Z annule la reprise.

C'est aussi le moyen le plus rapide de préparer un nouveau planning : le bouton est proposé quand le planning est vide.

## Ce qui se copie

Ces choix se trouvent aussi dans **Réglages**, onglet **Autres moyens**.

| Élément | Effet dans l'autre planning |
| --- | --- |
| Périodes d'arrêt à venir | Ajoutées, ou mises à jour si elles ont déjà été transmises |
| Logo | Remplacé |
| Semaine de travail | Jours travaillés et jours fériés remplacés ; les dates des activités sont recalculées |
| Modèles | Ajoutés ; un modèle du même nom est remplacé |
| Activités enregistrées | Celles qui manquent sont ajoutées |

Les projets, les activités, le nom et la photo du moyen ne sont jamais copiés, ni ses [configurations](Le-moyen-et-les-conflits#configurations) et leurs temps de changement : ils sont propres à chaque moyen.

## Et l'affichage ?

Il n'y a rien à copier : l'apparence, les liens, les jours affichés, la vue d'ouverture et les choix d'export suivent votre poste. Ils sont les mêmes quel que soit le planning ouvert. Vos collègues gardent les leurs.

## En cas d'erreur

Avant de modifier un autre planning, PlanWil en fait une copie, nommée `planning-avant-reprise-…`, dans son dossier `sauvegardes`. Voir [Exports et sauvegardes](Exports-et-sauvegardes). Le journal de chaque planning indique qui a fait la copie, et depuis quel moyen.

## Exporter plusieurs moyens ensemble

Depuis la page d'accueil. Voir [Exports et sauvegardes](Exports-et-sauvegardes).
