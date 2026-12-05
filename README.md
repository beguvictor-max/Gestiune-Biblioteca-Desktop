Gestiune Biblioteca Desktop

Aplicație desktop pentru gestiunea unei biblioteci: catalog de cărți, evidența cititorilor și circulația cărților (împrumut / retur).

Cuprins
Descrierea proiectului
Obiective
Funcționalități
Structura repository-ului
Arhitectura modulară
Diagrama UML de clase
Prototip
Tehnologii utilizate
Fluxul de lucru Git
Autor
Descrierea proiectului

„Biblioteca Centrală” este un sistem de administrare pentru bibliotecari. Aplicația permite căutarea rapidă a cărților după titlu, autor sau cod, verificarea disponibilității și gestionarea circulației cărților. Interfața este organizată pe carduri de carte, cu status vizibil („Disponibilă” / „Împrumutată”) și dată de scadență pentru cărțile împrumutate.

Obiective
Centralizarea evidenței cărților într-un catalog ușor de consultat
Urmărirea împrumuturilor și a datelor de scadență
Reducerea timpului de căutare a unei cărți
Separarea clară a interfeței, a logicii de business și a accesului la date
Funcționalități
Catalog de cărți cu număr de rezultate afișat (de exemplu „6 cărți găsite”)
Căutare după titlu, autor sau cod (de exemplu LIT-0241)
Filtrare după categorie și după status (Toate / Disponibile / Împrumutate)
Resetarea filtrelor
Adăugarea unei cărți noi
Înregistrarea împrumuturilor și a returnărilor
Afișarea datei de scadență pentru cărțile împrumutate
Afișarea bibliotecarului autentificat în antet
Structura repository-ului
Gestiune-Biblioteca-Desktop/
├── docs/        # documentația proiectului
├── diagrams/    # diagrama UML și schema arhitecturii
├── prototype/   # prototipul interfeței (link Figma, capturi de ecran)
└── README.md
Director	Conținut
docs/	Documentația proiectului
diagrams/	Diagrama UML de clase și schema arhitecturii modulare
prototype/	Linkul către prototipul Figma și capturi de ecran
Arhitectura modulară

Aplicația este împărțită în patru module. Dependențele merg într-o singură direcție, de sus în jos: interfața apelează logica de business, iar aceasta accesează datele.

Modul UI (Prezentare)PaginaCatalog,AntetAplicatie, BaraFiltrare,CardCarte,DialogImprumutRetur,FormularAdaugaCarte
Modul Logica de businessCatalogService,CirculatieService
Modul ModelCarte, Categorie,StatusCarte,Cititor, Imprumut,Bibliotecar
Modul Acces la dateCarteRepository
Baza de date
Modul	Rol
UI (Prezentare)	Afișează datele și primește acțiunile bibliotecarului
Logica de business	Căutare, filtrare, adăugare carte, împrumut și retur
Model	Definește datele aplicației și relațiile dintre ele
Acces la date	Citește și scrie datele, ascunzând detaliile bazei de date
Diagrama UML de clase
apartine
pentru
efectuat de
inregistrat de
deschide
deschide
afiseaza
0..*
0..*
0..*
0..*
1
1
1
1
1
0..*
Bibliotecar
-int id
-String nume
-String rol
+getInitiale() : String
+autentificare() : boolean
Carte
-String cod
-String titlu
-String autor
-String coperta
-StatusCarte status
+esteDisponibila() : boolean
+getDataScadenta() : Date
Categorie
-int id
-String denumire
«enumeration»
StatusCarte
DISPONIBILA
IMPRUMUTATA
Cititor
-int id
-String nume
-String contact
Imprumut
-int id
-Date dataImprumut
-Date dataScadenta
-Date dataReturnare
+esteIntarziat() : boolean
CatalogService
+adaugaCarte(Carte)
+cauta(String text) : List<Carte>
+filtreaza(Categorie, StatusCarte) : List<Carte>
+numaraRezultate() : int
+reseteazaFiltre()
CirculatieService
+imprumuta(Carte, Cititor) : Imprumut
+returneaza(Imprumut)
«interface»
CarteRepository
+salveaza(Carte)
+gasesteDupaCod(String) : Carte
+listeaza() : List<Carte>
PaginaCatalog
-String titlu
+afiseazaCatalog()
+actualizeazaRezultate()
AntetAplicatie
-String numeBiblioteca
+afiseazaBibliotecar()
BaraFiltrare
-String textCautare
-Categorie categorieSelectata
-StatusCarte statusSelectat
+aplicaFiltre()
+reseteazaFiltre()
CardCarte
+afiseazaBadgeStatus()
+afiseazaScadenta()
+onClick()
DialogImprumutRetur
+selecteazaCarte()
+confirma()
FormularAdaugaCarte
+valideaza() : boolean
+salveaza()

Diagrama este salvată și în directorul diagrams/.

Prototip

Prototipul interfeței poate fi accesat aici: Figma

Versiune live: https://cocoa-cane-58266068.figma.site/

Capturile de ecran și linkul prototipului se află în directorul prototype/.

Tehnologii utilizate
Limbaj de programare: de completat (de exemplu Java, C# sau Python)
Interfață grafică: de completat (de exemplu JavaFX, WinForms sau Tkinter)
Bază de date: de completat (de exemplu SQLite)
Design și prototipare: Figma
Diagrame: UML (Mermaid)
Versionare: Git și GitHub
Fluxul de lucru Git

Proiectul folosește ramuri separate pentru fiecare modificare, integrate în main prin Pull Request:

Repository-ul local este conectat la GitHub: https://github.com/beguvictor-max/Gestiune-Biblioteca-Desktop.git
Pentru fiecare modificare se creează o ramură nouă (git checkout -b feature/nume).
Modificările se salvează cu git add și git commit, apoi se trimit cu git push.
Pe GitHub se deschide un Pull Request către main, se verifică modificările și se face merge.

Ramuri folosite până acum:

Ramură	Scop
main	Versiunea stabilă a proiectului
feature/prototip-uml	Adăugarea prototipului și a diagramei UML
docs/readme	Redactarea fișierului README.md
Autor

Begu Victor P-2522
