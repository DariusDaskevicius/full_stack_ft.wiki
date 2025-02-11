# Pažangios Python Funkcijos

## Funkcijos kaip Pirmos Klasės Objektai

### Įvadas

Python kalboje funkcijos laikomos pirmos klasės objektais. Tai reiškia, kad jas galima perduoti kaip argumentus kitoms funkcijoms, grąžinti iš funkcijų ir priskirti kintamiesiems.

### Pavyzdys: Funkcijos perdavimas kaip argumentas

```python
def apversti_teksta(tekstas):
    return tekstas[::-1]

def apversti_sakini(tekstas):
    return " ".join(tekstas.split()[::-1])

print(apversti_teksta("ABC"))
print(apversti_sakini("Labas Pasauli Dabar!!!"))

def i_didziasias(tekstas, funkcija=None):
    if funkcija:
        tekstas = funkcija(tekstas)
    return tekstas.upper()

print(i_didziasias("abc", funkcija=apversti_teksta))
print(i_didziasias("Labas Pasauli Dabar!!!", funkcija=apversti_sakini))
```

### Nauda

- Padidina kodo lankstumą ir pakartotinį naudojimą.
- Leidžia kurti aukštesnio lygio funkcijas ir taikyti funkcines programavimo paradigmas.

---

## Dekoratoriai

### Įvadas

Dekoratoriai yra funkcijos, kurios modifikuoja kitų funkcijų elgseną nekeičiant jų kodo. Jie taikomi naudojant `@dekoratoriaus_pavadinimas` sintaksę.

### Pavyzdys: Paprastas Dekoratorius

```python
def registratorius(funkcija):
    def apvalkalas(argumentas):
        rezultatas = funkcija(argumentas)
        if rezultatas % 2 == 0:
            print(f"{rezultatas} yra lyginis")
        else:
            print(f"{rezultatas} yra nelyginis")
        return rezultatas
    return apvalkalas

@registratorius
def kvadratu(skaicius):
    return skaicius ** 2

print(kvadratu(8))
```

### Nauda

- Prideda funkcionalumo esamam kodui švariu būdu.
- Skatina pakartotinai naudojamų kodo struktūrų kūrimą.

---

## Iteratoriai

### Įvadas

Iteratorius yra objektas, leidžiantis pereiti per visus kolekcijos elementus naudojant metodus `__iter__()` ir `__next__()`.

### Pavyzdys: Vartotojo Apibrėžtas Iteratorius

```python
class Darbuotojas:
    def __init__(self, vardas, pavarde, pareigos):
        self.vardas = vardas
        self.pavarde = pavarde
        self.pareigos = pareigos

    def __iter__(self):
        return iter([self.vardas, self.pavarde, self.pareigos])

darbuotojas = Darbuotojas("Jonas", "Jonaitis", "Programuotojas")
for savybe in darbuotojas:
    print(savybe)
```

### Nauda

- Efektyvus atminties naudojimas dirbant su dideliais duomenų rinkiniais.
- Leidžia kurti individualiai pritaikytą iteravimo logiką.

---

## Generatoriai

### Įvadas

Generatoriai yra specialus iteratorių tipas, kuriamas naudojant funkcijas su `yield` arba generatorių išraiškas. Jie generuoja reikšmes dinamiškai, nenaudodami daug atminties.

### Pavyzdys: Generatorinė Funkcija

```python
def skaiciuok_iki(max_reiksme):
    skaicius = 0
    while skaicius < max_reiksme:
        yield skaicius
        skaicius += 1

for numeris in skaiciuok_iki(5):
    print(numeris)
```

### Nauda

- Sutaupo atminties lyginant su įprastais sąrašais.
- Tinka dirbant su dideliais duomenų srautais.

---

## Apibendrinimas

- **Funkcijos kaip pirmos klasės objektai** leidžia kurti lankstų ir pakartotinai naudojamą kodą.
- **Dekoratoriai** prideda naują funkcionalumą nekeičiant pradinio kodo.
- **Iteratoriai** suteikia galimybę kurti individualizuotus iteravimo metodus.
- **Generatoriai** leidžia efektyviai tvarkyti duomenis ir taupyti atmintį.

Šios funkcijos padeda Python kalbai būti galinga ir lanksčia programuojant sudėtingas užduotis.

