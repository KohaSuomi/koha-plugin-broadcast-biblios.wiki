# Tässä listaa yleisistä virheilmoituksista ja miten niiden kanssa kannattaa menetellä.

## Vienti-virheet

* **Forbidden Own authorization error** (Käyttäjällä ei ole oikeutta lisätä TATI LOW-tägiä Melindaan).
* **Error while decoding password JWT: missing token** (Käyttäjän salasana on virheellinen, tallenna se uudestaan Tietuesiirtäjään)
* **Service Unavailable The server is temporarily unable to service your request due to maintenance downtime or capacity problems. Please try again later.** (Palveluun ei saa yhteyttä, kokeile myöhemmin uudestaan).
* **Local record n has lower timestamp than broadcast record n** (Paikallinen tietue on vanhempi, päivitä se ennen vientiä). 
* **Conflict Modification history mismatch (CAT) with existing record.** (Tietue on ehtinyt muuttua ja kentät eivät täsmää. Kokeile viedä uudestaan).
* **Unprocessable Entity Error in record. Error while serializing record. Record is invalid...** (Tietueessa on luultavasti ylimääräisiä välilyöntejä tai rivivaihtoja. Korjaa ne ennen viemistä.).
* **Unauthorized** (Tunnus ei toimi).
* **Inactivity timeout** Liittyy verkon hidasteluun. Siirto ei onnistu riittävän nopeasti.

## Tuonti-virheet

* **Component parts count mismatch...** (Osakohteiden määrät eroavat toisistaan).
