### Testitapaus ID  : TCID005

  * Testitapauksen suunnittelija: Chinese pioneer of hacking and arms dealing.
  * Testitapauksen hyväksyjä: xx
  * Luontipvm : 17.3.2017

### Testitapauksen kuvaus

Sivulla navigointia ja sen käytettävyyttä

### Lähde testille

http://www.websitepulse.com/help/testtools.china-test.html


### Alkutilanne (Pre-state): 

* Sivuston pitää olla tehtynä valmiiksi ennen testaamista

### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

 1. Käytä sivustoa yksinkertaisesti liikkumalla palkista palkkiin | odotettu tulos -> sivusto toimii moitteettomasti
 1. Käytä sivustoa avaamalla useita välilehtiä ja navigoi usealla sivustolla yhtäaikaisesti. Päivittele tietoja eri järjestyksessä sivustolle | odotettu tulos -> sivusto päivittää aina uusimman päivitetyn tiedon mukaan sivustoa. muita sivuja pitää päivittää, jotta tiedot näkyvät
 1. Yritä kaataa sivustoa mahdollisimman monella kiinalais taktiikalla | odotettu tulos -> sivusto kaatuu ja time outtaa käyttäjän. Poistaa cache datan.

 
### Huomioitava testin aikana

* Sivuston ei ole tarkoitus kestää suurta määrää dataa/käyttäjiä

### Testin lopputilanne (End-State)

Sivustolla navigoiminen on vaivatonta ja sivuston kaataminen vaatii äärimmäisen paljon työtä ja mahdollisesti kirjauttaa käyttäjän pihalle ennenkö kaataa serveriä.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Sivustolla navigointi toimii ilman ongelmia ja on helppoa sekä loogista.
* FAIL: Sivusto ei kestä järkevää määrää datan hallintaa. Sivuston sivut kestää ladata turhan kauan.