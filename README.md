# Real Estate Market Insight Chatbot

AI-powered real estate analysis tool built as a full-stack assignment project.  
It reads structured market data from Excel, analyzes it with Gemini, and exposes the results via a REST API and a React dashboard.

---

## 🚀 Features

### Backend (Django + DRF + Gemini)
- Reads market data from an Excel file (`realestate.xlsx`) using **pandas**.
- Single analysis endpoint:  
  `POST /api/analyze/`
- Supports:
  - Locality detection from natural-language queries  
  - Year-wise aggregation of:
    - Average prices (flat weighted average rate)
    - Demand proxy (total units)
  - Per-locality filtering (e.g. *Wakad*, *Aundh*, *Ambegaon Budruk* …)
  - **Compare mode**: query can mention multiple areas, all are analyzed.
- Uses **Gemini 2.5** to generate a natural-language market summary.
- JSON response includes:
  - `summary` – AI-generated text
  - `chart` – arrays for `years`, `price`, `demand`
  - `table` – cleaned raw records from Excel
  - `meta` – detected areas, row count

### Frontend (React + Vite)
- Modern single-page dashboard built with:
  - **React + Vite**
  - **Bootstrap 5** for layout
  - **Lucide icons**
  - **Recharts** for visualization
- Main UI features:
  - Smart query box (e.g. *“Give me analysis of Wakad”*, *“Compare Ambegaon Budruk and Aundh demand trends”*)
  - AI summary card
  - Line chart: **Price vs Demand** over years
  - Data table: key market stats per year & area

### Comparison Mode
When query includes multiple valid areas:

- Backend returns all matching areas.
- Frontend:
  - Shows **one card per area**
  - Each card contains:
    - Its own chart
    - Its own table
  - Cards are placed **side-by-side in a horizontally scrollable strip**.

### Export / Download
- **Excel export** using **ExcelJS**:
  - Single-area mode → one sheet with current table.
  - Compare mode → one sheet per area.
- **PDF export** using **jsPDF + jspdf-autotable**:
  - Single-area mode → Summary + table in one PDF.
  - Compare mode → one page per area with its own table.

---

## 🧱 Tech Stack

**Backend**
- Python 3.x
- Django 5.x
- Django REST Framework
- pandas, numpy
- google-generativeai (Gemini 2.5)
- python-dotenv

**Frontend**
- React (Vite)
- Bootstrap 5
- Recharts
- Lucide React icons
- ExcelJS + file-saver
- jsPDF + jspdf-autotable
- Axios

---

## 📁 Project Structure (high level)

```text
realestate-chatbot/
├── backend/
│   ├── manage.py
│   ├── realestate/           # Django project
│   │   ├── settings.py
│   │   ├── urls.py
│   │   └── ...
│   └── api/                  # Django app
│       ├── views.py          # /api/analyze/ implementation
│       ├── excel_loader.py   # loads realestate.xlsx
│       ├── llm.py            # Gemini integration
│       ├── urls.py
│       └── data/
│           └── realestate.xlsx
└── frontend/
    └── realestate-ui/
        ├── index.html
        ├── vite.config.js
        └── src/
            ├── api.js
            ├── App.jsx
            ├── main.jsx
            └── components/
                ├── Header.jsx
                ├── ChatBox.jsx
                ├── Summary.jsx
                ├── ChartDisplay.jsx
                ├── TableDisplay.jsx
                ├── LoadingState.jsx
                ├── DownloadBar.jsx
                └── CompareAreaStrip.jsx
