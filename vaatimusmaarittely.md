# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](https://github.com/K2940/TTOS0100/wiki/Asiakasprofiili)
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
[Opiskelija](https://github.com/K2940/TTOS0100/wiki/Asiakasprofiili)  
[Vertaisopiskelija](https://github.com/K2940/TTOS0100/wiki/Asiakasprofiili)  
[Ohjaava opettaja](https://github.com/K2940/TTOS0100/wiki/Asiakasprofiili)  
[Koulutusvastaava](https://github.com/K2940/TTOS0100/wiki/Asiakasprofiili)  
[Ohjaava opettaja 2](https://github.com/K2940/TTOS0100/wiki/Asiakasprofiili)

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
| GENREQ006 | Riskien minimoiminen | Kehittäminen | Ohjelmoija | 
| GENREQ007 | Riskien minimoiminen | Kehittäminen | Ohjelmoija | 
| GENREQ008 | Riskien minimoiminen | Kehittäminen | Ohjelmoija | 
| GENREQ009 | Riskien minimoiminen | Kehittäminen | Ohjelmoija | 
| GENREQ0010 | Riskien minimoiminen | Kehittäminen | Ohjelmoija | 


## Yleiset käyttötapaukset (General Use Cases)


![General Use Cases](https://github.com/K2940/TTOS0100/blob/master/Use%20Cases.JPG)


## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

Sed ut perspiciatis unde omnis iste natus error sit voluptatem accusantium doloremque laudantium, 
totam rem aperiam, eaque ipsa quae ab illo inventore veritatis et quasi architecto beatae vitae 
dicta sunt explicabo. Nemo enim ipsam voluptatem quia voluptas sit aspernatur aut odit aut fugit, 
sed quia consequuntur magni dolores eos qui ratione voluptatem sequi nesciunt. Neque porro quisquam est, 
qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Palvelu vaatii sisäänkirjauksen | Toiminnallinen (Functional) | 
| REQ002 | Palvelun sisältö on Hlö. Koht. | Toiminnallinen (Functional) |  
| REQ003 | Selvät käyttö ja navigointi opastus| Toiminnallinen (Functional) | 
| REQ004 | Etäavun mahdollinen saaminen | Toiminnallinen (Functional) | 
| REQ005 | Tiedostomuotojen seulonta, sallittuja vain rajatut tiedostomuodot | Toiminnallinen (Functional) |  
| REQ001 | Rajoitetut roolit. Käyttö mahdollista vain asianomaisille | Toiminnallinen (Functional) | 
| REQ002 | Arviointi vain arvioijien toimesta | Toiminnallinen (Functional) | 
| REQ003 | Opinnäytetyön lähetys vain opiskelijatunnukselle | Toiminnallinen (Functional) |  
| REQ004 | Muu sisältö rajoitettua muille kuin oikealle henkilölle | Toiminnallinen (Functional) |  
| REQ005 | Järjestelmänvalvojan saatavuus | Toiminnallinen (Functional) | 


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

Sed ut perspiciatis unde omnis iste natus error sit voluptatem accusantium doloremque laudantium, 
totam rem aperiam, eaque ipsa quae ab illo inventore veritatis et quasi architecto beatae vitae 
dicta sunt explicabo. Nemo enim ipsam voluptatem quia voluptas sit aspernatur aut odit aut fugit, 
sed quia consequuntur magni dolores eos qui ratione voluptatem sequi nesciunt. Neque porro quisquam est, 
qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?

### Suorituskyky? (Performance)

qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 

### Luotettavuus?

qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 


### Tietoturva?

qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 

### Käytettävyys

qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 


## Palvelu MockUp-prototyyppi


qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?
![Prototyyppi](https://github.com/K2940/TTOS0100/blob/master/Mockup%20proto.JPG?raw=true)
[Prototyyppi](https://ninjamock.com/s/DJNDK)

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


