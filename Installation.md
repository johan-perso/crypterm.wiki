Il existe deux méthodes pour installer Crypterm sur son appareil.

## Installation classique (Compatible avec la plupart des OS. Testé : Windows 10.)
Installez Node.js depuis le site de [nodejs](https://nodejs.org/) ou un autre endroit tierce ayant npm embarqué, Créez un dossier "Crypterm", Ouvrez un invite de commande / terminal depuis ce dossier puis faites cette commande pour installer toutes les dépendances `npm i terminal-kit clipboardy cryptr moment`. Téléchargez le fichier zip correspondant à la dernière version et extrayez le dossier "classic" et "classic-kad" dans le dossier précédemment créé. Une fois ceci fait tout est bon : Rendez-vous à l'étape pour chiffrer / déchiffrer du texte avec Crypterm.


## Installation rapide (Compatible avec la plupart des distributions Linux et MacOS. Testé : Crostini (ChromeOS), Android (Termux).)
Installez nodejs ([Linux](https://linuxconfig.org/how-to-install-node-js-on-linux) / [Termux (Android)](https://wiki.termux.com/index.php?title=Node.js) / [Autres](https://nodejs.org/fr/download/)) puis faites cette commande dans un terminal
```
sudo curl -curl -s -L https://raw.githubusercontent.com/johan-perso/twitterminal/main/installer.txt | bash
```