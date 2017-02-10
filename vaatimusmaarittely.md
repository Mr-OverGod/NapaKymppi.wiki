# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](#asiakastarina)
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

Tähän tulee johdatus työstä, joka koskee opinnäytetyön arviointi systeemiä.


### Palvelukuvaus

Sähköinen arviointi systeemi opinnäytetyöhön. Jotta työ helpottuu ja nopeutuu.

### Vaatimusmäärittelytyön tilaaja

Karo

### Vaatimusmäärittelyn toimittaja

?

## Asiakastarina

Opiskelijan tarvii tehdä opinnäytetyö, jotta hän valmistuu. Hän hommaa työpaikan ja suunnittelee työnantajan tarpeiden mukaan oman työnsä. Lopuksi hän arvio sen ja tarvitsee tätä sähköistä arviointi lomaketta.

## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)

[Asiakasprofiileja](https://github.com/Mr-OverGod/NapaKymppi/blob/master/Asiakasprofiileja.png?raw=true)

## Sidosryhmäkuva (Stakeholder map)

Yksinkertaisuudessaan kuvaus sidosryhmistä


![](https://github.com/Mr-OverGod/NapaKymppi/blob/master/Stakeholder.png?raw=true)

## Asiakaspolku (Customer Journey)

Totuus asiakaspolusta

![](https://github.com/Mr-OverGod/NapaKymppi/blob/master/Untitled%20Diagram.png?raw=true)


## Tuotteen yleisiä vaatimuksia ja rajoituksia (General Requirements and restrictions)

Tuotteella pitää olla helppokäyttöliittymä ja tuotteen pitää tunnistaa erikäyttäjät. Mahdollisesti myös eristää pahikset.


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| GENREQ001 | Voi kirjautua oppilas/opettaja tunnuksilla | Kirjautuminen | Ohjelmoija | 
| GENREQ002 | Oppilas/asiakas voi tarkastaa ilman tunnuksia | Kirjautuminen | Ohjelmoija | 
| GENREQ003 | Tietoturva | Tietoturva | Ohjelmoija | 
| GENREQ004 | Opettaja voi seurata arvostelun etenemistä | Käyttöliittymä | Ohjelmoija | 
| GENREQ005 | Palvelu antaa asiakkaan kutsulinkin vasta kun työ on palautettu | Tietoturva | Ohjelmoija | 




## Yleiset käyttötapaukset (General Use Cases)

Arvioida opinnäytetyö

![]()


## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

Toiminta pitää olla helppoa ja sujuvaa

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
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 


### Tietoturva?

Kaikki tieto pitää olla salassa ulkopuolisilta. Ainoastaan ohjaajat pääsevät lukemaan muiden arvosanoja.

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 

### Käytettävyys

Pitäisi olla mahdollisemman helppo ja yksinkertainen.

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 


## Palvelu MockUp-prototyyppi


-

![]()


## Tärkeimmät tunnistetut ominaisuudet (Features)

qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?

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
| REQ00x | Vaatimus? | Yllläpito | Kuka vastaa | 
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

qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?


*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 