### Testitapaus ID : TCID1200

* Testitapauksen suunnittelija: Martti
* Testitapauksen hyväksyjä: Roope
* Luontipvm: 28.3.2017


### Päivityshistoria

* Versio 0.1 - 28.3.2017 - - Martti - Testitapaus luotu


### Testitapauksen kuvaus

Testauksena on järjestelmän kielten toimivuus


### Lähde testille

* Järjestelmän tulee toimia Suomeksi, englanniksi ja ruotsiksi


### Alkutilanne (Pre-state):

Käyttäjätunnukset on järjestelmään

### Testiaskeleet (Test Steps)

| Step | Kuvaus | Tulos |
|:-:|:-:|:-:|
| Step1 | Käyttäjä kirjautuu palveluun | Sivu latautuu |
| Step2 | Käyttäjä valitsee kieleksi englannin | Kieli muuttuu englanniksi |
| Step3 | Käyttäjä valitsee kieleksi ruotsin | Kieli muuttuu ruotsiksi |
| Step4 | Käyttäjä valitsee kieleksi suomen | Kieli muuttuu suomeksi |
| Step5 | Käyttäjä käy läpi järjestelmää | Kielet ovat vaihtuneet joka kerta |

### Huomioitava testin aikana

* Suomi oletuskielenä

### Testin lopputilanne (End-State)

* Kielen vaihtuminen järjestelmässä

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* Pass: Kieli vaihtuu vaihdettaessa
* Fail: Kieli ei vaihdu jostain syystä