## admin

* Antaa oikeuden käyttää ylläpitoliitännäisiä.

## batch_modify_holds

* Koha-Suomen oikeus liittyen tulevaan Varausten erämuokkaukseen

## edit_locked_records

* Antaa oikeuden muokata lukittuja tietueita kuvailussa.

## list_borrowers

* Antaa oikeuden hakea, listata ja katsella asiakkaita, mutta ei muokata niitä.

HUOM! Jos käyttäjillä on ollut view_borrower_infos_from_any_libraries -oikeus, jotta näkisivät varausjonossa, kenelle varaus on, niin tämä oikeus tarvitaan lisäksi, jotta toisen kirjaston asiakkaiden tiedot näytetään APIn kautta. 

Versionvaihdossa lisätään list_borrwers-oikeus niille käyttäjille, joilla on ennestään edit_borrowers tai view_borrower_infos_from_any_libraries. [Tiketti #140](https://github.com/KohaSuomi/Koha-24.05/issues/140).

## manage_record_sources

* Antaa oikeuden muokata ylläpidossa Tietuelähteitä

## send_messages_to_borrowers

* Lähettää viestejä asiakkaille asiakastietojen Lisää viesti -toiminnossa.
* Oikeutta ei lisätä versionvaihdossa automaattisesti eli se on lisättävä käsin niille, joille se halutaan lisätä.

## set_record_sources

* Antaa oikeuden asettaa tietuelähteen tunnisteen tietueelle.

