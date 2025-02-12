# Darbas su SQLite ir Python

## Įvadas

SQLite yra lengvas, integruotas duomenų bazių valdymo mechanizmas, kuris dažnai naudojamas Python projektams. SQLite privalumas yra tas, kad jis nereikalauja atskiro serverio – visa duomenų bazė saugoma viename faile. Šiame dokumente aptariama, kaip Python pagalba prisijungti prie SQLite duomenų bazių, vykdyti SQL užklausas bei atlikti duomenų įterpimo, atnaujinimo ir trynimo operacijas.

---

## Prisijungimas prie Duomenų Bazės

Prisijungimui prie SQLite duomenų bazės naudojamas `sqlite3` modulis.

```python
import sqlite3

# Sukuriamas ryšys su duomenų baze
conn = sqlite3.connect("asmenys.db")

# Sukuriamas kursorius užklausų vykdymui
c = conn.cursor()
```

- **`connect()`** funkcija atidaro arba sukuria nurodytą duomenų bazę.
- **Kursorius (`cursor()`)** leidžia vykdyti SQL užklausas.

### Papildomi pavyzdžiai

```python
# Prisijungimas prie naujos duomenų bazės "mokykla.db"
conn = sqlite3.connect("mokykla.db")
c = conn.cursor()

# Sukuriama nauja lentelė
c.execute('''CREATE TABLE IF NOT EXISTS studentai (
                vardas TEXT,
                pavarde TEXT,
                klase INTEGER)''')

conn.commit()
conn.close()
```

```python
# Automatinis prisijungimas naudojant with
with sqlite3.connect("biblioteka.db") as conn:
    c = conn.cursor()
    c.execute('''CREATE TABLE IF NOT EXISTS knygos (
                    pavadinimas TEXT,
                    autorius TEXT,
                    metai INTEGER)''')
```

---

## SQL Užklausų Vykdymas

### Duomenų Skaitymas (SELECT)

```python
query = "SELECT ROWID, * FROM asmenys;"
res = c.execute(query)

# Rezultatų nuskaitymas
fetch_res = c.fetchall()
for row in fetch_res:
    print(*row)
```

#### Papildomi pavyzdžiai

```python
# Atrenkami tik studentai iš 10 klasės
query = "SELECT vardas, pavarde FROM studentai WHERE klase = 10;"

with sqlite3.connect("mokykla.db") as conn:
    c = conn.cursor()
    for row in c.execute(query):
        print(row)
```

```python
# Gauti visus knygų pavadinimus
with sqlite3.connect("biblioteka.db") as conn:
    c = conn.cursor()
    for row in c.execute("SELECT pavadinimas FROM knygos"):
        print(row[0])
```

### Duomenų Įterpimas (INSERT)

```python
query = "INSERT INTO asmenys VALUES('Jonas', 'Jonaitis', 1990, 1500);"
with conn:
    c.execute(query)
```

#### Papildomi pavyzdžiai

```python
# Dinaminis duomenų įterpimas
vardas = "Tomas"
pavarde = "Tomaitis"
klase = 11

query = "INSERT INTO studentai (vardas, pavarde, klase) VALUES (?, ?, ?)"

with sqlite3.connect("mokykla.db") as conn:
    c = conn.cursor()
    c.execute(query, (vardas, pavarde, klase))
```

```python
# Knygos įrašymas
with sqlite3.connect("biblioteka.db") as conn:
    c = conn.cursor()
    c.execute("INSERT INTO knygos VALUES (?, ?, ?)", ("1984", "George Orwell", 1949))
```

### Duomenų Atnaujinimas (UPDATE)

```python
rowid = int(input("Įveskite redaguojamo asmens id: "))
atlyginimas = float(input("Įveskite naują atlyginimą: "))
query = f"UPDATE asmenys SET atlyginimas={atlyginimas} WHERE ROWID={rowid}"

with conn:
    c.execute(query)
```

#### Papildomi pavyzdžiai

```python
# Atnaujinamas studento klasės lygis
with sqlite3.connect("mokykla.db") as conn:
    c = conn.cursor()
    c.execute("UPDATE studentai SET klase = 12 WHERE vardas = 'Tomas'")
```

```python
# Atnaujinamas knygos pavadinimas
with sqlite3.connect("biblioteka.db") as conn:
    c = conn.cursor()
    c.execute("UPDATE knygos SET pavadinimas = 'Gyvulių ūkis' WHERE pavadinimas = '1984'")
```

### Duomenų Ištrynimas (DELETE)

```python
rowid = int(input("Įveskite trinamo asmens id: "))
query = f"DELETE FROM asmenys WHERE ROWID={rowid}"

with conn:
    c.execute(query)
```

#### Papildomi pavyzdžiai

```python
# Ištrinamas studentas pagal vardą
with sqlite3.connect("mokykla.db") as conn:
    c = conn.cursor()
    c.execute("DELETE FROM studentai WHERE vardas = 'Tomas'")
```

```python
# Knygos ištrynimas pagal pavadinimą
with sqlite3.connect("biblioteka.db") as conn:
    c = conn.cursor()
    c.execute("DELETE FROM knygos WHERE pavadinimas = 'Gyvulių ūkis'")
```

---

## Lentelės Sukūrimas

```python
query = """
CREATE TABLE IF NOT EXISTS asmenys (
    vardas TEXT,
    pavarde TEXT,
    gimetai INTEGER,
    atlyginimas FLOAT
);
"""

with conn:
    c.execute(query)
```

#### Papildomas pavyzdys

```python
# Sukuriama lentelė mokytojams
with sqlite3.connect("mokykla.db") as conn:
    c = conn.cursor()
    c.execute('''
        CREATE TABLE IF NOT EXISTS mokytojai (
            vardas TEXT,
            pavarde TEXT,
            dalykas TEXT
        )
    ''')
```

---

## Naudojimosi Praktikos

1. **Naudoti `with conn:`** – automatiškai valdo transakcijas ir užtikrina saugų duomenų įrašymą.
2. **Naudoti parametrizuotas užklausas** duomenų saugumui užtikrinti:

```python
query = "INSERT INTO asmenys (vardas, pavarde, gimetai, atlyginimas) VALUES (?, ?, ?, ?)"
with conn:
    c.execute(query, ("Tomas", "Tomaitis", 1995, 1800))
```

3. **Uždaryti ryšį:**

```python
conn.close()
```

---

## Apibendrinimas

- Python `sqlite3` modulis leidžia lengvai dirbti su SQLite duomenų bazėmis.
- Galima vykdyti pagrindines SQL užklausas – `SELECT`, `INSERT`, `UPDATE`, `DELETE`.
- Naudojant `with` bloką užtikrinamas duomenų saugumas ir išvengiama klaidų transakcijų metu.
- Geros praktikos padeda užtikrinti kodų saugumą ir efektyvumą.

