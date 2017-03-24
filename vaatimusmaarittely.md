# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](https://github.com/Mr-OverGod/NapaKymppi/wiki/vaatimusmaarittely#sidosryhm%C3%A4t-stakeholders-ja-profiilikuvaukset-profile-descriptions)
* [Asiakaspolku](https://github.com/Mr-OverGod/NapaKymppi/wiki/vaatimusmaarittely#asiakaspolku-customer-journey)
* [Yleinen käyttötapaus](https://github.com/Mr-OverGod/NapaKymppi/wiki/vaatimusmaarittely#yleiset-k%C3%A4ytt%C3%B6tapaukset-general-use-cases)
* [Yleiset toiminnalliset vaatimukset](https://github.com/Mr-OverGod/NapaKymppi/wiki/vaatimusmaarittely#palveluun-liittyv%C3%A4t-toiminnalliset-vaatimukset-functional-requirements)
* [Yleiset ei-toiminnalliset vaatimukset](https://github.com/Mr-OverGod/NapaKymppi/wiki/vaatimusmaarittely#palveluun-liittyv%C3%A4t-ei-toiminnalliset-vaatimukset-non-functional-requirements)
* [Palvelu MockUp](https://github.com/Mr-OverGod/NapaKymppi/wiki/vaatimusmaarittely#palvelu-mockup-prototyyppi)
* [Tärkeimmät ominaisuudet](https://github.com/Mr-OverGod/NapaKymppi/wiki/vaatimusmaarittely#t%C3%A4rkeimm%C3%A4t-tunnistetut-ominaisuudet-features)
* [Julkaisun suunnitelma](https://github.com/Mr-OverGod/NapaKymppi/wiki/vaatimusmaarittely#julkaisun-suunnitelma)
* [Lähteet]()

## Johdatus

Tähän tulee johdatus työstä, joka koskee opinnäytetyön arviointi systeemiä.


### Palvelukuvaus

Sähköinen arviointi systeemi opinnäytetyöhön. Jotta työ helpottuu ja nopeutuu.

### Vaatimusmäärittelytyön tilaaja

Karo

### Vaatimusmäärittelyn toimittaja

Samu Juutinen

## Asiakastarina

Opiskelijan tarvii tehdä opinnäytetyö, jotta hän valmistuu. Hän hommaa työpaikan ja suunnittelee työnantajan tarpeiden mukaan oman työnsä. Lopuksi hän arvio sen ja tarvitsee tätä sähköistä arviointi lomaketta.

## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)

[Asiakasprofiileja ja sidosryhmät](https://github.com/Mr-OverGod/NapaKymppi/wiki/Profiilit-ja-sidosryhm%C3%A4t)


## Asiakaspolku (Customer Journey)

[Totuus asiakaspolusta](https://github.com/Mr-OverGod/NapaKymppi/blob/master/customer.jpg?raw=true)


## Touchpoint

[Touchpoint kuva](https://github.com/Mr-OverGod/NapaKymppi/blob/master/touchpoint.jpg?raw=true)


## Yleiset käyttötapaukset (General Use Cases)


[Use Case skenaariot](https://github.com/Mr-OverGod/NapaKymppi/wiki/Use-case)


## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

Tuotteella pitää olla helppokäyttöliittymä ja tuotteen pitää tunnistaa erikäyttäjät. Mahdollisesti myös eristää pahikset.


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| GENREQ001 | Voi kirjautua oppilas/opettaja tunnuksilla | Kirjautuminen | Ohjelmoija | 
| GENREQ002 | Oppilas/asiakas voi tarkastaa ilman tunnuksia | Kirjautuminen | Ohjelmoija | 
| GENREQ003 | Tietoturva | Tietoturva | Ohjelmoija | 
| GENREQ004 | Opettaja voi seurata arvostelun etenemistä | Käyttöliittymä | Ohjelmoija | 
| GENREQ005 | Palvelu antaa asiakkaan kutsulinkin vasta kun työ on palautettu | Käyttöliittymä | Ohjelmoija | 
| GENREQ006 | Päivitettävyys | Käytettävyys | Ohjelmoija/Ylläpitäjä | 
| GENREQ007 | Käyttöalusta tuki | Käytettävyys | Ohjelmoija | 
| GENREQ008 | Opisjekelija pystyy seuraamaan omaa arvostelua | Käyttöliittymä | Ohjelmoija | 
| GENREQ009 | Opettaja ei voi käyttää ilman tunnuksia | Kirjautuminen | Ohjelmoija | 
| GENREQ010 | Erikäyttäjät eivät pääse tutkimaan muiden etenemistä | Tietoturva | Ohjelmoija | 
| GENREQ011 | Tiedostojen liittäminen on helppoa ja sujuvaa | Käyttöliittymä | Ohjelmoija |


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

Palvelun pitää erottaa käyttäjät toisistaan.

### Suorituskyky? (Performance)

Kuha ei kaadu

![](https://github.com/Mr-OverGod/NapaKymppi/blob/master/752722.png?raw=true)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Ei liian raskas käyttöliittymä | Suorituskyky | Ohjelmoija | 
| REQ002 | Vasteaika tarpeeksi pieni | Suorituskyky | Ohjelmoija | 


### Luotettavuus?

Ulkopuolisten ei pidä päästä muuntelemaan arvosanoja. Ja ainoastaan ohjaajat pystyisivät lukemaan muiden arvosanoja.

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ003 | Tietokanta varmuuskopioitu | Luotettavuus | Ylläpitäjä | 
| REQ004 | Tunnistautuminen | Luotettavuus | Ohjelmoija | 
| REQ005 | Ei mainoksia | Luotettavuus | Ohjelmoija | 


### Tietoturva?

Kaikki tieto pitää olla salassa ulkopuolisilta. Ainoastaan ohjaajat pääsevät lukemaan muiden arvosanoja.

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ006 | https salattu | Tietoturva | Ohjelmoija | 
| REQ007 | Koodi ei ole hyväksikäytettävissä ulkopuolisille | Tietoturva | Ohjelmoija | 


### Käytettävyys

Pitäisi olla mahdollisemman helppo ja yksinkertainen.

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ008 | Päivitettävyys | Käytettävyys | Ohjelmoija | 
| REQ009 | Dynaaminen rakenne | Käytettävyys | Ohjelmoija | 


## Palvelu MockUp-prototyyppi


Linkkejä eri näkymiin prototyyppi sivuista

[Mockup prototyypit](https://www.fluidui.com/editor/live/preview/p_4Qvl9UKSfpaBpTVSQ5r5n1LECF5Mw4Fe.1487322598723)


## Tärkeimmät tunnistetut ominaisuudet (Features)

Tietoturvallista arviointia opinnäytetyölle sähköisessä muodossa

| Ominaisuus | Kuvaus | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](https://github.com/Mr-OverGod/NapaKymppi/wiki/ominaisuus-1) | Kirjautuminen | - |
| [Ominaisuus 2](https://github.com/Mr-OverGod/NapaKymppi/wiki/ominaisuus-2) | Työn liittäminen | - |
| [Ominaisuus 3](https://github.com/Mr-OverGod/NapaKymppi/wiki/ominaisuus-3) | Sivulla navigointi | - |




## Julkaisun suunnitelma

| Aika + Ominaisuuus | Kuvaus | Vastuu |
|:-:|:-:|:-:|
| 1.1.2017 [Ominaisuus 1](https://github.com/Mr-OverGod/NapaKymppi/wiki/ominaisuus-1) | Kirjautuminen | Ohjelmoija |
| 1.4.2018 [Ominaisuus 2](https://github.com/Mr-OverGod/NapaKymppi/wiki/ominaisuus-2) | Työnliittäminen | Ohjelmoija |
| 15.4.2019 [Ominaisuus 3](https://github.com/Mr-OverGod/NapaKymppi/wiki/ominaisuus-3) | Sivulla navigointi | Ohjelmoija |


### Dokumentit, standardit ja lähteet



*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| Id1 | Google | Kiinalaiset muurin tekijät |  | https://github.com/Mr-OverGod/NapaKymppi/blob/master/great_wall_trump-630x350.jpg?raw=true | 
| - | -  | - | 
| - | -  | - | 