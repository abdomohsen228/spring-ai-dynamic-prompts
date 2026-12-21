# Spring AI Dynamic Prompts

A Spring Boot and Spring AI application that exposes a REST API for generating dynamic AI responses using the fluent `ChatClient` API and OpenAI-compatible providers (configured with Groq).

## Tech Stack
- **Java 21**
- **Spring Boot 4.2.1**
- **Spring AI 2.1.1** (`spring-ai-starter-model-openai`)
- **Groq API** (OpenAI-compatible endpoint)

## Prerequisites
- Java 21+
- Maven (or use the included `./mvnw` wrapper)
- A [Groq API key](https://console.groq.com/) (or any OpenAI-compatible API key)

## Configuration

1. Set your API key as an environment variable:
   ```bash
   # Linux / macOS
   export GROQ_API_KEY="your_api_key_here"

   # Windows (PowerShell)
   $env:GROQ_API_KEY="your_api_key_here"
   ```

2. `src/main/resources/application.properties` is already configured to read it:
   ```properties
   spring.application.name=spring-ai-app
   spring.ai.openai.base-url=[https://api.groq.com/openai/v1](https://api.groq.com/openai/v1)
   spring.ai.openai.api-key=${GROQ_API_KEY}
   spring.ai.openai.chat.model=openai/gpt-oss-120b
   ```

## Running the App

```bash
./mvnw spring-boot:run
```

The application will start on `http://localhost:8080`.

## Usage

Send a `POST` request to your endpoint in `AIController` with your prompt:

```bash
curl -X POST http://localhost:8080/<your-endpoint> \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Explain Spring AI in one sentence."}'
```
