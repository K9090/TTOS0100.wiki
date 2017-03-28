# Tiedostojen lataaminen palvelimelle

### Testitapaus ID  : Test004

  * Testitapauksen suunnittelija: Hakamäki Timo
  * Testitapauksen hyväksyjä: Sama mies
  * Luontipvm : 28.03.2017

### Päivityshistoria

* versio 0.1 - 28.03.2017 - Hakamäki Timo - testitapaus luotu

### Testin kuvaus

Tiedostojen lataaminen palvelimelle.

### Testin tavoite

Sivuston 'Drag-and-drop' ja 'Browse' -toimintojen avulla, palvelimelle ladattujen tiedostojen todentaminen. Tämän tulee myös toimia moitteetta, vaikka käyttäjiä olisi kuinka monta yhtaikaa lataamassa tiedostojaan.

### Linkit

  * Vaatimus: [NFU003]() Toimii väh. 200:n yhtaikaisen käyttäjän käyttäessä ohjelmaa (skaalautuvuus minimistä ylöspäin myös tarpeen)
  * Vaatimus: [FUN001]() Kun tietoja lisätään, niistä tulee näytölle kuittaus

### Alkutilanne (Pre-state): 

Riittävästi testaajaa simuloivia virtuaalikäyttäjiä (väh. 200) lataamassa tiedostojaan.

### Testiaskeleet (Test Steps)

Toista seuraavat testiaskeleet

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Siirrä testitiedosto (noin 5mb -kokoinen .docx -tiedosto) Drag-and-droppiin | 'Tiedosto vastaanotettu' -viesti tulee näkyviin kaikille virtuaalikäyttäjille, että myös testaajalle |
| 2. Etsi ja lataa testitiedosto (noin 5mb -kokoinen .docx -tiedosto) Browsella | 'Tiedosto vastaanotettu' -viesti tulee näkyviin kaikille virtuaalikäyttäjille, että myös testaajalle |
| 3. Varmista pistokokein että testitiedostot saapuivat tietovarastoon ja ehjinä | Tiedostot saapuvat ja pysyvät ehjinä |
| 4. Lisää virtuaalikäyttäjiä 200 ja toista kohdat 1-3. | So much WIN!!! |
| 5. Toista edellisiä askelia niin kauan kunnes järjestelmä kyykkää | 'Tiedoston lataus epäonnistui' -viesti ilmestyy joillekin |
| 6. Vähennä virtuaalikäyttäjiä 10 kerrallaan ja toista kohdat 1-3. | Löydä maksimikapasiteetti |

### Huomioitava testin aikana

 * *Huomioi:* Todennäköisesti tarpeetonta ylittää 1500 yhtaikaista käyttäjää testauksen aikana...

### Testin lopputilanne (End-State)

Tiedostojen lataus onnistui ja ne saapuivat ehjinä perille. Max-kapasiteetti palvelulle löydetty.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS: Kts. 'Testin lopputilanne'

FAIL: Tiedostojen lataus epäonnistui satunnaisesti ja/tai saapuneet tiedostot pirstaleina tai max käyttäjämäärä yhtaikaa alle 200.