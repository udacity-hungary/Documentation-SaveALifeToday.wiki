We selected which idea to implement, so as promised I'm moving that description here and removing the rest of the ideas.

Please don't write new ideas any more! We'll decide if we want to translate stuff.

Note: the removed pages are not _completely_ lost, I created an [archive branch](https://github.com/udacity-hungary/Dummy-Repository/tree/archive) and copied over the text [here](https://github.com/udacity-hungary/Dummy-Repository/blob/archive/archive/app_ideas.md).

## Save a life today

### Ötlet
Az appba regisztrált önkéntes véradókat a felmerülő igény helyszíne alapján az app kiértesíti. A felmerülő igény kezeléséhez az Országos Vérellátó Szolgálattal működne együtt az alkalmazás.

### Megvalósítás
* Activity 1 - vagy swipeolható popup-ok?: bemutatjuk hogyan kell használni az appot (add meg az adataidat >> az app megnézi szükség van-e rád >> ha kapsz értesítőt, lehetőség szerint menj el vért adni) 
* Activity 2 - vagy csak egy kötelező felugró ablak?: vércsoport adatok, testsúly, életkor és nem megadása
* Activity 3: Google Maps, amely megmutatja, hogy a user x km-es körzetében lévő véradó helyeken van-e szükség az ő vércsoportjára - az adatok az OVSZ-től jönnének
* Activity 4: settings - módosíthatja a korábban megadott adatait, beállíthatja, hogy kéri-e hogy jelezzen neki a szoftver, vagy éppen ne (mert pl. nyaral és nem elérhető)
* Activity 5: statisztika - megadhatja, hogy hol, mikor, mennyi vért adott. A dátum és az alapadatok alapján az app nem fog neki jelezni, ha az előírt időtartam még nem járt le, lásd [LINK](http://www.ovsz.hu/sites/ovsz.hu/files/veradas_dokumentum/veradas_cikk_alt20160705_1.pdf)
* Adatbázis: tárolja a mentett értékeket.
* Background/scheduled task: Google Maps-re adatok megjelenítése, notification kezelése.

### Kockázatok
* Az app alapfeltétele, hogy az OVSZ-szel együtt tudjunk működni. Kapcsolat van, ha ezt az appot választjuk, megkeressük az illetékeseket az OVSZ-nél. Ezzel sajnos némi időt veszítünk.

### UPDATE (09.01.2018)
* We had a meeting with the National Blood Service. They are open for the cooperation and provide us the needed date from their database. Our concept is accepted form their side (09.01.2018)

## Resources

* [Similar apps](Similar-apps)