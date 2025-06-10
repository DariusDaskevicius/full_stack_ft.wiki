# <font face="Comic Sans MS">Knygų Bibliotekos Sistema</font>

## <font face="Comic Sans MS">Užduotis:</font>
<font face="Comic Sans MS">Sukurkite paprastą bibliotekos valdymo sistemą</font>

## <font face="Comic Sans MS">Reikalavimai:</font>
* <font face="Comic Sans MS">Sukurti dvi klases: **Book** ir **Library**.</font>
* <font face="Comic Sans MS">Naudoti **datetime** modulį knygų paskolos laikotarpiams valdyti.</font>
* <font face="Comic Sans MS">Naudoti ***args** ir **kwargs** knygų filtravimui.</font>
* <font face="Comic Sans MS">Naudoti **try-except** klaidų valdymui.</font>

---

## <font face="Comic Sans MS">Žingsniai:</font>

### <font face="Comic Sans MS">ŽINGSNIS 1: Sukurkite klasę **Book**</font>
* <font face="Comic Sans MS">**Laukai:**</font>
    * <font face="Comic Sans MS">`title` (pavadinimas)</font>
    * <font face="Comic Sans MS">`author` (autorius)</font>
    * <font face="Comic Sans MS">`year` (išleidimo metai)</font>
    * <font face="Comic Sans MS">`available` (ar knyga prieinama) – pagal nutylėjimą `True`</font>
* <font face="Comic Sans MS">**Metodai:**</font>
    * <font face="Comic Sans MS">`__str__` – grąžina informaciją apie knygą gražiu formatu.</font>
    * <font face="Comic Sans MS">`is_classic()` – grąžina `True`, jei knyga išleista daugiau nei prieš 50 metų.</font>

---

### <font face="Comic Sans MS">ŽINGSNIS 2: Sukurkite klasę **Library**</font>
* <font face="Comic Sans MS">**Laukai:**</font>
    * <font face="Comic Sans MS">`books` (sąrašas, kuriame saugomos knygos)</font>
* <font face="Comic Sans MS">**Metodai:**</font>
    * <font face="Comic Sans MS">`add_book(book)` – prideda naują **Book** objektą į biblioteką.</font>
    * <font face="Comic Sans MS">`display_books()` – atvaizduoja visas knygas bibliotekoje.</font>
    * <font face="Comic Sans MS">`borrow_book(title)` – leidžia pasiskolinti knygą, jei ji prieinama.</font>
        * <font face="Comic Sans MS">Naudoti **try-except**, kad suvaldytumėte klaidas (pvz., jei knygos nėra).</font>
    * <font face="Comic Sans MS">`return_book(title)` – leidžia grąžinti knygą.</font>
    * <font face="Comic Sans MS">`filter_books(*args, **kwargs)` – leidžia filtruoti knygas pagal autorių, metus ar pavadinimą.</font>
        * <font face="Comic Sans MS">Pvz.: `filter_books(author="Jonas")` arba `filter_books(year=2000)`</font>

---

### <font face="Comic Sans MS">ŽINGSNIS 3: Naudokite **datetime** paskolos valdymui</font>
* <font face="Comic Sans MS">Kai vartotojas pasiskolina knygą, įrašykite paskolos datą.</font>
* <font face="Comic Sans MS">Pridėkite metodą `due_date()`, kuris grąžins datą, kada knyga turi būti grąžinta (pvz., po 14 dienų).</font>

---

### <font face="Comic Sans MS">ŽINGSNIS 4: Sukurkite sąveiką su vartotoju</font>
* <font face="Comic Sans MS">Naudokite **while** ciklą, kad vartotojas galėtų:</font>
    * <font face="Comic Sans MS">Pridėti naują knygą į biblioteką.</font>
    * <font face="Comic Sans MS">Peržiūrėti visą bibliotekos knygų sąrašą.</font>
    * <font face="Comic Sans MS">Pasiskolinti knygą.</font>
    * <font face="Comic Sans MS">Grąžinti knygą.</font>
    * <font face="Comic Sans MS">Filtruoti knygas pagal autorių, metus ar pavadinimą.</font>
    * <font face="Comic Sans MS">Išeiti iš programos.</font>
