## Exporter

Cliquez sur **Exporter**, en haut à droite. Réglez l'export à gauche : l'aperçu se met à jour. Puis choisissez le format, en bas.

![Exporter vers PowerPoint](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/export-powerpoint.gif)

![La fenêtre d'export et son aperçu](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/export.png)

| Choix | Effet |
| --- | --- |
| **Vue** | Le moyen, tous les projets, des projets au choix, ou un seul projet. Avec **Projets au choix**, cochez ceux à exporter ; cocher un projet coche ses sous-projets |
| **Détail** | Comme à l'écran, projets seulement, macro-activités, jusqu'au niveau 2, 3 ou 4 s'ils existent, ou toutes les activités |
| **Échelle** | Comme à l'écran, jours, semaines, mois, ou ajustée à la page |
| **Papier** | A4 ou A3, paysage ou portrait, pour le PDF |
| **Période** | Deux dates. Vide, elle couvre toute la durée |
| **Titre**, **Nom**, **Pied de page** | Les textes imprimés |
| **Cases à cocher** | Logo, date du jour, nom de la personne, légende, liens, jalons, chemin critique |
| **Commencer à aujourd'hui** | Place la date du jour au bord gauche du planning |
| **Colonne des noms** | Ajoute à gauche la liste des activités. Sans elle, les noms sont sur les barres ou à côté |
| **Une page par projet** | Une diapositive, une page PDF ou une feuille Excel par projet |
| **Modèle (PPT)** | Le modèle PowerPoint à utiliser |

Échelle, papier, textes et contenu se trouvent sous **Mise en page et contenu**, à déplier. Ces choix ne changent pas ce que vous voyez à l'écran.

| Format | Pour |
| --- | --- |
| **Image (PNG)** | Une présentation ou un e-mail |
| **Imprimer ou PDF** | Choisissez « Enregistrer au format PDF » dans la fenêtre d'impression. Tout tient sur une page |
| **PowerPoint** | Une présentation à compléter ou à retoucher |
| **Excel** | Le planning en couleurs, et la liste des activités à filtrer ou à trier |
| **Tableau (CSV)** | La même liste, pour un autre logiciel |
| **Agenda (.ics)** | Importer les activités dans Outlook ou un autre agenda |

Le logo, la date et le nom figurent sur l'image, le PDF et la présentation. La vue et la période s'appliquent à tous les formats, le détail à tous sauf l'agenda.

### Où vont les fichiers

Excel, PowerPoint, agenda, image et CSV sont enregistrés dans le **dossier de travail**, celui que vous avez choisi pour ce planning, à côté de `PlanWil-donnees`. Un message indique le nom du fichier.

- Un fichier existant n'est jamais remplacé : le suivant s'appelle « … (2) ».
- Vos collègues qui ont accès au dossier voient ces fichiers. Ne les y laissez pas s'ils ne sont pas pour eux.
- Pour les recevoir dans vos téléchargements : **Plutôt dans mes téléchargements**, dans la fenêtre d'export, ou **Réglages**, **Exports**. Ce choix reste sur votre poste.
- **Ouvrir après l'export** (dans la fenêtre d'export, ou **Réglages**, **Exports**) : Excel, PowerPoint et l'agenda s'ouvrent juste après l'export. Le navigateur ne peut pas ouvrir un fichier du dossier de travail. Une copie passe donc aussi par vos téléchargements, et Edge propose **Ouvrir le fichier**. Pour qu'Edge l'ouvre sans demander, cliquez sur **…** à côté du fichier téléchargé, puis **Toujours ouvrir les fichiers de ce type**, une fois pour Excel et une fois pour PowerPoint.
- Pour un PDF, c'est la fenêtre d'impression qui demande où l'enregistrer.
- Sans dossier ouvert (exemple, export de plusieurs plannings depuis la page d'accueil), ou si le dossier n'est pas accessible, le fichier va dans vos téléchargements.
- PlanWil n'efface jamais ces fichiers : triez-les de temps en temps.

### Commencer à aujourd'hui

Cochez cette case pour un planning tourné vers la suite :

- la date du jour est au bord gauche, dans tous les formats dessinés ;
- les activités terminées avant aujourd'hui n'y figurent pas ;
- une activité en cours commence au bord gauche. Ses vraies dates restent dans les tableaux Excel et CSV.

La case est retenue d'un export à l'autre, et la date suit le jour de l'export. La date de fin reste au choix. Dans Excel, avec l'échelle en semaines ou en mois, la première colonne est la semaine ou le mois en cours.

### Une page par projet

La case est cochée au départ. Un sous-projet reste avec son projet.

- Chaque page couvre la durée de son projet, ou la période choisie.
- Dans la vue du moyen, la bande du haut montre toujours tous les projets ; les autres y sont estompés.
- L'image (PNG), le tableau CSV et l'agenda gardent tous les projets ensemble.

### Excel

Sans la case **Une page par projet**, le fichier `.xlsx` contient deux feuilles :

- **Planning** : le planning dessiné avec des cellules de couleur, par jour, semaine ou mois. Les conflits sont en rouge, avec un « ! ». Les boutons **1**, **2** et **3** d'Excel, à gauche, replient les niveaux.
- **Activités** : une ligne par activité, avec de vraies dates et de vrais nombres, à filtrer, trier ou calculer. La dernière colonne donne le responsable.

Le logo, la date, le nom, la légende et le pied de page sont sur la feuille Planning. Les liens et le chemin critique n'y sont pas dessinés ; la colonne « Après » de la feuille Activités donne les liens.

Modifier ce fichier ne change pas le planning dans PlanWil.

### PowerPoint

Chaque barre, texte et lien est une vraie forme PowerPoint : vous pouvez la déplacer, la recolorer ou la supprimer. Ces retouches ne modifient pas le planning.

- Un long projet continue sur plusieurs diapositives, pour que les textes restent lisibles.
- Le planning est toujours ajusté à la diapositive : l'échelle et le papier ne comptent pas.
- Au-dessus de l'aperçu, **PowerPoint** montre les diapositives.
- Le fichier est au format `.pptx`, pour PowerPoint 2010 et les versions suivantes.

#### Utiliser le modèle de votre entreprise

1. Dans la fenêtre d'export, à la ligne **Modèle (PPT)**, choisissez **Ajouter un modèle…**.
2. Choisissez un fichier `.potx` ou `.pptx`.
3. Vérifiez la **Disposition** : PlanWil choisit d'abord celle qui n'a qu'un titre.

![Choisir un modèle PowerPoint](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/export-modele.png)

- Le modèle est copié dans le dossier partagé, dans `PlanWil-donnees\modeles`. Vos collègues le trouvent dans la liste. Pour le retirer, supprimez-le de ce dossier.
- Un fichier `.potx` posé à côté de `PlanWil-donnees` est proposé aussi.
- Le fond, les polices, le titre, le pied de page et le numéro viennent du modèle. Les barres gardent les couleurs des projets.
- Le logo de PlanWil n'est pas ajouté : c'est celui du modèle qui compte.
- Si le modèle contient des diapositives, une case permet de les garder avant le planning. Par défaut, elles sont retirées.
- L'aperçu montre la place du titre et du planning, sans le décor du modèle.
- Les macros d'un modèle `.potm` ou `.pptm` ne sont pas reprises. Un fichier protégé par un mot de passe est refusé.

### Plusieurs moyens dans un même fichier

Chaque moyen a son propre planning, donc son propre dossier. Pour en réunir plusieurs :

1. Revenez à la page d'accueil avec **Changer de planning**.
2. Cliquez sur **Exporter plusieurs plannings…**, sous vos plannings récents.
3. Cochez les plannings à réunir. Pour un planning absent de la liste, cliquez sur **Ajouter un dossier…**.
4. Choisissez le format.

![Exporter plusieurs plannings](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/export-plusieurs.png)

| Format | Résultat |
| --- | --- |
| **Imprimer ou PDF** | Une page par moyen |
| **PowerPoint** | Une diapositive par moyen, ou plusieurs si le planning est long |
| **Excel** | Une feuille par moyen, et la liste de toutes les activités avec une colonne « Moyen » |
| **Tableau (CSV)** | Cette liste seule |

**Une page par projet** est décochée au départ ici : chaque moyen garde sa page. Les modèles PowerPoint des plannings cochés sont proposés.

**Même période pour tous** place les dates au même endroit sur chaque page, pour comparer les moyens.

Le navigateur peut demander l'autorisation de lire chaque dossier. PlanWil ne fait que lire : il ne modifie aucun de ces plannings.

### Retrouver ses choix

PlanWil retient les choix de votre dernier export et les reprend au suivant, même après avoir fermé la fenêtre.

- Le contenu, le pied de page, le détail, l'échelle et le papier valent pour tous vos plannings. Ils se changent aussi dans **Réglages**, onglet **Exports**.
- La vue, la période, le titre et le nom sont retenus pour chaque planning.

La **période** est retenue aussi : vérifiez-la avant d'exporter. **Réinitialiser** revient aux choix d'origine.

Ces choix restent sur votre poste. Le logo se change dans l'onglet **Planning** des réglages.

### Exports favoris

Pour un export que vous refaites souvent :

1. Réglez la fenêtre d'export, puis cliquez sur **Enregistrer comme favori…**.
2. Donnez-lui un nom et choisissez son format.

Une flèche apparaît à côté d'**Exporter** : choisissez un favori, et le fichier est créé tout de suite. Dans la fenêtre d'export, cliquer sur un favori reprend ses réglages sans exporter.

Un favori garde la période choisie. Pour un export régulier, cochez plutôt **Commencer à aujourd'hui** : la date suivra. Les favoris sont propres à votre poste. Ceux qui portent sur un projet ne sont proposés que dans son planning.

### Ouvrir l'agenda dans Outlook

Le fichier `.ics` s'ouvre avec un double-clic, ou depuis Outlook par l'ouverture d'un calendrier. Choisissez un calendrier séparé : il sera plus facile à supprimer et à remplacer par un export plus récent.

Depuis la vue du moyen, l'agenda ne contient que les réservations et les indisponibilités. Depuis un projet, il contient toutes ses activités.

## Sauvegardes

PlanWil garde des copies du planning dans `PlanWil-donnees\sauvegardes` :

| Copie | Quand | Gardées | Nom du fichier |
| --- | --- | --- | --- |
| **Automatique** | Toutes les 10 minutes, si le planning a changé | 20 | `auto-…` |
| **Du jour** | Une fois par jour d'utilisation | 30 | `planning-` suivi de la date |
| **Avant une opération importante** : [simulation](Simulation) appliquée, [copie depuis un autre moyen](Plusieurs-moyens), mise à jour de l'outil, rechargement | À chaque fois | 20 de chaque sorte | `planning-avant-…` |

L'intervalle et le nombre des copies automatiques se changent dans **Réglages**, **Sauvegardes**, pour tous les utilisateurs du planning. Quand plusieurs personnes ont le planning ouvert, un seul poste fait la copie. Il n'y a pas de copie automatique quand personne n'a le planning ouvert, ni dans l'exemple.

## Recharger une copie

![Les sauvegardes du planning](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/sauvegardes.png)

1. Cliquez sur **Menu**, à gauche, puis sur **Sauvegardes**.
2. Choisissez une copie. À droite, PlanWil indique son contenu et ce qui changerait. **Toutes** ajoute les copies du jour et celles faites avant une opération importante.
3. Cliquez sur **Recharger cette copie**.

Le planning est remplacé **pour tout le monde**. Une copie du planning actuel est faite juste avant, et Ctrl + Z permet de revenir en arrière tant que vous n'avez pas fermé PlanWil. Les modèles et les activités enregistrées depuis sont gardés.

**Faire une copie maintenant** ajoute une copie à la liste, sans attendre. Elle compte parmi les copies automatiques : la plus ancienne est effacée si le nombre est atteint.

Pour garder une copie ailleurs : cliquez sur l'état du planning, tout en bas à gauche, puis **Télécharger une copie**. Pour la reprendre : **Menu**, **Sauvegardes**, **Depuis un fichier…**.
