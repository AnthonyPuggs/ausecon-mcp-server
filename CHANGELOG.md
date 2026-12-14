# Changelog

All notable changes to `ausecon-mcp-server` are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres
to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.22.2] - 2026-12-14

### Removed

- RBA table D9 (Rural Debt by Lender) is no longer in the catalogue. The RBA discontinued it in
  November 2026 because the underlying data collection ceased, and withdrew the CSV this server
  read. Searches for "rural debt", "agricultural credit" and "farm debt" now find D14.1, which
  the RBA names as the continuing source: it publishes monthly lending to agriculture, forestry
  and fishing by business size.

### Fixed

- `get_derived_series` no longer repeats the `DERIVED_CONCEPT` dimension on every observation.
  It stays on the series descriptor, as for the other retrieval tools, which roughly halves the
  response (the full `yield_curve_slope` history drops from about 460 KB to 240 KB).
- `get_abs_dataset_structure` with an unknown dataflow id now says the dataflow appears unknown,
  renamed or retired and names `search_datasets` and `list_catalogue`, as `get_abs_data` already
  did. It previously returned only "failed with HTTP 404".
- `describe_dataset` with an unknown dataset id and `get_apra_data` with an unknown publication
  id now name the tools that list the valid ids.
- A parameter that does not apply to the chosen source (for example `series_ids` with
  `source="abs"`, or `include_structure` for an RBA table) now returns its message on its own,
  without an "Error calling tool" prefix, and no longer logs a traceback on the server.

## [1.22.1] - 2026-11-21

### Added

- The hosted server serves the ausecon icon at `/favicon.ico`, so clients that show a connector's
  favicon no longer fall back to the hosting provider's logo.

### Changed

- `get_abs_data`, `get_rba_table` and `get_apra_data` now say which curated indicators they share
  with `get_economic_series`, which returns several indicators in one result and one chart.
- `get_economic_series` now describes its concepts as ABS, RBA and APRA (it said ABS/RBA). The
  `table_id` parameter of `describe_dataset`, `get_apra_data`, `get_latest_observations` and
  `get_top_observations` now says it selects a table within an APRA publication.
- Tool and parameter descriptions now describe what each tool does rather than telling the model
  which tool to use (for example, "Prefer list_catalogue" and "Use abs for ..." are rephrased).
  A test checks every tool and parameter description for directive wording.

### Fixed

- `get_economic_series` `frequency` now accepts names (`monthly`, `Quarterly`, `daily`, `annual`,
  `event-driven`) as well as codes (`M`, `Q`, `D`, `A`, `E`). Its description offered "monthly",
  but only the codes were accepted, so `frequency="monthly"` always failed. An unknown frequency
  now lists the known ones, and an unsupported one names the concept's published frequency.
- `frequency` with several concepts no longer fails the whole call. It applies to each concept
  published at that frequency; the others keep their default, with a note in
  `metadata.warnings`. A request for the cash rate, mortgage rate and 10-year yield with
  `frequency="monthly"` now returns all three in one result and one chart.

## [1.22.0] - 2026-11-21

Guards against oversized requests and responses, clearer errors, and fixes for six RBA tables
that failed to load. Tool names and parameters are unchanged; the response contract gains one
optional field.

### Fixed

- A request for a whole ABS dataflow no longer crashes the hosted server. `get_abs_data` with no
  `key` downloaded the full dataflow (75 MB for CPI) before applying `last_n`, and parsing it ran
  the instance out of memory. ABS data downloads now stop at 5 MB and RBA table downloads at 8 MB,
  with an error that says how to narrow the request.
- Unfiltered retrievals return a bounded response. A whole RBA table such as F16 was over 100,000
  observations (10 MB), and one APRA publication over 3,800 series. Retrieval, latest and top
  tools now return at most 200 series and about 5,000 observations, keeping the most recent
  observations of each series, with a warning that says how to choose the rest. Derived
  indicators still compute from complete data.
- RBA tables A5, C8, C9, D9 and D10 now load. They use layouts and date formats the parser did not
  read: a "Mnemonic" series-ID row, labels split across rows, "Jun 1990", "30-Jun-21", and Excel
  serial dates.
- RBA table A3 now loads. The RBA split A3 into several files and retired `a3-data.csv`; the
  catalogue entry now points at the current ES balances and repo agreements file.
- A malformed ABS key now returns the ABS's reason ("Not enough key values in query, expecting 5
  got 2") and how to build a key, instead of "failed with HTTP 403". An unknown RBA table now
  points to `list_rba_tables` instead of "failed with HTTP 404".
- Input mistakes such as an unknown concept are logged as one warning line instead of a full
  traceback, so real failures stand out in the server logs.

### Added

- `metadata.series_dropped` in the response contract: how many series were left out when a
  request matched more series than one response holds.

## [1.21.3] - 2026-11-21

A chart display fix for combined results with different frequencies. Tool names, parameters and
the response contract are unchanged.

### Fixed

- Hovering over a chart that mixes frequencies now shows every series' value. The readout looked
  up each series on the hovered date only, so a quarterly series showed "—" under a cash rate
  decision date. Each series now shows the observation in effect, with its own period in brackets
  when that differs (for example "2.0% Household saving ratio (Q2 2023)").
- The data table no longer interleaves series observed on different schedules. Series that share
  a frequency keep one table; otherwise each frequency gets its own captioned table ("Quarterly",
  "As announced", "Daily"), so rows are no longer mostly blank. ABS and RBA monthly values for the
  same month now share a row.

## [1.21.2] - 2026-11-21

Inline chart unit fixes (#218). Tool names, parameters and the response contract are unchanged.

### Fixed

- Interest rates in one inline chart now share a y-axis. The RBA gives the cash rate in "Per
  cent" but lending rates and bond yields in "Per cent per annum", so a cash rate, mortgage rate
  and 10-year yield comparison was drawn as two stacked panels instead of one.
- `household_saving_ratio` now reports its unit as "Per cent". The ABS labels the series
  "Proportion", but its values are percentages (6.5 means 6.5%), so charts showed it without a
  % sign and on a separate axis from other rates.

## [1.21.1] - 2026-11-19

A chart display fix (#216). Tool names, parameters and the response contract are unchanged.

### Fixed

- Hovering over an inline chart no longer leaves a dot behind when the pointer moves away. The
  crosshair and readout disappeared, but each series' hover dot stayed, with its outline cutting
  a gap in the line around it (a stray cash rate dot in a combined unemployment and cash rate
  chart in claude.ai).

## [1.21.0] - 2026-11-19

Combined charts: `get_economic_series` takes a list of concepts and returns them in one response,
shown as one inline chart. Event-driven series such as the cash rate now keep the value in effect
at the start of a date window. A string `concept` and existing response fields are unchanged; the
response schema gains `source: "multiple"`, `components` and `date_window`.

### Added

- `get_economic_series` accepts a list of up to eight concepts and returns them together in one
  response, so a comparison such as unemployment and the cash rate appears as one inline chart.
  The response has `metadata.source = "multiple"` and a `metadata.components` list with each
  concept's own metadata (source, retrieval URL, semantic resolution, date window). A string
  `concept` behaves as before. `variant`, `geography` and `frequency` apply to a single concept
  only. The combined chart names each source in its header and footer and labels each
  series by its concept, such as "Headline CPI".
- `metadata.date_window` on RBA and APRA responses with date bounds: the applied `start` and
  `end` as ISO dates, and `carried_in`, the event-driven series that kept their last change
  before `start`.

### Fixed

- Event-driven series such as the cash rate target now keep the value still in effect when a
  date window opens. "Cash rate since 2019" used to begin at the June 2019 cut, leaving out the
  1.50% in effect from August 2016, and a window with no rate change in it (such as 2024)
  returned no observations at all.
- Inline charts: an ABS series title such as "Unemployment rate / Persons / Total (age) /
  Seasonally Adjusted / Australia / Monthly" is now shown as "Unemployment rate", with the other
  dimensions on a smaller line underneath. All-caps RBA table titles are shown in title case.
  ABS "Percent" and RBA "Per cent" now display as one unit, so they share an axis. A step line
  starts at the window start and stops at the window end instead of running on to the
  retrieval date.

## [1.20.1] - 2026-11-19

Connector directory readiness: descriptive chart wording, a data licensing page and clearer
independence disclaimers. Tool names, parameters and the response schema are unchanged.

### Added

- A Data Sources and Licensing page in the docs (and a pointer from the README) covering the
  ABS, RBA and APRA CC BY 4.0 licences, how to attribute each agency, and the exceptions in
  their terms (third-party material, the RBA's cash rate and financial data terms).
- Clearer independence disclaimers: ausecon is not affiliated with, endorsed by or operated by the
  Australian Government, the ABS, the RBA or APRA. The statement now appears under the README
  tagline and in a new README Disclaimer section, in a note on the docs homepage, in a footer on
  every docs page, and in the PyPI and MCP registry descriptions. "Official Australian economic
  data" is reworded to "Australian economic data from official sources".

### Changed

- The chart wording that the model reads (`metadata.chart_note`, the five chart tool
  descriptions, and the chart view's context summary) now states that the data is already on
  screen and that another chart would duplicate it, instead of telling the model not to draw
  one. Anthropic's connector directory rejects tool text that instructs Claude or interferes
  with its other tools; a test now guards against imperative wording returning.

## [1.20.0] - 2026-11-18

Inline charts in claude.ai, Claude Desktop and other MCP Apps clients (#202-#212), plus two fixes
to dataset and series lookups. Tool names and parameters are unchanged; the response schema
gains one optional field, `metadata.chart_note`.

### Added

- Inline charts for clients that support MCP Apps (claude.ai, Claude Desktop and other
  `io.modelcontextprotocol/ui` hosts). The five retrieval tools (`get_economic_series`,
  `get_derived_series`, `get_rba_table`, `get_abs_data` and `get_apra_data`) now point at a new
  `ui://ausecon/series-chart.html` resource. It draws results with up to eight series as an
  interactive line chart with a latest-value headline, a hover readout, source warnings and a
  data table. Single-date results, such as a `last_n=1` lookup, show the date and a list of
  values instead, and wider results show a one-line prompt to ask for fewer series. Tool errors
  appear in the chart frame as one short sentence; the full message still goes to the model.
  The page is a single self-contained file that makes no network requests. Other clients,
  Claude Code among them, ignore it and get the same JSON as before.
- `metadata.chart_note`: when a client declares MCP Apps support and the result is drawn as a
  chart, the JSON carries a note that the chart is already on screen (on mobile as well as
  desktop), so the model summarises the data instead of drawing a second chart. It sits inside
  the JSON so the result stays one valid document for code execution. The tool descriptions say
  the same, and the chart tells hosts that accept context updates what it is showing. Text-only
  clients never receive the field.

### Changed

- New logo: Australia drawn as a grid of dots, with a gold line of highlighted dots rising from
  west to east. It replaces the README banner, the docs-site navbar logo and the MCP server
  icon (`ausecon-icon.svg`). The docs site now also serves an SVG favicon, a `favicon.ico`
  fallback and an Apple touch icon. Master SVGs are in `assets/logo.svg` (128 px and up) and
  `assets/logo-small.svg` (a coarser grid for 64 px and below).
- The project name is now written in lowercase everywhere users see it, matching the logo
  and the package: "ausecon MCP Server" in the docs-site title, the server card's
  `displayName` and the MCP icon, and "ausecon" in resource names, the chart page title and
  the response schema title. Python class names such as `AuseconError` are unchanged.

### Fixed

- Dataset identifiers are now case-insensitive. RBA table IDs written in capitals, as the RBA
  writes them (`F2`, `G1`), used to fail with HTTP 404 in `get_rba_table`,
  `get_latest_observations` and `get_top_observations`, and with "unknown dataset" in
  `describe_dataset`. Lowercase ABS and APRA IDs (`cpi`, `adi_monthly`) failed the same way in
  `describe_dataset`, `get_apra_data` and the `ausecon://` catalogue resources. Every entry point
  now maps an identifier to the catalogue's own spelling before using it. RBA IDs outside the
  catalogue are lowercased, matching the RBA's CSV filenames.
- `series_ids` that match nothing in an RBA table or APRA publication now return an error
  naming the closest real IDs and listing the dataset's series, instead of an empty result. In
  claude.ai, Claude guessed `FCMYGBAG2` for the F2 2-year yield (the real ID is `FCMYGBAG2D`),
  got nothing back, and needed two more calls to find the codes. When only some IDs match, the
  result keeps the matches and adds a warning about the rest.

## [1.19.0] - 2026-11-18

Hardening for the hosted HTTP server against bursts of traffic (#199). Tool names, parameters and
the response contract are unchanged.

### Fixed

- The in-memory cache no longer grows without limit. Cache keys include caller-chosen date ranges,
  so cycling through ranges could exhaust a small hosted instance. Each source's memory cache now
  holds at most 16 MB of serialised JSON (`AUSECON_CACHE_MAX_MEMORY_MB`) and drops the least
  recently used entries first. Disk is still the complete store, so dropped entries are served
  from disk.

### Added

- At most four requests are sent to each of ABS, RBA and APRA at once
  (`AUSECON_UPSTREAM_CONCURRENCY`). Further requests queue rather than hammering the agencies.
- The HTTP server answers tool calls beyond 32 concurrent ones with HTTP 503, `server_busy` and
  `Retry-After: 1` (`AUSECON_HTTP_MAX_IN_FLIGHT`). Health checks and other GET requests are never
  limited.
- A tool call's request body must arrive within 10 seconds (HTTP 408 otherwise) and within 1 MiB,
  now including chunked bodies with no `Content-Length` (HTTP 413). The body is read before a
  concurrency slot is taken, so slow clients cannot hold slots and lock out other users.

### Security

- `SECURITY.md` sends vulnerability reports to GitHub private vulnerability reporting rather than
  public issues, and sets out supported versions, response targets and scope.
- The documentation site has a privacy policy covering the hosted server, the installable package
  and the site itself.

## [1.18.0] - 2026-11-12

APRA matrix-table release (#193). Series ids change in seven APRA tables, because the old ids merged
different worksheet rows into one series; see `docs/apra-matrix-series-ids-v1.18.md` for every
old and new id. Tool names, parameters, and the `{metadata, series, observations}` response
contract are unchanged, and curated concept names keep returning the same numbers.

### Fixed

- APRA tables laid out as a matrix no longer merge different worksheet rows into one series.
  In `ADI_QUARTERLY_PERFORMANCE` (`key_stats`, `tab_1a`), `ADI_PROPERTY_EXPOSURES` (`tab_1a`,
  `tab_1b`, `tab_1c`) and `APRA_SUPER_INDUSTRY` (`table_2`, `table_5`), 76 rows shared an id
  with another row, so series such as `key_stats:banks:major_banks` returned bank assets and
  the number of banks for the same date. Each of the 286 data rows now has its own id.
- Rows are filed under the heading they belong to. `All ADIs` is no longer under `Banks`, and
  table-level rows such as `Number of entities` no longer sit under the last heading above
  them.
- Heading rows that carry only a unit or a repeat of the dates are no longer returned as
  series with no numbers, and footnote letters no longer leak into ids
  (`net_profit_loss_after_taxa` is now `net_profit_loss_after_tax`).
- Units come from the worksheet. Counts are `Number` rather than `$ million`, and series in
  tables that state their units in headings (`key_stats`, `tab_1c`, `table_2`) now report
  `$ million`, `$ billion`, `$ thousand`, `thousand` or `Per cent` instead of nothing.

### Changed

- 136 APRA series ids in those seven tables are new. Ids are now
  `PUBLICATION:table[:block][:section][:parent...]:metric`, where the block is a heading APRA
  writes in the date columns, the section is the nearest heading in the label column, and a
  parent row appears only where a label would otherwise repeat. For example
  `key_stats:banks:major_banks` becomes `key_stats:assets:banks:major_banks` and
  `key_stats:number_of_entities:banks:major_banks`, and the three `tab_1a:other` rows become
  `tab_1a:interest_income:loans_and_advances:other`, `tab_1a:other_operating_income:other`
  and `tab_1a:total_operating_expenses:other`. Old ids are not aliased; a request for one
  matches nothing. The other 150 ids in those tables are unchanged.
- Matrix series labels spell out the same path, joined with ` / `
  (`Assets ($m) / Banks / Major banks`), and series gain `block` and `parent` dimensions
  where they apply.
- `adi_capital_ratio` and `adi_liquidity_coverage_ratio` resolve to the renamed Key Stats
  series (`key_stats:key_figures:adis_excludes_other_adis:...`). Their values are unchanged.
- APRA cache entries written by earlier versions are ignored, so an upgraded server never
  serves, or falls back to, a payload with the old ids. The first APRA request after
  upgrading downloads the workbook again.

### Added

- The nightly integration run checks every live APRA matrix table for series that return two
  values for one date and for series ids that have disappeared since the checked-in list
  (`integration_tests/apra_matrix_series_ids.json`, refreshed with
  `scripts/refresh_apra_matrix_ids.py`).

## [1.17.0] - 2026-11-11

Concept-name matching release for `get_economic_series` (#192). Some names that used to return
a whole dataset now return one series; pass the dataset id to get every series. Tool names,
parameters, and the `{metadata, series, observations}` response contract are unchanged.

### Changed

- `get_economic_series` matches concept names regardless of case, spaces or hyphens.
  `unemployment rate`, `GDP_GROWTH` and `aud-usd` now resolve like `unemployment_rate`,
  `gdp_growth` and `aud_usd`. Previously they were rejected as unknown or ambiguous, or fell
  through to a dataset alias and returned the whole dataset.
- A name that matches a variant alias now resolves that one series. `jobless rate` returns the
  unemployment rate rather than every series in `LF`, and `money supply` returns broad money
  rather than all of RBA `d3`. Variant-only aliases such as `chain volume gdp` now resolve
  where they were previously unknown. Pass the dataset id (for example `LF`) to get the whole
  dataset.
- The error for a name that matches several datasets, such as `gdp` or `cpi`, now lists
  specific concepts to use (`gdp_growth`, `nominal_gdp`, `real_gdp`) and the matched dataset
  ids. It previously suggested an unrelated example id.

## [1.16.0] - 2026-11-09

Resilience and discoverability release for ABS CPI (#187). Tool names, parameters, and the
`{metadata, series, observations}` response contract are unchanged.

### Added

- `quarterly_inflation`, `quarterly_trimmed_mean_inflation` and
  `quarterly_weighted_median_inflation` concepts. They return quarterly seasonally adjusted
  change from RBA table G1, with history back to the 1980s. In the ABS CPI(2.0.0) structure
  these series exist only as short monthly series (#187).
- When an ABS query returns no observations, `metadata.warnings` now explains why. It names
  the dimension values that do have data (for example "FREQ=Q has no data; ... FREQ has data
  for M (Monthly)"), or the date range the key covers. `describe_dataset("abs", "CPI")` and
  empty CPI results also point quarterly history to RBA G1 (#187).

### Changed

- Upstream requests now retry up to four times with 0.5s/1s/2s backoff (previously three
  attempts, 0.1s/0.2s). HTTP 429 is retried too, and `Retry-After` is honoured up to 10
  seconds. When retries run out, the error names the upstream HTTP status. A stale-cache
  fallback adds a `metadata.warnings` entry giving the failure and when the cached copy was
  retrieved (#187).

### Fixed

- Large results now reach Python clients built on MCP SDK v2 (including fastmcp 4's `Client`).
  Those clients refuse any single server-sent event over 1 MiB by default, and the hosted server
  answered over SSE: always for the original handshake, and for `2026-07-28` requests running
  longer than 15 seconds, such as a cold `adi_monthly` table 1 fetch (about 2.7 MB). The HTTP
  transport now answers every request with a single JSON body. No tool sends progress or log
  notifications, so nothing that SSE carried is lost.

## [1.15.0] - 2026-10-30

Runs on fastmcp 4 / MCP Python SDK v2. Tool names, parameters, and the response contract
`{metadata, series, observations}` are unchanged.

### Changed

- The server runs on fastmcp 4 / MCP Python SDK v2 and supports the MCP `2026-07-28` protocol
  revision alongside the original initialize handshake. The version is negotiated per
  connection, so existing clients are unaffected. New-protocol requests carry no server-side
  session, so they keep working across a server restart or redeploy. Tool names, parameters,
  and the `{metadata, series, observations}` response contract are unchanged.
- The `Dockerfile` pulls its default `python:3.12-slim` base image from `mirror.gcr.io`
  instead of ECR Public, whose per-IP rate limit was failing most CI and release builds. The
  image content is the same official Docker Hub image.

### Removed

- The non-standard `readOnlyHint` annotation on MCP resources and resource templates. MCP
  resource annotations do not define it, and SDK v2 discards it. The static server card
  (`/.well-known/mcp/server-card.json`) still marks every resource and template
  `readOnlyHint: true`.

## [1.14.6] - 2026-10-29

A hosted-stability patch. The response contract `{metadata, series, observations}` and all
tool signatures are unchanged.

### Fixed

- `adi_monthly` table 1 no longer takes the hosted server down. A single request peaked at
  about 1.2 GB against the 512 MB hosted instance. The parser now builds each row's dimension
  dict once and shares it across that row's observations, and the cached payload keeps
  observation dimensions only where they differ from the series' (institutions renamed under
  the same ABN), restoring them after filtering. Peak memory is now about 400 MB. Responses
  are unchanged.
- The hosted container installs the exact dependency versions from `uv.lock` (hash-checked)
  instead of resolving fresh at build time. A fresh resolve had pulled in the untested
  fastmcp 4 / mcp 2, whose server card emits snake_case tool annotation keys
  (`read_only_hint`) instead of the spec's camelCase.

### Changed

- `fastmcp` is capped below 4 until the server is ported to it.

## [1.14.5] - 2026-09-02

An APRA data-correctness patch. The response contract `{metadata, series, observations}` and all
tool signatures are unchanged.

### Fixed

- `phi_premium_revenue` and `phi_claims_expense` parse again. APRA's June 2026 private health
  insurance performance workbook renamed its data sheet from `Database` to `Database ` (trailing
  space) with the layout otherwise unchanged; APRA sheet lookup now matches on stripped names.
  The bundled APRA URL seed manifest is refreshed to the current editions of all ten
  publications (every seed had moved from `/sites/default/files/` to `/system/files/`), and the
  PHI performance fallback URL points at the June 2026 file.

- APRA series units now follow the workbook. Cells carrying an Excel percent number format
  are returned as percentages with unit `Per cent` and `decimals` taken from the format, so
  `adi_capital_ratio` reads 20.3 rather than 0.203 and `adi_liquidity_coverage_ratio` 137.8
  rather than 1.378, matching the published tables. Rows whose label ends in `($m)` in a
  table with no declared unit are labelled `$ million`. Applies to all three APRA layouts.

## [1.14.4] - 2026-09-02

A hosted-stability patch. The response contract `{metadata, series, observations}` and all
tool signatures are unchanged.

### Fixed

- The APRA XLSX parser opens workbooks with `keep_links=False`. APRA's PHI membership
  workbook carries five external-link caches (one 29 MB of XML) that openpyxl parses into
  memory by default even in read-only mode: 482 MB peak and 15 s locally, and an
  out-of-memory kill on the 512 MB hosted instance, so any `phi_membership` call took the
  hosted server down. Cached cell values already live in the sheets; the caches are never
  read. Peak memory for that workbook is now 5 MB and the load takes 0.1 s.

## [1.14.3] - 2026-09-02

An APRA parser patch. The response contract `{metadata, series, observations}` and all tool
signatures are unchanged; one optional `period_marker` key is added to the APRA catalogue
table-map format.

### Fixed

- APRA `period_rows` tables can declare a `period_marker`; the parser now starts after the
  matching row instead of a fixed data row. The live PHI membership T1 sheet leads with a
  "year ended 30 June" annual block before its "Quarter ended" block, so `phi_membership`
  had been returning every June quarter twice and mislabelling five annual points as
  quarterly observations.
- The APRA XLSX parser streams each worksheet once instead of calling `cell()` on an
  openpyxl read-only sheet, which re-parses the sheet XML from the top on every call. The
  ADI quarterly performance workbook (64 sheets, 2004 to date) dropped from roughly 97 s to
  under 1 s to parse; it had been timing out through the hosted server.

## [1.14.2] - 2026-08-02

A data-correctness patch. The response contract `{metadata, series, observations}` and all tool
signatures are unchanged; one broken semantic concept is removed.

### Fixed

- Credit concepts (`total_credit`, `business_credit`, `total_credit_growth`,
  `business_credit_growth`) are repointed from RBA series discontinued at the June 2019
  credit-aggregates methodology revision to their current successor series. The old series
  still returned valid CSV rows, so these concepts had been silently frozen at 2019-06-30;
  they now run through to current data. The nightly live suite gains a freshness guard so a
  future series discontinuation fails loudly instead of being silently certified.
- `credit_to_gdp` is corrected on two counts: the credit stock ($ billion) is now
  unit-reconciled with nominal GDP (reported in $ million), and the denominator is the
  trailing four-quarter GDP sum per the standard BIS convention rather than a single
  quarter's flow. The previously published ratio was roughly 1000x too small.
- `superannuation_member_accounts` is repointed to the whole-of-industry "Total industry"
  member-accounts series (Quarterly Superannuation Industry Publication, Table 5); the
  previous mapping never matched the live workbook and silently returned zero observations.
- `superannuation_total_assets` is removed from the semantic layer (83 concepts, down
  from 84): the workbook holds no date-indexed whole-of-industry total-assets time series,
  and the only in-scope alternative would have silently changed the concept's meaning. The
  publication remains fully available source-native via `get_apra_data`.
- ABS series unit labels now fold the SDMX unit multiplier into the composed unit string
  (for example "Australian Dollars, millions"), so a value read together with its unit is no
  longer off by a power of ten; `unit_multiplier` stays as the untouched machine-readable
  field, and a guard prevents appending a scale word to already-scaled labels.

### Added

- A manual three-arm evaluation benchmark under `evals/`: the same 52 Australian-economics
  questions answered by a bare model, a model with web search, and a model with the ausecon
  tools, graded deterministically against ground truth resolved live from ABS, RBA, and
  APRA. Development tooling only — nothing ships in the package. A maintainers guide on the
  docs site covers running and publishing it.

## [1.14.1] - 2026-08-01

A documentation and release-infrastructure patch. Nothing in the server's runtime behaviour
changes; the response contract `{metadata, series, observations}` and all tool signatures are
unchanged.

### Added

- A 2-minute getting-started tutorial on the docs site, walking from install to a first
  answer with the `real_cash_rate` derived series as the worked example.

### Changed

- The release workflow now publishes each tagged release to the official MCP registry
  automatically (GitHub OIDC login via a pinned `mcp-publisher` CLI, with the tag version
  stamped into `server.json` at publish time), so registry listings can no longer drift
  behind PyPI releases. A hygiene test locks the job's shape in place.
- Development tooling (pytest, ruff, respx, and friends) moved from a `dev` extra to
  PEP 735 `dependency-groups`, so a plain `uv sync` installs the full development
  environment without needing `--extra dev`.

### Fixed

- The docs site collected no analytics at all: `@vercel/analytics` lived in a layout that no
  page imported, so the deployed site never loaded the script. Analytics are now injected
  through the Starlight `head` configuration on every page.

## [1.14.0] - 2026-07-26

A housing-coverage and infrastructure release. ausecon gains its first housing-price concepts
from the ABS Total Value of Dwellings release, moves the hosted MCP endpoint to a permanent
branded domain, and hardens CI and the docs toolchain underneath. The response contract
`{metadata, series, observations}` and all tool signatures are unchanged.

### Added

- Three new `get_economic_series` housing-price concepts from the ABS Total Value of Dwellings
  release (dataflow `RES_DWELL_ST`), taking the semantic catalogue from 81 to 84 concepts:
  - `mean_dwelling_price` — mean price of residential dwellings, national, quarterly.
  - `dwelling_stock_value` — value of the residential dwelling stock owned by all sectors.
  - `residential_dwellings` — number of residential dwellings.

  All three resolve through the existing curated shortcut path against verified national
  (`AUS`) quarterly keys and are validated end-to-end against the live ABS SDMX API by new
  integration tests. Upstream values are scaled ($ millions for stock value, $ thousands for
  mean price, thousands for dwelling counts); the catalogue description states the scales
  explicitly and a test enforces that wording. The neighbouring `RES_DWELL` medians dataflow
  was evaluated and excluded because its data carries no national aggregate (GCCSA regions
  only).

### Changed

- The canonical hosted MCP endpoint is now `https://mcp.auseconmcp.com/mcp`, a branded
  subdomain under the project's own domain that survives any future hosting change.
  `server.json`, the README, and the docs-site "try it instantly" path all advertise it; the
  previous `https://ausecon-mcp-server.onrender.com/mcp` URL continues to work and points at
  the same instance.
- The docs site now builds on Astro 7 and Starlight 0.41 (from Astro 6 / Starlight 0.40),
  replacing three interlocked dependabot PRs that could not upgrade the pair one package at a
  time. The obsolete `vite` and `esbuild` npm overrides were removed (Astro 7 bundles
  rolldown-based Vite 8, which no longer uses esbuild). TypeScript stays at 6.x until
  `@astrojs/check` supports TS 7, with a dependabot ignore rule so major TS bumps stop
  recurring.

### Fixed

- CI's Docker smoke build repeatedly failed on `registry-1.docker.io` metadata timeouts from
  GitHub-hosted runners. The build step now retries transient failures (3 attempts, 30s apart),
  and the Dockerfile base image is pulled from Docker Hub's official ECR Public mirror
  (`public.ecr.aws/docker/library/python:3.12-slim`) — identical image, no dependency on
  Docker Hub availability. `Dockerfile.smithery` intentionally stays on Docker Hub because
  Smithery builds on its own infrastructure.

### Security

- Dependency updates via dependabot: `mcp` 1.27.0 → 1.28.1 and `pydantic-settings` in the uv
  group; `astro`, `fast-uri`, `js-yaml`, `postcss`, `sharp`, and `svgo` in the docs toolchain
  (folded into the Astro 7 lockfile regeneration, `npm audit` clean); and GitHub Actions bumps
  (`actions/checkout` 7, `actions/setup-python` 7, `actions/setup-node` 7, `astral-sh/setup-uv`
  9, `docker/login-action`, `docker/build-push-action`, `docker/setup-buildx-action`,
  `docker/metadata-action`, `pypa/gh-action-pypi-publish`).

## [1.13.0] - 2026-06-18

A correctness-and-coverage release. ausecon now continuously validates its own output against
live official data, fixes a silent APRA staleness bug, and adds six national-accounts concepts,
alongside dependency-security updates and branding. The response contract
`{metadata, series, observations}` and all tool signatures are unchanged.

### Added

- Live golden-value validation: a pinned set of known-good observations
  (`integration_tests/golden_values.yaml`) is checked end-to-end against the live RBA, ABS, and
  APRA sources nightly, so upstream drift or a broken fetch path fails loudly instead of silently.
  Values are chosen from finalized, non-revising periods — RBA cash-rate-target decisions
  (2016-08-03), all-groups CPI (2015-Q1), and total ADI assets (2019-Q2). A per-PR manifest guard
  (`tests/test_golden_manifest.py`) keeps the set structurally valid and multi-source.
- A "Data freshness and provenance" user-guide page explaining how `retrieved_at`, `source`,
  `updated_after`, cache-fallback behaviour, and the nightly validation fit together, with
  cross-links from the response-schema reference.
- Nightly Integration validation workflow and a status badge on the README.
- Six new `get_economic_series` concepts drawn from the ABS national accounts, taking the
  semantic catalogue from 75 to 81 concepts:
  - `household_saving_ratio` and `real_net_national_disposable_income` (from `ANA_AGG`).
  - `gdp_deflator`, `government_consumption`, `exports`, and `imports` (from `ANA_EXP`).

  All six resolve through the existing curated shortcut path (no new logic) and are validated
  end-to-end against the live ABS SDMX API by a new integration test.
- Project logo in the docs-site navbar (served at `/logo.png`) and a listing badge.

### Fixed

- APRA was silently serving stale cache: APRA landing pages 301-redirect `www` to non-`www`, and
  the client was not following redirects, so the live fetch failed and fell back to cached data
  without surfacing it. The shared HTTP client now follows redirects, and the final APRA download
  host is re-validated against the trusted-host set so a redirect cannot reach an untrusted origin.

### Security

- Forced `vite >= 7.3.5` to clear GHSA-fx2h-pf6j-xcff and GHSA-v6wh-96g9-6wx3 in the docs
  toolchain (#77), and bumped `pyjwt` (#71), `js-yaml` (#75), and the `uv` dependency group (#74).

## [1.12.1] - 2026-06-17

Registry-publishing patch — no functional changes.

### Added

- An `mcp-name: io.github.AnthonyPuggs/ausecon-mcp-server` marker in the README (the PyPI
  long-description) so the package can be published to the official MCP registry, which
  validates PyPI package ownership via this marker.

## [1.12.0] - 2026-06-16

A distribution and positioning release. ausecon now offers a hosted, no-install way to try
the server, ships copy-paste install configs for more clients, and leads its documentation
with what sets it apart — open, free, no API key, and fully source-traceable. Tool behaviour
and the response contract are unchanged apart from the additive
`metadata.derived.description` field below.

### Added

- Derived series now expose their concept `description` in
  `metadata.derived.description`, so the curated caveats (e.g. that real rates are
  ex-post, not ex-ante Fisher) reach MCP clients instead of living only in source.
  The response schema's `derived_metadata` gains a required `description` field
  (additive; existing fields and tool signatures unchanged).
- `get_latest_observations` and `get_top_observations` now append a plain-English
  `metadata.warnings` nudge when an unfiltered curated dataset returns many series
  (e.g. all of `ADI_QUARTERLY_PERFORMANCE`), pointing callers at the lean
  `get_economic_series(concept=...)` path and the `series_ids` filter. The nudge is
  suppressed once a result is narrowed, and is appended without clobbering existing
  source warnings such as APRA framework breaks.
- A hosted, read-only, no-API-key instance over Streamable HTTP at
  `https://ausecon-mcp-server.onrender.com/mcp`, now advertised as a `remotes` entry in
  `server.json` for registry-driven clients and documented as a zero-install "try it
  instantly" path in the README and docs.
- One-step install configs for Cursor (with an "Add to Cursor" one-click link), Windsurf,
  and VS Code (with a one-click install badge), alongside the existing Claude Desktop,
  Claude Code, and Codex instructions.

### Changed

- Repositioned the README and docs landing to lead with the durable differentiators:
  open, free, no API key; fresh and fully source-traceable; and one consistent shape
  (`metadata · series · observations`) across the ABS, RBA, and APRA.
- Documentation now frames freshness honestly: a cache fallback during an upstream outage
  is flagged `stale` rather than served silently (replacing an inaccurate
  "never from a stale cache" claim).
- Surfaced documentation counts (tools, concepts, derived indicators, prompts) are now
  derived from code to prevent drift, and the `server.json` description was shortened to
  satisfy the official MCP registry schema.

### Fixed

- The README no longer contradicts itself on the number of derived indicators (the stale
  "nine" now correctly reads sixteen).

## [1.11.0] - 2026-06-15

### Added

- `metadata.derived` now carries an explicit `alignment_method` — one of `locf`,
  `exact_month`, `period_intersection`, or `year_ended_lag` — declared on all 16
  derived concepts, so consumers can tell how each indicator's operands were aligned
  (e.g. last-observation-carried-forward, which can bias spreads and ratios around
  turning points).

### Changed

- Real-rate concept descriptions (`real_cash_rate`, `real_10y_bond_yield`,
  `real_bank_bill_rate`, `real_business_lending_rate`, `real_mortgage_rate`) now state
  explicitly that they are ex-post real rates (nominal less realised year-ended CPI
  inflation), not the ex-ante Fisher definition.
- `get_latest_observations` for ABS now requests only the most recent observations
  upstream via SDMX `lastNObservations`, keyed distinctly in the cache, instead of
  downloading the full dataflow and truncating client-side. The expert `get_abs_data`
  tool is unchanged.
- Internal request hot-path performance: derived-operand fetches now run concurrently
  (`asyncio.gather`); payload copying is centralised in the cache (the request hot path
  drops from two deep copies to one); cache disk I/O is offloaded off the event loop;
  and concurrent identical upstream fetches are coalesced with a single-flight helper so
  a burst of duplicate requests hits the source only once.
- The response schema's `derived_metadata` gains a required `alignment_method` field.
  This is additive — existing fields and tool signatures are unchanged.

### Fixed

- `real_business_lending_rate` now aligns its lending-rate and inflation operands by
  `(year, month)`, so the RBA monthly end-of-month series and the ABS monthly CPI series
  intersect correctly instead of yielding an empty result.

## [1.10.0] - 2026-06-13

### Added

- Seven new transparent derived indicators (16 total): `real_10y_bond_yield`,
  `real_bank_bill_rate`, and `real_business_lending_rate` (real-rate family);
  `broad_money_growth` and `employment_growth` (year-ended growth from levels);
  `misery_index` (unemployment rate plus monthly inflation); and `terms_of_trade`
  (all-groups export price index relative to import price index).
- Five new curated semantic concepts (75 total): `export_price_index` (ABS
  `ITPI_EXP`), `import_price_index` (ABS `ITPI_IMP`), `household_debt_to_income`
  (RBA `e2`), `labour_productivity` (RBA `h4`), and `real_twi` (RBA `f15`).

### Fixed

- Year-ended growth derivations (`credit_growth`, `broad_money_growth`,
  `employment_growth`) now handle RBA monthly series that arrive as end-of-month
  ISO dates (`YYYY-MM-DD`) in addition to ABS `YYYY-MM` periods, instead of
  raising a period-format error.

## [1.9.0] - 2026-06-11

### Added

- Added an `ausecon://apra/{publication_id}` resource template exposing curated APRA
  catalogue entries, matching the existing ABS and RBA per-entry templates.

### Changed

- ABS data retrieval now requests `format=csvfilewithlabels`, so responses carry
  human-readable dimension, unit, frequency, and base-period labels (e.g. REGION
  "Australia" instead of "50") plus a dataset `title` in metadata, instead of bare
  SDMX codes. The parser handles the labelled paired-column layout and still accepts
  the legacy code-only `csvfile` layout.
- Per-observation `dimensions` are now omitted by default from retrieval responses
  (roughly a 3.5x payload reduction on dimension-heavy ABS calls); the same dimensions
  remain on each series descriptor and are encoded in `series_id`. Pass
  `include_observation_dimensions=true` to `get_abs_data`, `get_rba_table`,
  `get_apra_data`, or `get_economic_series` to restore them. The response schema no
  longer lists `dimensions` as required on observations.

### Fixed

- The server card at `/.well-known/mcp/server-card.json` now enumerates registered
  resources, resource templates, and prompts instead of reporting empty arrays.

### Removed

- Removed sync-collision duplicate `* 2.py` artefacts (`scripts/benchmark_apra_parser 2.py`,
  `tests/test_apra_parser_benchmark 2.py`) and added a repository-hygiene guard that rejects
  tracked filenames matching the collision pattern.

## [1.8.0] - 2026-06-10

### Fixed

- Observations are now sorted chronologically before `last_n` selection and date
  filtering (ABS SDMX CSV rows arrive in arbitrary order), so latest-N answers are
  correct for shuffled payloads, with `truncated` and `observations_dropped` recorded.
- ABS requests that hit a valid dataflow with no observations in the requested window
  now return an empty payload with a metadata warning instead of failing, while unknown
  dataflows raise an actionable 404 error; 404s never fall back to stale cache.
- ISO week periods are parsed explicitly for Python 3.10 compatibility.

## [1.7.1] - 2026-06-08

### Added

- Wheel import smoke test covering the packaged response schema.
- Repository banner asset.

### Fixed

- Response schema loading now resolves the packaged resource from installed layouts.

## [1.7.0] - 2026-06-07

### Added

- Benchmark script and test coverage for APRA XLSX parser layouts.
- AI-agent prompting guide on the documentation site.

### Changed

- Dependency upgrades, including Starlette 1.0 and CI action bumps.

## [1.6.0] - 2026-06-03

### Added

- Added source-aware convenience tools for latest observations, top numeric observations, dataset
  descriptions, and release events.
- Added local Australian geography alias normalisation for semantic requests and descriptions.
- Added APRA URL seed fallback metadata plus APRA framework-break warnings for insurance
  publications.
- Added CodeQL and Dependabot configuration, and broadened the CI Python matrix to 3.10, 3.11,
  3.12, and 3.13.

## [1.5.0] - 2026-05-18

### Added

- Added ABS quarterly Household Spending Indicator coverage through `HSI_Q`, including
  `quarterly_household_spending_current` and `quarterly_household_spending_volume`.
- Added selected RBA source-native table coverage for `a4`, `c1.1`, `c2.1`, `c4.1`, `d14.1`,
  `f1.1`, `f2.1`, `i5`, and `j1`.
- Added APRA catalogue coverage for Quarterly Superannuation Industry, Quarterly Fund-Level,
  General Insurance Performance, Life Insurance Performance, Private Health Insurance Performance,
  and Private Health Insurance Membership publications.
- Added APRA-backed semantic concepts for ADI capital and liquidity ratios, property exposures,
  superannuation assets and accounts, insurance revenue and claims, and PHI membership.
- Added derived concepts for `mortgage_rate_spread`, `real_mortgage_rate`, `credit_to_gdp`, and
  `household_spending_growth`.

### Changed

- Extended semantic provenance metadata to support APRA targets through `apra_table_id` and
  `apra_series_ids`.
- Regenerated the semantic concepts reference, increasing the curated concept count to 70.
- Updated release documentation, roadmap wording, response-schema notes, and hosted deployment
  guidance for the v1.5 semantic and source expansion.

## [1.4.1] - 2026-05-16

### Fixed

- Kept hosted `/healthz` and `/mcp` handling responsive during APRA workbook retrieval by moving
  APRA XLSX parsing off the async event loop.
- Reduced APRA hosted workload by parsing and caching requested APRA tables separately when
  `table_id` is provided.
- Documented the hosted recommendation to provide `table_id` for APRA XLSX workbook requests.

## [1.4.0] - 2026-05-15

### Added
- Added `get_apra_data(...)`, a new source-native read-only MCP tool for curated APRA public XLSX publications.
- Added APRA catalogue coverage for:
  - Monthly ADI Statistics
  - Quarterly ADI Performance Statistics
  - ADI Centralised Publication
  - ADI Property Exposures Statistics
- Extended source filters to support `abs | rba | apra` across catalogue and discovery tools.
- Updated README, generated references, docs site, response schema, Smithery/hosted docs, and roadmap wording for ten read-only MCP tools.

### Security

- APRA workbook downloads are restricted to trusted APRA HTTPS hosts.
- Added workbook parsing limits for compressed size, uncompressed XLSX size, member count, rows, and columns.
- Added hosted HTTP request-size protection for oversized MCP requests.
- Updated docs-site dependencies to resolve npm audit findings.

## [1.3.0] - 2026-05-14

### Added
- Added `get_derived_series`, a read-only derived-series tool for transparent
  formulas over curated ABS/RBA semantic operands.
- Added initial derived concepts for `real_cash_rate`, `yield_curve_slope`,
  `real_wage_growth`, `credit_growth`, and `gdp_per_capita`, with formula,
  operand, units, alignment-frequency, and dropped-observation provenance in
  `metadata.derived`.

### Changed
- Extended the checked-in response schema to allow `metadata.source =
  "derived"` and validate derived-series provenance without changing the
  top-level `{metadata, series, observations}` contract.
- Updated README, maintainer docs, docs-site references, roadmap wording, and
  the stdio client smoke path for the new derived retrieval surface.

## [1.2.1] - 2026-05-14

### Added
- Added another 12 new semantic concepts:
  - `bank_bill_rate`
  - `total_credit`
  - `total_credit_growth`
  - `housing_credit_growth`
  - `business_credit_growth`
  - `m3`
  - `money_base`
  - `currency_in_circulation`
  - `aud_cny`
  - `aud_jpy`
  - `aud_eur`
  - `aud_gbp`
  - `aud_nzd`

## [1.2.0] - 2026-05-14

### Added
- Added 7 new analyst-friendly semantic concepts:
  - `real_gdp`
  - `nominal_gdp`
  - `household_consumption`
  - `private_investment`
  - `retail_turnover`
  - `broad_money`
  - `bank_bill_rate``
- Added resolver, service-forwarding, generated-docs, and bounded live integration coverage for the new concepts.
- Added post-v1.1 roadmap documentation for v1.2, v1.3, v1.4, and v2.0.
- Added hosted deployment checklist documentation for `/`, `/healthz`, server-card metadata, Smithery listing state, and Render uptime.
- Added docs-site hygiene checks for Vercel Analytics and Speed Insights.

### Changed

- Updated README and generated semantic reference from 29 to 48 curated macroeconomic concepts.
- Corrected `f11` exchange-rate semantic metadata to monthly, matching the RBA series returned by `f11-data.csv`.
- Expanded operations documentation to distinguish MCP server observability from docs-site observability.
- Updated roadmap documentation to mark the first two v1.2 semantic tranches as landed.
- Kept ABS housing and monthly CPI replacement work deferred until source-native retrieval is stable.

### Fixed

- Fixed Python 3.10 CI failures by normalising nested optional-union parameter descriptions to top-level tool schema descriptions.
- Preserved Smithery/server-card compatibility across supported Python versions.

## [1.1.0] - 2026-05-12

### Added
- Added `ausecon-mcp-http`, a Streamable HTTP entrypoint for hosted MCP
  deployments at `/mcp`.
- Added Smithery custom-container packaging with `smithery.yaml` and
  `Dockerfile.smithery`.
- Added HTTP entrypoint, CORS, Smithery metadata, Docker packaging, and
  source-native identifier validation tests.

### Changed
- Documented Smithery as an additional hosted transport while preserving stdio
  as the default local and registry-oriented transport.
- Raised the FastMCP dependency floor for Streamable HTTP support and added
  Starlette as a direct dependency for HTTP middleware.

### Security
- Hardened source-native ABS/RBA identifiers and search inputs before HTTP
  exposure.
- Configured HTTP CORS without credentials and documented that the public
  Smithery design is only appropriate for read-only public-data tools.

## [1.0.0] - 2026-05-07

### Added
- Added `list_economic_concepts`, a model-controlled discovery tool for
  analyst-friendly concepts with source, dataset, variant, frequency,
  geography, aliases, and recommended `get_economic_series` calls.
- Added semantic bounds normalisation for `get_economic_series`, accepting
  `YYYY`, `YYYY-Qn`, `YYYY-Sn`, `YYYY-MM`, and `YYYY-MM-DD` while forwarding
  source-native ABS periods or RBA ISO dates internally.
- Added semantic provenance metadata to retrieval responses, including the
  requested bounds, resolved bounds, concept, variant, geography, frequency,
  and upstream target.
- Added response-schema coverage for optional semantic metadata and stronger
  prompt tests that validate documented tool-call snippets against the
  registered MCP tool contracts.

### Changed
- Reframed `get_economic_series` as the preferred LLM-facing retrieval tool,
  with raw ABS and RBA tools documented as expert source-native surfaces.
- Rewrote MCP prompts so suggested calls are valid, bounded, and aligned with
  the semantic workflow.
- Updated tool descriptions, human-readable annotation titles, server
  instructions, README workflows, architecture notes, and client smoke coverage
  for the V1 MCP user experience.
- `ausecon://concepts` now shares the same concept-index implementation as
  `list_economic_concepts`.

### Deprecated
- Marked `list_rba_tables` as a compatibility alias. New prompts and docs
  prefer `list_catalogue(source="rba")`.

## [0.13.1] - 2026-04-21

### Fixed
- Disk-cache permission failures now degrade a cache instance to in-process
  memory caching instead of emitting repeated warning-level `cache.disk_error`
  events on every access attempt.

## [0.13.0] - 2026-04-20

### Added
- New ABS catalogue entry `BUILDING_APPROVALS`, backed by live ABS dataflow
  `BA_GCCSA`, with a national residential approvals default.
- New semantic shortcut `dwelling_approvals` resolving to
  `BUILDING_APPROVALS.headline_approvals`.
- New maintainer docs at `docs/contributing.md`, a checked-in stdio client
  smoke path at `scripts/mcp_client_smoke.py`, and a release migration note at
  `docs/migration-v0.13.0.md`.

### Changed
- Runtime catalogue entries now expose only fully wired variants; placeholder
  ABS and RBA variants are no longer public in resources or semantic
  resolution.
- `RT` has been re-activated after live validation showed the ABS retail trade
  dataflow is current again.
- `BUILDING_ACTIVITY` no longer carries `building approvals` aliasing now that
  approvals have a dedicated live entry.

## [0.12.1] - 2026-04-19

### Fixed
- Synced `server.json` with the tagged release after `v0.12.0` was cut
  with stale MCP registry metadata (`0.11.0`).
- Promoted the `v0.12.0` contract-freeze notes out of `Unreleased` so the
  changelog reflects the actual tagged release history.

## [0.12.0] - 2026-04-19

### Added
- Checked-in response contract artefacts for the retrieval surface:
  `schemas/response.schema.json`, `docs/response-schema.md`, and example
  payloads under `examples/payloads/`.
- Additive `metadata.retrieved_at` on ABS and RBA retrieval responses so
  downstream users can distinguish upstream retrieval time from cache state.

### Changed
- Shared retrieval filtering now lives in `src/ausecon_mcp/filters.py`,
  keeping `last_n`, date-window, and series-pruning behaviour aligned across
  ABS and RBA payloads.
- The release workflow now smoke-installs the built wheel and verifies the
  `ausecon-mcp-server` console script before PyPI publish.

## [0.11.0] - 2026-04-19

### Added
- 24 new curated semantic concepts for `get_economic_series` across
  prices, labour, activity, rates, FX, external sector, and credit —
  taking the total from 4 to 28. Locked default mappings include
  `f17` for bond-yield tenors, two-series `housing_credit` from `d2`,
  `PPI_FD` for producer-price inflation, and the SDR index for
  `commodity_prices`.
- ABS structure-ID hardening via a new `resolve_abs_structure_id()`
  helper and optional `structure_id` field on ABS catalogue entries;
  `underemployment_rate` now composes its SDMX key against
  `DS_LF_UNDER` while keeping dataflow id `LF_UNDER` for data
  requests.
- `last_n` parameter on `get_economic_series`, forwarded to the
  underlying ABS or RBA call.
- New `list_catalogue` tool — unranked complement to
  `search_datasets` with source, category, tag, and
  ceased/discontinued filters.
- New `ausecon://concepts` MCP resource listing every curated
  shortcut with its resolved target.
- Two new prompt templates: `labour_slack_snapshot` and
  `yield_curve_snapshot`.

## [0.10.0] - 2026-04-19

### Changed
- Renamed catalogue entry `LCI` → `SLCI` to match the live ABS
  dataflow label; `upstream_id` indirection preserves resolver
  behaviour.
- Reclassified 4 ABS entries (`CPI_M`, `RT`, `BUSINESS_TURNOVER`,
  `RPPI`) from `discontinued` to `ceased` to distinguish
  upstream-dead from semantically retired datasets.
- Re-activated RBA table `a5` after confirming it is still live
  upstream; recategorised under `exchange_rates`.

### Added
- Every catalogue entry now carries an `audit` block
  (`last_audited`, `upstream_url`, `upstream_title`) calibrated
  against live ABS and RBA.
- `scripts/audit_catalogue.py` diffs the catalogue against the live
  ABS SDMX dataflow index and the RBA tables index and emits a
  markdown drift report.

## [0.9.0] - 2026-04-18

### Added
- Expanded RBA and ABS catalogue coverage with new data entries.
- Hardened CSV path resolution for RBA tables with non-standard
  URLs, plus supporting service tests.

## [0.8.0] - 2026-04-18

### Changed
- Hardened the on-disk cache path handling so all cache file reads,
  writes, and deletes are validated against the cache instance's
  trusted app-cache root.
- Removed support for the `AUSECON_CACHE_DIR` override. Disk cache
  writes now stay under the platform app-cache directory.
- Added an `Unreleased`-style follow-up cleanup to keep the branch
  locally clean under `ruff format --check`, reformatting previously
  drifting source files without changing runtime behaviour.

### Fixed
- Addressed the post-`v0.7.0` CodeQL findings by pinning third-party
  GitHub Actions to immutable commit SHAs and by adding explicit
  least-privilege top-level workflow permissions where required.

## [0.7.0] - 2026-04-18

Production hardening release.

### Added
- **Structured JSON logging** for the `ausecon_mcp` namespace.
  Events cover `request.start`, `request.success` (with
  `duration_ms`, `status_code`, `bytes`), `request.retry`,
  `request.failed`, `request.stale_fallback`, `parse.failed`, and
  cache hit/miss at `DEBUG`. Logs are written to stderr only so the
  stdio MCP transport is never interfered with.
- **Identified User-Agent** on every outgoing upstream request:
  `ausecon-mcp-server/<version> (+https://github.com/AnthonyPuggs/ausecon-mcp-server)`.
- **Persistent on-disk cache**. The in-memory `TTLCache` is now a
  memory + disk dual-layer cache that survives process restarts,
  so `uvx`-spawned server sessions no longer pay full upstream
  latency on every first call. Disk I/O is fail-soft: corrupt
  JSON, schema mismatches, and write errors self-heal and log a
  warning without failing the request.
- **`stale-if-error` fallback**. If an upstream request fails
  (`AuseconUpstreamError`) and a previously cached payload exists
  on disk, the server returns the cached payload with
  `metadata.stale = true`, `metadata.cached_at`, and
  `metadata.expires_at`. Parse errors (`AuseconParseError`) are
  **not** masked — those still raise, so upstream shape drift
  remains a first-class signal.
- **`metadata.server_version`** on every data response so bug
  reports can reference the exact release that produced them.
- **Nightly integration suite** in `integration_tests/` that hits
  the live ABS and RBA endpoints, plus a GitHub Actions workflow
  (`integration.yml`) that runs on a cron schedule, uploads pytest
  output as an artefact, and upserts a single `upstream-drift`
  issue on failure instead of opening duplicates.
- Environment knobs `AUSECON_CACHE_DIR`, `AUSECON_CACHE_DISABLED`,
  and `AUSECON_LOG_LEVEL` documented in a new README "Operations"
  section.

### Changed
- `TTLCache` config (disk directory, disabled flag, TTL) is now
  resolved in `__init__`, not at import. Cache reads return deep
  copies so callers cannot mutate stored payloads.
- Added `platformdirs` as a direct dependency for cache location
  resolution.

## [0.6.0] - 2026-04-18

### Added
- MCP `resources` surface: `ausecon://catalogue` (flat index of every
  curated ABS and RBA entry), `ausecon://abs/{dataflow_id}`, and
  `ausecon://rba/{table_id}`. Lets clients browse the catalogue in a
  resource picker without calling `search_datasets` blind.
- MCP `prompts` surface: four slash-command templates —
  `summarise_latest_inflation`, `compare_cash_rate_to_cpi`,
  `macro_snapshot`, and `discover_dataset` — that chain existing tools
  into common economist workflows.
- `readOnlyHint` and `openWorldHint` annotations on every tool so
  compliant clients can render them appropriately.

## [0.5.5] - 2026-04-18

### Fixed
- The `mcp-name` marker in the README and the `server.json` name now
  use the GitHub username casing `AnthonyPuggs` instead of lowercase.
  The MCP Registry's namespace check is case-sensitive and was
  rejecting the publish with a 403.

## [0.5.4] - 2026-04-18

### Added
- Hidden `mcp-name` marker in the README and a `server.json` manifest at
  the repo root, in preparation for listing in the official MCP Registry
  (`registry.modelcontextprotocol.io`). The marker becomes part of the
  PyPI package description and is how the registry verifies ownership
  of the PyPI package for server name
  `io.github.anthonypuggs/ausecon-mcp-server`.
- `Dockerfile` installing the published PyPI package into an isolated
  `uv tool` environment and running it as a non-root user.

### Changed
- README and example client configs install the server via
  `uvx ausecon-mcp-server` from PyPI instead of guiding a local clone
  plus `uv --directory ...` invocation.
- `fastmcp.json` now declares `name`, `description`, `tags`, and
  `homepage` metadata for registry discovery.
- The `Release` workflow now also builds and publishes a container
  image to `ghcr.io/AnthonyPuggs/ausecon-mcp-server` after each PyPI
  release, tagged with the semver and `latest`.

### Fixed
- The release Dockerfile no longer passes two package specs to
  `uv tool install` when pinning the package version; the build used to
  fail with exit code 2 because `${VAR:+...}` and `${VAR:-...}` both
  fired on a set variable.

### Changed
- README and example client configs now install the server via
  `uvx ausecon-mcp-server` from PyPI instead of guiding a local clone
  plus `uv --directory ...` invocation.
- `fastmcp.json` now declares `name`, `description`, `tags`, and
  `homepage` metadata for registry discovery.
- The `Release` workflow now also builds and publishes a container
  image to `ghcr.io/AnthonyPuggs/ausecon-mcp-server` after each PyPI
  release, tagged with the semver and `latest`.

### Added
- `Dockerfile` installing the published PyPI package into an isolated
  `uv tool` environment and running it as a non-root user.

## [0.5.2] - 2026-04-17

### Changed
- Package version is now derived from git tags via `hatch-vcs` instead of
  being hardcoded in `pyproject.toml`, keeping the tag and the published
  PyPI artifact in sync automatically.
- Added Cursor and VS Code configuration snippets to the README alongside
  the existing Claude Desktop, Claude Code, and Codex entries.
- Added a tag-triggered `Release` workflow that builds and publishes to
  PyPI via Trusted Publishing (OIDC).

## [0.5.0] - 2026-04-17

Semantic-defaults and release-readiness release. Curated
`get_economic_series` concepts now resolve to concrete series by default, and
the public onboarding docs now cover the main local MCP clients.

### Changed
- `cash_rate_target`, `headline_cpi`, `trimmed_mean_inflation`, and
  `gdp_growth` now resolve to narrowed default series instead of broad ABS
  datasets or RBA tables.
- Curated catalogue entries for `CPI`, `ANA_AGG`, `a2`, and `g1` now include
  populated default semantic variants used by the resolver.
- `README.md` now documents the actual `get_economic_series` inputs and
  provides self-serve local setup instructions for Claude Desktop, Claude Code,
  and Codex.

### Fixed
- ABS structure parsing now handles the current SDMX structure shape where
  dimension metadata is nested under `ConceptIdentity` / `LocalRepresentation`
  and includes `TimeDimension` entries.
- ABS CSV parsing now handles current upstream column names such as
  `TIME_PERIOD`, `UNIT_MEASURE`, `UNIT_MULT`, and `OBS_STATUS`, rather than
  only the older labelled column variants.
- Repository hygiene and behavioural tests now pin the `v0.5.0` semantic
  shortcut contract and public onboarding text.

## [0.4.0] - 2026-04-17

Semantic resolver release. `get_economic_series` accepts variant / geography /
frequency and dispatches to narrowed ABS or RBA retrievals.

### Added
- `ausecon_mcp.catalogue.resolver` module exposing `resolve()`, `build_abs_key()`,
  `ResolvedQuery`, and the `CURATED_SHORTCUTS` map (replaces the removed
  `CURATED_SERIES` dict on `server`).
- ABS SDMX key construction that orders dimensions by `position`, composes from
  literal dot-keys or `DIM=code;DIM=code` variant fragments, and validates each
  emitted code against the live codelist.
- RBA variant resolution returns the variant's `rba_series_ids` as the
  `get_rba_table` filter.
- `tests/test_resolver.py` — 19 unit tests covering unknown/ambiguous concepts,
  unknown/unpopulated variants, frequency/geography validation, key composition,
  and codelist mismatches.
- First populated variant: `g1.headline` → `["GCPIAG"]`. Additional variants are
  populated progressively as `scripts/dump_variant_candidates.py` output is
  reviewed.

### Changed
- `get_economic_series` no longer rejects `variant` / `geography` / `frequency`;
  it routes through the new resolver. Unknown values raise actionable errors
  listing what is available.
- When a curated shortcut has no variant supplied and no explicit variant is
  declared, the response is identical to v0.3.2 (whole dataset or whole table).

### Removed
- `CURATED_SERIES` dict and `_unsupported_semantic_options` helper from
  `server.py`.

## [0.3.2] - 2026-04-17

Bridge release between the v0.3.x discovery work and the upcoming v0.4.0 semantic
resolver. No tool-surface changes.

### Added
- `CHANGELOG.md` seeded from git history. Earlier releases are reconstructed from
  commit history and the README version notes.
- `scripts/dump_variant_candidates.py` — dev-only helper that fetches each curated
  RBA table and ABS dataflow structure, then writes a reviewable reference doc at
  `docs/variant_candidates.md`. Used to hand-populate `variants[*].abs_key` and
  `variants[*].rba_series_ids` in preparation for the v0.4.0 resolver.

### Changed
- `get_economic_series` now raises a version-neutral message when `variant`,
  `geography`, or `frequency` are supplied. The previous message referenced
  `v0.3.0` even in v0.3.1.

## [0.3.1] - 2026-04-16

### Fixed
- Support Python 3.10 by depending on `tomli` for pre-3.11 interpreters.
- Allow `pytest >= 9`.

### Changed
- README now displays a release badge.

## [0.3.0] - 2026-04-14

Discovery release. Same six-tool surface, materially expanded catalogue and
deterministic search ranking.

### Added
- Expanded ABS catalogue to ~30 curated dataflows across prices, labour, national
  accounts, activity, housing & construction, external sector, credit & finance,
  and demographics.
- Expanded RBA catalogue to ~30 active tables (plus `discontinued: True` tagging
  where applicable) across monetary policy, payments, money & credit, interest
  rates, exchange rates, inflation, output & labour, external sector, and
  household finance.
- `search_datasets` uses deterministic tiered scoring: exact id > exact alias >
  exact name > full-term match > partial-term match > description match.
- Catalogue entries declare resolver schema fields (`frequencies`, `geographies`,
  `variants`) that stay inert until the v0.4.0 resolver consumes them.
- Catalogue-coverage and search-ranking tests in `tests/test_catalogue.py`.

## [0.2.0] - 2026-04-12

Hardening release.

### Added
- `validation.py` — input validation for dataflow IDs, keys, ABS periods, ISO
  dates, positive integers, series IDs, categories, and `updated_after`
  timestamps. Applied at every tool boundary.
- `providers/_retry.py` — exponential backoff (0.1s → 0.2s → 0.4s, 3 attempts)
  with 4xx-no-retry / 5xx-retry / timeout-retry behaviour.
- Provider-level error wrapping: `AuseconParseError` for malformed upstream
  payloads, `AuseconUpstreamError` for HTTP failures.
- Per-provider TTLCache (3600s default) for raw upstream payloads.
- Support for ABS `a2` event-style tables.

## [0.1.0] - 2026-04-12

Initial public release.

### Added
- FastMCP server exposing six tools (`search_datasets`, `get_abs_data`,
  `get_abs_dataset_structure`, `get_rba_table`, `list_rba_tables`,
  `get_economic_series`).
- Async httpx providers for ABS SDMX REST and RBA statistical CSVs.
- Pure-function parsers for ABS SDMX CSV, ABS structure XML, and RBA CSVs.
- Initial curated catalogues for ABS and RBA, plus a four-concept
  `CURATED_SERIES` semantic shortcut map.

[Unreleased]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v1.22.2...HEAD
[1.22.2]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v1.22.1...v1.22.2
[1.22.1]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v1.22.0...v1.22.1
[1.22.0]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v1.21.3...v1.22.0
[1.21.3]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v1.21.2...v1.21.3
[1.21.2]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v1.21.1...v1.21.2
[1.21.1]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v1.21.0...v1.21.1
[1.21.0]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v1.20.1...v1.21.0
[1.20.1]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v1.20.0...v1.20.1
[1.20.0]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v1.19.0...v1.20.0
[1.19.0]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v1.18.0...v1.19.0
[1.18.0]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v1.17.0...v1.18.0
[1.17.0]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v1.16.0...v1.17.0
[1.16.0]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v1.15.0...v1.16.0
[1.15.0]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v1.14.6...v1.15.0
[1.14.6]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v1.14.5...v1.14.6
[1.14.5]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v1.14.4...v1.14.5
[1.14.4]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v1.14.3...v1.14.4
[1.14.3]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v1.14.2...v1.14.3
[1.14.2]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v1.14.1...v1.14.2
[1.14.1]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v1.14.0...v1.14.1
[1.14.0]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v1.13.0...v1.14.0
[1.13.0]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v1.12.1...v1.13.0
[1.12.1]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v1.12.0...v1.12.1
[1.12.0]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v1.11.0...v1.12.0
[1.11.0]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v1.10.0...v1.11.0
[1.10.0]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v1.9.0...v1.10.0
[1.9.0]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v1.8.0...v1.9.0
[1.8.0]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v1.7.1...v1.8.0
[1.7.1]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v1.7.0...v1.7.1
[1.7.0]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v1.6.0...v1.7.0
[1.6.0]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v1.4.1...v1.5.0
[1.4.1]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v1.4.0...v1.4.1
[1.4.0]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v1.2.1...v1.3.0
[1.2.1]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v.1.2.0...v1.2.1
[1.2.0]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v1.1.0...v.1.2.0
[1.1.0]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v0.13.1...v1.0.0
[0.13.1]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v0.13.0...v0.13.1
[0.13.0]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v0.12.1...v0.13.0
[0.12.1]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v0.12.0...v0.12.1
[0.12.0]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v0.11.0...v0.12.0
[0.11.0]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v0.10.0...v0.11.0
[0.10.0]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v0.9.0...v0.10.0
[0.9.0]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v0.8.0...v0.9.0
[0.8.0]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v0.5.5...v0.6.0
[0.5.0]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v0.3.2...v0.4.0
[0.3.2]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v0.3.1...v0.3.2
[0.3.1]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/AnthonyPuggs/ausecon-mcp-server/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/AnthonyPuggs/ausecon-mcp-server/releases/tag/v0.1.0
