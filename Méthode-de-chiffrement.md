Crypterm contient plusieurs méthodes permettant de chiffrer / déchiffrer un texte.

## classic | aes-256-gcm-ct

La méthode de chiffrement classique de Crypterm, basé sur l'aes-256-gcm, chiffre du texte grâce à [cryptr](https://github.com/MauriceButler/cryptr) puis le modifie pour donner un résultat compréhensible par Crypterm mais non compréhensible par un déchiffreur classique, cette méthode demande une clé de chiffrage.

## classic-kad | aes-256-gcm-ctkad

Une autre méthode de chiffrement dans Crypterm, basé sur la méthode classic, chiffre du texte mais cette fois-ci sans demander de clé de chiffrement puis ce qu'elle est déjà défini (kad = key already defined).

## Binaire

Convertit un texte en binaire et inversement.