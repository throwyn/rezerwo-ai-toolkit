---
name: commit-push-pr
description: Commit, push i otwarcie PR dla bieżącej gałęzi zadania. Użyj, gdy użytkownik mówi "commit i push", "zacommituj i wypchnij", "otwórz PR", "wrzuć to na PR" albo po zakończeniu zmian w zadaniu (np. REZ-101). Nie używaj do samej diagnozy, do przeglądu diffu ani gdy użytkownik zabrania commitów.
allowed-tools: Read, Grep, Glob, Bash(git status:*), Bash(git diff:*), Bash(git branch:*), Bash(git fetch:*), Bash(git log:*), Bash(git add:*), Bash(git commit:*), Bash(git push:*), Bash(gh pr view:*), Bash(gh pr create:*), Bash(gh pr edit:*), Bash(npm test:*), Bash(dotnet test:*), Bash(dotnet build:*)
---

# Commit, push, PR

Domykasz zmiany w gałęzi zadania. Odpowiadasz po polsku, a komunikat commita piszesz po angielsku.

1. `git branch --show-current`. Jeśli gałąź to `claude/*`, `main` albo `master`, zatrzymaj się
   i zapytaj o gałąź zadania. Nie twórz nowej gałęzi bez zgody.
2. `git fetch origin`, potem `git status -sb`. Jeśli gałąź jest za origin, zatrzymaj się i zapytaj.
3. `git status --short` i `git diff --stat`. Dodawaj do commita tylko pliki źródłowe i testowe,
   wymieniając je jawnymi ścieżkami. Nie używaj `git add -A` ani `git add .`.
   Pomiń pliki planów i notatek (np. `.plans/`, `.knowledge/`), lokalne konfiguracje i sekrety.
4. Uruchom build i testy projektu. Podaj liczbę przejść. Jeśli coś nie przechodzi, nie commituj.
5. `git commit` z krótkim komunikatem po angielsku, opisującym zmianę.
6. `git push -u origin <gałąź>`. Nie używaj `--force` ani `--force-with-lease` bez pytania.
7. `gh pr view`. Jeśli PR nie istnieje, `gh pr create` z opisem po polsku w sekcjach:
   Cel, Zmiany, Testy, Ryzyka. Jeśli PR istnieje, zmień opis tylko na wyraźną prośbę.
8. Nie merguj PR-a, nie cofaj commitów i nie usuwaj gałęzi bez pytania.
9. Na końcu podaj hash commita, URL PR-a i liczbę przejść testów.
