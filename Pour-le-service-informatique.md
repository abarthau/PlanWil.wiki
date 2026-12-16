Cette page répond aux questions habituelles avant une mise à disposition en entreprise.

## En bref

| Question | Réponse |
| --- | --- |
| Que faut-il installer ? | Rien. Un fichier HTML ouvert par Edge ou Chrome. |
| Y a-t-il un serveur ? | Non. Les données sont des fichiers JSON dans un dossier partagé. |
| Faut-il des droits d'administrateur ? | Non. |
| Accès à Internet ? | Un seul, facultatif : la recherche de mise à jour, quand l'utilisateur clique. |
| Données envoyées à l'extérieur ? | Aucune. |
| Comptes et mots de passe ? | Aucun. Le nom affiché est déclaratif. |
| Licence | MIT, code source public. |

## Droits nécessaires

Les utilisateurs doivent pouvoir **lire, créer, modifier et supprimer** des fichiers dans le dossier choisi. La suppression sert à limiter le nombre de sauvegardes. PlanWil n'écrit que dans le sous-dossier `PlanWil-donnees`.

Pour un planning en lecture seule, il n'y a pas de mode prévu : diffusez un export PDF ou PNG.

## Réglages du navigateur

PlanWil utilise l'accès aux fichiers du navigateur (File System Access API). L'utilisateur choisit un dossier, et le navigateur lui demande d'autoriser la modification.

Si cet accès est bloqué par une stratégie d'entreprise, PlanWil ne peut pas enregistrer. Les stratégies concernées dans Edge et Chrome portent sur l'écriture de fichiers par les sites (leur nom commence par `FileSystemWrite` ou `DefaultFileSystemWrite`). La page étant ouverte depuis un fichier, son adresse commence par `file://`.

## Accès réseau

La recherche de mise à jour contacte `api.github.com`, puis `raw.githubusercontent.com` si besoin. Si ces adresses sont bloquées, PlanWil l'indique et tout le reste fonctionne.

## Sécurité

- Les droits sont ceux du partage : qui peut écrire dans le dossier peut modifier tout le planning.
- Le journal et les noms sont une aide au travail en équipe, pas une preuve : rien n'empêche de saisir un autre nom ou de modifier les fichiers à la main.
- Les fichiers ne sont pas chiffrés. Protégez le dossier comme vos autres documents.
- Une copie de travail reste dans le navigateur de chaque utilisateur. Elle disparaît si les données du navigateur sont effacées.

## Sauvegarde

Incluez le dossier dans vos sauvegardes habituelles. PlanWil garde en plus ses propres copies : voir [Exports et sauvegardes](Exports-et-sauvegardes).

## Déployer et mettre à jour

Placez une seule copie de `PlanWil.html` sur le partage, et un raccourci vers elle sur les postes. Pour mettre à jour, remplacez ce fichier. Tout le monde doit utiliser la même version : une version plus ancienne ignore les informations qu'elle ne connaît pas, comme les macro-activités.
