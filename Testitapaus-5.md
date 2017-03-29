### Testitapaus ID : TCID1400

* Testitapauksen suunnittelija: Masa
* Testitapauksen hyväksyjä: Juho
* Luontipvm: 28.3.2017


### Päivityshistoria

* Versio 0.1 - 28.3.2017 - - Masa - Testitapaus luotu


### Testitapauksen kuvaus

Testauksena on opinnäytetyön poistaminen järjestelmästä


### Lähde testille

* Oppilaan tulee pystyä poistamaan oma opinnäytetyö järjestelmästä


### Alkutilanne (Pre-state):

Opinnäytetyö tulee olla järjestelmässä

### Testiaskeleet (Test Steps)

| Step | Kuvaus | Tulos |
|:-:|:-:|:-:|
| Step1 | Kirjautuu sisään järjestelmään | Sivu latautuu |
| Step2 | Käyttäjä siirtyy työn poistoon | Sivu latautuu |
| Step3 | Poistaa työn | Palvelu kysyy haluatko poistaa |
| Step4 | Käyttäjä kuittaa | Poisto onnistui |
| Step5 | Kirjautuu ulos järjestelmästä | Kirjautui ulos |


### Testin lopputilanne (End-State)

* Vanha opinnäytetyö on poistettu
* Uuden opinnäytetyö version voi laittaa vanhan tilalle


### Testin "tuomio"/tulos (Pass/Fail Criteria):

* Pass: Opinnäytetyön poistaminen
* Fail: Opinnäytetyön poistaminen ei onnistu