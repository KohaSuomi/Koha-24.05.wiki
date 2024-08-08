Muistettava tehdä

## Ennen versionvaihtoa

### Onko järjestelmäasetukset kunnossa?

Tarkista, että kaikki järjestelmäasetukset (myös esim. IntranetUserCSS ja IntranetUserJS) ovat oikeassa kuosissa, koska ne kopioidaan tuotantoon versionvaihdossa. 

* Muista käydä muuttamassa *staffClientBaseURL* -asetukseen tuotannon osoite, jotta kielen vaihto ei heitä käyttäjiä aina etusivulle.

### Käy läpi JS-liitännäiset

Käy läpi kaikki JS-liitännäiset ja poista niihin liittyvät rimpsut IntranetUserJS-järjestelmäasetuksesta, jotta ne eivät ole tuplasti.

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