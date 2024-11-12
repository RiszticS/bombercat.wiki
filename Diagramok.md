# Felhasználói történetek

<details>
<summary>Mozgás</summary>

AS A: Játékos\
I WANT TO: Lépni a játékban\
SO THAT: Hatékonyabb és sikeresebb leszek a játékban

|  |  |  |
|--|--|--|
| 1 | GIVEN | Játék elkezdődik |
|  | WHEN | Billentyűzetet lenyomom x irányba |
|  | THEN | Elindul a karakterem a megadott irányba |
| 2 | GIVEN | Billentyűzetet lenyomom x irányba |
|  | WHEN | Szörnnyel egy mezőre lépek |
|  | THEN | Meghal a karakterem, vesztettem |
| 3 | GIVEN | Ellenfél bombáját tartalmazó bomba közelében vagyok |
|  | WHEN | A bomba felrobban |
|  | THEN | Meghal a karakterem, vége a játéknak |

</details>

<details>
<summary>Bomba lerakása</summary>

AS A: Játékos\
I WANT TO: Bombát lerakni\
SO THAT: Közelebb kerülök a nyeréshez

|  |  |  |
|--|--|--|
| 1 | GIVEN | Bombát szeretnék lerakni |
|  | WHEN | Van még bombám |
|  | THEN | Le tudom rakni a bombát |
| 2 | GIVEN | Bombát szeretnék lerakni |
|  | WHEN | Több bombám is van |
|  | THEN | Egyszerre több bombát rakok le, ezzel nagyobb hatótávolságig nyúlik el a robbanás |
| 3 | GIVEN | Bombát szeretnék lerakni |
|  | WHEN | Elfogytak a bombáim |
|  | THEN | Nem rakok le bombát |
| 4 | GIVEN | Robbantható blokk mellett állok |
|  | WHEN | Lerakok egy bombát |
|  | THEN | Felrobban(nak) a blokk(ok) |
| 5 | GIVEN | Nem robbantható blokk mellett állok |
|  | WHEN | Lerakok egy bombát |
|  | THEN | Kihat a tűz x irányba |
| 6 | GIVEN | Játékos közelében állok |
|  | WHEN | Lerakok egy bombát és a játékos a hatótávolságon belül marad |
|  | THEN | A játékos felrobban |
| 7 | GIVEN | Szörny közelében állok |
|  | WHEN | Lerakok egy bombát és a szörny a hatótávolságon belül marad |
|  | THEN | A szörny felrobban |

</details>

<details>
<summary>Bónuszok</summary>

AS A: Játékos\
I WANT TO: Felvenni egy bónuszt\
SO THAT: Segít a nyerésben, vagy hátráltat

|  |  |  |
|--|--|--|
| 1 | GIVEN | Bónuszt tartalamzó mezőre lépek/ azon haladok át |
|  | WHEN | Hátráltató bónusz van a mezőn |
|  | THEN | Egy ideig hátráltatásban lesz részem |
| 2 | GIVEN | Bónuszt tartalamzó mezőre lépek/ azon haladok át |
|  | WHEN | Haladó bónusz van a mezőn |
|  | THEN | Megkapom a bónuszt, felhasználódik a képessége |

</details>

<details>
<summary>Játék elindítása</summary>

AS A: Játékos\
I WANT TO: Elindítani a játékot\
SO THAT: Játszani tudok

|  |  |  |
|--|--|--|
| 1 | GIVEN | Rányomok a Start gombra |
|  | WHEN | Kiválasztom a játékos számot és a pályát |
|  | THEN | Betöltődik a játék a megfelelő mennyiségű játékossal |
| 2 | GIVEN | Játékos számot akarok kiválasztani |

</details>

<details>
<summary>Pálya szerkesztő</summary>

AS A: Játékos\
I WANT TO: Pályát szerkeszteni\
SO THAT: Saját pályán tudok játszani, ezzel izgalmasabbá téve a játékélményt

|  |  |  |
|--|--|--|
| 1 | GIVEN | Rányomok a pályaszerkesztőre |
|  | WHEN | Az üres pályát feltöltöm pályaelemekkel és lementem a pályát |
|  | THEN | Létrejön az új, általam kreált pálya |
| 2 | GIVEN | Rányomok a robbantható pályaelemre |
|  | WHEN | Kiválasztok egy üres mezőt |
|  | THEN | Lerakja a pályaelemet az általam választott mezőre |
| 3 | GIVEN | Kiválasztom a szörny elemet |
|  | WHEN | Rákattintok egy üres mezőre |
|  | THEN | A játék elfogadja és léterhozza a szörnyet az általam választott mezőn |
| 4 | GIVEN | Bónusz elemre kattintok |
|  | WHEN | Kiválasztok egy üres mezőt |
|  | THEN | Lerakja a bónuszt az általam választott mezőre |
| 5 | GIVEN | Pályaszerkesztő módban vagyok |
|  | WHEN | "Save" gombra kattintva |
|  | THEN | A pálya mentésre kerül |

</details>

<details>
<summary>Kilépés</summary>

AS A: Játékos\
I WANT TO: Kilépni a játékból\
SO THAT: Ki tudok lépni a játékból

|  |  |  |
|--|--|--|
| 1 | GIVEN | Főmenüben vagyok |
|  | WHEN | Az "Exit" gombra kattintok |
|  | THEN | Megjelenik egy megerősítő, kilépés dialógus ablak |
| 2 | GIVEN | Kilépés dialógus ablak aktív |
|  | WHEN | Megerősítő gombra kattintok |
|  | THEN | A játékablak bezárul |

</details>

# Használati eset diagram

![bomberman.png](https://github.com/RiszticS/bombercat/blob/30b08f78935701ac63d1fa7e4c8cfeabca6239f4/readme/bomberman.png)

# Osztálydiagram

![osztalydiagram.png](https://github.com/RiszticS/bombercat/blob/30b08f78935701ac63d1fa7e4c8cfeabca6239f4/readme/osztalydiagram.png)

# Felhasználói felület terv

## Főmenü

![mainmenu](https://github.com/RiszticS/bombercat/blob/30b08f78935701ac63d1fa7e4c8cfeabca6239f4/readme/mainmenu.jpg)

## Pálya szerkesztő

![mapeditor](https://github.com/RiszticS/bombercat/blob/30b08f78935701ac63d1fa7e4c8cfeabca6239f4/readme/mapeditor.jpg)

## Játékosszám kiválasztása

![playerselection.jpg](https://github.com/RiszticS/bombercat/blob/30b08f78935701ac63d1fa7e4c8cfeabca6239f4/readme/playerselection.jpg)

## Pálya kiválasztása

![mapselection.jpg](uploads/fc851cc0ddbb13155c3f2b9a5aa7553e/mapselection.jpg)

## Pálya

![gamespace.jpg](https://github.com/RiszticS/bombercat/blob/30b08f78935701ac63d1fa7e4c8cfeabca6239f4/readme/gamespace.jpg)

## Pause menü

![pausemenu.jpg](https://github.com/RiszticS/bombercat/blob/30b08f78935701ac63d1fa7e4c8cfeabca6239f4/readme/pausemenu.jpg)

## Karakterek

### Player 1

![astronaut](https://github.com/RiszticS/bombercat/blob/30b08f78935701ac63d1fa7e4c8cfeabca6239f4/readme/astronaut.png)

### Player 2

![astronaut2](https://github.com/RiszticS/bombercat/blob/30b08f78935701ac63d1fa7e4c8cfeabca6239f4/readme/astronaut2.png)

### Idle animáció

![astronaut](https://github.com/RiszticS/bombercat/blob/30b08f78935701ac63d1fa7e4c8cfeabca6239f4/readme/astronaut.gif)

## Grafika

![mockup.png](https://github.com/RiszticS/bombercat/blob/30b08f78935701ac63d1fa7e4c8cfeabca6239f4/readme/mockup.png)