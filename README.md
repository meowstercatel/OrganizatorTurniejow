# Organizator turniejów e-sportowych

Aplikacja webowa do organizowania turniejów e-sportowych. Organizator zakłada turniej, drużyny się zapisują, system sam generuje drabinkę, a po każdym meczu wpisuje się wyniki. Każdy turniej ma publiczną stronę, którą można oglądać bez logowania.

## Funkcje

- zakładanie turniejów (nazwa, gra, termin, limit drużyn, format)
- rejestracja graczy i tworzenie drużyn
- zapisy drużyn na turniej
- automatyczne generowanie drabinki
- wpisywanie wyników meczów i automatyczne przechodzenie zwycięzców do kolejnej rundy
- ranking drużyn i graczy
- szczegółowe statystyki meczów
- czat turnieju
- publiczna strona turnieju (drabinka, wyniki, ranking) dostępna bez logowania

## Baza danych

Wszystkie dane są przechowywane w PostgreSQL:

- `gracze` – konta użytkowników
- `druzyny` – drużyny i ich skład (powiązanie gracz–drużyna)
- `turnieje` – informacje o turnieju i jego status
- `mecze` – pary w drabince, runda, wynik, zwycięzca
- `statystyki_meczow` – szczegółowe statystyki z meczu (np. zabójstwa, śmierci, asysty, czas gry); ich zakres zależy od gry, dlatego są zapisywane w kolumnie typu `JSONB`
- `wiadomosci_czatu` – wiadomości z czatu turnieju (autor, turniej, treść, czas wysłania)

## Technologie

- **Frontend:** React
- **Backend:** Node.js + Express (REST API)
- **Baza danych:** PostgreSQL

## Ciekawe elementy

### Generowanie drabinki

Drabinka powstaje automatycznie po zamknięciu zapisów. Algorytm:

1. Ustala rozmiar drabinki jako najbliższą potęgę dwójki (np. 8, 16, 32).
2. Rozstawia drużyny (losowo albo według rankingu, tak żeby najlepsze nie trafiły na siebie w pierwszej rundzie).
3. Jeśli drużyn jest mniej niż miejsc, część drużyn dostaje wolny los (bye) i od razu przechodzi dalej.
4. Tworzy mecze wszystkich rund, a po wpisaniu wyniku zwycięzca trafia do następnego meczu.

### Ranking

Ranking liczony jest na podstawie wyników z turniejów (np. punkty za miejsce w turnieju i za wygrane mecze).

### Publiczna strona turnieju

Każdy turniej ma własny link, pod którym można zobaczyć drabinkę, wyniki i ranking bez zakładania konta.