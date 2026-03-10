# Team Roles and Contributions

---

## Salim Mohamed

### Sprint 1 (Winter 2026)

#### Chrome Extension Profile Editor UI
Built the popup UI scaffold with React and TypeScript components for the profile editor. Created reusable collapsible ProfileSectionCard components with field completion tracking. Implemented a custom useProfileStorage hook that uses Chrome's storage API in production and falls back to localStorage for development. Added tab navigation for profile, matches, and saved views. Styled with a dark theme to match the main app.

#### Chrome Extension Profile Storage Bridge
Added a storage bridge so that profile data saved through the web app is synced to Chrome's local storage, allowing the extension popup to display user data after resume upload.

#### Code Integration
Reviewed and merged pull requests throughout the term, resolving merge conflicts across the frontend and backend.

### Fall 2025

#### Encryption Service
Built an AES-256-GCM encryption service for securing user profile data at rest. Handles key generation, encryption, decryption, and key persistence across sessions. Wrote 16 test cases covering roundtrip encryption, Unicode support, large text fields, key management, and security validation.

#### Backend Restructuring
Reorganized the backend directory structure and integrated the encryption service into the Docker configuration.

#### Project Setup
Created the initial project README and set up the GitHub repository and Kanban board.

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

---

## Jessica Foley

### Sprint 1 (Winter 2026)

**Heuristics Matcher**
Used by the LLM mapping service, as a first resort before the LLM is called. Uses heuristics to look for any matches to a predetermined set of keys that are used by the webdriver to fill out the application. 

**Testing Webdriver**
Made the initial draft of the Testing Selenium Webdriver, which Gareth improved the functionality of. It uses the Interaction Engine from the LLM mapping service, the Page Analysis service, and the Comparison of the Analysis to HTML functions to assist with the testing framework.

**LLM Mapping Service**
Initially created the LLM Mapping service, which Gareth improved. It takes the results from the Page Analysis service, and then first uses Heuristics, and then AI for values the Heuristics couldn't map, and uses the Selenium Webdriver to fill the results into the job application. 

---

## Zachary Jones

### Sprint 1 (Winter 2026)

**Candidate Details Input Form**
Built the form that displays parsed resume data across all profile sections. Implements automatic unknown field detection, empty fields are highlighted in yellow so the user can see what needs manual input. Handles deeply nested data structures (work experience, skills, education) to detect missing values at every level.

**Chrome Extension Background Service Worker**
Central hub of the Chrome extension that manages state and communication between the popup UI, content scripts, and persistent storage. Built around Manifest V3 constraints — all state persists through chrome.storage since Chrome can terminate the worker at any time. Uses a message-passing pattern where actions are routed through a switch handler, acting as a mini API server inside the browser.

### Fall 2025

- Initialized the Vite/React project template as the foundation for the frontend application
- Built the initial landing/upload page with resume upload and cancel functionality
- Created the API resume service to send uploaded files to the backend
