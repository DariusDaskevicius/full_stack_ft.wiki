# OOP II

## Gyvūnų klasės ir metodai

Šiame skyriuje bus nagrinėjama, kaip sukurti paprastas klases, kurios aprašo objektų savybes ir elgseną. Bus parodyta, kaip naudoti konstruktorių ir metodus, kad apibrėžtume gyvūnų elgseną.

```python
class Kate:
    def __init__(self, vardas, spalva):
        self.vardas = vardas
        self.spalva = spalva

    def begti(self):
        print(f"{self.vardas} bėgu!!!")

    def miaukseti(self):
        print(f"{self.vardas} sako MIAU!!!")
```
- **Konstruktorius (`__init__`)** inicijuoja objektą su pradinėmis savybėmis. Tai leidžia automatiškai nustatyti objekto būseną jį sukūrus.
- Metodai `begti()` ir `miaukseti()` aprašo gyvūnų veiksmus, kurie gali būti iškviečiami kiekvienam objektui atskirai. Tai padeda modeliuoti realaus pasaulio elgseną.

## Paveldėjimas (Inheritance)

Šiame skyriuje bus paaiškinta, kaip kurti klases, kurios paveldi savybes ir metodus iš kitų klasių. Paveldėjimas leidžia kurti bendrą funkcionalumą ir jį pritaikyti konkretesnėms klasėms.

```python
class Gyvunas:
    def __init__(self, vardas, spalva):
        self.vardas = vardas
        self.spalva = spalva

    def begti(self):
        print(f"{self.vardas} bėgu!!!")

class Kate(Gyvunas):
    def miaukseti(self):
        print(f"{self.vardas} sako MIAU!!!")
```
- **Kodėl naudinga:** Paveldėjimas leidžia kurti bendrą funkcionalumą tėvinėje klasėje (`Gyvunas`) ir jį pritaikyti paveldėtose klasėse (`Kate`, `Shuo`). Taip sumažėja kodo dubliavimas ir lengviau palaikyti bei plėsti programą.
- `Kate` paveldi metodą `begti()` iš `Gyvunas` ir turi savo metodą `miaukseti()`. Tai suteikia galimybę išplėsti tėvinės klasės funkcionalumą.

## Komponavimas (Composition)

Šiame skyriuje bus aptariama, kaip viena klasė gali naudoti kitą klasę kaip savo komponentą. Tai leidžia kurti lankstesnes struktūras, kurios gali būti lengvai modifikuojamos.

```python
class Stack:
    def __init__(self):
        self.data = []

    def push(self, elem):
        self.data.append(elem)

    def pop(self):
        return self.data.pop()
```
- **Kodėl naudinga:** Komponavimas leidžia kurti lankstesnes ir labiau keičiamas sistemas. Vietoje paveldėjimo galima naudoti kitas klases kaip komponentus, kad būtų lengviau modifikuoti ar atnaujinti atskiras dalis.
- `Stack` klasė naudoja `list` duomenų struktūrą elementų saugojimui. Tai padeda atskirti duomenų saugojimą nuo operacijų logikos.

## Konstruktoriaus Perrašymas

Šiame skyriuje bus paaiškinta, kaip perrašyti tėvinės klasės konstruktorių naudojant `super()`. Tai leidžia praplėsti tėvinės klasės funkcionalumą nepakeičiant esamo kodo.

```python
class Asmuo:
    def __init__(self, vardas, pavarde, gim_metai):
        self.vardas = vardas
        self.pavarde = pavarde
        self.gim_metai = gim_metai

class MokinioTevas(Asmuo):
    def __init__(self, vardas, pavarde, gim_metai, darboviete):
        super().__init__(vardas, pavarde, gim_metai)
        self.darboviete = darboviete
```
- **Kodėl naudinga:** `super()` leidžia pasiekti tėvinės klasės metodus ir išvengti kodo dubliavimo. Tai padeda lengvai pridėti naujas savybes ar logiką nepakeičiant esamos struktūros.
- `MokinioTevas` paveldi `Asmuo` ir prideda naują atributą `darboviete`, o tai leidžia išplėsti tėvinės klasės funkcionalumą.

## Kitų Metodų Perrašymas (Overriding)

Šiame skyriuje bus nagrinėjama, kaip perrašyti paveldėtus metodus, kad pakeistume jų elgseną konkrečiai klasei. Tai leidžia pritaikyti paveldėtą funkcionalumą specifinėms reikmėms.

```python
class Mygtukas:
    def deaktyvuoti(self):
        print("Mygtukas deaktyvuotas")

class RaudonasMygtukas(Mygtukas):
    def deaktyvuoti(self):
        super().deaktyvuoti()
        print("Spalva pasikeitė į rausvą")
```
- **Kodėl naudinga:** Metodų perrašymas leidžia modifikuoti ar papildyti paveldėto metodo elgseną. Tai ypač naudinga, kai norime išlaikyti pradinį funkcionalumą, bet pridėti papildomų veiksmų.
- `RaudonasMygtukas` perrašo `deaktyvuoti()` metodą, pridedant logiką, kuri keičia mygtuko spalvą po deaktyvavimo. `super()` leidžia iškviesti tėvinės klasės metodą prieš pridedant naują funkcionalumą.

---

## Apibendrinimas

- **Paveldėjimas** leidžia kurti bendrą funkcionalumą ir sumažina kodo dubliavimą.
- **Komponavimas** suteikia lankstumo kuriant moduliškas ir lengvai keičiamas sistemas.
- **Konstruktorių ir metodų perrašymas** leidžia išplėsti arba pritaikyti esamą elgseną specifinėms reikmėms.
- Šie OOP principai padeda kurti struktūrizuotą, lengvai palaikomą ir plečiamą kodą.

# Objektų Išsaugojimas į Failą

## Įvadas

Šiame skyriuje bus nagrinėjama, kaip Python kalboje galima išsaugoti objektus į failą ir juos vėliau atkurti. Tai naudinga, kai reikia išsaugoti programos būseną, kad ją būtų galima atkurti po programos uždarymo.

## Objektų Klasė

Pirmiausia sukuriama klasė, kuri apibrėžia objektų struktūrą.

```python
import datetime

class House:
    country = "LT"

    def __init__(self, price, year):
        self.price = price
        self.year = year

    def get_age(self):
        now = datetime.datetime.today()
        current_year = now.year
        return current_year - self.year

    def __str__(self):
        return f"Namas {self.year} pastatymo, kaina - {self.price}, amžius - {self.get_age()}"
```

- **Konstruktorius (`__init__`)** inicijuoja namo kainą ir pastatymo metus.
- **Metodas `get_age()`** apskaičiuoja namo amžių pagal einamuosius metus.
- **`__str__()` metodas** suteikia patogų būdą išspausdinti objekto informaciją.

## Objektų Įkėlimas iš Failo

Naudojamas `pickle` modulis objektų įrašymui ir įkėlimui:

```python
import pickle

try:
    with open("namai.pickle", mode="rb") as f:
        houses_kaupiklis = pickle.load(f)
except FileNotFoundError:
    houses_kaupiklis = []
```

- **Kodėl naudinga:** `pickle` leidžia išsaugoti ir atkurti sudėtingus Python objektus.
- **`try-except` blokas** užtikrina, kad programa nesugrius, jei failas neegzistuoja.
- Jei failas nerandamas, sukuriamas tuščias sąrašas `houses_kaupiklis`.

## Naujo Objekto Pridėjimas

```python
while True:
    print("Namų sąrašas")
    for house in houses_kaupiklis:
        print(house)

    quit_choice = input("įveskite bet kokį simbolį kad išeiti Enter, tęsti įvedimą")
    if quit_choice:
        break

    year = int(input("Įveskite metus "))
    price = int(input("Įveskite kainą "))

    house_instance = House(price, year)
    houses_kaupiklis.append(house_instance)
```

- **Ciklas `while True`** leidžia vartotojui įvesti kelis namų duomenis, kol pasirenka išeiti.
- Naudojama **`input()`** funkcija vartotojo įvesčiai gauti.
- Sukuriamas naujas `House` objektas ir pridedamas prie sąrašo.

## Objektų Išsaugojimas į Failą

```python
with open("namai.pickle", mode="wb") as f:
    pickle.dump(houses_kaupiklis, f)
```

- **`with open()`** užtikrina, kad failas bus tinkamai uždarytas po įrašymo.
- **`pickle.dump()`** išsaugo visą objektų sąrašą į failą binariniu formatu.

## Kodėl tai naudinga?

- Leidžia išsaugoti programos duomenis tarp skirtingų paleidimų.
- Palengvina darbą su dideliais duomenų rinkiniais.
- Užtikrina duomenų integralumą ir paprastą atkūrimą.

## Apibendrinimas

- **`pickle` modulis** naudojamas Python objektų serijalizavimui ir deserializavimui.
- **Failų operacijos** leidžia efektyviai išsaugoti ir atkurti duomenis.
- **Objektų išsaugojimas** padeda kurti patikimesnes programas, kurios gali išlaikyti duomenų būseną.