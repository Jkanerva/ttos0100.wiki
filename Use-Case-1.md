## Yleiset käyttötapaukset (General Use Cases)

### Palveluun rekisteröinti ja salasanan vaihto

![](http://i.imgur.com/UMwoEQ5.jpg)

* Käyttäjä onnistuu rekisteröitymään palveluun ja vaihtamaan salasanan tarvittaessa

### Rooli1

* Käyttäjä pystyy rekisteröitymään palveluun JAMK tunnuksilla

### Rooli2

* Käyttäjä pystyy vaihtamaan salasanan sähköposti vahvistuksella

### Esitiedot / ehdot

* Käyttäjällä on käyttäjätunnukset palveluun
* Käyttäjällä on käytössä sähköposti
* Käyttäjä osaa salasanan vaihtoon

### Käyttötapauksen kuvaus

* Käyttäjä saa käyttäjätunnukset käyttöön palvelua varten
* Käyttäjä täyttää tiedot ja rekisteröityy
* Käyttäjä ei muista salasanaa -> käyttäjä siirtyy salasanan vaihtoon
* Käyttäjä syöttää sähköpostiosoitteensa ja uuden salasanan
* Salasana on vaihdettu


### Poikkeukset

* P1

Järjestelmä ilmoittaa väärästä käyttäjätunnuksesta tai että käyttäjällä ei ole oikeutta palveluun

* P2

Järjestelmä ilmoittaa huonosta salasanasta ja pyytää vaihtamaan salasanan uuteen


### Lopputulos

Käyttäjän tiedot päivitetty järjestelmään ja salasanan vaihto on onnistunut

### Käyttötiheys

Muutoksia tehdään viikoittain