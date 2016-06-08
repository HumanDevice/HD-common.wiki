Wersja 0.9.1 

# Standard wysyłania zapytań
- kodowanie parametrów `form-data`

chodzi o `[Object]parametr=wartosc`
- obowiązuje Standard przesyłanych typów

# Standard odbieranych danych
- obowiązuje Standard przesyłanych typów
- zwracany format: `JSON` (z pominięciem plików i specjalnych sytuacji)

## Standardowa ramka odbieranych danych
**TODO standardowa ramka**
- ramka opcjonalnie zawiera pole związane z pagowaniem
- zawiera opcjonalnie język w który zwracana jest odpowiedź

**TODO**
### Przykład ramki


**TODO**
###Pagowanie

## Odpowiedzi w przypadku błędu
- zawiera oznaczenie języka (`ISO 3166-1 alpha-2`), w jakim został dany format błędu zawarty
- zawiera opis błędu dla użytkownika (przekazywany do UI)
- zawiera opcjonalną mapę błędnych pól dla formularzy
- kod HTTP jest zgodny ze stanem

**TODO**
### Przykład ramki


# Standard przesyłanych typów

## `Boolean`, `Bool`
- wartości `true` / `false`
- wartości `0` / (`liczba > 0`), nie powinny być używane

## Data
- przekazywana jest jako czas Unixowy w standardzie `POSIX` (czyli sekundy od 1970)
- w niekórych uzasadnionych sytuacjach format może zostać zmieniony na podany w Dodatkowych informacjach

# Dodatkowe informacje
- przy tworzeniu parserów, jeżeli nie sprawia to problemu powinno się traktować każdą inną wartość niż `0` i `false` jako `true`, nie jest to jednak wymagane i nie powinniśmy na tym polegać
- specjalne sytuacje są związane z konkretnym projektem, nie powinny często występować

## Data - format opcjonalny
- reprezentowana jako `String` `"yyyy-MM-dd HH:mm:ss"`
- czas 24 godzinny
- strefa itp. pozostają do ustalenia w ramach projektu

#Changelog
##08-06-16
- utworzono standard (w sensie Mikołaj się mądrzył)