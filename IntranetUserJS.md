Lista IntranetUserJS-järjestelmäasetukseen laitettavista JS-rimpsuista, joita ei muuteta liitännäisiksi.

Pvm | Huomautus
---|---
9.10.2024 | Nidelistan/item-listauksen siirto niteen muokkauksen alapuolelle -rimpsua ei plugarisoida (ei toimi liitännäisenä), mutta sivu toimii nykyään hyvin ilman sitäkin. Testailetteko ilman rimpsua ja jos huomaatte ongelmia, niin katsotaan sitten, tarvitaanko jonkinlaista rimpsua.
16.10.2024 | Muu nimi (other name) -kentän piilottaminen määritellyiltä asiakastyypeiltä. Lisätty listalle.
17.10.2024 | Lisää huollettava monivalintanappi rimpsun linkit korjattu. Linkkien op=add on muuttunut muotoon op=add_form.
25.10.2024 | Lisätty Lisää huollettava monivalintanappi -rimpsun yhteyteen lastulaisten keräämä listaus eri flageista.
8.11.2024 | Lisätty Estä näytön viertystä jumimasta -rimpsu. Se kannattaa kaikkien lisätä.

---

```
/// Piilota IntranetJS-pluginit työkalut-näkymästä työkaluliitännäisten listasta 
$(document).ready(function () {
  if (window.location.href.indexOf("tools/tools-home.pl") > -1) {
    $('span:contains("IntranetUserJS")').closest('.plugin_link').hide();
}});
```

Kaikkien kannattaa lisätä tämä, jotta vieritys toimii oikein kaikilla näytöillä (eri kokoisilla), eikä jumitu kesken näytön vierityksen. Liittyy tikettiin #106
```
/// Estä näytön viertystä jumimasta
$(document).ready(function() {
  if (typeof dataTablesDefaults !== 'undefined') {
  	dataTablesDefaults.fixedHeader = false;
  }
});
```

Avuksi tämän JS-rimpsun muokkaamiseen lastulaisten keräämä listaus eri flageista:
[Kohan virkailijaoikeudet ja IDt.xlsx](https://github.com/user-attachments/files/17522023/Kohan.virkailijaoikeudet.ja.IDt.xlsx)

```
/// ALKU  ///
/* Lisää huollettava monivalintanappi */
$(document).ready(function() {
  if ( !!document.getElementById("addchild") ){
    var editpatron_url = new URLSearchParams(document.getElementById("editpatron").href);
    var asiakasnumero = editpatron_url.get('borrowernumber');
    var kayttokieli = 'Suomi';

    var lapsiLinkki = "/cgi-bin/koha/members/memberentry.pl?op=add_form&categorycode=LAPSI&guarantor_id=" + asiakasnumero;
    var omatoimilapsiLinkki = "/cgi-bin/koha/members/memberentry.pl?op=add_form&categorycode=LAOMATOIMI&guarantor_id=" + asiakasnumero;
    var muuHuollettavaLinkki = "/cgi-bin/koha/members/memberentry.pl?op=add_form&categorycode=HUOLLETTAV&guarantor_id=" + asiakasnumero;
    var lisaaHuollettavaNappi = "<div class='btn-group'><button class='btn btn-default dropdown-toggle' data-toggle='dropdown'><i class='fa fa-plus'></i><span id='huollettavaKaannos'> Lisää huollettava.</span> <span class='caret'></span></button><ul class='dropdown-menu'><li><a href=" + lapsiLinkki + ">Lapsi</a></li><li><a href=" + omatoimilapsiLinkki + ">Lapsi, omatoimi sallittu</a></li><li><a href=" + muuHuollettavaLinkki + ">Huollettava, muu kuin lapsi</a></li></ul></div>";


    $( "#editpatron" ).after( lisaaHuollettavaNappi );
    $('#addchild').css('display','none');

    kayttokieli = document.getElementsByClassName('currentlanguage')[0].innerHTML;
    if (kayttokieli == 'Suomi') {
      $("#huollettavaKaannos").text(" Lisää huollettava");
    }
    else if (kayttokieli == 'Svenska') {
      $("#huollettavaKaannos").text(" Lägg till barn");
    }
    else if (kayttokieli == 'English') {
      $("#huollettavaKaannos").text(" Add child");
    }
  }    
});
```

```
// Lisää käyttäjäoikeudet monivalintanappi sivulla /cgi-bin/koha/members/member-flags.pl? Pudotusvalikkonappi lisätään lomakkeen yläreunaan ennen Tallenna-nappia.
$(document).ready(function() {
  if ( "body#pat_member-flags.pat" ){
	var asiakaspalvelu = [ "flag-4", "flag-2", "flag-29", "circulate_circulate_remaining_permissions", "circulate_force_checkout", "circulate_manage_restrictions", "circulate_override_renewals", "editcatalogue_edit_items", "editcatalogue_edit_any_item", "plugins_tool", "plugins_report", "reports_execute_reports", "reserveforothers_place_holds", "serials_receive_serials", "tools_items_batchdel", "tools_items_batchmod", "tools_label_creator", "tools_inventory", "updatecharges_manual_invoice", "updatecharges_remaining_permissions", "updatecharges_writeoff" ];
    var kevyttunnus1 = [ "flag-2", "flag-29", "circulate_circulate_remaining_permissions", "circulate_force_checkout", "circulate_override_renewals", "editcatalogue_edit_items", "editcatalogue_edit_any_item", "plugins_tool", "reserveforothers_place_holds", "tools_label_creator", "borrowers_view_borrower_infos_from_any_libraries" ];
    var kevyttunnus2 = [ "flag-2", "flag-29", "editcatalogue_edit_items", "editcatalogue_edit_any_item", "plugins_tool", "tools_items_batchdel", "tools_items_batchmod", "tools_label_creator" ];
    var kuvailu = [ "flag-14", "editcatalogue_advanced_editor", "editcatalogue_edit_catalogue", "tools_records_batchdel", "tools_records_batchmod" ];
    var hankintaJaKausijulkaisut = [ "editcatalogue_advanced_editor", "acquisition_budget_add_del", "acquisition_budget_manage", "acquisition_budget_modify", "acquisition_contracts_manage", "acquisition_group_manage", "acquisition_order_manage", "acquisition_order_receive", "acquisition_period_manage", "acquisition_planning_manage", "acquisition_vendors_manage", "acquisition_delete_baskets", "acquisition_delete_invoices", "acquisition_edit_invoices", "acquisition_merge_invoices", "acquisition_reopen_closed_invoices", "editcatalogue_edit_catalogue", "serials_check_expiration", "serials_claim_serials", "serials_create_subscription", "serials_delete_subscription", "serials_edit_subscription", "serials_receive_serials", "serials_renew_subscription" ];
    var erapaivakalenteri = [ "tools_edit_calendar" ];
	var laskutus = [ "plugins_tool", "flag-10", "borrowers_edit_borrowers", "borrowers_view_borrower_infos_from_any_libraries" ];
	var automaatti = [ "flag-1" ];
    var paakayttaja = [ "flag-0" ];
	
    var oikeudetNappi = "<div class='btn-group'><button class='btn btn-default dropdown-toggle' data-toggle='dropdown'><i class='fa fa-plus'></i> Lisää käyttöoikeuksia <span class='caret'></span></button><ul class='dropdown-menu'><li><a href=# id='asiakaspalvelu'>Asiakaspalvelu</a></li><li><a href=# id='kevyttunnus1'>Kevyttunnus 1</a></li><li><a href=# id='kevyttunnus2'>Kevyttunnus 2</a></li><li><a href=# id='kuvailu'>Kuvailu</a></li><li><a href=# id='hankintaJaKausijulkaisut'>Hankinta ja kausijulkaisut</a></li><li><a href=# id='erapaivakalenteri'>Eräpäiväkalenteri</a></li><li><a href=# id='laskutus'>Laskutus</a></li><li><a href=# id='automaatti'>Automaatti</a></li><li><a href=# id='paakayttaja'>Pääkäyttäjä</a></li></ul></div>";

    $( "#permissions_toolbar button.btn.btn-primary" ).before( oikeudetNappi );
    $( "#permissions_toolbar" ).css("width", " ");
		
	$('#asiakaspalvelu').click( function(){
	  for (i=0; i<asiakaspalvelu.length; i++){
		if ( $('#' +asiakaspalvelu[i]).prop('checked') == false){
	    $('#' +asiakaspalvelu[i]).click();
	    }
	  }
	});
	
	$('#kevyttunnus1').click( function(){
	  for (i=0; i<kevyttunnus1.length; i++){
		if ( $('#' +kevyttunnus1[i]).prop('checked') == false){
	    $('#' +kevyttunnus1[i]).click();
	    }
	  }
	});
	
	$('#kevyttunnus2').click( function(){
	  for (i=0; i<kevyttunnus2.length; i++){
		if ( $('#' +kevyttunnus2[i]).prop('checked') == false){
	    $('#' +kevyttunnus2[i]).click();
	    }
	  }
	});
	
	$('#kuvailu').click( function(){
	  for (i=0; i<kuvailu.length; i++){
		if ( $('#' +kuvailu[i]).prop('checked') == false){
	    $('#' +kuvailu[i]).click();
	    }
	  }
	});
	
	$('#hankintaJaKausijulkaisut').click( function(){
	  for (i=0; i<hankintaJaKausijulkaisut.length; i++){
		if ( $('#' +hankintaJaKausijulkaisut[i]).prop('checked') == false){
	    $('#' +hankintaJaKausijulkaisut[i]).click();
	    }
	  }
	});
	
	$('#erapaivakalenteri').click( function(){
	  for (i=0; i<erapaivakalenteri.length; i++){
		if ( $('#' +erapaivakalenteri[i]).prop('checked') == false){
	    $('#' +erapaivakalenteri[i]).click();
	    }
	  }
	});
	
	$('#laskutus').click( function(){
	  for (i=0; i<laskutus.length; i++){
		if ( $('#' +laskutus[i]).prop('checked') == false){
	    $('#' +laskutus[i]).click();
	    }
	  }
	});
	
	$('#automaatti').click( function(){
	  for (i=0; i<automaatti.length; i++){
		if ( $('#' +automaatti[i]).prop('checked') == false){
	    $('#' +automaatti[i]).click();
	    }
	  }
	});
	
	$('#paakayttaja').click( function(){
	  for (i=0; i<paakayttaja.length; i++){
		if ( $('#' +paakayttaja[i]).prop('checked') == false){
	    $('#' +paakayttaja[i]).click();
	    }
	  }
	});
	
  }
});
//LOPPU
```

Tämä Z39.50-muutos ei ole enää välttämätön versiossa 24.05. Tiedot asettuu paremmin popupiin.
```
// Muuttaa Z39.50/SRU pop-up -ikkunan koon isommaksi (90% näytön korkeudesta ja leveydestä) sivulla /cgi-bin/koha/cataloguing/z3950_search.pl?
  if (document.location.href.indexOf('z3950_search.pl')>-1){
    window.resizeTo((screen.width * 0.9), (screen.height * 0.9));
  }
  $(window).on('load resize', function(){
   $('#cat_z3950_search .col-xs-6 .rows, #cat_z3950_search #z3950_search_targets').height($(this).height() * 0.75);
   $('#cat_z3950_search .col-xs-6 .rows').css('overflow-y', 'scroll');
  });
//LOPPU
```

```
// Nidehaun tyhjennys linkki.
function tyhjenna_valinnat() {
 window.location.reload(true);
}
$(document).ready(function() {
  $('body#catalog_itemsearch div#toolbar').append('<div class="btn-group"><a onclick="tyhjenna_valinnat(); return false;" href="#" class="btn btn-sm btn-link" id="nidehakuTyhjenna"><i class="fa fa-trash"></i><span> Tyhjennä kentät</span></a></div>');
});
//LOPPU
```

Tämä Perheen lainat -piilotus ei ole enää tarpeen, se on nykyään piilotettu [IntranetUserCSS:llä](https://github.com/KohaSuomi/Koha-24.05/wiki/IntranetUserCSS#vapaaehtoiset).
```
// Piilota Perheen lainat -välilehti
$(document).ready(function() {
  $("#relatives-issues-tab").parent().hide();
});
//LOPPU
```

Tämä Uusi/renew-vaihtoehdon piilotus ei liene enää tarpeellinen, se on nykyään piilotettu [IntranetUserCSS:llä](https://github.com/KohaSuomi/Koha-24.05/wiki/IntranetUserCSS)
```
// Piilota Uusi/Renew-vaihtoehto yläpalkista. Uusinnan pystyy tekemään tällä ilman kirjastokorttia, pelkällä nidenumerolla. Joissain kimpoissa tämä on kiellettyä.
$(document).ready(function () {
  $( "li a[aria-controls='renew_search']" ).parent().hide();
});
//LOPPU
```

```
/* Piilota viestin tekijän nimi asiakkaan Tiedot-näytöllä. Huom! Piilottaa vain virkailijaliittymässä näytettävän viestin tekijätiedon. */
$("#messages .circ-hlt a").remove();
$("#messages .circ-hlt").each(function( index ){
  var str = $(this).text().replace("(  )", "");
  $(this).text(str);
});
/// LOPPU ///
```

```
/// Siirretään asiakkaan lainaus- ja tiedot-sivuille odottavat varaukset valikon alle ///

$( document ).ready(function() {
    if ( window.location.href.indexOf("members/moremember.pl") > -1 || window.location.href.indexOf("circ/circulation.pl") > -1 ){
      var emo = $( '#holdswaiting' ).parent();
      $( '#holdswaiting' ).detach().appendTo( emo );
      $( '#holdswaiting > h4:nth-of-type(1)' ).attr("data-toggle","collapse");
      $( '#holdswaiting > h4:nth-of-type(1)' ).attr("data-target","#collapseOmat");
      $( '#holdswaiting > h4:nth-of-type(1)' ).addClass("collapsed");
      $( '#holdswaiting > h4:nth-of-type(1)' ).append(' <i class="fa fa-caret-down"></i>');
      $( '#holdswaiting > ul:nth-of-type(1)' ).attr("id","collapseOmat");
      $( '#holdswaiting > ul:nth-of-type(1)' ).addClass("collapse");
      $( '#holdswaiting > h4:nth-of-type(2)' ).attr("data-toggle","collapse");
      $( '#holdswaiting > h4:nth-of-type(2)' ).attr("data-target","#collapseMuut");
      $( '#holdswaiting > h4:nth-of-type(2)' ).addClass("collapsed");
      $( '#holdswaiting > h4:nth-of-type(2)' ).append(' <i class="fa fa-caret-down"></i>');
      $( '#holdswaiting > ul:nth-of-type(2)' ).attr("id","collapseMuut");
      $( '#holdswaiting > ul:nth-of-type(2)' ).addClass("collapse");
      $( '#holdswaiting > h4:nth-child(1)' ).click(function(){
        if ( $( '#holdswaiting > h4:nth-of-type(1) > i' ).hasClass('fa-caret-down') ){
          $( '#holdswaiting > h4:nth-of-type(1) > i' ).removeClass('fa-caret-down');
          $( '#holdswaiting > h4:nth-of-type(1) > i' ).addClass('fa-caret-up');
        }
        else if ( $( '#holdswaiting > h4:nth-of-type(1) > i' ).hasClass('fa-caret-up') ){
          $( '#holdswaiting > h4:nth-of-type(1) > i' ).removeClass('fa-caret-up');
          $( '#holdswaiting > h4:nth-of-type(1) > i' ).addClass('fa-caret-down');
        }
      });
      $( '#holdswaiting > h4:nth-of-type(2)' ).click(function(){
        if ( $( '#holdswaiting > h4:nth-of-type(2) > i' ).hasClass('fa-caret-down') ){
          $( '#holdswaiting > h4:nth-of-type(2) > i' ).removeClass('fa-caret-down');
          $( '#holdswaiting > h4:nth-of-type(2) > i' ).addClass('fa-caret-up');
        }
        else if ( $( '#holdswaiting > h4:nth-of-type(2) > i' ).hasClass('fa-caret-up') ){
          $( '#holdswaiting > h4:nth-of-type(2) > i' ).removeClass('fa-caret-up');
          $( '#holdswaiting > h4:nth-of-type(2) > i' ).addClass('fa-caret-down');
        }
      });
    }
});

/// LOPPU ///
```

```
// Tarkan haun aineistotyyppivalintojen tyhjennys sivulla /cgi-bin/koha/catalogue/search.pl 
if ($('body#catalog_advsearch').length){ 
  function poista_mtype_valinnat() {
    $('body#catalog_advsearch #advsearch-tab-mtype_panel input[id^="mtype"]').each(function() { $(this).prop('checked', false);});
  }
  $(document).ready(function() {
    $('<a id="aineistotyyppi_tyhjennys" onclick="poista_mtype_valinnat(); return false;" href="#">Tyhjennä</a>').insertAfter('body#catalog_advsearch #advsearch-tab-mtype_panel h4:first-of-type');
  });
}
//LOPPU
```

```
// Tietueen niteet välilehdellä tehtävien muokkausten esto. /cgi-bin/koha/catalogue/moredetail.pl
$(document).ready(function() {
  if ( $("body#catalog_moredetail.catalog").length ){
	$("select[name='itemlost']").parent().parent().hide();
	$("select[name='damaged']").parent().parent().hide();
    $("select#exclude_from_local_holds_priority").parent().parent().parent().parent().parent().hide();
	$("textarea[name='itemnotes']").prop("disabled", true);
	$("textarea[name='itemnotes_nonpublic']").prop("disabled", true);
	$("input[type='submit'][value='Päivitä']").hide();
    $("input[type='submit'][value='Update']").hide();
    $("input[type='submit'][value='Uppdatering']").hide();
  }
});
//LOPPU
```

Onko koosteilmoitus-kenttien epäaktivointi tarpeellinen? Koko Koosteilmoitus-sarake on piilotettu [IntranetUserCSS:llä](https://github.com/KohaSuomi/Koha-24.05/wiki/IntranetUserCSS).
```
/// ALKU  ///
//Vain koosteilmoitus-kentät ei aktiiviseksi. lisätty 2.6.
$(document).ready(function(){ 
  if (window.location.pathname == '/cgi-bin/koha/members/memberentry.pl'){
    var digest_checkboxes = $('input[class*=digest]');
    digest_checkboxes.each(function(index){
      var attr_id = $(this).val();
      $(this).before('<input type="hidden" id="digest'+attr_id+'" name="digest" value="'+attr_id+'">');
      var new_checkbox = '<input type="checkbox" name="digest" class="new_digest" disabled="disabled" checked="checked" >';
      $(this).replaceWith(new_checkbox);
    });
  }
});
//LOPPU
```

```
// Käyttökieli-asiakasmääreen siirto asiakkaan identitetti -osioon sivun alkuun
$(document).ready(function () {
  if (window.location.href.indexOf("members/memberentry.pl") > -1) {
    var holdidlabel = $('label[for="' + "patron_attr_6" + '"]');
    var clearbutton = holdidlabel.next().next().next();
    clearbutton.replaceWith( '<button type="button" class="fa fa-fw fa-trash fa-lg" style="color:green; border:none;">' );
    holdidlabel.next().next().next().on('click', function(e){
        holdidlabel.next().val('');
    });
    var li = holdidlabel.parent();
    $( "#identity_lgd" ).next().append(li);
  }
});
///LOPPU///
```

```
// Palautusilmoitus-välilehden piilotus asiakkaan tiedoissa ja lainoissa
$(document).ready(function(){ 
  $("a#return-claims-tab").parent().hide();
});
/// LOPPU ///
```

Mihin tätä asiakasmääreiden piilotusta tarvitaan? Voisiko asiakasmääreet vain poistaa, jos ne eivät ole tarpeellisia?
```
//Asiakkaan äidinkielen ja käyttökielen piilotus muokkaus-näytöltä
$( document ).ready(function() {
  $( '#pat_memberentrygen #memberentry_patron_attributes #patron_attr_3' ).parents( 'li' ).remove();
});

$( document ).ready(function() {
  $( '#pat_memberentrygen #memberentry_patron_attributes #patron_attr_7' ).parents( 'li' ).remove();
});
/// LOPPU ///
```

```
// Muu nimi (other name) -kentän piilottaminen määritellyiltä asiakastyypeiltä:
$(document).ready(function () {
    if ( window.location.pathname == '/cgi-bin/koha/members/memberentry.pl' ) {
        var categories = ["YHTEISO", "KAUKOLAINA", "AUTOM", "EITILASTO", "VIRKAILIJA", "API"];
        if ( ( window.location.search.includes('?op=add') && categories.some(cat => window.location.search.includes(cat)) ) || ( ( window.location.search.includes('?op=edit_form') || window.location.search.includes('?op=duplicate') ) && categories.some(cat => $('.patroncategory')[0].innerHTML.includes(cat)) ) ) {
            // Piilottaa li-elementin, jonka sisällä on label ja input
            $('#othernames').parent().hide();
        }
    }
});
/// LOPPU ///
```