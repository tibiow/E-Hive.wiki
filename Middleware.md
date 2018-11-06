# Middleware

Afin de proposer un affichage des données sur un serveur, nous proposons d'envoyer des données à intervalle régulier à l'aide d'une API REST. 
Le principe de fonctionnement de l'envoi de données se base sur le WebHook qui permet un subscribe d'un client vers un serveur. 
La logique est que chaque partie est  la fois client et serveur. 
Tout d'abord, notre serveur E-Hive s'abonne à notre système embarqué raspberry pi. A l'abonnement, la raspberry se rappelle de l'ip du serveur E-Hive et lui envoie des données à intervalles de temps régulier provenant des capteurs de la ruche.

![Croquis](https://raw.githubusercontent.com/tibiow/E-Hive/wiki/doc/Ehive-webhook.png?sanitize=true)

En procédant ainsi on peut s'abonner à plusieurs éléments et pourquoi pas envisager la récolte de données de plusieurs ruches à partir du même serveur.


