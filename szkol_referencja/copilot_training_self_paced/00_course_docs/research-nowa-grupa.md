# Research dla nowej grupy

Data sprawdzenia: **2026-12-06**. Sprawdzono publiczne źródła, bez testowania ustawień na koncie ani w konkretnej instalacji VS Code. Dokumentacja i dostępność funkcji zależą od wersji, wybranego harnessu i polityk organizacji.

## Ustawienia i zgłoszenia

Ustawienia Karola podano w rozmowie. Nie wszystkie zostały zweryfikowane osobno w oficjalnej dokumentacji ani przetestowane w konkretnej instalacji. Poniżej są ustalenia potwierdzone źródłami; resztę należy sprawdzić przed szkoleniem.

| Ustawienie lub kwestia | Wynik | Źródło |
|---|---|---|
| `chat.agent.enabled` | Dokumentowane, domyślnie `true`; włącza lub wyłącza agentów. | [Ustawienia AI](https://code.visualstudio.com/docs/agents/reference/ai-settings#_agent-behavior) |
| `chat.mcp.discovery.enabled` | Dokumentowane, domyślnie `false`; dotyczy wykrywania konfiguracji MCP innych aplikacji, nie ogólnego wyłączenia MCP. `chat.mcp.access` jest osobnym ustawieniem. | [Ustawienia MCP](https://code.visualstudio.com/docs/agents/reference/ai-settings#_mcp-settings) |
| `chat.useAgentSkills` | Dokumentowane, domyślnie `true`. `chat.agentSkillsLocations` oznaczono jako przestarzałe. | [Ustawienia skills](https://code.visualstudio.com/docs/agents/reference/ai-settings#_agent-skills-settings) |
| `chat.useCustomizationsInParentRepositories` | Dokumentowane, domyślnie `false`; dotyczy wykrywania konfiguracji w nadrzędnych repozytoriach dla sesji Local, nie jest ogólną gwarancją dla każdego harnessu. | [Ustawienia instrukcji](https://code.visualstudio.com/docs/agents/reference/ai-settings#_custom-instructions-settings) |
| `github.copilot.chat.anthropic.promptCaching.extendedTtl` i `extendedTtlMessages` | Zgłoszenie opisuje ignorowanie ustawień 1h dla wskazanych modeli Claude 5.x w VS Code 1.141.0. Bezpośrednio przetestowano Opus 5.5, pozostałe modele wskazano na podstawie kodu. Issue pozostaje **otwarte**; proponowany [PR #340831](https://github.com/microsoft/vscode/pull/340831) jest zamknięty bez scalenia. Nie jest to dowód, że poprawka działa w aktualnej instalacji. | [Issue #340830](https://github.com/microsoft/vscode/issues/340830) |
| Brak Ask i Plan | [Issue #341497](https://github.com/microsoft/vscode/issues/341497) zamknięto jako duplikat. Członek zespołu wskazał przeniesienie Plan oraz powrót Ask w 1.142.0; późniejsze komentarze nadal zgłaszają niespójności także w nowszych wersjach. Zmiana Local/Copilot i komenda `Chat: Open Chat (Ask)` to opisane przez użytkowników obejścia, nie gwarantowana poprawka. | [Issue #341497](https://github.com/microsoft/vscode/issues/341497) |

Autor #340830 opisuje też użycie Claude harness z `promptCacheTtl: "1h"` jako własne obejście. Nie zweryfikowano go niezależnie ani nie wykazano, że działa w Copilot harness; przed użyciem sprawdź wersję, zasady organizacji i logi.

## Handoff, subagenci i cache

- **Handoff** przełącza aktywnego agenta w rozmowie z jej kontekstem i przygotowanym promptem; przycisk pozwala przejrzeć etap przed kolejnym. Deklaratywne `handoffs` są obecnie wspierane tylko w **Local harness**, oznaczonym jako przestarzały. Z kolei **subagent** wykonuje wydzielone zadanie w osobnym kontekście i zwraca wynik głównemu agentowi bez przełączenia głównej rozmowy. Oddzielny kontekst nie oznacza osobnego zestawu plików. [Handoffs](https://code.visualstudio.com/docs/agent-customization/custom-agents#_handoffs), [subagents](https://code.visualstudio.com/docs/agents/run/subagents).
- **Cache promptu nie jest pamięcią rozmowy ani gwarancją niższego rachunku.** W bezpośrednim API Anthropic domyślny TTL wynosi 5 minut i odnawia się przy trafieniu; opcja 1h ma droższy zapis. Trafienie wymaga zgodnego prefiksu, a modyfikacja definicji narzędzi może unieważnić cache. Są też minimalne progi długości. Warunki API Anthropic nie są automatycznie cennikiem lub gwarancją działania Copilota. [Anthropic: prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching).
- **Pomiar zamiast założeń:** VS Code wskazuje Agent Debug Logs i Cache Explorer do sprawdzenia tokenów oraz trafień cache. Subagenci wykonują własne zapytania, więc mniejszy kontekst głównego agenta nie oznacza koniecznie mniejszego łącznego kosztu. [Optymalizacja zużycia](https://code.visualstudio.com/docs/agents/guides/optimize-usage), [subagents](https://code.visualstudio.com/docs/agents/run/subagents#_when-to-use-subagents).

## Zweryfikowane odnośniki i ważne artykuły

| Źródło | Dlaczego warto |
|---|---|
| [Dokumentacja GitHub Copilot](https://docs.github.com/en/copilot) oraz [ustawienia AI VS Code](https://code.visualstudio.com/docs/agents/reference/ai-settings) | Punkty wejścia do dokumentacji produktu i aktualnych nazw ustawień. |
| [Konfiguracja agentów VS Code](https://code.visualstudio.com/docs/agent-customization/custom-agents) oraz [subagents](https://code.visualstudio.com/docs/agents/run/subagents) | Różnice ról, delegowania i zgodności z harnessami. Stare adresy `/docs/copilot/customization/custom-agents` i `/docs/copilot/agents/subagents` przekierowują do tych stron. |
| [MCP w VS Code](https://code.visualstudio.com/docs/agent-customization/mcp-servers) oraz [architektura MCP](https://modelcontextprotocol.io/docs/learn/architecture) | Protokół udostępnia m.in. tools, resources i prompts; lokalny serwer może uruchamiać kod, więc sprawdź wydawcę i uprawnienia. Nie umieszczaj sekretów w czacie ani współdzielonej konfiguracji. Stary adres `/docs/copilot/customization/mcp-servers` przekierowuje do dokumentacji MCP w VS Code. |
| [MkDocs: konfiguracja](https://www.mkdocs.org/user-guide/configuration/) | `mkdocs.yml` wymaga `site_name`; `docs_dir` domyślnie wskazuje `docs`, a `--strict` traktuje ostrzeżenia jako błędy. |
| [Awesome Copilot](https://github.com/github/awesome-copilot) | Katalog społecznościowych agentów, instrukcji, skills i pluginów; repozytorium zaleca sprawdzenie zawartości przed instalacją. |
| [Anthropic: How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system) | Wynik **90,2%** dotyczy konkretnego wewnętrznego testu researchowego: Opus 4 z subagentami Sonnet 4 wobec samego Opus 4. To nie jest uniwersalna poprawa jakości zadań programistycznych; autorzy opisują również większe zużycie tokenów. |
| [VS Code: optymalizacja użycia AI](https://code.visualstudio.com/docs/agents/guides/optimize-usage) | Praktyczne wskazówki o pomiarze, kontekście, kosztach delegowania i doborze modelu. |

## Ograniczenia

- Nie wszystkie ustawienia i linki podane przez Karola oraz prowadzącego zostały zweryfikowane indywidualnie. Wskazane wyżej źródła są wyborem, a nie pełnym audytem listy.
- Przy sprawdzaniu pomocniczy adres `https://code.visualstudio.com/docs/copilot/chat/chat-context` oraz `https://docs.github.com/en/copilot/concepts/agents/about-agentic-memory` zwróciły HTTP 404. Nie były to adresy podane w prośbie; ich niedostępność nie dowodzi braku odpowiednich funkcji. Pozostałych 46 adresów z metadanych kursu nie audytowano zbiorczo.
- Brak testu na żywo cache, ustawień, dostępności modeli i zachowania konkretnej instalacji; publiczne zgłoszenia i komentarze nie zastępują takiego testu.