# Ominaisuus Suojaus

### Kuvaus

Arviointijärjestelmän tulee olla jämptisti ja kaikille peruskäyttäjille tasapuolisesti suojattu. Siksi salasanoja ei anneta käyttäjien määriteltäviksi, vaan ne generoidaan käyttäjätiliä aktivoitaessa.

### Mahdolliset käyttäjätarinat (User Storys)

* Käyttäjänä (opiskelija, arvioija) haluan etteivät ulkopuoliset pääse käsiksi arviointeihin ja palveluun ladattuihin tiedostoihin.
* Ylläpitäjänä haluan samaa kuin käyttäjä, mutta tarvitsen myös vielä peruskäyttäjää järeämmän Master -salasanan.

### Ominaisuuteen liittävät toiminnalliset vaatimukset
| Id | Vaatimuksen kuvaus |
|:-:|:--|
| FUN006 | Jos salasana syötetään väärin 3 kertaa 5 min sisään, ylläpitäjälle sposti | 
| FUN007 | Jos salasana syötetään väärin 3 kertaa 5 min sisään, parin tunnin IP-banni | 
| FUN008 | Toisen tunnuksilla ei voi kirjautua järjestelmään |

### Ominaisuuteen liittyvät testitapaukset

| Testi | Testin lähde |
|:-:|:--|
| [Murtautuminen järjestelmään](https://github.com/K9090/TTOS0100/wiki/Testitapaus-1) | Toisen tunnuksilla ei voi kirjautua järjestelmään, vaatimus FUN008 |
