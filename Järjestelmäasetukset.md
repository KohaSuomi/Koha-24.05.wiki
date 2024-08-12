## Uudet järjestelmäasetukset

### 1PageOrderPDFText

Teksti, joka lisätään tilaustauluun englantilaisessa yhden sivun PDF-muotoisessa tilaustiedostossa. Huomioi: Käytä enteriä lisätäksesi rivinvaihtoja lauseisiin.
Huomioi: Jotta tekstin alareuna ei leikkaudu pois tilaustaululla, älä lisää tähän asetukseen enempää kuin kolme riviä tekstiä. 


### AcquisitionsDefaultEmailAddress

Käytä lähettäjäosoitteena ___ kun lähetetään tilaus- ja reklamointiviestejä.
Jos tämä jätetään tyhjäksi, käytetään ensimmäistä määriteltyä osoitetta tästä listasta: kirjaston osoite, [KohaAdminEmailAddress](https://outi-next.koha-suomi.fi/cgi-bin/koha/admin/preferences.pl?op=search&searchfield=KohaAdminEmailAddress).

### AutoClaimReturnStatusOnCheckin

Ratkaise palautusilmoitus automaattisesti ja muuta ratkaisuksi [RETURN_CLAIM_RESOLUTION](https://outi-next.koha-suomi.fi/cgi-bin/koha/admin/authorised_values.pl?searchfield=RETURN_CLAIM_RESOLUTION) _____ -auktorisoitu arvo kun nide palautetaan.

### AutoClaimReturnStatusOnCheckout

Ratkaise palautusilmoitus automaattisesti ja muuta ratkaisuksi [RETURN_CLAIM_RESOLUTION](https://outi-next.koha-suomi.fi/cgi-bin/koha/admin/authorised_values.pl?searchfield=RETURN_CLAIM_RESOLUTION) _____ -auktorisoitu arvo kun nide lainataan.

### ConsiderLibraryHoursInCirculation

Kun lainataan tuntilainaperustainen nide, joka erääntyy kirjaston aukioloaikojen ulkopuolella
* lyhennä laina-aikaa ja aseta eräpäiväksi kirjaston sulkemisaika
* älä huomioi kirjaston aukioloaikoja
* pidennä laina-aikaa ja aseta eräpäiväksi kirjaston avautumisaika

### DefaultLongOverduePatronCategories

Valitse asiakastyypit, joille lähetetään myöhästymisilmoitukset _____

Jätä tämä tyhjäksi, jos haluat käsitellä kaikkien asiakastyyppien myöhässä olevat niteet.
(Käytetään kun longoverdue.pl-skriptiä kutsutaan ilman --category-parametria)
Varoitus - Tämä asetusta käytetään vain, jos DefaultLongOverdueSkipPatronCategories-järjestelmäasetus on tyhjä.

HUOM! longoverdue.pl ei ole käytössä Koha-Suomen kimpoissa

### DefaultLongOverdueSkipPatronCategories

Valitse asiakastyypit, joille ei lähetetä myöhästymisilmoituksia _____

Jätä tämä tyhjäksi, jos haluat käsitellä kaikkien asiakastyyppien myöhässä olevat niteet.
(Käytetään kun longoverdue.pl-skriptiä kutsutaan ilman --skip-category-parametria)
Varoitus - Tämä järjestelmäsetus ohittaa DefaultLongOverduePatronCategories -järjestelmäasetuksen, eikä sitä oteta huomioon.
HUOM: Tämä järjestelmäasetus vaatii misc/cronjobs/longoverdue.pl ajastetun ajon. Pyydä kehittäjiä ajastamaan se. 

HUOM! longoverdue.pl ei ole käytössä Koha-Suomen kimpoissa

### DisplayMultiItemHolds

_____ nidevarauksen tekeminen useampaan eri niteeseen kerrallaan virkailijaliittymässä ja verkkokirjastossa. 

* Salli
* Älä salli


### ESPreventAutoTruncate

Lista hakukentistä (indekseistä) (erotettuna | tai , -merkeillä), joita ei saa katkaista automaattisesti Elasticsearchissä vaikka [QueryAutoTruncate](https://outi-next.koha-suomi.fi/cgi-bin/koha/admin/preferences.pl?op=search&searchfield=QueryAutoTruncate) olisi päällä: _____

Esim. barcode|control-number|control-number-identifier|date-of-acquisition|date-of-publication|date-time-last-modified|identifier-standard|isbn|issn|itype|lc-card-number|number-local-acquisition|other-control-number|record-control-number

### EmailFieldSelection

Kun [EmailFieldPrimary](https://outi-next.koha-suomi.fi/cgi-bin/koha/admin/preferences.pl?op=search&searchfield=EmailFieldPrimary) on asetettu 'valittuja sähköpostiosoitteita', lähetä sähköpostit kaikkiin sähköpostiosoitteisiin valituista kentistä: _____

### HoldRatioDefault

Aseta Varauksia per nide -raportin varausten suhteeksi oletuksena _____. 

### OPACAuthorIdentifiersAndInformation

Näytä nämä tekijöiden ja muiden tekijöiden tiedot verkkokirjaston perustiedot-näytöllä:

    Activity (372$a$s$t)
    Address (371$a$b$d$e)
    Associated group (373$a$s$t$u$v$0)
    Electronic mail address (371$m)
    Identifiers (024$2$a)
    Occupation (374$a$s$t$u$v$0)
    Place of birth (370$a)
    Place of death (370$b)
    URI (371$u)

Huomioi: Tekijöiden ja muiden tekijöiden tunnisteet - osakentässä (024$2) käytettävät koodit ovat tällä hetkellä: orcid (ORCID), scopus (ScopusID), loop (Loop ID), rid (Publons ID), and viaf (VIAF ID).

### PlaceHoldsOnOrdersFromSuggestions

Älä tee varausta / Tee varaus kun tilaus tehdään hankintaehdotuksen pohjalta.

* PurgeListShareInvitesOlderThan
* RESTAPIRenewalBranch
* RedirectToSoleResult
* SCOBatchCheckoutsValidCategories
* SMSSendAdditionalOptions
* SerialsDefaultEmailAddress
* StaffLoginLibraryBasedOnIP
* StaffLoginRestrictLibraryByIP
* UpdateItemLostStatusWhenPaid
* UpdateItemLostStatusWhenWriteoff
* WaitingNotifyAtCheckout

## Poistetut järjestelmäasetukset

* ILLModuleCopyrightClearance moved into HTML customizations
* AutoLocation replaced by StaffLoginLibraryBasedOnIP
* OPACAuthorIdentifiers replaced by OPACAuthorIdentifiersAndInformation