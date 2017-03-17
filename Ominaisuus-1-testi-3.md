### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Over_God
  * Testitapauksen hyväksyjä: xx
  * Luontipvm : 17.3.2017


### Testitapauksen kuvaus

Generoidulla koodilla sisäänkirjautuminen

### Lähde testille

Testi #1


### Alkutilanne (Pre-state): 

Sivu pitää olla valmiina ennen testausta

### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

 1. Kirjaudu tuoreella koodilla | odotettu tulos -> Pääsee kirjautumaan sisään
 2. Kirjaudu vanhentuneella koodilla (>24h) | odotettu tulos -> Sisään ei pääse kirjautumaan
 3. Syötä väärä koodi | odotettu tulos -> Sisään ei pääse kirjautumaan
 4. Kirjaudu kaksi kertaa hyväksyttävällä koodilla | odotettu tulos -> Sivusto herjaa että koodi on jo käytetty
 
 
### Huomioitava testin aikana

* Generoi oikea koodi adminina.

### Testin lopputilanne (End-State)

Sisään on päästy kirjautumaan vain oikealla koodilla ja koodi on kerta käyttöinen.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Sisään on päästy kirjautumaan vain oikealla koodilla ja koodi on kerta käyttöinen.
* FAIL: Sisään on päästy kirjautumaan jollain muulla koodilla tai useaan kertaan samalla koodilla.