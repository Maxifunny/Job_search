# Task: CV Apply Agent — kolejka ofert do auto-aplikacji

**Branch:** `cursor/cv-apply-<suffix>`  
**Moduły (do zbudowania):** `src/job_search/applications/` (nowy), opcjonalnie `cli apply`  
**Zależności:** gotowe `memory/`, `matching/`, `notifications/` (wzór zapytań)  
**Priorytet:** po działającym `match` + `recommendations`

---

## Cel

Moduł samoczynnego wysyłania CV **nie czyta pliku z ofertami** i **nie wymaga osobnego HTTP API**, dopóki działa w tym samym procesie / na tej samej maszynie co Job Search.

Źródło prawdy: **SQLite/PostgreSQL** (`DATABASE_URL`) — tabela `recommendations` + join do `job_offers`, z wykluczeniami jak w notifierze.

```
MATCH → RECOMMEND → [NOTIFY email] → APPLY (CV)
                         │
                         └─ ta sama baza; apply ma własny kanał audytu
```

Powiązane: [notifier-agent.md](notifier-agent.md), [architecture.md](../architecture.md).

---

## Jak odpytywać bazę (kontrakt dla implementacji)

### Zasada

1. Bierz **tylko oferty już w `recommendations`** dla danego `candidate_name` (to są zaakceptowane po matchu).
2. Join do `job_offers` po `job_offer_id` — stamtąd `url`, `title`, `company`, `source`, `sector`.
3. **Wyklucz** oferty, których nie wolno ruszać (patrz niżej).
4. Po udanej aplikacji **zapisz status** w DB (nie w pliku).

Nie używaj:

- surowego scrapa / `job_offers` bez rekomendacji,
- `list_recent_recommendations()` bez filtrów (nie wyklucza `applied` / hidden),
- eksportu JSON jako źródła produkcyjnego (OK tylko dry-run / fixture).

### Wzorzec do skopiowania

Istniejący kod: `NotificationRepository.list_pending_email_offers()` w  
`src/job_search/notifications/repository.py`.

Dla CV zrób **analogiczną** metodę, np. `ApplicationRepository.list_pending_apply_targets(...)`, z **własnym** kanałem w `notification_log` (lub nową tabelą — patrz „Zapis po aplikacji”).

### Filtry (wymagane)

Dla `candidate_name` z profilu (`CandidateProfile.name` / pole z JSON profilu):

| Warunek | Powód |
|---------|--------|
| `recommendations.candidate_name = :candidate` | tylko ten kandydat |
| `user_action IS NULL OR user_action != 'applied'` | już zaaplikowane ręcznie / mailem |
| `job_offer_id NOT IN hidden_offers` dla kandydata | ukryte / applied |
| `job_offer_id NOT IN notification_log` gdzie `channel = 'apply'` (lub brak w `application_log`) | nie aplikuj drugi raz |
| opcjonalnie: `job_offers.is_active = true` | nie wysyłaj na martwe oferty |
| opcjonalnie: `llm_score >= MIN` z `match_results` | twardszy próg auto-CV |

**Nie** filtruj po `notification_log.channel = 'email'` — mail ≠ aplikacja. Oferta może być w mailu i nadal czekać na apply (albo odwrotnie).

### Sortowanie i limit

- Sort: `recommendations.recommended_at DESC` (jak notifier).
- Limit: konfigurowalny (`APPLY_MAX_OFFERS`, domyślnie mały, np. 5) — auto-CV jest droższe / ryzykowne.

### Pseudokod zapytania

```python
# Pseudokod — zaimplementuj w ApplicationRepository (SQLAlchemy),
# wzorując się na NotificationRepository.list_pending_email_offers.

applied_or_open = or_(
    Recommendation.user_action.is_(None),
    Recommendation.user_action != "applied",
)
already_applied_ids = select(NotificationLog.job_offer_id).where(
    NotificationLog.candidate_name == candidate_name,
    NotificationLog.channel == "apply",  # NIE "email"
).scalar_subquery()
hidden_ids = select(HiddenOffer.job_offer_id).where(
    HiddenOffer.candidate_name == candidate_name,
).scalar_subquery()

stmt = (
    select(Recommendation, JobOffer)
    .join(JobOffer, JobOffer.id == Recommendation.job_offer_id)
    .where(
        Recommendation.candidate_name == candidate_name,
        applied_or_open,
        Recommendation.job_offer_id.not_in(already_applied_ids),
        Recommendation.job_offer_id.not_in(hidden_ids),
        JobOffer.is_active.is_(True),  # zalecane
    )
    .order_by(Recommendation.recommended_at.desc())
    .limit(limit)
)
# Dołącz opcjonalnie MatchResult.llm_score (najnowszy) jak w notifierze.
```

### DTO wyjściowe (minimalny kontrakt dla silnika CV)

Każdy element kolejki:

```python
@dataclass(frozen=True)
class ApplyTarget:
    recommendation_id: int
    offer_id: int
    title: str
    company: str
    url: str          # strona oferty / formularz — główny target przeglądarki
    source: str       # justjoin | pracuj_pl | nofluffjobs | linkedin
    sector: str
    recommended_at: datetime
    llm_score: float | None
```

Silnik CV dostaje listę `ApplyTarget` — **nie** dostaje raw SQL ani ścieżki do pliku SQLite.

### Sesja DB

Jak w `NotificationService` / `match_pending_offers`:

- `create_db_engine(get_settings().database_url)`
- `sessionmaker` → session
- repozytorium na session
- commit po sukcesie aplikacji; close w `finally`

Uruchamiaj CLI z **katalogu root repo** (`/workspace`), po `pip install -e .` i migracjach.

---

## Zapis po aplikacji (obowiązkowy write-back)

Po **udanym** złożeniu CV:

1. Ustaw `recommendations.user_action = 'applied'` **albo** wywołaj istniejące  
   `NotificationRepository.mark_applied(candidate_name=..., job_offer_id=...)`  
   (to też dodaje `hidden_offers` z `reason=applied` — preferowane, spójne z mailem).
2. Zaloguj kanał apply, żeby kolejka nie wzięła oferty ponownie:
   - **Opcja A (prostsza):** `notification_log` z `channel='apply'`, `recipient='cv-bot'`, subject opcjonalny.
   - **Opcja B:** nowa tabela `application_log` (status, error, submitted_at) — lepszy audyt; wtedy filtruj po niej zamiast po `notification_log`.

Po **nieudanej** próbie: nie ustawiaj `applied`; zaloguj błąd (log / `application_log.status=failed`), żeby można było retry z limitem.

Ręczne oznaczenie (bez bota) już istnieje:

```bash
python3 -m job_search.cli notify mark-applied --profile config/profiles/default.json --offer-id 123
```

---

## CLI (do zrobienia)

Propozycja komend (spójna z `notify`):

```bash
# Podgląd kolejki — bez wysyłki CV
python3 -m job_search.cli apply list --profile config/profiles/default.json --limit 5

# Dry-run: pobierz ApplyTarget, nie klikaj formularzy
python3 -m job_search.cli apply run --profile config/profiles/default.json --dry-run

# Produkcja (ostrożnie)
python3 -m job_search.cli apply run --profile config/profiles/default.json --limit 3
```

`apply list` ma wypisać JSON lub tabelę: `offer_id`, `title`, `company`, `url`, `source`, `llm_score`.

---

## Osobny proces / inna maszyna

Jeśli silnik CV **nie** siedzi w tym repo:

1. **Preferuj** wspólny Postgres (`DATABASE_URL`) + ten sam kod repozytorium (package `job_search`), **albo**
2. Cienkie read API dopiero wtedy, np.  
   `GET /api/v1/apply-targets?candidate=...&limit=5` zwracające listę `ApplyTarget`.  
   Nie buduj API „na zapas”, gdy wszystko jest lokalnie.
3. **Nie** montuj pliku SQLite przez sieć / sync plików.

Eksport do pliku tylko jako debug:

```bash
# przykład — zaimplementuj w apply list --format json > /tmp/targets.json
```

---

## Zakres prac agenta

- [ ] Dodać `src/job_search/applications/` (`repository.py`, `service.py`, ewentualnie `models` / migracja `application_log`).
- [ ] `list_pending_apply_targets(candidate_name, limit=...)` wg kontraktu powyżej.
- [ ] Write-back: `mark_applied` + log kanału `apply` (lub `application_log`).
- [ ] CLI: `apply list`, `apply run --dry-run`.
- [ ] Testy: filtry wykluczają `applied`, hidden, już zalogowany `apply`; email w `notification_log` **nie** blokuje apply.
- [ ] Nie implementować scrapingu portali ani SMTP — tylko kolejka + status.
- [ ] Integracja z konkretnym botem formularzy (Playwright itd.) — osobny PR / poza tym taskiem, za interfejsem `ApplyTarget`.

---

## Definition of Done

- Kolejka pochodzi wyłącznie z DB (recommendations + filtry).
- `apply list --dry-run` / `apply run --dry-run` pokazuje cele bez side-effectów poza odczytem.
- Po sukcesie oferta znika z kolejki i nie wraca w notifierze jako „do aplikowania” (spójne `mark_applied`).
- Brak zależności od ręcznego pliku CSV/JSON w ścieżce happy-path.
- `pytest` pokrywa filtry kolejki.

---

## Szybki kontekst dla agenta (ścieżki)

| Co | Gdzie |
|----|--------|
| Modele ORM | `src/job_search/memory/models.py` |
| Wzorzec listy pending | `src/job_search/notifications/repository.py` → `list_pending_email_offers` |
| Mark applied | ten sam plik → `mark_applied` |
| Session / engine | `src/job_search/memory/database.py` |
| Settings / `DATABASE_URL` | `config/settings.py`, `.env` |
| Profil kandydata | `config/profiles/*.json` → `candidate_name` |
| Init DB | `mkdir -p data && python3 -m job_search.cli init-db && python3 -m job_search.cli migrate` |
