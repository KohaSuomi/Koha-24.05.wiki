Tehdään seuraavat muutokset versionvaihdon yhteydessä:

Asennetaan seuraavat uudet perl-moduulit:
* Algorithm::Munkres
* HTML::FromANSI::Tiny

Seuraavat moduulit voidaan tiputtaa:
* JSON::XS

Siivotaan koha-conf.xml:stä seuraavat asetukset:
* finnaprefix

Tehdään kantoihin seuraavat muutokset:
* Päivitetään items.datelastseen arvoksi "NULL", jos arvo on aiempi kuin "1921-01-01"
* Päivitetään items.datelastborrowed arvoksi "NULL", jos arvo on "0000-00-00"