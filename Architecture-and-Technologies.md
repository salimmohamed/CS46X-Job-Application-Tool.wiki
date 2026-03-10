# Architecture and Technologies
**Last Updated:** 01-11-2026

### **Architectural Big Picture**
The system uses an **Agentic Architecture**. Instead of static "if-then" logic, an AI agent interprets the DOM of a job portal dynamically to decide how to map user data to input fields.



### **Core Components**
1.  **Chrome Extension (Manifest V3):** The user interface that triggers scans and handles secure local storage.
2.  **AI Agent Layer:** Powered by LangChain; interprets webpage JSON maps and generates filling instructions.
3.  **Resume Parser:** A specialized microservice that converts unstructured documents into a machine-readable "Profile Object."
4.  **Security Layer:** Uses **bcrypt** for authentication and **AES256** for encrypting user data at rest.

### **Data Flow**
1.  **Scan:** Extension extracts metadata from the job application page.
2.  **Analyze:** Metadata is sent to the Backend Agent.
3.  **Match:** Agent matches "Profile Object" data to the page fields.
4.  **Execute:** Extension receives instructions and populates the form for user review.



### **Key Assumptions**
* Users are on Chromium-based browsers (Chrome, Edge, Brave).
* Job portals follow standard HTML accessibility labeling for field identification.