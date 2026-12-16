## Exporter

Le bouton **Exporter** propose :

- **Image (PNG)** : pour une présentation ou un e-mail ;
- **Imprimer ou PDF** : choisissez « Enregistrer au format PDF » dans la fenêtre d'impression ;
- **Tableau pour Excel (CSV)** : la liste des activités avec dates, durées et avancement ;
- **Agenda (.ics)** : pour importer les activités dans Outlook ou un autre agenda. C'est une copie à un instant donné, qui ne se met pas à jour ensuite.

### Ouvrir l'agenda dans Outlook

Le fichier `.ics` s'ouvre avec un double-clic, ou depuis Outlook par l'ouverture d'un calendrier. Choisissez un calendrier séparé : il sera plus facile à supprimer et à remplacer par un export plus récent.

Depuis la vue du moyen, l'agenda ne contient que les réservations et les indisponibilités. Depuis un projet, il contient toutes ses activités.

### Ce que contient l'export

L'export reprend la vue affichée : seuls les projets cochés, et les macro-activités repliées restent repliées dans l'image et le PDF. Le tableau, lui, contient toujours les sous-activités. Depuis la vue du moyen, il ne contient que les activités qui l'occupent.

## Sauvegardes

PlanWil fait une copie du planning chaque jour où il est utilisé et garde les 30 dernières, dans `PlanWil-donnees\sauvegardes`.

Pour faire une copie vous-même : menu en bas à gauche, **Télécharger une copie**.

PlanWil fait aussi une copie avant chaque [simulation](Simulation) appliquée, et garde les 20 dernières. Leur nom commence par `planning-avant-simulation`.

## Restaurer

1. Ouvrez le menu en bas à gauche et choisissez **Restaurer une sauvegarde**.
2. Dans `PlanWil-donnees\sauvegardes`, sélectionnez le fichier voulu. Son nom donne sa date.

La restauration remplace le planning **pour tout le monde**. Ctrl + Z permet de revenir en arrière tant que vous n'avez pas fermé PlanWil.
