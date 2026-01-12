# Team Standards for Development
**Last Updated:** 01-11-2026

### **Coding Standards**
* **Language:** Python (Backend), JavaScript/TypeScript (Chrome Extension).
* **Linting:** Use `ESLint` for the extension and `Flake8` for Python to ensure consistent style.
* **Comments:** Use JSDoc/Docstrings for all public functions and complex logic blocks.

### **Testing Plan**
* **Unit Testing:** Every core module (Parser, Auth, Agent logic) must have associated tests.
* **Integration:** Test the communication between the Manifest V3 extension and the backend API.
* **Manual Checks:** Verify UI rendering on major job boards (Workday, Greenhouse, Lever).

### **Branching & Review**
* **Git Flow:** Use `main` for stable releases and `develop` for active integration. Feature branches should follow the naming convention `feature/feature-name`.
* **Pull Requests (PRs):** At least one peer review is required before merging into `develop`.
* **CI/CD:** Automated linting and tests run on every push to the repository.

***