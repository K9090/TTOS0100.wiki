# Kirjautuminen TET-järjestelmään

### Testitapaus ID  : Test002

  * Testitapauksen suunnittelija: Hakamäki Timo
  * Testitapauksen hyväksyjä: Sama mies
  * Luontipvm : 28.03.2017

### Päivityshistoria

* versio 0.1 - 28.03.2017 - Hakamäki Timo - testitapaus luotu

### Testin kuvaus

Kirjautuminen arviontisovellukseen, käyttäjätunnusten aktivoinnin jälkeen.

### Testin tavoite

Varmistaa kirjautumisen toimivuus.

### Linkit

  * Vaatimus: [FUN004]() Henkilön lisäämisen jälkeen lähtee spostina linkki käyttäjälle, jota kautta itse järjestelmään pääsee
  * Vaatimus: [FUN008]() Toisen tunnuksilla ei voi kirjautua järjestelmään
  * VAatimus: [FUN009]() Järjestelmän pitää pystyä hakemaan opiskelijan ID:n perusteella hänen loput tietonsa
  * Vaatimus: [PER001]() Opiskelijan tiedot tulee kirjautumisen yhteydessä löytyä ja kyetä näyttämään alle sekunnissa, olettaen etteivät nettiyhteydet takkua
  * Ominaisuus: [Kirjautuminen](https://github.com/K9090/TTOS0100/wiki/Kirjautuminen)

### Alkutilanne (Pre-state): 

Seurattu spostilla saapunutta linkkiä arviointisivuston kirjautumissivulle.

### Testiaskeleet (Test Steps)

Toista seuraavat testiaskeleet

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Syötä validi sähköpostiosoite sille varattuun kenttään | Näppis hiljenee hetkeksi... |
| 2. Syötä validi salasana sille varattuun kenttään | Näppis hiljenee jälleen hetkeksi... |
| 3. Klikkaa namiskaa 'Kirjaudu' | Kirjautuminen onnistui |
| 4. Tarkista että kirjautumisen jälkeisellä sivulla, esitäytetyt tiedot ovat oikein | Esitäytetyt tiedot ovat oikein |

### Huomioitava testin aikana

 * *Huomioi:* Testattava myös ylläpitäjän tunnuksilla.

### Testin lopputilanne (End-State)

Järjestelmään pääsi sisälle ja sen näyttämät henkilötiedot ovat linjassa kirjautumiseen käytetyn henkilön tietojen kanssa.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS: ...tuo End-State tuossa.

FAIL: Järjestelmään ei päässyt kirjautumaan tai sivuston näyttämät tiedot kuuluvat toiselle käyttäjälle.