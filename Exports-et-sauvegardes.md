## Exporter

Cliquez sur **Exporter**, en haut à droite. Réglez l'export à gauche : l'aperçu se met à jour. Puis choisissez le format, en bas.

![La fenêtre d'export et son aperçu](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/export.png)

| Choix | Effet |
| --- | --- |
| **Vue** | Le moyen, tous les projets, les projets cochés ou un seul projet |
| **Détail** | Comme à l'écran, projets seulement, macro-activités, ou toutes les activités |
| **Échelle** | Comme à l'écran, jours, semaines, mois, ou ajustée à la page |
| **Papier** | A4 ou A3, paysage ou portrait, pour le PDF |
| **Période** | Deux dates. Vide, elle couvre toute la durée |
| **Titre**, **Nom**, **Pied de page** | Les textes imprimés |
| **Cases à cocher** | Logo, date du jour, nom de la personne, légende, liens, chemin critique |

Ces choix ne changent pas ce que vous voyez à l'écran.

| Format | Pour |
| --- | --- |
| **Image (PNG)** | Une présentation ou un e-mail |
| **Imprimer ou PDF** | Choisissez « Enregistrer au format PDF » dans la fenêtre d'impression. Tout tient sur une page |
| **PowerPoint** | Une présentation à compléter ou à retoucher |
| **Excel** | Le planning en couleurs, et la liste des activités à filtrer ou à trier |
| **Tableau (CSV)** | La même liste, pour un autre logiciel |
| **Agenda (.ics)** | Importer les activités dans Outlook ou un autre agenda |

Le logo, la date et le nom figurent sur l'image, le PDF et la présentation. La vue et la période s'appliquent à tous les formats, le détail à tous sauf l'agenda.

### Excel

Le fichier `.xlsx` contient deux feuilles :

- **Planning** : le planning dessiné avec des cellules de couleur, par jour, semaine ou mois. Les conflits sont en rouge, avec un « ! ». Les boutons **1**, **2** et **3** d'Excel, à gauche, replient les niveaux.
- **Activités** : une ligne par activité, avec de vraies dates et de vrais nombres, à filtrer, trier ou calculer.

Le logo, la date, le nom, la légende et le pied de page sont sur la feuille Planning. Les liens et le chemin critique n'y sont pas dessinés ; la colonne « Après » de la feuille Activités donne les liens.

Modifier ce fichier ne change pas le planning dans PlanWil.

### PowerPoint

Chaque barre, texte et lien est une vraie forme PowerPoint : vous pouvez la déplacer, la recolorer ou la supprimer. Ces retouches ne modifient pas le planning.

- Un long planning continue sur plusieurs diapositives, coupées de préférence entre deux projets.
- Avec l'échelle « Comme à l'écran », le planning est ajusté à la diapositive. Le choix du papier ne compte pas.
- Le fichier est au format `.pptx`, pour PowerPoint 2010 et les versions suivantes.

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

**Même période pour tous** place les dates au même endroit sur chaque page, pour comparer les moyens.

Le navigateur peut demander l'autorisation de lire chaque dossier. PlanWil ne fait que lire : il ne modifie aucun de ces plannings.

### Retrouver ses choix

PlanWil retient les choix de votre dernier export et les reprend au suivant, même après avoir fermé la fenêtre.

- Le contenu, le pied de page, le détail, l'échelle et le papier valent pour tous vos plannings. Ils se changent aussi dans **Réglages**, onglet **Exports**.
- La vue, la période, le titre et le nom sont retenus pour chaque planning.

La **période** est retenue aussi : vérifiez-la avant d'exporter. **Réinitialiser** revient aux choix d'origine.

Ces choix restent sur votre poste. Le logo se change dans l'onglet **Planning** des réglages.

### Ouvrir l'agenda dans Outlook

Le fichier `.ics` s'ouvre avec un double-clic, ou depuis Outlook par l'ouverture d'un calendrier. Choisissez un calendrier séparé : il sera plus facile à supprimer et à remplacer par un export plus récent.

Depuis la vue du moyen, l'agenda ne contient que les réservations et les indisponibilités. Depuis un projet, il contient toutes ses activités.

## Sauvegardes

PlanWil fait une copie du planning chaque jour où il est utilisé et garde les 30 dernières, dans `PlanWil-donnees\sauvegardes`.

Pour faire une copie vous-même : menu en bas à gauche, **Télécharger une copie**.

PlanWil fait aussi une copie avant chaque [simulation](Simulation) appliquée, et garde les 20 dernières. Leur nom commence par `planning-avant-simulation`.

## Restaurer

1. Ouvrez le menu en bas à gauche et choisissez **Restaurer une sauvegarde**.
2. Dans `PlanWil-donnees\sauvegardes`, sélectionnez le fichier voulu. Son nom donne sa date.

La restauration remplace le planning **pour tout le monde**. Ctrl + Z permet de revenir en arrière tant que vous n'avez pas fermé PlanWil.
