### **/upload**

## API Reference

Method: POST\
Input Type: multipart/form-data\
Description: Receives raw PDF/Docx resume. Saves file to backend for Selenium access.

### **/profile**
Method: POST\
Input Type: application/json\
Description: Receives the structured ProfileData object after user review. Triggers the Interaction Engine.

### **/**
Method: GET\
Input Type: N/A\
Description: Health check to verify server status.

## Data Models

Work_experience: Nested object of jobs (Company, Role, Dates, Description).\

Technical experience: Nested object of specific user-defined skills.\

Education: List of education history. \

General applicant data: other applicant data not grouped in the above categories, like country, first name, profile url, linkedin url, etc.
