**Humán erőforrások**

Termékgazda feladatai:
- Követelmények összegyűjtése és dokumentálása
- Funkcionális specifikációk kidolgozása
- Felhasználói felület tervezése és jóváhagyása
- Végleges terv kidolgozása a fejlesztők számára
- Rendszeres ellenőrzés és visszajelzés a fejlesztők felé

Tervezők/Fejlesztők/Tesztelők feladatai (4 fő):
- Játékmechanika tervezése és implementálása
- Grafikai elemek tervezése és implementálása
- Hang- és zenei elemek kezelése
- Játékmenet tesztelése, hibák azonosítása és javítása
- Felhasználói visszajelzések elemzése és beépítése a játékba
- Dokumentáció készítése

**Hardver erőforrások**  
4 közepes teljesítményű számítógép a fejlesztők részére, amelyek megfelelőek az IntelliJ IDEA használatához és a fejlesztési feladatok elvégzéséhez.

**Üzemeltetés**  
Az üzemeltetést nem kell biztositani, mivel a játék lokálisan működtethető.

**Karbantartás**  
Az esetleges hibajavításokon kívül más karbantartási feladatokra nincs szükség.

**Megvalósítás időtartama**  
Összesen 180 emberóra szükséges a projekthez. Ezt a feladatokra lebontva részletezhetjük:
- Termékgazda: 5 óra
- Tervező/fejlesztő/tesztelők (4 fő): 45 óra/fő
- Összesen: 5 óra + (45 óra/fő * 4 fő) = 180 óra

**Költségek**  
A pontos költség kiszámításához részletes költségtervet kellene kidolgozni a projektre.  
Ha például egy óra munka díja 5000 forint lenne:  
180 óra * 5000 forint/óra = 900 000 forint  (ez a költség csak az emberi erőforrásokat foglalja magában)

# Nem funkcionális követelmények
- **Teljesítmény**: A játék megfelelően futtatható legyen különböző hardverkonfigurációkon. A válaszidők legyenek minél alacsonyabbak.
- **Használhatóság**: A játék menüje legyen intuitív, a felhasználó képes legyen a beállításokat egyszerűen elérni és változtatni azokat. A gombok legyenek jól elhelyezettek és könnyen érthetőek.
- **Megbízhatóság**: A játéknak megbízhatónak kell lennie. Nem szabad, hogy váratlan hibák programösszeomlások jelentkezzenek.
- **Skálázhatóság**: A játék képes legyen különböző képernyőméretekhez és felbontásokhoz alkalmazkodni úgy, hogy az ne rontson a játék élményen.
- **Teljesítménytényezők**: A játék ne terhelje a felhasználó rendszerét indokolatlan mértékben. A memória és CPU felhasználás legyen optimalizált.
- **Stílus**: A játék megjelenése legyen a felhasználó számára vonzó esztétikus. A játék ne alkalmazzon kontrasztos erősen és gyorsan villódzó effekteket ezzel óva az erre érzékeny felhasználókat.
- **Karbantarthatóság**: A kódnak követnie kell az objektumorientált paradigmákat és legyen könnyen olvasható.
- **Bővíthetőség**: A kód felépítésének lehetővé kell tennie a későbbi funkciók egyszerű hozzáadását és megvalósítását.

# Fejlesztői Környezet
**Programnyelvek és Verziószámok**
- Java 11
- JavaScript (ES6)

**Fejlesztői Eszközök és Környezet Beállítása**
- IntelliJ IDEA
- Git verziókövetés
- GitLab projektvezető oldal

# Specifikációk és Követelmények
**Játékmechanika Specifikációja**
- Játékter leírása és mérete
- Játékkezdés és menürendszer
- Játékosok és szörnyek viselkedése
- Játék körök és vége

**Grafikai és Hang Elemek Követelményei**
- Grafikai elemek tervezése és implementálása
- Hang- és zenei elemek kezelése

# Tesztelés
**Tesztesetek Leírása és Végrehajtása**
- Az összes funkcionalitás alapos tesztelése (folyamatban...)
- Hibák azonosítása és dokumentálása
- Hibák Azonosítása és Javítása
- Hibajavítási folyamat leírása
- Hibák kategorizálása és prioritizálása