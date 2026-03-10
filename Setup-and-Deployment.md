## Frontend Setup
1. From a new terminal window, navigate to the front end folder
2. Install dependencies:\
cd frontend\
npm install\
npm run dev
3. The web application will open at http://localhost:5173

## Backend Setup
1. Navigate to the backend folder
2. Install dependencies: \
cd backend\
pip install -r requirements.txt
3. Create a configuration file by copying the .env.example file as such:\
cp .env.example .env
4. Open the .env file and replace “your_openai_api_key_here” with your own OpenAI API key
5. Start the backend server:\
Python -m uvicorn api.endpoints:app -- port 8000
6. You should see it running at http://localhost:8000 -leave this terminal open

## Chrome Extension Setup
1. Open Chrome and go to chrome://extensions
2. Turn on Developer mode using the toggle in the top-right corner
3. Click "Load unpacked" and select the extension folder from the project
4. The extension will appear as "Job Application Tool" and begins running automatically

