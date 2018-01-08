I admit I'm behind schedule with this, here are some notes copied over from #architecture until someone formats it:

* [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html)
I removed some of the points from below, which were covered in the style-guide. Maybe it would be helpful to have an etract of the important rules.

Not covered:
* Limit member scope.
* Logging

* Use: Reformat code, Auto-indent lines and Rearrange code before commit
* Naming conventions: I haven't found any good guideline, yet, [here is something to read](https://stackoverflow.com/questions/12870537/android-naming-convention)
* No lint warnings in commits!
* No hardcoded values! (Introduce constants/resources.)

* Ha lehet, akkor én preferálom a pure függvényeket. Azaz utility függvények legyenek static-ok és adjuk át nekik paraméterként, ami kell nekik. Kivéve, ha a függvény egyértelműen az adott objektumon operál, akkor persze nem kell erőltetni a static-ot. (ezek előbb-utóbb úgyis utility classokban lesznek)
* al-csomagok: csoportosítsuk a class-okat értelemszerűen (lásd package-private láthatóság)

# Further references

* [AOSP Java Code Style for Contributors](https://source.android.com/setup/code-style) <-- only reference, we use the Google Java Style Guide referred above
