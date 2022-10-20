# execution-oracle

An engine for validating semantic constraints, controlling system resources, and orchestrating secure process execution and data transformations.

`execution-oracle` is a comprehensive system designed to serve as an intelligent execution control layer. It provides robust tools for runtime validation of execution flows against predefined semantic rules, dynamic control over system resources (CPU, memory, budget), and secure orchestration of external processes and data transformations. At its core, it aims to provide an auditable, resource-aware, and semantically consistent environment for execution tasks.

## ✨ Features

*   **Semantic Constraint Validation:** Validates all execution steps against complex semantic constraints before and during processing, ensuring adherence to business logic and operational requirements.
*   **System Resource Governance:** Actively monitors, controls, and enforces usage limits for system resources (CPU, memory, budget) during execution.
*   **Secure Process Execution:** Orchestrates the execution of secure processes and commands, including custom alias command management and thorough context checking.
*   **Data Transformation Pipeline:** Facilitates secure and controlled data transformations using specialized handler modules and a defined schema parsing mechanism.
*   **Fine-Grained Control:** Integrates specific modules for managing user permissions, session states, queuing tasks (Kafka management), and real-time system diagnostics.
*   **Execution Environment Monitoring:** Includes specialized tools for analyzing process execution flow and state, including state tracking, error handling, and outcome analysis.

## 🧱 Architecture & Modules

The system is built using a modular architecture, defined largely in Rust, to provide high performance and reliable concurrency for complex orchestration tasks.

### Core Execution Layer
This layer manages the complete lifecycle of executing tasks, focusing on validation, flow, and outcome reporting.

*   **`engine`**: The central execution management core.
*   **`tool_execution`**: Handles the execution of specified external commands and processes.
*   **`execv_checker`**: Manages validating execution privileges and process context.
*   **`build_command`**: Defines the sequence and control for building execution contexts.
*   **`alias_command`**: Manages secure mappings of predefined commands.

### Resource and Permission Layer
Modules dedicated to enforcing and tracking resource boundaries and security mandates.

*   **`memory_governor`**: Controls and monitors system memory usage.
*   **`cpu` & `budget`**: Implements real-time control and constraint checking for CPU allocation and defined budgets.
*   **`permissions_design` & `permission_store`**: Handles the secure validation and lookup of operation rights.

### Data, Flow, and Constraint Layer
Components responsible for interpreting data, managing state transitions, and validating rules.

*   **`schema_parser` & `grammar_engine`**: Process execution data against defined grammatical and data schemas.
*   **`completeness_gate`**: Acts as a validation gate, ensuring required semantic constraints are met before proceeding.
*   **`value_converter`**: Facilitates secure data transformation and type conversion.
*   **`session_store` & `glean_state`**: Manages the state of execution and ongoing session data.
*   **`kafka_manager` & `stream_handler`**: Manages communication pipelines for distributing tasks and handling real-time streams.

### System Interaction & Reporting
Utilities for environment interaction, metrics reporting, and fine-grained error handling.

*   **`kill_handler`**: Manages forceful termination of runaway or failed processes.
*   **`node_db_pg_handler`**: Provides specialized interface for database state interaction (PostgreSQL).
*   **`debug_console_handler`**: Facilitates detailed debugging and monitoring input.
*   **`event` & `event_mappings`**: Manages standardized system and execution events.

## 🚀 Setup

### Prerequisites
*   Rust Toolchain (Stable recommended)
*   Docker (For environment setup)
*   Kubernetes (If deployed via `k8s_manifest.yaml`)

### Installation

Clone the repository:

```bash
git clone https://github.com/hsignet927/execution-oracle.git
cd execution-oracle
```

### Building and Running

Since this is a system engine, it is recommended to build the application using standard Rust practices.

1.  **Build Release Artifacts:**

    ```bash
    cargo build --release
    ```

2.  **Manage Containerization (Optional):**
    Use the provided `Dockerfile` and `k8s_manifest.yaml` to containerize the engine and deployment resources on Kubernetes.

3.  **Execution Workflow (Conceptual):**
    The system is designed to be integrated into CI/CD pipelines or orchestration engines. Core usage involves feeding a target execution plan, defining semantic rules, and providing execution context to the `engine.rs` module for processing, resource enforcement, and subsequent outcome determination based on the validation layers.