Un jalon est une activité de durée 0 : une date à tenir, sans travail. PlanWil en distingue deux types.

| Type | Losange | Exemples |
| --- | --- | --- |
| **Entrée** : ce que le projet reçoit | Vide | Livraison de matériel, réception de plans |
| **Sortie** : ce que le projet livre | Plein | Expédition, revue ou passage de phase, rapport remis |

## Choisir le type

Cliquez sur le jalon : le panneau de droite propose **Entrée** ou **Sortie**. Vous pouvez aussi le changer dans le tableau des jalons.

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

## Gérer les jalons

Cliquez sur **Jalons**, en haut de l'écran (un losange si l'écran est étroit), puis sur **Gérer les jalons…**. **Fermer** revient au planning.

![La synthèse des jalons](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/jalons.png)

Un tableau réunit tous les jalons, projet par projet, avec leur date, leur type, leur probabilité, leur état et une note. **Par date** les range plutôt mois par mois. **Afficher la frise** ajoute un schéma au-dessus : une ligne par projet.

**Replier un projet** : la flèche ▾ devant son nom masque ses jalons. Sa ligne indique alors leur nombre, le prochain et ceux en retard. **Tout replier** et **Tout déplier** agissent sur tous les projets affichés ; un sous-projet se replie séparément. Ce choix est gardé sur votre poste et ne change ni la frise, ni l'export.

Pour un seul projet : menu **Options** du projet, puis **Voir ses jalons**.

- **Filtrer** : par type, par état (à venir, en retard, atteint) et par projet. Choisir un projet inclut ses sous-projets.
- **Ajouter** : en haut, indiquez le nom, le type, le projet, la date, et si vous voulez une probabilité et une note. Le jalon est créé sans lien avec les autres activités.
- **Modifier** : tout se change dans le tableau, directement : symbole, nom, date, type, probabilité et note. Pour changer de projet, passez en **Par date** et utilisez la colonne **Projet**. Si la date est un jour non travaillé, PlanWil prend le jour ouvré suivant.
- **Supprimer** : la croix au bout de la ligne. Ctrl + Z annule.
- **Atteint** : cochez la case quand c'est fait. Un jalon passé et non coché est « en retard ».
- **Ouvrir** : la flèche ↗ au bout de la ligne montre le jalon dans son projet.
- **Exporter (Excel)** : la liste affichée, avec les probabilités et les notes.

## Probabilité

Elle indique vos chances de tenir la date, de 0 à 100 %. Un tiret signifie qu'elle n'est pas renseignée.

- Sous 50 %, elle s'affiche en rouge ; de 50 à 79 %, en orange ; au-dessus, en vert.
- Elle figure dans le tableau, le panneau de droite du jalon, l'info-bulle, la page [À faire](A-faire) et l'export Excel des jalons.
- C'est une indication : elle ne déplace rien et ne change pas les calculs.

## Note

Cliquez dans la colonne **Note** et tapez votre texte ; la case s'agrandit si besoin. C'est la même note que dans le panneau de droite du jalon.

## Afficher ou masquer les jalons

Cliquez sur **Jalons**, en haut de l'écran, puis cochez **D'entrée** et **De sortie**. Le bouton prend un contour de couleur quand des jalons sont masqués.

Masquer ne supprime rien : les liens continuent d'agir, et le tableau des jalons les montre toujours tous. Ce choix ne change que votre écran.

Dans la fenêtre **Exporter**, la case **Jalons** décide s'ils figurent sur l'export.
