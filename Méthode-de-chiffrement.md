Crypterm contient plusieurs méthodes permettant de chiffrer / déchiffrer un texte.

## classic | aes-256-gcm-ct

La méthode de chiffrement classique de Crypterm, basé sur l'aes-256-gcm, chiffre du texte grâce à [cryptr](https://github.com/MauriceButler/cryptr) puis le modifie pour donner un résultat compréhensible par Crypterm mais non compréhensible par un déchiffreur classique, cette méthode demande une clé de chiffrage.

## classic-kad | aes-256-gcm-ctkad

Une autre méthode de chiffrement dans Crypterm, basé sur la méthode classic, chiffre du texte mais cette fois-ci sans demander de clé de chiffrement puis ce qu'elle est déjà défini (kad = key already defined).

## aio | aes-256-gcm-aio

Génère une clé, Chiffre le texte avec cette clé, Rajoute la clé dans le texte chiffré. Simple, efficace, tout en un. Tout les textes chiffré avec cette méthode commence par "ChiffrerAvecCrypterm". On peut également remarquer la clé grâce à son début, exemple avec :
```
ChiffrerAvecCrypterm42851043917~~~?;²}#§;_²{9{@{}!]({?|!?§;?9²[?#;}9_]([)?#9_99!![)²[9_(9(§@²{[#[?#!²²]};}²)@§9}|9]!@!]}};{@]@9{@?};?§;_9;_)§[};]{([[9){_(!}(9§§@?@{²(!;[!²][9?²([!)]?#[|#§@?!!}?!]|{_[9{_9}]{#;?]@}](}#;}§_[|#|_(²]]#9|)|})[())?_;_}9|(99@§!{²){|²9?_
```
Le nombre généré est "42851043917" mais la clé est "ChiffrerAvecCrypterm42851043917" (Donc tout ce qui est avant les trois ~, ce qui est après est le texte chiffré). 

## Binaire

Convertit un texte en binaire et inversement grâce à [une api](http://no-api-key.com) qui nécessite une connexion comparé aux autres méthode de chiffrage.