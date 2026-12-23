Cette page décrit comment PlanWil protège vos données, ce qu'il ne protège pas, et les précautions à prendre.

## En bref

- Vos données ne quittent pas votre dossier partagé. Ce qui est enregistré, et où : [Où sont vos données](Protection-des-donnees).
- PlanWil ne contacte Internet que pour chercher une mise à jour : sur clic, et à l'ouverture une fois par jour au plus. Cela se désactive dans **Réglages**, **À propos**. Il lit alors un numéro de version sur GitHub et n'envoie rien de votre planning.
- La sécurité du planning est celle du dossier : réglez bien ses droits d'accès.

## Protections en place

| Risque | Protection |
| --- | --- |
| Du code caché dans un nom, une note ou un fichier du planning | Tous les textes sont affichés comme du texte, jamais exécutés |
| Un script ajouté à la page | Une politique de sécurité (CSP) n'autorise que les scripts de PlanWil, reconnus à leur empreinte SHA-256 |
| Un texte transformé en HTML ou en code | Trusted Types : le navigateur le refuse. Le texte collé dans un commentaire et le XML d'un modèle PowerPoint sont lus dans un document inerte ; du texte collé, seul ce que PlanWil reconnaît est recréé |
| Un envoi de données vers un autre site | La même politique bloque toute connexion, sauf vers `api.github.com` et `raw.githubusercontent.com` |
| Un fichier du planning abîmé ou falsifié | Chaque valeur lue est contrôlée et ramenée au type attendu ; les dates absurdes sont écartées |
| Une image piégée | Seules les images PNG, JPG et WebP intégrées sont acceptées ; un logo SVG est converti en PNG |
| Une formule cachée dans l'export Excel ou CSV | Dans Excel, tous les textes sont écrits comme du texte. Dans le CSV, les cellules qui commencent par `=`, `+`, `-` ou `@` sont neutralisées |
| Une mise à jour abîmée ou interceptée | Le fichier téléchargé n'est installé que si son empreinte SHA-256 est celle donnée par GitHub ; il est relu après écriture, et l'ancien est gardé. Cela ne protège pas d'un compte GitHub piraté |
| Un modèle PowerPoint piégé | Il est lu comme un simple document : ses macros ne sont ni exécutées ni reprises, et sa taille est limitée |
| Une liste de dossiers partagés falsifiée | Elle est lue comme du texte et contrôlée, jamais exécutée. Aucun dossier ne s'ouvre sans que l'utilisateur l'ait désigné, et PlanWil vérifie qu'il contient un planning |
| Des informations cachées dans une photo | La photo est redessinée : le lieu et l'appareil ne sont pas gardés |
| Une saisie envoyée par le correcteur du navigateur | Le correcteur et les suggestions du navigateur sont désactivés, sur la page et sur chaque champ de saisie. PlanWil utilise un dictionnaire intégré à la page, sans connexion |
| Une perte de données | Chaque poste n'écrit que son fichier ; une copie complète est faite toutes les 10 minutes si le planning a changé (réglable), chaque jour, avant chaque simulation appliquée et avant chaque copie depuis un autre planning |

Ces protections sont vérifiées automatiquement avant chaque publication : voir [Tests avant publication](Tests-avant-publication).

## Ce que PlanWil ne protège pas

- **L'identité** : le nom est déclaratif. Le journal et la liste des personnes présentes aident au travail en équipe, mais ne sont pas des preuves.
- **Les droits fins** : toute personne qui peut écrire dans le dossier peut tout modifier, et même supprimer les fichiers.
- **La confidentialité des fichiers** : ils ne sont pas chiffrés. Toute personne qui peut lire le dossier peut lire le planning.
- **La copie locale** : le navigateur de chaque utilisateur garde ses propres modifications, son nom et ses plannings récents. Sur un PC partagé, utilisez des sessions Windows séparées, ou effacez ces données dans **Réglages**, **À propos**.
- **Les autres fichiers HTML du PC** : le navigateur range ensemble les données de toutes les pages ouvertes depuis un fichier. Un fichier HTML malveillant, ouvert dans le même navigateur, pourrait lire cette copie locale. N'ouvrez pas de fichier HTML inconnu, ou demandez une installation sur l'intranet : voir [Pour le service informatique](Pour-le-service-informatique).
- **Le navigateur et ses extensions** : une extension ou un assistant autorisé à lire les pages peut lire le planning affiché.

## Bonnes pratiques

1. Donnez l'accès au dossier aux seules personnes concernées.
2. Placez `PlanWil.html` dans un dossier où les utilisateurs ne peuvent que lire, et les données dans un autre où ils peuvent écrire. Personne ne pourra alors remplacer l'outil par une version modifiée.
3. Incluez le dossier des données dans vos sauvegardes.
4. N'écrivez ni mot de passe ni donnée personnelle sensible dans les notes.
5. Téléchargez PlanWil uniquement depuis [la page du projet](https://github.com/abarthau/PlanWil).

## Vérifier le fichier téléchargé

Chaque version publiée est accompagnée d'un fichier `PlanWil.html.sha256`, qui contient son empreinte. Dans PowerShell :

```
Get-FileHash .\PlanWil.html -Algorithm SHA256
```

Les deux empreintes doivent être identiques. La comparaison vaut pour le `PlanWil.html` joint à cette version.

## Données personnelles

PlanWil enregistre dans le dossier le nom saisi par chaque utilisateur, avec la date de ses 300 dernières modifications. Ces noms apparaissent dans le journal, dans la liste des personnes présentes, et sur les exports si vous gardez l'option **Nom de la personne**. Informez-en les utilisateurs si votre organisation le demande. Comment limiter ou effacer ces données : [Où sont vos données](Protection-des-donnees).

## Contrôle fait pour la version 1.4.0

Décembre 2026, d'après le guide de l'ANSSI sur la sécurité côté navigateur : voir la [grille ANSSI](Grille-ANSSI). Ce n'est pas un audit par un organisme indépendant.

- **Ajouté** : Trusted Types, styles autorisés par leur empreinte, mode strict dans tous les fichiers.
- **Corrigé** : avec les versions récentes de Chromium, la zone de commentaire pouvait réactiver le correcteur du navigateur ; il est maintenant coupé sur chaque champ.
- **Ajouté** : un test par recommandation applicable, la comparaison de Preact et HTM avec la version officielle, l'analyse CodeQL et la note OpenSSF Scorecard.

## Contrôle fait pour la version 1.1.0

Décembre 2026, par relecture du code et tests automatiques. Ce n'est pas un audit par un organisme indépendant.

- **Vérifié** : le code n'a que trois appels vers Internet, tous vers GitHub ; un test échoue si un autre est ajouté. Vérification des mises à jour arrêtée, PlanWil ne fait aucune connexion.
- **Vérifié** : aucun texte du planning n'est interprété comme du code, y compris dans la recherche, les listes collées et les modèles PowerPoint.
- **Ajouté** : l'effacement des données du navigateur, et l'arrêt du correcteur orthographique.
- **Corrigé** : les exports **Jalons** portaient toujours le nom de l'utilisateur. Ils suivent maintenant l'option **Nom de la personne**.
- **Constaté** : le partage des données locales entre fichiers HTML d'un même navigateur. C'est une règle du navigateur ; elle est décrite plus haut, avec les moyens de s'en protéger.
- **Outils de développement** : `npm audit` ne signale aucune faille connue.

## Contrôle fait pour la version 1.0.0

Décembre 2026, par relecture du code et tests automatiques. Ce n'est pas un audit par un organisme indépendant.

- **Corrigé** : une date absurde ou des jours travaillés invalides dans un fichier falsifié pouvaient bloquer la page.
- **Corrigé** : certaines valeurs du journal n'étaient pas contrôlées.
- **Ajouté** : la politique de sécurité de la page, l'empreinte des versions publiées, et des versions figées pour les outils de publication GitHub.
- **Dictionnaire** : français « Classique » 7.5, licence MPL 2.0. C'est une liste de mots, pas du code.
- **Bibliothèques** : HTM 3.1.1 et la version de Preact qu'il contient, identiques à celles publiées sur npm. La faille CVE-2026-22028 de Preact ne concerne pas cette version, plus ancienne que les versions touchées.

## Signaler une faille

Voir [SECURITY.md](https://github.com/abarthau/PlanWil/blob/main/SECURITY.md).
