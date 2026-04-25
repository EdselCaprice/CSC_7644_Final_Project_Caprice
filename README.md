# Tax Research RAG Chatbot Project

## Overview
 This is my final project for CSC 7644 Applied LLM Development. This Tax Research Chatbot is a retrieval augmented generation (RAG) solution built on top of OpenAI’s GPT-4o-mini Large Language Model. This tool will be specifically aimed at public accounting professionals who specialize in state and local corporate income tax. The scope of this tool will not provide support for federal income tax topics or topics related to the taxation of passthrough entities such as partnerships, Limited Liability Companies, or entities who have elected S-Corporation status. The focus of this tool will include, but is not limited to, state apportionment methodologies as defined by state and local tax laws, state corporate income tax rates, allowable carry forward periods of net operating losses, state economic nexus thresholds, and limitations regarding the utilization of net operating losses as it relates to tax law changes introduced by the 2017 CARES Act.

##  Key features:
- A web-based interface that can be accessed on both desktop and mobile browsers
- A retrieval augmented generation solution that leverages domain specific research documentation pre-compiled by a domain expert to answer state income tax law questions
- Limit the scope of questions that the Tax Research Chatbot will provide responses to in order to prevent hallucinations and limit responses to questions that are outside the domain of the research provided.

## Technology Stack
- Frontend: React
- Backend: Python-Flask, OpenAI API, SmartSheet API, Pinecone API, OpenAI GPT-4o-mini LLM

A React frontend is used to create the chatbot interfance. On the backend, Python-Flask is used to handle all API calls to OpenAI, Pinecone, and Smartsheet. The Flask backend calls the Smartsheet API to obtain the research data. The data is chunked and stored into Pinecone's vector datastore. The user's inquiry is embedded and compared to the vectors saved in Pinecone to return the top_k results to GPT-4o-mini. From there the LLM will take the user's original inquiry and the top_k results to generate a response.

## Setup Instructions
Prerequisites:
* Backend
- Python 3.12.0
- Windows OS
- pip

* Frontend
- Javascript
- React
- npm

Required environment variables:
- SECRET_KEY=your_secret_key_here
- OPENAI_API_KEY=your_openai_api_key
- PINECONE_API_KEY=your_pinecone_api_key
- ss_url=your_smartsheets_base_url
- ss_token=your_smartsheet_token
- exclusions_sheet=sheet_id
- nexus_sheet=sheet_id
- pre_post_sheet=sheet_id
- tax_rates_sheet=sheet_id
- cfp_sheet=sheet_id
- limitations_sheet=sheet_id
- methods_sheet=sheet_id

## Running the Application

- backend
``` powershell
cd backend
python -m venv venv
.\venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

- frontend
``` powershell
cd frontend
npm install
npm start
```

Once running, the application will be available at:
- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:5000

## Repository Organization

```
CSC_7644_Final_Project_Caprice/
├── backend/
│   ├── app.py - main application logic
│   ├── research.py - module used in app.py to retrieve tax research data saved in smartsheet
│   ├── requirements.txt - dependencies
│   └── .env (you need to create this)
└── frontend/ - chatbot user interface
```

## Attributions and Citations

OpenAI Documentation
https://developers.openai.com/api/reference/overview

SmartSheet Documentation
https://developers.smartsheet.com/api/smartsheet/introduction

Pinecone Documentation
https://docs.pinecone.io/reference/api/introduction

Silicon Documentation - used for Frontend UI assets and CSS
https://silicon.createx.studio/docs/getting-started.html