**Oui, on peut travailler à plusieurs sur le même planning, en même temps.** Il suffit que chacun ouvre PlanWil et choisisse le même dossier partagé. Personne n'a besoin d'attendre que l'autre ait fermé : le planning n'est jamais verrouillé.

![Deux personnes modifient le même planning](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/a-plusieurs.gif)

## Voir qui a le planning ouvert

![Les personnes qui ont le planning ouvert](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/presence.png)

En bas à gauche, **Aussi ouvert par** donne le nom des personnes qui ont ce planning ouvert en ce moment. Passez la souris dessus pour voir la liste complète. Un message vous prévient aussi quand quelqu'un arrive.

C'est une simple information : elle ne bloque personne.

- Un nom apparaît en quelques secondes, ou jusqu'à une minute si la fenêtre de PlanWil est en arrière-plan.
- Il disparaît dès que la personne ferme PlanWil. Si son PC s'éteint brutalement ou se met en veille, il disparaît au bout de deux à trois minutes.
- « Vous, sur un autre poste » signale que le planning est aussi ouvert sous votre nom ailleurs, ou dans un autre navigateur.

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
| `modeles` | Les modèles PowerPoint ajoutés depuis la fenêtre d'export. |
| `present-….json` | Qui a le planning ouvert. Ces fichiers se suppriment tout seuls. |
| `sauvegardes` | Une copie complète par jour d'utilisation (30 au maximum), avant chaque simulation appliquée (20 au maximum), avant chaque copie depuis un autre planning (20 au maximum), et des copies automatiques, toutes les 10 minutes au départ. |

**Ne modifiez pas et ne supprimez pas les fichiers `poste-….json`.**

## Qui peut modifier ?

Toute personne qui a le droit d'écrire dans le dossier partagé. Les droits se règlent sur le partage Windows, pas dans PlanWil.

## Ce qui reste sur votre poste

Le détail de ce qui est enregistré, et où, est dans [Où sont vos données](Protection-des-donnees).

Votre nom, vos réglages d'affichage, les plannings récents et les macro-activités repliées sont propres à votre navigateur.
