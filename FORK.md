# FORK.md: zasady pracy w forku jakubwilk/n8n

To repozytorium jest **forkiem n8n** (`n8n-io/n8n`) używanym do budowania własnych obrazów n8n dla serwera produkcyjnego (Coolify). Instrukcje upstream są w `AGENTS.md`. Ten plik opisuje to, co jest specyficzne dla forka, i ma pierwszeństwo przed `AGENTS.md` we wszystkim, co dotyczy gałęzi, synchronizacji i wydań.

Komunikacja z właścicielem repozytorium: po polsku.

## Najważniejsze zasady

1. **Na produkcję trafia wyłącznie stabilny kod n8n**, czyli wydanie wskazywane przez upstreamowy tag `stable` (np. `n8n@2.47.4`). Nigdy nie merguj upstreamowego `master` (ani `master` forka) do `dev` ani `build`. `master` n8n to niewydany kod deweloperski.
2. **Wszystkie zmiany idą przez pull requesty na GitHubie.** Nie rób lokalnego `git merge` do `dev` ani `build` z pushem. Pracujesz na gałęzi, robisz push i otwierasz PR.
3. **Bez force-pushy na `dev` i `build`**, chyba że właściciel wprost o to poprosi.
4. **Scalenie PR do `build` = wdrożenie na produkcję.** Workflow buduje obrazy i sam aktualizuje n8n w Coolify. Nie scalaj niczego do `build` bez wyraźnej zgody właściciela. Nie łącz się z serwerem ani z API Coolify z tego repozytorium. Dokumentacja serwera jest w osobnym projekcie (`D:\04.devops\ovh`).
5. **Claude nie robi commitów, push ani PR.** Zostawia zmiany w drzewie roboczym i na koniec podaje listę zmienionych plików. Właściciel sam dzieli zmiany na commity. Założenie gałęzi i lokalne testy są w porządku.

## Gałęzie

| Gałąź | Rola | Skąd przychodzą zmiany |
|---|---|---|
| `master` | lustro upstream `master` (przycisk „Sync fork”) | tylko z upstream. Nic z niej nie budujemy ani nie mergujemy dalej |
| `dev` | **gałąź domyślna**: stabilny tag upstream + własne zmiany | PR z gałęzi funkcji (squash) i PR z tagiem upstream (merge commit) |
| `build` | wersja produkcyjna. Push uruchamia build obrazów **i automatyczne wdrożenie** | tylko PR `dev` → `build` (squash) |

**Nigdy nie klikaj „Sync fork” na `dev` ani `build`.** Przycisk porównuje je z upstreamowym `master` i wciągnąłby niewydany kod. „Sync fork” tylko na `master`, albo `gh repo sync jakubwilk/n8n -b master`. Komunikat „X commits ahead, Y behind n8n-io/n8n:master” przy `dev` jest normalny.

Remote `upstream` = `https://github.com/n8n-io/n8n.git` (dodaj go, jeśli go nie ma: `git remote add upstream https://github.com/n8n-io/n8n.git`).

## Metody scalania PR (ważne)

| PR | Metoda | Dlaczego |
|---|---|---|
| gałąź funkcji → `dev` | **Squash and merge** | czysta historia własnych zmian |
| tag upstream (`upstream/n8n-X.Y.Z`) → `dev` | **Create a merge commit** | squash zgubiłby historię upstream. Przy następnych aktualizacjach git porównywałby wszystko od starego wydania i konfliktów byłoby coraz więcej |
| `dev` → `build` | **Create a merge commit** | squash tworzy na `build` commit, którego `dev` nie ma. Merge-base zostaje na starym wydaniu i każdy kolejny PR `dev` → `build` ma konflikty (wersje w `package.json`, `CHANGELOG.md`) |

Przy merge commit nic nie trzeba wciągać z `build` do `dev`. Kolejne PR-y `dev` → `build` są bez konfliktów, dopóki nikt nie zmienia `build` inaczej niż PR-em z `dev`. Historia wydań produkcyjnych, jeden wpis na wydanie:

```bash
git log --first-parent --oneline origin/build
```

Ruleset `build: tylko merge commit` w repozytorium blokuje squash w PR-ach do `build`.

### PR `dev` → `build` ma konflikt

Zdarza się, gdy na `build` trafił squash albo inny commit spoza `dev`. Najpierw sprawdź, że pliki na `build` są dokładnie takie jak w którymś commicie `dev` (czyli `build` nie ma własnych zmian):

```bash
git fetch origin
git log origin/dev --format='%h %T' | grep "$(git rev-parse 'origin/build^{tree}')"
#   wynik = commit dev z identycznymi plikami -> można bezpiecznie kontynuować
#   brak wyniku = build ma coś, czego nie ma dev -> nie kontynuuj, wyjaśnij to najpierw
```

Jeśli jest wynik, zapisz historię `build` w `dev` bez zmiany plików:

```bash
git checkout -b chore/align-build-history origin/dev
git merge -s ours origin/build -m "chore: record build history in dev (no file changes)"
git diff origin/dev --stat   # musi być pusto
git push -u origin chore/align-build-history
```

PR do `dev` scal przez **Create a merge commit** (squash nic nie naprawi). Potem PR `dev` → `build` jest bez konfliktów.

## Aktualizacja n8n do nowego stabilnego wydania

Workflow `.github/workflows/upstream-stable-check.yml` raz dziennie sprawdza upstreamowy tag `stable`. Jeśli wskazuje wydanie, którego nie ma w `dev`:

1. Tworzy gałąź `upstream/n8n-X.Y.Z` z `dev` i robi na niej `git merge --no-ff n8n@X.Y.Z`. Konflikty w plikach własnych forka (`FORK.md`, `CLAUDE.md`, `.github/workflows/build-coolify-images.yml`, `.github/workflows/upstream-stable-check.yml`) rozwiązuje wersją z `dev`.
2. Otwiera PR do `dev` z tytułem `chore: merge n8n@X.Y.Z (stable) into dev`.
3. Właściciel przegląda PR i scala go przez **Create a merge commit**. Workflow nie scala niczego sam.

Jeśli dla gałęzi istnieje już jakikolwiek PR (także zamknięty), workflow nic nie robi. Zamknięcie PR bez scalania oznacza więc „pomiń to wydanie”.

Workflow zakłada issue „Nowe stabilne wydanie n8n: n8n@X.Y.Z” zamiast PR, gdy:
- merge ma konflikty w innych plikach (lista plików jest w issue),
- brakuje sekretu `UPSTREAM_SYNC_TOKEN`,
- utworzenie PR się nie powiodło.

Wtedy użyj procedury ręcznej poniżej.

**Sekret `UPSTREAM_SYNC_TOKEN`:** fine-grained PAT tylko na `jakubwilk/n8n` z uprawnieniami Contents, Pull requests i Workflows (Read and write). `GITHUB_TOKEN` nie wystarczy, bo GitHub odrzuca push zmian w `.github/workflows/` bez uprawnienia Workflows. Po wygaśnięciu tokenu workflow wraca do zakładania issue.

Procedura ręczna (właściciel albo Claude na prośbę właściciela):

```bash
# 1. Pobierz tagi upstream. --force, bo tag `stable` jest przesuwany przez upstream.
git fetch upstream --tags --force

# 2. Ustal wydanie wskazywane przez `stable`
git tag --points-at "stable^{commit}" | grep -E '^n8n@[0-9]+\.[0-9]+\.[0-9]+$'
#    -> np. n8n@2.48.2 (dalej: X.Y.Z)

# 3. Sprawdź, czy dev już go nie zawiera (wynik "zawiera" = nic do zrobienia)
git fetch origin
git merge-base --is-ancestor "n8n@X.Y.Z^{commit}" origin/dev && echo zawiera || echo brak

# 4. Gałąź aktualizacji z dev i merge tagu
git checkout -b upstream/n8n-X.Y.Z origin/dev
git merge --no-ff "n8n@X.Y.Z" -m "chore: merge n8n@X.Y.Z (stable) into dev"
#    Konflikty: w plikach upstream bierz wersję upstream, chyba że plik zawiera własną
#    zmianę z dev. Własne pliki forka (FORK.md, linia @FORK.md w CLAUDE.md,
#    .github/workflows/build-coolify-images.yml, .github/workflows/upstream-stable-check.yml)
#    zawsze zachowaj.

# 5. Push i PR do dev, scalany przez "Create a merge commit"
git push -u origin upstream/n8n-X.Y.Z
```

Po scaleniu:
- Zamknij issue, jeśli powstało.
- **Nowe workflowy upstream wyłączają się automatycznie.** Merge tagu może dodać nowe pliki w `.github/workflows/`, które w forku są domyślnie włączone. Job `disable-upstream-workflows` w `Upstream stable check` wyłącza je po każdym pushu na `dev`, który zmienia `.github/workflows/`, oraz codziennie. Workflow upstream z wyzwalaczem `push` bez filtra gałęzi może raz wystartować na samym pushu merge, zanim zostanie wyłączony. Ręczna alternatywa (PowerShell):
  ```powershell
  (gh workflow list -R jakubwilk/n8n --all --limit 300 --json id,name,path,state | ConvertFrom-Json) |
    Where-Object { $_.state -eq 'active' -and $_.path -notmatch 'build-coolify-images|upstream-stable-check' } |
    ForEach-Object { gh workflow disable $_.id -R jakubwilk/n8n }
  ```
  Aktywne mają zostać tylko `Build Coolify images` i `Upstream stable check`.

### Dużo konfliktów po zmianie linii wydań (np. 2.49.x → 3.x)

Czasem issue wymienia dziesiątki albo setki plików z konfliktem, prawie wszystkie spoza listy modyfikacji poniżej. Przyczyna: `dev` stoi na gałęzi poprawek upstream (np. 2.49.x), a nowy tag `stable` leży na innej linii (np. 3.x). Obie linie mają te same poprawki, wprowadzone osobno, i to one kolidują. Ręczne rozwiązywanie takich konfliktów nie ma sensu.

Zasada: treść merge commita = nowy tag + różnica „poprzedni tag upstream → `dev`”, czyli same zmiany forka. Merge commit dalej ma dwóch rodziców (`dev` i tag), więc historia upstream zostaje jak przy zwykłym merge. Tak zrobiono aktualizację do 3.4.1 (PR #42).

Kroki 1–3 jak w procedurze ręcznej, potem:

```bash
# 4. Poprzedni tag upstream w dev (najwyższa wersja, którą dev zawiera)
OLD=$(git tag --merged origin/dev --sort=-v:refname 'n8n@*' | grep -E '^n8n@[0-9]+\.[0-9]+\.[0-9]+$' | head -1)

# 5. Symulacja: zmiany forka nałożone na nowy tag. Niczego nie zmienia w repozytorium.
git merge-tree --write-tree --name-only --merge-base="$OLD^{commit}" "n8n@X.Y.Z^{commit}" origin/dev
#    1. linia = drzewo wynikowe (dalej: <drzewo>), potem pliki z konfliktem.
#    Konflikty mają być tylko w plikach forka. Inaczej przerwij i wyjaśnij przyczynę.

# 6. Gałąź z dev, merge bez commita, potem podmiana treści na <drzewo>
git checkout -b upstream/n8n-X.Y.Z origin/dev
git merge --no-ff --no-commit "n8n@X.Y.Z"   # konflikty z tego kroku pomiń
git read-tree -u --reset <drzewo>           # nadpisuje indeks i drzewo robocze, merge zostaje w toku

# 7. Rozwiąż markery w plikach z listy z kroku 5 (zwykle zachowaj obie strony), potem git add
git grep -n '^<<<<<<< '                     # musi być pusto

# 8. Różnica względem tagu = tylko pliki forka
git diff --cached --name-only "n8n@X.Y.Z"
git commit -m "chore: merge n8n@X.Y.Z (stable) into dev"
```

Dalej jak w procedurze ręcznej: build i testy funkcji forka lokalnie, push, PR do `dev` z `Closes #<issue>`, scalenie przez **Create a merge commit**.

Uwagi:
- Na Windows pliki z kroku 7 mają w kopii roboczej końce linii CRLF. Szukając tekstu skryptem, uwzględnij `\r\n`.
- Jeśli plik z tabeli modyfikacji zniknie z różnicy w kroku 8, upstream wprowadził tę samą zmianę. Usuń go wtedy z tabeli (tak było z `folders.api.ts` w 3.4.1).

## Własne zmiany w n8n

1. `git checkout -b feature/<nazwa> origin/dev`
2. Zmiany, commity. Jeśli na `dev` coś doszło w międzyczasie, wciągnij `dev` do swojej gałęzi.
3. `git push -u origin feature/<nazwa>` → PR do `dev` → **Squash and merge**.

Własne zmiany trzymaj możliwie małe i odseparowane od kodu upstream, bo każda aktualizacja n8n może dać w nich konflikt.

## Modyfikacje względem n8n

To oprogramowanie jest zmodyfikowaną wersją n8n. Licencja Sustainable Use License (`LICENSE.md`) wymaga wyraźnej informacji o modyfikacjach w zmienionych kopiach. Ta lista jest tą informacją. Dopisz tu każdą nową własną zmianę w kodzie n8n.

| Zmiana | Pliki |
|---|---|
| Długie nazwy folderów i workflowów zawijają się w filtrach (dropdown) | `features/core/folders/components/FolderFilterDropdown.vue`, `features/credentials/components/WorkflowFilterDropdown.vue` |
| Listy zasobów (workflowy, credentiale, egzekucje, data tables, agenty, zmienne) mają co najmniej 60% wysokości okna i odstęp na dole. Gdy nagłówek i lista się nie mieszczą, przewija się cała treść strony | `app/components/layouts/PageViewLayoutList.vue`, `app/components/layouts/ResourcesListLayout.vue`, `features/execution/executions/components/global/GlobalExecutionsList.vue` (komentarze `Fork:`) |
| Sekcja „Folders” w lewym panelu: lista folderów głównych z projektu Personal. Widoczna tylko z licencją folderów (`feat:folders`) i przy rozwiniętym panelu | nowy `features/core/folders/components/PersonalFoldersNavigation.vue`, wpięcie w `features/collaboration/projects/components/ProjectNavigation.vue` (komentarz `Fork:`), klucz `projects.menu.folders` w `@n8n/i18n/src/locales/en.json` |
| Sekcja „Server” na Overview: CPU, RAM i dysk serwera z wykresami z ostatniej godziny. Moduł backendu `host-stats`, domyślnie wyłączony | nowy moduł `packages/cli/src/modules/host-stats/`, typy `packages/@n8n/api-types/src/host-stats.ts` (eksport w `index.ts`), nazwa w `MODULE_NAMES` w `packages/@n8n/backend-common/src/modules/modules.config.ts`, nowy katalog `features/fork/host-stats/` (dane w store Pinia `hostStats.store.ts`, więc panel nie miga przy zmianie zakładki), wpięcie w `features/collaboration/projects/components/ProjectHeader.vue` (komentarz `Fork:`), klucze `hostStats.*` w `@n8n/i18n/src/locales/en.json` |
| Filtr „Folders” na liście workflowów. Obejmuje podfoldery. Na stronie projektu pokazuje foldery tego projektu, a na Overview foldery projektu Personal | nowy `features/core/folders/components/FolderFilterDropdown.vue`, `app/views/WorkflowsView.vue` (komentarz `Fork:` przy `folderFilterProjectId`), `parentFolderIds` w `app/stores/workflowsList.store.ts`, nowy `packages/cli/src/workflows/folder-filter.ts`, wywołanie w `packages/cli/src/workflows/workflows.controller.ts`, `packages/cli/src/middlewares/list-query/dtos/workflow.filter.dto.ts`, klucze `workflows.filters.folders*` w `@n8n/i18n/src/locales/en.json` |
| Filtr „Used in workflows” na liście credentiali | nowy `features/credentials/components/WorkflowFilterDropdown.vue`, nowy `features/credentials/composables/useCredentialWorkflowFilter.ts`, `features/credentials/views/CredentialsView.vue`, klucze `credentials.filters.workflows*` w `@n8n/i18n/src/locales/en.json` |
| Animowana ramka gradientowa (róż i szary) przy najechaniu na elementy z obramowaniem i przy fokusie pól. W spoczynku wygląd się nie zmienia. Obramowania ze znaczeniem (błąd, ostrzeżenie, zaznaczenie, nieaktywne), canvas i node creator zostają bez zmian. Przy `prefers-reduced-motion` ramka się nie obraca | nowy plugin PostCSS `packages/frontend/editor-ui/postcss/fork-hover-gradient.cjs`, wpięcie w `packages/frontend/editor-ui/postcss.config.cjs` (komentarz `Fork:`), nowy `app/css/fork/_hover-gradient.scss` (animacja, ramki pól Element Plus), import w `app/css/index.scss` (komentarz `Fork:`) |

Ścieżki `features/...` i `app/...` są względem `packages/frontend/editor-ui/src/`. Przy konflikcie w tych plikach podczas merge tagu upstream zachowaj zmianę z listy.

Nie zmieniamy plików `.ee.` (licencja `LICENSE_EE.md`) i nie obchodzimy sprawdzania licencji.

## Sekcja „Server” na Overview

Moduł `host-stats` pokazuje pod paskiem Insights zużycie CPU, RAM i dysku serwera. Backend co 5 s czyta `/proc/stat`, `/proc/meminfo` i `statfs('/')` i trzyma ostatnią godzinę próbek w pamięci. Docker nie izoluje tych plików, więc kontener n8n widzi wartości całego hosta. Kod nie uruchamia poleceń powłoki i nie potrzebuje sekretów.

- **Włączanie:** w Coolify na usłudze n8n ustaw `N8N_ENABLED_MODULES=host-stats`. Jeśli zmienna już istnieje, dopisz `host-stats` po przecinku. Bez zmiennej endpoint `GET /rest/host-stats` nie istnieje, a sekcji nie ma.
- **Dostęp:** owner i admin (scope `orchestration:read`). Member nie widzi sekcji, a endpoint zwraca mu 403.
- **Ograniczenia:** historia znika po restarcie n8n. Dysk to system plików, na którym leży kontener (zwykle główny dysk hosta). Statusu usług (`docker inspect`) nie ma, bo wymaga `docker.sock`.

## Build obrazów

- Workflow `.github/workflows/build-coolify-images.yml` uruchamia się przy pushu na `build` (czyli po scaleniu PR `dev` → `build`) albo ręcznie (`workflow_dispatch`).
- Robi `pnpm install --frozen-lockfile --trust-lockfile`, potem `pnpm build:docker` (`scripts/build-n8n.mjs` + `scripts/dockerize-n8n.mjs`, cele `n8n` i `runners` z `docker/docker-bake.hcl`) dla `linux/amd64`, i wypycha do GHCR:
  - `ghcr.io/jakubwilk/n8n:<wersja>-<sha7>`
  - `ghcr.io/jakubwilk/n8n-runners:<wersja>-<sha7>`
  - `<wersja>` pochodzi z `packages/cli/package.json`, `<sha7>` to 7 znaków SHA commita na `build`. Pakiety GHCR są publiczne.
  - oba obrazy dostają też ruchomy tag **`prod`**, którego używa produkcja.
- **Obrazy `n8n` i `n8n-runners` muszą mieć ten sam tag** (wymaganie n8n). Oba powstają w jednym przebiegu.
- Wszystkie pozostałe workflowy upstream są w forku wyłączone. Nie włączaj ich.

## Wdrożenie (automatyczne)

Po buildzie z gałęzi `build` ten sam workflow:
1. wywołuje deploy usługi n8n w Coolify (`POST /api/v1/deploy?uuid=0gd7ymn3h6oyfxjycxsdghwg`, token z sekretu `COOLIFY_TOKEN`; bez sekretu krok jest pomijany),
2. czeka na `https://ai-automation.underwolfstudio.com/healthz`. Brak odpowiedzi kończy przebieg błędem.

Po stronie serwera restart usługi zaczyna się od kontenera `db-backup`, który robi zrzut bazy. Dopiero potem startują n8n i worker z nowymi obrazami `:prod`. Migracje bazy n8n są jednokierunkowe, a zrzut pozwala wrócić.

Środowisko produkcyjne: n8n w queue mode (main + worker, każdy z runnerem), Redis, PostgreSQL 16. **Nowa wersja nie może być starsza niż ta, która działa.** Nigdy nie cofaj `build` do starszego wydania n8n, bo wdrożyłoby się automatycznie na bazę po nowszej migracji.
