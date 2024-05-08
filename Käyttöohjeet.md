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

# Raporttinäkymä