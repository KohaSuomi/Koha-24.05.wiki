# Työjärjestys

* Disabloidaan tuotannon cronit ettei ne yritä pinkoa pystyyn liian aikaisin kontin noston jälkeen
* Otetaan checksum pois päältä
* Pysäytetään prod-roolissa olevat kontit
* Kopioidaan koha-next rootfs uudeksi koha-prod:iksi (koha-prod-next)
* Nimetään vanha koha-prod rootfs uudelleen esimerkiksi koha-prod.23x
* Nimetään koha-prod-next koha-prod:iksi
* Nostetaan prod-kontit
* Varmistetaan, että konfissa on asetus <bcrypt_setting> sekä <encryption_key>
  * jos ei, luodaan avain htpasswd -bnBC 10 "" password | tr -d ':\n' | sed 's/y/a/' ja lisätään konfiin <bcrypt_setting>/<encryption_key>
* Päivitetään tietokanta ajamalla `koha-suomi-utility/migration/updatedatabase23x_24x.pl`
* Varmistetaan, että käännökset tulevat oikeasta haarasta
* Varmistetaan, että konfissa on päivitetyt Elasticsearch-konfiguraatiotiedostolinkitykset ennen indeksointia.
* Resetoidaan mäppäykset ja ajetaan uudelleenindeksoinnit.
  * kohasuomi-mappings-next.yaml-tiedostoon on lisätty uusi indeksi isbn-all ja uusia mäppäyksiä canceled-issn: 490z, incorrect-issn: 490y, issn: 490x, tuotannon mäppäystiedosto on siis päivitettävä yhtenäiseksi next-mäppäystiedoston kanssa ennen uudelleenindeksointia
* Kopioidaan järjestelmäasetukset ja js-plugarien asetukset nexteiltä tuotantoon.
* Tarkistetaan, että plugit ovat symlinkattu /svar/lib/plugins polkuun ja muutetaan asetuksiin uusi polku, sudo /home/koha/koha-suomi-utility/misc/update_plugin_path.sh
* Päivitetään KOHA_MASTER asetus enviin.
* Tarkistetaan tuotantojen `staffClientBaseURL` asetus ja vaihdetaan niihin oikeat osoitteet jos tarve.

# Cronit

* pysäytetään viestiliikenne su-iltana
* ajetaan ODUE:t, PREDUEDGST ja DUEDGST viestijonoon valmiiksi maanantaina -> lähetys sitten kun viestiliikenne taas käynnistetään
* [Kimppojen asiakasviestien käynnistäminen-tiketit ](https://github.com/KohaSuomi/Koha-24.05/issues?q=is%3Aissue+is%3Aopen+asiakasviestinn%C3%A4n)
* ajetaan maksut
* muistetaan tarkistaa että pluginien ym. cronjobit on linkitettu oikein cronjobs-hakemistoon

# Plugarit
* Seuraavat plugarit vaihdetaan käyttämään tuotantohaaraa 24.xx: 
* Tarratulostusplugin 24-branchiin (js-skriptit mukana)

# Nexteiltä kopioitavat tiedot
* next-kannoista kopioidaan tuotantoon:
  * järjestelmäasetukset
  * intranetJS-liitännäisten asetukset/määritykset

# Tehdään seuraavat muutokset versionvaihdon yhteydessä:

**Asennetaan seuraavat uudet perl-moduulit:**
* Algorithm::Munkres
* HTML::FromANSI::Tiny

**Seuraavat moduulit voidaan tiputtaa:**
* JSON::XS

**TEHTY TESTIEN PÄIVITYKSEN YHTEYDESSÄ**
**Siivotaan koha-conf.xml:stä seuraavat asetukset:**
* finnaprefix

**Siivotaan** tietokantatriggereiden omistajuudet tiketin [1321](https://github.com/KohaSuomi/Koha/issues/1321) mukaan.

**Tehdään seuraavat ajot tietokantojen päivityksen yhteydessä:**
* Päivitetään items.datelastseen arvoksi "NULL", jos arvo on aiempi kuin "1921-01-01"
* Päivitetään items.datelastborrowed arvoksi "NULL", jos arvo on "0000-00-00"

# Muuta

* EditX-plugin pullittava (EAN-täsmäytys) ja kannoista pudotettava EAN-triggeri ja ajettava rebuildbiblios
* IntranetJS-pluginit asennettava tuotantoihin. Konfiguraatiot tulevat nexteiltä.