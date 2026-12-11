# Zbuduj swój harness Copilota krok po kroku

Przewodnik dla osoby, która zaczyna pracę z GitHub Copilot w VS Code i chce przygotować repozytorium tak,
żeby agent od pierwszej wiadomości znał projekt, miał gotowe procedury i działał tylko w dozwolonym zakresie.

**Harness** to zestaw plików i ustawień w repo, które mówią agentowi:

- **co wie**: instrukcje projektu
- **co umie**: skille
- **co mu wolno**: tryby, agenci, narzędzia, hooki

Każdy krok ma ten sam układ: **Cel**, **Zrób**, **Sprawdź**. Nie przechodź do kolejnego kroku, dopóki „Sprawdź” nie daje oczekiwanego wyniku.

> Stan: grudzień 2026, harness **Local**. Local zostanie usunięty w lutym 2027, a jego następcą jest harness **Copilot**.
> Pliki z tego przewodnika działają w obu harnessach, z wyjątkiem prompt files, które działają tylko w Local (krok 10).

---

## Zanim zaczniesz

- [ ] VS Code z rozszerzeniem GitHub Copilot, zalogowany na konto z dostępem do Copilota.
- [ ] Repozytorium otwarte jako folder główny (tam, gdzie jest `.git`) i oznaczone jako zaufane (Workspace Trust).
- [ ] Czat otwarty: `Ctrl+Alt+I`.
- [ ] W kontrolce **Session Target** w czacie wybrany harness **Local**.
- [ ] W wyborze agenta ustawiony tryb **Agent**, bo tylko on może tworzyć pliki.

Narzędzia, z których skorzystasz w przewodniku, to wbudowane komendy czatu. Wpisz `/`, żeby zobaczyć listę.

| Komenda | Tworzy |
|---|---|
| `/init` | instrukcje projektu (`.github/copilot-instructions.md` lub `AGENTS.md`) |
| `/create-instructions` | instrukcje dla wybranych plików (`.github/instructions/*.instructions.md`) |
| `/create-skill` | skill (`.github/skills/<nazwa>/SKILL.md`) |
| `/create-agent` | własnego agenta (`.github/agents/*.agent.md`) |
| `/create-hook` | hook (`.github/hooks/*.json`) |
| `/create-prompt` | prompt file (`.github/prompts/*.prompt.md`), tylko Local |
| `/troubleshoot` | nic: analizuje logi i odpowiada, dlaczego coś się nie załadowało |

Każda komenda przyjmuje opis, np. `/create-skill testy kontrolerów MockMvc`.

---

## Krok 1. Wygeneruj instrukcje projektu

**Cel:** agent zna stack, komendy i konwencje bez przypominania w każdej wiadomości.

**Zrób:**

1. W nowym czacie wpisz:
   ```
   /init
   ```
   Możesz dodać, na czym agent ma się skupić, np. `/init skup się na komendach build i testów oraz konwencjach testów`.
2. Poczekaj, aż agent przejrzy repo. Na końcu dostaniesz tabelę utworzonych lub zmienionych plików.
3. Otwórz `.github/copilot-instructions.md`.

**Sprawdź:** plik istnieje i zawiera komendy build/test, które faktycznie działają w Twoim projekcie.

---

## Krok 2. Przytnij instrukcje

**Cel:** krótki plik z samymi konkretami. Instrukcje projektu trafiają do **każdego** zapytania, więc każda linia kosztuje tokeny.

**Zrób:** przejdź przez plik i dla każdej linii zadaj sobie pytanie: „czy agent zrobiłby źle, gdyby tej linii nie było?”. Jeśli nie, usuń ją.

| Zostaw | Usuń |
|---|---|
| Komendy: `./mvnw test -Dtest=Klasa` | Opisy oczywistości: „projekt używa Javy” |
| Konwencje odbiegające od standardu: `should_X_when_Y` | Ogólniki: „pisz czysty kod” |
| Zakazy: „nigdy JUnit 4”, „nie loguj haseł” | Reguły, których pilnuje formatter lub linter |
| Gdzie co leży: „encje w `owner/`, `vet/`” | Długie procedury, bo te przeniesiesz do skilla w kroku 5 |

Docelowo plik powinien mieć **20–40 linii**. Przykład w tym repo: `.github/copilot-instructions.md`.

**Sprawdź:** każda linia jest konkretna i da się sprawdzić, czy agent jej przestrzega.

---

## Krok 3. Zweryfikuj instrukcje

**Cel:** upewnić się, że agent naprawdę używa pliku. Sam fakt, że plik istnieje, niczego nie gwarantuje.

**Zrób:** sprawdź trzy rzeczy, po kolei:

| Pytanie | Jak sprawdzić |
|---|---|
| **1. Wykryty?** | `Ctrl+Shift+P` → **Chat: Open Customizations** → zakładka **Instructions**. Plik jest na liście i nie ma błędów |
| **2. Dołączony?** | Otwórz **nowy czat** i daj małe zadanie, **nie powtarzając reguł**, np. „dodaj test dla `OwnerController#initCreationForm`”. Rozwiń **References** pod odpowiedzią: Twój plik musi tam być |
| **3. Przestrzegany?** | Oceń wynik: czy test ma nazwę `should_X_when_Y`, czy agent uruchomił właściwą komendę |

**Sprawdź:** wszystkie trzy odpowiedzi brzmią „tak”. Jeśli nie, przejdź do sekcji „Gdy coś nie działa” na końcu przewodnika.

---

## Krok 4. Dodaj instrukcje dla wybranych plików

**Cel:** reguły potrzebne tylko w części kodu ładują się tylko tam, gdzie są potrzebne.

**Zrób:**

1. Wpisz:
   ```
   /create-instructions reguły dla testów Java: JUnit 5 + Mockito, nazwy should_X_when_Y, uruchamianie ./mvnw test -Dtest=Klasa
   ```
2. Sprawdź nagłówek wygenerowanego pliku. Pole `applyTo` wskazuje, dla jakich plików reguły się ładują:
   ```yaml
   ---
   applyTo: 'src/test/**/*.java'
   ---
   ```
   Ścieżka liczy się od katalogu głównego repo, a nie od folderu `.github/instructions`.
3. Jeśli te reguły były wcześniej w pliku z kroku 1, usuń je stamtąd, żeby się nie dublowały.

**Sprawdź:** w nowym czacie poproś o zmianę w pliku testowym. Nowy plik instrukcji powinien być w **References**. Przy zmianie w pliku spoza wzorca (np. w `README.md`) nie powinien się pojawić.

---

## Krok 5. Stwórz pierwszy skill

**Cel:** powtarzalna procedura, np. „jak pisać testy kontrolerów”, ładowana tylko wtedy, gdy jest potrzebna.

Skill różni się od instrukcji tym, że agent na stałe widzi tylko jego nazwę i opis, a resztę treści ładuje dopiero przy pasującym zadaniu. Dzięki temu możesz mieć wiele skilli bez zapychania kontekstu.

**Zrób:** najlepiej utworzyć skill **po** wykonaniu zadania w rozmowie, bo wtedy zapisze kroki, które naprawdę zadziałały.

1. Wykonaj zadanie z agentem, np. napiszcie razem test MockMvc dla jednego kontrolera.
2. W tej samej rozmowie wpisz:
   ```
   /create-skill zapisz jako skill to, jak właśnie napisaliśmy test kontrolera
   ```
3. Sprawdź wygenerowany `.github/skills/<nazwa>/SKILL.md`:
   ```yaml
   ---
   name: controller-testing
   description: Generuje testy MockMvc dla kontrolerów Spring MVC. Użyj, gdy trzeba napisać lub poprawić test kontrolera.
   ---
   ```
   - `name` musi być identyczne z nazwą katalogu.
   - `description` decyduje o tym, czy agent sam sięgnie po skill. Wpisz w nim słowa, których zespół naprawdę używa: „test kontrolera”, „MockMvc”, „WebMvcTest”.
4. Jeśli skill korzysta z szablonów, połóż je w tym samym katalogu i podlinkuj w treści `SKILL.md`. Bez linku agent ich nie wczyta.

**Sprawdź:**

- **Wywołanie ręczne:** w nowym czacie wpisz `/controller-testing dla VetController`. Skill powinien zadziałać.
- **Wywołanie automatyczne:** w kolejnym nowym czacie napisz „napisz test dla VetController”, bez nazwy skilla. W **References** powinien pojawić się `SKILL.md`.

Jeśli działa tylko ręcznie, popraw `description`. Skill ma uruchamiać się wyłącznie ręcznie? Dodaj w nagłówku `disable-model-invocation: true`.

Przykłady w tym repo: `.github/skills/`.

---

## Krok 6. Poznaj tryby pracy

**Cel:** dobierać uprawnienia agenta do zadania.

| Tryb | Kiedy | Może zmieniać pliki? |
|---|---|---|
| **Ask** | Pytania, analiza, „jak to działa” | Nie |
| **Plan** | Większa zmiana: najpierw plan do akceptacji | Nie |
| **Agent** | Implementacja, testy, terminal | Tak |

**Zrób:** przy następnym większym zadaniu zacznij od **Plan**, zaakceptuj plan i dopiero wtedy przełącz na **Agent**.

**Sprawdź:** w trybie Ask poproś o zmianę pliku. Agent powinien odmówić albo zaproponować zmianę zamiast ją wprowadzić.

---

## Krok 7. Stwórz własnego agenta z ograniczonymi narzędziami

**Cel:** stała rola, np. reviewer, który fizycznie **nie może** edytować plików.

**Zrób:**

1. Wpisz:
   ```
   /create-agent reviewer kodu Java, tylko czyta i szuka, raportuje problemy z plikiem i linią
   ```
2. Sprawdź nagłówek `.github/agents/reviewer.agent.md`:
   ```yaml
   ---
   name: Reviewer
   description: Review kodu bez edycji plików
   tools: ['read', 'search']
   ---
   ```

Uprawnienia ogranicza dopiero lista `tools`. Samo zdanie „nie edytuj plików” w treści agenta nie jest żadną blokadą.

**Sprawdź:**

1. Wybierz **Reviewer** z listy agentów w czacie.
2. Poproś o review jednego pliku.
3. Następnie poproś o poprawienie znalezionego błędu. Agent nie powinien mieć możliwości edycji.

Przykład w tym repo: `.github/agents/tdd-expert.agent.md`.

---

## Krok 8. Ogranicz narzędzia w czacie

**Cel:** mniej narzędzi oznacza krótszy prompt, trafniejsze wybory agenta i mniejsze ryzyko.

**Zrób:**

1. Kliknij ikonę narzędzi w polu czatu.
2. Odznacz serwery MCP i narzędzia, których nie używasz w tym projekcie.
3. Serwery MCP konfiguruj w `.vscode/mcp.json`. Ich stan sprawdzisz poleceniem **MCP: List Servers**.
4. Pozostaw ręczne zatwierdzanie komend terminala, dopóki nie wiesz dokładnie, co agent uruchamia.

**Sprawdź:** lista narzędzi zawiera tylko to, czego używasz.

---

## Krok 9 (opcjonalny). Dodaj hook

**Cel:** twarda reguła, która działa niezależnie od tego, czy model pamięta instrukcje. Przykład: blokada `git push --force`.

**Zrób:**

```
/create-hook zablokuj komendy terminala zawierające "git push --force" i "rm -rf"
```

Powstanie plik `.github/hooks/*.json` i ewentualnie skrypt obok niego. **Przeczytaj skrypt przed użyciem**, bo to kod wykonywany na Twojej maszynie. Hooki są w wersji Preview i działają tylko w zaufanym folderze.

**Sprawdź:** w nowym czacie poproś agenta o uruchomienie zablokowanej komendy. W czacie powinna pojawić się informacja, że hook ją zablokował.

---

## Krok 10. Zapisz i udostępnij zespołowi

**Zrób:**

1. Przejrzyj wszystkie pliki w `.github/`.
2. Zrób commit, np. `docs: dodaj harness Copilota (instrukcje, skille, agenci)`.
3. Przekaż zespołowi link do tego przewodnika.

Prompt files (`/create-prompt`) działają tylko w harnessie Local. Do nowych procedur używaj skilli. Przed lutym 2027 uruchom `/migrate-customizations` i przejdź na harness Copilot.

---

## Gotowe, gdy

- [ ] Instrukcje projektu mają 20–40 konkretnych linii i pojawiają się w References.
- [ ] Co najmniej jeden plik `*.instructions.md` z `applyTo` ładuje się tylko dla pasujących plików.
- [ ] 1–3 skille działają zarówno przez `/nazwa`, jak i automatycznie.
- [ ] Co najmniej jeden agent z wąską listą `tools`.
- [ ] Lista narzędzi w czacie jest przycięta.
- [ ] Wszystko jest w repo.

---

## Gdy coś nie działa

Zawsze diagnozuj po kolei: **wykryty?** → **dołączony?** → **przestrzegany?**

| Objaw | Prawdopodobna przyczyna | Co zrobić |
|---|---|---|
| Pliku nie ma w Chat: Open Customizations | Zła ścieżka, nazwa pliku lub harness | Sprawdź Session Target i lokalizację pliku w `.github/...` |
| Plik jest na liście z błędem | Błąd w nagłówku YAML | Popraw nagłówek, np. brakujące `---` albo zły cudzysłów |
| Instrukcji nie ma w References | `applyTo` nie pasuje do pliku | Sprawdź wzorzec względem katalogu głównego repo |
| Skill działa przez `/`, ale nie sam | Słaby `description` | Dodaj słowa, których realnie używasz w poleceniach |
| Plik jest w References, ale agent go ignoruje | Reguła niejasna albo sprzeczna z inną | Uprość regułę i usuń duplikaty z innych plików |

Możesz też zapytać czat wprost:

```
/troubleshoot Dlaczego skill controller-testing nie został użyty?
```

---

## Dla zaawansowanych

### Logi: co agent faktycznie dostał

1. **Przed** odtworzeniem problemu włącz ustawienie `github.copilot.chat.agentDebugLog.fileLogging.enabled` i przeładuj okno. Log nie zbiera danych wstecz.
2. Uruchom **Developer: Open Agent Debug Logs**:
   - **Logs**: zdarzenia. Filtr *Discovery* pokazuje customizacje wczytane, pominięte i odrzucone.
   - **Summary**: tokeny, błędy, czas.
   - **Agent Flow Chart**: kolejność działań agentów i subagentów.
3. Uruchom **Developer: Show Chat Debug View**: system prompt (czy są w nim Twoje instrukcje), kontekst, definicje narzędzi.

Logi mogą zawierać kod i sekrety, więc przejrzyj je przed udostępnieniem.

### Cache: dlaczego sesja nagle drożeje

- Model zapamiętuje początek zapytania w kolejności: narzędzia, system prompt, historia. Zmiana na początku unieważnia całą resztę.
- Po około **5 minutach** przerwy cache wygasa i cały kontekst jest przeliczany od nowa. Pomiary znajdziesz w `slajdy_ekonomia_kontekstu/02_cache_5_minut.md`.
- **Cache Explorer** (Agent Debug Logs → Summary) pokazuje, w którym miejscu kolejne zapytania się rozjechały.
- Dobre nawyki:
  - jedno zadanie to jedna sesja
  - nie zmieniaj narzędzi ani instrukcji w trakcie sesji
  - po dłuższej przerwie zacznij nową sesję albo użyj `/compact`
  - instrukcje trzymaj krótkie, a procedury przenoś do skilli
