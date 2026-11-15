## tehtävä a)

RFID:tä käyttäviä esineitä löytyy varmasti enemmän kuin ajattelee, mutta tässä kaikki mitä tulee mieleen, joita omasta kodista löytyy:
- puhelin
- erilaiset kortit mitä on lompakossa, esim pankkikortti ja bussikortti
- passi
- auton avaimet
- kissojen sirut

Ja tässä ei varmasti ole kaikkia lueteltuna.

Puhelimessa NFC toimintoa käytetään esimerkiksi lähimaksuissa, mutta se pankkikortin tietoihin ei oikeastaan pääse käsiksi, jos puhelin on lukittuna. Jopa avattuna puhelin ei käytä kuin tokeneita maksamiseen ja ei anna maksupäätteille oikean kortin tietoja, vaan kertakäyttöisen kortin.

lompakossa pitäisi olla rfid estävä kerros, eli kortit on melko turvassa. Myös passi on siinä mielessä turvattu, koska ne tietojen lukemista varten tarvitaan myös koneluettava teksti passin kuvasta.

muita esineitä en oikeastaan kanna mukanani, joten isoin riski tulee luultavasti julkisilla paikoilla, joissa periaatteessa kortin lukeminen olisi mahdollista, mutta kortit ovat sen verran hyvin suojattu, että en näkisi sitä hirveän isona riskinä.

## tehtävä b)

Googlen tekoäly gemini, tiivisti apdun toiminnan seuraavasti:
- APDU tulee sanoista Application Protocol Data Unit
- kieli, jolla älykortit ja kortinlukijat keskustelevat keskenään
- viestit perustuu pyyntö ja vastaus malliin
- Command APDU koostuu kahdesta osasta, header ja body
- Response APDU koostuu kahdesta osasta payload ja status words
- APDU on standardi, joka pitää huolen, että mikä tahansa kortti ja lukija pystyy keskustelemaan keskenään

## tehtävä c) 

Löysin uutisen RFID-pohjaisien hotelli lukkojen haavoittuvuudesta. (https://www.rfidjournal.com/news/hackers-show-vulnerabilities-of-rfid-based-hotel-door-locks/202740/)

Uutisessa kerrotaan hyökkäyksestä, jossa Saflok merkkisiä lukkoja varten voidaan luoda avain, jolla esimerkiksi kaikki hotellin lukot saadaan avattua. Tällaisia lukkoja on uutisen mukaan ympäri maailmaa noin 3 miljoonaa kappaletta, joten riski koskee isoa aluetta.
Itse hyökkäys hyödyntää haavoittuvuutta, joka löytyy nimenomaan MIFARE Classic korteista ja Dormakaban salauksesta. Hyökkäykseen tarvittiin pelkästään uusi tai käytetty kortti, josta luettiin tietoa jonka perustalta voitiin kirjoittaa kaksi uutta korttia. Näillä korteila voitaisiin sittemmin avata muita ovia. Uutisessa mainittiin myös siitä, että lukkoja toimittanut yritys oli jo alkanut tekemään yhteistyötä, jotta lukot saataisiin päivitettyä, mutta arvioiden mukaan kaikkien lukkojen päivittäminen voisi viedä useita kuukausia tai jopa vuosia. Lukkoja siis saattaa vielä olla jossain päin maailmaa käytössä haavoittuvassa versiossaan, vaikka uutinen oli tullut vuonna 2024.

## Lähteet: 

Google geminin malli 3.5 flash-lite syötteenä: "selitä apdu"

Hickey, J 2024. Hackers Show Vulnerabilities of RFID-Based Hotel Door Locks. Luettavissa: https://www.rfidjournal.com/news/hackers-show-vulnerabilities-of-rfid-based-hotel-door-locks/202740/. Luettu: 16.11.2026
