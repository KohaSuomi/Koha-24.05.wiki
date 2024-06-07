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


[35062](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=35062) Allow a framework plugin to add class to prevent submit during ajax call
[35628](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=35628) Add optional statuses to catalog concerns

    This enhancement adds a new TICKET_STATUS authorized value type. You may use it to optionally add new statuses to the catalog concerns workflow.

Sponsored by PTFS Europe
[35657](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=35657) Add ability to assign tickets to librarians for catalog concerns

    This enhancement adds to the ability to assign tickets to librarians in the catalog concerns feature.

Sponsored by PTFS Europe
[35768](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=35768) Show ‘Used in’ records link for results in cataloguing authority pluginSponsored by Education Services Australia SCIS
[36156](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36156) Don’t duplicate selected value when a field or subfield linked to an authorized value is repeated

    When a field or subfield is linked to a list of authorized values and repeated in the cataloging editor, the selected value was repeated in the copied field. This makes it so the copied field will be empty.

[36370](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36370) Add ContentWarningField to UNIMARC XSLT

    This enhancement enables UNIMARC installations to pick a note field to use to store ‘Content warnings’ about bibliographic records, using the ContentWarningField system preference (added in Koha 23.05 by bug 31123, but only for MARC21 installations).To use this feature, add a tag and subfields to your bibliographic framework(s), and update the ContentWarningField system preference with the tag to use. A ‘Content warning:’ label will then be displayed in the OPAC and staff interface, on both the detail and results pages. If a $u subfield for a URL is added, the $a subfield will use this as to create a clickable link. Other subfields will be displayed after the $a subfield.