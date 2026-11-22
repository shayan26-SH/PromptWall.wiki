<html>
<body>
<!--StartFragment--><h1><span>Running PromptWall Locally</span></h1><p><span>This guide explains how to start the </span><strong><span>Python Security Service</span></strong><span> and </span><strong><span>Java Proxy</span></strong><span> locally for development and testing.</span></p><h2><span>Prerequisites</span></h2><p><span>Ensure the following are installed:</span></p><ul><li><p><span>Python 3.x and pip</span></p></li><li><p><span>Java Development Kit (JDK)</span></p></li><li><p><span>Git</span></p></li><li><p><span>PowerShell (Windows)</span></p></li></ul><h2><span>1. Start the Python Security Service</span></h2><p><span>Open a terminal in the root directory of the project.</span></p><p><strong><span>Step 1 — Navigate to the Python service</span></strong></p><pre><code><span>cd security-service</span></code></pre><p><strong><span>Step 2 — Install dependencies</span></strong></p><pre><code><span>pip install -r requirements.txt</span></code></pre><p><strong><span>Step 3 — Start the FastAPI server</span></strong></p><pre><code><span>uvicorn app:app --reload --port 8000</span></code></pre><p><span>The Python Security Service will be available at:</span></p><p><a href="http://localhost:8000"><strong><span>http://localhost:8000</span></strong></a></p><p><span>API documentation: </span><a href="http://localhost:8000/docs"><span>http://localhost:8000/docs</span></a></p><h2><span>2. Start the Java Proxy</span></h2><p><span>Open a </span><strong><span>second terminal</span></strong><span> in the root directory of the project.</span></p><p><strong><span>Step 1 — Navigate to the Java directory</span></strong></p><pre><code><span>cd promptwall-java</span></code></pre><p><strong><span>Step 2 — Run the Java application</span></strong></p><pre><code><span>.\run.ps1</span></code></pre><p><span>The Java Proxy will be available at:</span></p><p><a href="http://localhost:8080"><strong><span>http://localhost:8080</span></strong></a></p><p><span>The PowerShell script automatically compiles the Java source files and starts the proxy server.</span></p><h2><span>3. Service Overview</span></h2>
Component | Technology | Port | Purpose
-- | -- | -- | --
Security Service | Python / FastAPI | 8000 | Prompt inspection and sensitive-data redaction
Proxy Server | Java | 8080 | Processes client requests and communicates with the security service

<h2><span>4. Important Notes</span></h2><ul><li><p><strong><span>Start Python first</span></strong><span>, followed by Java.</span></p></li><li><p><span>Keep both terminals running while using PromptWall.</span></p></li><li><p><span>Use </span><code><span>Ctrl + C</span></code><span> in each terminal to stop the services.</span></p></li><li><p><span>Run each command from the appropriate project directory.</span></p></li></ul><div><hr></div><p><strong><span>PromptWall</span></strong><span> | Zero-Trust AI Security &amp; Data Loss Prevention</span></p><p><a href="https://github.com/shayan26-SH/PromptWall"><span>GitHub Repository</span></a></p><!--EndFragment-->
</body>
</html># Running PromptWall Locally

This guide explains how to start the **Python Security Service** and **Java Proxy** locally for development and testing.

## Prerequisites

Ensure the following are installed:

- Python 3.x and pip
- Java Development Kit (JDK)
- Git
- PowerShell (Windows)

## 1. Start the Python Security Service

Open a terminal in the root directory of the project.

**Step 1 — Navigate to the Python service**

```powershell
cd security-service
```

**Step 2 — Install dependencies**

```powershell
pip install -r requirements.txt
```

**Step 3 — Start the FastAPI server**

```powershell
uvicorn app:app --reload --port 8000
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