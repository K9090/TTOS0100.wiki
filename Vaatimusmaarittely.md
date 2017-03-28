# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakaspolku](Asiakaspolku)
* [Asiakastarina](Asiakastarina)
* [Sidosryhmäkuva](Sidosryhmakuva)
* [MockUp](MockUp)
* [Tärkeimmät ominaisuudet]()

## Johdatus
Alku jollekin kauniille!
Eli tuotteelle joka nopeuttaa opinnäytetöiden liikuttelua ja arvostelua kaikilla sidosryhmilla.

### Palvelukuvaus

Vaatimusmäärittely tuotteeseen 'Theses Evaluation Tool'.

### Vaatimusmäärittelytyön tilaaja

Saharinen Karo. Velho

### Vaatimusmäärittelyn toimittaja

Hakamäki Timo. Opiskelija

### Asiakasprofiilit

* [Profiili 1](https://github.com/K9090/TTOS0100/wiki/Profiili-1)
* [Profiili 2](https://github.com/K9090/TTOS0100/wiki/Profiili-2)
* [Profiili 3](https://github.com/K9090/TTOS0100/wiki/Profiili-3)
* [Profiili 4](https://github.com/K9090/TTOS0100/wiki/Profiili-4)
* [Profiili 5](https://github.com/K9090/TTOS0100/wiki/Profiili-5)
* [Profiili 6](https://github.com/K9090/TTOS0100/wiki/Profiili-6)

### Käyttötapaukset

![Use cases](https://github.com/K9090/TTOS0100/blob/master/Use_Case.PNG)

[Ensimmäinen kirjautuminen](https://github.com/K9090/TTOS0100/wiki/Use-Case-1)

[Hyökkäys](https://github.com/K9090/TTOS0100/wiki/Use-Case-2)

### Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

| Id | Vaatimuksen kuvaus |
|:-:|:--|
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


### Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

| Id | Vaatimuksen kuvaus |
|:-:|:--|
| NFU001 | Järjestelmän tulee toimia kaikilla yleisimmällä selaimilla | 
| NFU002 | Kielivaihtoehtoina suomi ja englanti (kukaan ei tykkää ruotsin kielestä) | 
| NFU003 | Toimii väh. 200:n yhtaikaisen käyttäjän käyttäessä ohjelmaa (skaalautuvuuden tulee joustaa ylöspäin) | 
| NFU004 | Toimii LAMP-stackin ulkopuolellakin | 
| NFU005 | Ylläpito- ja päivitystoimet eivät katkaise käyttömahdollisuutta | 


### Suorituskyky (Performance Requirements)

| Id | Vaatimuksen kuvaus |
|:-:|:--|
| PER001 | Opiskelijan tiedot tulee kirjautumisen yhteydessä löytyä ja kyetä näyttämään alle sekunnissa, olettaen etteivät nettiyhteydet takkua | 
| PER002 | Arviointisivuston luomisen tulee tapahtua alle 3 sekunnin |


### Tietoturva (Data Security Requirements)

| Id | Vaatimuksen kuvaus |
|:-:|:--|
| SEC001 | Vain opinnäytetyön arvioijien tulee päästä tarkastelemaan dokumentteja | 
| SEC002 | Yhteyden pitää olla salattu | 
| SEC003 | Jos järjestelmässä ei tehdä mitään 15 min, järjestelmä kirjaa käyttäjän automaattisesti ulos | 

### Keskeisimmät ominaisuudet

* [Kirjautuminen](https://github.com/K9090/TTOS0100/wiki/Kirjautuminen)
* [Käyttökielen vaihto](https://github.com/K9090/TTOS0100/wiki/K%C3%A4ytt%C3%B6kielen-vaihto)
* [Suojaus](https://github.com/K9090/TTOS0100/wiki/Suojaus)

### Testitapaukset

1. [Murtautuminen järjestelmään](https://github.com/K9090/TTOS0100/wiki/Testitapaus-1)
2. [Kirjautuminen TET-järjestelmään](https://github.com/K9090/TTOS0100/wiki/Testitapaus-2)
3. [Käyttökielen vaihtaminen](https://github.com/K9090/TTOS0100/wiki/Testitapaus-3)
4. [Tietojen lataaminen palvelimelle]](https://github.com/K9090/TTOS0100/wiki/Testitapaus-4)
5. [Palvelun käyttö eri selaimilla](https://github.com/K9090/TTOS0100/wiki/Testitapaus-5)

### MockUp-prototyyppi
[Linkki prototyyppiin](https://www.fluidui.com/editor/live/livePreview/cF8ydVpuU29VRzFGNWh4enY4R3dJcm9xS3M1dGJ4U1MwMw==)

