# 🗺️ AI Map Search Agent (n8n Automation)

## 🚀 Overview
This project is an AI-powered geolocation automation built using **n8n**, which converts natural language queries into structured location-based data.

Example:
> "Find cafes in Indore, Madhya Pradesh"

The workflow automatically:
- Detects location
- Fetches coordinates (lat/long)
- Searches businesses via Google Maps
- Extracts structured data
- Stores results in Google Sheets

---

## ⚙️ Workflow Architecture

Chat Input → AI Agent → Geocode API → Google Maps Search → Data Parsing → Google Sheets

---

## 🧠 Key Features

- 🌍 **Automatic Geocoding**  
  Converts city names into latitude/longitude using OpenStreetMap (Nominatim)

- 🔎 **Location-Based Search**  
  Uses Google Maps (Serper API) to fetch accurate business data

- 📊 **Structured Data Extraction**  
  Extracts:
  - Name  
  - Address  
  - Phone Number  
  - Website  
  - Rating  
  - Opening Hours  
  - Email  

- 📉 **Limited & Clean Output**  
  Returns maximum **2 leads per query** with strict formatting

- ✅ **Data Validation**
  - Ensures results belong to the requested city
  - Removes invalid/empty entries
  - Cleans phone numbers

- 📄 **Google Sheets Integration**
  - Automatically appends structured data into Sheets
  - Supports update & append workflows

- 🔁 **Automation Ready**
  - Supports webhook trigger
  - Can be extended for bulk queries or CRM integration

---

## 🛠 Tech Stack

- **n8n** (Workflow Automation)
- **OpenRouter / Gemini (LLM)** (AI Agent)
- **Google Maps (Serper API)** (Business Search)
- **OpenStreetMap (Nominatim API)** (Geocoding)
- **Google Sheets API** (Data Storage)

---

## 📂 Setup Instructions

### 1. Import Workflow
- Open n8n
- Click **New Workflow**
- Import `workflow.json`

### 2. Configure Credentials
Add the following credentials in n8n:

- Google Sheets OAuth2
- OpenRouter API (or Gemini API)
- Serper API Key (for Google Maps search)

### 3. Run Workflow
- Trigger using chat/webhook
- Example query:
```

Find cafes in Indore, Madhya Pradesh

````

---

## 📸 Sample Output

```json
[
{
  "Name": "Cafe XYZ",
  "Address": "Indore, Madhya Pradesh",
  "Number": "9876543210",
  "Website": "www.cafexyz.com",
  "Rating": "4.3",
  "Opening Hours": "10 AM - 11 PM",
  "Email": "N/A"
}
]
````

---

## 🔄 Workflow Logic

1. User sends query
2. AI Agent extracts:

   * Location
   * Search intent
3. Geocode Tool:

   * Converts location → lat/long
4. Map Search Tool:

   * Fetches business data
5. Code Node:

   * Cleans & formats JSON
6. Google Sheets:

   * Stores results

---

## 🎯 Use Cases

* Lead generation automation
* Local business discovery
* Sales prospecting
* Market research
* Data collection pipelines
