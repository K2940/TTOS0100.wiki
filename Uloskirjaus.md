### Testitapaus ID  : Testi1

  * Testitapauksen suunnittelija: Waltteri Venäläinen
  * Testitapauksen hyväksyjä: Tarhytti
  * Luontipvm : 31.3.2017

### Päivityshistoria

----

### Testin kuvaus

Asiakkaan yhteys katkaistaan halutessa uloskirjautumalla. 

Yhteys ei jää päälle taustalle.

### Testin tavoite

Tarkoituksena on saada ominaisuus toimimaan, jolla asiakas pystyy tahtoessaan katkaisemaan yhteyden.

### Linkit
  
----

### Alkutilanne (Pre-state): 

Asiakas on kirjautuneena palveluun ja on lopettamassa istuntuaan.

### Testiaskeleet (Test Steps)

1.  

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Uloskirjautuminen | Asiakas pystyi onnistuneesti katkaisemaan yhteyden seuraavaa sisäänkirjautumiskertaa varten. |



### Huomioitava testin aikana

 * Asiakas pääsee kirjautumaan sisään ilman ylimääräisiä ongelmia

### Testin lopputilanne (End-State)


 - Asiakas ei ole enää kirjautuneena palveluun.


### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Yhteys ja asiakkaan istunto on katkaistu.

FAIL Järjestelmä ei eliminoi yhteyttä palvelimen ja asiakkaan välillä.
