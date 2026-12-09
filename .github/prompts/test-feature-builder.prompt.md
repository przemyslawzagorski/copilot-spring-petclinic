---
agent: Feature Builder
description: Test orkiestracji Researcher -> Implementer
---

Zaimplementuj następujące małe zadanie w aplikacji Petclinic:

Dodaj walidację adresu email właściciela: pole ma być opcjonalne, ale jeśli jest
podane, musi mieć poprawny format. Dodaj lub uzupełnij testy kontrolera dla
wartości poprawnej, pustej i niepoprawnej.

Wymagania dla orkiestracji:

1. Najpierw uruchom subagenta `Researcher`. Nie modyfikuj plików w tym kroku.
2. Przekaż wynik researchu subagentowi `Implementer`.
3. Implementer ma zmienić tylko pliki uzasadnione researchem i uruchomić
   najwęższe testy.
4. Na końcu pokaż: findings, changes, validation i remaining risks.

Nie pomijaj żadnego z dwóch subagentów i nie wykonuj implementacji samodzielnie.