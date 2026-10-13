---
description: "Test orkiestracji Researcher -> Implementer"
---

<!-- Źródło: .github/prompts/test-feature-builder.prompt.md -->

Deleguj to zadanie do subagenta `feature-builder`.

Zaimplementuj następujące małe zadanie w aplikacji Petclinic:

Dodaj walidację adresu email właściciela: pole ma być opcjonalne, ale jeśli jest
podane, musi mieć poprawny format. Dodaj lub uzupełnij testy kontrolera dla
wartości poprawnej, pustej i niepoprawnej.

Wymagania dla orkiestracji:

1. Najpierw zbadaj kod. Nie modyfikuj plików w tym kroku.
2. Przekaż wynik badania do etapu implementacji.
3. Implementacja ma zmienić tylko pliki uzasadnione badaniem i uruchomić
   najwęższe testy.
4. Na końcu pokaż: findings, changes, validation i remaining risks.

Subagenci `Researcher` i `Implementer` istnieją tylko w `.github/agents/`,
których Auggie nie wczytuje. Oba etapy wykonuje subagent `feature-builder`.
