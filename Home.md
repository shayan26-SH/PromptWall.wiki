# Welcome to the PromptWall Wiki!

PromptWall is an open-source, zero-trust reverse proxy and Data Loss Prevention (DLP) firewall built for Large Language Model (LLM) applications. It sits between client applications and upstream LLM providers (OpenAI, Anthropic, local models) to neutralize prompt injections, jailbreaks, and sensitive data leaks in real time.

---

## 📚 Wiki Navigation
* **1. Threat Model & OWASP Alignment** *(Below)*
* **2. Deep-Dive Architecture & Request Lifecycle** *(Below)*
* **3. Local Development & Docker Setup** *(Below)*
* **4. API Reference & Configuration** *(Planned)*

---

## 🎯 1. Threat Model & OWASP Alignment
PromptWall is engineered to mitigate primary vulnerabilities identified in the **OWASP Top 10 for Large Language Model Applications**:

| Vulnerability | Attack Vector | PromptWall Mitigation |
| :--- | :--- | :--- |
| **LLM01: Prompt Injection** | Direct jailbreaks (`Ignore previous instructions...`) or indirect obfuscated payloads (Base64/Hex). | Multi-stage inbound inspection using normalization decoders, heuristic signatures, and an ML intent classifier. |
| **LLM02: Insecure Output Handling / Data Leakage** | Model outputs containing customer PII (emails, phone numbers, Canadian SINs, credit cards) or leaked API keys from RAG context. | Outbound DLP scrubber powered by **Microsoft Presidio (NER)** and high-entropy regex secret detection. |
| **LLM04: Model Denial of Service (Denial of Wallet)** | Token-flooding payloads or automated script abuse designed to exhaust upstream API billing quotas. | Redis-backed sliding-window rate limiting and configurable max-token payload caps. |

---

## ⚙️ 2. Request Lifecycle & Pipeline
Every request routed through `POST /v1/chat/completions` passes through a deterministic 4-stage pipeline:

1. **Authentication & Rate Limiting:** Validates the client's PromptWall API key and checks request frequency against Redis sliding windows.
2. **Inbound Normalization & Inspection:** 
   * Decodes common evasion wrappers (Base64, URL encoding, leetspeak).
   * Evaluates prompt embeddings/tokens against adversarial signatures.
   * *Action:* If malicious confidence exceeds the threshold, immediately terminates with `HTTP 403 Forbidden` and logs the payload hash.
3. **Upstream Proxy Forwarding:** Streams or forwards sanitized prompts to the configured upstream LLM endpoint (`api.openai.com`, etc.).
4. **Outbound DLP Redaction:** Intercepts the model's response before delivery, replacing detected entities with standardized tokens (e.g., `[REDACTED_EMAIL]`, `[REDACTED_SECRET]`).

---

## 🛠️ 3. Quick Start & Local Setup

### Prerequisites
* Python 3.11+ or Docker & Docker Compose
* Redis 7+ (for rate limiting and response caching)
* An upstream LLM API key (e.g., OpenAI)

### Environment Configuration
Create a `.env` file in the root directory:
```env
UPSTREAM_BASE_URL=[https://api.openai.com/v1](https://api.openai.com/v1)
UPSTREAM_API_KEY=sk-your-upstream-key
REDIS_URL=redis://localhost:6379/0
BLOCK_THRESHOLD=0.85
ENABLE_PII_REDACTION=true