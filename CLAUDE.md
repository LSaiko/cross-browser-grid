# CLAUDE.md

Guidance for AI assistants working in this repo. See also `README.md` and `overview_architecture.md`.

## What this is

One pytest suite run against Chrome, Firefox and Edge through a Selenium Grid (Docker Compose, `selenium/*:4.27` images) using `webdriver.Remote`. Target app: https://www.saucedemo.com. 5 test functions x 3 browsers = 15 tests.

## Commands

```bash
docker compose up -d                 # hub + chrome/firefox/edge nodes
pip install -r requirements.txt
pytest -v                            # all three browsers
BROWSERS=chrome pytest               # one browser (comma-separated list allowed)
pytest -n 6                          # parallel; needs pytest-xdist installed (not in requirements.txt)
docker compose down -v
```

Grid console: http://localhost:4444/ui/ (trailing slash matters); status: http://localhost:4444/status.

## Layout

- `docker-compose.yml`: hub plus three nodes (2 sessions each, `shm_size: 2g`)
- `conftest.py`: parametrised `driver` fixture (`webdriver.Remote` to `HUB_URL`), failure screenshot hook
- `pages/`: Page Objects (`BasePage`, login, inventory, cart, checkout)
- `tests/test_cross_browser.py`: the five flows
- `.github/workflows/test.yml`: compose up, wait for grid, pytest, compose down, upload artifacts

## Conventions

- Tests call page objects only; locators live in `pages/`
- Explicit waits (`BasePage.find`/`click`), no `time.sleep()`; if a browser is slow, raise the timeout for that browser, do not add sleeps
- Locate the element that actually paints (see the Firefox `<a href="#"><div>` finding in the README)
- Browser differences go in the README "Cross-browser differences found" section with evidence from a real run
- Pin browser versions through the image tag in `docker-compose.yml`, not local installs
- Never invent timings or pass counts; the README's numbers come from the author's runs
- Add notable changes to `Changelog.md`
