PlanWil est écrit en JavaScript, sans serveur. `npm run build` assemble le dossier `src` en un seul fichier, `PlanWil.html`.

## Construire et tester

Il faut Node.js 20 ou plus récent.

```
npm ci
npm test
npm run build
npx playwright install chromium
npm run test:e2e
```

`npm test` vérifie les calculs et la fusion des données. `npm run test:e2e` pilote l'interface dans un vrai navigateur, avec plusieurs postes simulés. Ces tests se déroulent toujours à la même date, définie dans `test/jour.js`.

`PlanWil.html` fait partie du dépôt : reconstruisez-le avant chaque commit, sinon la vérification automatique échoue.

## Organisation

| Fichier | Rôle |
| --- | --- |
| `src/engine.js` | Calculs, sans lien avec l'écran : calendrier, liens, conflits, résolution, chemin critique, modèles, journal |
| `src/store.js` | Données partagées : fusion, annulation, simulation, fichiers du dossier |
| `src/pptx.js`, `src/xlsx.js` | Exports PowerPoint et Excel, sans bibliothèque externe |
| `src/texte.js` | Commentaires mis en forme : texte brut et mise en forme à part, sans balise |
| `src/ortho.js`, `src/dico-fr.js` | Correcteur local et dictionnaire ; `node outils/dictionnaire.js <dossier>` fabrique le second à partir du paquet npm `dictionary-fr` |
| `src/app.js` | Interface |
| `src/style.css` | Mise en forme ; les couleurs viennent des apparences définies dans `app.js` |
| `test/*.test.js` | Tests unitaires (`npm test`), dont `anssi.test.js` pour la [grille ANSSI](Grille-ANSSI) |
| `test/*.js` | Parcours dans un vrai navigateur (`npm run test:e2e`) ; `jour.js` fixe la date et fait échouer tout refus de la politique de sécurité |

Chaque fichier commence par un commentaire qui donne son rôle et son plan ; `app.js` est découpé en sections `/* ---------- … ---------- */`. Chaque fonction, composant ou constante de premier niveau est précédé d'une ligne qui dit à quoi il sert. Gardez cette règle pour ce que vous ajoutez, en français, et dites le pourquoi plutôt que le comment.

Avant d'écrire du code, lisez les principes en tête de `app.js` : l'état de l'interface est dans `ui`, le planning ne se modifie que par `act()`, et un nouveau champ se déclare dans `engine.js` et dans `store.js`.

## Comment les données sont fusionnées

Le planning est découpé en petites valeurs, par exemple le nom d'une activité ou sa durée. Chaque valeur porte la date de sa dernière modification.

- Chaque poste écrit uniquement dans son fichier `poste-….json`.
- Toutes les 4 secondes, il lit les fichiers des autres qui ont changé.
- Pour chaque valeur, la plus récente l'emporte.

Chaque ligne du journal (`log`) garde les valeurs d'avant et d'après (`ch`). Supprimer une action (`Replica.remove`) écrit une nouvelle modification qui remet les valeurs d'avant, sauf celles changées depuis, puis recalcule les dates décalées par les liens. La nouvelle ligne désigne celle qu'elle remplace (`rm`) : le fichier d'un autre poste n'est jamais modifié.

La présence passe par un fichier `present-….json` par poste, rafraîchi toutes les 20 secondes et ignoré après 100 secondes. Les âges se mesurent avec l'horloge du partage, car celles des postes peuvent différer.

Deux postes n'écrivent donc jamais dans le même fichier, et tous arrivent au même résultat quel que soit l'ordre de lecture.

## Éléments copiés d'un planning à l'autre

`copyShared` (dans `src/store.js`) copie les éléments choisis. Un arrêt garde son identifiant dans tous les plannings : c'est ce qui permet de le mettre à jour sans doublon. Pour écrire dans un autre planning, PlanWil l'ouvre comme d'habitude et n'écrit que le fichier de ce poste.

## Dossiers partagés

Une page ouverte en `file://` ne peut pas lire un fichier voisin, sauf une feuille de style. La liste est donc une variable CSS, `--planwil-partages`, dans `PlanWil-partages.css` : du JSON encodé, lu par `pubLoad` puis contrôlé par `pubClean`. La feuille est retirée de la page aussitôt lue. `seenFrom` traduit un emplacement quand deux postes n'ont pas la même lettre de lecteur, en comparant l'adresse de `PlanWil.html` sur chacun.

## Politique de sécurité

`build.js` calcule l'empreinte de chaque script et l'inscrit dans la politique de sécurité (CSP) de la page. Un script modifié à la main dans `PlanWil.html` ne s'exécute donc pas : changez `src/`, puis reconstruisez. La feuille de style est autorisée de la même façon.

- **Trusted Types** : aucune affectation à `innerHTML`, `insertAdjacentHTML` ou `document.write`. Construisez avec Preact ou le DOM. Deux règles seulement, chacune nommée `TT` dans son fichier : `planwil-colle` (app.js) pour le collage dans les commentaires, `planwil-modele` (pptx.js) pour lire un modèle PowerPoint.
- **Styles** : pas d'attribut `style` posé par `setAttribute`. Utilisez la propriété `style` d'un élément (Preact le fait pour `style=`).
- **Tests** : `test/anssi.test.js` vérifie la grille ANSSI. Pendant les tests d'interface, tout refus de la politique de sécurité fait échouer le test (`test/jour.js`).
- **Mettre à jour HTM** : changez sa version dans `package.json`, copiez `node_modules/htm/preact/standalone.umd.js` dans `src/vendor-htm-preact.js`, puis mettez à jour l'empreinte attendue dans `test/anssi.test.js`.

## Format des fichiers

```
{
  "format": "planwil-poste",
  "version": 1,
  "client": "identifiant du poste",
  "user": "nom saisi",
  "at": 1797450000000,
  "data": { "t:abc.dur": [1797450000000, 5] },
  "log": [ { "id": "…", "at": 1797450000000, "user": "…", "text": "…" } ]
}
```

| Début de la clé | Contenu |
| --- | --- |
| `r.` | Moyen : nom, photo, logo, configurations (`r.confs`) et temps de changement (`r.chg`) |
| `s.` | Réglages communs |
| `p:` | Projet : nom, photo, couleur, rang, projet parent, configuration imposée (`conf`) |
| `t:` | Activité |
| `l:` | Lien entre deux activités |
| `c:` | Indisponibilité du moyen |
| `b:` | Activité enregistrée, proposée à la saisie |
| `m:` | Modèle de projet, d'activité ou de macro-activité |

Pour une activité, les champs sont : `p` (projet), `parent`, `name`, `start`, `dur`, `moyen`, `prov` (réservation à confirmer), `done`, `notes`, `ord` (rang), `mil`, `sym` et `prob` (type, symbole et probabilité d'un jalon), `pt` (point d'avancement de la revue), `ign` (indisponibilités ignorées), `conf` (configuration demandée), `cfrom` (configuration de départ d'une tâche de changement) et `who` (responsable). Les images sont des textes `data:image/…;base64`.

Une suppression est enregistrée avec la valeur `null`. Les sauvegardes, elles, contiennent le planning complet dans un format directement lisible.

## Publier une version

1. Changez le numéro dans `package.json` et complétez `CHANGELOG.md`.
2. Lancez `npm install`, `npm run build`, `npm test` et `npm run test:e2e`.
3. Envoyez le tout sur GitHub, puis une étiquette, par exemple `v1.1.1`.

GitHub lance les tests et joint `PlanWil.html` et son empreinte SHA-256 à la version publiée. C'est ce numéro que lit la recherche de mise à jour.

## Proposer une modification

Ouvrez d'abord une [demande](https://github.com/abarthau/PlanWil/issues) pour en discuter. Ajoutez un test avec votre modification, et n'utilisez pas de données réelles d'entreprise dans les exemples.

## Charte graphique

Les couleurs viennent du logo.

| Couleur | Code | Rôle |
| --- | --- | --- |
| Noir | `#15181B` | Texte, bande du moyen, trait d'aujourd'hui |
| Bleu | `#1D5FC4` | Boutons, sélection, premier projet |
| Rouge | `#D3202E` | Conflits et erreurs, rien d'autre |
| Gris clair | `#E9ECEF` | Fonds et séparations |
| Gris moyen | `#AEB7BF` | Première barre du logo |

Le logo existe en trois fichiers dans `docs/` : `logo.svg` pour fond clair, `logo-sombre.svg` pour fond sombre, et `icone.svg` pour la tuile seule. Les apparences sont définies dans `SKINS`, en haut de `src/app.js`.
