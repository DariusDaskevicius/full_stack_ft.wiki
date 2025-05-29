<html><head></head><body>
<h2>Tikslas</h2>
<p>Susipažinti su dviem svarbiomis Python duomenų struktūromis – <code inline="">set</code> ir <code inline="">dict</code>, jų sintakse, naudojimu bei praktiniais pavyzdžiais.</p>
<hr>
<h2><code inline="">set</code> – rinkinys</h2>
<h3>Kas yra <code inline="">set</code>?</h3>
<p><code inline="">set</code> – tai unikalių, nesikartojančių reikšmių rinkinys. Naudojamas, kai svarbu turėti tik skirtingas reikšmes ir greitai patikrinti, ar kažkas egzistuoja.</p>
<pre><code class="language-python">vaisiai = {"obuolys", "bananas", "kriaušė"}
print(vaisiai)  # {'obuolys', 'bananas', 'kriaušė'}
</code></pre>
<blockquote>
<p>Pastaba: <code inline="">set</code> elementų tvarka nėra garantuota!</p>
</blockquote>
<h3><code inline="">set</code> savybės:</h3>
<ul>
<li>
<p>Elementai unikalūs (nesikartoja)</p>
</li>
<li>
<p>Neindeksuojami</p>
</li>
<li>
<p>Keičiamo dydžio</p>
</li>
</ul>
<h3>Veiksmai su <code inline="">set</code>:</h3>
<pre><code class="language-python">vaisiai = {"obuolys", "bananas", "kriaušė"}

vaisiai.add("vyšnia")
vaisiai.remove("bananas")
print("obuolys" in vaisiai)  # True

kiti = {"vyšnia", "apelsinas"}

print(vaisiai.union(kiti))         # sujungia
print(vaisiai.intersection(kiti))  # sankirta
print(vaisiai.difference(kiti))    # skirtumas
</code></pre>
<hr>
<h2><code inline="">dict</code> – žodynas</h2>
<h3>Kas yra <code inline="">dict</code>?</h3>
<p><code inline="">dict</code> – tai duomenų struktūra, kurioje reikšmės (values) susiejamos su raktais (keys). Dažnai naudojama saugoti informacijai apie objektus.</p>
<pre><code class="language-python">asmuo = {
    "vardas": "Jonas",
    "amžius": 25,
    "miestas": "Vilnius"
}
</code></pre>
<h3><code inline="">dict</code> savybės:</h3>
<ul>
<li>
<p>Rakto reikšmės poros (<code inline="">key: value</code>)</p>
</li>
<li>
<p>Raktai turi būti unikalūs</p>
</li>
<li>
<p>Galima greitai pasiekti reikšmę pagal raktą</p>
</li>
</ul>
<h3>Veiksmai su <code inline="">dict</code>:</h3>
<pre><code class="language-python">asmuo = {
    "vardas": "Jonas",
    "amžius": 25
}

print(asmuo["vardas"])  # Jonas

asmuo["amžius"] = 26
asmuo["miestas"] = "Kaunas"

for raktas, reikšmė in asmuo.items():
    print(raktas, "-&gt;", reikšmė)

asmuo.pop("miestas")
</code></pre>
<hr>
<h2>Praktiniai pavyzdžiai</h2>
<h3>1. Patikrinti, ar žodyne yra reikšmė</h3>
<pre><code class="language-python">if "vardas" in asmuo:
    print("Raktas egzistuoja!")
</code></pre>
<h3>2. Iš sąrašo padaryti <code inline="">set</code>, kad pašalintume pasikartojimus:</h3>
<pre><code class="language-python">skaiciai = [1, 2, 2, 3, 4, 4, 5]
unikalūs = set(skaiciai)
print(unikalūs)  # {1, 2, 3, 4, 5}
</code></pre>
<hr>
<h2>Užduotys</h2>
<h3>Užduotis 1:</h3>
<p>Sukurk <code inline="">set</code> su skaičiais nuo 1 iki 5. Tada pridėk 3 ir 6. Kiek skaičių yra rinkinyje?</p>
<h3>Užduotis 2:</h3>
<p>Sukurk <code inline="">dict</code>, kuriame būtų informacija apie automobilį: markė, modelis, metai. Išvesk visus raktus ir reikšmes.</p>
<h3>Užduotis 3:</h3>
<p>Iš sąrašo žodžių <code inline="">["obuolys", "bananas", "obuolys", "vyšnia"]</code> sukurk rinkinį. Kiek skirtingų vaisių yra?</p>
<h3>Užduotis 4:</h3>
<p>Sukurk <code inline="">dict</code> su studentų vardais ir jų pažymiais. Rask vidurkį.</p>
<hr>
<h2>Apibendrinimas</h2>

Duomenų struktūra | Aprašymas | Kada naudoti?
-- | -- | --
set | Unikalių reikšmių rinkinys | Kai reikia pašalinti dublikatus, greitai tikrinti narystę
dict | Raktas → reikšmė poros | Kai reikia saugoti susietą informaciją

</body></html>