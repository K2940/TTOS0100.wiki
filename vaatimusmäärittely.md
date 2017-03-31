# vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](https://github.com/K2940/TTOS0100/wiki/vaatimusm%C3%A4%C3%A4rittely#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](https://github.com/K2940/TTOS0100/wiki/vaatimusmaarittely#sidosryhm%C3%A4t-stakeholders-ja-profiilikuvaukset-profile-descriptions)
* [Sidosryhmäkuva](https://github.com/K2940/TTOS0100/wiki/vaatimusmaarittely#sidosryhm%C3%A4kuva-stakeholder-map)
* [Asiakaspolku](https://github.com/K2940/TTOS0100/wiki/vaatimusmaarittely#asiakaspolku-customer-journey)
* [Yleinen käyttötapaus](https://github.com/K2940/TTOS0100/wiki/vaatimusmaarittely#tuotteen-yleisi%C3%A4-vaatimuksia-ja-rajoituksia-general-requirements-and-restrictions)
* [Yleiset toiminnalliset vaatimukset](https://github.com/K2940/TTOS0100/wiki/vaatimusmaarittely#palveluun-liittyv%C3%A4t-toiminnalliset-vaatimukset-functional-requirements)
* [Yleiset ei-toiminnalliset vaatimukset](https://github.com/K2940/TTOS0100/wiki/vaatimusmaarittely#palveluun-liittyv%C3%A4t-ei-toiminnalliset-vaatimukset-non-functional-requirements)
* [Palvelu MockUp](https://github.com/K2940/TTOS0100/wiki/vaatimusmaarittely#palvelu-mockup-prototyyppi)
* [Tärkeimmät ominaisuudet](https://github.com/K2940/TTOS0100/wiki/vaatimusmaarittely#t%C3%A4rkeimm%C3%A4t-tunnistetut-ominaisuudet-features)
* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdatus

Alapuolella on täysimittainen vaatimusmääritelmä toimeksiannolle helppokäyttöisestä ja automatisoidusta opinnäytetyön arviointityökalusta.


### Palvelukuvaus
Opinnäytetyö on yksi vaadittavista suorituksista Jyväskylän ammattikorkeakoulusta (JAMK) valmistuvalle insinöörille. Tarkoituksena on pyrkiä luomaan mahdollisimman automatisoitu sähköinen opinnäytetyön tarkistusmenetelmä nykyisen tilalle.

Järjeltelmän sähköistäminen helpottaa niin opiskelijan kuin vastaavien opettajien työtä opinnäytetyön tarkistuksessa ja työstämisessä.

Ensisijainen päämäärä on luoda helppokäyttöinen ja nopea järjestelmä, joka kirjaa ja tarkistaa tarkastettavia opinnäytetöitä, varmistaa niiden omintakeisuuden ja eheyden, sekä mahdollistaa tarkastusprosessin seurannan. Sovelluksen on tarkoitus vaatia sisäänkirjautuminen ja jakaa eri käyttöoikeuksia, sekä rajata pääsyä sisältöön asianomaisesta riippuen. 

### Vaatimusmäärittelytyön tilaaja

[Karo Saharinen](https://github.com/K2940/TTOS0100/wiki/Karo-Saharinen) 

### Vaatimusmäärittelyn toimittaja

Opiskelija K2940

## Asiakastarina

[Karo Saharinen](https://github.com/K2940/TTOS0100/wiki/Karo-Saharinen)

## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)  
[Karo Saharinen](https://github.com/K2940/TTOS0100/wiki/Karo-Saharinen)  
[Olli Opiskelija](https://github.com/K2940/TTOS0100/wiki/Opiskelija)  
[Ville Vertaisopiskelija](https://github.com/K2940/TTOS0100/wiki/Ville-Vertaisopiskelija)  
[Oskari Opettaja](https://github.com/K2940/TTOS0100/wiki/Oskari-Opettaja)  
[Teppo Tulppa](https://github.com/K2940/TTOS0100/wiki/Teppu-Tulppa)  
[Gordon Freeman](https://github.com/K2940/TTOS0100/wiki/Gordon-Freeman)

## Sidosryhmäkuva (Stakeholder map)

Sidosryhmäkaavio

![Stakeholder map](https://github.com/K2940/TTOS0100/blob/master/Stakeholdermap.png)

## Asiakaspolku (Customer Journey)

Asiakkaan matka alkupisteestä loppuun. Katso kuva alapuolelta-

![Asiakaspolku](https://github.com/K2940/TTOS0100/blob/master/asiakaspolkumuokattu.png)


## Tuotteen yleisiä vaatimuksia ja rajoituksia (General Requirements and restrictions)

Mahdollisimman toimivan ja käyttäjäystävällisen tuotteen kannalta on taattava tietoturvallinen ja yksinkertainen ohjelma. Ominaisuudet tulee olla selkeät ja suoraan nähtävissä ettei käyttäjä vieroksu ohjelmaa monimutkaisuuden takia. Lähestymistavan tulisi olla sellainen, joka jättää mahdollisimman vähän virhemarginaalia käyttäjän kohdalle.


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| GENREQ001 | Yksinkertainen visuaalisuus | Kehittäminen | Ohjelmoija - Visualisoija | 
| GENREQ002 | Helppokäyttöisyys | Kehittäminen | Ohjelmoija | 
| GENREQ003 | Turvallinen ja luotettava | Ylläpito, Kehittäminen | Ohjelmoija | 
| GENREQ004 | Kirjautuminen Henk.Koht tunnuksilla | Käyttäjäympäristö | Järjestelmänvalvoja | 
| GENREQ005 | Riskien minimoiminen | Kehittäminen | Ohjelmoija | 


## Yleiset käyttötapaukset (General Use Cases)

[Käyttötapaus 1. Kirjautuminen](https://github.com/K2940/TTOS0100/wiki/K%C3%A4ytt%C3%B6tapaus-1)  
[Käyttötapaus 2. Arviointi](https://github.com/K2940/TTOS0100/wiki/K%C3%A4ytt%C3%B6tapaus-2)

![General Use Cases](https://github.com/K2940/TTOS0100/blob/master/Use%20Case.PNG)  
![General Use Case lopullinen](https://github.com/K2940/TTOS0100/blob/master/Use%20Case%20lopullinen.PNG)  
![General Use Case Joku](https://github.com/K2940/TTOS0100/blob/master/Use%20Cases.JPG)

## Touchpoint
![Touchpoint kaavio](https://github.com/K2940/TTOS0100/blob/master/touchpoint.JPG)


## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

| Id | Vaatimuksen kuvaus | kategoria | |
|:-:|:-:|:-:|:-:|
| REQ001 | Palvelu vaatii sisäänkirjauksen | Toiminnallinen (Functional) | 
| REQ002 | Palvelun sisältö on Hlö. Koht. | Toiminnallinen (Functional) |  
| REQ003 | Selvät käyttö ja navigointi opastus| Toiminnallinen (Functional) | 
| REQ004 | Etäavun mahdollinen saaminen | Toiminnallinen (Functional) | 
| REQ005 | Tiedostomuotojen seulonta, sallittuja vain rajatut tiedostomuodot | Toiminnallinen (Functional) |  
| REQ006 | Rajoitetut roolit. Käyttö mahdollista vain asianomaisille | Toiminnallinen (Functional) | 
| REQ007 | Arviointi vain arvioijien toimesta | Toiminnallinen (Functional) | 
| REQ008 | Opinnäytetyön lähetys vain opiskelijatunnukselle | Toiminnallinen (Functional) |  
| REQ009 | Muu sisältö rajoitettua muille kuin oikealle henkilölle | Toiminnallinen (Functional) |  
| REQ0010 | Järjestelmänvalvojan saatavuus | Toiminnallinen (Functional) | 


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

| Id | Vaatimuksen kuvaus | kategoria | | 
|:-:|:-:|:-:|:-:|
| REQ00x | Esteettinen ulkoasu | Ei-Toiminnallinen (Non-Functional) |  
| REQ01x | Moninaiset kieliasetukset | Ei-Toiminnallinen (Non-Functional) | 
| REQ02x | Realiaikainen ohjeistus kohdittain arviointia tehdessä | Ei-Toiminnallinen (Non-Functional) | 
| REQ03x | Yksinkertaistettu ulkoasu | Ei-Toiminnallinen (Non-Functional) | 
| REQ04x | Alustasta riippumaton GUI | Ei-Toiminnallinen (Non-Functional) | 

### Suorituskyky? (Performance)

| Id | Vaatimuksen kuvaus | kategoria | | 
|:-:|:-:|:-:|:-:|
| REQ01x | Palvelun täytyy toimia nopeasti | Suorituskyky |  
| REQ02x | Palvelu ei saa kaatua suuren käyttöpaineen alla | Suorituskyky | 
| REQ03x | Palvelun tulisi säilyttää aikaisempi istunto halutessa | Suorituskyky |  

### Luotettavuus?

| Id | Vaatimuksen kuvaus | kategoria |  |
|:-:|:-:|:-:|:-:|
| REQ00x | Ei kolmatta osapuolta | Luotettavuus |  | 
| REQ01x | Käyttäjätiedot yksityisiä | Luotettavuus |  | 


### Tietoturva?

| Id | Vaatimuksen kuvaus | kategoria |  |
|:-:|:-:|:-:|:-:|
| REQ01x | Pääsy vain rajoitetuilta yhteyksiltä | Tietoturva |  | 
| REQ02x | Suojattu yhteys, Kuten SSL, SSH, RSA | Tietoturva |  | 
| REQ03x | Kirjautuminen vain oikeutetuilta (Opiskelijatunnuksen haltijat) | Tietoturva |  | 



## Palvelu MockUp-prototyyppi

Alapuolella löydät palvelusta kaavaillun prototyypin mahdollisesta toteutustavasta, jolla arviointityökalu tulisi näyttämään.

![Prototyyppi](https://github.com/K2940/TTOS0100/blob/master/Mockup%20proto.JPG?raw=true)
[Prototyyppi](https://ninjamock.com/s/DJNDK)

## Tärkeimmät tunnistetut ominaisuudet (Features)

| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1. Kirjautuminen](https://github.com/K2940/TTOS0100/wiki/Kirjautuminen-Opiskelijatunnuksilla.-Ominaisuus-1) | Prioriteetti 1 | |
| [Ominaisuus 2. Opinnäytetyön arviointi](https://github.com/K2940/TTOS0100/wiki/Opinn%C3%A4ytety%C3%B6n-arviointi.-Ominaisuus-2) | Prioriteetti 1 | |
| [Ominaisuus 3. Tietojen tarkastelu](https://github.com/K2940/TTOS0100/wiki/Ominaisuus-3.-Omien-tietojen-tarkastelu) | Prioriteetti 2 | |



# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| Testi1 | [Sisäänkirjaus](https://github.com/K2940/TTOS0100/wiki/Sis%C3%A4%C3%A4nkirjaus) | Testattavuus |  | 
| Testi2 | [Uloskirjaus](https://github.com/K2940/TTOS0100/wiki/Uloskirjaus) | Testattavuus |  | 
| Testi3 | [Tietojen lisäys](https://github.com/K2940/TTOS0100/wiki/Tiedostojen-lis%C3%A4ys) | Testattavuus |  | 
| Testi4 | [Tietojen tarkastelu](https://github.com/K2940/TTOS0100/wiki/Tietojen-tarkastelu) | Testattavuus |  | 
| Testi5 | [Helppokäyttöisyys](https://github.com/K2940/TTOS0100/wiki/Helppok%C3%A4ytt%C3%B6isyys) | Testattavuus |  | 



# Tunnistetut riskit ja testikohteet

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve



*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 


