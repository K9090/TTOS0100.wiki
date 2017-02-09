# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina]()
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
Alku jollekin kauniille!
Eli tuotteelle joka nopeuttaa opinnäytetöiden liikuttelua eri henkilöiden välillä ja arvostelua.

### Palvelukuvaus

Vaatimusmäärittely tuotteeseen Theses Evaluation Tool.

### Vaatimusmäärittelytyön tilaaja

Saharinen Karo. Velho

### Vaatimusmäärittelyn toimittaja

Hakamäki Timo. Opiskelija

## Asiakastarina

Opiskelija Taneli Touhukas on saanut opinnäytetyönsä aiheesta x valmiiksi ja hänen täytyisi aloittaa 'opparin palloittelu'. Hänen onnekseen on juuri tänä vuonna otettu käyttöön järjestelmä, joka sallii palautuksen ja arvionnin web-sovelluksen kautta.
Vanhana ATK- onnistujana, Taneli ottaa ilomielin mahdollisuuden vastaan testata tällaista järjestelmää ja tuuppaa dokumenttinsa sovelluksen inboxiin. Tämän Taneli luonnollisesti pystyy tekemään vasta, kun hänet on vahvasti tunnistettu, eli pankkitunnuksilla. Taneli ymmärtää että moinen varmistus on tarpeen, jottei kuka tahansa munaton apina pääse esiintymään toisena ja aiheuttamaan sekaannusta ja meihemiä järjestelmässä.

## Asiakaspolku (Customer Journey)


## Yleiset käyttötapaukset (General Use Cases)


## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)


| Id | Vaatimuksen kuvaus |
|:-:|:-:|:-:|:-:|
| FUN001 | Kun tietoja lisätään, niistä tulee näytölle kuittaus | 
| FUN002 | Kun tietoja muokataan, niistä tulee näytölle kuittaus | 
| FUN003 | Henkilön lisäämisestä lähtee sposti ko henkilölle | 
| FUN004 | Henkilön lisäämisen jälkeen lähtee spostina linkki käyttäjälle, jota kautta itse järjestelmään pääsee | 
| FUN005 | Kun arviointi on tehty, siitä tulee kirjaus järjestelmään | 
| FUN006 | Jos salasana syötetään väärin 3 kertaa 5 min sisään, ylläpitäjälle sposti | 
| FUN007 | Jos salasana syötetään väärin 3 kertaa 5 min sisään, parin tunnin IP-banni | 
| FUN008 | Toisen tunnuksilla ei voi kirjautua järjestelmään | 
| FUN009 | Järjestelmän pitää pystyä hakemaan opiskelijan ID:n perusteella hänen loput tietonsa | 
| FUN010 | Kun kaikkien arvioijien tiedot on täytetty, järjestelmä luo arviointisivuston | 


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)


| Id | Vaatimuksen kuvaus |
|:-:|:-:|:-:|:-:|
| NFU001 | Järjestelmän tulee toimia kaikilla yleisimmällä selaimilla | 
| NFU002 | Kielivaihtoehtoina suomi ja englanti | 
| NFU003 | Toimii väh. 200:n yhtaikaisen käyttäjän käyttäessä ohjelmaa | 
| NFU004 | Toimii LAMP-stackin ulkopuolellakin | 
| NFU005 | Ylläpito- ja päivitystoimet eivät katkaise käyttömahdollisuutta | 


### Suorituskyky (Performance Requirements)


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| PER001 | Opiskelijan tiedot tulee kirjautumisen yhteydessä löytyä ja kyetä näyttämään alle sekunnissa, olettaen etteivät nettiyhteydet takkua | 
| PER002 | Arviointisivuston luomisen tulee tapahtua alle 3 sekunnin |


### Tietoturva (Data Security Requirements)


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| SEC001 | Vain opinnäytetyön arvioijien tulee päästä tarkastelemaan dokumentteja | 
| SEC002 | Yhteyden pitää olla salattu | 
| SEC003 | Jos järjestelmässä ei tehdä mitään 15 min, järjestelmä kirjaa käyttäjän automaattisesti ulos | 


## Palvelu MockUp-prototyyppi



## Tärkeimmät tunnistetut ominaisuudet (Features)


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


*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 


