# Arhitectura modulară

```mermaid
flowchart TB
    UI["Modul UI<br/>PaginaCatalog, CardCarte, BaraFiltrare"]
    SRV["Modul Logica de business<br/>CatalogService, CirculatieService"]
    MOD["Modul Model<br/>Carte, Cititor, Imprumut, Bibliotecar"]
    DAL["Modul Acces la date<br/>CarteRepository"]
    DB[("Baza de date")]
    UI --> SRV
    SRV --> MOD
    SRV --> DAL
    DAL --> DB
```
