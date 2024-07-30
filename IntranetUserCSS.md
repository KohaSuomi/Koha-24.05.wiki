

## Asiakkaat

### Suositeltavat

```
/* Säädä Viesti asiakkaalle -viestin väriä */
#messages.circmessage span { color:#009900; font-weight: bold;}
#messages.circmessage span.circ-hlt { color:#cc0000; }
```

```
/* Piilota Tiedot-sivulla Alternative contact / Vaihtoehtoinen yhteys -osio */ 
#patron-alternative-contact,
#patron-alternative-contact + div { display:none; }
```


```
/* Piilota asiakkaan tiedot -sivulta Alternate address/ Vaihtoehtoinen osoite -osio */
#patron-alternate-address,
#patron-alternate-address + div { display:none; }
```

```
/* Piilota asiakkaan muokkauksessa Yhteystiedot-boksista Näkyy kuljetuskuitissa -vihjeet näkyvistä */ 
fieldset#memberentry_contact.rows div.hint { display: none; }
```

```
/* Piilota asiakkaan tiedot -näytöltä osioiden muokkaa-napit. Jatkossa muokkaus onnistuu vain yläreunan Muokkaa-napista */
body#pat_moremember a[href*="&step="] { display: none; }
```

```
/* Piilota Ei asiakas -takaaja -kohta asiakkaan muokkauksesta */
body#pat_memberentrygen.pat fieldset#non_patron_guarantor.rows { display:none; }
```

```
/* Piilota ennakkoilmoituksen valinnasta 0 päivän keston. Käy lisäksi valitsemassa asiakastyyppien ylläpidossa asiakastyyppien viestiasetuksiin jotain muuta kuin 0 oletukseksi. Valinta tehtävä kaikille asiakastyypeille erikseen. */
body#pat_memberentrygen.pat fieldset#memberentry_messaging_prefs.rows option[value='0'] { display:none; }
```


```
/*Käyttäjänimi-kentän piilotus salasananvaihto-sivulla*/
/* /cgi-bin/koha/members/member-password.pl?member=?????? */
form[action="/cgi-bin/koha/members/member-password.pl"] ol li:nth-child(1) {
  display: none;
}
```

Liittyy [tikettiin 126](https://github.com/KohaSuomi/Koha-23x/issues/126). Jos on käytössä sitten muita sarakkeita (esim. suomi.fi), niin muuta sulkeissa olevaa lukua sen mukaan. Yo. piilottaa 5. sarakkeen.
```
/* Piilota Kooste-sarake Kohan viestiasetustaulusta Tiedot-sivulla ja asiakkaan muokkauksessa. */
fieldset#memberentry_messaging_prefs th:nth-child(5),
fieldset#memberentry_messaging_prefs td:nth-child(5),
div#patron-messaging-prefs th:nth-child(5),
div#patron-messaging-prefs td:nth-child(5) {
  display:none;
}
```

### Vapaaehtoiset

```
/* Piilota Näytä takaajalle lainat ja Näytä takaajalle maksut -tiedot asiakkaan Tiedot-sivulta */
#patron-privacyguarantor + li { display: none; }
#patron-privacyguarantor { display: none; }
```

Muuttunut (täydennetty) versioon 24.05
```
/* Piilota asiakastietojen tulosta-valikosta Asiakastietojen yhteenveto */ 
body#pat_moremember.pat ul.dropdown-menu li:nth-child(1) a.printslip {display: none}
body#circ_circulation.circ ul.dropdown-menu li:nth-child(1) a.printslip { display: none; }
body#pat_pay.pat ul.dropdown-menu li:nth-child(1) a.printslip { display: none; }
body#pat_notices.pat ul.dropdown-menu li:nth-child(1) a.printslip { display: none; }
body#pat_statistics.pat ul.dropdown-menu li:nth-child(1) a.printslip { display: none; }
```

```
/* Piilota Tarkasta edelliset lainat -kohta Kirjastonhallinta-osiosta asiakkaan muokkauksesta */
body#pat_memberentrygen.pat label[for="checkprevcheckout"] { display:none; }
body#pat_memberentrygen.pat select#checkprevcheckout { display:none; }
```

```
/* Piilota asiakkaan tiedot -sivulta "Tarkasta edelliset lainat" -kohta */
body#pat_moremember.pat li#patron-checkprev { display: none; }
```

Salasana vanhenee -kenttä näkyy asiakkaan muokkauksessa vain superlibrarian-oikeuksilla, joten sen piilottaminen ei ole normikäyttäjien kannalta tarpeen. Kenttä noudattaa triggerillä asiakkaan vanhenemispäivää, joten kentän sisällön muuttaminen on turhaa sen palautuessa aina tallennettaessa vastaamaan tilin vanhenemispäivää. Kentän näkymisestä ei kuitenkaan ole haittaa, joten sen voi halutessaan piilottaa.
```
/* Piilota kirjautumistunnusosio asiakaslomakkeelta */ /* Toimii 16.5.2022 MLI */ /* BorrowerUnwantedFields-asetuksella saa userid:n ja passwordin piiloon, mutta ei Salasana vanhenee -kenttää. */
```

```
/* Piilota Ensisijainen yhteydenottotapa -valinta asiakkaan muokkauksesta */
body#pat_memberentrygen.pat select#primary_contact_method.noEnterSubmit { display: none; }
body#pat_memberentrygen.pat label[for="primary_contact_method"] { display: none; }
```

```
/* Noutomuistutuksen piilotus asiakkaan muokkauksesta */
body#pat_memberentrygen #memberentry_messaging_prefs table tbody tr:last-child { display:none; }
```

```
/* Piilota asiakkaan ikä tiedot-näytöllä */
body#pat_moremember.pat span.age_years { display: none; }
```

```
/* Asiakkaan viestiasetukset, ennakkoilmoituksen viive-vaihtoehdoista arvot 0 ja 8-30 piiloon */
body#pat_memberentrygen.pat [name="2-DAYS"] :is([value='0'], [value='8'], [value='9'], [value='10'],
 [value='11'], [value='12'], [value='13'], [value='14'], [value='15'], [value='16'], [value='17'], [value='18'], [value='19'], [value='20'],
 [value='21'], [value='22'], [value='23'], [value='24'], [value='25'], [value='26'], [value='27'], [value='28'], [value='29'], [value='30']) { display:none; }
```

```
/* Piilota asiakastietojen Muita toimintoja -valikosta Päivitä lapsi aikuiseksi */ 
body#pat_moremember.pat a#updatechild { display: none; }
```

```
/* Piilota Verkkokirjasto-vaihtoehto Viestin lisäys-popupista */
div#add_message_form #message_type option[value='B'] { display:none; }
```

Uusi versioon 24.05
```
/* Piilota Sähköposti-vaihtoehto Viestin lisäys-popupista */
div#add_message_form #message_type option[value='E'] { display:none; }
```

```
/* Piilota Tekstiviesti numeroon -kenttä Asiakkaan viestiasetuksista asiakkaan muokkauksessa */
body#pat_memberentrygen.pat #memberentry_messaging_prefs p { display:none; }
```

```
/* Varaustunnisteen ja sotuavaimen kenttien korkeus yhdeksi riviksi. Tarkista, että attribuuttien arvot vastaavat oman kimpan arvoja. */
#patron_attr_3 { height: 2em; }
#patron_attr_2 { height: 2em; }
```

```
/* Piilota Muut määreet ja tunnukset -kohta asiakkaan muokkauksesta. Voi olla tarpeen, jos kaikki määreet on siirretty toiseen kohtaan lomakkeella. Huomioi, että jotkin määreet saatetaan näyttää vain tietyillä asiakastyypeillä, jolloin piilotusta ei voi tehdä. */
body#pat_memberentrygen.pat fieldset#memberentry_patron_attributes.rows { display:none; }
```

```
/* Piilota Perheen lainat -välilehti */
#relatives-issues-tab { display: none; }
```

```
/* Piilota Taattavien maksut -välilehti asiakkaan Tiedot-välilehdellä. */
#guarantees_finesandcharges-tab { display: none; }
```

```
/* Piilota taattavien maksut Tiedot-sivun Taattavat-osiosta */
#pat_moremember li.guarantees-fines { display: none; }
```

Kun nidepakettiasetukset laittaa päälle, tulee Nextillä näkyviin turhaan kaikille asiakkaille reklamaatiot-välilehdehti. Liittyy [tikettiin 142](https://github.com/KohaSuomi/Koha-23x/issues/142).
```
/* Piilota Reklamaatiot-välilehti asiakkaan Tiedot-sivulta*/
a#return-claims-tab { display:none; }
```

Uusi versioon 24.05. Liittyy [tikettiin #1330](https://github.com/KohaSuomi/Koha/issues/1330).
```
/* Piilota Lajittelu 1/2 -laatikot Takaajan haku -modaalissa. */
body#pat_memberentrygen.modal-open form fieldset.brief ol li:nth-child(4),
body#pat_memberentrygen.modal-open form fieldset.brief ol li:nth-child(5) { display: none; }
```

## Maksut

### Suositeltavat

```
/* Piilota Luo hyvitys -välilehti asiakkaan maksuista */
li.manualcredit { display: none; }
body#pat_paycollect.pat a[href*="/cgi-bin/koha/members/mancredit.pl"] {
  display: none;}
```

Muuttunut versioon 24.05
```
/* Piilota alennus, peruuta veloitus, luo hyvitys ja mitätöi maksutapahtuma -napit asiakkaan tilitapahtumat sivulta */
body#pat_borraccount button.discount-action { display: none; }
body#pat_borraccount button.cancel-action { display: none; }
body#pat_borraccount button.refund-action { display: none; }
body#pat_borraccount button.void-action { display: none; }
```

### Vapaaehtoiset

Maksutyyppien näkyvyyttä voi muokata myös Ylläpidossa Maksutyypit-osiossa. Jos maksutyypiltä ottaa pois rastin Voidaan lisätä maksu käsin? -kohdasta, niin se katoaa Lisää maksu -välilehdeltä.
```
/* Piilota maksutyyppejä asiakkaan lisää maksu -toiminnosta. Muuta tarpeen mukaan muiksi maksutyypeiksi. */
body#pat_maninvoice.pat option[value='NEW_CARD'] { display:none; }
body#pat_maninvoice.pat option[value='LOST'] { display:none; }
```

```
/* Maksun tietojen tulostus-napin piilotus Tapahtumat-välilehdeltä */
body#pat_borraccount a.btn.btn-default.btn-xs.invoice-print-action { display: none; }
```

```
/* Maksutapahtuman tai maksun poiston kuitin tulostuksen piilotus Tapahtumat-välilehdeltä */
body#pat_borraccount a.btn.btn-default.btn-xs.receipt-print-action { display: none; }
```

Muuttunut versioon 24.05
```
/* Maksa-napin piilotus Tapahtumat-välilehdeltä */
body#pat_borraccount button.btn.btn-default.btn-xs.pay-action { display: none; }
```

Uusi versioon 24.05
```
/* Piilota Poista-välilehden linkki Maksu-sivulta kun maksetaan valittuja maksuja. */
body#pat_paycollect ul.nav-pills { display: none;}
```

## Lainaus ja palautus

### Suositeltavat

Suositeltava, parantaa suorituskykyä. (Voi myös testata [LoadCheckoutsTableDelay-järjestelmäasetusta](https://github.com/KohaSuomi/Koha-23x/wiki/Uutta-23.x%E2%80%90versiossa#n%C3%A4yt%C3%A4-aina-lainat-reaaliaikaisesti--valintaan-mahdollisuus-lis%C3%A4t%C3%A4-viive))
```
/* Piilota Näytä aina lainat reaaliaikaisesti / Always show checkouts immediately -täppä. Piilottaa sekä lainaus- että tiedot-näytöltä. */
body#circ_circulation.circ input#issues-table-load-immediately { display: none; }
body#circ_circulation.circ label[for="issues-table-load-immediately"] { display: none; }
body#pat_moremember.pat input#issues-table-load-immediately { display: none; }
body#pat_moremember.pat label[for="issues-table-load-immediately"] { display: none; }
```

```
/* Piilota Uusinta-nappi Lainaus ja palautus -näkymässä */
body#circ_circulation-home a[href="/cgi-bin/koha/circ/renew.pl"] {
display: none;
}
```


```
/* Piilota Palautukset-sivulla palautusasetukset - varmista, ettei piilota muita vastaavia asetussäätöjä. */
body#circ_returns.circ i.fa-solid.fa-sliders { display: none; }
body#circ_returns.circ div#forgive-overdue-fines.circ-setting { display: none; }
body#circ_returns.circ div#book-drop-mode.circ-setting { display: none; }
body#circ_returns.circ div.forgive-manual-hold-fees.circ-setting { display: none; }
```

```
/* Piilota varauksen popparista asiakkaan yhteystiedot, kun varausten automaattinen kiinni jääminen HoldsAutoFill ei ole päällä. */
body#circ_returns.circ.modal-open ul li:nth-child(4) { display: none; } /* Varaus palautuskirjastossa, puhelinnumero piiloon */
body#circ_returns.circ.modal-open ul li:nth-child(5) { display: none; }  /* Kuljetettava muualle, sähköpostiosoite piiloon */
body#circ_returns.circ.modal-open li.patronaddress1 { display: none; } /* Osoite piiloon */
body#circ_returns.circ.modal-open li.patroncity { display: none; } /* Osoite piiloon */
body#circ_returns.circ.modal-open a#boremail { display: none; } /* Varaus palautuskirjastossa, sähköpostiosoite piiloon */
```

```
/* Piilota varausruudusta asiakkaan yhteystiedot, kun käytössä on automaattinen varauksen kiinni jääminen HoldsAutoFill */ 
body#circ_returns.circ div.dialog.message.hold-auto-filled ul li:nth-child(4) { display: none; } /* Varaus palautuskirjastossa, puhelinnumero piiloon */
body#circ_returns.circ li.patronaddress1 { display: none; } 
body#circ_returns.circ li.patroncity { display: none; } 
body#circ_returns.circ a#boremail { display: none; }
```


```
/* Piilota varauksen palauttamisen yhteydessä popparista Älä huomioi -nappi, noudettavana olevan varauksen palautuksen yhteydessä popparista Poista varaus -nappi ja Peru kuljetus -nappi. Käytössä on varausten automaattinen kiinni jääminen. */
body#circ_returns.circ.modal-open button.btn.btn-default { display: none; } 
body#circ_returns.circ.modal-open button.btn.btn-default.deny.cancel-hold { display: none; } 
body#circ_returns.circ.modal-open button.btn.btn-default.approve { display: initial; }
body#circ_returns.circ.modal-open button.btn.btn-default.print { display: initial; }
body#circ_returns.circ.modal-open button.btn.btn-default.deny { display: initial; }
body#circ_returns.circ.modal-open button.btn.btn-default.submit.openWin { display: initial; }
```

Jos käytössä on nidepaketit, kannattaa edelliseen rimpsuun lisätä vielä loppuun tämä, jotta nidepaketin palautuksessa näkyvät Vahvista palautus ja Merkkaa puuttuvat niteet kadonneiksi -napit.
```
body#circ_returns.circ.modal-open div#bundle-needsconfirmation-modal.modal.fade.audio-alert-action.block.in button.btn.btn-default { display: initial; } /* Tuo näkyville nidepaketin palautuksessa Vahvista palautus ja merkkaa puuttuvat niteet kadonneiksi -nappi. Se piilottuu ensimmäisen rimpsun vuoksi */
```

Jos niteen kuljetuksen vahvistuspopparista puuttuu yllä olevien rimpsujen vuoksi OK- ja Tulosta kuitti -napit, saa ne näkyville tällä:
```
body#circ_returns.circ.modal-open div#item-transfer-modal.modal.fade.audio-alert-action.noblock.in button.btn.btn-default { display: initial; } /* Tuo näkyville Ok- ja Tulosta kuitti -napit kun nide pitää kuljettaa palautuksessa. Se piilottuu ensimmäisen rimpsun vuoksi */
```

### Vapaaehtoiset

Tämä tulostaa nykyään oikean asiaakkaan tiedoilla ja oikealla viimeisellä noutopäivällä olevan infokuitin. Eli sen asiakkaan, jolle varaus on noudettavissa.
```
/* Piilota Älä lainaa ja tulosta kuitti -nappula, jos yritetään lainata noudettava varaus toiselle asiakkaalle kuin varaajalle */
body#circ_circulation.circ button.print { display: none; }
```

```
/* Säädä Laskutettu-merkintä palautuksessa huomautuksessa isommaksi */
p.problem.ret_nflupdate { font-weight: 500; font-size: 22px; }
```

Jos Palauta-sarake on piilossa, kannattaa myös Palauta valitut niteet -nappula piilottaa
```
/* Piilota Palauta valitut niteet -nappula asiakkaan lainat -taulussa */
body#circ_circulation.circ button#CheckinChecked.btn.btn-default { display: none; }
body#pat_moremember.pat button#CheckinChecked.btn.btn-default { display: none; }
```

```
/* Piilota Myöhässä -raportti Lainaus ja palautus -sivulta */
body#circ_circulation-home.circ a[href*="/cgi-bin/koha/circ/overdue.pl"] {
display: none;
}
```

```
/* Piilota Myöhässä ja maksuja -raportti Lainaus ja palautus -sivulta */
body#circ_circulation-home.circ a[href*="/cgi-bin/koha/circ/branchoverdues.pl"] {
display: none;
}
```

Otsikko kannattaa piilottaa, jos asetukseen laittaa yllä olevat raporttien piilotukset.
```
/* Piilota Overdues/Myöhässä-otsikko Lainaus ja palautus -sivulta */
body#circ_circulation-home.circ div.col-sm-5.col-md-4 h3:nth-of-type(2) { display: none; }
```

```
/* Asiakaslistat välilehden piilotus Lainaus- ja Tiedot-välilehdillä. */
a#pat_lists-tab { display:none; }
```

## Asiakashaku

### Suositeltavat

```
/* Säädä Selaa sukunimen mukaan -kohdan kirjaimet isommaksi ja harvemmaksi */
#pcard_members_search div.browse a,
body#pat_member.pat div.browse a {
  padding:0 0.35em;
  font-size:larger;
}
```

```
/* Säädä Selaa sukunimen mukaan -kohdan kirjaimien taustaväri toiseksi, kun hiiri viedään kirjaimen kohdalle */
#pcard_members_search .browse a:hover,
#pat_member .browse a:hover {
  background-color: #f3f4f4;
}
```


```
/* Piilota asiakashaun määrävalikosta "Kaikki"-vaihtoehto*/
#memberresultst_length select option:last-child { display: none; }
```

```
/* Piilota Asiakkaan pikalisäys -nappi */
body#pat_member.pat div#quick-add-new-patron-button.btn-group { display: none; }
```

### Vapaaehtoiset

Muuttunut versioon 24.05
```
/* Piilota Asiakkaat-sivulla hausta osoite-hakuvaihtoehto */
body#pat_member.pat .searchfieldstype option[value='full_address'] { display:none; }
body#pat_member.pat .searchfieldstype_filter option[value='full_address'] { display:none; }
```

Muuttunut versioon 24.05
```
/* Piilota asiakashausta valikosta Lajittelu-vaihtoehdot */
body#pat_member.pat select.searchfieldstype_filter option[value='sort1'] { display:none; }
body#pat_member.pat select.searchfieldstype_filter option[value='sort2'] { display:none; }
```

## Tiedonhaku

### Suositeltavat

```
/* Rivien otsikot boldilla perustiedot-näytöllä. Selkeyttää näkymää. */
.results_summary .label { color: #333; font-weight: bold }
body#catalog_detail.catalog h5.author { font-weight: bold }
```

### Vapaaehtoiset

```
/* Piilota perustiedot-näytöltä kentät 336-338 */
body#catalog_detail #content_type.results_summary { display: none; }
```

```
/* Piilota perustiedot-näytöltä Osakohteet ja Näytä osakohteet -kohta kuvailutietojen osiosta. */
body#catalog_detail span.results_summary.analytics.analytic_monograph { display: none; }
body#catalog_detail span.results_summary.analytics.analytic_undefined { display: none; }
```

```
/* Piilota Toimenpide-huomautus 583-kenttä perustiedot-näytöltä */
span.results_summary.actionnote { display: none; }
```

```
/* Tarkan haun Lisärajaukset-laatikon piilotus. Jos tämän laittaa päälle, menettää valikoihin lisätyt hakuehdot */
#catalog_advsearch #subtype { display:none; }
```

```
/* Poista kansikuvasarakkeen tekstit hakutuloslistalta */
body#catalog_results.catalog div.no-image {display: none;}
body#catalog_results.catalog td.bookcoverimg div.hint {display:none;}
```

```
/* Piilota Nidetyyppi-sarake korissa */
#cart_basket th:nth-child(3),
#cart_basket td:nth-child(3) { display: none; }
```

Tämä piilottaa Niteet-sivulta koko Piilota Sija jonossa -kohdan eli piiloon menee Jätä pois paikallistan varausten jonosta ja Ennakkovarattavissa -kohdat. Alla vaihtoehto.
```
/* Piilota Sija jonossa -kohta Niteet-sivulla */
body#catalog_moredetail div.page-section:not(:first-child) div.listgroup:nth-child(3) { display: none; }
```

Tai jos haluaa piilottaa vain Ennakkovarattavissa-kohdan, niin voi käyttää tätä:
```
/* Piilota Ennakkovarattavissa -kohta Niteet-sivulla */
body#catalog_moredetail div.page-section:not(:first-child) div.listgroup:nth-child(3) li:nth-child(2) { display: none; }
```

```
/* Säädä perustiedot-näytön kansikuva tietyn kokoiseksi. Muuta pikselikoko tarvittaessa toiseksi. */ 
body#catalog_detail.catalog div#custom-coverimg.cover-image { height: 380px; width: 300px; }
body#catalog_detail.catalog div#biblio-cover-slider.cover-slider.cover-slides { height: 380px; width: 300px; }
body#catalog_detail.catalog img#custom-img { height: 90%; max-width: 180% }
```

```
/* Säädä hakutuloslistan kansikuva tietyn kokoiseksi. Muuta pikselikoko tarvittaessa toiseksi. */ 
body#catalog_results.catalog img { max-width: 200px; }
```

## Varaukset

### Suositeltavat

```
/* Piilota varauksen teko -sivulta asiakkaiden selaaminen sukunimen mukaan */
body#circ_request.catalog div.browse { display: none; }
```

```
/* Säädetään sitä, kuinka leveä näytön pitää olla, että taulukoista piilotetaan siirtyminen sivulta toiselle sivunumeroiden perusteella esim. varaustenteko-sivulla. Eli piilotetaan numerolinkit. */
@media only screen and (min-width: 1000px) {
    .dataTables_wrapper
        .dataTables_paginate
            span
                .paginate_button,
    .dataTables_wrapper
        .dataTables_paginate
            span
                .ellipsis {
                    display: inline-block;
                }
}
```

```
/* Piilota valintaruudut (1. sarake) monivarauksessa (request.pl). Tällä estetään rastien ottaminen pois, jolloin varaaminen ei onnistu. */
#requesttitles th:first-child,
#requesttitles td:first-child { display: none; }
```

### Vapaaehtoiset

Ei enää niin tärkeä, koska varauksenteko sivu on muuttunut erilaiseksi ja noutokirjastoa ei enää voi valita sivun yläreunasta. Ei tästä toki haittaakaan ole.
```
/* Lisää varauksenteko-sivulle huomautus valita noutokirjasto niteen kohdalta, jos tehdään nidevaraus. */
body#circ_request.catalog div#requestspecific_filter:after {
  content: " Valitse noutokirjasto niteen kohdalta, jos teet nidevarauksen.";
  color:red;
}
```

## Ei enää tarpeen

Tämä siirretty osaksi Sotu-siilon liitännäistä.

/* Kirjoitussuojaa sotu-avain kenttä asiakkaan muokkauksessa. Vaihda patron_attr-kohtaan sopiva numero kimpan mukaan. */
body#pat_memberentrygen.pat textarea#patron_attr_3 { pointer-events: none; }

/* Säädä Lisää viesti -popupissa valikon leveys kapeammaksi lainaus- ja tiedot-näytöillä */
body#pat_moremember.pat.modal-open select#select_patron_messages { width: 556px; }
body#circ_circulation.circ.modal-open select#select_patron_messages { width: 556px; }


Ei tarpeen enää, piilota Tarkista osoite -valinta BorrowerUnwantedFields-asetuksella, koska siitä ei saa tulla lainauskieltoa.

/* Piilota Käyttäjätilin huomautukset asiakaslomakkeelta (Tarkista osoite ja Kadonnut kortti) */ 
#pat_memberentrygen #memberentry_account_flags { display:none; }

Salasana vanhenee -kenttä näkyy vain superlibrarian-oikeuksilla, joten sen piilottaminen ei ole normikäyttäjien kannalta tarpeen.

/* Piilota kirjautumistunnusosio asiakaslomakkeelta */ /* Toimii 16.5.2022 MLI */ /* BorrowerUnwantedFields-asetuksella saa userid:n ja passwordin piiloon, mutta ei Salasana vanhenee -kenttää. */
body#pat_memberentrygen.pat fieldset#memberentry_userid.rows { display: none; }