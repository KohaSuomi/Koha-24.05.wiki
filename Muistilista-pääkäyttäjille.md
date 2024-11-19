Muistettava tehdä

## Ennen versionvaihtoa

### Onko järjestelmäasetukset kunnossa?

Tarkista, että kaikki järjestelmäasetukset (myös esim. IntranetUserCSS ja IntranetUserJS) ovat oikeassa kuosissa, koska ne kopioidaan tuotantoon versionvaihdossa. Huomioi, että osa JS-rimpsuista on muutettu CSS-rimpsuiksi.

Järjestelmäasetukset kopioidaan nexteiltä tuotantoon.

### Käy läpi JS-liitännäiset

Käy läpi kaikki JS-liitännäiset ja poista niitä vastaavat rimpsut IntranetUserJS-järjestelmäasetuksesta, jotta ne eivät ole tuplasti sekä liitännäisessä että asetuksessa. [IntranetUserJS-wikiin](https://github.com/KohaSuomi/Koha-24.05/wiki/IntranetUserJS) on lisätty JS-rimpsut, joita ei muuteta liitännäiseksi. 

JS-liitännäisten asetukset kopioidaan nexteiltä tuotantoon.


### Ota Finnasta pois päältä kirjautuminen

Ota kirjautuminen pois käytöstä Finnasta ennen h-hetkeä eli versionvaihdon aloitusta su 17.11.2024 klo 19. Se onnistuu Finnan hallintaliittymässä "tunnistautuminen kirjastokortilla" -kohdasta. Rasti pois oman kimpan kohdalta.

## Versionvaihdon jälkeen


### Valitse mtype-indeksille auktorisoitu arvo

mtype-indeksille eli aineistotyypeille pitää valita auktorisoiduksi arvoksi MTYPE, jotta tiedonhaussa näkyy Fasetin kohdalla auktorisoidun arvon kuvaus eikä tunniste.

Mene Ylläpito -> Hakukoneen asetukset (Elasticsearch) -> Nimeketietueet -> Rullaa ihan alas Fasettien asetuksiin -> Valitse mtype-indeksille auktorisoiduksi arvoksi MTYPE -> Tallenna

![353799850-33a67511-cd59-42c8-b1e3-0d3419a58fa7](https://github.com/user-attachments/assets/1833b557-ea0a-4556-9be7-55050fadba18)

Se näyttää tältä tiedonhaussa valinnan jälkeen

![353799923-ea08eaa6-f953-40a5-8de3-3ce1dfdf7b01](https://github.com/user-attachments/assets/7d9b4776-48b0-4e0a-a952-817d2550fee8)

### Järjestä fasetit haluttuun järjestykseen

Jos joudutaan tekemään täydellinen uudelleenindeksointi, menevät fasettien järjestys hukkaan. Ne pitää järjestää uudelleen haluttuun järjestykseen indeksoinnin jälkeen.

Mene Ylläpito -> Hakukoneen asetukset (Elasticsearch) -> Nimeketietueet -> Rullaa ihan alas Fasettien asetuksiin -> Vedä hiirellä fasetit oikeaan järjestykseen -> Tallenna

### Piilota varaussivulla asiakastulostaulukosta syntymäaika, osoite ja puhelinnumero

Varauksentekosivulla on aiemmin piilotettu kovakoodauksella asiakashaun tulostaulukosta syntymäaika, osoite ja puhelinnumero, jotta vähennetään turhia asiakastietojen katseluja. Taulukossa ei ollut aiemmin mahdollisuutta ylläpidossa säätää sarakkeiden näkyvyyttä. Nyt tuo mahdollisuus on, joten käykää päivityksen jälkeen säätämässä piiloon nuo kolme saraketta klikkaamalla Configure/Määrittele-nappia saatuanne ensin varaussivun asiakashaussa tuloksia. Oikea kohta on table_borrowers. Sarakkeet kannattaa piilottaa niin, että käyttäjät eivät saa niitä itse näkyville, eli lisätään myös oikeanpuoleiseen sarakkeeseen rastit.

![kuva](https://github.com/user-attachments/assets/66a48fd2-e148-4305-bb36-f065be3ad9d4)

### Käy tarvittaessa muuttamassa Kokoelmat-taulukossa näytettävien niteiden määrän oletusarvo

Tietueen perustiedot-sivulla näytetään oletuksena Kokoelmat-taulukossa 20 nidettä. Käy tarvittaessa muuttamassa oletusmäärä Taulujen asetukset -sivulla toiseksi. Sinne pääsee joko Ylläpidon kautta tai klikkaamalla perustiedot-sivulla Määrittele-nappia nidetaulukon oikeasta yläreunasta. Tee määritys sekä  holdings_table että otherholdings_table -kohtaan, jos kimpassa on Kokoelmat jaettu kirjautuneen kirjaston ja muiden kirjastojen mukaan kahdelle välilehdelle.

Liittyy [tikettiin #148](https://github.com/KohaSuomi/Koha-24.05/issues/148) 

![kuva](https://github.com/user-attachments/assets/ce167490-a964-4160-8b2f-04e7a0525a20)

### Liitännäiset
#### Muutos liitännäisten käsittelyssä palvelimilla

Liitännäiset tullaan jatkossa asentamaan hakemistoon, joka on jaettu kaikkien tietyssä roolissa olevien kontainereiden kesken. Tämä tarkoittaa sitä, että kun tähän hakemistoon viedään uusi liitännäinen, se asentuu jokaiseen kimppaan automaattisesti. Liitännäiset, joita kimpassa ei haluta käyttää, tulee käydä ottamassa pois käytöstä sivulla Ylläpito->Liitännäiset->Toiminnot->Poista käytöstä.

Muutoksen tarkoitus on yksinkertaistaa liitännäisten asentamista ja käsittelyä palvelimella.

#### Liitännäisten kopiointi nexteiltä

Liitännäiset kopioidaan nexteiltä automaattisesti tuotantoihin. Kopioinnissa otetaan huomioon vain ne liitännäiset joita tuotannossa ei ole aiemmin ollut. Kopiointi ei siis vaikuta tuotannossa jo olevien liitännäisten asetuksiin eikä näiden liitännäisten asetuksien tarvitse olla nexteillä täysin kunnossa.

#### Ohjeet liitännäisten tarkistamiseen:
1. Käy läpi asennetut liitännäiset ja varmista, että ne vastaavat testiltä löytyviä liitännäisiä.
2. Ota käyttöön ne liitännäiset, jotka kimpassasi ovat olleet aiemminkin käytössä. Ota huomioon, että osa näistä liitännäisistä on voinut poistua käytöstä.
3. Poista käytöstä ne liitännäiset joille ei ole tarvetta. 
4. Tarkista liitännäisten asetukset varsin js-liitännäisten osalta.

### Tarkista IntranetUserJS: Validate mobile numbers and uncheck messaging preferences -liitännäisen määritys

Tarkista _IntranetUserJS: Validate mobile numbers and uncheck messaging preferences_ -liitännäisen määrityksestä, että puhelinnumeron tarkistukseen käytettävä regex on oikein.

### Raporttien linkit muuttuneet

Raporttien osoite on muuttunut, joten jos olette lisänneet suoria linkkejä ajettaviin raportteihin, niin ne pitää korjata. Myös käyttäjiä kannattaa hoksauttaa päivittämään mahdolliset kirjanmerkit selaimistaan.