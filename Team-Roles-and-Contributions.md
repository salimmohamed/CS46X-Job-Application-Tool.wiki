# Team Roles and Contributions

---

## Salim Mohamed

### Sprint 1 (Winter 2026)

#### Chrome Extension Profile Editor UI
- built popup ui scaffold with react components for profile editor
- created collapsible profile section cards with completion tracking
- added chrome storage hook with localstorage fallback for development
- implemented tab navigation for profile, matches, and saved views
- styled with dark theme to match main app

**PR:** https://github.com/salimmohamed/CS46X-Job-Application-Tool/pull/new/salim/profile-editor-ui

### Fall 2025
- aes256 encryption service for profile data
- github repo and kanban board setup

---

## Gareth Starratt

### Sprint 1 (Winter 2026)

**Agent Testing Framework**
The agent testing framework provides a way to test our job application automation agent against mock forms in a controlled environment. Instead of testing against live job sites (which can change and have rate limits), we can host realistic replicas locally.

**Form Template System**
Defines the structure of mock job application forms using Python dataclasses. Each template specifies pages, fields, field types (text, dropdown, radio, checkbox, file upload), and available options. Templates are saved as JSON files for easy editing and version control.

**Form Server**
A FastAPI web server that renders templates as interactive HTML forms. Supports multi-page forms with navigation, session management, and field validation.

**Interaction Tracker**
Captures everything the agent does during a test run: which fields were filled, what values were entered, which buttons were clicked, timing data, and any errors. Exports results as JSON for analysis.

**Test Runner**
Orchestrates test sessions. Loads a template, starts the server, runs the agent against it, and collects metrics on success rate, completion percentage, and field accuracy.

**Improving the Testing Webdriver**
Assisted Jessica with her Testing Webdriver. It uses the Interaction Engine from the LLM mapping service, the Page Analysis service, and the Comparison of the Analysis to HTML functions to assist with the testing framework.

**LLM Field Mapping Service**
Takes the page structure and applicant data and fills the form. For each field, decides the value (use the LLM in bulk for unclear fields, and simple rules for things like name, email, address). Uses Selenium to type in inputs, choose dropdown and radio options, set checkboxes, and upload files.

### Fall 2025

*Add your contributions here*

---

## Jessica Foley

### Sprint 1 (Winter 2026)

**Heuristics Matcher**
Used by the LLM mapping service, as a first resort before the LLM is called. Uses heuristics to look for any matches to a predetermined set of keys that are used by the webdriver to fill out the application. 

**Testing Webdriver**
Made the initial draft of the Testing Selenium Webdriver, which Gareth improved the functionality of. It uses the Interaction Engine from the LLM mapping service, the Page Analysis service, and the Comparison of the Analysis to HTML functions to assist with the testing framework.

**LLM Mapping Service**
Initially created the LLM Mapping service, which Gareth improved. It takes the results from the Page Analysis service, and then first uses Heuristics, and then AI for values the Heuristics couldn't map, and uses the Selenium Webdriver to fill the results into the job application. 

### Fall 2025

*Add your contributions here*

---

## Zachary Jones

### Sprint 1 (Winter 2026)

*Add your contributions here*

### Fall 2025

*Add your contributions here*
