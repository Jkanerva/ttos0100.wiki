# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina]()
* [Sidosryhmät ja profiilikuvaukset]()
* [Sidosryhmäkuva]()
* [Asiakaspolku]()
* [Yleinen käyttötapaus]()
* [Yleiset toiminnalliset vaatimukset]()
* [Yleiset ei-toiminnalliset vaatimukset]()
* [Palvelu MockUp]()
* [Tärkeimmät ominaisuudet]()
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

1. Opinnäytetyö valmis
2. Rekisteröityy palveluun
3. Kirjautuu sisään
4. Opinnäytetyön palautus
5. Palvelu arvostelee opinnäytetyön
6. Ohjaajilta tulee palaute työstä
7. Opiskelija valmistuu

## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)

* [Sidosryhmät ja profiilikuvaukset](https://github.com/Jkanerva/ttos0100/wiki/Sidosryhm%C3%A4t-ja-profiilikuvaukset)

## Sidosryhmäkuva (Stakeholder map)

![](http://i.imgur.com/vvggM7R.jpg)


## Asiakaspolku (Customer Journey)

![](http://i.imgur.com/BqRwG4B.jpg)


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


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 

### Käytettävyys


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 


## Palvelu MockUp-prototyyppi

![](http://i.imgur.com/pOV7mvz.jpg)

[Linkki Prototyyppiin](https://www.fluidui.com/editor/live/preview/p_rL3KIQTBFhd1boiatgizzHWPGrNKrOkP.1489595625801)


## Tärkeimmät tunnistetut ominaisuudet (Features)


| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 6](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 7](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |


## Julkaisun suunnitelma

| Aika + Ominaisuuus | Kuvaus | Vastuu | Prioriteetti |
|:-:|:-:|:-:|:-:|
| 1.1.201x [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 1.4.201x [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 15.4.201x [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 5.5.201x [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |


# Palvelun/ohjelmiston arkkitehtuuri 

### Yleinen sijoittelunäkymä (Deployment diagram )

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


# Arkkitehtuuriin/teknologiaan liityvät vaatimukset

### Ylläpito (Maintenance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Ylläpito | Kuka vastaa | 
| REQ00x | Vaatimus? | Tekninen | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 

### Yleinen tietokantakuvaus (Database ER-diagram)

ER-kaavio

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 



# Tunnistetut riskit ja testikohteet

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve



### Dokumentit, standardit ja lähteet



*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 

