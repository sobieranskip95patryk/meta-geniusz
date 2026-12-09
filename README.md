# META-GENIUSZ™ 🇵🇱 — Ecosystem Hub

Główny publiczny portal ekosystemu META-GENIUSZ™. Zbiera 11 niezależnych przestrzeni w jedną kronikę ewolucji, bez kopiowania ich pełnej zawartości.

## Struktura

- `index.html` — portal główny.
- `assets/` — styl i logika prezentacji.
- `data/spaces.json` — rejestr 11 przestrzeni wraz ze statusem weryfikacji i źródłem dowodowym.
- `data/timeline.json` — oś czasu.
- `.github/workflows/pages.yml` — publikacja GitHub Pages przez Actions.

## Status danych

Audyt P3 / EVIDENCE AUDIT 001 z 2026-12-09 sprawdził publiczne repozytoria i wskazane pliki. Audyt potwierdza istnienie określonych repozytoriów i dokumentów, ale nie potwierdza automatycznie kompletności ani działania opisywanych produktów. Każda karta zawiera osobny status weryfikacji, datę, notatkę i opcjonalny link dowodowy.

Statusy `PARTIAL`, `CONCEPT_REFERENCE_ONLY`, `NOT_FOUND` i `PILOT_CONTEXT_ONLY` oznaczają ograniczenia zakresu audytu, a nie brak aktywności projektu. Brak danych nie jest interpretowany jako brak aktywności.

## Zasady

1. Hub publikuje skróty i odnośniki, nie replikuje pełnych przestrzeni.
2. Każdy status ma źródło, datę i status weryfikacji.
3. Hipotezy i wizje są oznaczane jako hipotezy, nie fakty.
4. Dane finansowe i portfel pozostają puste, dopóki nie zostaną jawnie uzupełnione.
5. SWINGERS INTELLIGENCE™ pozostaje niezależną marką.
6. Prywatne dane brain_God i rejestry osobiste nie są publikowane.

## Lokalny podgląd

```powershell
python -m http.server 8000
```

Otwórz http://localhost:8000.

## Publikacja

Repozytorium jest przygotowane do GitHub Pages przez GitHub Actions. Źródło publikacji: GitHub Actions.
