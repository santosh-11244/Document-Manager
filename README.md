# Smart PDF Document Manager

A web application built with **Python** and **Streamlit** to upload, organize, search, and analyze PDF documents with metadata tagging and admin controls.

![Smart PDF Document Manager Interface](ScreenShort.jpg)

## Features

- **Upload PDFs:** Drag-and-drop or browse to upload PDF files (up to 200MB) with custom tags, descriptions, and optional lecture/document dates.
- **Search & View:** Quickly filter, search, and read stored documents directly within the app.
- **Analytics:** Track document metrics and usage insights.
- **Admin Controls:** Password-protected administrative actions, including database cleanup and reset tools.

## Project Structure

```text
Document Manager/
├── app/
│   └── main.py          # Streamlit entry point and UI layout
├── core/
│   ├── analytics.py     # Analytics service logic
│   └── services.py      # Core document management services
├── data/                # Local data files
├── db/
│   └── database.py      # Database initialization and queries
├── storage/             # Uploaded PDF file storage
├── .env                 # Environment variables (not tracked in Git)
├── pyproject.toml       # Project metadata and dependencies
└── uv.lock              # Locked dependency versions
```

## Setup & Configuration

### 1. Install Dependencies with `uv`
```bash
uv sync
```

### 2. Configure Environment Variables
Create a `.env` file in the project root and set your admin password:
```env
ADMIN_PASSWORD=your_secure_password_here
```

## Running the Application

Activate your virtual environment and start the Streamlit server:

**Windows (PowerShell / CMD):**
```bash
.venv\Scripts\activate
python -m streamlit run app/main.py
```

**macOS / Linux:**
```bash
source .venv/bin/activate
uv run streamlit run app/main.py
```

Once running, open your browser to `http://localhost:8501`.

## Tech Stack

- **Frontend:** Streamlit
- **Backend / Logic:** Python 3.13+
- **Package Management:** `uv`
- **Configuration:** `python-dotenv`

