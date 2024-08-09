## Hankinta

### Poistetun tietueen tiedon näyttäminen tilauskorissa

[10758](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=10758) Show bibliographic information of deleted records in acquisition baskets


![kuva](https://github.com/user-attachments/assets/5d07bf05-ba9f-4fda-8832-a15f77cc0afa)

Tilauskorin yhteenvedossa näkyy jatkossa myös poistettujen tietueiden nimeke. Huomioi, että nimeke näkyy vain, jos poistetun tietueen biblionumber on tallennettu - ominaisuus on tullut Kohaan mukaan versiossa 23.05. Koha-Suomessa tämä tarkoittaa niitä tietueita, jotka on poistettu toukokuun 2024 päivityksen jälkeen.


### Peruttujen tilausrivien poistomahdollisuus

[18360](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=18360) Allow deletion of cancelled order lines

![kuva](https://github.com/user-attachments/assets/f1fc6f04-cb27-4b65-adb4-a68b62e81b13)

Perutut tilausrivit pystyy jatkossa poistamaan avoimesta tilauskorista.

### Tilauskorin yksisivuiseen pdf:ään muokattavuutta

[33393](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=33393) Modify sentence above the order table in English 1-page order PDF

Tämä lisää uuden 1PageOrderPDFText-järjestelmäasetuksen, jolla voi lisätä yksisivuiseen englantilaiseen pdf-tilaukseen kolme riviä omaa tekstiä.

## Kuvailu

### Kuvailutietueen muokkauksen lukitus

[31791](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=31791) Add the ability to lock records to prevent modification through the Koha staff interface

Uusi toiminnallisuus, jolla pystytään estämään tietueiden muokkaus, kun ne tulevat määritetyistä tietuelähteistä. Tietuelähteen tunnuksen pystyy tällä hetkellä lisäämään tietueelle vain APIn kautta. Tulossa on myös joskus tulevaisuudessa ominaisuus, jolla tarpeellisella käyttäjäoikeudella olevat käyttäjät voivat määrittää tietuelähteen tietueelle manuaalisesti.

### Kuvailuvirheisin ratkaisutyypit

[32435](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=32435) Add resolution types to catalog concerns

Tämä lisää uuden TICKET_RESOLUTION -auktorisoidun arvon tyypin. Sitä voi käyttää tarvittaessa, kun kuvailutietojen virheilmoituksia ratkaisee.

### Linkki teokseen tietueiden yhdistelyssä

[35034](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=35034) Add link to the bibliographic records when they are selected for merging

Kuvailutietojen yhdistelyyn on lisätty linkit yhdistämisen alla oleviin tietueisiin.

![kuva](https://github.com/user-attachments/assets/60c37e29-ab36-48ae-9226-102a8ea1e2de)

### Ratkaistujen kuvailuvirheilmoitusten piilotusmahdollisuus

[33494](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=33494) Catalog concerns – Toggle ‘Hide resolved’ and ‘Show all’

Kuvailuvirheiden ylläpitoon on lisätty mahdollisuus piilottaa ja tuoda esille ratkaistut virheilmoitukset.

![kuva](https://github.com/user-attachments/assets/fc0bb9d7-a547-4f40-a30c-aa6465e4d273)

### Kuvailuvirheille tiketin tilalle auktorisoituja arvoja

[35628](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=35628) Add optional statuses to catalog concerns

Tämä ominaisuus lisää uuden TICKET_STATUS -auktorisoidun arvon tyypin. Sitä voi käyttää, kun kuvailuvirheiden ilmoituksia käsitellään.

### Kuvailuvirheiden tiketille mahdollisuus lisätä käsittelijä

[35657](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=35657) Add ability to assign tickets to librarians for catalog concerns

Kuvailuvirheiden tiketeille on lisätty mahdollisuus lisätä tiketille käsittelijä.

Käsittelijän lisääminen Tiedot-modaalissa:
![kuva](https://github.com/user-attachments/assets/b11de6b9-b1c9-4ded-b292-2488fc3b15af)

Käsittelijä näkyy Tila-sarakkeessa:
![kuva](https://github.com/user-attachments/assets/107657a0-85ba-40ed-9171-d4bdbb79aa1e)


### Kentän kopiointi ei kopioi auktorisoitua arvoa uuteen kenttään

[36156](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36156) Don’t duplicate selected value when a field or subfield linked to an authorized value is repeated

Aiemmin, jos osakenttään oli linkitetty auktorisoitu arvo ja kenttä sitten kopioitiin tietueen muokkauksessa, valittuna ollut auktorisoitu arvo kopioitui myös uuteen kenttään. Nyt auktorisoitu arvo ei enää kopioidu uuteen kenttään. Kopioitu kenttä on siis tyhjä.

![kuva](https://github.com/user-attachments/assets/3ad5279e-d6da-42aa-a5db-63822ae1f462)


## Lainaus ja palautus

### Palautusilmoitusten merkitseminen automaattisesti ratkaistuksi

[27753](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=27753) Automate resolution of return claim when checking in an item

Kohaan on lisätty kaksi uutta järjestelmäasetusta ‘AutoClaimReturnStatusOnCheckin’ ja ‘AutoClaimReturnStatusOnCheckout’, joilla voi määrittää palautusilmoituksen automaattisesti ratkaistuksi palautettaessa/lainattaessa. Kummatkin asetukset antavat valita "Löytyi kirjastosta" tai "Asiakas palautti" -vaihtoehtojen välillä ratkaisuksi. Oletuksena on tyhjä, eli ominaisuus on silloin pois käytöstä.

Palautusilmoitukset käytössä ainakin Lumme-kirjastoissa.


### Siirto-sivulle mahdollisuus tulostaa kuljetuskuitti

[31671](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=31671) Add button to print transfer slips to the ‘Transfer items’ page

Lainaus ja palautus -osiossa Siirto-toiminnossa on mahdollista tulostaa kuljetuskuitti niteille, jotka on juuri laitettu kuljetukseen toiseen kirjastoon.

![kuva](https://github.com/user-attachments/assets/56058007-498b-4c81-a1d0-89490247c738)

### Selkeämpi ilmoitus useampaa varausta peruuttaessa

[33174](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=33174) Have better indication when one is cancelling multiple holds on a record

This improves the confirmation message when multiple holds are cancelled to include the number of holds to be cancelled.

### Ennakkovaraukset näkyviin asiakkaan tietoihin

[33737](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=33737) Add bookings to patron details

This enhancement exposes a patron’s bookings in their details page in the staff interface.

### Huomauta virkailijaa noudettavista varauksista lainatessa

[34668](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=34668) Notify staff with a pop-up about waiting holds for a patron when checking out

Huom! Tämä toimii ainakin sandboxissa väärin. Ilmoitus tulee kaikille asiakkaille aina lainatessa, vaikka asiakkaalla ei olisi edes varausta.

1.8.2024: Tähän on korjaus bugissa [37055](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=37055), tällä hetkellä viety versioon 24.11.

This enhancement adds a new system preference, WaitingNotifyAtCheckout, that generates a pop-up in the circulation module alerting staff that the patron they are checking out items to also has holds waiting for them.

### Noutoa odottavien varausten raportin taulukoille voi määrittää oletusjärjestämissarakkeen

[36096](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36096) Add ability to select default sort and display length for tables on ‘Holds awaiting pickup’ page

### Ennakkovaraukselle lisätty noutopaikka

[36120](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36120) Add pickup locations to bookings

This enhancement adds the requirement to pick a pickup location when placing a booking.

### Ennakkovarausta tehdessä näkee kalenterissa ajat, jolloin nide on jo ennakkovarattu

[36373](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36373) Show existing bookings in datepicker

With this change it’s possible to see the dates an item is already booked for within the calendar widget when creating a new booking. The booked dates will show with a little blue dot.

### Kirjastoille aukioloajat, jotka voidaan ottaa huomioon tuntilainoja lainatessa

[6796](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=6796) Overnight checkouts taking into account opening and closing hours

Kirjastoille voidaan määrittää kirjastojen ylläpidossa aukaisu- ja sulkuaika, jotka voidaan ottaa huomioon tuntilainoja lainatessa. ConsiderLibraryHoursWhenIssuing-järjestelmäasetuksella määritetään, miten eräpäivä lasketaan:

![kuva](https://github.com/user-attachments/assets/ff990f23-b85d-48c4-b3cf-a29448540194)

Kirjastojen ylläpito:

![kuva](https://github.com/user-attachments/assets/73299786-f786-4417-9d54-49ab3b38fbf5)

Aukioloaikoja varten on lisätty myös uusi tietokannan taulu library_hours.

Onko millään kimpalla tuntilainoja?

## Varaukset

### Varauksenteko-sivulle rakennemuutoksia

[30579](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=30579) When placing item level hold, some options that are not used are not disabled

Seuraava vapaa nide / tietty nide / nideryhmä eriytetty omiksi osioiksi varauksenteko-sivulla ja selkiytetty sitä, minkä tyyppistä varausta ollaan tekemässä. Noutokirjasto valitaan aina siinä osiossa, minkä tyyppistä varausta ollaan tekemässä. Kerralla voi tehdä vain yhdentyyppisen varauksen.

![kuva](https://github.com/user-attachments/assets/f4360a7a-d6dc-4d52-b8c9-97ae3af8703b)

### Useamman nidevarauksen tekeminen kerralla

[15565](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=15565) Place multiple item-level holds at once for the same record

Nidevarauksia voi jatkossa tehdä useamman kerralla valitsemalla haluamansa niteet. Ominaisuuden voi ottaa käyttöön järjestelmäasetuksella _DisplayMultiItemHolds_.

![kuva](https://github.com/user-attachments/assets/64d1b1ac-b017-4129-8068-56755f8377cb)

### Varauksia per nide -raportille oletusarvo varausten suhteelle

[23208](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=23208) Ability to set default ratio in holds ratio report

Uudella ‘HoldRatioDefault’-järjestelmäasetuksella voi määrittää Varauksia per nide -raportille oletusarvon varausten suhteelle. Oletusarvo on lähtökohtaisesti 3, mutta sen voi muuttaa toiseksi.

![kuva](https://github.com/user-attachments/assets/6d655c61-dd7e-4b8e-a96f-7707240a5650)

### Vahvistusviesteihin viestikohtaiset tunnisteet

[31981](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=31981) Add classes to each NEEDSCONFIRM message for easier styling in circ/circulation.tt

This patch adds a unique class to each “needs confirmation” message shown in circulation. Previously the only selector for any circulation message needing confirmation was #circ_needsconfirmation, so CSS or jQuery targeting only a single specific message was not easy to do.With this patch you can directly target the new unique class selector for the specific message found behind the class element .needsconfirm.

### Varausjono-raportin luontiin optimointia

[35826](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=35826) Optimize building of holds queue based on transport cost matrix

Meillä ei käytetä tätä, mutta mielenkiinnosta muistiin.

### Kuljetusten painomatriisiin käytettävyysparannuksia

[36559](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36559) Transport cost matrix update helpers

With a lot of columns and rows the transport cost matrix got hard to edit. This patch makes it so that the header column and row are fixed and will always remain visible while editing.

## Viestit

### Viestien lähetys asiakkaalle useampaan sähköpostiosoitteeseen 

[31652](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=31652)]

Kohassa asiakkaalle voi tallentaa useamman sähköpostiosoitteen, mutta tähän mennessä vain yhteen niistä on voinut lähettää asiakkaan viestit. Myöskään ei ole voinut valita, mihin osoitteeseen viestit lähetetään. Nyt on mahdollista lähettää viestit useampaan osoitteeseen ja valita, mihin osoitteeseen/osoitteisiin viestit lähetetään.

Järjestelmäasetuksessa _EmailFieldPrimary_ voidaan valita, mihin sähköpostikenttään tallennettuun osoitteeseen viestit lähetetään. Esim. _sähköpostia_ tai _toissijaista sähköpostia_.

Jos asetukseen asetetaan _Valittuja sähköpostiosoitteita_, tarkistaa Koha toisen järjestelmäasetuksen _EmailFieldSelection_ sisällön. Asetuksessa voidaan valita, mihin osoitteisiin viestit lähetetään. Esim. _sähköpostia_ ja/tai _toissijaista sähköpostia_.

Tätä ominaisuutta voi hyödyntää esim. lisäämällä toissijaiseen sähköpostiosoitteeseen huoltajan osoitteen, jolloin viestit varauksista ja palautuskehotuksista menevät myös hänelle.

### Mahdollisuus lähettää asiakkaalle viesti asiakkaan tiedoissa

[29393](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=29393) Ability to send emails from patron details page

Uusi ominaisuus, jolla pystyy lähettämään asiakkaalle sähköpostiviestin asiakkaan tiedoissa Lisää viesti -toiminnossa. Aiempien vaihtoehtojen lisäksi on tullut Lisää viesti kohteelle -valikkoon uusi vaihtoehto _Sähköposti - asiakkaan sähköpostiosoitteet_.

Toiminnolla voi lähettää joko täysin vapaasisältöisen viestin tai valita Asiakasviesti-valikosta esitäytetyn viestin. Esitäytetyt viestit voi luoda Ilmoitukset ja kuitit -> Uusi ilmoitus -> Asiakkaat (räätälöity viesti)
![kuva](https://github.com/user-attachments/assets/043f308d-87ed-4126-ba3e-a4ac6792d657)

![kuva](https://github.com/user-attachments/assets/6078be8e-689a-4ff4-9f6f-5dd0d84001e8)

Kun lähetetään esitäytetty viesti, viestin sisältöä ei pysty muokkaamaan lähetettäessä:
![kuva](https://github.com/user-attachments/assets/e9751ebd-40b2-49ea-80be-55b5e5de6933)

Vapaasisältöinen viesti:
![kuva](https://github.com/user-attachments/assets/ae9187b6-4f0b-444e-a671-313f66013dd3)

Lähetetyt viestit näkyvät asiakkaan Ilmoitukset-välilehdellä:
![kuva](https://github.com/user-attachments/assets/3310055f-23fb-4215-9f87-6e3ab22d2520)


Jotta käyttäjä voi lähettää sähköpostiviestejä, pitää hänellä olla käyttäjäoikeus send_messages_to_borrowers.


### Ilmoitukset-välilehdelle näkyviin lähettäjä- ja vastaanottajatieto

[18397](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=18397) Add recipient/sender information to notices tab in staff interface

Tämä muutos lisää asiakkaan Ilmoitukset-välilehdelle Toimitushuomautus-sarakkeeseen tiedon lähettäjästä ja vastaanottajasta (osoite), kun viesti on lähetetty.

Huom! Käännökset From ja To kääntyvät Alkaen ja Päättyen, koska niihin tarttuu raporteissa käytettäviä käännöksiä.

Huom2! Osassa viestejä ei kirjaudu lähettäjä-osoite message_queue-tauluun, jolloin se ei myöskään näy Toimitushuomautus-sarakkeessa.


### Viesteihin ID

[31627](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=31627) Add ability to embed the letter ID in outgoing email notices

This enhancement adds two new email headers to notices sent by Koha.

X-Koha-Template-ID to contain the ID of the template used to generate the notice, and X-Koha-Message-ID to contain the ID of the specific message as defined by Koha.

This allows staff to easily trace issues with message content back to their source. Headers are not displayed to end users by default, but are easily accessible to support staff.

### Mahdollisuus säätää tulostettavien viestien ulkonäköä

[33478](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=33478) Customise the format of notices when they are printed

Ei ehkä tarpeellinen?

This implements a style field for each template to allow for advanced CSS customisations of printed notices and slips. There are links to insert selectors as helpers. Styles can be applied for an individual notice or all notices at once.

### WELCOME-viestille fallback-viestityypiksi print

[35279](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=35279) Add fallback for WELCOME notice to allow ‘print’ when patrons are missing email address

### Viestipohjia muutettu tukemaan Template Toolkitia

[35925](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=35925) Port default NEW_SUGGESTION, REJECTED, ACCEPTED, and ORDERED notices to Template Toolkit<br />
[36106](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36106) Port default PREDUE and DUE notices to Template Toolkit<br />
[36113](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36113) Port default RENEWAL notice to Template Toolkit syntax<br />
[36125](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36125) Port default HOLD_SLIP notice to Template Toolkit syntax<br />
[36126](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36126) Port default HOLD notice to Template Toolkit syntax<br />
[36608](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36608) Port default TO_PROCESS and AVAILABLE notices to Template Toolkit syntax

## Asiakkaat

### Muutokset rajoituksiin lokittumaan

[25996](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=25996) Changes to restrictions should be logged

Asiakkaan rajoituksiin tehdyt muutokset, kuten lisäys, päivitys ja poistaminen lokittuu jatkossa, jos järjestelmäasetus BorrowersLog on päällä.


### Takaajan tietojen kopioituminen taattavalle, kun takaaja lisätään olemassaolevalle asiakkaalle

[26597](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=26597) Transfer information from guarantor when adding a guarantor to an existing patron

Takaajaa lisätessä PrefillGuaranteeField-järjestelmäasetukseen valitut tiedot kopioidaan olemassa olevalle asiakkalle takaajalta, jos kyseisiä tietoja ei ole ennestään taattavalla asiakkaalla. Esim. lapselle kopioidaan sähköpostiosoite, jos se on valittuna asetuksessa ja lapsella ei ole ennestään sähköpostiosoitetta. Asetus ei muuta tietoja, jos kentissä on ennestään tietoa.

Tätä voi testata poistamalla (tyhjentämällä kenttä) asiakkaalta jonkin PrefillGuaranteeField-järjestelmäasetukseen määritetyn tiedon ja lisäämällä sitten asiakkaalle uusi huoltaja. Kentän tieto pitäisi täyttyä takaajan vastaavan kentän tiedolla.

### Rajoitustyyppi näkyviin

[31097](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=31097) Patron restriction types should display in staff interface and OPAC

Rajoitustyypin kuvaus on lisätty näkyviin asiakkaan tiedoissa Rajoitukset-välilehdellä ja yläreunan Huomio-laatikossa myös rajoituksen tyyppi. Kuvauksen voi määrittää ylläpidossa Asiakasrajoitukset-osiossa.

Rajoitukset-välilehdellä:

![kuva](https://github.com/user-attachments/assets/4e2c9024-3116-49b8-9508-4e64c3857b26)

Yläreunan Huomio-laatikossa:

![kuva](https://github.com/user-attachments/assets/b7807de6-ddae-4018-9a28-985dbe7ffed3)

Ylläpidossa Asiakkaiden rajoitteissa Kuvaus-kenttään määritetty teksti näkyy asiakkaan tiedoissa rajotteen tyyppinä.

![kuva](https://github.com/user-attachments/assets/b9591c2d-4d3c-49fc-93ad-1e388ec8e84e)

### Asiakasmääre mahdollista määrittää päivämääräksi

[32610](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=32610) Add ability to specify patron attribute as a date

Asiakasmääreen voi määrittää päivämääräksi, jolloin määrettä lisätessä näytetään kalenteri, josta voi valita halutun päivämäärän. Jos päivämääräksi määritettyjä määreitä ei voi toistaa tai linkittää auktorisoituihin arvoihin.

Ylläpidossa:

![kuva](https://github.com/user-attachments/assets/c928b6a9-7f42-4ac7-8373-081e723c52b1)

Asiakkaan muokkauksessa:

![kuva](https://github.com/user-attachments/assets/6d9bfaca-dcc3-4aa6-a85c-f1b62ca2cfa8)

Asiakkaan tiedot-sivulla:

![kuva](https://github.com/user-attachments/assets/41db9dd1-966d-411b-b3b0-46bb9eb2caff)



### Päivämäärien syöttöön lisää syöttömuotoja

[33703](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=33703) Entering dates should be more flexible accepting different entry formats

Päivämääriä voi syöttää nyt käyttäen seuraavia erottimia: ‘/’ tai ‘-‘ tai ‘.’

### Tekstiviesti numeroon -kenttä pois näkyvistä, jos numeroa ei ole

[35356](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=35356) SMS number field shows on moremember.pl even when null

Tiedot-sivulla piilotetaan Tekstiviesti numeroon -otsikko, jos asiakkaalla ei ole kyseisessä kentässä numeroa.


## Liitännäiset

### Uusi liitännäistyyppi ylläpito-liitännäinen

[36206](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36206) Administrative plugins

Liitännäisille on lisätty uusi liitännäistyyppi ylläpito-liitännäinen.

## REST API

### Mahdollisuus yhdistää tietueita APIn kautta

[33036](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=33036) Add route to merge bibliographic records

A new endpoint of REST API /biblios to merge two bibliographic records. You need to pass parameters with a JSON file.
Complete endpoint: /api/v1/biblios//merge
Parametes of json file:

* biblio_id_to_merge (mandatory)
* rules (optional)
* framework_to_use (optional)
* datarecord (optional)
* More info in the Swagger/OpenAPI specification of the API



## Raportit

### HTML:n poisto, kun raportti ladataan CSV-muotoisena

[5920](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=5920) Remove HTML from downloaded reports in CSV format

Kun raportin tulokset ladataan CSV-muotoon, poistetaan tuloksista HTML-muotoilut ja -linkit.

![kuva](https://github.com/user-attachments/assets/9db6b459-ec79-4d7a-b832-fe273b5407ca)

![kuva](https://github.com/user-attachments/assets/37258d94-ca5d-448d-a813-83c0a5be8d71)

### Usean vaihtoehdon valintamahdollisuus IN-funktiossa

[35746](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=35746) Multiple selections for parameters used in the IN function

Tallennettuihin raportteihin on lisätty tuki valita useampi vaihtoehto auktorisoitujen arvojen listalta esim.

SELECT itemnumber,barcode,itype FROM items WHERE holdingbranch IN <<Valitse sijaintikirjasto(t)|branches:in>>

Listalta voi valita useamman vaihtoehdon pitämällä ctrl-näppäintä alhaalla.

![kuva](https://github.com/user-attachments/assets/f908a44a-b3ee-41bb-98bb-ea9e52be7dba)

### Ajonaikaiseen parametrin lisäykseen mahdollisuus valita lista tai alasvetovalikko

This patch adds radio checkboxes to the runtime parameter modal menu used in creating SQL reports to allow the runtime parameter to use multiple values (“… in the following list of values”) or to allow choosing all values (“… in all the values”).
Now when you use the modal menu for inserting a runtime parameter while creating an SQL report you can simply click on the radio button for “single parameter only”, “include option for all” or “allow multiple selections” after choosing the runtime parameter you want to add.

[35856](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=35856) Runtime parameter modal should provide option of “:all”

Kun SQL-raportille lisää valikosta ajonaikaisen parametrin ja valitsee jonkin muun vaihtoehdon kuin päivämäärän, tulee valittavaksi kolme vaihtoehtoa


Parametrivaihtoehdot:
Vain yksi parametri - Kyselyn lausekkeen pitäisi käyttää = -merkkiä
Sisällytä vaihtoehto kaikille - Kyselyn lauseke pitää käyttää LIKE -käskyä
Salli useita valintoja - Kyselyn lauseke pitää käyttää IN -käskyä

![kuva](https://github.com/user-attachments/assets/4c06585f-4ac5-4881-bbff-de8536d17c1d)

SELECT itemnumber,barcode,itype FROM items WHERE itype LIKE <<Nidetyyppi|itemtypes:all>> AND holdingbranch IN <<Kirjasto|branches:in>>

LIKE - :all tuottaa alasvetovalikon, jossa on tarjolla auktorisoidun arvon arvot sekä Kaikki-valinta.

IN - :in tuottaa laatikon, jossa on tarjolla kaikki auktorisoidun arvon arvot ja niistä voi valita yhden tai useamman pitämällä ctrl-nappia alhaalla.

![kuva](https://github.com/user-attachments/assets/86ac1fea-a840-4327-993c-b4c03628917b)

### Raportin report_id tiedostonimeen, kun tuloksia ladataan

[36555](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36555) Add report_id to file name when exporting report results

## Tiedonhaku

### Nidenumero eli itemnumber mukaan csv-tiedostoon nidehaussa

[26654](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=26654) Add item number column to item search results and CSV export

### Mahdollisuus estää hakutuloksen ohjaaminen tietueeseen, kun tuloksia on yksi

This enhancement to catalog searching enables choosing what happens for a single search result (for both the OPAC and staff interface): redirect to the record details page (the current behavour), or show only one result.

New system preference RedirectToSoleResult is used to manage this (enabled by default to match Koha’s current behaviour).

[35728](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=35728) Add option to NOT redirect to result when search returns only one record

### Nidehakuun uusi sarake viimisimmälle lainauspäivälle

[36499](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36499) Add last checkout date column to the item search results

### Nidehakuun parannettu useamman vaihtoehdon valintaa valikosta

This patch modifies all multi-select fields in the item search to use the jQuery select2 framework. Previously selecting multiple values in the item search fields was unintuitive as you had to hold down Ctrl while clicking the next value. In libraries with a high amount of values (e.g. a library with hundreds of different branches or itemtypes), selecting multiple values from the long list was extra difficult and time consuming. Using select2 allows for fast selection of multiple values, better display of the selected values and even allows you to start typing the specific value you are looking for in order to find it much faster than previously possible.

[36545](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36545) Use select2 to improve multi-select in item search

### Tuki koordinaateilla haulle

This lays the groundwork for geographical searching using Elasticsearch 7+. This includes:

New search types for Elasticsearch search mappings to store latitude and longitude values and index them (using values from 034$s and 034$t).
Extending the QueryBuilder to allow for building advanced Elasticsearch queries (for example, geo_distance) that cannot be represented in a simple string query.

To use this new feature now in the OPAC, install and enable the HKS3GeoSearch plugin (https://github.com/HKS3/HKS3GeoSearch).

[31652](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=31652) Add geo-search

### Fasetit konfiguroitavaksi käyttöliittymän kautta

This new feature enables facets for Elasticsearch (and Open Search) to be managed from the search engine configuration page. Prior to this, the facet fields were hard-coded in the codebase.

You can add new facets when the search field options for ‘Facetable’ and ‘Searchable’ are set to “Yes”.

[35138](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=35138) Enable configuration of facets with Elasticsearch

### Hakuindeksien lisäysmahdollisuus käyttöliittymän kautta

[20388](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=20388) Ability to add search fields from UI

This enhancement for Elasticsearch (and Open Search) lets you add search fields using the staff interface (Administration > Catalog > Search engine configuration (Elasticsearch)). Previously, you needed to edit a YAML file on the server to change the search fields.

### Tuki määritellä uudelleenindeksoitavat bibliot rebuild_elasticsearch.pl -skriptille

 [35345](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=35345) Pass custom SQL to rebuild_elasticsearch.pl to determine which records to index

This adds a --where parameter to the rebuild_elasticsearch.pl script that allows to flexibly select the records for reindexing with SQL. Examples would be the authority type or ranges and lists of biblionumbers and authids.

### Fasetin kytkeminen auktorisoituun arvoon

[36396](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36396) Link facet with authorised value category

This new feature adds the ability to link an Elasticsearch facet to an authorized value category in order to display a description instead of the code.
An example could be a code for the resource type (book, e-journal, database, etc.) if this code is in a local MARC 9xx field.

### Aktiivisille ja virheellisille isbn:lle yhteinen indeksi

[36574](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36574) Canceled/invalid ISBN not indexed for MARC21

This adds a new search index isbn-all to the default Elasticsearch search mappings that includes the valid, canceled and invalid ISBNs.

## Kohan itsepalvelulainaus

### Erälainaus

[32256](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=32256) Self checkout batch mode

This new feature allows more than one item to be scanned and processed at once in Koha’s self-checkout module. This feature uses the existing BatchCheckouts and BatchCheckoutsValidCategories system preferences to determine if batch checkouts should be allowed.

NOTE: The items in the batch are handled one-by-one, so if any item in the batch requires confirmation (for example, to be renewed or returned) or is impossible to check out, the process will stop at that item. Any items earlier in the list will be processed, but any items coming after in the list will be ignored.

This feature depends on Bug 35138 – configuration of facets with Elasticsearch

## Kausijulkaisut

### Mahdollisuus ohittaa numeroita kun otetaan vastaan tupla (tai enempiä) numeroita

[32392](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=32392) Ability to skip forward serial issues when receiving double (or more) issue

This adds a new button to the serial collection page that allows to create a new issue while skipping several issues in between. The skipped issues will not be created. This can help when multiple issues need to be combined into one.

### Numerointikaavaan tuki julkaisupäivälle

[35646](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=35646) Allow using the publication date parts for serial numbering

This adds some new placeholders to be used within the numbering pattern of a subscription: {Year}, {Day}, {DayName}, {Month}, {MonthName}. They will be automatically replaced with the corresponding value derived from the publication date of the issue when its received.

## Virkailijaliittymä

### Käyttäjäoikeuksien kopioiminen käyttäjältä toiselle

[30623](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=30623) Copy permissions from one user to another

This enhancement makes it a lot easier to create staff users with similar or identical permission profiles by allowing it to copy the permission settings from one user to another.

### Niteiden nouto REST APIn kautta tietueen perustiedot-näytöllä

[33568](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=33568) Use the REST API to display items on the biblio detail view

This enhancement completely rewrites the display of the items table on the bibliographic record detail view.The filtering, ordering and pagination of this table are now done using the REST API endpoint which will fix performance issues for records with many items.

### Asiakashaut modaaliin popparin sijaan

[35329](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=35329) Move patron searches to a modal

The patron searches that formerly used a pop-up windows have been moved into a modal. Examples: patron search for routing lists, manager search for suggestions, guarantor search.

### Lähetettävät kuljetukset -raportti piiloon, jos Kiertokokoelma-toiminto on epäaktivoitu

[35389](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=35389) Hide ‘Transfers to send’ on circulation home page when stock rotation is disabled

Currently, Transfers to send (on circulation) is only relevant when you enable StockRotation. To lower confusion, we hide the option if you did not enable that sytem preference.

### Nidetilat erillisille riveille

[35707](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=35707) Item statuses in the holdings table on biblio details should appear one per line

This fixes the display of item status column in the staff interface holdings table for a record. If there is more than one status to display, they are now displayed on separate lines, instead of running together as one continuous line.

### Takaisin ylös -nappula

[35810](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=35810) Add back to top button to the staff interface

This adds a ‘back to the top’ button to the staff interface, similar to the one in the OPAC, that appears in the bottom right corner when scrolling down on pages.

Tämä näkyy meillä vasemmalla alhaalla, kun mennään ihan sivun loppuun.

### Kortti kadonnut -rajoitusilmoituksen kohdalle muokkaa-nappi

[36440](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36440) Add edit buttons for patron flags in attention box

### Käyttäjä-valikkoon mahdollisuus vaihtaa kirjasto

[36582](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36582) Add option to set library, desk, and register from user menu

## Ylläpito

### Tietuelähteet

[35919](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=35919) Add record sources CRUD

Uusi ominaisuus, jolla tietueelle voi määrittää lähteen (esim. Melinda, Täti) ja voiko määritetyistä lähteistä tulleita tietueita muokata Kohan käyttöliittymässä. Tällä hetkellä tietueen lähteen voi asettaa vain REST-rajapinnan kautta biblio_metadata-tauluun record_source_id-sarakkeeseen. Tulossa on myös ominaisuus, jolla tietueen lähteen voi määrittää myös virkailijaliittymän kautta.

Tietuelähteille on Ylläpidossa oma osionsa, jossa ne voi määrittää. Tietuelähteelle määritetään tunnus ja voiko sieltä tulleita tietueita muokata.

## Työkalut

### Muutoslokille tallentuu muutos JSON-muodossa diffinä

[25159](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=25159) Action logs should be stored in JSON (and as a diff of the change)

This is the first step to improve and standardize the way we log information in the action log tables. In order to achieve this a new column diff is added to the action_logs table. This is used to store a diff of the changes to an object in JSON syntax.

