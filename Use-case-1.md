## Kirjautuminen

Käyttäjä tekee tunnukset koulun sähköpostilla

## Kuva

![](https://github.com/Mr-OverGod/NapaKymppi/blob/master/tunnustenluontiusecase.jpg?raw=true)


###Laatija	Juutinen

  * Päiväys / Versio:	24.03.2017 v.0.99999999999999999999
  * Prosessi:	
  * Kirjautumis prosessi
	
### Käyttäjäroolit	Kuvataan käyttötapauksen käyttäjäroolit	Roolin oikeudet

  * rooli 1	esim. Käyttäjä: Luku- ja kirjoitusoikeudet
  * rooli 2	esim. admin	Kaikki oikeudet

### Esitiedot/ehdot	

  * Käyttäjä tarvitsee koulun sähköpostin, jotta voi kirjautua ARVOTIMAAN. Tunnukset tarvitsee hyväksyä erillisellä linkillä, joka lähetetään sähköpostiin.

### Käyttötapauksen kuvaus

  * 1	Käyttäjä syöttää koulun sähköposti osoitteen ja täyttää loput tarvittavat tiedot.
  * 2	Järjestelmä lähettää sähköpostiin varmiste linkin, jolla todennetaan sähköpostin aitous.
  * 3	Järjestelmä aktivoi käyttäjän kun linkkiä on painettu.
  * 4	Käyttäjä pystyy kirjautumaan käyttäjälleen välittömästi.


### Poikkeukset
 
   * P1	

Järjestelmä ilmoittaa että tarvittavat tiedot ovat puutteellisia eikä etene lähettämään varmistuslinkkiä. Järjestelmä myös ilmoittaa mitä tietoja vielä tarvitaan lisää, jotta käyttäjä voi täyttää puuttuvat kohdat.

   * P2

Järjestelmä lähettää annettuun sähköpostiin joka tapauksessa vaikka sähköposti olisi väärin täytetty. Mutta ei aktivoi käyttäjää ennenkö linkissä ollaan käyty.
	
### Lopputulos	

Käyttäjätunnus ollaan saatu luotua ja tiedot voidaan tämän jälkeen pitää ajan tasalla tai muuttaa tarvittaessa kun on kirjauduttu sisään.	

### Käyttötiheys	Kuvataan, kuinka usein käyttötapausta suoritetaan..

Kirjautumisia tarvitaan käytännössä niin paljon kuin tulee opiskelijoita sisään. Jokainen opiskelija tarvitsee käyttäjätunnukset.

### Muuta

Salasanan reset tapahtuu saman sähköpostin kautta uudella linkillä.
