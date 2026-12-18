Une personne partage un dossier de travail, et ses collègues le trouvent sur la page d'accueil de PlanWil. Ils n'ont plus à chercher où il se trouve.

![Les dossiers partagés sur la page d'accueil](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/dossiers-partages.png)

## Ce qu'il faut

- Tout le monde ouvre **le même fichier** `PlanWil.html`, placé sur le réseau. Une copie sur le bureau de chacun ne montrera pas la liste.
- La personne qui partage peut **écrire** dans le dossier où se trouve `PlanWil.html`. Les autres ont seulement besoin de le lire.
- Chacun a déjà accès au dossier de travail dans Windows. Partager dans PlanWil ne donne aucun droit.

## Partager un dossier

1. Ouvrez le planning, puis **Menu**, **Partager ce dossier…**. Sur la page d'accueil, c'est le bouton **Partager…** d'un planning récent.
2. Vérifiez le nom que verront vos collègues.
3. Indiquez l'emplacement du dossier. Dans l'Explorateur Windows : clic droit sur le dossier, **Copier en tant que chemin d'accès**, puis collez.
4. Cliquez sur **Partager**. La première fois, choisissez le dossier où se trouve `PlanWil.html`.

![Partager un dossier de travail](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/partager-dossier.png)

Préférez un chemin réseau, comme `\\serveur\partage\Machine 520`. Une lettre de lecteur (`T:\…`) convient si elle désigne le même lecteur chez tous.

## Ouvrir un dossier partagé

Saisissez votre nom, puis cliquez sur le dossier. **La première fois**, le navigateur exige que vous le désigniez vous-même : aucune page ne peut ouvrir un dossier sans cet accord.

![Première ouverture d'un dossier partagé](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/premiere-ouverture.png)

1. Cliquez sur **Choisir le dossier** : PlanWil copie l'emplacement et une fenêtre Windows s'ouvre.
2. Collez l'emplacement dans le champ **Dossier**, puis cliquez sur **Sélectionner un dossier**.
3. Acceptez l'autorisation.

Ensuite, un clic suffit. Le navigateur peut redemander son accord.

Si plusieurs dossiers partagés sont rangés au même endroit, PlanWil propose d'autoriser leur **dossier parent** : tous s'ouvrent alors d'un clic. Le navigateur lui donne accès à tout ce que contient ce dossier parent. Pour limiter cet accès, choisissez **Autoriser seulement**.

## Gérer la liste

Sur la page d'accueil, **Gérer les dossiers partagés…** permet de retirer un dossier de la liste. Le planning et ses fichiers ne sont pas touchés.

Pour changer le nom ou l'emplacement, ouvrez le planning et cliquez de nouveau sur **Partager ce dossier…**.

## Où est rangée la liste

Dans un petit fichier texte, `PlanWil-partages.css`, à côté de `PlanWil.html`. Il contient, pour chaque dossier, son nom, son emplacement, et le nom de la personne qui l'a partagé. Toute personne qui peut lire ce dossier peut donc voir cette liste, même sans accès aux plannings. Rien ne passe par Internet.

Voir aussi [Où sont vos données](Protection-des-donnees).
