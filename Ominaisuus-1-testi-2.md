### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Jää_Kylmä
  * Testitapauksen hyväksyjä: xx
  * Luontipvm : 17.3.2017


### Testitapauksen kuvaus

Tunnistautumisen luotettavuutta.

### Lähde testille

https://www.webpagetest.org/


### Alkutilanne (Pre-state): 

* Sivuston pitää olla valmiina ennen testausta

### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

 1. Luo tunnukset JAMK sähköpostilla | odotettu tulos -> sivusto luo tunnukset
 1. Luo tunnukset random sähköpostilla | odotettu tulos -> tunnuksia ei pysty luomaan
 1. Luo tunnukset ensimmäisen vuoden opiskelijan tunnuksilla | odotettu tulos -> tunnukset pystytään luomaan
 1. Luo tunnukset opettajien sähköpostilla | odotettu tulos -> tunnukset voidaan luoda

 
### Huomioitava testin aikana

* Ainoastaan JAMK spostilla voidaan käyttää kyseistä sivustoa. Ja henkilön pitää pystyä kirjautumaan sähköpostiin hyväksymään verify linkki.

### Testin lopputilanne (End-State)

Tunnukset on luotu JAMK sähköpostilla

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Tunnukset on pystytty luomaan ja tunnistettu opiskelija tätä kautta.
* FAIL: Tunnukset on voitu luoda millä tahansa sähköpostilla tai tunnuksia ei voitu luoda ollenkaan.