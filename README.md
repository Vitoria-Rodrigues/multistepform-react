# Multi-Step Form React (`@vitoria-rodrigues/multistepform-react`)

A modular multi-step product evaluation form built with React 19 and Vite 7.

---

## 1. Technology Stack

- **Runtime and Bundler**: Vite 7
- **UI Library**: React 19
- **Icons**: React Icons 5
- **Code Quality**: ESLint 10
- **Styling**: Plain CSS
- **Package Management**: pnpm 10 with `catalogMode: strict`

---

## 2. Architecture Overview

The application implements a multi-step wizard pattern orchestrated by a dedicated custom React hook. State is lifted to the top-level application container to ensure input values persist across step transitions.

```mermaid
flowchart TD
  subgraph StateManagement["State and Hook Layer"]
    App["App (Form State and Navigation)"]
    UseForm["useForm Hook (Step Controller)"]
  end

  subgraph PresentationLayer["Presentation Layer"]
    Steps["Steps (Progress Indicator)"]
    UserForm["UserForm (Step 0: Identity)"]
    ReviewForm["ReviewForm (Step 1: Evaluation)"]
    Thanks["Thanks (Step 2: Confirmation)"]
  end

  App -->|"supplies step components"| UseForm
  UseForm -->|"currentStep"| Steps
  UseForm -->|"currentComponent"| App
  App -->|"renders active step"| UserForm
  App -->|"renders active step"| ReviewForm
  App -->|"renders active step"| Thanks
```

### Project Structure

```text
multistepform-react/
├── .agents/
│   └── plugins.json            # Antigravity plugin registry (@vitoria-rodrigues/agent-mesh)
├── src/
│   ├── components/
│   │   ├── ReviewForm.css
│   │   ├── ReviewForm.jsx      # Step 2: satisfaction rating and feedback
│   │   ├── Steps.css
│   │   ├── Steps.jsx           # Wizard progress indicator
│   │   ├── Thanks.css
│   │   ├── Thanks.jsx          # Step 3: summary prior to submission
│   │   └── UserForm.jsx        # Step 1: customer identification inputs
│   ├── hooks/
│   │   └── useForm.jsx         # Custom step navigation hook
│   ├── App.css
│   ├── App.jsx                 # Root state and wizard controls
│   ├── index.css
│   └── main.jsx
├── AGENTS.md                   # Sovereign root context router (Layer 1)
├── eslint.config.js            # ESLint flat configuration
├── index.html                  # HTML entry document
├── package.json                # Scoped manifest (@vitoria-rodrigues/multistepform-react)
├── pnpm-lock.yaml              # Deterministic pnpm lockfile
├── pnpm-workspace.yaml         # Centralized pnpm dependency catalogs
├── README.md                   # Primary developer documentation
└── vite.config.js              # Vite bundler configuration
```

---

## 3. Getting Started

### Prerequisites

- Node.js 20 or higher
- pnpm 10 or higher

### Installation & Local Development

1. Clone the repository and navigate to the project directory:

```bash
git clone https://github.com/Vitoria-Rodrigues/multistepform-react.git
cd multistepform-react
```

2. Install dependencies:

```bash
pnpm install
```

3. Start the Vite development server:

```bash
pnpm dev
```

Open your browser at the local URL displayed in the terminal (typically `http://localhost:5173`).

---

## 4. Key Scripts

| Command | Description |
| :--- | :--- |
| `pnpm dev` | Starts the local development server with Hot Module Replacement (HMR). |
| `pnpm build` | Compiles and bundles production assets into the `dist/` directory. |
| `pnpm preview` | Serves the production build locally for validation. |
| `pnpm lint` | Executes ESLint across project source files to verify syntax and code style. |

---

## 5. AI Agent Mesh Integration

This repository consumes organizational AI agent skills, rules, and MCP configurations via `@vitoria-rodrigues/agent-mesh` declared in `catalog:plugins-stack` ([pnpm-workspace.yaml](./pnpm-workspace.yaml)) and mounted through [.agents/plugins.json](./.agents/plugins.json).

---

## 6. Governance Standards

1. **Conventional Commits**: All commits must follow `<type>(<scope>): <description>` (v1.0.0).
2. **Cryptographic Signing**: Sign commits with SSH (`git commit -S -m "..."`) when a signing key is configured.
3. **Zero-Emoji Invariant**: Emojis are strictly prohibited in code, documentation, and commit messages.
4. **Language Policy**: Technical documentation, code, and commit messages are written strictly in en-US.
