# Project Brief

**Gemini Balance** is a high-performance Python FastAPI application designed to act as a proxy and load balancer for the Google Gemini API.

It addresses the need for managing multiple API keys to overcome rate limits and ensure high availability. The system provides a unified interface that is compatible with both Gemini's native API and the OpenAI API format, allowing seamless integration with existing tools and clients.

## Core Requirements
- **Load Balancing**: Automatically rotate through a pool of Gemini API keys.
- **API Compatibility**: Support both native Gemini API and OpenAI-compatible API endpoints.
- **High Availability**: Automatic retry mechanisms and error handling for failed requests.
- **Management**: Web-based interface for monitoring key status and configuring system settings.
- **Extensibility**: Support for image generation, text-to-speech, and internet search capabilities.