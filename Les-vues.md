Les vues et les projets sont dans la liste de gauche. Les autres commandes sont rangées dans le **Menu**, dessous : **Simuler**, **Tous les moyens**, **Journal**, **Sauvegardes**, **Réglages** et **Changer de planning**.

## Un projet

Cliquez sur son nom dans la liste de gauche. La bande sombre en haut montre aussi les autres projets qui occupent le moyen et, si le moyen a des configurations, celle où il se trouve.

## Plusieurs projets

![Deux projets affichés ensemble](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/plusieurs-projets.png)

Survolez un projet dans la liste de gauche et cochez la case qui apparaît, ou faites Ctrl + clic sur son nom. Seuls les projets cochés s'affichent, l'un sous l'autre.

## Tous les projets

![Tous les projets](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/tous-les-projets.png)

Tous les projets sur la même échelle de temps. La flèche devant un projet le replie.

## Le moyen

La vue du moyen porte son nom, en haut de la liste de gauche. Voir [Le moyen et les conflits](Le-moyen-et-les-conflits).

## Rechercher

![Rechercher une activité](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/recherche.gif)

Ctrl + F, ou la loupe à côté de **Projets**, cherche dans tous les projets : noms des activités, projets et notes. Les accents ne comptent pas. ↑ et ↓ choisissent, Entrée ouvre.

## Détails au survol

Laissez la souris sur une barre : PlanWil affiche ses dates, son avancement, son responsable, la configuration du moyen demandée, ce qui vient avant et après, ses conflits et le début des notes.

## Régler l'affichage

- **Jours**, **Semaines**, **Mois** changent l'échelle. Ctrl + molette l'ajuste plus finement.
- **Tout voir** cadre sur toute la durée affichée.
- **Aujourd'hui** revient à la date du jour, marquée par un trait noir (blanc sur fond sombre).
- **Masquer les colonnes**, en haut du tableau, laisse plus de place aux barres.
- Les [Réglages](Les-reglages) changent l'apparence et peuvent masquer les jours non travaillés.

## Changer la taille des zones

Glissez le bord d'une zone pour l'agrandir ou la réduire. Un trait de couleur apparaît quand la souris est au bon endroit.

| Zone | Bord à glisser |
| --- | --- |
| Liste des projets | Son bord droit |
| Tableau des activités | Le bord entre le tableau et les barres |
| Panneau d'une activité | Son bord gauche |
| Bande sombre du moyen | Son bord inférieur |
| Listes sous la vue du moyen | Leur bord supérieur |

Un double-clic sur un bord rend à la zone sa taille d'origine. Pour toutes les rétablir d'un coup : **Réglages**, onglet **Affichage**, **Rétablir les tailles d'origine**.

Vos tailles sont mémorisées sur votre poste et ne changent rien pour vos collègues.

## Lire les barres

| Aspect | Sens |
| --- | --- |
| Couleur pleine avec un trait sombre dessous | L'activité occupe le moyen |
| Couleur claire | L'activité ne l'occupe pas |
| Contour en pointillés, fond clair | Réservation du moyen [à confirmer](Le-moyen-et-les-conflits) |
| Contour rouge | Conflit sur le moyen. Aucun projet ne peut être rouge : cette couleur est réservée aux conflits |
| Trait de couleur au-dessus, orange avec l'apparence claire | Activité du chemin critique |
| Petit trait au bas de la barre | Avancement |
| Flèche en pointillés orange | Lien à régler, après le déplacement d'un [jalon](Jalons) |
| Cadre vide en pointillés | Position actuelle d'une activité déplacée dans une simulation |
| Rayures grises, sur la bande du moyen et derrière les activités | Moyen indisponible |
| Bande de couleur sous la bande du moyen | [Configuration](Le-moyen-et-les-conflits#configurations) du moyen, jour après jour ; le nom s'affiche au survol |
| Rayures sur cette bande | Tâche de changement de configuration |
| Petit carré de couleur au coin d'une barre | Lien avec un projet qui n'est pas affiché |
| Losange ou autre symbole, vide ou plein | [Jalon](Jalons) d'entrée, jalon de sortie |
| Crochet | Projet ou macro-activité, plus clair à chaque niveau |
| Teinte de la ligne, dans le tableau | Niveau de l'activité |
