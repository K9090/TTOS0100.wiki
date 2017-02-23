## Ensimmäinen kirjautuminen TET- palveluun

Opiskelija-käyttäjä luo tunnukset ja kirjautuu ensimmäisen kerran järjestelmään sekä lataa järjestelmään tuotoksensa.


![](https://raw.githubusercontent.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/master/images/Actor%20ja%20case.png)


### Laatija

  * Tehnyt: Hakamäki Timo
  * 16.2.2017 / v0.1
  * Tunnusten luonti ja sisään kirjautuminen
	
### Käyttäjäroolit
| Roolit | Oikeudet |
|:-:|:--|
| Opiskelija | Luku- ja kirjoitusoikeudet |
| Koulutusvastaava | Lukuoikeudet sekä oikeudet aktivoida uusi opiskelija-käyttäjä järjestelmään |
| Arvioijat | Lukuoikeudet |
| Järjestelmän ylläpitäjä | Kaikki oikeudet |

### Esitiedot/ehdot	

  * Opinnäytetyön tulee olla esiarvosteluun kelpaavassa vaiheessa ja koulutusvastaavan tulee olla aktivoinut opiskelijalle tunnukset järjestelmään.

### Käyttötapauksen kuvaus

1) Opiskelija saa koulun sähköpostiinsa linkin, josta pääsee rekisteröimään TET-järjestelmän käyttäjäksi.

2) Opiskelijalle on varattu oma opiskelijatunnus käyttötunnukseksi järjestelmään ja hän luo salasanan.

3) Opiskelijalle esitetään seuraavalla sivulla hänen tietonsa ja hän vahvistaa ne oikeiksi. (3.1)

4) Opiskelija lataa opinnäytetyönsä järjestelmään, raahaamalla ks. tiedoston 'Upload'-alueen päälle ja vahvistaa 'Jep'-napilla lataamisen. (4.1)

5) Opiskelija saa ilmoituksen onnistuneesta latauksesta ja sidosryhmille lähetetyistä ilmoituksista.


### Poikkeukset
 
  3.1)	Opiskelijan tiedoissa on häikkää, hän muokkaa niitä vahvistusruudussa ja tallentaa/vahvistaa ne.

  4.1)  Latauksessa ilmenee ongelmia. Järjestelmä ilmoittaa epäonnistuneesta latauksesta ja neuvoo palaamaan edelliselle sivulle ja kokeilemaan uudelleen.

	
### Lopputulos	

Ketjun päätteeksi opiskelijan opinnäytetyö löytyy TET-järjestelmästä, kaikkien kyseisen työn kanssa tekemisissä olevien henkilöiden luettavissa ja arvosteltavissa.

### Muut vaatimukset
| Vaatimustunnus | Vaatimuksen kuvaus |
|:-:|:--|
| PER001 | Opiskelijan tiedot tulee kirjautumisen yhteydessä löytyä ja kyetä näyttämään alle sekunnissa, olettaen etteivät nettiyhteydet takkua |
| PER002 | Arviointisivuston luomisen tulee tapahtua alle 3 sekunnin |
| SEC001 | Vain opinnäytetyön arvioijien tulee päästä tarkastelemaan dokumentteja |
| SEC002 | Yhteyden pitää olla salattu |
| SEC003 | Jos järjestelmässä ei tehdä mitään 15 min, järjestelmä kirjaa käyttäjän automaattisesti ulos |


### Käyttötiheys

- n.200 kertaa kuukaudessa.

