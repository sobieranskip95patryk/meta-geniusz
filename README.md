# META-GENIUSZ™ 🇵🇱 — Ecosystem Hub

Główny publiczny portal ekosystemu META-GENIUSZ™. Zbiera 11 niezależnych przestrzeni w jedną kronikę ewolucji, bez kopiowania ich pełnej zawartości.

## Struktura

- `index.html` — portal główny.
- `assets/` — styl i logika prezentacji.
- `data/spaces.json` — rejestr 11 przestrzeni.
- `data/timeline.json` — początkowa oś czasu.
- `.github/workflows/pages.yml` — publikacja GitHub Pages przez Actions.

## Status danych

Początkowy rejestr przestrzeni opiera się na opisie właściciela z 2026-12-09. Nie wszystkie przestrzenie mają jeszcze zweryfikowane odnośniki ani automatyczny eksport danych. Brak danych nie jest interpretowany jako brak aktywności.

## Zasady

1. Hub publikuje skróty i odnośniki, nie replikuje pełnych przestrzeni.
2. Każdy status musi mieć źródło, datę i status weryfikacji.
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

Repozytorium jest przygotowane do GitHub Pages przez GitHub Actions. Włącz Settings → Pages → Source: GitHub Actions.