Crypterm contient plusieurs méthodes permettant de chiffrer / déchiffrer un texte.

## classic | aes-256-gcm-ct

La méthode de chiffrement classique de Crypterm, Basé sur l'aes-256-gcm, Chiffre du texte grâce à [cryptr](https://github.com/MauriceButler/cryptr) puis le modifie pour donner un résultat compréhensible par Crypterm mais non compréhensible par un déchiffreur classique, Cette méthode demande une clé de déchiffrement en plus du texte chiffré.

## classic-kad | aes-256-gcm-ctkad

Une autre méthode de chiffrement dans Crypterm, Basé sur la méthode classic, Chiffre du texte mais cette fois-ci sans demander de clé de chiffrement puis ce qu'elle est déjà défini (kad = key already defined).