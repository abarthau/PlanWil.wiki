## Ouvrir et enregistrer

### PlanWil dit que mon navigateur ne convient pas

Firefox et Safari ne permettent pas d'enregistrer dans un dossier. Ouvrez `PlanWil.html` avec Edge ou Chrome : clic droit sur le fichier, puis **Ouvrir avec**.

### « PlanWil n'a pas le droit d'écrire dans ce dossier »

- Vérifiez que vous pouvez créer un fichier dans ce dossier avec l'Explorateur Windows.
- Recommencez et acceptez la demande d'autorisation du navigateur.
- Si rien n'y fait, votre entreprise bloque peut-être cette fonction du navigateur. Montrez la page [Pour le service informatique](Pour-le-service-informatique).

### Je clique sur un planning récent et rien ne se passe

La ligne devient grise, puis plus rien. PlanWil attend l'accord d'Edge pour ouvrir le dossier, mais Edge n'affiche pas sa demande. Cela arrive quand `PlanWil.html` est ouvert depuis un lecteur réseau. Copiez-le sur votre poste, par exemple sur le Bureau, et ouvrez cette copie. Au bout de quelques secondes, PlanWil affiche aussi un message.

### Il est écrit « Non enregistré »

Vous êtes dans l'exemple. Cliquez sur cette mention, puis sur **Enregistrer dans un dossier partagé** pour garder votre travail.

### Il est écrit « Non synchronisé »

Le dossier partagé ne répond pas. Vos modifications restent sur votre poste et partiront à son retour. N'effacez pas les données du navigateur d'ici là.

### Un message en anglais parle de « state cached in an interface object »

Il vient de la version 1.1.0 ou plus ancienne. Un fichier du dossier partagé a changé pendant que PlanWil le lisait, ce qui arrive à plusieurs. Vos modifications restent sur votre poste et partent à l'essai suivant. La version 1.2.0 corrige ce défaut : remplacez `PlanWil.html` pour tout le monde.

### Des fichiers « .crswap » sont dans le dossier

Le navigateur les crée pendant un enregistrement, puis les retire. Il peut en rester si une écriture a été interrompue. PlanWil les ignore. Vous pouvez les supprimer quand personne n'a le planning ouvert.

### Deux plannings récents ont le même nom de dossier

Le navigateur ne donne pas à PlanWil le chemin complet. Donnez un nom clair à chaque moyen : il s'affiche dans la liste.

## Dates et activités

### Une activité refuse la date que je lui donne

Un lien la retient : elle ne peut pas commencer avant que la précédente le permette. Le message indique laquelle. Modifiez le lien dans le panneau de droite, ou déplacez l'autre activité.

### J'ai avancé une activité, mais les suivantes n'ont pas bougé

C'est voulu : PlanWil repousse, mais n'avance jamais sans vous le demander. Utilisez **Resserrer les activités liées** dans le menu **Options** du projet.

### Que veut dire « lien à régler » ?

Un jalon a été déplacé sans décaler les activités qui en dépendent. Voir [Jalons](Jalons).

### Un projet a reculé alors que personne n'y a touché

Il est sans doute lié à un autre projet qui a pris du retard. Cherchez un petit carré de couleur au coin de ses barres, ou ouvrez le **Journal**.

### Que deviennent les liens si je supprime ou duplique un projet ?

Supprimer un projet retire ses liens avec les autres, sans déplacer leurs activités. Une copie ou un modèle ne reprend pas les liens avec d'autres projets.

### Une activité ne veut pas descendre plus bas

Il y a cinq niveaux au maximum, en comptant ce qu'elle contient. Pour découper davantage, créez un [sous-projet](Les-macros).

### Je ne peux pas changer la durée d'une macro-activité

Sa durée découle de ses sous-activités : modifiez-les.

### Puis-je planifier à la demi-journée ou à l'heure ?

Non. La plus petite durée est d'un jour ouvré.

### Je colle une liste Excel et les colonnes sont mal reconnues

Ajoutez une première ligne de titres : Activité, Durée, Début, Fin, Avancement, Notes. Les durées sont en jours ouvrés.

### Une activité en retard n'apparaît pas dans « À faire »

Vérifiez son avancement : à 100 %, elle est considérée comme faite. Regardez aussi les filtres en haut de la page.

## Conflits et simulation

### La résolution automatique laisse des conflits

Ils concernent des activités déjà commencées ou passées, que PlanWil ne déplace pas. Réglez-les à la main.

### Un conflit apparaît alors qu'un seul projet occupe le moyen

Le moyen passe sans doute d'une configuration à une autre sans tâche de changement entre les deux. Dans la liste des conflits, cliquez sur **Ajouter la tâche de changement**. Voir [Configurations](Le-moyen-et-les-conflits#configurations).

### Je ne peux pas changer la configuration d'une activité

Son projet impose une configuration : le choix est grisé, avec la mention « imposée par le projet ». Changez-la dans le menu **Options** du projet, ou choisissez **Au choix, activité par activité**.

### J'ai appliqué une simulation par erreur

Faites Ctrl + Z. Si vous avez fermé PlanWil depuis, rechargez la copie « Avant une simulation » la plus récente : voir [Exports et sauvegardes](Exports-et-sauvegardes).

### J'ai fermé PlanWil pendant une simulation

Une simulation n'est pas enregistrée : elle est perdue. Le planning commun, lui, n'a pas changé.

### Toutes les activités de mon projet sont critiques

C'est normal quand elles s'enchaînent une par une, sans attente : le retard de l'une décale toutes les suivantes.

## Sécurité

### Mes données partent-elles sur Internet ?

Non. Elles restent dans le dossier partagé, avec une copie de vos propres modifications dans votre navigateur. PlanWil ne contacte GitHub que pour lire le numéro de la dernière version, et n'envoie rien du planning. Voir [Où sont vos données](Protection-des-donnees).

### Où sont enregistrées les photos ?

Dans les fichiers du planning, dans votre dossier partagé, en petite taille. Le fichier d'origine n'est pas copié, et le lieu de prise de vue n'est pas gardé.

### PlanWil respecte-t-il les recommandations de l'ANSSI ?

Celles du guide de l'ANSSI sur la sécurité dans le navigateur qui s'appliquent à PlanWil, oui : chacune est vérifiée par un test avant chaque version. Ce n'est pas une certification. Voir la [grille ANSSI](Grille-ANSSI).

### Comment effacer mes données de ce PC ?

**Menu**, **Réglages**, **À propos**, **Effacer mes données de ce navigateur…**. Le planning partagé n'est pas touché.

## Travail à plusieurs

### Peut-on modifier le planning à plusieurs en même temps ?

Oui. Choisissez tous le même dossier partagé : les modifications de chacun sont réunies automatiquement. Si deux personnes changent exactement la même case, la dernière saisie l'emporte. Voir [Le travail en commun](Le-travail-en-commun).

### Peut-on réunir plusieurs moyens dans un même fichier ?

Oui, depuis la page d'accueil. Voir [Exports et sauvegardes](Exports-et-sauvegardes).

### Comment mettre une fermeture sur plusieurs moyens ?

Saisissez-la une fois, puis cliquez sur **Appliquer à d'autres moyens…** sous les indisponibilités. Voir [Plusieurs moyens](Plusieurs-moyens).

### Comment savoir si quelqu'un d'autre a le planning ouvert ?

Regardez **Aussi ouvert par**, en bas à gauche. Votre collègue doit utiliser la même version de PlanWil que vous pour y apparaître.

### Je ne vois pas les modifications d'un collègue

- Vérifiez que vous avez choisi **le même dossier**.
- Regardez l'état en bas à gauche : il doit indiquer **Enregistré**, chez vous comme chez lui.
- Vérifiez que vous avez la même version, visible dans **Menu**, **Réglages**, **À propos**.
- Utilisez **Synchroniser maintenant** : cliquez sur l'état du planning, tout en bas à gauche.

### Puis-je supprimer les vieux fichiers « poste » ?

Non. Même ancien, un fichier `poste-….json` peut contenir une partie du planning.

### Quelqu'un a supprimé un projet

Ouvrez **Menu**, **Journal**, et cliquez sur **Supprimer…** au bout de la ligne : l'action et ses conséquences sont retirées, sans toucher au reste. Voir [Supprimer une action](Le-travail-en-commun#supprimer-une-action). Pour revenir plus loin en arrière, rechargez une copie avec **Menu**, **Sauvegardes**.

## Outlook et Internet

### PlanWil peut-il se synchroniser avec Outlook ?

Pas en continu. Vous pouvez exporter un agenda (.ics) et l'ouvrir dans Outlook, mais il ne se met pas à jour ensuite.

### La recherche de mise à jour ne marche pas

Votre réseau bloque peut-être GitHub. Téléchargez la nouvelle version depuis un autre poste ; le reste de PlanWil fonctionne sans Internet.

## Licence et aide

### Puis-je utiliser PlanWil dans mon entreprise ?

Oui, PlanWil est distribué sous [licence MIT](https://github.com/abarthau/PlanWil/blob/main/LICENSE). Suivez aussi les règles de votre service informatique.

### Comment signaler un problème ?

Ouvrez une demande dans [Issues](https://github.com/abarthau/PlanWil/issues), avec la version de PlanWil et votre navigateur. N'y mettez pas d'informations confidentielles de votre entreprise.
