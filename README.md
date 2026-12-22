# Google Search UI Automation with Cypress

A Cypress-based UI automation project that validates how a current headline from **The Guardian** can be discovered through **Google Search**. The suite retrieves the first news headline displayed on The Guardian's news page, searches for that headline on Google, checks that Google returns multiple search entries, and verifies whether The Guardian appears among the results.

The project demonstrates a Page Object Model (POM)-inspired structure, reusable Cypress helper methods, fixture-driven test data, and Mochawesome test reporting.

[![Cypress](https://img.shields.io/badge/Cypress-9.7.0-17202C?logo=cypress&logoColor=white)](https://www.cypress.io/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Mochawesome](https://img.shields.io/badge/Reports-Mochawesome-blue)](https://github.com/adamgruber/mochawesome)

---

## Project objective

The purpose of this project is to exercise a real-world UI flow across two public websites:

1. Open The Guardian's news page.
2. Identify the first news headline associated with the current date.
3. Clean and shorten the headline so it can be used as a Google search query.
4. Search Google using that headline.
5. Validate that the Google results page contains more than one search entry.
6. Check whether The Guardian is represented in the results; if it is not, append `Guardian` to the search query and check again.

This is an example of cross-site UI validation using browser automation. It is not an API test and does not validate Google's ranking algorithm or guarantee that a particular article will always appear first.

## Key capabilities

- **End-to-end browser automation:** Automates a user journey across The Guardian and Google Search.
- **Dynamic date handling:** Builds a date string at runtime to locate the news section for the current day.
- **Headline extraction and normalisation:** Removes non-alphabetic characters, trims the headline and limits the query length; handles headlines beginning with `Live`.
- **Page Object Model-inspired organisation:** Keeps page-specific selectors in separate page classes.
- **Reusable utilities:** Centralises actions such as entering search text, interacting with cookie controls and checking search results.
- **Fixture-driven test data:** Stores the Guardian search term and URL outside the test implementation.
- **HTML test reporting:** Uses Mochawesome and its merge/report generator packages to create an HTML report.

## Technology stack

| Area | Technology |
|---|---|
| Language | JavaScript (ES6 modules) |
| UI automation | Cypress 9.7.0 |
| Test structure | Mocha / Cypress |
| Reporting | Mochawesome, mochawesome-merge, cypress-multi-reporters |
| Test data | Cypress fixtures (JSON) |
| Browsers configured in npm scripts | Chrome |

## Framework structure

```text
Google-LInks-UI-Automation/
├── cypress/
│   ├── fixtures/
│   │   └── data.json
│   ├── integration/
│   │   └── verify-news-in-google.spec.js
│   ├── pages/
│   │   ├── google-search.js
│   │   └── guardian-news.js
│   ├── plugins/
│   │   └── index.js
│   ├── support/
│   │   ├── commands.js
│   │   └── index.js
│   ├── utilities/
│   │   └── utils.js
│   └── reports/
│       └── mochareports/
├── mochawesome-report/
├── cypress.json
├── package.json
├── package-lock.json
└── README.md
```

> The uploaded archive also contains a `node_modules` directory and generated report/screenshot artifacts. These are not required to understand or install the project; dependencies should normally be restored from `package-lock.json`.

## Test scenarios

The main spec file is `cypress/integration/verify-news-in-google.spec.js`.

| Scenario | What it checks |
|---|---|
| Google returns multiple entries | Checks that the Google search input/result selector matches more than one element. |
| Guardian appears in search results | Checks whether the configured Guardian URL is visible in the results after adding `Guardian` to the search query. |

The test setup runs before each scenario. It opens the configured Guardian news page, extracts the headline and navigates to Google to search for it.

## Page objects and utilities

### Page objects

- `cypress/pages/guardian-news.js` — constructs a selector for the first news item associated with today's date.
- `cypress/pages/google-search.js` — stores selectors for Google's search field and cookie dialog elements.

### Utilities

`cypress/utilities/utils.js` contains reusable methods for:

- Generating today's date in the format used by the Guardian page.
- Extracting and cleaning the news headline.
- Opening Google Search.
- Interacting with elements inside the cookie iframe.
- Typing a query and submitting it with Enter.
- Checking the number of matching search elements.
- Checking whether an expected source is visible.

### Test data

`cypress/fixtures/data.json` contains the Guardian search suffix and expected Guardian URL. This keeps those values separate from the test flow.

## Prerequisites

- Node.js and npm
- Google Chrome
- Internet access to The Guardian and Google Search

The project uses Cypress 9.7.0. Use a Node.js version compatible with that Cypress release, or upgrade Cypress and validate the configuration before adopting a newer Node.js runtime.

## Installation

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd Google-LInks-UI-Automation
```

### 2. Install dependencies

```bash
npm ci
```

If you do not have a lockfile in your working copy, use:

```bash
npm install
```

### 3. Run the tests

Run in headed Chrome mode:

```bash
npm run execute:headed
```

Run in headless Chrome mode:

```bash
npm run execute:headless
```

The underlying Cypress commands are also available:

```bash
npm test
npm run test:headless
```

The `execute:*` scripts are intended to clean prior report output, run the tests and generate a Mochawesome report. Review the npm script chain if you change the test command or reporting configuration.

## Test reports

The project configures Cypress to use `cypress-multi-reporters` with Mochawesome as the reporter. The npm scripts are intended to:

1. Remove previous report output.
2. Execute the Cypress suite.
3. Merge Mochawesome JSON output.
4. Generate an HTML report.

The configured report output is under:

```text
cypress/reports/mochareports/
```

Open `report.html` in a browser after a successful report-generation run.

## Configuration

### Cypress configuration

`cypress.json` currently defines:

- The Guardian news page as `baseUrl`.
- Request timeout.
- Screenshot capture on test failure.
- Video recording disabled.
- Mochawesome reporter configuration.
- Chrome web security configuration.

### Fixture configuration

Update `cypress/fixtures/data.json` if the expected source or search suffix needs to change.

## Current implementation notes

The following are important observations from the source code and should be addressed before treating the suite as a stable regression test:

1. **Google navigation flow needs verification.** `searchGoogle()` uses `cy.origin()` to visit Google, but the callback currently does not enter the supplied search query. The test subsequently types into a selector outside that callback. Validate this cross-origin flow against the Cypress 9.7.0 behaviour and move the search interaction into the appropriate origin context.
2. **Search-result assertion may target the wrong element.** `checkNumberofEntriesinGoogleSearchIsMoreThan()` checks the length of the Google search input selector (`input[name="q"]`). That selector normally represents the search box, not the list of result entries. Use a stable results-container/result-card selector and assert its count.
3. **Guardian result check is broad.** `cy.contains(expected_source)` checks for visible text, while the fixture value is a URL. Prefer locating result links and asserting that an anchor's `href` belongs to `theguardian.com`.
4. **Iframe interaction is brittle.** The cookie helper reaches into an iframe using jQuery contents. Consider a supported Cypress iframe strategy or a resilient cookie-handling approach, and handle the case where the consent prompt is absent.
5. **Fixed waits reduce reliability.** Replace `cy.wait(1000)` with assertions that wait for the relevant page element or navigation state.
6. **Unused or incomplete helper code.** `checkForHyperLinkContentInIframe()` references `element` without accepting it as a parameter. Review or remove it if it is not needed.
7. **Selector resilience.** Google and publisher page markup can change frequently. Prefer robust selectors and keep selectors isolated in the page objects.
8. **External-site dependency.** The tests rely on live third-party websites, cookie prompts, regional content and search results. Their markup and result ordering can change independently of this repository.
9. **Browser compatibility.** The npm scripts explicitly request Chrome. Ensure Chrome is installed in the execution environment.
10. **Dependency maintenance.** Cypress 9.7.0 is an older major release. Plan an upgrade to a supported Cypress version and revalidate cross-origin handling, configuration format and reporter integration.

## Possible next enhancements

- Add explicit assertions for the headline extracted from The Guardian.
- Assert the actual Google result cards and validate their destination URLs.
- Add test cases for empty headlines, live-blog headlines and missing news content.
- Replace fixed waits with condition-based synchronisation.
- Add environment-based browser and base URL configuration.
- Add GitHub Actions CI execution with archived Mochawesome reports.
- Exclude `node_modules`, generated reports, screenshots and local artefacts from version control unless intentionally required.

## Scope and limitations

This project demonstrates browser-based validation of a news-search journey. It does not provide a deterministic check of search ranking, article accuracy, or availability of a particular result. Because it depends on live public websites, results may vary by date, region, consent state and changes to either site's UI.

## Author

**Aswin Edavalath**

- [GitHub](https://github.com/aswine18916)
