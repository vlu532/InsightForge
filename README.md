# InsightForge

An advanced system for coordinating AI reasoning, sophisticated task management, and personalized user workflow execution. InsightForge acts as a centralized hub designed to facilitate complex AI-driven workflows, allowing users to leverage advanced reasoning capabilities, manage distributed tasks efficiently, and personalize their interactions via custom interfaces.

## Features

*   **AI Reasoning Coordination:** Integrates powerful AI services (e.g., via Groq client integration) to manage complex thought processes and generate coherent outcomes.
*   **Workflow Automation:** Provides robust task management via dedicated controllers and data managers, ensuring tasks flow correctly through personalized execution pipelines.
*   **Dynamic State Management:** Features a structured approach to tracking state, custom field storage, and personalized user configurations to adapt workflows to individual user needs.
*   **Service Deployment:** Includes components for managing service deployment and health checks, facilitating reliable execution environments.
*   **Intelligent Interface Generation:** Focuses on creating dynamic and interactive user interfaces, including customizable grid layouts, personalized pages, media queries, and specialized interaction components.
*   **Contextual Input Handling:** Manages various input methods, including structured JSON/string inputs, OTP handling, and content pasting, ensuring smooth user engagement with the system.
*   **Validation and Quality Control:** Incorporates specific validation strategies and assessment modules designed to ensure the quality and integrity of AI-generated reasoning steps.
*   **Conversation and Communication:** Supports real-time communication systems for managing dialogue and feedback flow within the execution process.

## Installation

This project utilizes Docker for streamlined setup and deployment.

### Prerequisites

*   Docker
*   Node.js and npm

### Setup Steps

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/vlu532/InsightForge.git
    cd InsightForge
    ```

2.  **Build and Run Docker Container:**
    Utilize the provided `Dockerfile` to build and run the complete environment locally.
    ```bash
    docker build -t insightforge .
    docker run -d --name insightforge insightforge
    ```

3.  **Configuration:**
    Configure necessary environment variables within the deployment context to connect AI reasoning modules, data stores, and external services required for the system to operate. Specific configuration schemas are defined by files such as `prompt_injection_evaluation.yaml` and `src/user_configuration_error.ts`.

## Architecture Overview

InsightForge is built as a modular system, composed of multiple synchronized services responsible for distinct domains:

*   **Service Layer (`src/*`):** Contains all core business logic, including data management (`tasks_data_manager.ts`, `custom_field_store.ts`), AI interaction (`groq_client.ts`, `codeblock_intellisense_provider.ts`, `judge.ts`), and workflow orchestration (`queue_controller.ts`, `deployment_service.ts`).
*   **Interface Layer:** Handles all user-facing components (e.g., `home_page.ts`, `bento_grid.ts`, `root_layout.tsx`), ensuring a personalized and actionable workflow execution screen.
*   **Operational Logic:** Handles input processing and system integrity verification (`input_otp_components.tsx`, `src/paste_completion.ts`).
*   **Deployment Layer:** Managed via `cef_build.yml` and the presence of a `Dockerfile`, guaranteeing consistent deployment of the coordinated system.