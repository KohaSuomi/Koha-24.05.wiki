## Hankinta

### Poistetun tietueen tiedon näyttäminen tilauskorissa

[10758](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=10758) Show bibliographic information of deleted records in acquisition baskets

This makes the title of a deleted bibliographic record visible in the basket summary page. Please note that this will only work on records, where the biblionumber of the deleted record has been stored. – A feature that was introduced with Koha 23.05.

### Peruttujen tilausrivien poistomahdollisuus

[18360](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=18360) Allow deletion of cancelled order lines

This patch set allows you to delete cancelled order lines from an open acquisition basket.

### Yksisivuinen PDF tilauskorista

[33393](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=33393) Modify sentence above the order table in English 1-page order PDF

This enhancement adds the new 1PageOrderPDFText system preference allowing librarians to customise the output of PDF orders.

## Kuvailu

### Kuvailutietueen muokkauksen lukitus

[31791](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=31791) Add the ability to lock records to prevent modification through the Koha staff interface

This feature adds a way to lock records from being manually edited, if their defined source is marked as such.

The record source can only be set (so far) when adding records using the API (or a dedicated plugin using the new code). A future enhancement (bug 36372) will allow privileged users to set the record source manually, as well.

### Kuvailuvirheisin ratkaisutyypit

[32435](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=32435) Add resolution types to catalog concerns

This enhancement adds a new TICKET_RESOLUTION authorized value type. You may use it to optionally add new resolution values to the catalog concerns workflow.

### Ratkaistujen kuvailuvirheilmoitusten piilotusmahdollisuus

[33494](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=33494) Catalog concerns – Toggle ‘Hide resolved’ and ‘Show all’

### Linkki teokseen tietueiden yhdistelyssä

[35034](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=35034) Add link to the bibliographic records when they are selected for merging

### Kuvailuvirheille tiketin tilalle auktorisoituja arvoja

[35628](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=35628) Add optional statuses to catalog concerns

This enhancement adds a new TICKET_STATUS authorized value type. You may use it to optionally add new statuses to the catalog concerns workflow.

### Kuvailuvirheiden tiketille mahdollisuus lisätä käsittelijä

[35657](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=35657) Add ability to assign tickets to librarians for catalog concerns

This enhancement adds to the ability to assign tickets to librarians in the catalog concerns feature.

### Kentän kopiointi ei kopioi auktorisoitua arvoa uuteen kenttään

[36156](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36156) Don’t duplicate selected value when a field or subfield linked to an authorized value is repeated

When a field or subfield is linked to a list of authorized values and repeated in the cataloging editor, the selected value was repeated in the copied field. This makes it so the copied field will be empty.

## Lainaus ja palautus

### Palautusilmoitusten merkitseminen automaattisesti ratkaistuksi

[27753](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=27753) Automate resolution of return claim when checking in an item

This patch adds two new system preferences, ‘AutoClaimReturnStatusOnCheckin’ and ‘AutoClaimReturnStatusOnCheckout’, to allow automatic resolution of return claims on checkin and/or on checkout of the item claimed as returned. Both system preferences allow choosing between “Found in library” or “Returned by patron” as reasons for the resolution. The default value for both preferences is empty, meaning automatic resolution on checkin/checkout is turned off by default.

### Siirto-sivulle mahdollisuus tulostaa kuljetuskuitti

[31671](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=31671) Add button to print transfer slips to the ‘Transfer items’ page

### Selkeämpi ilmoitus useampaa varausta peruuttaessa

[33174](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=33174) Have better indication when one is cancelling multiple holds on a record

This improves the confirmation message when multiple holds are cancelled to include the number of holds to be cancelled.

### Ennakkovaraukset näkyviin asiakkaan tietoihin

[33737](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=33737) Add bookings to patron details

This enhancement exposes a patron’s bookings in their details page in the staff interface.

### Huomauta virkailijaa noudettavista varauksista lainatessa

[34668](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=34668) Notify staff with a pop-up about waiting holds for a patron when checking out

Huom! Tämä toimii ainakin sandboxissa väärin. Ilmoitus tulee kaikille asiakkaille aina lainatessa, vaikka asiakkaalla ei olisi edes varausta.

This enhancement adds a new system preference, WaitingNotifyAtCheckout, that generates a pop-up in the circulation module alerting staff that the patron they are checking out items to also has holds waiting for them.

### Noutoa odottavien varausten raportin taulukoille voi määrittää oletusjärjestämissarakkeen

[36096](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36096) Add ability to select default sort and display length for tables on ‘Holds awaiting pickup’ page

### Ennakkovaraukselle lisätty noutopaikka

[36120](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36120) Add pickup locations to bookings

This enhancement adds the requirement to pick a pickup location when placing a booking.

### Ennakkovarausta tehdessä näkee kalenterissa ajat, jolloin nide on jo ennakkovarattu

[36373](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36373) Show existing bookings in datepicker

With this change it’s possible to see the dates an item is already booked for within the calendar widget when creating a new booking. The booked dates will show with a little blue dot.