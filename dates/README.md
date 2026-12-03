# Exam dates

One file per exam and cycle: `dates/<exam-id>.json`.

- No date is invented. An unknown day stays empty with an expected month.
- Each date is marked official, tentative or expected. Official and tentative dates carry a link to the exam body's own notice.

Fields in each event: `key`, `kind` (`form-open`, `form-close`, `correction`, `city-slip`, `admit-card`, `practicals`, `exam`, `result`), `label`, `date` (first day), `days`, `expected` (a month, while the day is not announced), `dateStatus`, `sourceUrl`, `sourceName`, `official`, `checkedOn`, and an optional `note`.

`official` is true only when the date was read on the exam body's own page. An entry with `official: false` came from a news portal: the app does not treat it as confirmed until it is checked.
