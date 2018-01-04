## Save a life today

### Ötlet
Az appba regisztrált önkéntes véradókat a felmerülő igény helyszíne alapján az app kiértesíti. A felmerülő igény kezeléséhez az Országos Vérellátó Szolgálattal működne együtt az alkalmazás.

### Megvalósítás
* Activity 1: login page - a bejelentkező adatok mentése shared preferencies-be
* Activity 2 - vagy csak egy kötelező felugró ablak?: vércsoport adatok, testsúly, életkor és nem megadása - a vércsoportot az OVSZ felé is továbbítni kell
* Activity 3: Google Maps, amely megmutatja, hogy a user x km-es körzetében lévő véradó helyeken van-e szükség az ő vércsoportjára
* Activity 4: settings - módosíthatja a korábban megadott adatait, beállíthatja, hogy kéri-e hogy jelezzen neki a szoftver, vagy éppen ne (mert pl. nyaral és nem elérhető)
* Activity 5: statisztika - megadhatja, hogy hol, mikor, mennyi vért adott. A dátum és az alapadatok alapján az app nem fog neki jelezni, ha az előírt időtartam még nem járt le, lásd [LINK](http://www.ovsz.hu/sites/ovsz.hu/files/veradas_dokumentum/veradas_cikk_alt20160705_1.pdf)
* Adatbázis: tárolja a mentett értékeket.
* Background/scheduled task: Google Maps-re adatok megjelenítése, notification kezelése.

### Kockázatok
* Az app alapfeltétele, hogy az OVSZ-szel együtt tudjunk működni. Kapcsolat van, ha ezt az appot választjuk, megkeressük az illetékeseket az OVSZ-nél. Ezzel sajnos némi időt veszítünk.