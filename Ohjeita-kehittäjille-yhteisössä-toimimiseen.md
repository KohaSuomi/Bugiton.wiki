# Yhteisöön raportoiminen

Kannattaa aluksi tutustua yhteisön yksityiskohtaisempiin [ohjeisiin](https://wiki.koha-community.org/wiki/Bug_Reporting_Guidelines) bugien raportoinnista. Lyhyesti:

* Etusivulta New->Koha
* Valitse mitä osaa Kohasta ja mitä versiota bugi koskee
* Kirjoita bugille mahdollisimman kuvaava otsikko sekä kuvaus. Muista tarvittaessa kirjoittaa myös testikuvaus. 

h3. Patchien tuominen Bugzillasta manuaalisesti

Yhteisön Wikissä on hyvät [ohjeet](https://wiki.koha-community.org/wiki/Sign_off_on_patches#Method_3:_.22Manually.22) patchien manuaaliseen tuomiseen. Vaiheita on käytännössä kaksi:

1. Hae patchi Bugzillasta
<pre>
wget -O <name_of_patch_file> http://bugs.koha-community.org/bugzilla3/attachment.cgi?id=[attachment_number]
</pre>

jossa: 
* name_of_patch_file -> vapaavalintainen nimi lataamallesi tiedostolle 
* attachment_number -> bugiin liitetyn patchin id (klikkaa auki bugissa olevan patchin ja kopioi linkki)

2. Liitä sitten tallentamasi patchi uuteen kehityshaaraan. 

<pre>
git checkout -b qa_bug_xxxx
git am -3 -i -u <name_of_patch_file>
</pre>

Kannattaa kuitenkin huomioida, että tämä tapa on aika aikaavievä varsinkin, jos bugissa on useampi patchi.

# Git bz

Kannattaa harkita git bz työkalun käyttöönottoa (ohjeet asennukseen ja käyttöön [täällä](https://wiki.koha-community.org/wiki/Git_bz_configuration)). Se tekee patchien lataamisesta Bugzillasta huomattavasti helpompaa. Samalla työkalulla voi myös viedä patcheja Bugzillaan.

# Patchien vieminen Bugzillaan manuaalisesti

Luo ensin patchi: 

<pre>
git format-patch <commitin hash>
</pre>

Jos olet sign-offaamassa patchia, käytä -s vipua:

<pre>
git format-patch -s <commitin hash>
</pre>

HUOM! Commitin hashin tulee olla viemääsi committia seuraavan commitin hash. Esimerkiksi, olet viemässä yhteisöön bugia 31326:

* Bug 31326: Koha::Biblio->get_components_query fetches too many component parts
* Bug 30499: Move the include for catalogue-search-box.inc in circ-search.inc to correct keyboard shortcuts

Tällöin valitsetkin hashin bugista 30499.

Yksinkertaisemmin patchin voi luoda HEAD:in avulla:

<pre>
git format-patch HEAD^1
</pre>
TAI
<pre>
git format-patch HEAD~1
</pre>

Bugzillassa:
* klikkaa "Add an attachment"
* liitä patchi
* kopioi patchin otsikko "Description" tekstikenttään
* valitse "patch" 
* kopioi patchin kuvaus "Comment" tekstikenttään
* *HUOM!* Muista merkitä bugin assigneeksi itsesi ja vaihda bugin tilaksi "Needs Signoff"

# Checklist ennen bugin viemistä yhteisöön

* Jos muutat metodeja/funktioita, muista testata että testit toimivat ja muuta niitä tarvittaessa. Jos kirjoitat uuden metodin/funktion, tee sille oma testi. Tarkemmat ohjeet [täällä](https://wiki.koha-community.org/wiki/Unit_Tests)
  * *HUOM!* Jos muutat esimerkiksi C4::Circulation.pm moduulia, ei välttämättä riitä että teet muutokset testiin Circulation.t. Aja terminaalissa `prove t/db_dependent/Circulation/*`, jolloin kaikki C4::Circulationiin liittyvät testit tarkistetaan. 
  * *HUOM!* Aja testit mieluummin yhteisön testikantaan, jossa ei ole paljoa dataa. Jo Siilin testikanta on liian iso esimerkiksi Circulation.t testeille.
* Kirjoita mahdollisimman kattava ja yksityiskohtainen testikuvaus.   
* Lisää patchin kuvauksen loppuun "Sponsored-by: Koha-Suomi Oy"
* Yhteisön [qa-test-tools](https://wiki.koha-community.org/wiki/QA_Test_Tools) on hyvä apuväline omien patchien testaamiseen ennen yhteisöön vientiä.
* Varmista koodisi oikea muotoilu perl-tidylla.