# Pa2Son

Un lecteur Spotify léger pour Windows, avec tes statistiques d'écoute, des fonds de couleur au choix et les réglages de Voicemeeter Banana dans la même fenêtre.

### [⬇ Télécharger Pa2Son pour Windows](https://github.com/Pa2Claude/Pa2Son/releases/latest/download/Pa2Son-Installation.exe)

Windows 10 ou 11 (64 bits), compte **Spotify Premium** obligatoire. L'installateur pèse moins de 1 Mo et ne demande pas les droits administrateur.

![L'accueil de Pa2Son](images/accueil.png)

*Les images de cette page montrent un compte de démonstration : artistes, titres et chiffres sont inventés.*

## Sommaire

- [C'est quoi ?](#cest-quoi-)
- [Installer](#installer)
- [Première ouverture, pas à pas](#première-ouverture-pas-à-pas)
- [Écouter](#écouter)
- [Statistiques](#statistiques)
  - [Retrouver toutes tes années d'écoute](#retrouver-toutes-tes-années-découte)
- [Fonds et couleurs](#fonds-et-couleurs)
- [Le son, avec ou sans Voicemeeter](#le-son-avec-ou-sans-voicemeeter)
- [Raccourcis clavier](#raccourcis-clavier)
- [Mises à jour](#mises-à-jour)
- [Vie privée](#vie-privée)
- [Un problème ?](#un-problème-)
- [Désinstaller](#désinstaller)

## C'est quoi ?

Pa2Son remplace l'app Spotify sur ton PC. La musique sort directement de Pa2Son : l'app Spotify n'a pas besoin d'être ouverte, ni même installée. Tu gardes ton compte, tes playlists et tes titres likés, et ce que tu modifies ici se retrouve sur ton téléphone.

L'app est faite pour peser le moins possible. Quand tu réduis la fenêtre, l'interface est retirée de la mémoire au bout de 45 secondes et la musique continue. Tu retrouves la même page en rouvrant la fenêtre.

## Installer

1. Télécharge [`Pa2Son-Installation.exe`](https://github.com/Pa2Claude/Pa2Son/releases/latest/download/Pa2Son-Installation.exe) et ouvre-le.
2. Windows affiche peut-être « Windows a protégé votre ordinateur ». C'est normal : l'app n'a pas de certificat payant. Clique sur **Informations complémentaires**, puis sur **Exécuter quand même**.
3. Ton antivirus peut vouloir examiner l'app, parfois pendant quelques minutes. Laisse-le finir.
4. Pa2Son s'installe et s'ouvre. Tu as un raccourci sur le bureau et un dans le menu Démarrer.

## Première ouverture, pas à pas

Compte quelques minutes, une seule fois par PC. Chaque étape est aussi expliquée dans l'app.

### 1. Connecter ton compte Spotify

Spotify demande que chacun crée sa propre « app développeur ». C'est gratuit et il n'y a rien à programmer, juste un formulaire à remplir.

1. Ouvre le [tableau de bord Spotify for Developers](https://developer.spotify.com/dashboard), connecte-toi avec ton compte Spotify et clique sur **Create app**.
2. Nom et description : ce que tu veux, par exemple « Pa2Son ».
3. Dans **Redirect URIs**, colle exactement cette adresse, puis clique sur **Add** :

   ```
   http://127.0.0.1:8888/callback
   ```

4. Coche **Web API** et **Web Playback SDK**, accepte les conditions et enregistre.
5. Copie le **Client ID** affiché sur la page de ton app, colle-le dans Pa2Son et clique sur **Se connecter**.
6. Ton navigateur s'ouvre : accepte, puis reviens dans Pa2Son.

Déjà fait sur un autre PC ? Ne recrée rien : ouvre la même app sur le tableau de bord et reprends son Client ID.

### 2. Activer le lecteur

Pa2Son joue la musique avec **Spotify Soloist**, le lecteur officiel de Spotify sans fenêtre. Pa2Son le télécharge tout seul, il lui faut seulement une clé gratuite.

1. Ouvre la [page Soloist du tableau de bord](https://developer.spotify.com/dashboard/soloist).
2. Génère une clé et copie-la.
3. Colle-la dans Pa2Son et enregistre.

### 3. Relier le lecteur à ton compte

Ouvre Spotify sur ton téléphone, touche l'icône des appareils et choisis **Pa2Son**. Une seule fois suffit : ensuite, tout se lance depuis le PC.

## Écouter

| Page | Ce que tu y trouves |
|---|---|
| **Accueil** | Les sorties récentes de tes artistes, tes mix, tes dernières écoutes et tes playlists |
| **Recherche** | Titres, artistes, albums et playlists publiques |
| **Bibliothèque** | Tes playlists, tes albums et tes artistes |
| **Titres likés** | Toute la liste d'un coup, avec tri et recherche |
| **Écoutés récemment** | Tes dernières écoutes, tous appareils confondus |
| **File d'attente** | Ce qui arrive ensuite |

À savoir aussi :

- **Clic droit sur un titre :** l'ajouter à la file d'attente ou à une playlist, ouvrir l'artiste ou l'album, ou lancer un mix du même style.
- **Mix du même style :** Pa2Son enchaîne sur des titres proches, sans te remettre plusieurs versions du même morceau.
- **Playlists :** tu peux les créer, les remplir, changer leur image et les supprimer directement ici.
- **Artistes :** toute la discographie, y compris les albums où l'artiste est invité.
- **Autres appareils :** si la musique joue sur ton téléphone, Pa2Son l'affiche et peut la mettre en pause ou changer de titre.

## Statistiques

![La page Statistiques](images/statistiques.png)

La page **Statistiques** est dans le menu, juste au-dessus de Réglages. Choisis une période (7 jours, 30 jours, 12 mois, tout, ou une année précise) et tu obtiens :

- ton temps d'écoute, ton nombre d'écoutes et l'évolution par rapport à la période d'avant ;
- un graphique du temps passé par jour, par semaine, par mois ou par année ;
- tes artistes, tes titres et tes albums les plus écoutés ;
- les jours et les heures où tu écoutes le plus ;
- ta série de jours d'affilée, ton record, le titre passé en boucle, tes découvertes et les titres zappés.

![Classements et heures d'écoute](images/statistiques-2.png)

**Comment c'est compté**

- Une écoute compte à partir de 30 secondes, ou de la moitié du titre s'il est très court. En dessous, c'est un titre passé.
- Sur ce PC, le temps est celui que tu as vraiment écouté : les pauses et les avances rapides ne comptent pas. Pour ce que tu écoutes ailleurs, il est estimé d'après l'historique de Spotify.
- Les chiffres commencent quand tu installes Pa2Son. Spotify ne donne que tes 50 dernières écoutes : Pa2Son les reprend, puis complète régulièrement avec celles de ton téléphone. Si tu écoutes plus de 50 titres ailleurs sans ouvrir Pa2Son, les plus anciens manqueront. Pour avoir aussi tes années passées, importe ton historique complet : c'est expliqué juste après.

**Tes tops selon Spotify**

En bas de la page, tu peux aussi voir tes artistes et titres préférés calculés par Spotify, sur 4 semaines, 6 mois ou 1 an. Si Pa2Son affiche un bouton **Autoriser**, clique dessus et accepte dans ton navigateur : c'est à faire une fois.

### Retrouver toutes tes années d'écoute

Spotify garde la liste de tout ce que tu as écouté depuis la création de ton compte, et te l'envoie si tu la demandes. Pa2Son sait lire ce fichier : tes statistiques couvrent alors toutes ces années, et tu peux les regarder année par année.

1. Dans Pa2Son, ouvre **Statistiques** (ou **Réglages → Statistiques**) et clique sur **Demander à Spotify**. La page de confidentialité de ton compte s'ouvre dans ton navigateur.
2. Dans la partie « Télécharger tes données », coche seulement **Historique de streaming étendu** et envoie la demande. Attention, « Données du compte » est un autre fichier, trop court pour Pa2Son.
3. Spotify t'envoie un e-mail : confirme la demande.
4. Attends le deuxième e-mail, qui te dit que le fichier est prêt. Ça peut prendre plusieurs jours, parfois plusieurs semaines.
5. Télécharge le fichier ZIP, reviens dans Pa2Son et clique sur **Choisir le fichier**. Pas besoin de l'ouvrir avant.

Bon à savoir :

- Une écoute déjà comptée par Pa2Son n'est pas ajoutée une deuxième fois. Tu peux donc importer un fichier plus récent quand tu veux.
- Le fichier de Spotify contient aussi des adresses IP, des pays et des noms d'appareils. Pa2Son ne les garde pas : il enregistre seulement la date, la durée, le titre, l'artiste et l'album. Les podcasts sont ignorés.
- Ce fichier ne contient pas les pochettes. Pa2Son les demande à Spotify au fur et à mesure, pour les titres que tu regardes.
- Chaque PC garde ses propres statistiques : pour les avoir sur un deuxième PC, importe le même fichier là-bas.

Tout est gardé dans un fichier sur ton PC. Tu peux arrêter le comptage ou tout effacer dans **Réglages → Statistiques**.

## Fonds et couleurs

![Six fonds différents, en sombre et en clair](images/fonds.png)

Tout se règle dans **Réglages → Apparence**, et chaque réglage est indépendant des autres :

- **Thème :** clair, sombre, ou comme Windows.
- **Fond :** la couleur de toute la fenêtre. Au choix, la pochette du titre en cours, une couleur unie, neuf dégradés (Brume, Océan, Aurore, Crépuscule, Lavande, Forêt, Cerise, Minuit, Sable), ou **Le tien** avec deux couleurs que tu choisis. L'intensité se règle, et les couleurs sont adoucies toutes seules pour que les textes restent lisibles.
- **Couleur :** celle des bordures et des boutons, avec une roue des couleurs ou un code précis.
- **Couleur de la pochette :** les bordures et les boutons suivent la musique en cours.

![Le choix du fond dans les réglages](images/reglages.png)

## Le son, avec ou sans Voicemeeter

[Voicemeeter Banana](https://vb-audio.com/Voicemeeter/banana.htm) est une table de mixage pour Windows. Elle n'est **pas nécessaire** : Pa2Son regarde si elle est là et s'adapte.

| | Avec Voicemeeter Banana | Sans Voicemeeter |
|---|---|---|
| **La musique sort** | sur la bande de ton choix | sur la sortie de son de Windows |
| **Page Son** | bandes, volumes, effets et préréglages | volume de chaque app |
| **Pistes d'app** | choisis vers quelle bande part le son de chaque app | règle le volume de chaque app |
| **Au lancement** | peut ouvrir Voicemeeter s'il est fermé | rien à faire |

Tu installes Voicemeeter plus tard ? Relance Pa2Son, ses réglages apparaîtront.

## Raccourcis clavier

| Touche | Action |
|---|---|
| Touches multimédia (lecture, suivant, précédent) | Contrôlent Pa2Son partout, même fenêtre réduite |
| <kbd>PageDown</kbd> | Titre suivant, depuis n'importe quelle app |
| <kbd>PageUp</kbd> | Titre précédent, depuis n'importe quelle app |

Tant que PageUp et PageDown sont pris par Pa2Son, ils ne font plus défiler les pages dans tes autres apps. Tu peux les libérer dans **Réglages → Raccourcis clavier**.

## Mises à jour

Tu n'as rien à faire. Au lancement, puis toutes les six heures, Pa2Son regarde ici si une version plus récente existe. Si oui, il la télécharge, vérifie sa signature et l'installe. Une musique en cours n'est jamais coupée.

Pour vérifier tout de suite : **Réglages → Mises à jour → Vérifier**. Le détail de chaque version est sur la [page des versions](https://github.com/Pa2Claude/Pa2Son/releases).

## Vie privée

- Pa2Son ne parle qu'à **Spotify**, et à **GitHub** pour les mises à jour. Il n'y a ni compte Pa2Son, ni publicité, ni mesure d'audience.
- Tes **statistiques d'écoute** restent dans un fichier sur ton PC. Pa2Son ne les envoie à personne. L'historique que tu importes est lu sur ton PC, lui aussi.
- Ta **connexion Spotify** reste sur ton PC, chiffrée par Windows. Tu tapes ton mot de passe sur le site de Spotify, jamais dans Pa2Son.
- Tu peux retirer l'accès à tout moment depuis la page [Applications](https://www.spotify.com/account/apps/) de ton compte Spotify.

## Un problème ?

<details>
<summary><b>Windows ou mon antivirus bloque l'installation</b></summary>

L'app n'a pas de certificat payant, donc Windows ne la connaît pas. Clique sur **Informations complémentaires**, puis **Exécuter quand même**. Si ton antivirus l'examine, attends qu'il ait fini, puis relance. Télécharge toujours Pa2Son depuis cette page.
</details>

<details>
<summary><b>La connexion à Spotify affiche une erreur</b></summary>

- Vérifie que le Client ID est copié en entier : 32 lettres et chiffres.
- Vérifie que l'adresse `http://127.0.0.1:8888/callback` est bien enregistrée dans ton app Spotify, au caractère près : `http` et pas `https`, `127.0.0.1` et pas `localhost`.
</details>

<details>
<summary><b>Rien ne joue</b></summary>

- Il faut un compte Spotify **Premium**.
- As-tu choisi **Pa2Son** une fois dans la liste des appareils de ton téléphone ?
- Avec Voicemeeter, regarde dans **Réglages → Audio** vers quelle bande part la musique, et vérifie que cette bande n'est pas coupée.
</details>

<details>
<summary><b>Une page dit que Spotify a reçu trop de demandes</b></summary>

Spotify limite le nombre de demandes de chaque app développeur. Attends un peu et réessaie : la musique en cours continue.
</details>

<details>
<summary><b>Certains titres de mes playlists sont grisés</b></summary>

Ce sont des fichiers locaux, ajoutés depuis un ordinateur dans l'app Spotify. Le lecteur ne peut pas les jouer : Pa2Son les passe.
</details>

<details>
<summary><b>Mes statistiques sont vides ou incomplètes</b></summary>

Elles commencent à l'installation de Pa2Son, et chaque PC garde les siennes. Pour ajouter tes années passées, [importe ton historique Spotify](#retrouver-toutes-tes-années-découte). Vérifie aussi que **Réglages → Statistiques → Compter mes écoutes** est activé.
</details>

<details>
<summary><b>L'import de mon historique ne marche pas</b></summary>

- « C'est le petit export de Spotify » : tu as demandé « Données du compte ». Refais une demande en cochant **Historique de streaming étendu**.
- « Ce fichier ZIP est abîmé ou incomplet » : le téléchargement s'est arrêté en route. Télécharge-le à nouveau depuis l'e-mail de Spotify.
- « Aucune écoute dans ce fichier » : vérifie que tu as choisi le ZIP envoyé par Spotify.
</details>

<details>
<summary><b>Je veux que Pa2Son s'ouvre avec Windows</b></summary>

Active **Réglages → Démarrage → Lancer Pa2Son au démarrage de Windows**.
</details>

## Désinstaller

**Paramètres Windows → Applications → Applications installées → Pa2Son → Désinstaller.** On te demande si tu veux aussi supprimer tes réglages, tes statistiques et ta connexion Spotify de ce PC. Réponds non si tu comptes le réinstaller.

---

Projet personnel, sans lien avec Spotify AB ni VB-Audio. Spotify et Voicemeeter sont des marques de leurs propriétaires.
