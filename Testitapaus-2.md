### Testitapaus ID : TCID1000

* Testitapauksen suunnittelija: Pekka
* Testitapauksen hyväksyjä: Martti
* Luontipvm: 28.3.2017


### Päivityshistoria

* Versio 0.1 - 28.3.2017 - - Pekka - Testitapaus luotu


### Testitapauksen kuvaus

Testauksena on kirjautuminen palveluun


### Lähde testille

* Käyttäjä kirjautuu järjestelmään ennenkuin hän voi palauttaa työn
* Käyttäjä kirjautuu järjestelmään ennenkuin hän voi arvioida työtä


### Alkutilanne (Pre-state):

Käyttäjätunnukset on järjestelmään

### Testiaskeleet (Test Steps)

| Step | Kuvaus | Tulos |
|:-:|:-:|:-:|
| Step1 | Siirrytään pääsivulle | Sivu latautuu |
| Step2 | Käyttäjä kirjautuu | Syötetyt tiedot näkyvät |
| Step3 | Kirjautumistiedot lähtevät | Tiedot lähtevät |
| Step4 | Järjestelmä tutkii tietoja | Tiedot täsmäävät tietokannassa |
| Step5 | Kirjautuminen hyväksytään | Kirjautuminen onnistui |

### Huomioitava testin aikana

* Kirjoitettava tiedot oikein

### Testin lopputilanne (End-State)

* Käyttäjän kirjautuminen onnistui
* Käyttäjä on päävalikossa
* Käyttäjä voi käyttää palvelua

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* Pass: Kirjautunut palveluun
* Fail: Käyttäjä ei päässyt palveluun