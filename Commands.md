# Running PromptWall Locally

Run the **Python Security Service** and **Java Proxy** in separate terminals for local development.

## Prerequisites

- Python 3 and `pip`
- Java Development Kit (JDK), with `java` and `javac` on your PATH
- PowerShell (for the Java startup script)

> Run the commands below from the repository root, using a **new terminal for each service**.

## 1. Start the Python Security Service

In **Terminal 1**:

```powershell
cd security-service
pip install -r requirements.txt
uvicorn app:app --reload --port 8000
```

- **Service URL:** http://localhost:8000
- **API documentation:** http://localhost:8000/docs

Keep this terminal running.

## 2. Start the Java Proxy

In **Terminal 2**, starting from the repository root:

```powershell
cd promptwall-java
.\run.ps1
```

- **Proxy URL:** http://localhost:8080

The `run.ps1` script compiles the Java source files and launches the proxy.

## Service Overview

| Component | Technology | Port | Purpose |
| --- | --- | --- | --- |
| Security Service | Python / FastAPI | `8000` | Prompt inspection and sensitive-data redaction |
| Proxy | Java | `8080` | Handles client requests and communicates with the security service |

## Notes

- **Start Python before Java**, so the security service is ready when the proxy needs it.
- Keep both terminals open while using PromptWall.
- Press **Ctrl+C** in each terminal to stop the services.
- Configure `promptwall-java/.env` if you need to set the upstream LLM endpoint or API credentials. See `promptwall-java/.env.example` for available settings.

---

[Back to PromptWall repository](https://github.com/shayan26-SH/PromptWall)
