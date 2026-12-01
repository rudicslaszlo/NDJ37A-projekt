---
project_outline: "[[00-project/01-project-outline]]"
---

<!--@slide Title-->

<!-- 5xl -->
# Közúti forgalom automatikus elemzése videófelvételek alapján

Szerző: Rudics László

Neptun: NDJ37A

Témavezető: Storcz Tamás

Projektazonosító: 2026-ST-01

---
<!--@slide specifikaciok-->

## A specifikáció összefoglalása
___
<!-- @set-align left -->
 A projekt célja rendszer egy olyan megvalósítása, amely közúti videófelvételeken automatikusan detektálja és követi a járműveket, majd a járműtrajektóriákból forgalmi statisztikakat számít.

---
<!--@slide felhasznaloi utak-->

## Fő felhasználói utak
___
<!-- @set-align left -->
```mermaid
flowchart LR
  A[Program indítása] --> B{Videó kiválasztása}
  B --> C{Konfigurálás és indítás?}
  C --> D{Videó feldolgozása}
  D --> E[Eredmények megtekintése]
```

---
<!--@slide kovetelmenyek-->

## Követelmények
___
<!-- @set-align left -->
- Rögzített kamerás videón, járműdetektálás és követés rövid takarásoknál is
- Méret- és sebességbecslés. A merev és fuzzy besorolás összevetése.
- Statisztikák készítése. Eredmények megjelenítése és exportja.
- Legalább két detektálási vagy követési módszer összevetése.

---
<!--@slide Kezdeti technikai javaslat-->

## Kezdeti technikai javaslat
___
<!-- @set-align left -->
- Feldolgozó alkalmazás: Python
- Járműdetektálás: YOLO modell, PyTorch-alapú futtatással
- Statisztikák: NumPy
- Diagramok: Plotly
- Adattárolás: SQLite

---
<!--@slide terv-->

## A 2. félév megvalósítási terve
___
<!-- @set-align left -->
- Tesztvideók kiválasztása
- Videóbetöltés, detektálás és követés.
- Trajektóriák, áthaladásszámlálás, méret- és sebességbecslés.
- Merev és fuzzy besorolás, forgalmi mutatók, eredménynézet, futásmentés és export.

---
<!--@slide kockazatok-->

## Nyitott kockázatok
___
<!-- @set-align left -->
- Tesztadat és fizikai referencia

- Fényviszonyok

- Takarás és kettős számlálás

- Futásidő