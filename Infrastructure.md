# Plateforme matérielle
* Platforme Rasperry Pi
  * 2 bus I2C
  * overlay bus 1-wire
* GrovePi ? (essaijons de nous en passer…)
* Caméra IP

# Capteurs
* 2x Température: intérieure/extérieure 
* 2x Humidité: intérieure/extérieure
  * SHT20 I2C Temperature & Humidity Sensor: Linux driver sht21
  * 1 unique adresse, 1 seul capteur par bus I2C
* 4x Luminosité: nord/sud/est/ouest
  * BH1750 https://www.npmjs.com/package/bh1750
  * seulement 2 adresses possibles, 2 capteurs par bus I2C
* 4x Poids: 4 angles
   * HX711: https://www.npmjs.com/package/hx711
* Pluviomètre
   * pas de solution clé en main
* GPS
   * gy-neo6mv2

# Actionneurs
* Fermeture de la ruche

# Connectivité
* WiFi?
  * API REST
  * Point d'accès WiFi nécessaire
  * portée relativement faible
* * LoRa?
  * portée plus longue
  * basse consommation
  * nécessité d'une passerelle pour exposer une API/communiquer avec un service
  * que faire de la caméra IP?
* API REST



Faire un diagramme fritzing