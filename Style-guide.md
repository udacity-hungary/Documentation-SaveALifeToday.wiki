I admit I'm behind schedule with this, here are some notes copied over from #architecture until someone formats it:

* Valami Android Style Guide (Java) van, ugye? Kellene egy link...
* XML-ben nyomkodjuk a sorrend és tabolás gombokat nagy erővel.
* 4 space :-)
* Értelmes neveket adjunk.
* Nem akarok lint warningokat látni.
* A member láthatóságokat vegyük minimumra (ha elég package private, akkor ne legyen public).
* Ha lehet, akkor én preferálom a pure függvényeket. Azaz utility függvények legyenek static-ok és adjuk át nekik paraméterként, ami kell nekik. Kivéve, ha a függvény egyértelműen az adott objektumon operál, akkor persze nem kell erőltetni a static-ot. (ezek előbb-utóbb úgyis utility classokban lesznek)

* minSdkVersion 16
* domain: hu.intellicode.savealifetoday
* al-csomagok: csoportosítsuk a class-okat értelemszerűen (lásd package-private láthatóság)