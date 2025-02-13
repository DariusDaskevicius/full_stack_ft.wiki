# Mokyklos duomenų valdymo sistema

## Tikslas
Sukurti mokyklos duomenų valdymo sistemą naudojant Python objektinį programavimą, SQLite duomenų bazę, funkcijas, iteratorius, dekoratorius ir klaidų valdymą.

---

## 1. Sistemos Funkcionalumas
Sukurti Python programą, kuri galėtų atlikti šiuos veiksmus:
- Pridėti naujus mokinius į duomenų bazę
- Pridėti naujus mokytojus
- Priskirti mokinius į klases
- Atvaizduoti visus mokinius ir jų informaciją
- Ieškoti mokinių pagal vardą/pavardę
- Atnaujinti mokinio informaciją (pvz., pakeisti klasę)
- Pašalinti mokinį iš sistemos
- Tvarkyti mokinių sąrašus naudojant iteratorius
- Naudoti dekoratorių funkcijoms registruoti
- Naudoti try-except bloką klaidų valdymui

---

## 2. Struktūra

### Klasės

#### `Asmuo` (tėvinė klasė)
**Atributai:**
- `vardas`
- `pavarde`

#### `Mokinys` (paveldi `Asmuo`)
**Papildomi atributai:**
- `klase`
- `vidurkis`

#### `Mokytojas` (paveldi `Asmuo`)
**Papildomi atributai:**
- `dalykas`

---

## 3. Realizacija

### 1. SQLite duomenų bazė
- Sukurti dvi lenteles: `mokiniai` ir `mokytojai`.
- Naudoti `sqlite3`, kad būtų galima atlikti `INSERT`, `SELECT`, `UPDATE`, `DELETE` užklausas.

### 2. Iteratorius mokinių sąrašui
- Sukurti iteratoriaus klasę, kuri leis eiti per mokinių sąrašą po vieną.

### 3. Dekoratorius funkcijoms registruoti
- Sukurti dekoratorių, kuris prieš iškviesdamas bet kurią duomenų bazės funkciją išspausdina "Vykdoma operacija...".

### 4. Try-except klaidų valdymas
- Užtikrinti, kad programa necrash'intų, jei vartotojas įveda blogus duomenis (pvz., ne skaičių, kai tikimasi skaičiaus).

---

## 4. Užduoties Etapai

Turite atlikti šiuos žingsnius:

1. Sukurti SQLite duomenų bazę su dviem lentelėmis (`mokiniai`, `mokytojai`).
2. Sukurti `Asmuo`, `Mokinys`, `Mokytojas` klases su atitinkamais atributais.
3. Parašyti funkcijas mokinių/mokytojų įterpimui, atnaujinimui, trynimui ir paieškai naudojant SQLite.
4. Sukurti iteratoriaus klasę, kuri leis peržiūrėti visus mokinius po vieną.
5. Sukurti dekoratorių, kuris prideda log' ą prieš kiekvieną DB operaciją.
6. Pridėti try-except bloką, kad būtų išvengta programos kritimų dėl blogos įvesties.
7. Testuoti programą su keliais įvesties scenarijais.
