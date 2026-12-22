L'ANSSI publie un guide pour les développeurs de sites et d'applications web : [*Recommandations pour la mise en œuvre d'un site web : maîtriser les standards de sécurité côté navigateur*](https://cyber.gouv.fr/uploads/2013/05/anssi-guide-recommandations_mise_en_oeuvre_site_web_maitriser_standards_securite_cote_navigateur-v2.0.pdf) (version 2.0, avril 2021). Il compte 63 recommandations, numérotées R1 à R63.

Cette page indique, pour chacune, si elle s'applique à PlanWil et comment elle est respectée. Une recommandation appliquée est vérifiée par un test automatique : il tourne à chaque envoi de code sur GitHub, et une version n'est publiée que s'il réussit.

- [`test/anssi.test.js`](https://github.com/abarthau/PlanWil/blob/main/test/anssi.test.js) lit le code et la page publiée.
- [`test/securite.js`](https://github.com/abarthau/PlanWil/blob/main/test/securite.js) essaie, dans un vrai navigateur, d'ajouter du HTML, un script ou un style à la page.
- Pendant tous les tests d'interface, le moindre refus de la politique de sécurité fait échouer le test : PlanWil fonctionne entièrement sans jamais la contourner.

## Ce qui change pour PlanWil

PlanWil n'est pas un site : c'est un fichier ouvert dans Edge ou Chrome, sans serveur, sans compte et sans cookie. Les recommandations sur le serveur web (HTTPS, en-têtes, cookies de session, échanges entre sites) sont donc sans objet. Celles qui portent sur la page elle-même s'appliquent toutes.

## La grille

| N° | Recommandation, en résumé | Pour PlanWil | Vérifié par |
| --- | --- | --- | --- |
| R1 à R3 | HTTPS à l'état de l'art, HSTS, surveillance des certificats | Sans objet : pas de serveur. La seule connexion, vers GitHub, passe par HTTPS | — |
| R4 | Construire la page par le DOM, pas par du HTML en texte | **Appliquée** : aucun texte n'est jamais transformé en HTML | anssi.test, securite |
| R5 | Séparer données, structure, style et code | **Appliquée** : tout tient dans un fichier, mais code et feuille de style restent séparés, et le HTML de la page ne contient ni code ni style | anssi.test |
| R6 | Annoncer le type de chaque ressource | Sans objet : pas de serveur. La page annonce son encodage | — |
| R7, R8 | Échapper et contrôler les données venues d'ailleurs | **Appliquée** : chaque valeur d'un planning est contrôlée et ramenée au type attendu, 800 fichiers falsifiés sont essayés | securite |
| R9, R10 | Interdire `eval` et toute évaluation de code | **Appliquée** : absent du code, et interdit par la politique de sécurité | anssi.test |
| R11, R12 | Garantir l'intégrité des scripts et des styles | **Appliquée** : chaque script et la feuille de style sont autorisés par leur empreinte SHA-256. Aucun script externe | anssi.test |
| R13, R16 | Politique de sécurité (CSP), tout interdit par défaut | **Appliquée** : `default-src 'none'` | anssi.test |
| R14 | Politique de sécurité dans l'en-tête HTTP | Variante R14 - retenue : pas de serveur, donc politique dans la page | anssi.test |
| R15 | Pas de contenu intégré, pas de mot-clé « unsafe » | **Appliquée** : aucun « unsafe ». Les scripts et les styles sont dans la page, puisque tout tient dans un fichier, mais chacun n'est accepté que s'il correspond à son empreinte | anssi.test, securite |
| R17, R18 | Empêcher l'affichage de la page dans un cadre | Sans objet : une page ouverte depuis un fichier ne peut pas être affichée dans un cadre par un site | — |
| R19 | Mesurer les risques des rapports de violation | **Appliquée** : aucun rapport n'est envoyé | anssi.test |
| R20 | Limiter les requêtes silencieuses | **Appliquée** : ni préchargement ni `ping` ; seul GitHub peut être joint | anssi.test |
| R21, R22 | Politique d'envoi de la provenance (Referer) | **Appliquée** : aucune provenance envoyée | anssi.test |
| R23, R24 | Pas de données sensibles dans le stockage du navigateur | **Partielle** : une copie du dernier planning ouvert reste dans le navigateur, pour reprendre en cas de coupure du partage. Elle s'efface par Réglages, À propos, **Effacer mes données de ce navigateur** | securite |
| R25 | Interdire Web SQL | **Appliquée** | anssi.test |
| R26 à R33 | Cookies | **Appliquée** : aucun cookie | anssi.test |
| R34 à R44 | Appels réseau, CORS, protection contre les requêtes forgées | **Appliquée** : uniquement `fetch`, en lecture, sans identifiants, vers GitHub. Le reste est sans objet : pas de serveur à protéger | anssi.test |
| R45 | Ouvrir les liens externes sans donner la main sur la page | **Appliquée** : `rel="noopener noreferrer"` sur chaque lien | anssi.test |
| R46 | Isoler la page des autres fenêtres (en-tête COOP) | Sans objet : en-tête de serveur. PlanWil n'ouvre aucune fenêtre qu'il pilote | — |
| R47 | Mode strict | **Appliquée** dans tous les fichiers de PlanWil | anssi.test |
| R48 à R56 | Travailleurs, cadres isolés, messages entre fenêtres | Sans objet : PlanWil n'en utilise aucun, ce qui est vérifié | anssi.test |
| R57 | Ne pas modifier `document.domain` | **Appliquée** | anssi.test, securite |
| R58 | Interdire JSON-P | **Appliquée** | anssi.test |
| R59, R60 | Profils de déploiement selon l'environnement | Sans objet : un seul fichier, le même pour tous | — |
| R61 | Limiter les composants tiers | **Appliquée** : Preact et HTM pour l'affichage, un dictionnaire pour le correcteur. Rien d'autre | anssi.test |
| R62 | Tenir les composants tiers à jour | **Appliquée** : HTM 3.1.1 est la dernière version. Dependabot propose chaque mois les mises à jour des outils | anssi.test |
| R63 | Ne pas modifier les composants tiers | **Appliquée** : la copie de Preact et HTM est comparée, octet par octet, à la version publiée sur npm | anssi.test |

## Au-delà du guide

- **Trusted Types** : le navigateur refuse de transformer un texte en HTML ou en code. Deux exceptions, nommées : `planwil-colle`, pour le texte collé dans un commentaire, et `planwil-modele`, pour le XML d'un modèle PowerPoint. Les deux sont lus dans un document inerte, où rien ne s'exécute. Du texte collé, PlanWil ne recrée que ce qu'il reconnaît (gras, italique, listes, couleur).
- **CodeQL** : GitHub analyse le code à chaque envoi et chaque semaine, ainsi que les fichiers qui automatisent les tests et la publication. Résultats dans l'onglet **Security** du dépôt.
- **OpenSSF Scorecard** : une note publique des pratiques du dépôt (droits des automatisations, outils figés par empreinte, protection de la branche principale). Voir [scorecard.dev](https://scorecard.dev/viewer/?uri=github.com/abarthau/PlanWil).

## À savoir

- Cette grille est tenue par le projet. Ce n'est ni une certification ni un audit par l'ANSSI ou par un organisme indépendant.
- Le guide date de 2021. Si l'ANSSI le met à jour, la grille le sera aussi.
- La sécurité du planning dépend aussi des droits du dossier partagé : voir [Sécurité](Securite).
