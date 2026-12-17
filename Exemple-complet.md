Cet exemple part de zéro : deux pièces à fabriquer sur la même machine. Comptez une dizaine de minutes. Vous verrez un conflit apparaître, puis deux façons de le résoudre.

Les dates des captures partent du lundi 4 janvier 2027. Chez vous, elles partent du jour où vous faites l'exemple, donc elles seront différentes ; les week-ends ne changent pas le nombre de jours ouvrés.

## 1. Ouvrir un planning vide

1. Créez un dossier d'essai, par exemple « Essai PlanWil ».
2. Ouvrez PlanWil et choisissez ce dossier. Voir [Installation](Installation).
3. Dans **Nom du moyen partagé**, tapez « Machine ».

## 2. Créer la pièce A

1. Cliquez sur **Créer un projet**, tapez « Pièce A », puis Entrée.
2. Sous la liste, cochez **liée à la précédente**.
3. Ajoutez trois activités, en validant chacune avec Entrée.

| Activité | Jours | Moyen |
| --- | --- | --- |
| Préparation | 3 | non |
| Usinage | 5 | **oui** |
| Contrôle | 2 | non |

Réglez les durées dans la colonne **Jours** et activez la colonne **Moyen** pour l'usinage.

## 3. Créer la pièce B

Faites de même avec **+ Nouveau projet** et « Pièce B ». PlanWil vous propose les activités déjà saisies : reprenez-les, puis corrigez les durées.

| Activité | Jours | Moyen |
| --- | --- | --- |
| Préparation | 2 | non |
| Usinage | 4 | **oui** |
| Contrôle | 1 | non |

## 4. Voir le conflit

Cliquez sur **Tous les projets**. Les deux usinages se chevauchent pendant 3 jours ouvrés : ils sont entourés de rouge, et une pastille signale 1 conflit.

![Les deux usinages en conflit](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/exemple-conflit.png)

## 5. Essayer une solution

1. Ouvrez la vue **Machine**, en haut de la liste de gauche.
2. Cliquez sur **Résoudre automatiquement**, gardez **Garder l'ordre actuel**, puis **Calculer une solution**.

![Première solution](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/exemple-comparer.png)

La pièce B était prévue la première : elle garde sa place, et la pièce A finit 3 jours plus tard.

## 6. Essayer l'autre

1. Cliquez sur **Abandonner** : rien n'a changé dans le planning.
2. Recommencez avec **Selon la priorité des projets**, en laissant la pièce A en premier.

| Règle | Pièce A | Pièce B |
| --- | --- | --- |
| Garder l'ordre actuel | + 3 jours | inchangée |
| Priorité à la pièce A | inchangée | + 6 jours |

La première solution retarde moins l'ensemble ; la seconde protège la pièce A. C'est à vous de choisir.

## 7. Appliquer

Cliquez sur **Appliquer au planning**. Tout le monde voit la nouvelle version, et Ctrl + Z permet de revenir en arrière.

## Pour continuer

- Ajoutez une **indisponibilité** de la machine dans sa vue, et regardez si un conflit apparaît.
- Glissez l'usinage de la pièce A : le contrôle suit.
- Ouvrez le **Journal** pour revoir tout ce que vous venez de faire.
