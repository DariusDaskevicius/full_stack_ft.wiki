# Žodynai Python kalboje

## Žodyno sukūrimas ir duomenų pasiekimas

### Žodynai („dict“) Python kalboje:

* Žodynai yra duomenų struktūros, kuriose duomenys saugomi poromis raktas: reikšmė.
* Kiekvieno elemento reikšmė pasiekiama per unikalų raktą.
* Raktai dažniausiai būna string tipo, tačiau reikšmės gali būti bet kokio tipo.
* Python žodynai gali būti suderinami su JSON formatu, tačiau jie nėra tas pats, kas JSON, bet gali būti konvertuojami į JSON.

**Pavyzdys:**

* Kodu yra sukuriamas žodynas person_info, kuris saugo informaciją apie asmenį. Jame pateikiama:
  * Vardas: Albert,
  * Pavardė: Einstein,
  * Kalbos: [German, Latin, Italian, English],
  * Profesija: Professor Berlyno universitete.

```
# žodyno su duomenimis sukūrimas
person_info = {
    "name": "Albert",
    "surname": "Einstein",
    "languages": ["German", "Latin", "Italian", "English"],
    "occupation": {"role": "Professor",
                   "workplace": "Uni of Berlin"
                   }
}

print(person_info)
print(type(person_info))
```

### Reikšmių pasiekimas pagal raktus

Įvairių reikšmių pasiekimas per raktus, pvz., vardas pasiekiamas per raktą `"name"`, pavardė per `"surname"`, profesija per `"occupation"`, o kalbos išrenkamos pagal indeksą sąraše.

```
res = person_info["name"]
print(res)   # Albert

print(person_info["surname"])  # Einstein

print(person_info["languages"])  # ['German', 'Latin', 'Italian', 'English']
print(person_info["languages"][1])  # Latin
print(person_info["languages"][2])  # Italian

print(person_info["occupation"])   # {'role': 'Professor', 'workplace': 'Uni of Berlin'}
print(person_info["occupation"]["role"])   # Professor
print(person_info["occupation"]["workplace"])   # Uni of Berlin
```

### Iteracija per žodyną

Kaip naudojamas `for` ciklas iteruoti per žodyną `person_info`, kad būtų atspausdinti visi raktai ir jų reikšmės.
```
# dict for cikle
for key, value in person_info.items():
    print(key, value)
```
### Klaida

Paskutiniame kodo fragmente bandoma pasiekti raktą `"spouse"`, kurio nėra žodyne, todėl įvyksta klaida.

```
# CRASH, kai raktas neegzistuoja
print(person_info["spouse"])
```

## Žodyno užpildymas duomenimis

Pradžioje sukuriamas tuščias žodynas `auto`, kuris vėliau pildomas duomenimis apie automobilį. Naujų raktų-reikšmių porų pridėjimas ir esamų reikšmių keitimas.

```
# pradedam nuo tuščio
auto = {}
print(auto)

# pildom duomenimis
auto["make"] = "Audi"
print(auto)  # {'make': 'Audi'}

auto["make"] = "BMW"
print(auto)  # {'make': 'BMW'}

auto["model"] = "x5"
print(auto)  # {'make': 'BMW', 'model': 'x5'}

auto["colors"] = ["red", "white", "black"]
print(auto)  # {'make': 'BMW', 'model': 'x5', 'colors': ['red', 'white', 'black']}
```

## Žodynų sujungimas naudojant .update()

Toliau žodynas papildomas kitų žodynų informacija, naudojant `.update()` metodą.

```
# keletos žodynų sujungimas
bonus_info = {"engine": 2, "interior": "leather"}
auto.update(bonus_info)
print(auto)  # {'make': 'BMW', 'model': 'x5', 'colors': ['red', 'white', 'black'], 'engine': 2, 'interior': 'leather'}

auto.update({"year": 2000, "eco2000": True})
print(auto)  # {'make': 'BMW', 'model': 'x5', 'colors': ['red', 'white', 'black'], 'engine': 2, 'interior': 'leather', 'year': 2000, 'eco2000': True}
```

## Duomenų pašalinimas ir reikšmių keitimas

Pašalinamos nereikalingos poros ir keičiamos reikšmės, įskaitant reikšmių sąrašų keitimą.

```
# duomenų keitimas žodyne
del auto["eco2000"]
print(auto)

auto.pop("interior")
print(auto)

# raktų pervadinimas per reikšmės perkėlimą į naują raktą
auto["gas_engine"] = auto.pop("engine")
print(auto)

auto["year"] = 2001
print(auto)

auto["year"] += 10
print(auto)

auto["colors"].append("yellow")
print(auto)
```