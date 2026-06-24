# 🔧 Middleware in LangChain Agents

This notebook covers Middleware — a powerful way to control, monitor, and transform agent behavior without changing core agent logic.

## What is Middleware?

Middleware sits **between** the agent's input and output, intercepting the flow to add extra behavior:

```
User Input
    ↓
[ Middleware Layer ]  ← logging, rate limits, guardrails
    ↓
Agent / LLM
    ↓
[ Middleware Layer ]  ← summarization, output formatting
    ↓
Final Response
```

## What Middleware is Useful For

| Use Case | Example |
|----------|---------|
| **Tracking** | Logging, analytics, debugging agent behavior |
| **Transforming** | Modifying prompts, tool selection, output format |
| **Reliability** | Adding retries, fallbacks, early termination |
| **Safety** | Rate limits, guardrails, PII detection |

## What's Covered

### 1. Environment Setup
- Creating `.env` file programmatically
- Loading API keys securely with `python-dotenv`

### 2. Custom Tools
- `@tool` decorator for weather and calculator tools
- Tools passed to the agent for real-world task execution

### 3. SummarizationMiddleware
- Automatically summarizes conversation when message count exceeds a threshold
- `trigger=("messages", 10)` — summarize after 10 messages
- `keep=("messages", 4)` — keep last 4 messages after summarization
- Prevents context window overflow in long conversations

### 4. Agent with Middleware
- `create_agent()` with `checkpointer` and `middleware`
- `InMemorySaver` for session memory
- `thread_id` for tracking unique user sessions

### 5. Testing the Agent
- Passing `SystemMessage` + `HumanMessage` as input
- Getting response from middleware-wrapped agent

## The Summarization Flow

```
Messages: [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]  ← trigger fires!
            ↓
Middleware summarizes messages 1-6
            ↓
Messages: [summary, 7, 8, 9, 10]  ← only 4 kept + summary
            ↓
Agent continues with compressed context
```

## Setup

1. Clone the repo
   ```
   git clone https://github.com/HaiderKhan6475/middlewares.git
   cd middlewares
   ```

2. Create and activate virtual environment
   ```
   python -m venv venv
   venv\Scripts\activate
   ```

3. Install dependencies
   ```
   pip install langchain langchain-groq langgraph python-dotenv
   ```

4. Add your API keys
   ```
   cp .env.example .env
   ```
   Open `.env` and add your real Groq API key.

5. Open the notebook
   ```
   jupyter notebook middleware.ipynb
   ```

## Key Concepts

| Concept | Description |
|---------|-------------|
| `SummarizationMiddleware` | Auto-summarizes long conversations |
| `InMemorySaver` | Keeps conversation memory in RAM |
| `thread_id` | Unique ID to track each user session |
| `create_agent()` | Creates agent with middleware attached |

## Model Used

- **Groq** — `llama-3.3-70b-versatile`