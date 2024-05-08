Tältä sivulta löydät Tietuesiirtäjän ohjeet.

# Asetukset

Rajapintoja ja käyttäjiä pääsee säätämään liitännäisen asetuksista.

## Rajapinnan lisääminen
Tietuesiirtäjässä on kahden tyyppisiä rajapintoja, valutus tai vienti. Valutusrajapintaa käytetään paikalliskannoissa ja vientiä Tätissä, Melindaa ja Vaaria varten.

### Valutusrajapinta
![Screenshot 2024-05-08 at 12-11-48 Koha-Suomi - Tietuesiirtäjä - Asetukset](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/assets/1818117/e76d66aa-0526-4904-ae26-625dc0c54f5d)
### Vientirajapinta
![Screenshot 2024-05-08 at 12-15-52 Koha-Suomi - Tietuesiirtäjä - Asetukset](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/assets/1818117/c9b4b40b-be96-4931-b315-2c8187ddd41f)

## Käyttäjien lisääminen
Käyttäjät lisätään omasta välilehdeltä. Käyttäjät vaativat rajapinnan, joten ensin pitää olla määritelty rajapinta. Paikalliskannan ja Tätin väliseen liikenteeseen pitää määritellä api-avaimet, autentikointi hoidetaan sitä kautta. Melindan autentikointi menee tunnuksella ja salasanalla.

### Valutuskäyttäjä
Tuontia varten on määritelty oletuskäyttäjä, jonka avulla voidaan tuoda manuaalisesti tietueita paikalliskantaan. Tämä käyttäjä lisätään rajapinnan asetukseen "Tuonnin oletuskäyttäjä".
![Screenshot 2024-05-08 at 12-19-52 Koha-Suomi - Tietuesiirtäjä - Asetukset](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/assets/1818117/9fb940d0-7ead-4ced-adf1-89b9962ec9a3)

### Vientikäyttäjä
Melinda ja Vaari-vientiä varten pitää olla jokaisella käyttäjällä tunnus ja salasana ja Tätissä oleva käyttäjän borrowernumber tulee linkittää käyttäjään, muuten vienti ei onnistu.
![Screenshot 2024-05-08 at 12-20-14 Koha-Suomi - Tietuesiirtäjä - Asetukset](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/assets/1818117/8693765f-4cd6-4508-9b9f-c9491538b364)

# Tietueiden aktivointi valutukseen.
Pääsääntöisesti tietueet aktivoituvat valutukseen croniajolla, set_active_records.pl. Aktivoinnin voi myös tehdä manuaalisesti tietuenäytöltä, ja aktiivisessa tietueessa näkyy vihreälinkki-ikoni.

![Screenshot 2024-05-08 at 12-42-31 Details for Hurricane  › Catalog › Koha](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/assets/1818117/f1a174b8-74d3-4c7e-88dd-310c9f3d67bf)

![Screenshot 2024-05-08 at 12-43-11 Details for I never said 4ever _ › Catalog › Koha](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/assets/1818117/4df5afab-d94c-4cb1-b4fb-476b21a21b9a)

# Manuaalinen vienti ja tuonti
Tietueita viedään ja tuodaan tietuenäytöllä näkyvästä "Vie/Tuo"-valikosta. Siitä valitaan ensin rajapinta ja sitten rajapinnasta etsitään vastaavaa tietuetta. Valutusrajapinnasta voi tuoda vain tietueita ja vientirajapintaan voi viedä tai sieltä voi tuoda.

![Screenshot 2024-05-08 at 12-45-54 Details for I never said 4ever _ › Catalog › Koha](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/assets/1818117/e4a9966e-209f-4afd-a85a-2b654585d29b)

Tietueen viennit ja tuonnit näkyvät Tapahtumat-välilehdellä.
![Screenshot 2024-05-08 at 12-46-56 Details for Next first 50 songs you should play on bass  › Catalog › Koha](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/assets/1818117/7591ad70-5bef-4ad1-a291-d7f677b7fe10)

# Raporttinäkymä