## tehtävä a)

Aloitin lataamalla Larin ubuntu koneen ja avaamalla sen vmwarella. 

Kun olin saanut avattua ubuntu koneen avasin ohjeet ja seurasin niistä, miten arp-hyökkäys voidaan suorittaa. (Iso-Anttila 2026)

Kun olin ajanut kaikki komennot sain seuraavanlaisen tuloksen:

<img width="1909" height="942" alt="image" src="https://github.com/user-attachments/assets/3f4bd7cf-0c6f-4b55-aeb9-6c34b58b8ee7" />

Kuvasta voidaan nähdä koneet h1 ja h3, sekä wireshark ikkuna h3 koneella.

### Hyökkäyksen toiminta

Hyökkäys käytännössä toimii Man In The Middle periaatteella, eli kone h1 yrittää yhdistää h2 koneeseen ja h3 kone on tässä tapauksessa niin sanottu hyökkääjä. 
Jotta h3 kone saa onnistuneesti urkittua välistä tietoa, se lähettää arp vastauksia jatkuvasti, jotka näkyvät esim wireshark ikkunassa hyvin. 

<img width="1084" height="247" alt="image" src="https://github.com/user-attachments/assets/291705fd-2dd2-4779-9900-0e270cea3fbe" />

- Keltaisella näkyy mistä osoitteesta vastaukset on peräisin, ja mac osoite on 03 päätteinen (h3)
- sinisellä taas näkyy mihin lähetetään, näissä mac on 01 ja 02 (h1 ja h2)
- punaisella taas näkyy mitä tapahtuu eli h3 lähettää kokoajan vastauksia esim. 10.0.0.1 is at 00:00:00:00:00:03, eli kone h3 yrittää huijata h1 ja h2 koneille, että niiden ip osoitteet sijaitsee h3 koneella.
- Tämä johtaa siihen, että h1 ja h2 koneet lähettävät omat tietonsa näihin koneisiin.

Kun h1 kone yrittää yhdistää koneeseen h2 tämä meneekin arp myrkytyksen takia koneelle h3 ja kun salasana syötetään se näkyy nyt h3 eli hyökkääjän koneella. Salasana voidaan nähdä h3 koneen sshesame ikkunassa

<img width="734" height="540" alt="image" src="https://github.com/user-attachments/assets/a3bb2da3-8492-4bca-b3e3-209622dd36f0" />

## tehtävä b)

### ICMP Spoofing

Aloitin tehtävän sulkemalla kaikki edellisen tehtävän työkalut, ja sen jälkeen ajoin komennon `sudo nm -c`, jolla sain mahdollisimman puhtaan alustan tätä tehtävää varten. 
Itse tehtävää varten ajoin hub tiedoston `sudo python hub_topo.py`, jolla sain ympäristön päälle, jonka jälkeen avasin terminaalit `xterm h1 h2 h3`.

Sen jälkeen avasin h3 terminaalissa `python spoof_icmp.py` ja jätin sen pyörimään. Tämän jälkeen avasin h1 terminaalissa `sniff_icmp.py` ja viimeiseksi pingasin h1 konetta h2 koneelta käsin `ping 10.0.0.1`.

Tässä lopputulos hetken pingailun jälkeen.

<img width="1307" height="346" alt="image" src="https://github.com/user-attachments/assets/9abeb684-0ebc-45de-92c8-2d487485bfde" />

Kuvasta voidaan nähdä h1 ikkunasta hyvin ping paketit. Niistä voidaan huomata, että vaikka koneen pitäisi vastata vain kerran ping komentoon lähtee paketteja 2 osoitteesta `10.0.0.1 > 10.0.0.2`. Eli koneella h3 pyörivä icmp spoofing toimii oikein ja se lähettää myös oman spooffatun paketin, jossa on väärennetty lähettäjä `10.0.0.1`.

### TCP Session Hijacking

Tätä tehtävää varten avasin uudelleen koneet `xterm h1 h2 h3`

Ajoin koneella h1 `python tcp_server.py`, h3 `python tcp_sniff_and_hijack.py` ja lopuksi koneella h2 `tcp_client.py`

Kun kaikki saatiin ajettua saatiin seuraavanlainen tulos.

<img width="1730" height="368" alt="image" src="https://github.com/user-attachments/assets/8541547e-d0b3-4c16-a5a8-4949cb1f3a0b" />

Kuvasta voidaan taas huomata, että kun h2 koneelta on lähetetty pakettia, niin h3 lähettää myös oman paketin, johon on injektoitu tuo `You Are hacked!` teksti. Tämä teksti on ilmestynyt heti tekstin `Hello from Host 2` jälkeen h1 koneen näkymässä.

## tehtävä c)

Ajoin tätä tehtävää varten taas komennon `sudo mn -c`, jolla saatiin sammutettua kaikki edellisen tehtävän turhuudet.

Hyökkäyksen pystyi suorittamaan ajamalla ensin komento `ryu-manager simple_switch_13.py &`, jonka jälkeen ajettiin `sudo python tree_topology.py`, joka loi kaikki virtualisoidut laitteet ja aloitti hyökkäyksen. Tämän jälkeen ajamalla wiresharkin ja sieppaamalla liikennettä s4-eth1 verkkokortista, saatiin ensin muutamat arppi kyselyt, jonka jälkeen hyvin nopeassa ajassa noin 6,9 miljoonaa pakettia, eli dos hyökkäys selkeästi lähti rullaamaan.

<img width="1596" height="850" alt="image" src="https://github.com/user-attachments/assets/bbe54189-0fd2-474c-92f0-00f212d3f58b" />


Hyökkäys toimii, koska kohde koneelle lähetetään SYN paketteja, joihin normaalisti tulisi palvelimelta vastaus SYN-ACK, eli palvelin kuittaisi yhteyden. Tässä hyökkäyksessä taas kone jättää vastaamatta kokonaan ACK sanomalla ja lähettää vain mahdollisimman paljon paketteja, kunnes kaikki portit ikään kuin ruuhkaantuu, jolloin niiden toiminta lakkaa kokonaan tai hidastuu, estäen muita oikeita clienttejä muodostamasta yhteyttä. (cloudflare, 2026)

## lähteet

Iso-Anttila, L. 2026a. 03-mininet. Oppimateriaali. Haaga-Helia ammattikorkeakoulu. Luettavissa: https://hhmoodle.haaga-helia.fi/pluginfile.php/5055842/mod_resource/content/1/03-mininet.pdf. Luettu: 22.11.2026.

Iso-Anttila, L. 2026b. Verkkoon tunkeutuminen ja tiedustelu. Luento 17.11.2026. Haaga-Helia ammattikorkeakoulu.

Cloudflare 2026. SYN flood attack Luettavissa: https://www.cloudflare.com/learning/ddos/syn-flood-ddos-attack/. Luettu: 22.11.2026

Santhisenan 2020. SDN_DDoS_Simulation. GitHub-repositorio. Luettavissa: https://github.com/santhisenan/SDN_DDoS_Simulation. Luettu: 22.11.2026.

ssam246 2024. Network-Security-Lab. GitHub-repositorio. Luettavissa: https://github.com/ssam246/Network-Security-Lab. Luettu: 22.11.2026.
