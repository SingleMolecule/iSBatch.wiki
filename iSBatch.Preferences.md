# iSBAtch
---

List of stored definitions following IJ.Prefs.

Example of usage:


```
#This will set a preference
import ij.Prefs;
Prefs.set("AnyNameForPreference", Preference valuel);
Prefs.set("isbatch.input.directory",path);
```
```
#This will return a preference value or a default key in case it is not existant.
import ij.Prefs;
Prefs.get("AnyNameForPreference", defaultValue);
Prefs.get("isbatch.input.directory", System.getProperty("user.home" );
```

---

Avaliable preferences
```
    isbatch.lastSelectet.DBdir: Store the last database path used.
    Default value: $Home/database"
```
