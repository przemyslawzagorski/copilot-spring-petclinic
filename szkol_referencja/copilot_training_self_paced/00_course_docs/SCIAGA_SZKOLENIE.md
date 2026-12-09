# Copilot Masterclass: ściąga prowadzącego

Bloki pod nagłówkami `Zadanie` wklejam po kolei na czat grupy.

## Przed startem (tylko dla mnie)

- Meet, Slack, ankieta, test: nowe linki dla grupy.
- Skille `.agents/skills/` (grill-me, grilling) i `skills-lock.json` nie są na GitHubie. Bez commita zadanie 1.7 nie ma grill-me.
- **Baza Neon do 2.6:** 9.12.2026 połączenie na port 5432 kończyło się timeoutem (z Windows i z WSL), więc toolbox nie wstaje. Przed demo sprawdzić: `./toolbox --tools-file toolbox.local.yaml` musi wypisać, że serwer działa na :5000. Awaryjnie lokalny Postgres (nietestowane, wymaga uruchomionego Rancher/Docker Desktop): `docker compose up -d postgres`, potem `setup_db.sql`, a w `toolbox.local.yaml` ustawić host `127.0.0.1`, bazę, użytkownika i hasło `petclinic`.
- Local harness zniknie w lutym 2027. Po tej dacie handoffy, `.prompt.md` i obecne hooki trzeba przenieść na Copilot harness (`Chat: Open Customizations` → `Migrations`).

Sprawdzone 9.12.2026: build i testy, start aplikacji, MCP `publiczne-api` (klient Python i MCP Inspector), MkDocs build, skrypty hooków, frontmatter i odwołania agentów, ex_30 end-to-end (Spring → FastAPI → Copilot SDK), świeża instalacja SDK 1.0.35. Nie da się sprawdzić z terminala: NES, inline chat, zmienne `#`, przyciski handoff, odpalanie hooków w czacie.

---

## Na start

```
Meet: <link>
Slack: <link>
Repo: https://github.com/przemyslawzagorski/copilot-spring-petclinic.git
Notatnik z materiałami: https://notebook.google.com/notebook/2c30aad5-921d-4098-aaca-0740f55f516a

Bez licencji firmowej: Copilot Free na prywatnym koncie GitHub (tylko auto model, limity)
albo wersja "Bez Copilota" przy każdym zadaniu.
```

Ustawienia (`Ctrl+Shift+P` → `Open User Settings (JSON)`). Włączają Local harness, bo tylko w nim działają handoffy, pliki `.prompt.md` i hooki z repo:

```json
"chat.editor.localAgent.enabled": true,
"chat.defaultToCopilotHarness": false,
"chat.editor.preferCopilotHarness": false,
"chat.subagents.allowInvocationsFromSubagent": true,
"github.copilot.chat.agentDebugLog.fileLogging.enabled": true,
"chat.agentHost.agentDebugLog.enabled": true
```

---

# DZIEŃ 1

## Zadanie 1.1: Uruchomienie projektu

```
Zadanie 1.1: Uruchom projekt dowolnym sposobem. Preferowane: agent w trybie auto, README.md jako kontekst.
Cel: http://localhost:8080

Problemy:
- 429 z Maven Central → firmowy Nexus w ~/.m2/settings.xml albo inny mirror
- Checkstyle blokuje build → ./mvnw spring-boot:run -Dcheckstyle.skip=true (nie pozwól agentowi dopisywać wyjątków po cichu)
- Windows/Git Bash → .\mvnw.cmd spring-boot:run z PowerShella

Bez Copilota: wklej README z GitHuba do ChatGPT/Gemini i poproś o checklistę uruchomienia + 5 typowych awarii.
```

## Zadanie 1.2: Kontekst i podstawy

```
Zadanie 1.2: Przetestuj:
- agenta w trybie Local
- Next Edit Suggestions (zmień nazwę pola, obserwuj propozycje)
- inline chat (Ctrl+I)
- #codebase, #selection, #terminalSelection, #terminalLastCommand, #fetch

Dokumentacja: https://code.visualstudio.com/docs/agents/overview

Bez Copilota: rozpisz 5 sytuacji z pracy → który kontekst byś dołączył i dlaczego. Daj to ChatGPT do krytyki.
```

## Zadanie 1.3: Własny prompt i prompt refiner

```
Zadanie 1.3:
1. Stwórz własny prompt (/create-prompt) albo skill (/create-skill)
2. Przetestuj /prompt-refiner z repo (.github/prompts/prompt-refiner.prompt.md) albo napisz własny refiner

Prompty .prompt.md działają tylko w Local harness (ustawienia ze startu).

https://code.visualstudio.com/docs/agent-customization/overview
https://www.promptcowboy.ai/

Bez Copilota: napisz meta-prompt refiner i przetestuj go w ChatGPT na 3 "leniwych" promptach.
```

## Zadanie 1.4: Instrukcje

```
Zadanie 1.4: Sprawdź /init i /create-instruction. Stwórz lub zaktualizuj instrukcję
(.github/copilot-instructions.md albo .github/instructions/*.instructions.md z applyTo)
i sprawdź, czy trafiła do kontekstu: References pod odpowiedzią albo Agent Debug Log.

/init opisuje PROJEKT (komendy, konwencje), nie artefakty agentowe.

Inspiracje: https://github.com/github/awesome-copilot

Bez Copilota: niech ChatGPT przeprowadzi z Tobą wywiad o Twoim projekcie i napisze copilot-instructions.md (max 60 linii).
```

## Zadanie 1.5: Dokumentacja MkDocs

```
Zadanie 1.5: Stwórz dokumentację MkDocs i uruchom ją lokalnie. Podaj agentowi CEL, nie kroki.
Postaw na wysoki poziom wizualny, np. styl Netflix/YouTube.
Gotowy agent: mkdocs-documentation

pip install "mkdocs-material>=9.7.5" "mkdocs<2"
mkdocs serve        → http://127.0.0.1:8000

Ostrzeżenie o MkDocs 2.0 przy starcie jest informacyjne (2.0 nie działa z Material, stąd "mkdocs<2").

W repo jest już mkdocs.yml i docs/. Generuj do własnego katalogu, np. docs-imie/ + mkdocs-imie.yml,
uruchom: mkdocs serve -f mkdocs-imie.yml

https://www.mkdocs.org/
Ciekawostka: twórcy Material for MkDocs przechodzą na Zensical https://squidfunk.github.io/mkdocs-material/blog/2025/11/05/zensical/

Bez Copilota: MkDocs nie potrzebuje AI. Wygeneruj mkdocs.yml + 3 strony w ChatGPT i odpal mkdocs serve.
```

## Zadanie 1.6: Hooki

```
Zadanie 1.6: Stwórz własny hook i sprawdź, czy działa.
- hook blokujący: .github/hooks/08-json-guard.json + scripts/hooks/block-json.py
- motywator po edycji: 06-motivator.json
Możesz użyć /create-hook albo inspiracji z awesome-copilot.

Hook a prompt/skill: hook ROBI (kod, deterministycznie, może zablokować narzędzie),
prompt i skill PROSZĄ (model może zignorować).

Nie działa? Workspace musi być zaufany (Trust), na Windows python zamiast python3, logi: Output → GitHub Copilot Chat.

https://code.visualstudio.com/docs/agent-customization/hooks
https://github.com/github/awesome-copilot

Bez Copilota: hook to zwykły skrypt. Napisz go z ChatGPT i przetestuj ręcznie:
echo '{"toolName":"edit","toolArgs":{"filePath":".env"}}' | python block_env.py
```

## Zadanie 1.7: Skille

```
Zadanie 1.7: Stwórz min. 2 własne skille (/create-skill albo inspiracja z awesome-copilot).
Sprawdź, czy agent użyje ich Z INTENCJI, bez podawania nazwy. Przetestuj grill-me (może zmaglować Twój skill).

Do promptu trafia tylko description, więc pisz je pod wyszukiwanie: kiedy użyć, słowa kluczowe.

https://github.com/mattpocock/skills
https://github.com/mattpocock/skills/blob/main/skills/productivity/grilling/SKILL.md
https://github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md
https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview
https://www.aihero.dev/skills-grilling

Bez Copilota: wklej grilling SKILL.md jako instrukcję do ChatGPT/Gemini i daj się zmaglować o dowolny plan z pracy.
```

## Ciekawe linki, dzień 1

```
https://bun.com/blog/bun-in-rust                      przepisanie Bun z Zig na Rust (przyda się jutro)
https://engineering.atspotify.com/2026/9/portal-by-spotify-cut-my-claude-code-token-usage-by-90
https://eu.36kr.com/en/p/3995195771588745             GPT-6 Sol vs Claude Opus 5.5
https://mega.dev/reasoning-effort                     kiedy podnosić reasoning effort
https://github.com/shotgun-sh/shotgun                 spec-driven development
https://kiro.dev/                                     specki jako punkt wyjścia
https://langfuse.com/                                 LLM-as-a-judge, ocena agentów
```

---

# DZIEŃ 2

## Zadanie 2.1: Własny agent

```
Zadanie 2.1: Stwórz własnego agenta (/create-agent) i przetestuj go. Dowolny pomysł: TDD, bezpieczeństwo, reviewer, coś innego.
Ogranicz tools: do minimum potrzebnego w roli. Wzorce: .github/agents/tdd-expert, security-expert.

https://code.visualstudio.com/docs/agent-customization/custom-agents
Bezpieczeństwo: https://blog.cloud-eng.nl/2026/03/13/copilot-content-exclusions-four-layers/

Bez Copilota: zrób tego agenta jako Gem (Gemini) lub GPT (ChatGPT) i przetestuj na OwnerController.java z GitHuba.
```

## Zadanie 2.2: Tryb planu i audytor

```
Zadanie 2.2: W trybie planu zaplanuj przepisanie aplikacji na wybrany język (np. .NET) albo własny pomysł.
Obowiązkowo min. jedna krytyczna iteracja: "wciel się w krytycznego audytora, co się może nie udać, zmityguj ryzyka".
Implementacja opcjonalna.

https://bun.com/blog/bun-in-rust

Bez Copilota: plan w ChatGPT, potem NOWA rozmowa jako audytor, która dostaje tylko plan. Osobny kontekst to sedno.
```

## Zadanie 2.3: Topologie agentów

```
Zadanie 2.3: Zbuduj topologię z handoffami i analogiczną wersję "agents as a tool".

- bez topologii:      mkdocs-documentation.agent.md
- handoff:            spec-writer → spec-reviewer (pyta o akceptację) → spec-implementer
- agents as a tool:   feature-builder → Researcher + Implementer

Propozycja: spec-driven. Pierwszy agent z ograniczonymi narzędziami pisze speckę, drugi ją ocenia
i pyta Cię o akceptację, trzeci implementuje zgodnie ze specką.

Handoffy działają tylko w Local harness.

https://code.visualstudio.com/docs/agent-customization/custom-agents#_handoffs
https://code.visualstudio.com/docs/agents/run/subagents
https://github.com/shotgun-sh/shotgun

Bez Copilota: 3 osobne rozmowy w ChatGPT (autor, recenzent, implementator). Przekazuj tylko speckę
i zapisz, co ginie między etapami.
```

## Zadanie 2.4: Konfiguracja MCP

```
Zadanie 2.4: Skonfiguruj serwer MCP publiczne-api (kursy NBP, Pokemon, żarty) i przetestuj tools, resources, prompts.

pip install "mcp[cli]" httpx
Konfiguracja: .vscode/mcp.json, serwer: szkol_referencja/copilot_training_self_paced/mcp_ex_api/api_sever.py

Nie startuje? Output → MCP. Zwykle zły interpreter python albo brak pakietu mcp.
Sekrety tylko w .env, nigdy w mcp.json ani na czacie.

https://code.visualstudio.com/docs/agent-customization/mcp-servers
https://modelcontextprotocol.io/specification/2026-07-28/server

Bez Copilota: MCP Inspector, bez AI:
npx @modelcontextprotocol/inspector python szkol_referencja/copilot_training_self_paced/mcp_ex_api/api_sever.py
```

## Zadanie 2.5: Własna integracja MCP

```
Zadanie 2.5: Dodaj nową integrację MCP z publicznym API: min. 1 tool, 1 resource, 1 prompt.
Wzorzec: @mcp.tool(), @mcp.resource(...), @mcp.prompt(...) w api_sever.py

https://modelcontextprotocol.io/docs/tools/inspector

Bez Copilota: wygeneruj serwer FastMCP w ChatGPT (np. Open-Meteo) i przetestuj w MCP Inspectorze.
```

## Zadanie 2.6: MCP zaawansowane (demo)

```
Zadanie 2.6: MCP for Databases, analiza devkit albo własny pomysł.

MCP Toolbox for Databases (Google, open source): szkol_referencja/copilot_training_self_paced/mcp_for_databases
# WSL2
curl -L -o toolbox https://storage.googleapis.com/genai-toolbox/v0.20.0/linux/amd64/toolbox
chmod +x toolbox
./toolbox --tools-file toolbox.local.yaml

toolbox.local.yaml = kopia toolbox.yaml z danymi Twojej bazy (nie commituj, nie wklejaj na czat).
Używaj v0.20.0, bo toolbox.yaml w repo jest w starym formacie (od v1.0 zmienił się YAML).
Toolbox wisi bez komunikatu? Nie może połączyć się z bazą. Firmowa sieć często blokuje port 5432.

https://mcp-toolbox.dev/
https://mcp-toolbox.dev/integrations/postgres/tools/postgres-execute-sql/
https://mcp-toolbox.dev/integrations/oracle/tools/oracle-execute-sql/

Bez Copilota: zaprojektuj tools.yaml dla swojej bazy: 3 parametryzowane narzędzia tylko do odczytu zamiast execute-sql.
```

## Zadanie 2.7: Copilot CLI + SDK (demo)

```
Zadanie 2.7: Zainstaluj Copilot CLI, zaloguj się i uruchom AI Asystenta w PetClinic.

npm install -g @github/copilot
copilot   → /login → kod na https://github.com/login/device → /exit

cd szkol_referencja/copilot_training_self_paced/10_copilot_python_sdk/solutions
pip install -r requirements.txt
cd ex_30_live_demo
uvicorn ai_server:app --port 8081

Kolejność: PetClinic :8080 → AI :8081 → zakładka AI Asystent. Wymaga Pythona 3.11+.

Ciekawostka: GitHub Copilot SDK staje się Microsoft Copilot SDK
https://github.blog/changelog/2026-10-28-github-copilot-sdk-is-becoming-microsoft-copilot-sdk

Bez Copilota: przeczytaj ai_server.py i poproś ChatGPT o diagram sekwencji + zaprojektuj czwarte narzędzie dla asystenta.
```

## Ciekawe linki, dzień 2

```
https://code.visualstudio.com/blogs/2026/11/18/copilot-harness       Copilot harness zastępuje Local (luty 2027)
https://blog.github.com/changelog/2026-12-04-github-copilot-in-visual-studio-code-november-2026-releases/   Browser Use, Inbox, Dev Containers
https://blog.modelcontextprotocol.io/posts/2026-07-28/              nowa spec MCP: bezstanowy rdzeń, MCP Apps
https://docs.github.com/en/copilot/get-started/plans                plany i AI Credits
```

## Bonus: prywatny agent 24/7

```
Zestaw za ok. 100-150 zł/mies.: Claude Code Pro (lub inny harness z dostępem zdalnym), VPS z Ubuntu,
Tailscale (prywatna sieć serwer-laptop-telefon), tmux/Herdr (sesje nie znikają), OpenRouter (jedno API do wielu modeli),
AgentMail (skrzynka dla agenta), ntfy/Pushsafer (push na telefon).
Dalej: Git + GitHub CLI, Docker, n8n/cron, SQLite/PostgreSQL.

Zasada: skrypty robią to, co powtarzalne, AI wchodzi tam, gdzie trzeba pomyśleć.
Przewidywalnie, tanio, pod kontrolą (i ze zdrowym rozsądkiem przy uprawnieniach agenta).
```
