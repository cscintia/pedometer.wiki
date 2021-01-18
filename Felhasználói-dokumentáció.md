# Felhasználói dokumentáció

A Pedometer program indításához a következő parancsot szükséges kiadni a program könyvtárából:

`python3 main.py`

A program minden egyes indítása után bekéri a felhasználó testtömegét kg-ban, ami 1 és 99 kg között lehet, alapértelmezetten 70 kg-ot feltételez a program, ezért ezt az állapotot egy villogó 70-es szám jelzi a hardveren található kijelzőn. A hardveren található joystick segítségével tudja a felhasználó a testtömeget módosítani, lefelé mozgatással csökkenteni, felfelé mozgatással növelni lehet. Módosítás után a módosításnak megfelelő érték fog villogni a kijelzőn. Miután sikeresen kiválasztásra került a testtömeg, át kell lépni a következő állapotba, ami a joystick egyenes benyomásával lehetséges.

Ezután a program bekéri az elkövetkezendő sporttevékenység jellegét, ami lehet sétálás, kocogás vagy futás. Alapértelmezetten a sétálást feltételez a program, emiatt egy villogó W betűt látható a hardveren található kijelzőn. A hardveren található joystick fel- illetve le mozgatásával lehet a három érték (W, mint walking, J, mint jogging és R, mint running) között mozogni. A sporttevékenység elkezdésekor be kell nyomni a joystickot egyenesen a mérések elkezdéséhez.

Amikor tart egy sporttevékenység, akkor ezt a kijelzőn egy villogó piros pont jelzi. Ekkor a hardvert a testhez csatolva kell végeznünk a sporttevékenységet. Majd a sportolás végeztével újra meg kell nyomni a joystickot egyenesen az aktuális tevékenység lezárásához.
Ekkor újra olyan állapotba kerülünk, ahol megadhatjuk a következő tevékenység jellegét, és elindíthatunk egy következő sporttevékenységet.

A program által a sporttevékenységekről gyűjtött és számolt adatokat egy webböngészőben megnyitott weboldalon keresztül lehet lekérdezni.
A weboldal a következő címen érhető el a hardveren található operációs rendszerről:

[http://localhost/index.php](http://localhost/index.php)

A weboldalon a betöltés után két gomb látható. A Legutolsó aktivitás gombra kattintva a legutolsó sporttevékenység adatait kérdezhetjük le. Az Összes aktivitás gombra kattintva pedig a program által eddig összes rögzített sporttevékenység adatait. A gombokra kattintás után az adatok egy táblázatban jelennek meg. A táblázat tartalmazza a tevékenység azonosítóját (ID), a lépésszámot és a kalóriamennyiséget.