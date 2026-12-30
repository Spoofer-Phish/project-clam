# Clam - kontrakty API backendu (Python V1)

Wersja robocza do uzgodnienia z zespołem. Dokument określa, jakie funkcje udostępnia backend, jakie argumenty przyjmują i co zwracają. Nie zawiera ich implementacji.

## 1. Typy danych

| Typ | Znaczenie |
| --- | --- |
| `Path` | Ścieżka do pliku skarbca (z modułu `pathlib`). |
| `UUID` | Unikalny identyfikator wpisu (z modułu `uuid`). |
| `LockedVault` | Uchwyt do otwartego, ale jeszcze zablokowanego pliku skarbca. |
| `Vault` | Uchwyt do odblokowanego skarbca, przekazywany funkcjom backendu. |
| `Entry` | Pojedynczy wpis w skarbcu. |

Pola `Entry`:

| Pole | Typ | Znaczenie |
| --- | --- | --- |
| `id` | `UUID` | Identyfikator nadawany przez backend. Nie zmienia się przy edycji. |
| `title` | `str` | Nazwa wpisu, np. GitHub. |
| `username` | `str` | Login użytkownika. |
| `password` | `str` | Hasło użytkownika. |
| `url` | `str` | Adres strony (opcjonalny, domyślnie pusty). |
| `notes` | `str` | Notatki (opcjonalne, domyślnie puste). |

## 2. Funkcje dostępne dla GUI i CLI

Zapis `->` określa typ zwracanej wartości. `-> None` oznacza, że funkcja nie zwraca danych, a błąd sygnalizuje wyjątkiem.

### Obsługa skarbca

```python
def open_vault(path: Path) -> LockedVault: ...
def unlock_vault(vault: LockedVault, master_password: str) -> Vault: ...
def create_vault(path: Path, master_password: str) -> Vault: ...
def lock_vault(vault: Vault) -> None: ...
```

- `open_vault` - otwiera istniejący plik `.clmv` i sprawdza jego strukturę, bez odszyfrowywania wpisów. Ścieżkę dostarcza GUI lub CLI.
- `unlock_vault` - próbuje odblokować skarbiec przy użyciu hasła głównego. Jeśli uwierzytelnienie i kontrola integralności się powiodą, zwraca odblokowany skarbiec. Nie potrzeba osobnej funkcji sprawdzającej hasło.
- `create_vault` - tworzy pusty zaszyfrowany skarbiec i zwraca go w stanie odblokowanym. Nie nadpisuje istniejącego pliku.
- `lock_vault` - zamyka odblokowaną sesję. Backend usuwa swoje referencje do odszyfrowanych danych i kluczy; GUI i CLI odpowiadają za zwrócone wcześniej kopie danych.

### Zarządzanie wpisami

```python
def add_entry(vault: Vault, title: str, username: str, password: str,
              url: str = "", notes: str = "") -> Entry: ...

def update_entry(vault: Vault, entry_id: UUID, *,
                 title: str | None = None, username: str | None = None,
                 password: str | None = None, url: str | None = None,
                 notes: str | None = None) -> Entry: ...

def delete_entry(vault: Vault, entry_id: UUID) -> None: ...
def list_entries(vault: Vault) -> list[Entry]: ...
```

- `add_entry` - dodaje wpis i zwraca go wraz z wygenerowanym identyfikatorem.
- `update_entry` - zmienia wskazane pola i zwraca zaktualizowany wpis. `None` oznacza brak zmiany pola, a `""` oznacza jego wyczyszczenie, jeśli jest dozwolone. Argumenty po `*` podaje się z nazwami, np. `username="nowy_login"`.
- `delete_entry` - usuwa wpis o podanym identyfikatorze. Jeśli wpis nie istnieje, zgłasza błąd.
- `list_entries` - zwraca kopie wszystkich wpisów, w tym haseł. Jeżeli skarbiec jest pusty, zwraca pustą listę `[]`. Sortowanie pozostaje po stronie interfejsu.

### Zmiana hasła głównego

```python
def change_master_password(vault: Vault, current_password: str,
                           new_password: str) -> None: ...
```

Weryfikuje obecne hasło i zmienia hasło chroniące skarbiec. Wpisy i ich identyfikatory pozostają bez zmian, a sesja pozostaje odblokowana. Operacja nie zmienia wcześniejszych kopii pliku.

## 3. Wewnętrzne funkcje backendu

```python
def encrypt_entries(entries: list[Entry],
                    context: EncryptionContext) -> list[EncryptedRecord]: ...
def decrypt_entries(records: list[EncryptedRecord],
                    context: EncryptionContext) -> list[Entry]: ...
```

- `encrypt_entries` - przyjmuje wpisy i zwraca zaszyfrowane rekordy, używając nowych wartości nonce zgodnie z przyjętym formatem.
- `decrypt_entries` - przyjmuje zaszyfrowane rekordy i zwraca odszyfrowane wpisy tylko po poprawnym uwierzytelnieniu. Przy otwieraniu skarbca backend sprawdza także kompletność danych.
- `EncryptionContext` zawiera wewnętrzne dane potrzebne do szyfrowania, w tym klucze i metadane. `EncryptedRecord` reprezentuje zaszyfrowany rekord. Ich dokładna budowa zostanie ustalona podczas projektowania formatu pliku.

Funkcje te są wywoływane przez backend, nie bezpośrednio przez GUI lub CLI. Nie zapisują samodzielnie plików.

## 4. Obsługa błędów

W przypadku błędu funkcja zgłasza wyjątek. Wszystkie poniższe wyjątki dziedziczą po `ClamError`.

| Wyjątek | Znaczenie |
| --- | --- |
| `VaultUnlockError` | Nie udało się uwierzytelnić hasła lub odblokować klucza. Przyczyną może być również uszkodzenie metadanych. |
| `InvalidVaultError` | Niepoprawny lub nieobsługiwany format pliku. |
| `VaultIntegrityError` | Zawartość skarbca nie przeszła kontroli integralności. |
| `VaultLockedError` | Operacja wymaga odblokowanego skarbca. |
| `EntryNotFoundError` | Nie istnieje wpis o podanym ID. |
| `ValidationError` | Niepoprawne argumenty. |
| `VaultIOError` | Problem z plikiem, np. brak pliku, brak dostępu lub próba nadpisania istniejącego pliku podczas tworzenia. |
| `VaultConflictError` | Plik został w międzyczasie zmieniony zewnętrznie. |
| `VaultCryptoError` | Błąd wewnętrznej operacji kryptograficznej. |

## 5. Zasady wspólne

- GUI i CLI korzystają z tych samych funkcji; backend nie wyświetla okien ani nie wypisuje wpisów w terminalu.
- Wpisy można odczytywać i zmieniać tylko w odblokowanej sesji. Zwracane wpisy to kopie, nie referencje do stanu backendu.
- Dodanie, edycja, usunięcie wpisu i zmiana hasła zapisują zaszyfrowane zmiany do pliku przed zwróceniem sukcesu. Nieudany zapis nie może być zgłoszony jako sukces. W razie niepewnego wyniku zapisu należy ponownie otworzyć skarbiec przed dalszymi zmianami.
- Hasła, klucze i inne dane uwierzytelniające nie trafiają do logów ani komunikatów błędów.
- Funkcje są synchroniczne. GUI może wykonywać je poza swoim głównym wątkiem. Backend wykonuje operacje jednej sesji kolejno i nie nadpisuje wykrytych zmian zewnętrznych.
- Tytuł wpisu i nowe hasło główne nie mogą być puste ani składać się wyłącznie z białych znaków. Szczegółowa walidacja, algorytmy i format pliku pozostają do ustalenia w dokumentacji technicznej.

## 6. Przykład użycia

```python
locked = open_vault(Path("personal.clmv"))
vault = unlock_vault(locked, master_password)

try:
    entry = add_entry(vault, "GitHub", "demo-user", password)
    update_entry(vault, entry.id, username="nowy_login")
    entries = list_entries(vault)
    delete_entry(vault, entry.id)
finally:
    lock_vault(vault)
```

Na tym etapie ustalamy jedynie interfejs. Implementacja, testy, szyfrowanie i szczegóły formatu skarbca są kolejnymi etapami prac.
