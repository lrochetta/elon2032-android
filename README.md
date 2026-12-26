# ELON 2032

![Une ville sur Mars, dessinée par le jeu](apercu.jpg)

Tracez des pistes, bâtissez une ville sur Mars, et gardez les lumières allumées jusqu’au matin.

**[Télécharger pour Android](https://github.com/lrochetta/elon2032-android/releases/latest/download/ELON-2032.apk)** · version 2.0.0 du 27 décembre 2026 · 3 Mo · Android 8 ou plus récent

[Essayer sur iPad](https://github.com/lrochetta/elon2032-android/releases/latest/download/Elon2032.swiftpm.zip) · [Nouveautés et empreintes](https://github.com/lrochetta/elon2032-android/releases/latest)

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
3. Ouvrez « ELON 2032 ».

**Mettre à jour.** Installez la nouvelle version par-dessus l’ancienne : vos parties restent. Désinstaller le jeu les efface. Pour les garder ailleurs, ouvrez Sauvegardes, puis Exporter.

Quand il y a du réseau, l’application lit [version.json](version.json) sur cette page pour savoir si sa version peut encore jouer. Elle ne demande rien d’autre.

## Essayer sur iPad

Il faut iPadOS 18 ou plus récent, et [Swift Playground](https://apps.apple.com/app/swift-playground/id908519492), l’application gratuite d’Apple.

**Sous iPadOS 27**, Swift Playground 4.7 n’arrive à lancer aucune application sur une partie des iPad (« Preview paused », « Prewarm failed »). C’est une panne de Swift Playground, pas du jeu, et Apple n’a pas donné de remède. Mettez l’iPad à jour, créez une application vide dans Swift Playground et touchez ▶ : si elle ne s’ouvre pas, le jeu ne s’ouvrira pas non plus.

1. Téléchargez [Elon2032.swiftpm.zip](https://github.com/lrochetta/elon2032-android/releases/latest/download/Elon2032.swiftpm.zip) sur l’iPad. Dans Fichiers, touchez l’archive pour la décompresser.
2. Ouvrez `Elon2032.swiftpm` avec Swift Playground.
3. Touchez ▶ pour lancer le jeu.

L’iPad fabrique lui-même l’application à partir de ce dossier. C’est un essai, pas encore une application à installer : exportez les parties auxquelles vous tenez, rien ne dit encore qu’elles restent d’un lancement à l’autre.

## Défier quelqu’un

À la fin d’une nuit, le jeu prépare un message. Qui le reçoit le copie en entier, ouvre « Nuit du jour » ou « Sept nuits », touche « J’ai reçu un défi » et l’y colle.

## Emporter une partie

Sauvegardes, puis Exporter, donne un fichier. Sur l’autre appareil : Sauvegardes, puis Importer un fichier. C’est aussi le chemin d’une partie commencée sur le site vers l’application.

## Vérifier le fichier

Chaque version donne l’empreinte SHA-256 de ses deux fichiers. L’APK est signé, et l’empreinte SHA-256 de son certificat ne changera pas :

`c6aa9b864c80a4c93448c2e5900736913f14ea7edd1b5dd295456a79ff5dc193`

## Où en est l’essai

Le 27 décembre 2026, les deux paquets ont été joués sans réseau, dans un navigateur d’ordinateur réglé comme celui d’une application. Ils n’ont encore tourné ni sur un téléphone, ni sur un iPad.

Le jeu n’est ni fait ni approuvé par les personnes et les marques dont il parle. © 2026 Melachim Game Studio Bahia, tous droits réservés.
