# Evaluarea Acceptabilității Automobilelor cu SVM Optimizat Evolutiv

Proiect pentru disciplina **Inteligență Artificială**, realizat în echipă de 3 studenți.

## Despre proiect

**Tema 11:** *Implementarea unei aplicații pentru evaluarea acceptabilității automobilelor folosind un clasificator SVM optimizat cu algoritmul evolutiv standard.*

Vom folosi setul de date [UCI Car Evaluation](https://archive.ics.uci.edu/dataset/19/car+evaluation) (aflat în folderul `data/`) pentru a clasifica un automobil în două categorii: **Acceptat** sau **Neacceptat**, în funcție de cele 6 caracteristici ale sale (preț achiziție, cost întreținere, număr uși, capacitate persoane, portbagaj și siguranță).

În loc să folosim un SVM gata implementat dintr-o bibliotecă, vom antrena clasificatorul rezolvând **problema duală a SVM-ului** cu ajutorul **algoritmului evolutiv standard cu codare reală** (prezentat la curs) și folosind procedura de ajustare a constrângerilor din **Secțiunea V.C** a articolului [Evolutionary Support Vector Machines: A Dual Approach](https://www.researchgate.net/publication/309565420_Evolutionary_Support_Vector_Machines_A_Dual_Approach).

- **Tehnologii:** Python (`numpy`, `matplotlib`, `tkinter` — compatibil Windows și macOS Apple Silicon)
- **Cerințe oficiale complete:** [`docs/CerinteProiectIA2024.pdf`](docs/CerinteProiectIA2024.pdf)

---

## Împărțirea responsabilităților în echipă (3 persoane)

Fiecare membru are libertatea să își organizeze codul și structura propriei componente cum dorește, urmând pașii de mai jos:

### Membru 1 — Date, Evaluare și Interfață Grafică
- **Pregătirea datelor:** citirea setului de date *Car Evaluation*, transformarea celor 6 caracteristici categoriale în valori numerice (și scalarea lor), plus gruparea claselor în două categorii binare pentru SVM: **Neacceptat** (`-1`, pentru `unacc`) și **Acceptat** (`+1`, pentru `acc`, `good`, `vgood`).
- **Împărțirea setului de date:** extragerea unei mulțimi de antrenare (de dimensiune configurabilă, păstrând proporția claselor) și a unei mulțimi de testare.
- **Evaluarea rezultatelor:** calcularea performanței clasificatorului (acuratețe, matrice de confuzie) pe mulțimea de antrenare — cerință obligatorie în barem — și pe cea de testare, plus generarea graficului cu evoluția fitness-ului pe generații.
- **Interfața aplicației (Tkinter + Matplotlib):** o fereastră simplă (compatibilă Windows și macOS) din care se poate porni antrenarea, se pot vedea rezultatele/graficele și se pot selecta caracteristicile unei mașini noi pentru a vedea dacă este *Acceptată* sau *Neacceptată*.

### Membru 2 — Algoritmul Evolutiv Standard cu Codare Reală
- **Reprezentarea și inițializarea populației:** fiecare individ din populație este un vector de valori reale din intervalul `[0, C]` (reprezentând multiplicatorii Lagrange, câte o valoare pentru fiecare exemplu din mulțimea de antrenare).
- **Operatorii genetici (varianta standard din curs):** implementarea selecției părinților, a încrucișării (recombinării) pentru codare reală și a mutației pe valori reale, păstrând valorile în intervalul `[0, C]`.
- **Bucla evolutivă pe generații:** evaluarea populației folosind funcția de fitness, aplicarea procedurii de ajustare a constrângerilor după generarea noilor indivizi, păstrarea celor mai bune soluții de la o generație la alta (elitism) și criteriul de oprire.
- **Urmărirea convergenței:** salvarea celui mai bun fitness și a fitness-ului mediu la fiecare generație (pentru a putea fi afișate pe grafic) și testarea algoritmului pe o funcție matematică simplă înainte de integrarea cu SVM-ul.

### Membru 3 — Problema Duală SVM și Ajustarea Constrângerilor
- **Formularea matematică duală:** implementarea funcției nucleu (ex. liniar și RBF/polinomial) și a funcției obiectiv din problema duală a SVM-ului, care va fi maximizată drept funcție de fitness de către algoritmul evolutiv.
- **Ajustarea multiplicatorilor Lagrange (Secțiunea V.C din articol):** implementarea procedurii prin care orice individ generat de algoritmul evolutiv este ajustat astfel încât multiplicatorii să rămână în `[0, C]`, iar suma produselor dintre multiplicatori și etichetele claselor (`-1` / `+1`) să fie egală cu `0`.
- **Construirea clasificatorului final:** extragerea vectorilor suport pe baza multiplicatorilor optimi găsiți de algoritmul evolutiv și calcularea pragului de decizie (bias).
- **Predicția:** implementarea regulii de decizie a SVM-ului care primește unul sau mai multe exemple numerice și returnează clasa prezisă (`-1` sau `+1`), și verificarea ei pe un set mic de date de test.

---

## Cum ne organizăm ca să lucrăm ușor și fără conflicte pe Git

1. **Module separate pentru fiecare:** fiecare dintre noi își creează propriul folder/modul pentru partea lui. Dacă nu edităm aceleași fișiere în același timp, nu vom avea conflicte la merge.
2. **Lucru pe branch-uri proprii:** fiecare lucrează pe branch-ul său și face commit-uri clare pe parcurs (profesorul verifică istoricul de commit-uri al fiecărui membru), apoi integrăm în branch-ul principal prin Pull Request.
3. **Stabilirea legăturii dintre module:** înainte de integrare, stabilim simplu cum trec datele de la o componentă la alta:
   - *Date → SVM:* matricea cu trăsături numerice și vectorul cu etichete `-1` / `+1`;
   - *SVM ↔ Algoritm Evolutiv:* algoritmul evolutiv evaluează indivizii prin funcția obiectiv a SVM-ului și le repară constrângerile cu procedura din Secțiunea V.C, returnând vectorul optim de multiplicatori și istoricul pe generații;
   - *SVM → Evaluare & Interfață:* predicțiile modelului antrenat pe datele de antrenare/testare și pentru un automobil nou introdus de utilizator.
4. **Testare și documentație (8–10 pagini):** după ce legăm cele 3 părți, rulăm aplicația în mai multe configurații (parametri diferiți pentru algoritmul evolutiv și SVM), salvăm capturile de ecran și fiecare își redactează secțiunea corespunzătoare din documentația finală.

## Echipa

| Membru | Rol |
| --- | --- |
| Membru 1 — *de completat* | Date, evaluare și interfață grafică |
| Membru 2 — *de completat* | Algoritmul evolutiv standard cu codare reală |
| Membru 3 — *de completat* | Problema duală SVM și ajustarea constrângerilor |

## Pregătire mediu Python (Windows & macOS Apple Silicon)

- **Windows (PowerShell):**
  ```powershell
  python -m venv .venv
  .\.venv\Scripts\Activate.ps1
  pip install -r requirements.txt
  ```
- **macOS (Terminal / zsh):**
  ```zsh
  python3 -m venv .venv
  source .venv/bin/activate
  pip install -r requirements.txt
  ```
  *(Notă macOS cu Homebrew: dacă lipsește `tkinter`, se instalează cu `brew install python-tk`.)*
