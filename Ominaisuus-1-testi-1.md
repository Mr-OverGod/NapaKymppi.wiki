### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Kallo_Silmä
  * Testitapauksen hyväksyjä: xx
  * Luontipvm : 17.03.2017


### Testitapauksen kuvaus

Testataan sisäänkirjautumista ja tunnuksien luomista. Oikeilla tiedoilla ja väärillä tiedoilla. Testataan samalla onko mahdollisuutta käyttää ominaisuutta hyväksi.

### Lähde testille

Minkä tahansa jo aiemmin tehdyn testin pohjalta. From the internet.

* vaatimus,ominaisuus,

### Alkutilanne (Pre-state): 

Sivut pitää olla valmiina.

### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

 1. Tee oikeat tunnukset | odotettu tulos -> tekee tunnukset
 2. Kirjaudu tunnuksilla | odotettu tulos -> Kirjautuu sisään
 3. Tee tunnukset väärällä spostilla | odotettu tulos -> tunnukset luodaan mutta ei voida varmistaa koska varmistus linkkiä ei voida painaa
 4. Yritä kirjautua sisään väärillä tunnuksilla | odotettu tulos -> Ei päästä kirjautumaan
 5. Syötä random dataa eri kysely laatikkoihin | odotettu tulos -> hyväksyy vain "oikein" kirjoitettua dataa

 
### Huomioitava testin aikana

* Saa käyttää mielikuvitusta testien luomisessa ja testaamisessa

### Testin lopputilanne (End-State)

Vain oikeilla tunnuksilla on päästy kirjautumaan sisään

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Vain oikeat tunnukset ovat toimineet
* FAIL: Sivu on hyväksynyt väärää dataa