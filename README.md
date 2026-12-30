# MARS 2032
*EP1. ELON’s Hope: The Last Departure*

[English](#english) · [Français](#français)

![A town on Mars, drawn by the game](apercu.jpg)

## English

Lay tracks, build a town on Mars, and keep the lights on until morning.

**[Download for Android](https://github.com/lrochetta/elon2032-android/releases/latest/download/MARS-2032.apk)** · version 2.4.1 · 4 MB · Android 8 or later

[Try it on iPad](https://github.com/lrochetta/elon2032-android/releases/latest/download/Mars2032.swiftpm.zip) · [What’s new, and checksums](https://github.com/lrochetta/elon2032-android/releases/latest)

| | |
|---|---|
| **Story** | A prologue, nine chapters, choices to make. You learn as you play |
| **Free Play** | A new valley, set up your way. About 30 minutes |
| **Night of the Day** | One town, one night, the same for everyone. Two minutes, then somebody to challenge |
| **Seven Nights** | Hold for a week |

The whole game is in the app: it plays without a network, without an account and without ads. Your games stay on the device, encrypted: see [Privacy](PRIVACY.md).

**Thirteen languages**: English, French, Brazilian Portuguese, Spanish, German, Dutch, Russian, Arabic, Hebrew, Chinese, Thai, Vietnamese and Khmer. The game opens in the language of your device; “Options”, then “Language”, picks another one. It is written in French. The other languages were translated and reread by AI, and no native speaker has checked them yet: if a sentence sounds wrong, [tell us](https://github.com/lrochetta/elon2032-android/issues).

### Install on Android

1. Tap “Download for Android” on your phone, then open the file.
2. Android asks whether your browser may install apps: accept. It may also warn you that it does not know this one, because it does not come from the Play Store.
3. Open “MARS 2032”.

The game was called ELON 2032 until version 2.1.3. It is the same app: the new one installs over the old one and keeps your games.

**Updating.** From version 2.3.0 on, the game fetches its new versions by itself when it opens, then Android asks for your agreement. Once it is installed, tap “Open”. The first time, Android also takes you to its settings: allow MARS 2032 to install apps, it installs nothing but itself. An older version is updated by hand: download the new one and install it over the old one. Either way your games stay. Uninstalling the game erases them. To keep them somewhere else, see “Keep your games safe” below.

When there is a network, the app reads [version.json](version.json) on this page to know which version is out and whether yours may still be played, each time it opens or comes back to the screen. A newer one is fetched from here. It asks for nothing else.

### Try it on iPad

You need iPadOS 18 or later, and [Swift Playground](https://apps.apple.com/app/swift-playground/id908519492), Apple’s free app.

**On iPadOS 27**, Swift Playground 4.7 cannot start any app on some iPads (“Preview paused”, “Prewarm failed”). The fault is in Swift Playground, not in the game, and Apple has given no remedy. Update the iPad, create an empty app in Swift Playground and tap ▶: if it does not open, the game will not open either.

1. Download [Mars2032.swiftpm.zip](https://github.com/lrochetta/elon2032-android/releases/latest/download/Mars2032.swiftpm.zip) on the iPad. In Files, tap the archive to unpack it.
2. Open `Mars2032.swiftpm` with Swift Playground.
3. Tap ▶ to start the game.

The iPad builds the app itself from this folder. It is a trial, not yet an app to install: export the games you care about, nothing says yet that they stay from one start to the next.

### Challenge somebody

At the end of a night, the game prepares a picture and a message, and hands both to the app of your choice. Some apps keep only the picture: the message is already copied, just paste it. Whoever receives it copies it whole, opens “Night of the Day” or “Seven Nights”, taps “I got a challenge” and pastes it there.

### Show your town

In the pause, “Share my colony”: a picture of the town, its name and its figures, in three shapes. “Save picture” asks where to put it: a folder on Android, your photos or Files on an iPad.

### Keep your games safe

**Take them elsewhere.** “Saves”, then “Export everything”, gives a single file. On the other device: “Saves”, “Import a file”, then “Restore all”. It needs version 2.1.0 or later there: update the game first. This is also the way from games started on the website to the app. “Export”, beside a game, takes that one along, with your sky, your notebook, your records, the challenges you received and your signature.

**The backup copy, on Android.** “Saves”, then “Choose a location”: a folder of the phone, or the one of Drive, Dropbox or Nextcloud if it is installed. The game writes the same file again at each pause, and says when it has done so. After that, Drive or Dropbox sends it, when it decides to. Use one file per device: if the game sees the games of another device in its file, it leaves the file alone and says so.

**Uninstalling, changing phones.** On the new one, “Choose a location” creates another file. To get your games back: “Import a file”, and choose the old one.

### Check the file

Each version gives the SHA-256 checksum of its two files. The APK is signed, and the SHA-256 fingerprint of its certificate will not change:

`c6aa9b864c80a4c93448c2e5900736913f14ea7edd1b5dd295456a79ff5dc193`

### What has been tried

Both packages have been played without a network, in the browser of a computer set up like the one of an app. They have not run on a phone or on an iPad yet. Neither the update that the game fetches by itself nor the backup copy in a real folder of Drive, Dropbox or Nextcloud has been tried on a phone.

The game is neither made nor approved by the people and brands it talks about. © 2026 Melachim Game Studio Bahia, all rights reserved.

## Français

Tracez des pistes, bâtissez une ville sur Mars, et gardez les lumières allumées jusqu’au matin.

**[Télécharger pour Android](https://github.com/lrochetta/elon2032-android/releases/latest/download/MARS-2032.apk)** · version 2.4.1 · 4 Mo · Android 8 ou plus récent

[Essayer sur iPad](https://github.com/lrochetta/elon2032-android/releases/latest/download/Mars2032.swiftpm.zip) · [Nouveautés et empreintes](https://github.com/lrochetta/elon2032-android/releases/latest)

| | |
|---|---|
| **Histoire** | Un prologue, neuf chapitres, des choix. On apprend en jouant |
| **Mode libre** | Une vallée neuve, réglée par vous. Environ 30 minutes |
| **Nuit du jour** | Une ville, une nuit, la même pour tout le monde. Deux minutes, puis quelqu’un à défier |
| **Sept nuits** | Tenir une semaine |

Tout le jeu est dans l’application : il se joue sans réseau, sans compte et sans publicité. Vos parties restent sur l’appareil, chiffrées : voyez la page [Vie privée](PRIVACY.md#français).

**Treize langues** : anglais, français, portugais du Brésil, espagnol, allemand, néerlandais, russe, arabe, hébreu, chinois, thaï, vietnamien et khmer. Le jeu s’ouvre dans celle de votre appareil ; « Options », puis « Langue », en choisit une autre. Il est écrit en français. Les autres langues sont traduites et relues par des IA, et personne dont c’est la langue ne les a encore vérifiées : si une phrase sonne faux, [dites-le](https://github.com/lrochetta/elon2032-android/issues).

### Installer sur Android

1. Touchez « Télécharger pour Android » sur votre téléphone, puis ouvrez le fichier reçu.
2. Android demande si votre navigateur peut installer des applications : acceptez. Il peut aussi prévenir qu’il ne connaît pas celle-ci, car elle ne vient pas du Play Store.
3. Ouvrez « MARS 2032 ».

Le jeu s’appelait ELON 2032 jusqu’à la version 2.1.3. C’est la même application : la nouvelle s’installe par-dessus l’ancienne et garde vos parties.

**Mettre à jour.** Depuis la version 2.3.0, le jeu va chercher lui-même ses nouvelles versions en s’ouvrant, puis Android vous demande votre accord. Une fois installée, touchez « Ouvrir ». La première fois, Android vous emmène aussi dans ses réglages : autorisez MARS 2032 à installer des applications, il n’installe que lui-même. Une version plus ancienne se met à jour à la main : téléchargez la nouvelle et installez-la par-dessus. Dans les deux cas, vos parties restent. Désinstaller le jeu les efface. Pour les garder ailleurs, voyez « Mettre ses parties à l’abri », plus bas.

Quand il y a du réseau, l’application lit [version.json](version.json) sur cette page pour savoir quelle version est sortie et si la vôtre peut encore jouer, chaque fois qu’elle s’ouvre ou revient à l’écran. Une plus récente est prise ici. Elle ne demande rien d’autre.

### Essayer sur iPad

Il faut iPadOS 18 ou plus récent, et [Swift Playground](https://apps.apple.com/app/swift-playground/id908519492), l’application gratuite d’Apple.

**Sous iPadOS 27**, Swift Playground 4.7 n’arrive à lancer aucune application sur une partie des iPad (« Preview paused », « Prewarm failed »). C’est une panne de Swift Playground, pas du jeu, et Apple n’a pas donné de remède. Mettez l’iPad à jour, créez une application vide dans Swift Playground et touchez ▶ : si elle ne s’ouvre pas, le jeu ne s’ouvrira pas non plus.

1. Téléchargez [Mars2032.swiftpm.zip](https://github.com/lrochetta/elon2032-android/releases/latest/download/Mars2032.swiftpm.zip) sur l’iPad. Dans Fichiers, touchez l’archive pour la décompresser.
2. Ouvrez `Mars2032.swiftpm` avec Swift Playground.
3. Touchez ▶ pour lancer le jeu.

L’iPad fabrique lui-même l’application à partir de ce dossier. C’est un essai, pas encore une application à installer : exportez les parties auxquelles vous tenez, rien ne dit encore qu’elles restent d’un lancement à l’autre.

### Défier quelqu’un

À la fin d’une nuit, le jeu prépare une image et un message, et confie les deux à l’application de votre choix. Certaines ne gardent que l’image : le message est alors déjà copié, il suffit de le coller. Qui le reçoit le copie en entier, ouvre « Nuit du jour » ou « Sept nuits », touche « J’ai reçu un défi » et l’y colle.

### Montrer sa ville

Dans la pause, « Publier ma colonie » : une image de la ville, son nom et ses chiffres, en trois formats. « Garder l’image » demande où la mettre : un dossier sur Android, vos photos ou Fichiers sur un iPad.

### Mettre ses parties à l’abri

**Les emmener ailleurs.** Sauvegardes, puis « Tout emporter », donne un seul fichier. Sur l’autre appareil : Sauvegardes, « Importer un fichier », puis « Tout reprendre ». Il faut y avoir la version 2.1.0 ou une plus récente : mettez d’abord le jeu à jour. C’est aussi le chemin des parties commencées sur le site vers l’application. « Exporter », à côté d’une partie, emporte celle-là, avec votre ciel, votre carnet, vos records, vos défis reçus et votre signature.

**La copie de secours, sur Android.** Sauvegardes, puis « Choisir l’endroit » : un dossier du téléphone, ou celui de Drive, Dropbox ou Nextcloud s’il est installé. Le jeu y réécrit le même fichier à chaque pause et dit quand il l’a fait. Ensuite, c’est Drive ou Dropbox qui l’envoie, quand il le décide. Prenez un fichier par appareil : si le jeu voit dans le sien les parties d’un autre, il n’y touche plus et le dit.

**Désinstaller, changer de téléphone.** Sur le nouveau, « Choisir l’endroit » crée un autre fichier. Pour retrouver vos parties : « Importer un fichier », et choisissez l’ancien.

### Vérifier le fichier

Chaque version donne l’empreinte SHA-256 de ses deux fichiers. L’APK est signé, et l’empreinte SHA-256 de son certificat ne changera pas :

`c6aa9b864c80a4c93448c2e5900736913f14ea7edd1b5dd295456a79ff5dc193`

### Où en est l’essai

Les deux paquets ont été joués sans réseau, dans un navigateur d’ordinateur réglé comme celui d’une application. Ils n’ont encore tourné ni sur un téléphone, ni sur un iPad. Ni la mise à jour que le jeu va chercher lui-même, ni la copie de secours dans un vrai dossier de Drive, Dropbox ou Nextcloud n’ont été essayées sur un téléphone.

Le jeu n’est ni fait ni approuvé par les personnes et les marques dont il parle. © 2026 Melachim Game Studio Bahia, tous droits réservés.
