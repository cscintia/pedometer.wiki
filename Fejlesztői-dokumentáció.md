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
Ad on board a Raspberry Pi-hoz, amely a 40 pines GPIO porthoz van csatlakoztatva. Része egy 8x8-as RGB LED-mátrix, egy 5-gombos joystick, valamint a következő szenzorok találhatóak rajta:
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


