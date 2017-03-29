### Testitapaus ID : TCID1100

* Testitapauksen suunnittelija: Matti
* Testitapauksen hyväksyjä: Pate
* Luontipvm: 28.3.2017


### Päivityshistoria

* Versio 0.1 - 28.3.2017 - - Matti - Testitapaus luotu


### Testitapauksen kuvaus

Testauksena on opinnäytetyön lähettäminen järjestelmään


### Lähde testille

* Käyttäjä syöttää järjestelmään opinnäytetyönsä
* Käyttäjän on laitettava opinnäytetyö arvioitavaksi


### Alkutilanne (Pre-state):

Käyttäjän tulee kirjautua järjestelmään käyttäjätunniksilla

### Testiaskeleet (Test Steps)

| Step | Kuvaus | Tulos |
|:-:|:-:|:-:|
| Step1 | Siirrytään opinnäytetyön palautukseen | Sivu latautuu |
| Step2 | Käyttäjä syöttää työn | Syötetyt tiedot näkyvät |
| Step3 | Opinnäytetyö lähetetään | Työ lähtettyy |
| Step4 | Järjestelmä tutkii työtä | Opinnäytetyö järjestelmässä |
| Step5 | Järjestelmä kuittaa työn | Käyttäjälle tulee ilmoitus vastaanotosta |

### Huomioitava testin aikana

* Opinnäytetyö täytyy olla oikeassa formaatissa

### Testin lopputilanne (End-State)

* Käyttäjän kirjautuminen onnistui
* Käyttäjä on päävalikossa
* Käyttäjä voi käyttää palvelua

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* Pass: Käyttäjän opinnäytetyö on järjestelmässä
* Fail: Käyttäjän opinnäytetyötä ei lähetetty