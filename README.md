# CutOptim2D — Optimizare 2D a debitării materialelor

Aplicație pentru optimizarea folosirii plăcilor de MDF, PAL sau a altor materiale plane similare, cu ajutorul algoritmilor de împachetare 2D (2D bin packing).

## Funcționalități

- **4 algoritmi**: NFDH, FFDH, Guillotine (Best Short Side Fit), MaxRects (Best Short Side Fit)
- **Stoc mixt de plăci** — mai multe tipuri de plăci simultan (de ex. resturi + coli întregi), fiecare cu dimensiune, cantitate (gol = nelimitat) și cost proprii; plăcile sunt folosite în ordinea din listă
- **Planuri de debitare vizuale** cu matplotlib (piese colorate distinct, indicatori de rotire)
- **Resturi reutilizabile** — materialul rămas este împărțit în resturi reutilizabile (ambele laturi ≥ o dimensiune minimă) și deșeu propriu-zis; resturile sunt desenate pe planuri și pot fi adăugate înapoi în stoc dintr-un clic
- **Compararea algoritmilor** — grafice pentru gradul de utilizare, repartizarea materialului (piese / resturi / deșeu), numărul de plăci și timpul de execuție, plus planurile de debitare ale tuturor algoritmilor, unul lângă altul
- **Listă de debitare pentru fiecare placă** — sub fiecare plan: ce piese intră pe placa respectivă (ID, nume, dimensiune, număr, rotire)
- **Fișă de debitare printabilă** — butonul „Print”; câte o placă pe pagină A4, cu planul și lista de debitare (foaie de stil pentru printare, fără bibliotecă PDF)
- **Etichete pentru piese** — „Labels” printează câte un autocolant pentru fiecare piesă debitată (ID, nume, dimensiune, numărul exemplarului, placa) pe coli A4 cu 3 × 8 etichete (70 × 37 mm), în ordinea în care piesele ies de pe masă
- **Instrumente pentru tabele** — reordonarea plăcilor din stoc (↑↓), sortarea pieselor prin clic pe antetul coloanei, căutarea pieselor după ID sau nume, anularea ștergerii unui rând; pe telefon, fiecare rând devine un card
- **Exemple predefinite** — bucătărie, dulap și o comandă mare mixtă, încărcate dintr-un clic
- **Lipire din Excel** — copiați celulele în Excel și apăsați Ctrl+V într-o celulă din tabel; rândurile lipsă sunt adăugate, iar rândul de antet este ignorat
- **Salvare / deschidere proiect** — descărcați datele introduse (setări, stoc, piese) ca JSON și deschideți-le mai târziu; poate fi deschis și un fișier JSON cu rezultate exportate
- **Mod întunecat** — comutator în antet (implicit urmează setarea sistemului; printarea este întotdeauna pe fundal deschis)
- **Costul debitării** — lungimea de tăiere estimată pentru fiecare placă (tăieturile comune dintre piese alăturate sunt numărate o singură dată) × prețul pe metru; costul de producție = material + debitare, folosit pentru alegerea celui mai bun algoritm
- **Limită inferioară teoretică** — numărul minim posibil de plăci și costul minim; indică atunci când un rezultat este demonstrabil optim (ca număr de plăci)
- **Pagină de benchmark** (`/benchmark`) — toți algoritmii pe 6 seturi de date reproductibile (seed-uri fixe), cu tabele pe fiecare set, grafice și un rezumat
- **Suport pentru kerf** — lățimea pânzei de tăiere este luată în calcul peste tot
- **Import/export CSV** — încărcarea pieselor din CSV, exportul planurilor de debitare
- **Export JSON și PNG** — descărcați exact rezultatul afișat pe pagină (un PNG pentru fiecare placă)
- **Validare** — verificare automată a corectitudinii (fără suprapuneri, fără piese în afara plăcii)
- **Erori de introducere afișate pe loc** — fiecare celulă invalidă este încadrată cu roșu, cu mesajul chiar dedesubt (validare pe server, toate erorile deodată)
- **Comenzi mari** — până la 2000 de piese; planurile sunt desenate și eliberate din memorie pe rând, iar comparația afișează cel mult 6 miniaturi de planuri pentru fiecare algoritm
- **Animație pas cu pas** — „Step by step” reia modul în care un algoritm așază fiecare piesă (ordinea de sortare, poziția aleasă, plăci noi, piese neplasate); fiecare placă este un singur SVG matplotlib, iar pagina doar afișează/ascunde piesele (funcționează și tastele ← →)
- **Mărire la clic** — orice plan sau grafic se deschide pe tot ecranul (util la videoproiector)
- **Rezultate transmise în flux** — pagina este trimisă ca stream: indicatorii și tabelele apar imediat după calcul (în mai puțin de o secundă), iar planurile de debitare apar unul câte unul, pe măsură ce sunt desenate

## Instalare

```bash
python -m venv .venv
source .venv/bin/activate   # Linux/macOS
# .venv\Scripts\activate    # Windows

pip install -r requirements.txt
```

## Utilizare

### Rularea aplicației web (FastAPI)

```bash
uvicorn app:app --reload
```

Apoi deschideți http://127.0.0.1:8000 în browser.

### Rularea testelor

```bash
pytest tests/ -v
```

### Rulare din terminal (fără interfață)

```python
from cutting.models import Board, Piece
from cutting.algorithms.maxrects import MaxRectsSolver
from cutting.metrics import compute_metrics

stock = [
    Board(width=1200, height=800, quantity=1, label="Offcut"),          # folosită prima
    Board(width=2800, height=2070, quantity=0, cost_per_m2=15.0),      # 0 = nelimitat
]
pieces = [
    Piece(id="P1", width=600, height=800, quantity=4),
    Piece(id="P2", width=400, height=300, quantity=6),
]

solver = MaxRectsSolver()
solution = solver.solve(stock, pieces, kerf=4.0)   # merge și cu o singură placă (Board)
metrics = compute_metrics(solution)

print(f"Utilization: {metrics.utilization_percent}%")
print(f"Boards used: {metrics.boards_used}")
print([b.label or "full sheet" for b in solution.sheets])
```

## Structura proiectului

```
app.py                    # Interfața web FastAPI (rute + procesarea formularelor, fără logică de algoritmi)
render.yaml               # Configurația de deploy pe Render (serviciu web gratuit)
examples.py               # Comenzi exemplu predefinite pentru butoanele „Load example”
templates/base.html       # Șablonul comun (antet, navigare)
templates/_icons.html     # Set de pictograme SVG inline (fără bibliotecă de pictograme)
templates/index.html      # Pagina de optimizare (șablon Jinja2)
templates/benchmark.html  # Pagina de benchmark
static/style.css          # Stiluri
static/app.js             # Script mic: adăugare / ștergere rânduri, lipire din Excel, deschidere proiect, printare
static/theme.js           # Comutator temă deschisă / întunecată
static/zoom.js            # Clic pe un plan sau grafic pentru mărire
cutting/
  models.py               # Dataclass-uri: Board, Piece, Placement, Solution
  algorithms/
    base.py               # Pașii comuni tuturor algoritmilor + BoardStock
    shelf.py              # Funcții ajutătoare pentru rafturi, comune NFDH și FFDH
    nfdh.py               # Next Fit Decreasing Height
    ffdh.py               # First Fit Decreasing Height
    guillotine.py         # Guillotine (Best Short Side Fit + regula de divizare)
    maxrects.py           # MaxRects (Best Short Side Fit)
  metrics.py              # Grad de utilizare %, pierderi, cost, timp
  geometry.py             # Dreptunghiuri libere (folosite de MaxRects și la resturi)
  bounds.py               # Limita inferioară teoretică (număr minim de plăci, cost minim)
  steps.py                # Pașii algoritmului pentru animația pas cu pas
  cuts.py                 # Lungimea de tăiere și costul debitării
  offcuts.py              # Resturi reutilizabile vs. deșeu propriu-zis
  plotting.py             # Funcții matplotlib (returnează Figure)
  validation.py           # Verificări de corectitudine pentru orice soluție
  benchmark.py            # Rularea tuturor algoritmilor pe aceleași date
tests/
  test_algorithms.py      # Teste parametrizate pentru toți algoritmii
  test_validation.py      # Teste pentru modulul de validare
  test_metrics.py         # Teste pentru modulul de indicatori
  test_plotting.py        # Teste pentru culori stabile și figuri
  test_offcuts.py         # Teste pentru resturile reutilizabile
  test_bounds.py          # Teste pentru limita inferioară teoretică
  test_cuts.py            # Teste pentru lungimea de tăiere / costul debitării
  test_steps.py           # Teste pentru pașii algoritmului (animație)
  test_app.py             # Teste pentru interfața web (FastAPI TestClient)
docs/
  ALGORITHMS.md           # Explicații ale algoritmilor (în română)
```

## Algoritmi

Consultați [docs/ALGORITHMS.md](docs/ALGORITHMS.md) pentru explicațiile detaliate ale fiecărui algoritm (în română).