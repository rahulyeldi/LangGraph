# Multi-Database Text-to-SQL Agent with LangGraph and Vertex AI

This project demonstrates a sophisticated agent capable of answering natural language questions by querying multiple, distinct databases. It leverages a powerful combination of LangChain, LangGraph, and Google's Vertex AI to create a robust and intelligent Text-to-SQL system.

## 1. The Problem

In many organizations, data is siloed across various databases, each with its own specific domain and schema. Answering a simple business question might require:
1.  **Knowing which database** holds the relevant information.
2.  **Understanding the specific table structures** and relationships within that database.
3.  **Proficiency in writing SQL** to extract the data.

This process is inefficient, requires significant technical expertise, and creates a bottleneck for non-technical users who need access to data-driven insights. A user asking "Which genre has the longest tracks?" shouldn't need to know that the answer lies in the `Chinook.db` database and requires a complex SQL query joining multiple tables.

## 2. The Solution

This project implements an intelligent agent that automates the entire text-to-SQL workflow, providing a single, natural language interface to query multiple databases.

The agent uses a stateful, graph-based architecture to make decisions and interact with data sources. The core workflow is as follows:

1.  **Database Routing (RAG):** The agent first determines the most appropriate database to answer the user's question. It uses a **Retrieval-Augmented Generation (RAG)** approach, where a FAISS vector store contains embeddings of each database's name, description, and schema. The user's question is used to perform a similarity search, automatically routing the query to the correct database (e.g., questions about music go to `Chinook`, questions about movies go to `Sakila`).

2.  **Schema Analysis:** Once a database is selected, the agent uses the LLM (Gemini) to identify the most relevant tables for the user's question and retrieves their schemas. This avoids overwhelming the model with unnecessary information from irrelevant tables.

3.  **Iterative SQL Generation & Correction:** The agent, now armed with the right context, generates a SQL query. This query is passed through a "check" node in the graph, where the LLM reviews it for syntactical correctness and common mistakes, rewriting it if necessary. This self-correction loop enhances the reliability of the generated SQL.

4.  **Query Execution & Final Answer:** The validated SQL query is executed against the selected database. The results are returned to the agent, which then synthesizes them into a final, human-readable natural language answer.

This entire process is orchestrated by **LangGraph**, which manages the sequence of states and tool calls, creating a resilient and observable workflow.

## 3. Architecture & Technologies

-   **LLM:** Google Gemini (`gemini-2.5-flash`) via Vertex AI for reasoning, SQL generation, and natural language synthesis.
-   **Graph Orchestration:** `LangGraph` to define and compile the agent's state machine, ensuring a predictable and debuggable flow.
-   **Framework:** `LangChain` for integrating the LLM, database toolkits, and vector stores.
-   **Database Routing:** A FAISS vector store is used for efficient RAG-based retrieval of the target database.
-   **Databases:** The agent is connected to three sample SQLite databases:
    *   **Chinook:** A music store database.
    *   **Sakila:** A DVD rental store database.
    *   **Employee:** A human resources database.
-   **Tooling:** The agent is equipped with a `SQLDatabaseToolkit` which provides tools like `sql_db_list_tables`, `sql_db_schema`, and `sql_db_query` that the LLM can call to interact with the databases.

### Workflow Visualization

The agent's logic is structured as a graph. The PNG visualization of this graph is saved to `assets/agent_graph.png`.

<img src="assets/agent_graph.png" alt="Agent Graph" width="300"/>

## 4. Setup and Usage

### Prerequisites
-   Python 3.10+
-   Access to Google Cloud with Vertex AI enabled.
-   The sample SQLite database files: `Chinook.db`, `employee.db`, `sakila.db`.

### Installation
1.  **Clone the repository:**
    ```bash
    git clone <repository-url>
    cd <repository-directory>
    ```

2.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```
    *(Note: Based on the notebook imports, the `requirements.txt` file should contain `langchain`, `langchain-google-vertexai`, `langchain-community`, `langgraph`, `faiss-cpu`, `rich`, `ipython`)*

3.  **Place Databases:** Ensure the SQLite database files (`Chinook.db`, `sakila.db`, `employee.db`) are located in a `../data/` directory relative to the notebook.

### Configuration
In the notebook, update the following cell with your Google Cloud project details:
```python
project_id = "YOUR_GCP_PROJECT_ID"
location = "YOUR_GCP_REGION" # e.g., "us-central1"