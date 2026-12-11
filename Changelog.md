# Changelog

Format loosely follows [Keep a Changelog](https://keepachangelog.com/). This repo has no tagged releases; the entries under "Earlier work" are reconstructed from the README.

## [Unreleased]

### Added
- `CLAUDE.md`, `Changelog.md` and `overview_architecture.md` (high / medium / low level documentation)
- README badges (license, Python) and a Documentation section

## Earlier work

- Selenium Grid (hub + Chrome, Firefox, Edge nodes) via Docker Compose; one `driver` fixture parametrised over three browsers with `webdriver.Remote`
- Page Objects for login, inventory, cart and checkout; five cross-browser flows in `tests/test_cross_browser.py`
- Firefox fix: `InventoryPage.open_item` clicks the inner `div` instead of the zero-size anchor
- Failure screenshots saved to `screenshots/` and embedded in the pytest-html report
- GitHub Actions workflow: compose up, wait for hub and 3 nodes, pytest with HTML and JUnit reports, compose down, artifact upload
- MIT license
