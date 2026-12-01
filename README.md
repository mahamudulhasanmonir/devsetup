# 🛠️ DevSetup

**Pick your OS, select only the tools you need, and generate a ready-to-run `dev-setup.md` script any AI coding agent (or developer) can execute — no bloat, exact installs only.**

Built for **beginner**, **mid-level**, and **senior / platform** engineers across **Ubuntu / Debian**, **macOS**, and **Windows 10/11**.

---

## ✨ Features

- **Cross-Platform Target OS Support:** Auto-detects your OS in the browser and generates tailored commands for:
  - 🐧 **Ubuntu / Debian** (`apt-get`, `.deb`, and official install scripts)
  - 🍎 **macOS** (Homebrew & casks)
  - 🪟 **Windows 10/11** (`winget` & PowerShell)
- **89 Tools Across 12 Categories:** Curated coverage for Beginner (`22`), Mid-Level (`41`), and Senior (`26`) engineering workflows.
- **5 One-Click Quick Stack Presets:** Load a complete starter stack in one click and customize individual tools afterward.
- **Search & Experience-Level Filtering:** Filter instantly by keyword, tag, or level (`All Levels`, `Beginner`, `Mid-Level`, `Senior`).
- **AI-Agent-Ready Markdown Output:** Generates `dev-setup.md` with:
  - Clear execution rules for AI agents
  - Ordered install blocks per category
  - Post-install verification commands (`--version` / status checks)
  - One-click **Copy** and **Download (`dev-setup.md`)**

---

## 🚀 Quick Stack Presets

| Preset | Focus | Tools Included |
| --- | --- | --- |
| 🌱 **Beginner Web & Coding** | Core essentials to start coding fast | 9 tools |
| 🚀 **Mid-Level Full-Stack** | Modern web, databases, containers & APIs | 18 tools |
| ⚡ **Senior / DevOps & Cloud** | Kubernetes, IaC, security & terminal power-tools | 20 tools |
| 🤖 **AI & Python Engineer** | Local LLMs, coding agents & fast Python tooling | 12 tools |
| 🐘 **PHP, Laravel & WordPress** | Complete PHP, Composer, Laravel & WP stack | 11 tools |

---

## 🧰 Software Catalog (12 Categories · 89 Tools)

| Category | Tools | Examples |
| --- | --- | --- |
| 🔧 Core Tools & Terminal Productivity | 10 | Homebrew, Git, GitHub CLI (`gh`), Build Essentials, Zsh + Oh My Zsh, Starship, `ripgrep` + `fzf` + `bat`, LazyGit, tmux, direnv |
| ✍️ Editors & IDEs | 6 | VS Code, Cursor, Zed, Sublime Text 4, JetBrains Toolbox, Neovim |
| ⚡ JavaScript / TypeScript & Frontend | 9 | NVM + Node.js LTS, fnm, pnpm, Bun, Yarn, Deno, TypeScript, Turborepo CLI, Vercel CLI |
| 🦀 Languages, Runtimes & SDKs | 9 | Python 3, `uv`, Go, Rust + Cargo, Java 21 LTS, .NET 8 LTS, Flutter SDK, CMake, `mise` |
| 🐘 PHP, Laravel & WordPress | 7 | PHP 8.3 + extensions, Composer, WP-CLI, Laravel Installer CLI, LocalWP, MariaDB, Nginx |
| 🗄️ Databases, Caches & GUI Clients | 7 | SQLite 3 CLI, PostgreSQL + `psql`, Redis, MongoDB Shell (`mongosh`), MongoDB Compass, Beekeeper Studio, DBeaver |
| 🔌 API Testing & HTTP Clients | 5 | Postman, Bruno, Insomnia, HTTPie CLI, `grpcurl` |
| 🐳 Containers & Kubernetes | 8 | Docker Engine + CLI, Docker Compose, Podman, LazyDocker, `kubectl`, Helm, `k9s`, `kind` |
| ☁️ Cloud, IaC & Platform Engineering | 7 | AWS CLI v2, Google Cloud CLI, Azure CLI, Terraform, OpenTofu, Pulumi, Ansible |
| 🤖 AI Coding & Local LLMs | 5 | Ollama, Gemini CLI, Claude Code, OpenAI Codex CLI, Aider |
| 🛠️ Networking, Security & Testing Utilities | 10 | ngrok, Cloudflared, mkcert, Stripe CLI, Tailscale, Grafana k6, `act`, Trivy, Gitleaks, SOPS |
| 🧩 VS Code Extension Packs | 6 | Frontend & Tailwind, Python & Data/AI, PHP & WordPress, Go & Rust, Docker & Git, Remote & Senior Workflow |

---

## 🧱 Tech Stack

- **Framework:** Next.js 15 (`15.5.29`, App Router)
- **UI & Styling:** React 18, TypeScript, Tailwind CSS
- **Icons & Utilities:** `lucide-react`, `clsx`

---

## 💻 Local Development

### Prerequisites

- **Node.js** 18+ (LTS recommended) and **npm**

### Setup & Run

```bash
# 1. Clone the repository
git clone https://github.com/mahamudulhasanmonir/devsetup.git
cd devsetup

# 2. Install dependencies
npm install

# 3. Start the development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Next.js development server |
| `npm run lint` | Run ESLint via `next lint` |
| `npm run build` | Build the optimized production bundle (`.next`) |
| `npm run start` | Serve the production build locally |

---

## 📁 Project Structure

```text
devsetup/
├── app/
│   ├── components/
│   │   ├── OSSelector.tsx      # OS picker + browser OS auto-detection
│   │   ├── OutputModal.tsx     # Markdown preview, copy & .md download modal
│   │   ├── StickyBar.tsx       # Bottom selection counter & generate CTA
│   │   └── ToolCatalog.tsx     # Searchable, level-filtered catalog grid
│   ├── lib/
│   │   ├── generator.ts        # Generates the AI-ready dev-setup.md script
│   │   └── tools.ts            # Presets, categories, tools, OS commands & checks
│   ├── globals.css             # Tailwind base styles and custom theme utilities
│   ├── layout.tsx              # Root layout, fonts (Inter & JetBrains Mono), metadata
│   └── page.tsx                # Main page, presets, search/filter state & footer
├── next.config.ts              # Next.js configuration
├── package.json                # Dependencies and npm scripts
├── tailwind.config.ts          # Tailwind CSS configuration
├── tsconfig.json               # TypeScript configuration
└── vercel.json                 # Vercel deployment settings (.next output)
```

---

## ➕ Adding Tools or Presets

All tools and presets live in `app/lib/tools.ts`. Add a new `Tool` entry under any `Category` in `CATEGORIES`:

```ts
{
  id: "my-tool",
  name: "My Tool",
  description: "Short one-line description",
  level: "mid", // "beginner" | "mid" | "senior"
  tags: ["cli", "devtools"],
  checkCmd: {
    ubuntu: "my-tool --version",
    macos: "my-tool --version",
    windows: "my-tool --version",
  },
  commands: {
    ubuntu: ["sudo apt-get install -y my-tool"],
    macos: ["brew install my-tool"],
    windows: ["winget install --id Publisher.MyTool -e --source winget"],
  },
}
```

Optionally reference its `id` in `PRESETS` inside the same file.

---

## ▲ Deploying on Vercel

This project uses standard Next.js output (`.next`) configured in `vercel.json`:

1. Import the repository into Vercel.
2. Keep **Framework Preset** as `Next.js` and **Output Directory** override disabled (or `.next`).
3. Deploy — `npm run build` compiles and outputs `.next` automatically.

---

## 👨‍💻 Developer & Contact

Built by **[@mahamudulhasanmonir](https://github.com/mahamudulhasanmonir)**

- **GitHub:** [github.com/mahamudulhasanmonir](https://github.com/mahamudulhasanmonir)
- **Email:** [bd.mahamuduldev@gmail.com](mailto:bd.mahamuduldev@gmail.com)
