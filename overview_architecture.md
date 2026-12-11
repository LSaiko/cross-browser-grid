# Overview and architecture

Three tiers: **High** (why and what), **Medium** (layout and how to run), **Low** (file and function notes).

---

## HIGH LEVEL

### Purpose

Prove that one test suite runs unchanged on Chrome, Firefox and Edge by delegating browser provisioning to a Selenium Grid, and record the real cross-browser differences found along the way.

### What is tested

Five user flows on saucedemo.com, each run once per browser (15 tests): successful login, locked-out login error, navigate to an item and back, sort via the `<select>`, and the checkout form flow (add item, cart, checkout info, finish).

### System under test

https://www.saucedemo.com (public React demo shop). The Grid itself is infrastructure, checked indirectly: CI waits for the hub to report ready and three nodes UP before running tests.

### Fit in a QA strategy

A compatibility layer on top of functional UI tests: a small smoke-level set of journeys across browser engines (Chromium, Gecko, Chromium-based Edge). It complements, rather than duplicates, a deeper single-browser suite.

### CI flow

`.github/workflows/test.yml` (workflow name `cross-browser-grid`) runs on push, pull request and manual dispatch.

```
checkout -> Python 3.12 -> pip install -> docker compose up -d
  -> poll /status until ready: true and >= 3 nodes UP (30 tries, 2 s apart)
  -> pytest -v --junitxml=report.xml --html=report.html --self-contained-html
  -> docker compose down -v (always)
  -> upload "reports" artifact (always), "screenshots" artifact (on failure)
```

### Key design decisions

- **RemoteWebDriver through a Grid**: one fixture and code path; browser versions pinned by image tag, not by the runner
- **Fixture parametrisation** over browsers, so every test automatically fans out
- **Each node offers 2 slots** and the hub load-balances, so `pytest -n` runs in parallel
- **Explicit waits, no sleeps**, to absorb slow Firefox startup
- **Locator chosen for the element that paints**, driven by the Firefox finding

---

## MEDIUM LEVEL

### Module map

| Path | Role |
|---|---|
| `docker-compose.yml` | `selenium-hub` (4442/4443/4444, healthcheck) and `chrome`, `firefox`, `edge` nodes, all `4.27` images |
| `conftest.py` | `HUB_URL`, `OPTIONS` map, `driver` fixture, screenshot-on-failure hook |
| `pages/base_page.py` | `find`, `find_all`, `click` (retrying), `type`, `text_of` |
| `pages/{login,inventory,cart,checkout}_page.py` | per-page locators and actions |
| `tests/test_cross_browser.py` | the five flows |
| `pytest.ini` | `testpaths = tests` only |
| `docs/grid-console.png` | screenshot of the Grid console |

### Data and fixture flow

1. `driver` is parametrised from `BROWSERS` (default `chrome,firefox,edge`)
2. For each param it builds the matching Options class, adds `--window-size=1280,900`, creates `webdriver.Remote(HUB_URL, options=...)`, sets the window size and yields
3. Teardown quits the session (frees the Grid slot)
4. The `inventory` fixture in the test module logs in as a ready-made starting state
5. On failure the hook writes `screenshots/<test id>.png` and embeds it in the HTML report

### Grid topology

```
pytest -> selenium-hub :4444 (router, distributor, session map; event bus 4442/4443)
             -> node-chrome (2 slots) | node-firefox (2 slots) | node-edge (2 slots)
```

Nodes join via `SE_EVENT_BUS_HOST=selenium-hub`; `SE_NODE_MAX_SESSIONS=2`; `shm_size: 2g` avoids Docker's small `/dev/shm` crashing browsers.

### Running locally

See `CLAUDE.md`. Requires Docker and Python. `pytest -n` additionally needs `pytest-xdist` (not listed in `requirements.txt`).

### Running in CI

Described above. The Grid runs as containers on the Ubuntu runner.

### Reporting

- `report.html` (pytest-html, self-contained) and `report.xml` (JUnit): `reports` artifact on every run
- `screenshots/`: artifact on failure
- Grid console at http://localhost:4444/ui/ while the stack is up

---

## LOW LEVEL

### `conftest.py`

- `HUB_URL` env var, default `http://localhost:4444/wd/hub`
- `OPTIONS`: `chrome`, `firefox`, `edge` to the Selenium Options classes. Adding a browser means one entry here plus one compose service
- `driver(request)`: `request.param` is the browser name; an unknown name in `BROWSERS` raises `KeyError`
- `pytest_runtest_makereport`: hookwrapper; only acts when the call phase failed and a `driver` funcarg exists

### `pages/base_page.py`

- `BasePage(driver, timeout=15)`: `wait` and `retry_wait`; `retry_wait` ignores stale, click-intercepted and not-interactable exceptions
- `click` retries inside `retry_wait` because React re-renders can stale the element between locate and click

### Page objects

- Locators are `(By, value)` class constants: ids for form fields and buttons, `data-test='error'` for error text, class names for lists
- `InventoryPage._slug` builds the add-to-cart button id from a product name; `sort_by` uses `Select`; `open_item` clicks the inner `div.inventory_item_name` (XPath on class and text) because geckodriver will not click the zero-size anchor; `logout` and `go_to_cart` wait on navigation

### `tests/test_cross_browser.py`

- `inventory` fixture: opens the login page and logs in
- Tests: `test_login_success`, `test_login_locked_out_shows_error`, `test_navigate_to_item_and_back`, `test_sort_form_reorders_items`, `test_checkout_form_flow`

### Waits and retries

| Where | Mechanism |
|---|---|
| Element lookups | `WebDriverWait` 15 s, visibility |
| Clicks | `retry_wait` |
| CI grid readiness | shell loop, 30 x 2 s |
| Compose | hub healthcheck (5 s interval, 20 retries) |

No test-level reruns are configured.

### Environment variables

| Variable | Default | Where |
|---|---|---|
| `HUB_URL` | `http://localhost:4444/wd/hub` | `conftest.py` |
| `BROWSERS` | `chrome,firefox,edge` | `conftest.py` |
| `SE_EVENT_BUS_HOST`, `SE_EVENT_BUS_PUBLISH_PORT`, `SE_EVENT_BUS_SUBSCRIBE_PORT`, `SE_NODE_MAX_SESSIONS` | see compose file | node containers |

### Extension points

- New browser: add a compose service, an `OPTIONS` entry, and include it in `BROWSERS`/the CI node count check
- New flow: add a page method, then a test; it runs on all browsers automatically
- Scale a browser: `docker compose up -d --scale chrome=3`
