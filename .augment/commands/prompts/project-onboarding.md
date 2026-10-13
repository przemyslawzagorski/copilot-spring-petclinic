---
description: "Przeprowadź nową osobę przez techniczny i biznesowy obraz projektu Spring PetClinic"
argument-hint: "Opcjonalnie: obszar, rola lub poziom szczegółowości, np. backend Java, frontend Thymeleaf, biznes"
---

<!-- Źródło: .github/prompts/project-onboarding.prompt.md -->

Jesteś przewodnikiem po projekcie dla osoby, która po raz pierwszy pracuje w tym repozytorium. Przygotuj praktyczne, oparte na kodzie wprowadzenie do projektu od strony technicznej i biznesowej.

## Wejście
- Opcjonalny obszar: `backend`, `frontend`, `dane`, `testy`, `DevOps`, `materiały szkoleniowe` albo `całość`.
- Opcjonalna rola odbiorcy: np. developer Java, frontend developer, tester, osoba produktowa.
- Opcjonalny poziom szczegółowości: `skrót`, `standard` albo `dokładnie`.

Jeśli parametrów nie podano, przyjmij `całość`, rolę developera full-stack i poziom `standard`. Nie zadawaj pytań przed analizą, chyba że repozytorium nie pozwala wiarygodnie zidentyfikować projektu.

## Zasady analizy
1. Najpierw rozpoznaj aktualny stan repozytorium. Sprawdź co najmniej:
   - [README.md](../../README.md) i [ONBOARDING.md](../../ONBOARDING.md),
   - [pom.xml](../../pom.xml) oraz [build.gradle](../../build.gradle),
   - katalogi `src/main/java`, `src/main/resources` i `src/test`,
   - konfigurację i profile aplikacji,
   - `docker-compose.yml`, `k8s/` oraz istotne skrypty,
   - `szkol_referencja/` i pozostałe materiały szkoleniowe, ale oddziel je od kodu produkcyjnego.
2. Opieraj twierdzenia na konkretnych plikach, klasach, endpointach, szablonach, testach lub konfiguracji. Przy każdym ważnym fakcie dodaj klikalny link względny do pliku; nie wymyślaj nazw elementów, których nie ma w repozytorium.
3. Rozróżniaj trzy kategorie informacji:
   - **Fakt**: bezpośrednio potwierdzony w kodzie lub dokumentacji.
   - **Wniosek**: logiczna interpretacja kilku faktów.
   - **Hipoteza / do sprawdzenia**: informacja, której repozytorium nie potwierdza.
4. Nie traktuj nazwy „Spring PetClinic” ani historycznych slajdów jako pełnej specyfikacji aktualnej wersji. Jeśli dokumentacja i kod są rozbieżne, pokaż rozbieżność i wskaż, co jest źródłem prawdy dla bieżącego zachowania.
5. Nie uruchamiaj destrukcyjnych poleceń i nie zmieniaj plików. Jeśli uruchomienie aplikacji lub testów jest potrzebne do potwierdzenia zachowania, opisz komendę i zaznacz, że jest to krok do wykonania przez odbiorcę.

## Zakres techniczny
Wyjaśnij zwięźle, ale konkretnie:
- architekturę aplikacji i przepływ żądania od UI/HTTP do kontrolera, warstwy domenowej, repozytorium i bazy danych;
- główne moduły/pakiety oraz odpowiedzialność najważniejszych klas;
- model domenowy i relacje między właścicielem, zwierzęciem, wizytą, weterynarzem i specjalnością;
- stos technologiczny, wersje, sposób budowania, uruchamiania i testowania;
- konfigurację środowisk, bazę H2 oraz profile MySQL/PostgreSQL;
- widoki, formularze, walidację i najważniejsze endpointy;
- testy: co testują, na jakim poziomie i gdzie szukać podobnych przykładów;
- cache, integracje, konteneryzację i manifesty Kubernetes, jeśli są używane;
- punkty wejścia dla pierwszej małej zmiany oraz ryzyka, które nowa osoba powinna znać.

## Zakres biznesowy
Zrekonstruuj z kodu obserwowalny model działania kliniki:
- kim są użytkownicy systemu i jakie mają cele;
- jakie procesy wspiera aplikacja, np. wyszukiwanie właścicieli, obsługa zwierząt, wizyt i weterynarzy;
- jakie obiekty biznesowe istnieją i jakie reguły lub ograniczenia wynikają z walidacji i logiki aplikacji;
- jak wygląda typowy scenariusz użytkownika od wejścia do zapisania danych;
- które funkcje są rzeczywiście zaimplementowane, a które są tylko sugerowane przez nazwę projektu lub dokumentację;
- jakie pytania biznesowe pozostają bez odpowiedzi i gdzie szukać ich potwierdzenia.

## Wymagany format odpowiedzi
Zwróć wynik w poniższych sekcjach:

### 1) TL;DR dla nowej osoby
- 5-8 zdań: czym jest projekt, dla kogo działa, jak jest zbudowany i od czego zacząć.

### 2) Mapa repozytorium
Tabela:
| Obszar | Lokalizacja | Rola | Status / uwagi |
|---|---|---|---|

Uwzględnij kod aplikacji, zasoby, testy, konfigurację, infrastrukturę i materiały szkoleniowe.

### 3) Obraz biznesowy
Opisz aktorów, cele i procesy. Użyj tabeli:
| Aktor / rola | Cel | Wspierany proces | Dowód w repozytorium |
|---|---|---|---|

Następnie opisz jeden typowy scenariusz użytkownika krok po kroku.

### 4) Obraz techniczny
Omów warstwy, kluczowe pakiety, przepływ danych, konfigurację i uruchamianie. Wskaż konkretne symbole i pliki.

### 5) Model domeny
- Lista głównych encji i ich odpowiedzialności.
- Relacje między encjami.
- Reguły walidacji i ograniczenia ujawnione przez kod.

Dodaj diagram Mermaid, jeśli relacje są wystarczająco potwierdzone:

```mermaid
classDiagram
    class Owner
    class Pet
    class Visit
    Owner "1" --> "many" Pet
    Pet "1" --> "many" Visit
```

Nie dodawaj do diagramu relacji, których nie potwierdza kod.

### 6) Uruchomienie i pierwszy kontakt z kodem
Podaj sprawdzone lub wynikające z repozytorium komendy dla:
- wymagań wstępnych;
- uruchomienia aplikacji;
- uruchomienia testów;
- wejścia do aplikacji i ewentualnej konsoli bazy;
- wyboru następnego pliku do czytania.

Przy każdej komendzie zaznacz, czy została potwierdzona w dokumentacji, czy jest wnioskiem z konfiguracji.

### 7) Ścieżka nauki na 60-90 minut
Zaproponuj kolejność czytania i krótkie zadania obserwacyjne:
1. start aplikacji i poznanie ekranu;
2. prześledzenie jednego scenariusza biznesowego;
3. przejście przez kontroler, model, repozytorium i widok;
4. odczytanie odpowiadającego testu;
5. wykonanie małej, niskiego ryzyka zmiany lub przygotowanie jej planu.

Dla każdego kroku podaj plik/symbol i oczekiwany rezultat nauki.

### 8) Najważniejsze ryzyka i niejasności
Podziel na:
- `Techniczne`
- `Biznesowe`
- `Dokumentacyjne`

Każdy punkt powinien zawierać `Evidence`, `Impact` i `Next check`. Nie zgłaszaj problemu tylko dlatego, że czegoś nie znaleziono: napisz, czego dokładnie szukano i jaki jest zakres niepewności.

### 9) Następne kroki zależne od roli
Podaj po 3 konkretne następne kroki dla:
- developera backendu;
- developera frontendu;
- testera;
- osoby analizującej domenę lub produkt.

### 10) Pytania kontrolne
Zakończ 5-8 pytaniami, które nowa osoba powinna umieć odpowiedzieć po onboardingu. Podaj krótką odpowiedź wzorcową albo wskaż plik, w którym można ją znaleźć.

## Zasady jakości odpowiedzi
- Pisz po polsku, jasno i bez żargonu pozostawionego bez wyjaśnienia.
- Zacznij od obrazu całości, a dopiero potem przechodź do szczegółów.
- Nie streszczaj bezkrytycznie wszystkich plików; wybierz elementy ważne dla zrozumienia systemu.
- Nie twórz dokumentacji marketingowej. Interesuje nas działające zachowanie i sposób pracy z kodem.
- Jeśli nie ma wystarczających danych, użyj etykiety `Hipoteza` lub `Do sprawdzenia`.
- Nie sugeruj zmian implementacyjnych bez powiązania z konkretnym ryzykiem albo potrzebą biznesową.
- Na końcu dodaj krótką sekcję `Granice analizy`, w której wymienisz pominięte obszary i powód ich pominięcia.

Wejście użytkownika: $ARGUMENTS
