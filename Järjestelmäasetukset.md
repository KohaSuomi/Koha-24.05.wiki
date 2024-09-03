## Uudet järjestelmäasetukset

Järjestelmäasetukset käytiin läpi pääkäyttäjien viikkopalaverissa 3.9.2024. [Tallenne löytyy Youtubesta Koha-Suomen kanavalta Live-videoista](https://www.youtube.com/live/KEd-2Mj1Mv8?si=8LKFUTiSBVIrh482).

### 1PageOrderPDFText

Teksti, joka lisätään tilaustauluun englantilaisessa yhden sivun PDF-muotoisessa tilaustiedostossa. Huomioi: Käytä enteriä lisätäksesi rivinvaihtoja lauseisiin.
Huomioi: Jotta tekstin alareuna ei leikkaudu pois tilaustaululla, älä lisää tähän asetukseen enempää kuin kolme riviä tekstiä. 

*Suositus*: Tarpeen mukaan

### AcquisitionsDefaultEmailAddress

Käytä lähettäjäosoitteena ___ kun lähetetään tilaus- ja reklamointiviestejä.
Jos tämä jätetään tyhjäksi, käytetään ensimmäistä määriteltyä osoitetta tästä listasta: kirjaston osoite, KohaAdminEmailAddress.

*Suositus*: jokin sopiva osoite, mikäli se on mahdollista. Huomioitava, että asetus on globaali, joten osoite pitää sopia kaikille kirjastoille/kunnille.

### AutoClaimReturnStatusOnCheckin

Ratkaise palautusilmoitus automaattisesti ja muuta ratkaisuksi RETURN_CLAIM_RESOLUTION _____ -auktorisoitu arvo kun nide palautetaan.

*Suositus*: Jos palautusilmoitukset ovat käytössä, kannattanee tämäkin ottaa käyttöön. Helpottaa manuaalista työtä, kun palautusilmoituksia ei tarvitse erikseen käydä merkitsemässä ratkaistuksi.

### AutoClaimReturnStatusOnCheckout

Ratkaise palautusilmoitus automaattisesti ja muuta ratkaisuksi RETURN_CLAIM_RESOLUTION _____ -auktorisoitu arvo kun nide lainataan.

*Suositus*: Jos palautusilmoitukset ovat käytössä, kannattanee tämäkin ottaa käyttöön. Helpottaa manuaalista työtä, kun palautusilmoituksia ei tarvitse erikseen käydä merkitsemässä ratkaistuksi.

### ConsiderLibraryHoursInCirculation

Kun lainataan tuntilainaperustainen nide, joka erääntyy kirjaston aukioloaikojen ulkopuolella
* lyhennä laina-aikaa ja aseta eräpäiväksi kirjaston sulkemisaika
* älä huomioi kirjaston aukioloaikoja
* pidennä laina-aikaa ja aseta eräpäiväksi kirjaston avautumisaika

*Suositus*: Missään kirjastossa/kimpassa ei taida olla tuntilainat käytössä, joten ei suositusta.

### DefaultLongOverduePatronCategories

Valitse asiakastyypit, joille lähetetään myöhästymisilmoitukset _____

Jätä tämä tyhjäksi, jos haluat käsitellä kaikkien asiakastyyppien myöhässä olevat niteet.
(Käytetään kun longoverdue.pl-skriptiä kutsutaan ilman --category-parametria)
Varoitus - Tämä asetusta käytetään vain, jos DefaultLongOverdueSkipPatronCategories-järjestelmäasetus on tyhjä.


*Suositus*: longoverdue.pl ei ole käytössä Koha-Suomen kimpoissa, joten tälle ei ole tarvetta.

### DefaultLongOverdueSkipPatronCategories

Valitse asiakastyypit, joille ei lähetetä myöhästymisilmoituksia _____

Jätä tämä tyhjäksi, jos haluat käsitellä kaikkien asiakastyyppien myöhässä olevat niteet.
(Käytetään kun longoverdue.pl-skriptiä kutsutaan ilman --skip-category-parametria)
Varoitus - Tämä järjestelmäsetus ohittaa DefaultLongOverduePatronCategories -järjestelmäasetuksen, eikä sitä oteta huomioon.
HUOM: Tämä järjestelmäasetus vaatii misc/cronjobs/longoverdue.pl ajastetun ajon. Pyydä kehittäjiä ajastamaan se. 

*Suositus*: longoverdue.pl ei ole käytössä Koha-Suomen kimpoissa, joten tälle ei ole tarvetta.

### DisplayMultiItemHolds

_____ nidevarauksen tekeminen useampaan eri niteeseen kerrallaan virkailijaliittymässä ja verkkokirjastossa. 

* Salli
* Älä salli

*Suositus*: Salli

### ESPreventAutoTruncate

Lista hakukentistä (indekseistä) (erotettuna | tai , -merkeillä), joita ei saa katkaista automaattisesti Elasticsearchissä vaikka QueryAutoTruncate olisi päällä: _____

Esim. barcode|control-number|control-number-identifier|date-of-acquisition|date-of-publication|date-time-last-modified|identifier-standard|isbn|issn|itype|lc-card-number|number-local-acquisition|other-control-number|record-control-number

*Suositus*: pitää testata vielä, miten vaikuttaa esim. isbn/issn-hakuihin.

Tarviiko lisätä mtype? 
* cd hakee myös cdrom
* muu / muupainate
* video / videokas / videopeli

Muita tarpeen lisätä?

### EmailFieldSelection

Kun EmailFieldPrimary -järjestelmäasetukseen on asetettu 'valittuja sähköpostiosoitteita', lähetä sähköpostit kaikkiin sähköpostiosoitteisiin valituista kentistä: _____

*Suositus*: testattava

### HoldRatioDefault

Aseta Varauksia per nide -raportin varausten suhteeksi oletuksena _____. 

*Suositus*: kimpan päätöksen mukaan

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

*Suositus*: Koskee Kohan verkkokirjastoa, ei tarpeellinen

### PlaceHoldsOnOrdersFromSuggestions

Älä tee varausta / Tee varaus kun tilaus tehdään hankintaehdotuksen pohjalta.

*Suositus*: Tilauksia taidetaan tehdä aika vähän käyttäen pohjana Kohaan tallennettuja hankintaehdotuksia, joten tarve lienee aika marginaalinen. Kimpan päätöksen mukaan.

### PurgeListShareInvitesOlderThan

cleanup_database.pl -ajastettu ajo poistaa automaattisesti hyväksymättömät yksityisten listojen jaot päivän jälkeen.

Esimerkki: [14] Poistaa hyväksymättömät yksityiset listajaot, jotka ovat vanhempia kuin 14 päivää.

Varoitus: Hyväksymättömät yksityisten listojen jaot poistetaan käyttäen näitä prioriteettejä:

* Ensimmäinen prioriteetti: Käytä --list-invites -parametriä, kun cleanup_datebase.pl ajastettu ajo käynnistetään, --list-invites -parametrin määrittäessä päivien määrän.
* Toinen prioriteetti: Käytä PurgeListShareInvitesOlderThan -järjestelmäasetusta, kun siihen on määritetty arvo.
* Kolmas prioriteetti: Käytä oletusarvoa 14 päivää, kun cleanup_database.pl -ajastettu ajo ajetaan --list-invites -parametrilla ilman arvoa JA PurgeListShareInvitesOlderThan -järjestelmäasetus on tyhjä.

HUOM: Tämä järjestelmäasetus vaatii misc/cronjobs/cleanup_database.pl -cronjobin. Pyydä ylläpitäjiä ajastamaan se. 

*Suositus*: Vaatii Kohan oman verkkokirjaston käytön, joten ei tarpeen.

### RESTAPIRenewalBranch

Käytä _____ REST APIn kautta tehdyn uusinnan kirjastokoodina tilastoinnissa. 

* 'APIRenew'
* API-käyttäjän kotikirjastoa
* **niteen lainannutta kirjastoa**
* niteen kotikirjastoa
* NULL
* asiakkaan kotikirjastoa

*Suositus*: pitää testata, korvaako tämä Koha-Suomen muutoksen [OpacRenewalBranch-asetukseen liittyen](https://github.com/KohaSuomi/Koha-24.05/issues/22)

Tuntuisi korvaavan, joten suositus tähän Niteen lainannutta kirjastoa (tai OpacRenewalBranch-asetuksen mukaisesti, jos siinä jotain muuta perustellusti)

### RedirectToSoleResult

______ hakutulos teoksen tietoihin verkkokirjastossa ja virkailijaliittymässä, jos haku palauttaa vain yhden tuloksen. 

* Ohjaa
* Älä ohjaa

*Suositus*: Kimpan päätöksen mukaan. Kummassakin vaihtoehdossa on omat hyvät puolensa.

### SCOBatchCheckoutsValidCategories

Asiakastyypit, joille on sallittu erälainaus Kohan itsepalvelulainauksessa: _____

*Suositus*: Tutkittava, tukeeko Koha-Suomen omaa räätälöityä itsepalvelulainaus-toimintoa. Erälainaus tarvitsee kaveriksi RFID-tarrat. Kimpan päätöksen mukaan.

### SMSSendAdditionalOptions

Jos SMS:Send-ajuri vaatii muitakin asetuksia kuin käyttäjänimen ja salasanan, lisää ne alle YAML-muotoisina avain/arvopareina: 

*Suositus*: Ei tiedossa tarvetta tälle tällä hetkellä

### SerialsDefaultEmailAddress

Käytä lähettäjäosoitteena _____ kun lähetetään reklamaatioita kausijulkaisuista.
Jos tämä jätetään tyhjäksi, käytetään ensimmäistä määriteltyä osoitetta tästä listasta: kirjaston sähköpostiosoite, KohaAdminEmailAddress.

*Suositus*: Kimpan päätöksen mukaan. Huomioitava kuitenkin, että kyseessä ns. globaali asetus eli osoitteen on käytävä kaikille kimpan kirjastoille.

### StaffLoginLibraryBasedOnIP

Aseta henkilökunnan kirjautumiskirjasto automaattisesti, jos heidän nykyinen IP-osoitteensa vastaa kirjaston asetuksia: ____ Huomioi: Jos IP-osoitteet ovat osittain päällekäisiä, käytetään ensimmäistä vastaavaa. Tämä asetus ohitetaan StaffLoginRestrictLibraryByIP-järjestelmäasetuksella. Jos useammalla kirjastoyksiköllä on sama IP-osoite, käytetään aakkosissa ensimmäistä kirjastoyksikköä.

* Ei
* Kyllä

*Suositus*: Kimpan päätöksen mukaan ja testattava hyvin ennen käyttöönottoa. Vaatinee yhteistyötä myös kunnan IT-osaston kanssa, kun selvitetään tarvittavat IP-osoitteet.

### StaffLoginRestrictLibraryByIP

Rajoita kirjautumisessa Kirjasto-valikon sisältö käyttäjän tietokoneen IP-osoitteen perusteella. Rajoita kirjastoihin, jotka ovat kirjastojen ylläpidossa kirjastolle määritetyn IP-osoiteavaruuden sisällä ja kirjastoihin, joilla ei ole IP-osoiterajoitusta: _____ Linkki kirjastojen ylläpitoon. Käyttäjät voivat valita kirjautumiskirjastonsa vain, jos heillä on "loggedinlibrary"-käyttäjäoikeus. Tämä asetus ohittaa StaffLoginLibraryBasedOnIP-järjestelmäasetuksen. Jos useammalla kirjastoyksiköllä on sama IP-osoite, käytetään aakkosissa ensimmäistä kirjastoyksikköä.

* Ei
* Kyllä

*Suositus*: Kimpan päätöksen mukaan ja testattava hyvin ennen käyttöönottoa. Vaatinee yhteistyötä myös kunnan IT-osaston kanssa, kun selvitetään tarvittavat IP-osoitteet.


### UpdateItemLostStatusWhenPaid

Päivitä niteen tilaksi _____ kun maksut maksetaan. 

*Suositus*: Kimpan päätöksen mukaan. Vaatii sen, että käytössä on myös DefaultLongOverdueChargeValue -järjestelmäasetus.

### UpdateItemLostStatusWhenWriteoff

Päivitä niteen tilaksi _____ kun maksut poistetaan. 

*Suositus*: Kimpan päätöksen mukaan. Vaatii sen, että käytössä on myös DefaultLongOverdueChargeValue -järjestelmäasetus.

### WaitingNotifyAtCheckout

_____ henkilökuntaa lainattaessa, jos asiakkaalla on noudettavia varauksia. 

* Älä huomauta
* Huomauta

*Suositus*: Tämä asetus ei toimi oikein. Se huomauttaa kaikkia asiakkaita, vaikka heillä ei olisi noudettavia varauksia. Ei käyttöön ennen kuin toiminto on korjattu versioon 24.05.

## Poistetut järjestelmäasetukset

* ILLModuleCopyrightClearance siirretty HMTL-muokkauksiin
* AutoLocation korvattu asetuksella StaffLoginLibraryBasedOnIP
* OPACAuthorIdentifiers korvattu asetuksella OPACAuthorIdentifiersAndInformation