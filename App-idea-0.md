## Lottó app

### Ötlet
A lottószelvényt lefényképezzük, felismerjük a rajta lévő számokat, érvényességi időt, stb, ezt elmentjük egy adatbázisba (lokál), majd a sorsolás után összenézzük a kihúzott számokat az eltárolt értékekkel, és küldünk egy értesítést, hogy nyert-e a szelvény.

### Megvalósítás
* Activity 1: az érvényes szelvényeink listája, esetleg figyelmeztetéssel hogy hamarosan le fog járni.
* Activity 2: új szelvény hozzáadása; fénykép, karakterfelismerés (egyáltalán ismerjük fel, hogy szelvényt fotóztunk), a felismert értékek (számok, érvényességi idő) mutatása szerkesztési lehetőséggel (ha hibás a felismerés, akkor meg lehessen adni kézzel az adatokat).
* Activity 3: beállítások (gondolom lehet dolgokat állítgatni)
* Adatbázis: tárolja a mentett értékeket.
* Background/scheduled task: húzások után pollozza a kihúzott számokat és elkészíti a notificationt.

### Kockázatok
* Nincs tapasztalatom a Vision Library-vel, bár állítólag könnyű, tehát valaki(k) esetleg meg is tanulhatná(k).
* Azt hiszem a Play Store-ba nem lehet feltölteni szerencsejátékokat, bár ez az App nem konkrétan szerencsejáték (nem mi szervezzük a játékot), csak a nyomonkövetésére szolgál.
* A kihúzott számok listája jól olvasható formátumban letölthető a szerencsejatek.hu-ról. Nem lenne jó, ha kitiltanák onnan az alkalmazást, bár elvileg elég heti egyszer letölteni, és akár egy külön szerverre is menthetnénk a számokat (tényleg heti egyszer) és a mi szerverünket pollozhatná az app. Mindenesetre ez is egy kockázat, hogy hogyan szerezzük meg a számokat.
* Az appot a külföldi kollégák nem nagyon fogják tudni tesztelni magyar lottó híján. Persze lehet bele tenni Eurojackpot supportot is (feltéve, hogy annak minden országban ugyanolyan a nyomtatott formátuma), viszont azt nem tudom, hogy Eurojackpont számok vannak-e a szerencsejatek.hu-n, tehát lehet keresni kell más forrást.