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

![bomberman.png](uploads/409e2736086df6b8fb8b0f2f3723fe9c/bomberman.png)

# Osztálydiagram

![osztalydiagram.png](uploads/9e7f8321142f36c22d47d36f66bc5e90/osztalydiagram.png)

# Felhasználói felület terv

## Főmenü

![mainmenu](uploads/c3d00f0023ec887dd119cd00f5bf8959/mainmenu.jpg)

## Pálya szerkesztő

![mapeditor](uploads/3206e7e8fb035561c2c36202b7d3eeee/mapeditor.jpg)

## Játékosszám kiválasztása

![playerselection.jpg](uploads/857e4be64588f7fde91514cd92cee424/playerselection.jpg)

## Pálya kiválasztása

![mapselection.jpg](uploads/fc851cc0ddbb13155c3f2b9a5aa7553e/mapselection.jpg)

## Pálya

![gamespace.jpg](uploads/93a66f15f9290ce584585847d2bc3e35/gamespace.jpg)

## Pause menü

![pausemenu.jpg](uploads/b09472445c5980902ebc9a3311456142/pausemenu.jpg)

## Karakterek

### Player 1

![astronaut](uploads/1ad1e021b251e9514449fecc7fb561e1/astronaut.png)

### Player 2

![astronaut2](uploads/e07bbcad3aa0ec9ff34b5e0e4111cd98/astronaut2.png)

### Idle animáció

![astronaut](uploads/3bd4158132c924a9f20ed8203ccc7e37/astronaut.gif)

## Grafika

![mockup.png](uploads/3257d7f1aaa1166b92c7197ca74fcb42/mockup.png)