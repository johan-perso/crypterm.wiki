Étant donné que Crypterm utilise plusieurs méthodes de chiffrement, il est rare d'avoir la même méthode utilisé plusieurs fois.

## Le code

Crypterm est codé en JS et utilise les libraires node suivantes : [cryptr](https://github.com/MauriceButler/cryptr), [terminal-kit](https://github.com/cronvel/terminal-kit), [clipboardy](https://github.com/sindresorhus/clipboardy), [moment](https://momentjs.com), [node-fetch](https://github.com/node-fetch/node-fetch), [terminal-link](https://github.com/sindresorhus/terminal-link) ainsi que [FS](https://nodejs.org/api/fs.html) intégré dans NodeJS. Le fichier index.js est une sorte d'interface permettant de communiquer entre crypt.js et des informations que vous transmettez à Crypterm (donc le texte et les clés de chiffrement). Le fichier crypt.js permet lui de chiffrer, déchiffrer et convertir du texte, il agit comme une sorte de module.

## classic | aes-256-gcm-ct

Plutôt simple, pour cette méthode Crypterm vous demande une clé ainsi qu'un texte. Crypterm utilise le module [cryptr](https://github.com/MauriceButler/cryptr) pour chiffrer du texte en aes-256-gcm puis modifie le texte légèrement en remplaçant des caractères par d'autres pour le rendre différent.

## classic-kad | aes-256-gcm-ctkad

Pareil que la méthode classic / aes-256-gcm-ct sauf que cette fois-ci, Crypterm ne demande aucune clé de chiffrement. Comparé à l'aio la clé n'est pas généré automatiquement pourtant une clé est bien utilisé, la clé est enfaite dans le code.

## aio | aes-256-gcm-aio

Surement l'une des meilleurs méthode que Crypterm possède : Crypterm demande juste un texte. Un chiffre généré au hasard entre 10000000000 et 99999999999 sera utilisé comme clé de chiffrement. La clé est rajoutée au début du texte chiffré pour pouvoir le déchiffrer sans avoir besoin d'entrer une clé. Crypterm utilise encore une fois le module [cryptr](https://github.com/MauriceButler/cryptr) pour chiffrer en aes-256-gcm puis modifie plus que légèrement le texte afin d'en faire un incompréhensible par d'autre méthode de chiffrement.

## Binaire

Très connu, même pas besoin d'explication... Crypterm utilise une API permettant de convertir du texte en binaire et inversement.