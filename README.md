# Projekt bazy danych - Biblioteka

## Diagram
<img src="diagram.png">

## Endpointy
Bierzemy jako adres bazowy przykladowy http://localhost:3000/api/v1/

### 1. Pobieranie listy wszystkich książek
- Metoda: GET
- Adres: /ksiazki
- Przykładowa odpowiedź serwera w .json
```json
[
  {
    "id": 1,
    "tytul": "ksiazka1",
    "autor": "autor1",
    "czy_dostepna": true,
    "uzytkownik_id": null
  },
  {
    "id": 2,
    "tytul": "ksiazka2",
    "autor": "autor2",
    "czy_dostepna": false,
    "uzytkownik_id": 2137
  }
]

```

### 2. Dodawanie książki do bazy danych
- Metoda: POST
- Adres: /ksiazki
- Przykładowe body zapytania w .json
```json
{
    "tytul": "ksiazka3",
    "autor": "autor3",
}
```

### 3. Edycja książki (jeśli ktos np wypożyczy ksiazke lub trzeba poprawić literówke w nazwie/autorze książki)
- Metoda: PUT
- Adres: /ksiazki/{id}
- Przykładowe body zapytania w .json
```json
{
  "tytul": "tytuł",
  "autor": "autor",
  "czy_dostepna": false,
  "uzytkownik_id": 420
}
```

### 4. Usunięcie książki
- Metoda: DELETE  
- Adres: /ksiazki/{id}
- Brak ciała zapytania / odpowiedzi w .json

### 5. Dodawanie nowego uzytkowniika (rejestracja)
- Metoda: POST
- Adres: /uzytkownicy
- Przykładowe ciało zapytania w .json
```json
{
  "imie_nazwisko": "Jan Kowalski",
  "email": "jan.kowalski@example.com"
}
```

### 6. Modyfikowanie danych użytkownika
- Metoda: PUT
- Adres: /uzytkownicy
- Przykładowe ciało zapytania w .json
```json
{
  "imie_nazwisko": "Poprawione Nazwisko",
  "email": "poprawiony@email.com"
}
