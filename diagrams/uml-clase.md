```mermaid
classDiagram
    direction TB

    %% ===== MODEL =====
    class Bibliotecar {
        -int id
        -String nume
        -String rol
        +getInitiale() String
        +autentificare() boolean
    }

    class Carte {
        -String cod
        -String titlu
        -String autor
        -String coperta
        -StatusCarte status
        +esteDisponibila() boolean
        +getDataScadenta() Date
    }

    class Categorie {
        -int id
        -String denumire
    }

    class StatusCarte {
        <<enumeration>>
        DISPONIBILA
        IMPRUMUTATA
    }

    class Cititor {
        -int id
        -String nume
        -String contact
    }

    class Imprumut {
        -int id
        -Date dataImprumut
        -Date dataScadenta
        -Date dataReturnare
        +esteIntarziat() boolean
    }

    %% ===== LOGICA DE BUSINESS =====
    class CatalogService {
        +adaugaCarte(Carte)
        +cauta(String text) List~Carte~
        +filtreaza(Categorie, StatusCarte) List~Carte~
        +numaraRezultate() int
        +reseteazaFiltre()
    }

    class CirculatieService {
        +imprumuta(Carte, Cititor) Imprumut
        +returneaza(Imprumut)
    }

    class CarteRepository {
        <<interface>>
        +salveaza(Carte)
        +gasesteDupaCod(String) Carte
        +listeaza() List~Carte~
    }

    %% ===== INTERFATA (UI) =====
    class PaginaCatalog {
        -String titlu
        +afiseazaCatalog()
        +actualizeazaRezultate()
    }

    class AntetAplicatie {
        -String numeBiblioteca
        +afiseazaBibliotecar()
    }

    class BaraFiltrare {
        -String textCautare
        -Categorie categorieSelectata
        -StatusCarte statusSelectat
        +aplicaFiltre()
        +reseteazaFiltre()
    }

    class CardCarte {
        +afiseazaBadgeStatus()
        +afiseazaScadenta()
        +onClick()
    }

    class DialogImprumutRetur {
        +selecteazaCarte()
        +confirma()
    }

    class FormularAdaugaCarte {
        +valideaza() boolean
        +salveaza()
    }

    %% ===== RELATII =====
    Carte --> StatusCarte
    Carte "0..*" --> "1" Categorie : apartine
    Imprumut "0..*" --> "1" Carte : pentru
    Imprumut "0..*" --> "1" Cititor : efectuat de
    Imprumut "0..*" --> "1" Bibliotecar : inregistrat de

    CatalogService ..> Carte
    CirculatieService ..> Imprumut
    CatalogService --> CarteRepository
    CirculatieService --> CarteRepository

    PaginaCatalog --> CatalogService
    PaginaCatalog *-- AntetAplicatie
    PaginaCatalog *-- BaraFiltrare
    PaginaCatalog "1" *-- "0..*" CardCarte
    PaginaCatalog ..> DialogImprumutRetur : deschide
    PaginaCatalog ..> FormularAdaugaCarte : deschide
    AntetAplicatie ..> Bibliotecar
    CardCarte ..> Carte : afiseaza
    DialogImprumutRetur --> CirculatieService
    FormularAdaugaCarte --> CatalogService
```
