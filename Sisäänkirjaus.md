### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Waltteri Venäläinen
  * Testitapauksen hyväksyjä: Tarhytti
  * Luontipvm : 31.3.2017

### Päivityshistoria

* versio 1.2 - 30.03.2016 - Tarhytti - testiaskeleet-kappale muutettu taulukkomuotoon & esimerkkejä lisätty
* versio 1.1 - 22.03.2016 - Tarhytti - pohjaan tehty kosmeettisia muutoksia
* versio 1.0 - 24.12.2015 - Tarhytti - testitapaus hyväksytty
* versio 0.1 - 26.06.2015 - Narsuman - testitapaus luotu

### Testin kuvaus

Sisäänkirjautuminen luonnistuu ilman ylimääräisiä ongelmia, kuten palvelinvirheitä. 

Asiakkaan käyttäjätiedot latautuvat oletetusti

### Testin tavoite

Tarkoituksena on saada sisäänkirjautuminen toimimaan moitteettomasti

Tarkastus siitä, onnistuuko käyttäjä kirjautumaan sisään palveluun ja lataamaan omat tietonsa saataville

### Linkit

  * Vaatimus: [REQID10202]() Asiakkaan kirjautumispyyntö palveluun saa kestää normaalisti korkeintaan (3) sekuntia   
  * Käyttötapaus: [Kirjautuminen](https://github.com/K2940/TTOS0100/wiki/K%C3%A4ytt%C3%B6tapaus-1)
  * Ominaisuus: [Kirjautuminen](https://github.com/K2940/TTOS0100/wiki/Kirjautuminen-Opiskelijatunnuksilla.-Ominaisuus-1)

### Alkutilanne (Pre-state): 

Tarkasteltava palvelu on käytettävissä ja sen käyttäjäkohtaiset ominaisuudet toimivat halutulla tavalla

### Testiaskeleet (Test Steps)

esim 1:
Toista seuraavat testiaskeleet palvelun kuormitusasteilla 30%, 50% ja 80%

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Aseta palvelun kuormitus | Kuormitus muuttuu asetetuksi |
| 2. Mittaa kirjaantumiseen kuluva aika | |
| 3. Kirjaudu ulos palvelusta | Palvelusta uloskirjautuminen onnistuu |

esim 2:

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Sisäänkirjautuminen tunnuksilla | Asiakas pääsee kirjautumaan tunnuksillaan |



### Huomioitava testin aikana

esim
 * *Huomioi:* esim. Kirjautumisen aikana näyttö ei välky
 * *Huomioi:* esim. Tervetuloviesti ilmestyy välittömästi (alle 1s)

### Testin lopputilanne (End-State)

esim 1:
 - Jokainen kirjaantuminen onnistui

esim 2:
 - Järjestelmässä ei ole päällä kosteushälytystä

### Testin "tuomio"/tulos (Pass/Fail Criteria):

esim 1:

PASS Kirjaantumiseen kului aikaa =< 3 sekuntia

FAIL Kirjaantumiseen kului aikaa  > 3 sekuntia

esim 2:

PASS: hälytysrajan pystyi asettamaan ja hälytys lähetettiin määriteltyyn numeroon rajan ylittyessä

FAIL: hälytystä ei lähetetty
