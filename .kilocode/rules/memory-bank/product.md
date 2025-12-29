# Product Documentation

## Problem Statement
Developers and users of Large Language Models (LLMs) often face rate limits and stability issues when relying on a single API key, especially with free or tiered services like Google Gemini. Additionally, many existing tools and frontends are built specifically for the OpenAI API format, making it difficult to switch to or integrate with Gemini models directly.

## Solution
**Gemini Balance** serves as a middleware solution that aggregates multiple Gemini API keys into a single, robust service. It handles the complexity of key management, error recovery, and API translation, providing a stable and compatible interface for downstream applications.

## User Experience Goals
- **Seamless Integration**: Drop-in replacement for OpenAI API endpoints in existing applications.
- **Reliability**: Requests should succeed even if individual keys are rate-limited or exhausted.
- **Transparency**: Users can easily monitor key status and system health via a web interface.
- **Ease of Deployment**: Simple Docker-based setup for quick deployment.

## Key Features
- **Multi-Key Load Balancing**: Rotates through configured API keys to distribute load.
- **Dual API Support**:
    - Native Gemini API (`/gemini/v1beta`)
    - OpenAI Compatible API (`/openai/v1`, `/hf/v1`)
- **Resilience**: Automatic retries on failure and temporary disabling of invalid keys.
- **Web Management**:
    - Key status monitoring (`/keys_status`)
    - Configuration management
    - Error log viewing
- **Extended Capabilities**:
    - Image generation (Imagen 3)
    - Text-to-Speech (TTS)
    - Internet Search integration
    - Image upload support (SM.MS, PicGo, Cloudflare, OSS)