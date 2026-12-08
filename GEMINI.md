# GEMINI.md

## Project Overview

This project is a real-time reputation monitoring agent built with the Google Agent Development Kit (ADK). It analyzes sentiment from various data sources to provide insights into public perception. The agent is designed to be deployed on Google Cloud.

The core of the project is a multi-agent system orchestrated by a `root_agent`. This agent delegates tasks to specialized agents for sentiment analysis and backend data management.

**Key Technologies:**

*   **Backend:** Python, Google Agent Development Kit (ADK), FastAPI
*   **Package Management:** uv
*   **Deployment:** Google Cloud Run, Vertex AI Agent Engine
*   **Code Quality:** ruff, mypy, codespell

## Building and Running

The project uses a `Makefile` to automate common tasks.

*   **Install dependencies:**
    ```bash
    make install
    ```

*   **Run the local development playground:**
    ```bash
    make playground
    ```

*   **Run the local development server:**
    ```bash
    make local-backend
    ```

*   **Deploy to Cloud Run:**
    ```bash
    gcloud config set project <your-dev-project-id>
    make cloud-run-backend
    ```

*   **Run tests:**
    ```bash
    make test
    ```

*   **Run linting:**
    ```bash
    make lint
    ```

## Development Conventions

*   The project follows standard Python best practices.
*   Code quality is enforced using `ruff`, `mypy`, and `codespell`.
*   The project uses a multi-agent architecture with a `root_agent` and specialized agents for different tasks.
*   The `sentiment_analysis_agent` uses a planner to create and execute sentiment analysis pipelines.
