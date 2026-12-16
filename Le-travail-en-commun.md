Tous ceux qui choisissent le même dossier partagé travaillent sur le même planning. Plusieurs personnes peuvent le modifier en même temps.

## Ce que voient vos collègues

Vos modifications apparaissent chez eux en quelques secondes, avec votre nom. L'état en bas à gauche indique si tout est enregistré et qui a modifié en dernier.

Si deux personnes changent **la même case**, la dernière saisie l'emporte. Dans tous les autres cas, les modifications sont conservées toutes les deux.

Ctrl + Z n'annule que vos propres modifications. Si un collègue a changé le même élément entre-temps, sa version est gardée.

## Le journal

![Le journal des modifications](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/journal.png)

**Journal**, en bas de la liste de gauche, montre qui a changé quoi, et quand. Cherchez un nom, une activité ou un projet, et cliquez sur une ligne pour aller à l'activité. Chaque poste garde ses 300 dernières modifications.

## Si le réseau coupe

PlanWil affiche **Non synchronisé**. Continuez à travailler : vos modifications restent sur votre poste et partent dès que le partage revient.

## Les fichiers du planning

PlanWil crée un sous-dossier `PlanWil-donnees` :

| Élément | Rôle |
| --- | --- |
| `poste-….json` | Les modifications faites depuis un poste. Ensemble, ces fichiers forment le planning. |
| `sauvegardes` | Une copie complète par jour d'utilisation (30 au maximum) et avant chaque simulation appliquée (20 au maximum). |

**Ne modifiez pas et ne supprimez pas les fichiers `poste-….json`.**

## Qui peut modifier ?

Toute personne qui a le droit d'écrire dans le dossier partagé. Les droits se règlent sur le partage Windows, pas dans PlanWil.

## Ce qui reste sur votre poste

Votre nom, vos réglages d'affichage, les plannings récents et les macro-activités repliées sont propres à votre navigateur.
