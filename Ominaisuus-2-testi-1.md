### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Herra Juutinen
  * Testitapauksen hyväksyjä: xx
  * Luontipvm : 17.3.2017


### Testitapauksen kuvaus

Liitetään opinnäytetyö sivustolle

### Lähde testille

https://www.cod.edu/it/blackboard/testgenerators.htm


### Alkutilanne (Pre-state): 

* Sivuston pitää olla valmiina ennen testausta.

### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

 1. Lataa .docx tiedosto joka sisältää tekstiä | odotettu tulos -> tiedosto latautuu ja on esikatseltavissa sivustolla
 1. Lataa muita tekstitiedostoja jotka sisältää tekstiä | odotettu tulos -> tiedosto latautuu ja on esikatseltavissa sivustolla
 1. Lataa tiedostoja, jotka eivät sisällä tekstia tai eivät ole teksti tiedosto muodossa | odotettu tulos -> sivusto ei anna ladata kyseisiä tiedostoja
 1. Lataa tekstitiedosto, joka on suurempi kuin XXXMb | odotettu tulos -> sivusto ei anna ladata niin suurta tiedostoa

 
### Huomioitava testin aikana

* Vain opiskelija tunnuksella voidaan liittää töitä sivustolle

### Testin lopputilanne (End-State)

Tiedosto on onnestuneesti liitetty sivustolle ja on esikatseltavissa ja ladattavissa.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Vain tekstitiedostot, jotka sisältävät tekstiä on onnistuttu liittämään sivustolle
* FAIL: Muita tiedostoja kuin tekstitiedostoja on liitetty. Tai liian iso tiedosto on ladattu. Tai mitään ei olla ladattu sivustolle.