
```

The Python Security Service will be available at:

**http://localhost:8000/**

API documentation: http://localhost:8000/docs

## 2. Start the Java Proxy

Open a **second terminal** in the root directory of the project.

**Step 1 — Navigate to the Java directory**

```powershell
cd promptwall-java
```

**Step 2 — Run the Java application**

```powershell
.\run.ps1
```

The Java Proxy will be available at:

**http://localhost:8080/**

The PowerShell script automatically compiles the Java source files and starts the proxy server.

## 3. Service Overview

| Component | Technology | Port | Purpose |
|---|---|---|---|
| Security Service | Python / FastAPI | 8000 | Prompt inspection and sensitive-data redaction |
| Proxy Server | Java | 8080 | Processes client requests and communicates with the security service |

## 4. Important Notes

- **Start Python first**, followed by Java.
- Keep both terminals running while using PromptWall.
- Use `Ctrl + C` in each terminal to stop the services.
- Run each command from the appropriate project directory.

---

**PromptWall** | Zero-Trust AI Security & Data Loss Prevention

[[GitHub Repository](https://github.com/shayan26-SH/PromptWall)](https://github.com/shayan26-SH/PromptWall)