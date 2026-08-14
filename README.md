# ☕ Shop Placement Optimization Data Agent

An autonomous AI data agent that uses natural language reasoning to analyze massive public datasets and recommend optimal business locations. Built as part of the Google Cloud GenAI Academy (Cohort 3).

This project demonstrates how to bridge Large Language Models (LLMs) with enterprise data warehouses using the **Model Context Protocol (MCP)**, allowing the AI to autonomously write SQL, execute read-only queries, and analyze results without manual intervention.

## 🚀 Key Features

* **Natural Language to SQL:** Translates plain English questions (e.g., "Where should we put 3 new coffee trucks?") into complex BigQuery SQL queries.
* **Autonomous Data Exploration:** The agent autonomously explores table schemas, evaluates data quality, and structures joins before delivering a final analysis.
* **Massive Scale Analysis:** Queries the public City Bike dataset, analyzing over 58 million trip records and 2,500+ station data points.
* **Secure Execution:** Utilizes a Read-Only BigQuery MCP Server to ensure the AI can analyze data safely without the ability to modify or drop tables.
* **Serverless Deployment:** Containerized with Docker and deployed to Google Cloud Run for scalable, on-demand web access.

## 🛠️ Architecture & Technologies

* **Core AI:** Gemini 3.6 Flash (via Vertex AI)
* **Agent Framework:** Google Agent Development Kit (ADK)
* **Data Integration:** Model Context Protocol (MCP) BigQuery Server
* **Data Warehouse:** Google BigQuery
* **Deployment:** Google Cloud Run, Artifact Registry, Docker
* **Language:** Python

## 🧠 How It Works

Instead of hard-coding SQL queries, this agent is given tools and instructions. When asked a question:
1. **Planning:** Gemini analyzes the prompt and determines what data it needs.
2. **Schema Discovery:** It uses the MCP toolset to list BigQuery tables and read column definitions.
3. **Execution:** It writes and executes SQL queries through the MCP bridge.
4. **Reasoning:** It analyzes the numerical results (e.g., commute volume, subscriber percentages, geographic diversity) and formats a strategic, human-readable recommendation.

## 💻 Local Setup & Development

To run this agent locally on your machine:

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/BharathKumar1607/Shop-Placement-Optimization-Data-Agent.git](https://github.com/BharathKumar1607/Shop-Placement-Optimization-Data-Agent.git)
   cd Shop-Placement-Optimization-Data-Agent
