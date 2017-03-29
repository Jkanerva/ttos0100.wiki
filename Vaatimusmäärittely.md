# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](https://github.com/Jkanerva/ttos0100/wiki/Vaatimusm%C3%A4%C3%A4rittely#asiakastarina)

* [Sidosryhmät ja profiilikuvaukset](https://github.com/Jkanerva/ttos0100/wiki/Vaatimusm%C3%A4%C3%A4rittely#sidosryhm%C3%A4t-stakeholders-ja-profiilikuvaukset-profile-descriptions)

* [Sidosryhmäkuva](https://github.com/Jkanerva/ttos0100/wiki/Vaatimusm%C3%A4%C3%A4rittely#sidosryhm%C3%A4kuva-stakeholder-map)

* [Asiakaspolku](https://github.com/Jkanerva/ttos0100/wiki/Vaatimusm%C3%A4%C3%A4rittely#asiakaspolku-customer-journey)

* [Yleinen käyttötapaus](https://github.com/Jkanerva/ttos0100/wiki/Vaatimusm%C3%A4%C3%A4rittely#yleiset-k%C3%A4ytt%C3%B6tapaukset-general-use-cases)

* [Yleiset toiminnalliset vaatimukset](https://github.com/Jkanerva/ttos0100/wiki/Vaatimusm%C3%A4%C3%A4rittely#palveluun-liittyv%C3%A4t-toiminnalliset-vaatimukset-functional-requirements)

* [Yleiset ei-toiminnalliset vaatimukset](https://github.com/Jkanerva/ttos0100/wiki/Vaatimusm%C3%A4%C3%A4rittely#palveluun-liittyv%C3%A4t-ei-toiminnalliset-vaatimukset-non-functional-requirements)

* [Palvelu MockUp](https://github.com/Jkanerva/ttos0100/wiki/Vaatimusm%C3%A4%C3%A4rittely#palvelu-mockup-prototyyppi)

* [Tärkeimmät ominaisuudet](https://github.com/Jkanerva/ttos0100/wiki/Vaatimusm%C3%A4%C3%A4rittely#t%C3%A4rkeimm%C3%A4t-tunnistetut-ominaisuudet-features)

* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdatus

Vaatimusmäärittely opinnäytetyö arviointia varten.


### Palvelukuvaus

Asiakas haluaa järjestelmän toimivan automatisoidusti ja palvelu on tarkoitettu opinnäytetyön tarkistamiseen.
Oppilas syöttää järjestelmään opinnäytetyön aiheen, joka menee palvelun tarkistettavaksi. Jos opinnäytetyö hyväksytään, niin se lähetetään kahdelle ohjaajalle. Ohjaajat tarkistavat opinnäytetyön ja antavat korjausehdotuksia. Opiskelija korjaa opinnäytetyön kuntoon ja syöttää sen arviointikoneeseen, joka lähettää arvioijille arviointi lomakkeet. Kun arvioinnit on tehty ja kaikki muut hommat on kunnossa, niin opiskelija valmistuu.

### Vaatimusmäärittelytyön tilaaja

Karo Saharinen

### Vaatimusmäärittelyn toimittaja

Jimi Kanerva

## Asiakastarina

| NRO | Tarinan vaiheet |
|:-:|:-:|
| 1. | Opinnäytetyö valmis |
| 2. | Rekisteröityy palveluun |
| 3. | Kirjautuu sisään |
| 4. | Opinnäytetyön palautus |
| 5. | Palvelu arvostelee opinnäytetyön |
| 6. | Ohjaajilta tulee palaute työstä |
| 7. | Opiskelija valmistuu |

Onni Opiskelijan opinnäytetyö valmistuu ja Onni kuulee uudesta järjestelmästä, joka arvioi opinnäytetöitä. Onni aikoo rekisteröityä palveluun omilla tunnuksillaan ja kirjautuu heti sisään järjestelmään. Onnilla on opinnäytetyö valmiina arvioitavaksi ja hän lähettää työn järjestelmän arviointiin. Onni seuraa palvelusta opinnäytetyön arvioinnin etenemistä ja hän saa kuulla palautetta työstä, joka ei ole niin merkityksellistä. Järjestelmä hyväksyy opinnäytetyön ja Onni valmistuu.

## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)

* [Sidosryhmät ja profiilikuvaukset](https://github.com/Jkanerva/ttos0100/wiki/Sidosryhm%C3%A4t-ja-profiilikuvaukset)

## Sidosryhmäkuva (Stakeholder map)

![](http://i.imgur.com/vvggM7R.jpg)


## Asiakaspolku (Customer Journey)

![](http://i.imgur.com/BqRwG4B.jpg)


## Viestiyhteyskaavio

![](http://i.imgur.com/s8o57P2.jpg)


## Yleiset käyttötapaukset (General Use Cases)

* [Use Case 1 (Palveluun rekisteröinti ja salasanan vaihto)](https://github.com/Jkanerva/ttos0100/wiki/Use-Case-1)
* [Use Case 2 (Arviointi prosessi)](https://github.com/Jkanerva/ttos0100/wiki/Use-Case-2)


## Tuotteen yleisiä vaatimuksia ja rajoituksia (General Requirements and restrictions)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| GENREQ001 | Rekisteröinti | Käyttäminen | Ylläpito | 
| GENREQ002 | Kirjautuminen | Käyttäminen | Ylläpito | 
| GENREQ003 | Työn palautus | Käyttäminen | Ylläpito | 
| GENREQ004 | Arviointi | Yleinen toiminta| Palvelu | 
| GENREQ005 | Palaute | Arvostelu | Ohjaajat & arvioija | 


## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

| Id | Vaatimuksen kuvaus | kategoria  | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Ohjeistus opinnäytetyön palautukseen | Käytettävyys | Ohjaaja |
| REQ002 | Kielen vaihto mahdollisuus  | Käytettävyys | Palvelu |
| REQ003 | Kirjautuminen palveluun | Tunnistautuminen  | Opiskelija |
| REQ004 | Arvioinnin pystyy keskeyttämään | Käytettävyys | Palvelu |
| REQ005 | Arvioinnista pitää saada ilmoituksia | Käytettävyys | Palvelu |
| REQ006 | Käyttäjätunnuksen salasanan vaihto mahdollisuus | Käytettävyys | Palvelu |
| REQ007 | Mahdollisuus lukea opinnäytetyötä | Käytettävyys | Palvelu |
| REQ008 | Ohjaajan kirjautumis mahdollisuus | Tunnistautuminen | Palvelu |
| REQ009 | Puhetunnistus | Käytettävyys | Palvelu |
| REQ0010 | Arvioinnin suorittaminen kirjautumatta palveluun | Käytettävyys | Palvelu |


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)


### Suorituskyky? (Performance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Täytyy toimia vanhoissa koneissa | Suorituskyky | Ylläpito | 
| REQ00x | Tarkka arvionti | Suorituskyky | Ylläpito | 
| REQ00x | Sivun nopea lataus | Suorituskyky | Ylläpito | 
| REQ00x | Täytyy toimia mobiililaitteissa | Suorituskyky | Ylläpito | 
| REQ00x | Kestää useamman käyttäjän kuormaa | Suorituskyky | Ylläpito | 


### Luotettavuus?

| Id | Vaatimuksen kuvaus | kategoria |
|:-:|:-:|:-:|
| REQ00x | Palvelun täytyy tallentaa tiedot virheen sattuessa| Luotettavuus |
| REQ00x | Tunnistautuminen palveluun JAMKin tunnuksilla | Luotettavuus |
| REQ00x | Sähköpostivarmennus | Luotettavuus |


### Tietoturva?

| Id | Vaatimuksen kuvaus | kategoria |
|:-:|:-:|:-:|
| REQ00x | Suojattu yhteys | Tietoturva | 
| REQ00x | Tunnistautuminen JAMK tunnuksilla | Tietoturva |
| REQ00x | Tekninen tietoturva | Tietoturva | 
| REQ00x | Turvallinen tiedon hävitys | Tietoturva |
| REQ00x | Tietojen salaaminen | Tietoturva |


### Käytettävyys

| Id | Vaatimuksen kuvaus | kategoria |
|:-:|:-:|:-:|
| REQ00x | Yksinkertainen ulkoasu | Käytettävyys |
| REQ00x | Ei mainoksia | Käytettävyys |


## Palvelu MockUp-prototyyppi

![](http://i.imgur.com/dpLFZHq.jpg)

* [Linkki Prototyyppiin](https://www.fluidui.com/editor/live/preview/p_rL3KIQTBFhd1boiatgizzHWPGrNKrOkP.1489595625801)


## Tärkeimmät tunnistetut ominaisuudet (Features)

| Ominaisuus | Prioriteetti |
| :-: | :-: |
| [Kirjautuminen](https://github.com/Jkanerva/ttos0100/wiki/Ominaisuus-1-(Kirjautuminen)) | Korkea |
| [Salasanan vaihto](https://github.com/Jkanerva/ttos0100/wiki/Ominaisuus-2-(Salasanan-vaihto)) | Korkea | 
| [Muistutus](https://github.com/Jkanerva/ttos0100/wiki/Ominaisuus-3-(Muistutus)) | Matala |


# Testitapaukset

| Id | Testaukset | kategoria |
|:-:|:-:|:-:|
| Testi1 | [Kirjautuminen](https://github.com/Jkanerva/ttos0100/wiki/Testitapaus-1) | Testaus |
| Testi2 | [Opinnäytetyön lähettäminen](https://github.com/Jkanerva/ttos0100/wiki/Testitapaus-2) | Testaus |
| Testi3 | [Kielten toimivuus](https://github.com/Jkanerva/ttos0100/wiki/Testitapaus-3) | Testaus |
| Testi4 | [Järjestelmän työtilat](https://github.com/Jkanerva/ttos0100/wiki/Testitapaus-4) | Testaus | 
| Testi5 | [Opinnäytetyön poisto](https://github.com/Jkanerva/ttos0100/wiki/Testitapaus-5) | Testaus |

