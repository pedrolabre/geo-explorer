[🇧🇷 Português](./README.md) • 🇺🇸 English

# 🚀 Geo-Explorer

> **Interactive platform for exploring learning tracks, hands-on coding challenges, and digital certification.**  
> Project developed for the **IBM Bob: Enterprise-Grade AI for Developers and Tech Leaders** training challenge (DIO 2026).

---

## 📌 Table of Contents
- [1. What is Geo-Explorer](#1-what-is-geo-explorer)
- [Out of Scope](#out-of-scope)
- [2. Architecture and Technologies](#2-architecture-and-technologies)
- [3. Installation and Prerequisites](#3-installation-and-prerequisites)
- [4. How to Use the Commands](#4-how-to-use-the-commands)
- [5. MCP Server (Model Context Protocol)](#5-mcp-server-model-context-protocol)
- [6. Running Automated Tests](#6-running-automated-tests)
- [7. Implemented Improvements and Highlights](#7-implemented-improvements-and-highlights)
- [8. What I Learned During the Challenge](#8-what-i-learned-during-the-challenge)
- [9. Governance and Rules with IBM Bob](#9-governance-and-rules-with-ibm-bob)

---

## 1. What is Geo-Explorer

**Geo-Explorer** is a complete solution designed to transform how developers browse and consolidate their technical knowledge. The platform enables you to:
- **Browse Study Tracks**: Access full syllabi with workload hours, topics, and learning objectives.
- **Generate Hands-On Coding Challenges**: Receive challenges calibrated by seniority level (*Iniciante* / Beginner, *Intermediário* / Intermediate, *Avançado* / Advanced), including acceptance criteria and technical guidance.
- **Issue Verifiable Certificates**: Generate certificates with a unique alphanumeric code and cryptographic digital signature (SHA-256 hash), exported both in terminal format (ASCII) and as a responsive web page (HTML).
- **Validate Authenticity**: An audit system that verifies whether a certificate was issued by the platform and whether the original data suffered any tampering.
- **AI Agent Integration via MCP**: A native server based on the *Model Context Protocol* standard so agents like **IBM Bob** can query tracks, generate challenges, and issue certificates directly in natural language conversations.

---

## Out of Scope

- **HTTP/web server, REST API, or remote database** — runs locally via CLI (`src/cli.py`) and an MCP server over `stdio` transport (`src/mcp/server.py`), persisting data only in local JSON files (`data/trilhas.json` and `data/certificados_emitidos.json`).
- **Automated execution or grading of submitted code** — `ChallengeService` (`src/services/challenge_service.py`) draws static challenges from `data/trilhas.json`; there is no execution sandbox or automatic submission grading (only the `avaliar_codigo_desafio` MCP prompt for agent review).
- **Verification of actual track completion before issuing certificates** — `CertificateService.emitir_certificado` (`src/services/certificate_service.py`) and `cmd_certificado` (`src/cli.py`) generate certificates directly from name and track without requiring approved submissions or user accounts.
- **Creating or editing tracks and challenges via CLI/MCP** — `TrackService` (`src/services/track_service.py`) only reads `data/trilhas.json`; there are no CLI commands or MCP tools to create, update, or delete tracks and challenges.
- **Direct PDF export or email delivery** — `CertificateService.emitir_certificado` renders exclusively `.txt` and `.html` files in `certificates/generated/` via Jinja2 (`templates/`), with no native PDF generator or SMTP integration.

---

## 2. Architecture and Technologies

The project adopts a decoupled **Layered Architecture**:

```mermaid
flowchart TD
    A["Interactive CLI / Rich (src/cli.py)"] --> C["TrackService (track_service.py)"]
    A --> D["ChallengeService (challenge_service.py)"]
    A --> E["CertificateService (certificate_service.py)"]
    B["MCP Server stdio (src/mcp/server.py)"] --> C
    B --> D
    B --> E
    D --> C
    E --> C
    C --> F["Pydantic Models (src/models/)"]
    C --> G["Tracks Database (data/trilhas.json)"]
    E --> H["Jinja2 Templates (templates/)"]
    E --> I["Records and Output (data/ and certificates/generated/)"]
```

```mermaid
sequenceDiagram
    participant U as User or MCP Agent
    participant IF as CLI or MCP Server
    participant CS as CertificateService
    participant TS as TrackService
    participant FS as Local Files
    U->>IF: Requests certificate issuance
    IF->>CS: emitir_certificado(aluno_nome, tecnologia)
    CS->>TS: obter_por_identificador(tecnologia)
    TS-->>CS: Trilha (id, nome, carga_horaria_horas)
    CS->>CS: generates code and SHA-256 hash
    CS->>FS: writes TXT, HTML, and certificados_emitidos.json
    CS-->>IF: Issued certificate
    U->>IF: Requests validation by code or hash
    IF->>CS: validar_certificado(codigo_ou_hash)
    CS->>FS: reads certificados_emitidos.json
    CS->>CS: recalculates SHA-256 and checks integrity
    CS-->>IF: ValidacaoCertificado (valido, mensagem)
```

```text
├── .bob/                      # Guardrails and governance rules for IBM Bob
│   └── rules.md
├── .bobignore                # Files ignored by the Bob indexer
├── .gitignore                # Exclusion patterns for transient files
├── AGENTS.md                 # Persistent repository context for AI agents
├── README.md                 # Official portfolio documentation (Portuguese)
├── README.en.md              # Official portfolio documentation (English)
├── bob_mcp_settings.json     # Ready-to-use MCP server connection config for Bob
├── pyproject.toml            # Project metadata and entry scripts
├── requirements.txt          # Python dependencies
├── data/
│   ├── trilhas.json          # Structured database with tracks, modules, and challenges
│   └── certificados_emitidos.json # Persistent registry for auditing and validation (generated on first run)
├── src/
│   ├── cli.py                # Command-line interface (direct commands and interactive menu)
│   ├── models/               # Data models and validations (Pydantic)
│   │   ├── track.py
│   │   ├── challenge.py
│   │   └── certificate.py
│   ├── services/             # Business logic and domain rules
│   │   ├── track_service.py
│   │   ├── challenge_service.py
│   │   └── certificate_service.py
│   └── mcp/                  # Model Context Protocol server (stdio)
│       └── server.py
├── templates/
│   ├── certificate_template.html # Responsive visual template with modern CSS
│   └── certificate_template.txt  # Styled template for terminal
├── tests/                    # Automated test suite with pytest
│   ├── test_tracks.py
│   ├── test_challenges.py
│   ├── test_certificates.py
│   └── test_mcp_server.py
└── docs/
    ├── arquitetura.md        # Technical design document
    └── mcp_setup.md          # Step-by-step MCP Server integration guide
```

### Technologies Used:
- **Python 3.12+ / 3.14**: Static typing and core engine.
- **Pydantic**: Schema validation and structured serialization.
- **Rich**: Visual rendering of tables, panels, and interactive menus in the terminal.
- **Jinja2**: Certificate template rendering engine (TXT and HTML).
- **Official MCP SDK (Model Context Protocol)**: Exposes tools, resources, and prompts.
- **Pytest**: Full unit and integration test suite.

---

## 3. Installation and Prerequisites

1. **Clone the repository:**
   ```bash
   git clone https://github.com/pedrolabre/geo-explorer.git
   cd geo-explorer
   ```

2. **Create and activate a virtual environment (recommended):**
   ```bash
   python -m venv .venv
   # On Windows:
   .venv\Scripts\activate
   # On Linux/macOS:
   source .venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   python -m pip install -r requirements.txt
   ```

---

## 4. How to Use the Commands

The application can be used in two ways: through a **Guided Interactive Menu** or via **Direct Terminal Commands**.

### 4.1 Interactive Menu
To open the interactive menu with guided navigation, simply run without arguments:
```bash
python -m src.cli
```

### 4.2 Direct Commands

- **List all available technologies:**
  ```bash
  python -m src.cli listar
  ```

- **Query a track's study plan:**
  ```bash
  python -m src.cli trilha ibm-bob
  python -m src.cli trilha python
  python -m src.cli trilha typescript
  ```

- **Generate a hands-on coding challenge:**
  ```bash
  # Syntax: python -m src.cli desafio <technology> <level>
  python -m src.cli desafio ibm-bob iniciante
  python -m src.cli desafio python intermediario
  python -m src.cli desafio devops avancado
  ```

- **Issue a completion certificate:**
  ```bash
  # Syntax: python -m src.cli certificado "<Student Name>" <technology>
  python -m src.cli certificado "Pedro Dev" ibm-bob
  ```
  *The certificate is rendered in the terminal and automatically saved in `.txt` and `.html` formats inside `certificates/generated/`.*

- **Validate a certificate's authenticity:**
  ```bash
  # Syntax: python -m src.cli verificar <code_or_hash>
  python -m src.cli verificar GEO-BOB-2026-FE7217CB
  ```

---

## 5. MCP Server (Model Context Protocol)

The project implements the official **Model Context Protocol (MCP)** specification over `stdio` transport, allowing AI agents to consume its capabilities seamlessly.

### Resources Exposed by MCP:
- **Tools**:
  - `consultar_trilha`: Returns modules, topics, and the detailed syllabus of a technology.
  - `gerar_desafio`: Provides prompts, acceptance criteria, and hints by seniority level.
  - `gerar_certificado`: Issues new certificates and persists the digital audit log.
  - `validar_certificado`: Verifies authenticity and detects tampering.
  - `listar_tecnologias`: Provides the consolidated catalog listing.
- **Resources**:
  - `geoexplorer://trilhas`: Full catalog in JSON.
  - `geoexplorer://catalogo`: Lightweight technology summary.
- **Prompts**:
  - `mentoria_estudo`: Template for IBM Bob to guide learning schedules.
  - `avaliar_codigo_desafio`: Template for IBM Bob to review solutions submitted by students.

### How to Connect to IBM Bob
The `bob_mcp_settings.json` file at the project root is ready to use:
```json
{
  "mcpServers": {
    "geo-explorer": {
      "command": "python",
      "args": [
        "-m",
        "src.mcp.server"
      ],
      "env": {
        "PYTHONUNBUFFERED": "1"
      }
    }
  }
}
```
For more details, see [docs/mcp_setup.md](docs/mcp_setup.md).

---

## 6. Running Automated Tests

The project includes unit and integration tests covering 100% of the services and the MCP server.

To run all tests:
```bash
python -m pytest -v
```

Expected sample output:
```text
tests/test_certificates.py::test_emitir_certificado_sucesso PASSED       [  4%]
tests/test_certificates.py::test_validar_certificado_existente PASSED    [  8%]
tests/test_certificates.py::test_validar_certificado_inexistente PASSED  [ 12%]
...
tests/test_mcp_server.py::test_mcp_tool_consultar_trilha PASSED          [ 50%]
tests/test_mcp_server.py::test_mcp_resources PASSED                      [ 70%]
tests/test_mcp_server.py::test_mcp_prompts PASSED                        [ 75%]
...
tests/test_tracks.py::test_buscar_por_termo_multiplos PASSED             [100%]
============================= 24 passed in 10.49s =============================
```

---

## 7. Implemented Improvements and Highlights

Going beyond the basic scope of the challenge, the following improvements were added:
1. **Exclusive "IBM Bob & Agentic AI" Track**: Structured knowledge base covering Bob personas, context window, Bobcoins, guardrails, and MCP.
2. **Dual Certificate Rendering**: Emission of a styled plain-text version (for terminals and logs) and a responsive HTML page with a dark theme and print/PDF-optimized layout.
3. **Cryptographic Audit Mechanism (SHA-256)**: Each certificate carries a signature computed from its immutable attributes, preventing forgery.
4. **Integrity Validator with History**: `verificar` command that recomputes the hash and confirms the legitimate existence of the certificate.
5. **Full MCP 2.x Protocol Implementation**: Native support for `tools`, `resources`, and `prompts`, ready for direct integration in the IBM Bob IDE.
6. **Enhanced Terminal Interface**: Uses the `rich` library with tables, colors, and panels, including a safe encoding fallback for Windows and Linux environments.

---

## 8. What I Learned During the Challenge

- **The Orchestrator Developer Paradox**: Experienced firsthand the shift from merely typing code to orchestrating AI agents—defining contracts, reviewing plans, and keeping a human in control (*Human-in-the-loop*).
- **Importance of Persistent Context (`AGENTS.md`)**: Clearly structuring project conventions and architecture reduces the risk of *context poisoning* and ensures agents generate code consistent with team standards.
- **The Power of the Model Context Protocol (MCP)**: Understood why MCP is called the "USB of AI." Exposing a local tool over `stdio` and letting a language model execute real actions with typed parameters standardizes tool integration across the development lifecycle.
- **Governance and Guardrails**: Configuring approval policies (`autoApprove: false`) and protecting indexing files (`.bobignore`) are fundamental for security in enterprise environments.

---

## 9. Governance and Rules with IBM Bob

- Active rules and guardrails: check [`.bob/rules.md`](.bob/rules.md).
- Repository context map and conventions: check [`AGENTS.md`](AGENTS.md).
- Detailed architecture: check [`docs/arquitetura.md`](docs/arquitetura.md).
- MCP integration step-by-step: check [`docs/mcp_setup.md`](docs/mcp_setup.md).

---

## 📄 License
Distributed under the MIT license. Feel free to use, study, and evolve the solution!
