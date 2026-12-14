# Algoritmii de optimizare 2D

In documentul asta sunt descrisi algoritmii din aplicatie: ideea, pasii, cate un exemplu mic si ce are bun sau rau fiecare.

## 0. Partea comuna

Toti cei 4 algoritmi merg dupa aceeasi schema (codul comun e in `cutting/algorithms/base.py`):

1. Piesele cu cantitate mai mare de 1 se desfac in piese separate (o piesa cu cantitatea 3 devine `P1_0`, `P1_1`, `P1_2`).
2. Piesele se sorteaza descrescator, dupa inaltime la NFDH si FFDH, respectiv dupa arie la Guillotine si MaxRects.
3. Fiecare piesa se incearca pe placile deja incepute. NFDH se uita doar la ultima, ceilalti la toate, in ordine.
4. Daca nu incape nicaieri, se ia o placa noua din stoc, de primul tip din lista care mai are bucati si pe care incape piesa.
5. Daca nu exista nicio placa potrivita, piesa este trecuta in lista `unplaced`.

Ce difera de la un algoritm la altul este criteriul de sortare si modul in care se aseaza piesa pe o placa.

### Stocul de placi

Se pot introduce mai multe tipuri de placi deodata, fiecare cu dimensiunile, cantitatea si costul ei. De exemplu, un rest de PAL de 1200x800 (1 bucata) si placi intregi de 2800x2070 (nelimitat). Cantitatea 0 sau necompletata inseamna nelimitat.

Placile se iau in ordinea din lista, deci daca resturile sunt puse primele, se consuma primele. Daca o piesa e prea mare pentru primul tip, se trece la urmatorul pe care incape. O placa se scoate din stoc doar cand se pune o piesa pe ea, asa ca nu apar placi goale. Utilizarea si costul se calculeaza pentru fiecare placa in parte, pentru ca pot avea marimi si preturi diferite.

### Butonul "Pas cu pas"

Exista atat la rezultat, cat si la comparatie. Arata intai ordinea pieselor dupa sortare, apoi la fiecare pas unde ajunge piesa (placa, pozitia, daca e rotita) si cand se deschide o placa noua.

Pasii se refac din rezultat (`cutting/steps.py`). Algoritmii adauga piesele in ordinea in care le aseaza, asa ca nu a trebuit modificati. Fiecare placa se deseneaza o singura data cu matplotlib (SVG), iar pagina doar ascunde piesele care nu au fost puse inca. Se poate naviga si cu sagetile de pe tastatura. Functioneaza pana la 300 de piese.

## 1. NFDH (Next Fit Decreasing Height)

Este cel mai simplu algoritm de tip raft. Piesele se pun pe rafturi orizontale, unul sub altul, si se tine cont doar de un singur raft, cel curent.

Pasii:

1. Se sorteaza piesele descrescator dupa inaltime.
2. Se creeaza primul raft la y = 0.
3. Daca piesa incape pe latime pe raftul curent, se pune acolo.
4. Daca nu, se face un raft nou sub el.
5. Daca nu mai e loc nici pentru un raft nou, se trece la o placa noua. Piesele mai mari decat orice placa ajung in `unplaced`.

Exemplu: placa 100x100, piese 60x40, 50x40 si 30x40.

```
Raft 1 (y=0,  h=40):  [60x40]
Raft 2 (y=40, h=40):  [50x40] [30x40]
```

Utilizarea este 56%.

Avantajul este ca e foarte usor de implementat si rapid, O(n log n) din cauza sortarii. Dezavantajul este ca nu se mai intoarce la rafturile de dinainte, deci ramane mult spatiu nefolosit in dreapta lor.

## 2. FFDH (First Fit Decreasing Height)

Seamana cu NFDH, doar ca pentru fiecare piesa se cauta pe toate rafturile existente, iar piesa se pune pe primul unde are loc. Daca nu incape pe niciunul se face raft nou, iar daca placa e plina se ia alta.

Acelasi exemplu:

```
Raft 1 (y=0,  h=40):  [60x40] [30x40]
Raft 2 (y=40, h=40):  [50x40]
```

Aici se vede diferenta: piesa de 30x40 se intoarce pe primul raft, langa cea de 60x40. Utilizarea e tot 56%, dar pe al doilea raft ramane mai mult loc pentru piesele urmatoare.

In general da rezultate mai bune decat NFDH si e la fel de usor de inteles. Este putin mai lent, pentru ca parcurge toate rafturile, si tot nu garanteaza solutia optima.

## 3. Guillotine (Best Short Side Fit)

Foloseste taieturi de tip ghilotina, adica drepte, de la o margine la cealalta. Placa e vazuta ca o lista de dreptunghiuri libere. Cand se pune o piesa, dreptunghiul in care a intrat se imparte in cel mult doua, printr-o taietura orizontala sau verticala.

Pasii:

1. Se sorteaza piesele descrescator dupa arie.
2. La inceput, toata placa e un singur dreptunghi liber.
3. Pentru fiecare piesa se alege dreptunghiul liber la care ramane cel mai putin pe latura scurta (Best Short Side Fit).
4. Piesa se pune in coltul din stanga sus.
5. Spatiul ramas se imparte in doua.
6. Daca piesa nu incape nicaieri, se ia o placa noua sau ajunge in `unplaced`.

Regula de impartire (Shorter Remaining Axis): daca ramane mai mult pe latime decat pe inaltime, se taie vertical si dreptunghiul din dreapta ia toata inaltimea. Altfel se taie orizontal si dreptunghiul de jos ia toata latimea.

Exemplu: placa 100x100, piesa 60x40. Raman 40 pe latime si 60 pe inaltime, deci se taie orizontal.

```
+-----------+-------+
|   piesa   |  R1   |
|   60x40   | 40x40 |
+-----------+-------+
|        R2         |
|      100x60       |
+-------------------+
```

Marele avantaj este ca taieturile se pot face efectiv cu fierastraul, ceea ce conteaza la mobila. In schimb spatiul se fragmenteaza si de obicei nu e folosit la fel de bine ca la MaxRects.

## 4. MaxRects (Best Short Side Fit)

Este cel mai complex dintre cei patru. Tine o lista cu dreptunghiurile libere maximale, care spre deosebire de Guillotine se pot suprapune intre ele. Cand se pune o piesa, toate dreptunghiurile libere atinse de ea se impart, iar cele care sunt continute complet in altele se sterg.

Pasii:

1. Se sorteaza piesele descrescator dupa arie.
2. La inceput, placa e un singur dreptunghi liber.
3. Se alege dreptunghiul cu Best Short Side Fit si se pune piesa.
4. Fiecare dreptunghi liber care se intersecteaza cu piesa se inlocuieste cu cel mult 4 dreptunghiuri maximale.
5. Se elimina cele incluse in altele.

Exemplu: punem o piesa de 30x20 intr-un dreptunghi liber de 100x80. Rezulta:

- R1, in dreapta piesei: 70x80 (pe toata inaltimea)
- R2, sub piesa: 100x60 (pe toata latimea)

In stanga si deasupra nu ramane nimic. R1 si R2 se suprapun, ceea ce la MaxRects este permis.

Da cele mai bune rezultate dintre algoritmii implementati si in multe cazuri ajunge aproape de optim. Este insa mai lent (O(n^2) la o plasare, din cauza impartirii si curatarii listei), mai greu de implementat, iar taieturile nu sunt neaparat de tip ghilotina, ceea ce poate fi o problema la debitare.

## 5. Resturi reutilizabile

Nu tot ce ramane pe placa e deseu. O bucata de 900x600 mm se poate folosi la urmatoarea comanda, dar o fasie de 40 mm se arunca. De aceea materialul ramas se imparte in:

- rest reutilizabil: dreptunghiuri cu ambele laturi cel putin egale cu latura minima (setare din pagina, implicit 200 mm)
- deseu: restul (fasii inguste, colturi mici, materialul pierdut la taiere)

Calculul e separat de algoritmi (`cutting/offcuts.py`), deci se aplica la fel oricarui rezultat.

Pasii:

1. Pe fiecare placa se afla spatiul liber sub forma de dreptunghiuri maximale, ca la MaxRects (cod comun in `cutting/geometry.py`). Piesele se maresc cu kerf pe toate laturile, pentru ca intre piesa si rest trece panza.
2. Dintre dreptunghiurile destul de mari se alege cel cu aria cea mai mare.
3. Se scoate din spatiul liber, tot cu kerf in jur, si se repeta pasul 2 cat timp mai exista unul destul de mare.

Astfel resturile nu se suprapun cu piesele si nici intre ele.

Exemplu: pe o placa de 1000x600 cu o piesa de 1000x500 sus ramane o fasie de aproximativ 1000x100. Cu latura minima de 200 mm este deseu, iar cu latura minima de 100 mm ar fi rest reutilizabil (daca nu tinem cont de kerf).

### De ce conteaza la comparatie

Doi algoritmi pot avea aceeasi utilizare, dar unul lasa un rest mare dintr-o bucata, iar celalalt mai multe fasii mici. Primul e mai bun, pentru ca restul se poate refolosi. Din acest motiv comparatia arata si coloanele "Rest reutilizabil" si "Deseu real", iar la egalitate de cost si numar de placi castiga algoritmul cu mai putin deseu.

### Refolosirea resturilor

Butonul "Pune resturile in stoc" actualizeaza stocul ca dupa taiere: placile folosite se scad (la cele cu numar limitat), iar resturile se adauga la inceputul listei, cu cost 0 pentru ca materialul e deja platit. Asa sunt folosite primele la comanda urmatoare.

### Limitari

Alegerea celui mai mare rest primul e o metoda greedy, deci impartirea nu e neaparat optima. La planurile care nu sunt de tip ghilotina (MaxRects), scoaterea unui rest poate cere o taietura in plus.

## 6. Limita inferioara teoretica

Oricum am aseza piesele, placile folosite trebuie sa aiba impreuna cel putin aria tuturor pieselor. De aici rezulta doua limite (`cutting/bounds.py`):

- numarul minim de placi: se iau placile din stoc de la cea mai mare la cea mai mica, pana cand aria lor acopera aria pieselor
- costul minim: se plateste exact aria pieselor, luand intai materialul cel mai ieftin pe m2, ca si cum nu ar ramane niciun rest

Nicio solutie nu poate cobori sub aceste valori. Daca un algoritm atinge minimul de placi, stim sigur ca numarul e optim. Daca are cu 2 mai mult, pierde cel mult 2 placi fata de optim.

Exemplu: placa 100x100 si 5 piese de 50x100. Aria pieselor este 25000 mm2, adica 2,5 placi, deci minim 3.

Limita nu tine cont de forma pieselor si nici de kerf, asa ca optimul real poate fi mai mare. De exemplu, 3 piese de 60x60 pe placi de 100x100 au aria cat 1,08 placi, deci limita este 2, dar in realitate trebuie 3. In plus, la stocul mixt limita ia intai placile mari, iar aplicatia le ia in ordinea din lista. De aceea la setul "Stoc mixt" algoritmii apar cu "+2": folosesc intentionat resturile mici, care sunt gratuite.

## 6b. Costul taierii si costul de productie

Pe langa material, costa si taierea (timp de masina, uzura panzei). Aplicatia estimeaza lungimea de taiere pe fiecare placa (`cutting/cuts.py`) si calculeaza:

- cost taiere = metri taiati x pret pe metru (setare din pagina, implicit 2)
- cost productie = cost material + cost taiere

Costurile sunt in unitati relative, nu in lei, conteaza doar raportul dintre pretul unui metru taiat si pretul unui m2 de placa. Cel mai bun algoritm se alege dupa costul de productie.

Lungimea se estimeaza asa: fiecare latura de piesa trebuie taiata, in afara de cele aflate pe marginea placii. Daca doua piese sunt lipite (la distanta de cel mult un kerf), o singura taietura le desparte, deci portiunea comuna se numara o data.

Exemplu: placa 1000x1000 umpluta cu 4 piese de 500x500. Laturile interioare insumeaza 4000 mm, dar fiecare taietura e comuna pentru doua piese, deci rezulta 2 m (una verticala si una orizontala).

Este doar o estimare. La un fierastrau de panouri taietura merge de la o margine la alta, uneori si prin zona de deseu, deci lungimea reala poate fi putin mai mare. Estimarea se face la fel pentru toti algoritmii, asa ca pot fi comparati. Nu se numara taieturile pentru separarea resturilor, iar minimul teoretic de cost de la sectiunea 6 se refera doar la material.

## 7. Benchmark

Pagina "Benchmark" ruleaza toti algoritmii pe 6 seturi de date generate aleator cu seed fix, deci rezultatele se pot reproduce: putine piese mari, multe piese mici, mix realist, stoc mixt, o comanda mare si multe piese mari. Fiecare solutie trece prin validare.

Pentru fiecare set apar utilizarea, numarul de placi fata de minimul teoretic, restul reutilizabil, deseul, metrii taiati, costul de productie si timpul, plus graficul "Unde merge materialul". In rezumat se vede pentru fiecare algoritm cate seturi a castigat, in cate a atins numarul optim de placi si utilizarea medie. Din campul "Varianta date" se schimba seed-urile, ca sa verificam daca concluziile raman aceleasi.

Ce am observat pe seturile standard (seed 0):

- pe seturile mici toti algoritmii folosesc acelasi numar de placi, difera doar restul si deseul
- pe seturile mari NFDH foloseste clar mai multe placi (de exemplu 17 fata de 13 la "Multe piese mari"), iar FFDH, Guillotine si MaxRects ating minimul teoretic la "Comanda mare"
- MaxRects este cel mai lent, dar ramane sub cateva milisecunde

## Bibliografie

- Lodi, A., Martello, S., Vigo, D. (2002). Two-dimensional packing problems: A survey. European Journal of Operational Research.
- Jylanki, J. (2010). A Thousand Ways to Pack the Bin: A Practical Approach to Two-Dimensional Rectangle Bin Packing.
- Coffman, E.G., Garey, M.R., Johnson, D.S., Tarjan, R.E. (1980). Performance Bounds for Level-Oriented Two-Dimensional Packing Algorithms. SIAM Journal on Computing.