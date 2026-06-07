# FastAPI LLM Gateway with API Key Rate Limiting

A secure, lightweight FastAPI wrapper that connects to a local Ollama LLM instance. It implements custom API Key verification, header-based authentication, and a credit-deduction system per generation request.

## 🚀 Features

- **Local LLM Integration**: Uses `ollama` to run the `mistral` model entirely locally.
- **Header Authentication**: Validates requests via a custom `X-API-Key` HTTP Header.
- **Credit Management**: Tracks API keys and decrements credits with each successful LLM prompt.
- **Environment Safety**: Uses `.env` formatting to keep your primary secret credentials secure.

## 📋 Prerequisites

Before running this project, ensure you have the following installed:
- [Python 3.11+](https://python.org)
- [Ollama](https://ollama.com) (Make sure the `mistral` model is pulled locally via `ollama run mistral`)
- Windows PowerShell (or your preferred terminal)

## 🛠️ Installation & Setup

### 1. Clone & Navigate
```powershell
git clone <your-github-repo-url>
cd API_FOR_LLM
```

### 2. Install Required Dependencies
Run the following command in your PowerShell terminal to download all necessary libraries:
```powershell
pip install fastapi uvicorn python-dotenv ollama
```

### 3. Configure Environment Variables
Create a file named `.env` in the root folder (`API_FOR_LLM/`) and define your master API key:
```env
API_KEY=your_secret_secure_key_here
```

## ⚠️ Important Bug Fix Notice
Your current code uses `details="..."` inside the `HTTPException`. FastAPI expects the keyword argument **`detail`** (singular, no 's'). To avoid a crash when unauthorized keys are checked, update your code line to:
```python
raise HTTPException(status_code=401, detail="Invalid API key or no credits")
```

## 🏃 Running the Application

1. Make sure your Ollama application is running in the background.
2. Start the local Uvicorn development server:
```powershell
python -m uvicorn main:app --reload
```
*(Replace `main` with your specific script filename if it is different).*

## 🔌 API Endpoints & Usage

### Endpoint: `POST /generate`
Generates text responses from the local `mistral` model. Requires a valid API Key passed via headers.

#### Request Example (PowerShell `Invoke-RestMethod`)
```powershell
\$headers = @{ "X-API-Key" = "your_secret_secure_key_here" }
Invoke-RestMethod -Uri "http://127.0.0" -Method Post -Headers \$headers
```

#### Request Example (cURL)
```bash
curl -X 'POST' \
  'http://127.0.0' \
  -H 'accept: application/json' \
  -H 'X-API-Key: your_secret_secure_key_here' \
  -d ''
```

#### Successful JSON Response
```json
{
  "response": "An API key is a unique code used to identify and authenticate a user or application requesting access to a service."
}
```
