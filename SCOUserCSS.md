OUTI-kirjastojen asetukset
```
a#account.nav-link { display: none; }

.navbar {
	display: none;
}

#opacheader {
	display: none;
}

.btn.btn-info.btn-sm.return{
  display: none;
}

/* Ulkoasumuutokset Lainaus-boksiin */
div#sco_entry_checkout.sco_entry.col {
  max-width: 500px;
  background-color: #b8eaff;
  margin: 25px 25px 55px 55px;
  padding: 25px 25px 25px 25px;
  -webkit-border-radius: 10px;
-moz-border-radius: 10px;
border-radius: 10px;
-webkit-box-shadow: 5px 5px 7px 0px rgba(0,0,0,0.35); 
box-shadow: 5px 5px 7px 0px rgba(0,0,0,0.35);
}

/* Ulkoasumuutokset Palautus-boksiin */
div#sco_entry_checkin.sco_entry.col {
  max-width: 500px;
  background-color: #8fe67e;
  margin: 25px 25px 55px 55px;
  padding: 25px 25px 25px 25px;
  -webkit-border-radius: 10px;
-moz-border-radius: 10px;
border-radius: 10px;
-webkit-box-shadow: 5px 5px 7px 0px rgba(0,0,0,0.35); 
box-shadow: 5px 5px 7px 0px rgba(0,0,0,0.35);

/* Kirjastokortti-kentän leveys */
}
div.col-3 input#patronid {
width: 100px;
}

#newcheckout {
  background-color: skyblue;
  max-width: 650px;
  padding: 25px 25px 25px 25px;
  -webkit-border-radius: 10px;
-moz-border-radius: 10px;
border-radius: 10px;
-webkit-box-shadow: 5px 5px 7px 0px rgba(0,0,0,0.35); 
box-shadow: 5px 5px 7px 0px rgba(0,0,0,0.35);
}

/* h2-otsikkotason koko ja väri */
.sco_entry h2 {
 font-size: 25px;
 color: black;
}

/ * Tilitietojen piilotus */
#account {
 display: none;
}


/* Piilota Kopioi-, Tulosta- ja CSV-napit */

body#sco_main.sco button.dt-button.buttons-copy.buttons-html5, button.dt-button.buttons-csv.buttons-html5, button.dt-button.buttons-print { display: none; }
```

Vaara-kirjastojen asetukset
```
.navbar {
	display: none;
}


/*
#opacheader {
	display: none;
}
*/

/* Lainaus-boksin ulkoasumuutokset */
div#sco_entry_checkout.sco_entry.col {
  background-color: rgb(81, 163, 226);
  margin: 25px 25px 55px 55px;
  padding: 25px 25px 25px 25px;
  -webkit-border-radius: 10px;
-moz-border-radius: 10px;
border-radius: 10px;
-webkit-box-shadow: 5px 5px 7px 0px rgba(0,0,0,0.35); 
box-shadow: 5px 5px 7px 0px rgba(0,0,0,0.35);
}

.sco_entry.col-5 h4 {
 font-size: 25px;
 color: darkslategrey;
}


/* Palautus-boksin ulkoasumuutokset */
div#sco_entry_checkin.sco_entry.col {
  background-color: rgb(179, 222, 122);
  margin: 25px 25px 55px 55px;
  padding: 25px 25px 25px 25px;
  -webkit-border-radius: 10px;
-moz-border-radius: 10px;
border-radius: 10px;
-webkit-box-shadow: 5px 5px 7px 0px rgba(0,0,0,0.35); 
box-shadow: 5px 5px 7px 0px rgba(0,0,0,0.35);
}

.sco_entry.col h4 {
 font-size: 25px;
 color: darkslategrey;
}


/* Lainaa tai uusi nide -boksin ulkoasumuutokset */
#newcheckout {
  background-color: rgb(81, 163, 226);
  max-width: 650px;
  padding: 25px 25px 25px 25px;
  -webkit-border-radius: 5px;
-moz-border-radius: 5px;
border-radius: 5px;
-webkit-box-shadow: 5px 5px 7px 0px rgba(0,0,0,0.35); 
box-shadow: 5px 5px 7px 0px rgba(0,0,0,0.35);
}

/* Lainaa tai uusi nide -boksin otsikon väri ja koko */
.sco_entry h2 {
 font-size: 25px;
 color: darkslategrey;
}

/* Piilota Maksut-välilehti */
#account {
 display: none;
}


/* ? 
label {

  white-space:nowrap;
}
*/

/* ?
#uibarcode {
  			
            width: 116%;
  
        }

*/

/* Olet kirjautunut sisään.. -boksin taustaväri */
.alert.alert-info {
  			background-color:rgb(15, 241, 111);

  
        }

/*  .alert.alert-info::after {content: "  Kirjautumisen jälkeen istunto katkaistaan 40 sekunnin kuluttua. Kirjaudu sisään uudelleen tarvittaessa.";}



/* Piilota Kopioi-, Tulosta- ja CSV-napit */

body#sco_main.sco button.dt-button.buttons-copy.buttons-html5, button.dt-button.buttons-csv.buttons-html5, button.dt-button.buttons-print { display: none; }
```

Helle-kirjastojen asetukset
```
/* Itsepalvelulainaus */

/*Piilota yläreunassa teksti "Olet kirjautunut käyttäjänä xxx" */
div.alert.alert-info { display: none; }

/* Piilota laina-taulun otsikko, jossa on myös asiakkaan nimi */
div caption { display: none; }

/*Replace logo - tätä ei näy missään, onko tarpeen? */
#logo {
    background:url('/koha-suomi-images/helle-images/Helle-logo.png') no-repeat center center;
  width: 180px;
}


/* Ulkonäkömuokkaus OUTI-tyyliin */
a#account.nav-link { display: none; }

.navbar {
	display: none;
}

#opacheader {
	display: none;
}

.btn.btn-info.btn-sm.return{
  display: none;
}

/* Ulkoasumuutokset Lainaus-boksiin */
div#sco_entry_checkout.sco_entry.col {
  max-width: 500px;
  background-color: skyblue;
  margin: 25px 25px 55px 55px;
  padding: 25px 25px 25px 25px;
  -webkit-border-radius: 10px;
-moz-border-radius: 10px;
border-radius: 10px;
-webkit-box-shadow: 5px 5px 7px 0px rgba(0,0,0,0.35); 
box-shadow: 5px 5px 7px 0px rgba(0,0,0,0.35);
}

.sco_entry.col-5 h4 {
 font-size: 25px;
 color: black;
}


/* Ulkoasumuutokset Palautus-boksiin */
div#sco_entry_checkin.sco_entry.col {
  max-width: 500px;
  background-color: #8fe67e;
  margin: 25px 25px 55px 55px;
  padding: 25px 25px 25px 25px;
  -webkit-border-radius: 10px;
-moz-border-radius: 10px;
border-radius: 10px;
-webkit-box-shadow: 5px 5px 7px 0px rgba(0,0,0,0.35); 
box-shadow: 5px 5px 7px 0px rgba(0,0,0,0.35);

}

.sco_entry.col h4 {
 font-size: 25px;
 color: black;
}


/* Lainaa tai uusi nide -boksin ulkoasumuutokset */
#newcheckout {
  background-color: skyblue;
  max-width: 400px;
  padding: 25px 25px 25px 25px;
  -webkit-border-radius: 10px;
-moz-border-radius: 10px;
border-radius: 10px;
-webkit-box-shadow: 5px 5px 7px 0px rgba(0,0,0,0.35); 
box-shadow: 5px 5px 7px 0px rgba(0,0,0,0.35);
}

/* Lainaa tai uusi nide -boksin otsikkotason väri ja koko */
.sco_entry h2 {
 font-size: 25px;
 color: black;
}

/* Piilota Maksut-välilehti Lainauksessa */
#account {
 display: none;
}


/* Piilota Kopioi-, Tulosta- ja CSV-napit - Annelin lisäys */
body#sco_main.sco button.dt-button.buttons-copy.buttons-html5, button.dt-button.buttons-csv.buttons-html5, button.dt-button.buttons-print { display: none; }
```
