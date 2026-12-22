## Ce qu'il faut

- Windows avec Microsoft Edge ou Google Chrome.
- Un dossier partagé où tous les utilisateurs peuvent **écrire**.

## Installer

1. Téléchargez [`PlanWil.html`](https://github.com/abarthau/PlanWil/releases/latest/download/PlanWil.html), la dernière version publiée.
2. Copiez-le dans le dossier partagé.
3. Ouvrez-le avec Edge ou Chrome.

> **Ouvert depuis un lecteur réseau**, Edge peut ne pas afficher sa demande d'accès au dossier : le planning ne s'ouvre pas. PlanWil vous prévient sur sa page d'accueil. Copiez alors `PlanWil.html` sur votre poste, par exemple sur le Bureau, et ouvrez cette copie. Vos plannings, eux, restent sur le réseau.

![Écran d'accueil](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/accueil.png)

Si vous préparez l'installation pour toute une équipe, voir [Pour le service informatique](Pour-le-service-informatique).

## Premier lancement

1. Saisissez votre nom. Vos collègues le verront quand vous modifiez le planning.
2. Cliquez sur **Choisir le dossier partagé** et sélectionnez le dossier.
3. Acceptez quand le navigateur demande l'autorisation de modifier ce dossier.

Chaque collègue fait de même et choisit **le même dossier** : c'est ce qui vous fait travailler sur le même planning.

Pour éviter à chacun de chercher ce dossier, la première personne peut le [partager](Dossiers-partages) : il apparaît alors sur la page d'accueil de ses collègues.

Pour essayer sans rien enregistrer, cliquez sur **Essayer avec un exemple**.

## Les fois suivantes

PlanWil propose votre nom et vos plannings récents : un clic suffit. Le navigateur peut redemander l'autorisation.

## Changer de planning

Cliquez sur **Menu**, à gauche, puis sur **Changer de planning**, ou sur le logo en haut. PlanWil enregistre vos changements et revient à l'accueil. Vous pouvez y ouvrir un planning récent ou choisir un autre dossier.

Pendant une [simulation](Simulation), appliquez-la ou abandonnez-la d'abord.

## Mettre à jour

À l'ouverture, PlanWil vous prévient si une nouvelle version est publiée : **Voir les nouveautés** montre ce qui change, **Mettre à jour…** l'installe. Pour vérifier vous-même :

1. Cliquez sur **Menu**, à gauche, puis sur **Réglages**.
2. Dans l'onglet **À propos**, cliquez sur **Rechercher une mise à jour**.
3. Si une version plus récente existe, cliquez sur **Mettre à jour…**.

### Mise à jour directe

1. Choisissez le dossier où se trouve le `PlanWil.html` que vous utilisez, et acceptez l'autorisation demandée. Ce dossier est retenu pour la fois suivante.
2. PlanWil télécharge la nouvelle version depuis GitHub et vérifie son empreinte.
3. Il copie le planning ouvert dans ses sauvegardes (`planning-avant-mise-a-jour-…`) et l'ancien fichier à côté du nouveau (`PlanWil-sauvegarde-….html`).
4. Il remplace le fichier. Cliquez sur **Relancer PlanWil**.

Si une étape échoue, l'ancien fichier reste en place et un message dit pourquoi. Une seule personne fait la mise à jour ; les autres ont la nouvelle version en rouvrant PlanWil.

Pour revenir en arrière, supprimez `PlanWil.html` et redonnez ce nom au fichier de sauvegarde.

### À la main

Si vous n'avez pas le droit de modifier ce dossier, ou si GitHub est bloqué, téléchargez `PlanWil.html` depuis la [page des versions](https://github.com/abarthau/PlanWil/releases) et remplacez l'ancien.

Le planning n'est pas touché. Il est préférable que tout le monde utilise la même version.
