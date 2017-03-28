# Palvelun käyttö eri selaimilla

### Testitapaus ID  : Test005

  * Testitapauksen suunnittelija: Hakamäki Timo
  * Testitapauksen hyväksyjä: Sama mies
  * Luontipvm : 28.03.2017

### Päivityshistoria

  * versio 0.1 - 28.03.2017 - Hakamäki Timo - testitapaus luotu

### Testin kuvaus

Testataan arviointisivuston toiminta eri selaimilla.

Testattavat selaimet:
* Mozilla Firefox
* Google Chrome
* Microsoft Edge
* Internet Explorer (v11)
* Apple Safari
* Opera

### Testin tavoite

Samat tiedot ja sivuston elementit näkyvät kaikilla selaimilla. Skandimerkistö toimii (åäö/ÅÄÖ).

### Linkit

  * Vaatimus: [NFU001]() Järjestelmän tulee toimia kaikilla yleisimmällä selaimilla

### Alkutilanne (Pre-state): 

Kaikki testattavat selaimet on asennettu ja testattu muussa käytössä hyvin toimiviksi (IE:n tapauksessa jätetään sana 'hyvin' pois).
Sivuston linkki ongittu esille ja nettiyhteys pelittää.

### Testiaskeleet (Test Steps)

Toista seuraavat testiaskeleet

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Tarkista näkyvältä sivulta, että kaikki elementit näkyvät oikein | Elementit näkyvät kuten niiden pitääkin |
| 2. Tarkista näkyvällä sivulla esiintyvien skandimerkkien toimivuus | Skandit näkyvät oikein |
| 3. Vaihda arviointisivuston seuraavalle sivulle ja aloita kohdasta 1. uudestaan | Seuraavalle sivulle pääsi |
| 4. Kaikkien arviointisivujen läpikäynnin jälkeen, vaihda selainta ja aloita alusta | Selainten välillä ei eroavaisuuksia |


### Huomioitava testin aikana

 * *Huomioi:* Kaikki sivut, mukaanlukien latauksen tai arvioinnin epäonnistumisesta raportoiva sivu, tulee tarkastaa.

### Testin lopputilanne (End-State)

Selainten välillä ei ilmene eroja.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS: Selainten välillä ei ilmene eroja... paitsi IE:lle voi hieman madaltaa rimaa.

FAIL: Selainten välillä ilmenee eroja.