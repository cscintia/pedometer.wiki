# Felhasználói dokumentáció

A Pedometer program indításához a következő parancsot szükséges kiadni a program könyvtárából:

`python main.py`

A program minden egyes indítása után bekéri a felhasználó testtömegét kg-ban, ami 1 és 99 kg között lehet, alapértelmezetten 70 kg-ot feltételez a program, ezért ezt az állapotot egy villogó 70-es szám jelzi a hardveren található kijelzőn. A hardveren található joystick segítségével tudja a felhasználó a testtömeget módosítani, lefelé mozgatással csökkenteni, felfelé mozgatással növelni lehet. Módosítás után a módosításnak megfelelő érték fog villogni a kijelzőn. Miután sikeresen kiválasztásra került a testtömeg, át kell lépni a következő állapotba, ami a joystick egyenes benyomásával lehetséges.

Ezután a program bekéri az elkövetkezendő sporttevékenység jellegét, ami lehet sétálás, kocogás vagy futás. Alapértelmezetten a sétálást feltételez a program, emiatt egy villogó W betűt látható a hardveren található kijelzőn. A hardveren található joystick fel- illetve le mozgatásával lehet a három érték (W, mint walking, J, mint jogging és R, mint running) között mozogni. A sporttevékenység elkezdésekor be kell nyomni a joystickot egyenesen a mérések elkezdéséhez.

Amikor tart egy sporttevékenység, akkor ezt a kijelzőn egy villogó piros pont jelzi. Ekkor a hardvert a testhez csatolva kell végeznünk a sporttevékenységet. Majd a sportolás végeztével újra meg kell nyomni a joystickot egyenesen az aktuális tevékenység lezárásához.
Ekkor újra olyan állapotba kerülünk, ahol megadhatjuk a következő tevékenység jellegét, és elindíthatunk egy következő sporttevékenységet.

 