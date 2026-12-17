Un jalon est une activité de durée 0 : une date à tenir, sans travail. PlanWil en distingue deux types.

| Type | Losange | Exemples |
| --- | --- | --- |
| **Entrée** : ce que le projet reçoit | Vide | Livraison de matériel, réception de plans |
| **Sortie** : ce que le projet livre | Plein | Expédition, revue ou passage de phase, rapport remis |

## Choisir le type

Cliquez sur le jalon : le panneau de droite propose **Entrée** ou **Sortie**. Vous pouvez aussi le changer dans la vue **Jalons**.

Tant que vous n'avez pas choisi, PlanWil le déduit : un jalon qui ne vient après aucune activité est une entrée, les autres sont des sorties. Vérifiez donc les livraisons liées à une autre activité.

## Choisir le symbole

![Le choix du symbole](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/jalons-symboles.png)

Cliquez sur le symbole du jalon, dans le tableau des jalons ou dans le panneau de droite.

- **Formes** : vingt dessins, du losange au camion. Ils sont vides pour une entrée et pleins pour une sortie.
- **Emojis** : une sélection toute prête.
- **Le vôtre** : tapez ou collez un emoji, ou une ou deux lettres ou chiffres, par exemple « G2 » pour une gate. Windows + ; ouvre la liste des emojis de Windows.

**Utiliser pour tous les jalons d'entrée** (ou de sortie) donne le même symbole à tous ceux du planning. Les symboles sont communs à tous les utilisateurs et repris dans les exports. Un emoji garde ses couleurs et ne montre pas s'il s'agit d'une entrée ou d'une sortie.

## Déplacer un jalon lié à d'autres activités

![La question posée avant de décaler](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/jalons-impact.png)

Si un jalon bouge et que des activités liées devraient être décalées, PlanWil montre lesquelles et demande quoi faire :

- **Décaler les activités** : le reste du planning suit.
- **Je m'en occupe** : seul le jalon bouge, les autres activités gardent leurs dates.
- **Annuler** : rien ne change.

La question vient aussi quand c'est une autre activité qui déplace le jalon. Dans ce cas, **Je m'en occupe** arrête le décalage au jalon.

Avec **Je m'en occupe**, les liens qui ne sont plus respectés sont dessinés en pointillés orange et ne déplacent plus rien. **Liens à régler**, en bas de l'écran, les montre un par un. Pour régler un lien : déplacez l'activité, changez le délai, ou cliquez sur **décalez-la maintenant**. Dès que les dates conviennent, il redevient normal.

## La synthèse

Cliquez sur **Jalons**, dans la liste de gauche.

![La synthèse des jalons](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/jalons.png)

Un tableau réunit tous les jalons, projet par projet, avec leur date, leur type et leur état. **Par date** les range plutôt mois par mois. **Afficher la frise** ajoute un schéma au-dessus : une ligne par projet.

Pour un seul projet : menu **Options** du projet, puis **Voir ses jalons**.

- **Filtrer** : par type, par état (à venir, en retard, atteint) et par projet. Choisir un projet inclut ses sous-projets.
- **Ajouter** : nom, type, projet et date, puis **Ajouter**. Le jalon est créé sans lien avec les autres activités.
- **Modifier** : la date et le type se changent dans la liste. Si la date est un jour non travaillé, PlanWil prend le jour ouvré suivant.
- **Atteint** : cochez la case quand c'est fait. Un jalon passé et non coché est « en retard ».
- **Ouvrir** : cliquez sur un nom ou un losange pour voir le jalon dans son projet.
- **Exporter (Excel)** : la liste affichée, avec les notes.

## Afficher ou masquer les jalons

Dans la vue d'un projet ou de tous les projets, cliquez sur **Jalons** (un losange si l'écran est étroit), à gauche d'**Exporter**, puis cochez **D'entrée** et **De sortie**. Le bouton prend un contour de couleur quand des jalons sont masqués.

Masquer ne supprime rien : les liens continuent d'agir, et la synthèse montre toujours tous les jalons. Ce choix ne change que votre écran.

Dans la fenêtre **Exporter**, la case **Jalons** décide s'ils figurent sur l'export.
