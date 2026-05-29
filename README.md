# Sentinel Suite

*An autonomous content engineering architecture for high-value intellectual property.*

---

## 🏛️ Ecosystem Architecture

The Sentinel Suite is a collection of specialized engines designed to manage the entire lifecycle of content engineering—from initial algorithmic evaluation to cognitive firewall interception, and finally to long-term archiving and network distribution.

```text
               ┌───────────────┐
               │   1. FORGE    │  (Evaluates & filters signal)
               └───────┬───────┘
                       │
                       ▼
               ┌───────────────┐
               │   2. PAUSE    │  (Browser Intercept / 5s Friction)
               └───────┬───────┘
                       │
                       ▼
               ┌───────────────┐
               │  3. LEGACY    │  (Permanent Archiving & Dispatch)
               └───────────────┘
```

---

## 🧩 The Core Components

The suite relies on three decoupled repositories working in harmony:

### 1. [Forge](https://github.com/stepiocom/Forge) (The Evaluator)
* **Role:** Evaluates data inputs, identifies core technical narratives, and filters high-value insights from noise.
* **Primary Metric:** Structural integrity of technical arguments and token utility optimization.

### 2. [Pause](https://github.com/stepiocom/Pause) (The Sentinel)
* **Role:** A Chrome/Firefox browser extension that acts as a cognitive firewall. It catches AI outputs, enforces a mandatory 5-second window of friction, and surfaces hidden influence heuristics to protect human sovereignty.
* **Primary Metric:** Mitigating automated bias and cognitive anchors.

### 3. [Legacy](https://github.com/stepiocom/Legacy) (The Publisher)
* **Role:** The long-term persistence layer. It ingests verified, hand-curated Markdown payloads released by `Pause`, commits them to a permanent taxonomy, and programmatically publishes to professional distribution channels.
* **Primary Metric:** Compounding authority and durable asset velocity.

---

## 🚀 Workspace Quick Start

To stand up the complete suite locally for development, it is recommended to keep all three engine repositories contained within an adjacent workspace directory:

```text
/sentinel-workspace
├── Forge/
├── Pause/
└── Legacy/
```

1. **Clone the Engines:**
   ```bash
   git clone [https://github.com/stepiocom/Forge.git](https://github.com/stepiocom/Forge.git)
   git clone [https://github.com/stepiocom/Pause.git](https://github.com/stepiocom/Pause.git)
   git clone [https://github.com/stepiocom/Legacy.git](https://github.com/stepiocom/Legacy.git)
   ```

2. **Establish Environment Linkages:**
   Configure the `.env` settings in `Pause` and `Legacy` to allow local loopback requests (`localhost`) to securely pass validated Markdown strings between the browser extension and the archival database server.

---

## 💼 Enterprise & Bespoke Architecture

The Sentinel Suite is built on open-source, decoupled principles. Custom integrations (such as private enterprise knowledge graph syncs, proprietary vector matching for `Forge`, or customized enterprise dispatch APIs for `Legacy`) can be requested.

> [Contact for Core Suite Consultations](mailto:stepio.com@gmail.com)

---

*License: MIT*
