# MARS 2032
*EP1. L’espoir d’ELON : Le dernier départ*

![Une ville sur Mars, dessinée par le jeu](apercu.jpg)

Tracez des pistes, bâtissez une ville sur Mars, et gardez les lumières allumées jusqu’au matin.

**[Télécharger pour Android](https://github.com/lrochetta/elon2032-android/releases/latest/download/MARS-2032.apk)** · version 2.2.0 du 28 décembre 2026 · 4 Mo · Android 8 ou plus récent

[Essayer sur iPad](https://github.com/lrochetta/elon2032-android/releases/latest/download/Mars2032.swiftpm.zip) · [Nouveautés et empreintes](https://github.com/lrochetta/elon2032-android/releases/latest)

| | |
|---|---|
| **Histoire** | Un prologue, neuf chapitres, des choix. On apprend en jouant |
| **Mode libre** | Une vallée neuve, réglée par vous. Environ 30 minutes |
| **Nuit du jour** | Une ville, une nuit, la même pour tout le monde. Deux minutes, puis quelqu’un à défier |
| **Sept nuits** | Tenir une semaine |

Tout le jeu est dans l’application : il se joue sans réseau, sans compte et sans publicité. Vos parties restent sur l’appareil, chiffrées.

## Installer sur Android

1. Touchez « Télécharger pour Android » sur votre téléphone, puis ouvrez le fichier reçu.
2. Android demande si votre navigateur peut installer des applications : acceptez. Il peut aussi prévenir qu’il ne connaît pas celle-ci, car elle n’est pas dans le Play Store.
3. Ouvrez « MARS 2032 ».

Le jeu s’appelait ELON 2032 jusqu’à la version 2.1.3. C’est la même application : la nouvelle s’installe par-dessus l’ancienne et garde vos parties.

**Mettre à jour.** Installez la nouvelle version par-dessus l’ancienne : vos parties restent. Désinstaller le jeu les efface. Pour les garder ailleurs, voyez « Mettre ses parties à l’abri », plus bas.

Quand il y a du réseau, l’application lit [version.json](version.json) sur cette page pour savoir si sa version peut encore jouer. Elle ne demande rien d’autre.

## Essayer sur iPad

Il faut iPadOS 18 ou plus récent, et [Swift Playground](https://apps.apple.com/app/swift-playground/id908519492), l’application gratuite d’Apple.

**Sous iPadOS 27**, Swift Playground 4.7 n’arrive à lancer aucune application sur une partie des iPad (« Preview paused », « Prewarm failed »). C’est une panne de Swift Playground, pas du jeu, et Apple n’a pas donné de remède. Mettez l’iPad à jour, créez une application vide dans Swift Playground et touchez ▶ : si elle ne s’ouvre pas, le jeu ne s’ouvrira pas non plus.

1. Téléchargez [Mars2032.swiftpm.zip](https://github.com/lrochetta/elon2032-android/releases/latest/download/Mars2032.swiftpm.zip) sur l’iPad. Dans Fichiers, touchez l’archive pour la décompresser.
2. Ouvrez `Mars2032.swiftpm` avec Swift Playground.
3. Touchez ▶ pour lancer le jeu.

L’iPad fabrique lui-même l’application à partir de ce dossier. C’est un essai, pas encore une application à installer : exportez les parties auxquelles vous tenez, rien ne dit encore qu’elles restent d’un lancement à l’autre.

## Défier quelqu’un

À la fin d’une nuit, le jeu prépare une image et un message, et confie les deux à l’application de votre choix. Certaines ne gardent que l’image : le message est alors déjà copié, il suffit de le coller. Qui le reçoit le copie en entier, ouvre « Nuit du jour » ou « Sept nuits », touche « J’ai reçu un défi » et l’y colle.

## Montrer sa ville

Dans la pause, « Publier ma colonie » : une image de la ville, son nom et ses chiffres, en trois formats. « Garder l’image » la met dans vos photos.

## Mettre ses parties à l’abri

**Les emmener ailleurs.** Sauvegardes, puis « Tout emporter », donne un seul fichier. Sur l’autre appareil : Sauvegardes, « Importer un fichier », puis « Tout reprendre ». Il faut y avoir la version 2.1.0 ou une plus récente : mettez d’abord le jeu à jour. C’est aussi le chemin des parties commencées sur le site vers l’application. « Exporter », à côté d’une partie, emporte celle-là, avec votre ciel, votre carnet, vos records, vos défis reçus et votre signature.

**La copie de secours, sur Android.** Sauvegardes, puis « Choisir l’endroit » : un dossier du téléphone, ou celui de Drive, Dropbox ou Nextcloud s’il est installé. Le jeu y réécrit le même fichier à chaque pause et dit quand il l’a fait. Ensuite, c’est Drive ou Dropbox qui l’envoie, quand il le décide. Prenez un fichier par appareil : si le jeu voit dans le sien les parties d’un autre, il n’y touche plus et le dit.

**Désinstaller, changer de téléphone.** Sur le nouveau, « Choisir l’endroit » crée un autre fichier. Pour retrouver vos parties : « Importer un fichier », et choisissez l’ancien.

## Vérifier le fichier

Chaque version donne l’empreinte SHA-256 de ses deux fichiers. L’APK est signé, et l’empreinte SHA-256 de son certificat ne changera pas :

`c6aa9b864c80a4c93448c2e5900736913f14ea7edd1b5dd295456a79ff5dc193`

## Où en est l’essai

Le 28 décembre 2026, les deux paquets ont été joués sans réseau, dans un navigateur d’ordinateur réglé comme celui d’une application. Ils n’ont encore tourné ni sur un téléphone, ni sur un iPad. La copie de secours n’a été essayée avec aucun vrai dossier de Drive, Dropbox ou Nextcloud.

Le jeu n’est ni fait ni approuvé par les personnes et les marques dont il parle. © 2026 Melachim Game Studio Bahia, tous droits réservés.
