# Moduł 09 - MCP Server: adaptacja dla Augmenta

> Kod serwerów FastMCP pozostaje bez zmian. Zmienia się klient i lokalizacja
> konfiguracji. Repo nie aktywuje MCP automatycznie.

## Ex 22: bootstrap serwera

W WSL utwórz środowisko Python i wykonaj bootstrap FastAPI/FastMCP zgodnie z
oryginalnym ćwiczeniem. Do analizy planu użyj `/plan`, a kod zweryfikuj tym samym
healthcheckiem co w materiale bazowym.

Serwer wymaga Pythona 3.10+ i pakietu `mcp` w wersji 1.x (w `mcp` 2.x nie ma
`mcp.server.fastmcp`). Utwórz środowisko WSL poza repo, bo `.venv` w repo
może być windowsowym środowiskiem z wersji Copilot:

```bash
uv venv -p 3.12 ~/.venvs/petclinic-mcp
uv pip install -p ~/.venvs/petclinic-mcp/bin/python "mcp>=1.9,<2" "httpx>=0.27"
```

Gdy serwer jest gotowy, dodaj go do lokalnych ustawień projektu
(`.augment/settings.local.json`, ignorowany przez Git). Bez `--local` wpis
trafia do `~/.augment/settings.json` i działa we wszystkich katalogach, a
względna ścieżka do skryptu działa tylko po uruchomieniu `auggie` z katalogu
głównego repo:

```bash
auggie mcp add publiczne-api --local \
  --command "$HOME/.venvs/petclinic-mcp/bin/python" \
  --args "szkol_referencja/copilot_training_self_paced/mcp_ex_api/api_sever.py"
auggie mcp list
```

Używaj `--command` i `--args`. W 0.35.0 forma `-- python ...` razem z
`--replace` zapisała całe polecenie w polu `command` i serwer się nie
uruchomił.

Sprawdź, czy agent woła właściwy serwer. Gdy `publiczne-api` nie wstał,
Auggie bez ostrzeżenia użył innego skonfigurowanego serwera z narzędziem
`get_exchange_rate`. W prompcie wskaż serwer z nazwy i sprawdź `mcp_server`
w wywołaniu narzędzia.

Po ćwiczeniu usuń wpis:

```bash
auggie mcp remove --local publiczne-api
```

Nie commituj konfiguracji zawierającej tokeny, hasła ani adres prywatnej usługi.

## Ex 23: endpoint z publicznym API

Zaimplementuj endpoint i integrację z publicznym API według oryginalnego
ćwiczenia. W sesji Auggie sprawdź, czy model odnajduje narzędzie, czy argumenty
są walidowane i czy błędy zewnętrznego API nie ujawniają szczegółów serwera. Kod
FastMCP pozostaje provider-agnostic.

Auggie 0.35.0 przekazuje modelowi tylko **narzędzia** MCP, nazwane
`<narzędzie>_<serwer>` (np. `get_exchange_rate_publiczne-api`). Zasoby
(`@mcp.resource`, np. `nbp://rates/table-a`) i prompty (`@mcp.prompt`) z
`api_sever.py` nie były dla agenta dostępne. Część ćwiczenia o zasobach i
promptach sprawdź w Copilot lub Claude Code.

## Ex 24: hardening i smoke test

Poproś Auggie o dodanie timeoutu, bezpiecznej obsługi błędów, limitu odpowiedzi i
`TEST_SCENARIOS.md`. Uruchom dwa pozytywne i dwa negatywne testy. Nie pozwalaj
agentowi logować tokenów ani zwracać stack trace klientowi.

Przy wielu serwerach można użyć `enableToolSearch`, aby schematy wszystkich
narzędzi nie zajmowały stale kontekstu. Agent dostaje wtedy `find-tool` i
`execute-tool`.

## Ex 24b: projekt końcowy

W fazie planowania użyj `/plan`. Cykl test-first deleguj do `tdd-expert`, a
kontroler do read-only `reviewer`. Oglądaj `/diffs` po każdej fazie i zakończ
pełnym testem Maven. Augment nie używa deklaratywnego `handoffs:`; kolejność
delegacji koordynuje agent główny.

Konfigurację localhost utrzymuj lokalnie. Nie zmieniaj commitowanego
`.augment/settings.json` i nie wpisuj sekretu do frontmattera agenta.

Szczegóły i transporty `stdio`, `http`, `sse` opisuje
`../../augment_guide/README.md`.

## MCP for Databases (`mcp_for_databases/`) i DevKit

MCP Toolbox wystawia serwer HTTP. Po uruchomieniu
`./toolbox --tools-file toolbox.local.yaml --port 5000` dodaj go lokalnie:

```bash
auggie mcp add database-local-http --local --transport http --url http://127.0.0.1:5000/mcp
```

Auggie widzi wtedy narzędzia z pliku YAML (np. `search-hotels-by-location`).
Toolbox startuje dopiero po połączeniu z bazą. Gdy log pokazuje
`unable to connect successfully`, popraw dane bazy w YAML; Auggie nie ma na to
wpływu.

DevKit dodaj jak `publiczne-api`, ze środowiskiem z
`mcp_devkit/requirements.txt`. Bez `mcp_devkit/.env` serwer startuje, a
`memory_*` działa lokalnie. Brakujące klucze obniżają jakość pozostałych
narzędzi (np. bez `GROQ_API_KEY` `ask_repo` zwraca fragmenty zamiast syntezy);
szczegóły w `mcp_devkit/README.md`. Zasoby `devkit://*` nie są dla agenta
dostępne (patrz Ex 23).
