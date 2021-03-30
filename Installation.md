Il existe deux méthodes pour installer Crypterm sur son appareil.

## Installation classique (Compatible avec la plupart des OS. Testé : Windows 10.)
Installez Node.js depuis le site de [nodejs](https://nodejs.org/) ou un autre endroit tierce ayant npm embarqué, créez un dossier "Crypterm", ouvrez un invite de commande / terminal dans ce dossier puis faites cette commande pour installer toutes les dépendances `npm i terminal-kit clipboardy cryptr moment node-fetch terminal-link`. Téléchargez le fichier zip correspondant à la dernière version et extrayez les fichiers dans le dossier précédemment créé. Une fois ceci fait tout est bon : Rendez-vous à l'étape pour lancer Crypterm.


## Installation rapide (Compatible avec la plupart des distributions Linux et MacOS. Testé : Crostini (ChromeOS), Android (Termux).)
Installez nodejs ([Linux](https://linuxconfig.org/how-to-install-node-js-on-linux) / [Termux (Android)](https://wiki.termux.com/index.php?title=Node.js) / [Autres](https://nodejs.org/fr/download/)) puis faites cette commande dans un terminal
```
sudo curl -curl -s -L https://raw.githubusercontent.com/johan-perso/crypterm/main/installer.txt | bash
```