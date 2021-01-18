# A rendszer komponensei
## Hardver
1. Raspberry Pi 4 Model B miniszámítógép
    - Processzor: Broadcom BCM2711, négymagos Cortex-A72 (ARM v8) 64-bit SoC @ 1.5GHz
    - RAM: 2GB LPDDR4-3200 SDRAM
    - 2.4 GHz és 5.0 GHz IEEE 802.11ac wireless, Bluetooth 5.0, BLE, Gigabit Ethernet
    - USB portok: 2 db USB 3.0, 2 db USB 2.0
    - Micro SD foglalat
    - Raspberry Pi standard 40 pines GPIO port
    - HDMI csatlakozó
    - 5V tápfeszültség USB-C csatlakozón keresztül (minimum 3A)


2. Raspberry Pi Sense Hat:
Add-on board a Raspberry Pi-hoz, amely a 40 pines GPIO porthoz van csatlakoztatva. Része egy 8x8-as RGB LED-mátrix, egy 5-gombos joystick, valamint a következő szenzorok találhatóak rajta:
    - giroszkóp
    - gyorsulásmérő
    - magnetométer
    - hőmérő
    - nyomásmérő
    - páratartalom-mérő

## Szoftver
### Operációs rendszer
Raspbian: Linux disztribúció, mely az microSD-kártyán található meg.

Kernel: 5.4.83
### Szükséges programok
Az operációs rendszer telepítésén felül szükséges telepíteni a következőket:
 - Python 3 és a következő modulok: (sense-hat, mysql.connector, scipy, numpy)
 - Apache2 webszerver (php és mysql modul)
 - PHP parancsértelmező (mysql modul)
 - mariaDB (mySQL-fork) adatbázisszerver
 - phpmyadmin: az adatbázis adminisztrálásához

# Pedometer program
## Felhasznált programozási nyelv
Python 3, PHP, SQL

## Forráskód dokumentáció
Az MVC (Model-View-Controller) architektúrát követve a program három részből áll:
- Controller: Python program valósítja meg, ami gyűjti az adatokat.
- Model: A mariaDB adatbázis valósítja meg.
- View: A PHP weboldal valósítja meg.

### Adatbázis
Az adatbázis szerkezetét a program futtatása előtt kell létrehozni a create_database_pedometer.sql  szkript lefuttatásával például a phpmyadminon keresztül. A szkript létrehozza a pedometer nevű adatbázist, valamint a WalkingSession táblát, amely a következő attribútumokat tartalmazza:
- id: a Session azonosítója, az adatbázis inkrementálja az értékét
- Type: a session típusa. Háromféle értéke lehet: W mint walking, J mint jogging és R mint running.
- Mean: a mért gyorsulási értékek átlaga.
- StartTime: a session kezdeti ideje. Típusa DATATIME.
- StopTime: a session végideje. Típusa DATATIME.
- Duration: a session időtartama, a StartTime és StopTime között eltelt idő másodpercben megadva.
- CountofSteps: a session időtartama alatt megtett lépésszám.
- MET (Metabolic Equivalent of Task): metabolikus ekvivalens
- Weight: felhasználó testtömege
- Calories: a session alatt elégetett kalóriamennyiség (kcal).

### Controller
A fent ismertett adatbázisban található WalkingSession táblának megfelelően létezik egy WalkingSession osztály, annyival kiegészítve, hogy a WalkingSession osztálynak vannak még SamplePoints, minPeakHeight és peaks tagjai, amelyek csak a program számításai során hasznosulnak, a felhasználók számára értékeik nem relevánsak. A SamplePoints egy olyan lista, ami a SamplePoint osztály példányait tárolja, a peaks egy olyan lista, amely a csúcsok indexeit tárolja, a minPeakHeight az a minimális magasság, amitől valamit csúcsnak tekintünk.
A SamplePoint osztály tárolja az akcelerométertől mintavételenként lekért adatokat, így az x koordinátán történt gyorsulásvektor értékét szorozva 9,8-cal, az y koordinátán történt gyorsulásvektor értékét szorozva 9,8-cal és az z koordinátán történt gyorsulásvektor értékét szorozva 9,8-cal. A mag az elmozdulásvektor hossza. A magnoG az elmozdulásvektor hossza - gravitáció.

A show_digit és a show_number globális függvények azt a célt szolgálják, hogy két számjegyű számjegy is megjelenhessen a LED-mátrix kijelzőn. Ezeknek a függvények a működéséhez szükséges továbbá az alábbi globális változók:
OFFSET_LEFT, OFFSET_TOP, NUMS

A program inicializációs részében inicializálja a Sense HAT-et, alaphelyzetbe állítja a kijelzőt, létrehozza az üres sessions listát, ami a sessionöket fogja tárolni, valamint létrehoz és elindít három különböző szálat (thread), amelyek a program egyes állapotaiban a kijelzőt fogják vezérelni, úgy, hogy a főprogram zavartalanul tudjon futni tovább. Végül pedig létrehozza az adatbázis kapcsolatot arra a célra, hogy később adatokat tudjon beszúrni az adatbázisba.

Az inicializációs rész után a főprogram végtelen ciklus része következik, amiben a szükséges inputokat kéri be a program a felhasználótól, valamint gyűjti be az adatokat a gyorsulásmérőtől. A végtelen cikluson belül a működést egy három állapotú állapotgép határozza meg. 

Induláskor az állapotgép a 0-ás állapotból indul. Ez az állapot arra szolgál, hogy a program bekérje a felhasználó testtömegét, aminek a default értéke a 70. Emiatt indulás után a 70-es szám villog a kijelzőn. Ebben az állapotban a program figyeli a joystickot, és a mozgatásnak megfelelően növeli illetve csökkenti az értéket 1 és 99 között. A Joystick egyenes benyomása esetén átlép az állapotgép a következő állapotba. 

Az 1-es állapotban történik meg az elkövetkezendő session típusának a bekérése. Alapértelmezett a W típus, emiatt ez a karakter villog a kijelzőn. Ebben az állapotban is figyeli a program a joystick állapotát és így állítható át a session J illetve R típusúra. A Joystick egyenes benyomása esetén létrehozza a program az új sessiont, beállítja a session típusát, a testtömeget és a MET-et, elmenti az indítási időt, majd átlép az állapotgép a következő állapotba. 

A 2-es állapotban folyamatban van az aktuális session (ezt egy villogó piros pont jelzi a kijelzőn), ami azt jelenti, hogy folyamatosan lekérdezi a program a gyorsulásmérő adatait és menti el SamplePoint példányokba. Ha ebben az állapotban nyomja be a felhasználó egyenesen a joysticket, akkor az aktuális session véget ér. Itt hajtódnak végre a kalória kiszámításához szükséges számítások és itt kerülnek feltöltésre az adatok az adatbázisba. Miután ezek a feladatok végrehajtódtak újra az 1-es állapotba kerülünk, ahol a felhasználó megadhatja újra következő elindítani kívánt session típusát.
#### A lépések számolásának módja a gyorsulásértékekből
Az x, y, z gyorsulásvektorokból egy skaláris értéket kapunk a vektor hosszának kiszámításával. Ez az érték a mag. A magok átlagának kiszámítása (mean) után a mag értékéből kivonjuk a meant (magNoG), ezzel kiküszöbölve pl. a gravitáció hatását. A kapott értékek közül a legmagasabbakat kiválasztva a csúcsokat kapjuk (peaks lista). Ennek a listának a hosszát véve megkapjuk a lépések számát.   

A számítás módjának forrása:

[Counting Steps using Raspberry Pi Sense HAT](https://www.mathworks.com/help/supportpkg/raspberrypi/ref/counting-steps-using-raspberry-pi-sensehat.html)

#### A kalória számolásának módja a lépések számából, az eltelt időből és a testtömegből

Az 1 MET = 1 kcal / (kg*h) képletnek megfelelően a kalóriák számát úgy számolja a program, hogy az aktuális sessionhöz tartozó met értékét megszorozza a felhasználó által megadott testtömeggel valamint a session hosszával órában.

A számítás módjának forrása:

[Metabolic equivalent of task](https://en.wikipedia.org/wiki/Metabolic_equivalent_of_task)

### PHP Weboldal
Az adatbázisba feltöltött adatokat egy PHP weboldalon lehet megjeleníteni. A PHP oldalon két gomb található: a Legutolsó aktivitás és az Összes aktivitás. Előbbire kattintva a legutóbbi session alapján jelenik meg egy táblázat, ami a session ID-t, a lépésszámot és a kalóriamennyiséget tartalmazza. Utóbbi gombra kattintva az összes korábbi aktivitás megjelenik a fent említett oszlopokkal.