## tehtävä a)

Tein kaikki seuraavat tehtävät wifichallenge lab sivulla (https://lab.wifichallenge.com/)

<img width="666" height="843" alt="image" src="https://github.com/user-attachments/assets/3975deda-a95f-4a7f-b7c3-25332f127448" />

Alussa oli hieman vaikea ymmärtää miten kaikki toimii mutta alun vaikeuksien jälkeen pikkuhiljaa oppi käyttämään eri työkaluja, ja ymmärsi mitä esim. eri flagit komennoissa tarkoittavat ja miten niitä käytetään.
Jotta tehtävissä pääsi vauhtiin walkthrough sivulta sai hyvin apua, ja kysyin myös hieman tekoälyä selittämään joitain termejä ja komentoja, jotta sain paremmin kiinni mitä ollaan tekemässä.

## tehtävä b)

Tehtäviä tehdessä opin uusia tekniikoita, joilla verkoista voitiin siepata haluttua liikennettä. Hyvin tärkeä työkalu monissa tehtävissä oli asettaa esim. interface wlan0 monitoring tilaan ja sitä kautta voitii käyttää komentoa `sudo airodump-ng wlan0mon --wps`.
Komentoon myös saatiin liitettyä flageja, kuten -c (channel), -bssid tai -w (write to file). Näillä saatiin filtteröityä hakua tehtävien tarpeiden mukaan tai kirjoitettua tulokset tiedostoon. 

Salasanan vahvuus tuli vahvasti esille tehtävissä, sillä monesti verkon salasanan sai bruteforcettua salasana listan avulla, joka voitaisiin välttää pidemmällä ja monimutkaisemmalla salasanalla.
Tehtävistä myös huomasi, että parempi suojausprotokolla vähintäänkin hidastaa huomattavasti salasanojen purkamista, esim WPA3 oli huomattavasti monimutkaisempi, kuin WEP.

Yllättävää harjoituksissa oli se kuinka yksinkertaisilla työkaluilla voidaan saada kaikenlaista aikaan.

## tehtävä c)

Näiden harjoitusten tekemisen jälkeen alkoi itsekin miettimään, kuinka helposti vaikka omaan kotiverkkoon pystyisi pääsemään. 
Tämän lisäksi tulee jatkossa mietittyä vielä tarkemmin miten haluaa oman verkon konfiguroida, ja missä kohtaa haavoittuvuudet voisivat mahdollisesti olla.
Myös julkiset verkot näyttävät nyt todella epäturvallisilta vaihtoehdoilta.

## Lähteet:

Karvinen, T. 2026. Verkkoon tunkeutuminen ja tiedustelu. Verkkosivu. Luettavissa: https://terokarvinen.com/verkkoon-tunkeutuminen-ja-tiedustelu/. Luettu: 29.11.2026.

Iso-Anttila, L. 2026. 01-WIFI. Luentokalvot. Haaga-Helia ammattikorkeakoulu. Luettavissa: https://hhmoodle.haaga-helia.fi/pluginfile.php/5055846/mod_resource/content/1/01-WIFI.pdf. Luettu: 29.11.2026.

Iso-Anttila, L. 24.11.2026. Verkkoon tunkeutuminen ja tiedustelu. Luento. Haaga-Helia ammattikorkeakoulu.

WiFiChallenge Lab 2.1. Harjoitusympäristö. Luettavissa: https://lab.wifichallenge.com. Luettu: 29.11.2026.
