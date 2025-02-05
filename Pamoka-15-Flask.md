# Flask pagrindai: HTML turinio generavimas

## Kas yra Flask?

**Flask** – tai Python pagrindu sukurtas žiniatinklio (web) aplikacijų karkasas. Jis leidžia greitai ir efektyviai kurti web svetaines bei API. Flask palaiko HTML turinio generavimą tiesiogiai Python kode.

---

## Pirmosios Flask aplikacijos struktūra

```python
from flask import Flask

app = Flask(__name__)
```
- **`from flask import Flask`** – importuojame Flask biblioteką.
- **`app = Flask(__name__)`** – sukuriame Flask aplikacijos instanciją.

---

## Maršrutizavimas (Routing)

Flask naudoja **@app.route()** dekoratorių, kuris nurodo, kokia funkcija turi būti vykdoma pasiekus konkretų URL adresą.

### 1. Pagrindinis puslapis

```python
@app.route("/")
def home():
    return "<h1>Homepage</h1><p>Hello World!!!</p><p>This is my first Flask App!!!</p>" \
           "<p><a href='/verslas'>pereiti į verslo skyrių</a></p>" \
           "<p><a href='/verslas/nekilnojamas-turtas'>pereiti į verslo skyrių nt poskyrį</a></p>"
```
- **`@app.route("/")`** – nurodo, kad funkcija `home()` bus vykdoma apsilankius pagrindiniame puslapyje.
- HTML struktūroje naudojami `<h1>`, `<p>`, ir `<a>` tagai:
  - `<h1>` – antraštė.
  - `<p>` – paragrafas.
  - `<a href='URL'>` – nuoroda („linkas“).

### 📰 2. Verslo skyrius

```python
@app.route("/verslas")
def verslas():
    return "<h1>Verslo skyrius</h1><p>Verslo naujienos</p>" \
           "<p><a href='/verslas/nekilnojamas-turtas'>pereiti į verslo skyrių nt poskyrį</a></p>" \
           "<p><a href='/'>grįžti pradinį</a></p>"
```
- **`@app.route("/verslas")`** – maršrutas, skirtas verslo skyriui.
- Yra dvi nuorodos:
  - Į NT poskyrį.
  - Grįžimas į pagrindinį puslapį.

### 🏢 3. Nekilnojamo turto (NT) poskyris

```python
@app.route("/verslas/nekilnojamas-turtas")
def verslas_nt():
    return "<h1>Verslo skyrius</h1><h2>NT poskyris</h2>" \
           "<p><a href='/verslas'>grįžti į verslo skyrių</a></p>" \
           "<p><a href='/'>grįžti į pradinį</a></p>"
```
- **`@app.route("/verslas/nekilnojamas-turtas")`** – apibrėžia NT poskyrio maršrutą.
- Naudojamas `<h2>` tagas antrinei antraštei.

---

## Darbas su šablonais (Templates)

Flask leidžia naudoti HTML šablonus su **`render_template`** funkcija, kuri automatiškai įkelia failus iš `templates` aplanko.

### 1. Pagrindinio puslapio šablonas

```python
from flask import Flask, render_template

app = Flask(__name__)

@app.route("/")
def home():
    return render_template("index.html")
```
- **`render_template("index.html")`** – įkeliamas HTML failas `index.html`.

### 2. Dinaminis duomenų perdavimas į šablonus

```python
@app.route("/vardusarasas")
def names_list():
    names = ["Adomas", "Antanas", "Valdas", "Jonas"]
    return render_template("vardai.html", names_for_template=names)
```
- Duomenys (vardų sąrašas) perduodami šablonui `vardai.html` su kintamuoju `names_for_template`.

---

## Darbas su formomis (Forms)

Flask leidžia apdoroti formas naudojant `GET` ir `POST` metodus.

### 1. GET metodas (paieška)

```python
from flask import Flask, render_template, request

app = Flask(__name__)

@app.route("/")
def home():
    search_text = request.args.get('paieskoslaukelis')
    return render_template("forma_get.html")
```
- **`request.args.get()`** – gauna duomenis iš formos, kai naudojamas `GET` metodas.

### 2. POST metodas (prisijungimas)

```python
@app.route("/login", methods=['POST', 'GET'])
def login_user():
    if request.method == "GET":
        return render_template("forma_post.html")
    elif request.method == "POST":
        form_text = request.form.get("loginlaukelis")
        return render_template("login_result.html", user_login=form_text)
```
- **`request.form.get()`** – naudojamas duomenų gavimui iš formos, kai naudojamas `POST` metodas.
- Atsižvelgiant į metodą (`GET` ar `POST`), rodomas skirtingas šablonas.

---

## Aplikacijos paleidimas

```python
if __name__ == "__main__":
    app.run()
```
- Paleidžia Flask serverį, kuris bus pasiekiamas per **http://127.0.0.1:5000/**.

---

## Apibendrinimas

- **`@app.route()`** – maršrutų apibrėžimas.
- **`render_template()`** – HTML šablonų įkėlimas.
- **`request.args` / `request.form`** – duomenų gavimas iš formų.
- Flask suteikia galimybę kurti dinamiškas, interaktyvias web aplikacijas naudojant Python.

