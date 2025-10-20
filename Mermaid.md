flowchart TD

%% ====== CLI Entry Point ======
A[🦁 CLI Entry Point<br/>bin/cli.js] --> B{🧭 User Command}

B -->|leo init| C[⚙️ Initialize Project]
B -->|leo issue| D[📝 Create Issue]
B -->|leo labels| E[🏷️ Manage Labels]
B -->|leo ai| F[🤖 Manage AI Assistants]
B -->|leo config| G[⚡ Manage Configuration]
B -->|leo vscode| H[🎨 Setup VS Code Integration]

%% ====== INIT WORKFLOW ======
C --> I{Select AI Assistants}
I -->|Copilot| I1[GitHub Copilot<br/>.github/copilot-instructions.md]
I -->|Cursor| I2[Claude Cursor<br/>.cursorrules]
I -->|Cline| I3[Autonomous Cline<br/>.clinerules]
I -->|Codeium| I4[Codeium<br/>.codeium/instructions.md]

C --> J[📋 GitHub Project Setup]
J -->|Use Existing| J1[Link to Project]
J -->|Create New| J2[New Project Created]
J -->|Skip| J3[Continue without Project]

%% ====== SPEC-FIRST DECISION FLOW ======
D --> K{🤔 Copilot Analyzes Complexity}
K -->|Simple Task| L[Create GitHub Issue → Todo]
K -->|Complex Feature| M[Create Spec File<br/>docs/specs/...]
M --> N{User Reviews Spec}
N -->|Approve| O[Break into Multiple Issues]
N -->|Request Changes| M

%% ====== AUTO-WORKFLOW ======
O --> P{auto-resolve Enabled?}
L --> P

P -->|True| Q[Auto Start Work<br/>Todo → In Progress]
P -->|False| R[Wait for Review Approval]
R --> S{User Approves?}
S -->|Yes| Q
S -->|Needs Update| L

Q --> T[💻 Implementation]
T --> U[🔀 Pull Request]
U --> V[✅ Merge PR]
V --> W[🟢 Status: Done<br/>Issue Auto-Closed]

%% ====== GITHUB INTEGRATION ======
subgraph "🌍 GitHub Integration"
GHCLI[GitHub CLI (gh)]
GHAPI[GitHub API]
GHPROJ[GitHub Projects v2]
end

L & O & V --> GHCLI
GHCLI --> GHAPI --> GHPROJ

%% ====== CONFIGURATION SYSTEM ======
subgraph "⚙️ Configuration System"
CFG[leo config<br/>Manager]
CFGLOCAL[.leorc.json<br/>Project Config]
CFGGLOBAL[~/.leorc.json<br/>Global Config]
CFG --> CFGLOCAL
CFG --> CFGGLOBAL
end

CFG --> P
CFG --> C
CFG --> H

%% ====== VISUAL STYLES ======
style A fill:#4CAF50,stroke:#2E7D32,stroke-width:2px,color:#fff
style B fill:#9C27B0,stroke:#4A148C,stroke-width:2px,color:#fff
style C fill:#FF9800,stroke:#E65100,stroke-width:2px,color:#fff
style D fill:#FF6B6B,stroke:#C92A2A,stroke-width:2px,color:#fff
style E fill:#009688,stroke:#004D40,stroke-width:2px,color:#fff
style F fill:#2196F3,stroke:#0D47A1,stroke-width:2px,color:#fff
style G fill:#9C27B0,stroke:#4A148C,stroke-width:2px,color:#fff
style H fill:#FFC107,stroke:#F57F17,stroke-width:2px,color:#000
style M fill:#FF9800,stroke:#E65100,stroke-width:2px,color:#fff
style L fill:#FF6B6B,stroke:#C92A2A,stroke-width:2px,color:#fff
style P fill:#2196F3,stroke:#0D47A1,stroke-width:2px,color:#fff
style Q fill:#4CAF50,stroke:#2E7D32,stroke-width:2px,color:#fff
style V fill:#4CAF50,stroke:#2E7D32,stroke-width:2px,color:#fff
style CFG fill:#9C27B0,stroke:#4A148C,stroke-width:2px,color:#fff
style GHPROJ fill:#333,stroke:#000,stroke-width:1.5px,color:#fff
