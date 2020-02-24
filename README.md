# system-analyzer

A comprehensive Rust workspace and integration system for dynamic state tracking, workflow management, and high-assurance data validation.

system-analyzer is designed to serve as a centralized framework for orchestrating complex tasks, monitoring dynamic states across systems, and ensuring the integrity and compliance of processed data. Leveraging Rust's performance and type safety, it establishes a foundation for building robust systems that manage workflows, execute API commands, analyze code sources, and integrate specialized external providers.

## Features

*   **Dynamic State Tracking:** Comprehensive modules for tracking complex workflow states, task management, and assignment tracking, ensuring visibility into the operational status of data pipelines.
*   **Workflow and Process Management:** Integrated YAML configuration and execution systems (`github_workflow.yml`) to define and manage multistage operational workflows.
*   **Data Validation & Assurance:** Core components are built around high-assurance logic (e.g., custom error handling, binary rule processing) dedicated to data integrity validation before critical operations.
*   **Code & Source Analysis:** Tools for internal and external analysis, including specialized analysis of source code logic (`source_analyzer`, `code_lens_analyzer`) and source data expansion.
*   **API Integration:** Facilitates external interaction through predefined API registries and service integrations, with provider support for services like OpenAI.
*   **Network & Service Management:** Framework to interact with network services (e.g., using Charm-Hyper providers) and handle dynamic service discovery and routing.
*   **Data Handling:** Utilities for specialized data formats, including Parquet export and DNS expansion, ensuring flexible output and input management.
*   **Workspace Structure:** Organized into dedicated core (`core`), application features, utility (`utils`), and testing components to maintain clear separation of concerns.

## Getting Started

### Prerequisites

*   Rust Toolchain (assumed to be installed on the system).
*   Cargo (Rust package manager).

### Installation

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/brzdev8/system-analyzer.git
    cd system-analyzer
    ```

2.  **Build Dependencies:**
    The workspace components and shared logic rely on Rust build scripts defined within `Cargo.toml`.
    ```bash
    cargo build
    ```

3.  **Run Integration Environment:**
    For running system-level simulations or managing external dependencies defined in the system architecture (e.g., Docker setup), utilize the provided compose configuration.
    ```bash
    docker-compose up -d
    ```

## Architecture Overview

The system-analyzer leverages a modular Rust workspace structure:

*   **`core/`**: Contains the foundational business logic, defining entities, transaction flows, error handling, workflow orchestration rules (`query_logic`, `assignments`, `ack_vector`, `sandbox`).
*   **`api/`**: Modules responsible for external interaction, managing endpoint registries, and handling API execution logic.
*   **`utils/`**: Helper modules implementing advanced analysis and transformation capabilities, such as code lens analysis, source parsing, and DNS expansion.
*   **`providers/`**: Services responsible for interacting with external systems (e.g., AI APIs).
*   **Configuration**: Workflow and deployment logic are managed externally via `yml` configuration files.