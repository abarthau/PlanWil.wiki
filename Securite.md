Cette page décrit comment PlanWil protège vos données, ce qu'il ne protège pas, et les précautions à prendre.

## En bref

- Vos données ne quittent pas votre dossier partagé.
- PlanWil ne contacte Internet que si vous cliquez sur **Rechercher une mise à jour**. Il lit alors un numéro de version sur GitHub et n'envoie rien de votre planning.
- La sécurité du planning est celle du dossier : réglez bien ses droits d'accès.

## Protections en place

| Risque | Protection |
| --- | --- |
| Du code caché dans un nom, une note ou un fichier du planning | Tous les textes sont affichés comme du texte, jamais exécutés |
| Un script ajouté à la page | Une politique de sécurité (CSP) n'autorise que les scripts de PlanWil, reconnus à leur empreinte SHA-256 |
| Un envoi de données vers un autre site | La même politique bloque toute connexion, sauf vers `api.github.com` et `raw.githubusercontent.com` |
| Un fichier du planning abîmé ou falsifié | Chaque valeur lue est contrôlée et ramenée au type attendu ; les dates absurdes sont écartées |
| Une image piégée | Seules les images PNG, JPG et WebP intégrées sont acceptées ; un logo SVG est converti en PNG |
| Une formule cachée dans l'export Excel ou CSV | Dans Excel, tous les textes sont écrits comme du texte. Dans le CSV, les cellules qui commencent par `=`, `+`, `-` ou `@` sont neutralisées |
| Une perte de données | Chaque poste n'écrit que son fichier ; une copie complète est faite chaque jour et avant chaque simulation appliquée |

Ces protections sont vérifiées par des tests automatiques, dans `test/securite.js`.

## Ce que PlanWil ne protège pas

- **L'identité** : le nom est déclaratif. Le journal et la liste des personnes présentes aident au travail en équipe, mais ne sont pas des preuves.
- **Les droits fins** : toute personne qui peut écrire dans le dossier peut tout modifier, et même supprimer les fichiers.
- **La confidentialité des fichiers** : ils ne sont pas chiffrés. Toute personne qui peut lire le dossier peut lire le planning.
- **La copie locale** : le navigateur de chaque utilisateur garde ses propres modifications, son nom et ses plannings récents. Sur un PC partagé, utilisez des sessions Windows séparées.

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

PlanWil enregistre dans le dossier le nom saisi par chaque utilisateur, avec la date de ses 300 dernières modifications. Ces noms apparaissent dans le journal, dans la liste des personnes présentes, et sur les exports si vous gardez l'option **Nom de la personne**. Informez-en les utilisateurs si votre organisation le demande.

## Contrôle fait pour la version 1.0.0

Décembre 2026, par relecture du code et tests automatiques. Ce n'est pas un audit par un organisme indépendant.

- **Corrigé** : une date absurde ou des jours travaillés invalides dans un fichier falsifié pouvaient bloquer la page.
- **Corrigé** : certaines valeurs du journal n'étaient pas contrôlées.
- **Ajouté** : la politique de sécurité de la page, l'empreinte des versions publiées, et des versions figées pour les outils de publication GitHub.
- **Bibliothèques** : HTM 3.1.1 et la version de Preact qu'il contient, identiques à celles publiées sur npm. La faille CVE-2026-22028 de Preact ne concerne pas cette version, plus ancienne que les versions touchées.

## Signaler une faille

Voir [SECURITY.md](https://github.com/abarthau/PlanWil/blob/main/SECURITY.md).
