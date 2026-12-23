Avant chaque publication, GitHub reconstruit et teste PlanWil sur une machine neuve, à partir du code public. Si un seul contrôle échoue, la version n'est pas publiée.

![Une nouvelle version passe quatre contrôles : outils, calculs et partage, fichier conforme au code, interface et sécurité. Elle est ensuite publiée avec son empreinte. Si un contrôle échoue, rien n'est publié.](https://raw.githubusercontent.com/wiki/abarthau/PlanWil/images/tests-etapes.png)

## Ce que GitHub vérifie

| Étape | Ce qui est contrôlé |
| --- | --- |
| 1. Outils de développement | Aucune faille connue, grave ou critique, dans les outils qui servent à construire et à tester PlanWil |
| 2. Calculs et partage | Dates, jours fériés, liens, conflits, configurations, chemin critique. Plusieurs postes modifient le même planning : rien n'est perdu, et tous arrivent au même résultat. La copie de Preact et HTM est comparée à la version officielle |
| 3. Fichier conforme au code | `PlanWil.html` est reconstruit, puis comparé au fichier proposé. S'ils diffèrent, tout s'arrête : rien ne peut être ajouté au fichier sans apparaître dans le code public |
| 4. Interface | Un vrai navigateur (Chromium) ouvre PlanWil, clique, saisit, exporte et vérifie le résultat, écran par écran |
| 5. Publication | `PlanWil.html` est publié avec son empreinte SHA-256, qui permet de vérifier le fichier reçu |

Les mêmes contrôles ont lieu à chaque envoi de code, pas seulement pour une nouvelle version. Au total : plus d'un millier de vérifications, réparties en 7 fichiers de tests unitaires et 42 parcours dans le navigateur. Pendant ces parcours, le moindre refus de la politique de sécurité de la page fait échouer le test.

Les recommandations de l'ANSSI pour la sécurité côté navigateur sont vérifiées une à une aux étapes 2 et 4 : voir la [grille ANSSI](Grille-ANSSI).

## Analyses complémentaires

Elles ne bloquent pas la publication, mais leurs alertes s'affichent dans l'onglet **Security** du dépôt.

| Analyse | Quand | Ce qu'elle cherche |
| --- | --- | --- |
| CodeQL (GitHub) | À chaque envoi et chaque lundi | Des failles dans le code de PlanWil, et dans les fichiers qui automatisent les tests et la publication |
| OpenSSF Scorecard | À chaque envoi et chaque lundi | Les pratiques du dépôt : droits des automatisations, outils figés par empreinte, protection de la branche principale. Note publique sur [scorecard.dev](https://scorecard.dev/viewer/?uri=github.com/abarthau/PlanWil) |
| Dependabot | Chaque mois | Une nouvelle version des outils de test ou des automatisations : il propose la mise à jour, les tests tournent dessus, rien n'est fusionné sans accord |

## Les tests de sécurité

Ils font partie de l'étape 4 et se trouvent dans [`test/securite.js`](https://github.com/abarthau/PlanWil/blob/main/test/securite.js).

| Essai | Résultat exigé |
| --- | --- |
| 800 plannings abîmés ou falsifiés | PlanWil les lit sans erreur ni blocage |
| Du code caché dans les noms et les notes | Il s'affiche comme du texte, il n'est jamais exécuté |
| Un script ajouté à la page | Le navigateur le refuse |
| Un envoi vers un autre site que GitHub | Le navigateur le bloque |
| Le code de PlanWil est relu automatiquement | Trois accès à Internet, tous vers GitHub. Un de plus, et le test échoue |
| La recherche de mise à jour est désactivée | Aucune connexion au démarrage |
| Une formule cachée dans un nom, puis un export CSV | Elle est neutralisée |
| Une image piégée à la place du logo | Elle est refusée |
| **Effacer mes données de ce navigateur** | Le nom, les préférences et les plannings récents ont disparu |

D'autres tests portent sur la protection du planning : dossier partagé momentanément inaccessible, fichier modifié pendant sa lecture, sauvegardes et retour à une copie, mise à jour refusée si l'empreinte ne correspond pas.

## Voir les résultats vous-même

- Les contrôles et leur résultat : [onglet **Actions**](https://github.com/abarthau/PlanWil/actions). Une coche verte signifie que tout est passé.
- La liste exacte des contrôles : [`ci.yml`](https://github.com/abarthau/PlanWil/blob/main/.github/workflows/ci.yml).
- Les tests : [dossier `test`](https://github.com/abarthau/PlanWil/tree/main/test).
- Les versions publiées : [page **Releases**](https://github.com/abarthau/PlanWil/releases). Pour comparer l'empreinte de votre fichier, voir [Sécurité](Securite#vérifier-le-fichier-téléchargé).

Téléchargez PlanWil depuis la page **Releases** : chaque version y a passé tous ces contrôles. Le fichier visible dans le code peut être en cours de travail.

Vous pouvez aussi relancer les tests sur votre poste : voir [Développeurs](Pour-les-developpeurs).

## Ce que ces tests ne prouvent pas

- Des tests réussis réduisent le risque d'erreur, ils ne garantissent pas l'absence de défaut.
- Ils sont écrits avec PlanWil. Ce n'est pas un audit par un organisme indépendant.
- Ils tournent sous Linux, avec Chromium, le moteur d'Edge et de Chrome. Le partage Windows, le travail à plusieurs et les réponses de GitHub y sont simulés.
- L'ouverture des fichiers dans Excel, PowerPoint et Outlook n'est pas testée : seul leur contenu l'est.
- La sécurité du planning dépend aussi des droits du dossier partagé : voir [Sécurité](Securite).

Avant d'installer une nouvelle version pour toute une équipe, essayez-la sur une copie de votre dossier.
