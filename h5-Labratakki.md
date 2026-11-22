## tehtävä a)

Aloitin lataamalla Larin ubuntu koneen ja avaamalla sen vmwarella.

Kun olin saanut avattua ubuntu koneen avasin ohjeet ja seurasin niistä, miten arp-hyökkäys voidaan suorittaa. Kun olin ajanut kaikki komennot sain seuraavanlaisen tuloksen:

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

