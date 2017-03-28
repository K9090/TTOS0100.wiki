# Murtautuminen järjestelmään

### Testitapaus ID  : Test001

  * Testitapauksen suunnittelija: Hakamäki Timo
  * Testitapauksen hyväksyjä: Sama mies
  * Luontipvm : 28.03.2017

### Päivityshistoria

* versio 0.1 - 28.03.2017 - Hakamäki Timo - testitapaus luotu

### Testin kuvaus

Murtautuminen arviontisovellukseen käyttämällä validia sähköpostiosoitetta.

### Testin tavoite

Varmistaa salasanan murtovarmuus vs. 'Dictionary'- hyökkäys.

### Linkit

  * Vaatimus: [FUN006]() Jos salasana syötetään väärin 3 kertaa 5 min sisään, ylläpitäjälle sposti
  * Vaatimus: [FUN007]() Jos salasana syötetään väärin 3 kertaa 5 min sisään, parin tunnin IP-banni
  * Vaatimus: [FUN008]() Toisen tunnuksilla ei voi kirjautua järjestelmään
  * Ominaisuus: [Käyttökielen vaihto](https://github.com/K9090/TTOS0100/wiki/K%C3%A4ytt%C3%B6kielen-vaihto)

### Alkutilanne (Pre-state): 

Botti ohjelmoitu testaamaan arviointisivuston salasanakenttään salasanoja Dictionary:stä. Käytössä VPN-yhteys, joka vaihtaa ulostulo IP:tään aina, joka toisen salasanan testauksen jälkeen?

### Testiaskeleet (Test Steps)

Toista seuraavat testiaskeleet

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Syötä validi sähköpostiosoite sille varattuun kenttään | Botti osaa jatkossa täyttää ks. kentän automaattisesti |
| 2. Kytke kräkkäysrigisi pyörimään ja lähde vaikka kaljalle, anna pyöriä 24h | Kaljasta tuli krapula... |
| 3. Tarkista 24h:n jälkeen pääsitkö sisään | Et päässyt sisään |
| 4. Kytke VPN-sukkulointi pois ja tarkista, että saat bannin kolmen epäonnistuneen kirjautumisyrityksen jälkeen | Saat bannin kahdeksi tunniksi |

### Huomioitava testin aikana

 * *Huomioi:* Validi sähköpostiosoite syötettävä sille varattuun kenttään oikein.

### Testin lopputilanne (End-State)

Järjestelmään ei päässyt sisälle ja lopuksi tuli vielä banni.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS: ...lukee tuossa lopputilanteen kuvauksessa.

FAIL: Murtautuminen onnistui.