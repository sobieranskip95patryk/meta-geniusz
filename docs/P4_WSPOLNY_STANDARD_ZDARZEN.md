# P4 | Wspólny standard zdarzeń kroniki

**Wersja:** 1.0.1  
**Data:** 2026-12-09  
**Zależność:** P3 | Audyt źródeł i statusów 11 przestrzeni

## Cel

Ujednolicić zapis postępów we wszystkich 11 przestrzeniach META-GENIUSZ™ bez przenoszenia pełnej zawartości projektów do portalu głównego. Kronika agreguje zdarzenia, źródła i relacje. Nie zastępuje repozytoriów źródłowych.

## Cykl zdarzenia

`OBSERVE → VERIFY → RECORD → CONNECT → PUBLISH`

1. **OBSERVE**: zarejestruj obserwację lub zmianę.
2. **VERIFY**: sprawdź źródło, datę i zakres potwierdzenia.
3. **RECORD**: utwórz trwały wpis z niepowtarzalnym identyfikatorem.
4. **CONNECT**: wskaż powiązane przestrzenie, jeśli istnieją.
5. **PUBLISH**: opublikuj wpis w kronice dopiero po kontroli wymaganych pól.

## Wymagane pola nowego zdarzenia

| Pole | Znaczenie |
|---|---|
| `event_id` | Stabilny, unikalny identyfikator, np. `MG-EVT-20261209-001`. |
| `date` | Data zdarzenia w formacie `RRRR-MM-DD`. |
| `space_id` | Identyfikator przestrzeni `01`–`11`; `GLOBAL` dla zdarzeń całego ekosystemu. |
| `status` | Krótki status procesu, bez sugerowania niepotwierdzonego ukończenia. |
| `title` | Jednoznaczny tytuł. |
| `description` | Opis faktów i zakresu zmiany. |
| `verification_status` | Poziom potwierdzenia zdarzenia. |

## Pola opcjonalne

- `source_url`: bezpośredni adres dowodu lub źródła.
- `related_spaces`: lista identyfikatorów powiązanych przestrzeni.
- `recorded_at`: czas zapisu w ISO 8601.
- `notes`: ograniczenia, niepewności lub uwagi audytowe.

## Statusy weryfikacji

- `VERIFIED`: źródło bezpośrednio potwierdza opisane zdarzenie.
- `PARTIAL`: źródło potwierdza tylko część opisu.
- `UNVERIFIED`: brak wystarczającego dowodu.
- `CONFLICTED`: dostępne źródła są sprzeczne.
- `INFERENCE`: wpis jest wnioskiem lub interpretacją, a nie bezpośrednim faktem źródłowym.

Status dotyczy konkretnego zdarzenia, nie całego projektu ani jakości osoby lub organizacji. Wpisy `INFERENCE` muszą być jawnie przedstawiane jako wnioski, nigdy jako potwierdzone fakty.

## Reguły integralności

1. Nie usuwaj wcześniejszych zdarzeń tylko dlatego, że zmieniła się interpretacja. Dodaj zdarzenie korygujące i wskaż poprzedni wpis w `notes`.
2. Nie podnoś statusu `PARTIAL` lub `UNVERIFIED` bez nowego dowodu.
3. Brak adresu źródła nie może być maskowany ogólnym linkiem do strony głównej. Jeśli źródła nie ma, wpis musi to jawnie zaznaczyć w `notes` i otrzymać status zgodny z poziomem potwierdzenia.
4. Rozdziel datę zdarzenia od daty jego rejestracji.
5. Identyfikator zdarzenia jest niezmienny. Korekta treści nie może tworzyć konfliktu identyfikatorów.
6. Zdarzenie globalne otrzymuje `space_id: "GLOBAL"`; nie przypisuj go arbitralnie do jednej przestrzeni.
7. Powiązania w `related_spaces` muszą wskazywać istniejące identyfikatory przestrzeni.
8. Historyczne wpisy bez nowych pól pozostają poprawne. Standard obowiązuje nowe zdarzenia od wdrożenia P4.
9. Każdy walidator używany do publikacji musi włączać asercję `format` zgodnie z JSON Schema Draft 2020-12. Samo rozpoznanie `format` jako adnotacji nie wystarcza. Wzorce `pattern` w schemacie sprawdzają dodatkowo podstawowy zapis ISO, ale nie zastępują kontroli poprawności kalendarzowej dat i czasu.

## Wzorzec nowego zdarzenia

Poniższy rekord jest wyłącznie przykładem struktury, a nie zapisem rzeczywistego, potwierdzonego zdarzenia:

```json
{
  "event_id": "MG-EVT-20261209-001",
  "date": "2026-12-09",
  "space_id": "GLOBAL",
  "status": "EXAMPLE ONLY",
  "title": "Przykładowy wpis demonstracyjny",
  "description": "Rekord pokazuje strukturę danych i nie dokumentuje wykonanego wdrożenia.",
  "verification_status": "UNVERIFIED",
  "related_spaces": ["01", "02", "09"],
  "recorded_at": "2026-12-09T00:00:00Z",
  "notes": "Przykład dokumentacyjny. Brak źródła dowodowego, ponieważ rekord nie opisuje rzeczywistego zdarzenia."
}
```

## Zgodność z P3

P3 dostarcza statusy weryfikacji przestrzeni. P4 wprowadza osobną weryfikację każdego zdarzenia. Nie wolno utożsamiać potwierdzenia istnienia repozytorium z potwierdzeniem wszystkich zdarzeń przypisanych do projektu.

## Kryteria akceptacji

- Każde nowe zdarzenie ma unikalny `event_id`.
- Każde zdarzenie wskazuje przestrzeń lub `GLOBAL`.
- Każde zdarzenie ma jawny `verification_status`.
- Źródła są bezpośrednie i odpowiadają zakresowi twierdzenia.
- Walidacja publikacyjna sprawdza formaty dat, czasu i URI z włączoną asercją `format`.
- Starsze wpisy pozostają czytelne i nie wymagają migracji wstecznej.
- Portal nie publikuje wniosków jako faktów.
