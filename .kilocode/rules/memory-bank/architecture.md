# System Architecture

## Overview
Gemini Balance is a FastAPI-based application structured to provide a high-performance proxy and load balancer for Google's Gemini API. It is designed with a layered architecture, separating concerns between configuration, routing, business logic (services), and data access.

## System Components

### 1. Core Application (`app/core/`)
- **Application Factory**: `create_app` in `application.py` initializes the FastAPI app, middleware, exception handlers, and routes.
- **Lifecycle Management**: Manages startup/shutdown events, including database connections and scheduler initialization.

### 2. Configuration Management (`app/config/`)
- **Settings**: Uses `pydantic-settings` to manage configuration from environment variables (`.env`) and the database.
- **Dynamic Sync**: Synchronizes settings between memory and the database (MySQL/SQLite) at startup.

### 3. API Routing (`app/router/`)
- **Gemini Routes**: Handles native Gemini API requests (`/gemini/v1beta`).
- **OpenAI Compatible Routes**: Provides endpoints compatible with OpenAI clients (`/openai/v1`, `/hf/v1`).
- **Management Routes**: Web interface endpoints for key management, configuration, and logs.
- **Health & Stats**: Endpoints for system health checks and usage statistics.

### 4. Service Layer (`app/service/`)
Encapsulates core business logic:
- **Key Manager**: `KeyManager` handles API key rotation, validation, and concurrency control.
- **Chat Services**: `GeminiChatService`, `OpenAIChatService` handle request processing and adaptation.
- **Proxy Service**: Manages proxy configurations for external requests.
- **Stats Service**: Tracks and reports API usage statistics.

### 5. Data Access Layer (`app/database/`)
- **ORM**: Uses SQLAlchemy for database interactions.
- **Async Support**: Supports asynchronous operations with `aiomysql` (MySQL) and `aiosqlite` (SQLite).

## Key Technical Decisions
- **Asyncio**: Built on Python's `asyncio` for high-concurrency handling of network-bound API requests.
- **FastAPI**: Chosen for its performance, ease of use, and automatic OpenAPI documentation.
- **Load Balancing Strategy**: Implements a round-robin strategy with failure detection and automatic temporary disabling of invalid keys.
- **Dual Compatibility**: Adapts internal logic to serve both Gemini and OpenAI API formats using the same underlying key pool.

## Critical Implementation Paths
1. **Request Handling**:
   Request -> Middleware -> Router -> Service (Key Selection -> API Call -> Error Handling/Retry) -> Response
2. **Key Rotation**:
   `KeyManager` maintains a cycle of keys. On failure, it increments failure counts and rotates to the next valid key.