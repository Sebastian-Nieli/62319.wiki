**Wymagania:** 

**1. Funkcjonalne (Funkcje, które aplikacja musi wykonywać)**

* Rejestracja użytkownika
> Użytkownik może założyć konto podając login i hasło.
> Hasło jest haszowane i bezpiecznie przechowywane.

* Logowanie i wylogowywanie
> Użytkownik może się zalogować używając loginu i hasła.
> Po zalogowaniu zyskuje dostęp do opcji rezerwacji.
> Może się wylogować w dowolnym momencie.

* Panel administratora
> Administrator ma dostęp do panelu zarządzania sprzętem.
> Może dodawać, edytować i usuwać sprzęt.
> Może anulować rezerwacje innych użytkowników.

* Wyświetlanie dostępnego sprzętu
> Użytkownicy widzą listę dostępnych urządzeń.
> Każde urządzenie ma nazwę, opis oraz zdjęcie.

* Rezerwacja sprzętu
> Zalogowany użytkownik może zarezerwować wybrany sprzęt na określony czas.
> System sprawdza, czy dany sprzęt nie jest już zarezerwowany.

* Anulowanie rezerwacji
> Użytkownik może anulować swoją rezerwację.
> Administrator może anulować dowolną rezerwację.

* Widok szczegółów sprzętu
> Po kliknięciu w dany sprzęt użytkownik widzi jego opis, zdjęcie, oraz informacje o rezerwacji.

**2. Niefunkcjonalne**

* Hasła są przechowywane w postaci haszowanej.
* Operacje rezerwacji i anulowania są zabezpieczone (dostęp tylko dla zalogowanych).

**Wydajność:**
> Aplikacja działa płynnie przy standardowym ruchu użytkowników.

**Skalowalność:**
> Struktura kodu i bazy danych umożliwia łatwą rozbudowę o nowe funkcje, np. powiadomienia mailowe.

**Dostępność i responsywność:**
> Aplikacja działa w przeglądarce na komputerze i urządzeniach mobilnych.
> Interfejs jest czytelny i prosty w obsłudze.

**Łatwość wdrożenia:**
> Projekt można uruchomić lokalnie za pomocą Flask, SQLite oraz prostych poleceń z README.md.

