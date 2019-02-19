# Objet

![](http://image.noelshack.com/fichiers/2018/43/1/1540221202-44713608-1999977246712451-5687180932113498112-n.png)

Boitier étanche avec la platforme matérielle et les différents 
Le boitier E-Hive peut s'adapter à n'importe quelle type de ruche et le boitier se greffe directement sur le corps de ruche.
L'alimentation se fait par batterie et la communication est sans fil via Wi-fi.
:

![Croquis](https://raw.githubusercontent.com/tibiow/E-Hive/wiki/doc/Ehive-box.png?sanitize=true)

# Connectique

## Carte interface
![Carte interface](https://raw.githubusercontent.com/tibiow/E-Hive/wiki/doc/IMG_20190219_142118.jpg?sanitize=true)

1. Capteur luminosité 1
2. Capteur luminosité 2
3. Capteur température/humidité 1
4. Capteur poids 1
5. Capteur poids 2
6. Capteur poids 3
7. Capteur poids 4
8. Capteur température/humidité 2
9. Capteur luminosité 3
10. Capteur luminosité 4\
A. Nappe Raspberry Pi (pin 1 en rouge)\
B. Connecteur vers carte "Rasperry Pi to Arduino": de haut en bas SDA, SCL, 3V3


## Carte "Raspberry Pi to Arduino"
![Carte Raspberry Pi to Arduino](https://raw.githubusercontent.com/tibiow/E-Hive/wiki/doc/IMG_20190219_141957.jpg?sanitize=true)

1. 3V3
2. SCL
3. SDA\
A. Carte LoRa

## Carte Raspberry Pi
![Carte Raspberry Pi](https://raw.githubusercontent.com/tibiow/E-Hive/wiki/doc/IMG_20190219_142021.jpg?sanitize=true)

A. Nappe vers carte interface (pin 1 en rouge)

## Capteurs
![Carte LoRa](https://raw.githubusercontent.com/tibiow/E-Hive/wiki/doc/IMG_20190219_144054_1.jpg?sanitize=true)

1. Capteur luminosité 1
2. Capteur luminosité 2 (pin ADD à la masse)
3. Capteur température/humidité 1
4. Capteur poids 1
5. Capteur poids 2
6. Capteur poids 3
7. Capteur poids 4
8. Capteur température/humidité 2
9. Capteur luminosité 3
10. Capteur luminosité 4 (pin ADD à la masse)