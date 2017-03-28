# Ominaisuus Suojaus

### Kuvaus

Arviointijärjestelmän tulee olla jämptisti ja kaikille peruskäyttäjille tasapuolisesti suojattu. Siksi salasanoja ei anneta käyttäjien määriteltäviksi, vaan ne generoidaan käyttäjätiliä aktivoitaessa.

### Tärkeimmät ominaisuusten liittyvät käyttötapaukset (Use Cases)

* [Use Case 2](https://github.com/K9090/TTOS0100/wiki/Use-Case-2)

### Mahdolliset käyttäjätarinat (User Storys)

* Käyttäjänä (opiskelija, arvioija) haluan etteivät ulkopuoliset pääse käsiksi arviointeihin ja palveluun ladattuihin tiedostoihin.
* Ylläpitäjänä haluan samaa kuin käyttäjä, mutta tarvitsen myös vielä peruskäyttäjää järeämmän Master -salasanan.

### Ominaisuuteen liittävät toiminnalliset vaatimukset

| Id | Vaatimuksen kuvaus |
|:-:|:--|
| FUN006 | Jos salasana syötetään väärin 3 kertaa 5 min sisään, ylläpitäjälle sposti | 
| FUN007 | Jos salasana syötetään väärin 3 kertaa 5 min sisään, parin tunnin IP-banni | 
| FUN008 | Toisen tunnuksilla ei voi kirjautua järjestelmään |

### Ominaisuuteen liittävät tietoturva vaatimukset

| Id | Vaatimuksen kuvaus |
|:-:|:--|
| SEC001 | Vain opinnäytetyön arvioijien tulee päästä tarkastelemaan dokumentteja | 
| SEC002 | Yhteyden pitää olla salattu | 
| SEC003 | Jos järjestelmässä ei tehdä mitään 15 min, järjestelmä kirjaa käyttäjän automaattisesti ulos | 

### Ominaisuuteen liittyvät testitapaukset

| Testi | Testin lähde |
|:-:|:--|
| [Murtautuminen järjestelmään](https://github.com/K9090/TTOS0100/wiki/Testitapaus-1) | Toisen tunnuksilla ei voi kirjautua järjestelmään, vaatimus FUN008 |
