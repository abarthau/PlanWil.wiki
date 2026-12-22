Cette page répond aux questions habituelles avant une mise à disposition en entreprise.

## En bref

| Question | Réponse |
| --- | --- |
| Que faut-il installer ? | Rien. Un fichier HTML ouvert par Edge ou Chrome. |
| Y a-t-il un serveur ? | Non. Les données sont des fichiers JSON dans un dossier partagé. |
| Faut-il des droits d'administrateur ? | Non. |
| Accès à Internet ? | Un seul, facultatif : la recherche de mise à jour, sur clic et une fois par jour au plus à l'ouverture. Chaque utilisateur peut désactiver la seconde |
| Données envoyées à l'extérieur ? | Aucune. Détail : [Où sont vos données](Protection-des-donnees) |
| Cookies, traceurs, statistiques ? | Aucun. |
| Dépendances externes au chargement ? | Aucune : ni CDN, ni police, ni script distant. |
| Comptes et mots de passe ? | Aucun. Le nom affiché est déclaratif. |
| Licence | MIT, code source public. |

## Droits nécessaires

Les utilisateurs doivent pouvoir **lire, créer, modifier et supprimer** des fichiers dans le dossier choisi. La suppression sert à limiter le nombre de sauvegardes et à retirer le nom des personnes qui ferment PlanWil. Chaque poste ouvert écrit un très petit fichier de présence toutes les 20 secondes. PlanWil n'écrit que dans le sous-dossier `PlanWil-donnees`, avec deux exceptions, dans le dossier de `PlanWil.html` et sur demande d'un utilisateur : la mise à jour et la liste des [dossiers partagés](Dossiers-partages).

Pour un planning en lecture seule, il n'y a pas de mode prévu : diffusez un export PDF ou PNG.

## Réglages du navigateur

PlanWil utilise l'accès aux fichiers du navigateur (File System Access API). L'utilisateur choisit un dossier, et le navigateur lui demande d'autoriser la modification.

Si cet accès est bloqué par une stratégie d'entreprise, PlanWil ne peut pas enregistrer. Les stratégies concernées dans Edge et Chrome portent sur l'écriture de fichiers par les sites (leur nom commence par `FileSystemWrite` ou `DefaultFileSystemWrite`). La page étant ouverte depuis un fichier, son adresse commence par `file://`.

## Accès réseau

La recherche de mise à jour contacte `api.github.com`, puis `raw.githubusercontent.com` si besoin. À l'ouverture, seule la première adresse est contactée. La mise à jour directe, sur clic, télécharge `PlanWil.html` depuis la seconde, compare son empreinte SHA-256 à celle donnée par la première, puis remplace le fichier. Elle demande le droit d'écrire dans le dossier de l'outil : pour garder la main sur les versions, laissez ce dossier en lecture seule. La requête ne contient rien du planning ni de l'utilisateur ; GitHub voit seulement l'adresse IP de votre réseau, comme tout site web. Si ces adresses sont bloquées, la recherche à l'ouverture ne dit rien, celle sur clic l'indique, et tout le reste fonctionne.

## Sécurité

Les droits sont ceux du partage : qui peut écrire dans le dossier peut modifier tout le planning. Les fichiers ne sont pas chiffrés et les noms sont déclaratifs.

La page [Sécurité](Securite) détaille les protections, les limites, les bonnes pratiques et la vérification du fichier téléchargé. Les contrôles faits par GitHub avant chaque version sont dans [Tests avant publication](Tests-avant-publication).

### Les données dans le navigateur

PlanWil garde dans IndexedDB le nom de l'utilisateur, ses préférences, ses plannings récents et ses propres modifications. Chromium range ensemble les données de toutes les pages ouvertes en `file://`, dans un même profil : un autre fichier HTML ouvert localement peut les lire. Trois façons de supprimer ce risque :

- publier `PlanWil.html` sur un site intranet en **HTTPS** : PlanWil a alors son propre espace, séparé, et les données restent dans le dossier partagé. C'est la solution la plus sûre. Le fichier est statique : aucun code ne s'exécute sur le serveur ;
- ou ouvrir PlanWil dans un profil de navigateur réservé ;
- ou bloquer l'ouverture de fichiers HTML venus de l'extérieur.

En HTTP simple, l'accès au dossier ne fonctionne pas : le navigateur l'exige en HTTPS ou depuis un fichier.

### Vérifier l'absence d'envoi

La page contient une politique de sécurité (CSP) que le navigateur applique : `default-src 'none'`, et `connect-src` limité à `api.github.com` et `raw.githubusercontent.com`. Les images et les scripts distants sont refusés ; les scripts et la feuille de style de PlanWil ne sont acceptés que s'ils correspondent à leur empreinte, et Trusted Types interdit de transformer un texte en HTML ou en code. Le détail, recommandation par recommandation, est dans la [grille ANSSI](Grille-ANSSI). Seule une feuille de style du même dossier est acceptée, pour lire la liste des dossiers partagés. Vous pouvez bloquer ces deux adresses au pare-feu : tout fonctionne, sauf la recherche de mise à jour.

## Sauvegarde

Incluez le dossier dans vos sauvegardes habituelles. PlanWil garde en plus ses propres copies : voir [Exports et sauvegardes](Exports-et-sauvegardes).

## Déployer et mettre à jour

Attention : ouvert depuis un lecteur réseau (`file://serveur/…`), Edge peut ne pas afficher sa demande d'accès aux dossiers, et le planning ne s'ouvre pas. Préférez alors une copie sur chaque poste, ou une publication sur l'intranet en HTTPS.

Placez une seule copie de `PlanWil.html` sur le partage, de préférence dans un dossier en lecture seule, et un raccourci vers elle sur les postes. Pour mettre à jour, remplacez ce fichier. Dans ce cas, c'est une personne ayant le droit d'y écrire qui [partage les dossiers de travail](Dossiers-partages) ; les autres voient la liste. Tout le monde doit utiliser la même version : une version plus ancienne ignore les informations qu'elle ne connaît pas, comme les macro-activités.
