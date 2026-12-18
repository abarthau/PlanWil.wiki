Cette page dit précisément quelles données PlanWil enregistre, où, sous quelle forme, et comment les effacer.

## L'essentiel

- **Tout reste chez vous.** Le planning est un ensemble de fichiers dans le dossier que vous choisissez, sur votre réseau ou votre PC.
- **Rien n'est envoyé sur Internet** : ni noms, ni projets, ni images, ni statistiques. Il n'y a ni serveur, ni compte, ni cookie, ni publicité.
- **Un seul accès à Internet existe** : lire sur GitHub le numéro de la dernière version. Il se désactive dans **Réglages**, **À propos**.
- **La sécurité du planning est celle du dossier.** Les fichiers ne sont pas chiffrés : qui peut lire le dossier peut lire le planning.

```
  PC de Marie                    Dossier partagé                   PC de Paul
 ┌──────────────┐          ┌──────────────────────────┐          ┌──────────────┐
 │ Edge, Chrome │ ───────► │ PlanWil-donnees          │ ◄─────── │ Edge, Chrome │
 │ PlanWil.html │ ◄─────── │  poste-marie… poste-paul…│ ───────► │ PlanWil.html │
 └──────┬───────┘          └──────────────────────────┘          └──────────────┘
        │
        └──► GitHub : « quelle est la dernière version ? » (facultatif, sans aucune donnée du planning)
```

## Ce qui est enregistré, et où

| Donnée | Où | Sous quelle forme |
| --- | --- | --- |
| Projets, activités, dates, liens, notes, avancement, commentaires de revue | Dossier partagé, fichiers `poste-….json` | Texte |
| Nom de chaque utilisateur | Dossier partagé, dans son fichier `poste-….json` | Texte, tel que saisi |
| Journal : qui a changé quoi, et quand, avec les valeurs d'avant et d'après (textes, notes et photos compris) | Dossier partagé, dans le même fichier | Les 300 dernières modifications de chaque poste |
| Photos du moyen et des projets | Dossier partagé, à l'intérieur des fichiers `poste-….json` | Image réduite à 160 × 160 pixels |
| Logo | Au même endroit | Image réduite à 480 × 200 pixels au plus |
| Personnes présentes | Dossier partagé, `present-….json` | Nom de l'utilisateur ; le fichier s'efface à la fermeture |
| Liste des [dossiers de travail partagés](Dossiers-partages) | À côté de `PlanWil.html`, fichier `PlanWil-partages.css` | Nom et emplacement du dossier, nom de la personne qui l'a partagé |
| Copies de sauvegarde | Dossier partagé, `sauvegardes` | Le planning complet, images comprises. Les copies automatiques contiennent aussi le nom de la personne dont le poste a fait la copie |
| Modèles PowerPoint | Dossier partagé, `modeles` | Le fichier d'origine, sans changement |
| Votre nom, vos préférences, vos exports favoris | Votre navigateur | Base locale du navigateur |
| Mots ajoutés au correcteur | Votre navigateur | Texte |
| Liste de vos plannings récents | Votre navigateur | Nom du dossier, du moyen et des projets, photo du moyen |
| Copie de travail de vos propres modifications | Votre navigateur | Pour ne rien perdre si le réseau coupe |
| Fichiers exportés | Là où votre navigateur range ses téléchargements | Excel, PowerPoint, PDF, image, CSV ou agenda |

Dans l'exemple, ou tant que vous n'avez pas choisi de dossier, rien n'est enregistré : fermer la page efface tout.

## Comment le planning est stocké

Il n'y a pas de base de données. Le planning est écrit en JSON, un format texte que le Bloc-notes peut ouvrir.

1. Le planning est découpé en petites valeurs : le nom d'une activité, sa date de début, sa durée…
2. Chaque valeur porte la date et l'heure de sa dernière modification.
3. Chaque poste écrit **uniquement dans son propre fichier**. Il lit ceux des autres.
4. PlanWil réunit ces fichiers : pour chaque valeur, la plus récente l'emporte.

Exemple, pour une activité « Conception » de 8 jours modifiée par Marie :

```
"user": "Marie",
"data": {
  "t:k3x9.name": [1797450000000, "Conception"],
  "t:k3x9.dur":  [1797450000000, 8]
}
```

Deux personnes n'écrivent donc jamais dans le même fichier : pas de verrou, et pas de fichier abîmé par deux écritures simultanées. Le format complet est décrit dans [Pour les développeurs](Pour-les-developpeurs).

### Les images

Une photo ou un logo est réduit et redessiné par votre navigateur, puis inscrit dans le planning, sous forme de texte. Le fichier d'origine n'est ni copié ni modifié.

1. **Réduire et redessiner.** Le navigateur ouvre l'image sur votre poste et en peint une petite copie : 160 × 160 pixels pour une photo, 480 × 200 au plus pour un logo. Seuls les points de couleur passent dans la copie. Les informations cachées du fichier, comme le lieu et la date de prise de vue, ne sont **pas** conservées.
2. **Transformer en texte.** Une image est une suite de nombres, et des nombres peuvent s'écrire avec des lettres. Le navigateur convertit la petite copie en caractères ordinaires, avec une méthode standard nommée Base64. Pour l'afficher, il fait la conversion inverse.

Dans le fichier du planning, une photo ressemble donc à ceci, sur plusieurs milliers de caractères :

```
data:image/jpeg;base64,/9j/4AAQSkZJRgABAQ…
```

L'image est ainsi rangée avec le reste du planning, sans fichier séparé à perdre, et sans passer par Internet. Une image dont le texte serait trop long (environ 90 000 caractères) est refusée.

- **Ce n'est pas un chiffrement.** Toute personne qui a accès au dossier partagé peut retrouver l'image.
- **La réduction est définitive.** La photo d'origine ne peut pas être reconstituée : gardez votre fichier.

Un modèle PowerPoint, lui, est copié tel quel. Vérifiez ce qu'il contient avant de l'ajouter.

### Ce qui n'est pas effacé tout de suite

- Le contenu d'une activité supprimée disparaît du planning, mais le journal peut encore citer son nom et garder son contenu, pour permettre de la rétablir, et les sauvegardes la contiennent jusqu'à leur remplacement.
- La base d'activités garde le nom, la durée et les notes des activités supprimées, pour les proposer de nouveau. Pour ne plus voir une proposition : cliquez sur l'état du planning, tout en bas à gauche, puis **Activités enregistrées**. Elle est alors masquée, mais reste dans le fichier.

## Ce qui reste dans votre navigateur

PlanWil utilise la base locale du navigateur (IndexedDB), propre à votre session Windows et à ce navigateur. Elle n'est pas synchronisée avec votre compte Microsoft ou Google.

Pour l'effacer : **Menu**, **Réglages**, **À propos**, **Effacer mes données de ce navigateur…**. Le dossier partagé n'est pas touché.

**À savoir** : le navigateur range au même endroit les données de toutes les pages ouvertes depuis un fichier (adresse en `file://`). Un autre fichier HTML, ouvert sur le même PC avec le même navigateur, pourrait donc lire ce que PlanWil y garde. N'ouvrez pas de fichier HTML dont vous ignorez la provenance. Le service informatique peut supprimer ce risque : voir [Pour le service informatique](Pour-le-service-informatique).

## Ce qui passe par Internet

| Quand | Adresse | Ce qui est envoyé | Ce qui est reçu |
| --- | --- | --- | --- |
| À l'ouverture, une fois par jour au plus, ou sur clic | `api.github.com` | Une demande de page, sans donnée du planning | Le numéro de la dernière version |
| Si vous cliquez sur **Mettre à jour…** ou **Voir les nouveautés** | `api.github.com`, `raw.githubusercontent.com` | La même chose | L'empreinte, le fichier `PlanWil.html`, la liste des nouveautés |

Comme tout site web, GitHub voit l'adresse IP de votre réseau et le type de navigateur. Il ne reçoit ni votre nom, ni celui de vos projets.

Pour tout couper : **Réglages**, **À propos**, décochez **Vérifier à l'ouverture de PlanWil**. PlanWil fonctionne entièrement sans Internet.

### Vérifier par vous-même

1. Ouvrez PlanWil et appuyez sur F12, puis choisissez l'onglet **Réseau**.
2. Travaillez normalement : aucune ligne vers Internet n'apparaît, sauf celle de GitHub si la vérification est active.

Le navigateur lui-même bloque toute autre adresse : la page contient une règle (CSP) qui n'autorise que les deux adresses ci-dessus. Le code source est public.

## Ce qui ne dépend pas de PlanWil

- **Les extensions et les assistants du navigateur** peuvent lire les pages ouvertes, si vous ou votre entreprise les y autorisez. PlanWil a son propre correcteur orthographique, qui n'envoie rien. Il désactive celui du navigateur et les suggestions de texte, qui peuvent envoyer ce que vous tapez à un service en ligne.
- **Un dossier synchronisé dans le cloud** (OneDrive, SharePoint…) envoie ses fichiers à ce service. Choisissez un partage interne si vos données ne doivent pas sortir.
- **Les fichiers exportés** ne sont plus protégés par les droits du dossier : faites attention à qui vous les envoyez.

## Données personnelles

PlanWil traite le **nom** saisi par chaque utilisateur, et la **date de ses modifications**. Les notes et les noms d'activités peuvent contenir d'autres données personnelles, si vous en écrivez.

Votre organisation décide de cet usage et en est responsable ; l'auteur de PlanWil n'a accès à rien. Pour limiter les données :

- un prénom, des initiales ou une fonction suffisent comme nom d'utilisateur ;
- n'écrivez ni donnée de santé, ni mot de passe, ni information confidentielle dans les notes ;
- décochez **Nom de la personne** dans les exports si ce nom n'est pas utile ;
- réduisez le nombre de sauvegardes dans **Réglages**, **Sauvegardes**.

### Effacer des données

| Pour effacer | Faire |
| --- | --- |
| Vos données dans ce navigateur | **Réglages**, **À propos**, **Effacer mes données de ce navigateur…** |
| Un planning entier | Supprimer son dossier `PlanWil-donnees` dans l'Explorateur Windows, après avoir demandé à chacun de le fermer |
| Les anciennes copies | Supprimer des fichiers du dossier `sauvegardes` |
| Un modèle PowerPoint | Supprimer le fichier dans le dossier `modeles` |
| Le nom d'une personne | Il reste dans son fichier `poste-….json` et dans les copies. Ne supprimez pas ce fichier : il contient une partie du planning. Demandez au service informatique de remplacer le nom dans le fichier, quand personne n'a le planning ouvert |

Ces suppressions ne concernent pas les sauvegardes faites par votre entreprise.

## Pour aller plus loin

- [Sécurité](Securite) : protections, limites et bonnes pratiques.
- [Pour le service informatique](Pour-le-service-informatique) : droits, réseau, installation renforcée.
