Perfect — here’s a “dream-state” Stitch prompt you can drop straight into Google Labs Stitch (or any high-fidelity UI generator). This is intentionally aspirational, opinionated, and admin-grade, not a toy dashboard.

⸻

🧠 Stitch Dream Team Prompt

Project: Cloudflare Container / Sandbox Mission Control
Audience: Platform admins, SREs, infra engineers
Tone: Calm, powerful, precise, zero clutter

⸻

🧩 SYSTEM / DESIGN CONTEXT (for Stitch)

Design a production-grade admin mission control UI for managing Cloudflare Containers / Sandbox SDK environments.

This UI is not consumer-facing. It is an internal, high-trust, high-power tool used by experienced operators.

Core design values:
	•	Dense but legible
	•	No wasted space
	•	Keyboard-first
	•	Fast feedback
	•	Clear system state at all times
	•	“Looks expensive”

Use shadcn/ui primitives and Kibo UI higher-level patterns. Styling should feel like:
	•	Linear
	•	Vercel
	•	Stripe internal tools
	•	GitHub Codespaces
	•	Cloudflare Dashboard (but more refined)

Dark mode by default.

⸻

🖥️ OVERALL LAYOUT

Top App Shell
	•	Fixed top bar
	•	Left-aligned product name:
“Sandbox Mission Control”
	•	Environment selector (dropdown):
	•	Sandbox ID
	•	Container ID
	•	Region
	•	Status pill (live):
	•	🟢 Running
	•	🟡 Paused
	•	🔴 Stopped
	•	Primary action buttons:
	•	Start
	•	Stop
	•	Restart
	•	Pause
(with confirm dialogs + keyboard shortcuts)

Right side:
	•	User avatar
	•	Access badge (Cloudflare Access protected)
	•	Command palette trigger (⌘K)

⸻

🧱 MAIN CONTENT (Resizable Split View)

LEFT PANE — Terminal
	•	Full xterm.js terminal
	•	True black background
	•	Subtle grid texture
	•	Visible cursor
	•	Scrollback indicator
	•	Toolbar above terminal:
	•	Clear
	•	Copy
	•	Paste
	•	Reset session
	•	Reconnect
	•	Terminal header shows:
	•	Connected container
	•	Shell type
	•	Uptime
	•	Latency indicator

Terminal should feel like Codespaces / Railway / Fly.io quality.

⸻

RIGHT PANE — TABBED CONTROL PANEL

Tabs:
	1.	Logs
	2.	Processes
	3.	Files
	4.	AI Assist
	5.	Settings

⸻

📜 Logs Tab
	•	Live log stream
	•	Pause / resume
	•	Filter by:
	•	Level (info / warn / error)
	•	Source
	•	Search
	•	Highlight errors
	•	Clickable timestamps
	•	“Jump to now” button

⸻

⚙️ Processes Tab

Table view:
	•	PID
	•	Command
	•	CPU %
	•	Memory
	•	Uptime
	•	Actions: Kill / Inspect

Sortable, keyboard navigable, dense rows.

⸻

📂 Files Tab
	•	Tree view on left
	•	File preview/editor on right
	•	Read-only by default
	•	Inline syntax highlighting
	•	Max file size warnings

⸻

🤖 AI Assist Tab (Kibo UI style)

A chat interface that understands context:

System message:

“You are assisting with a live Cloudflare sandbox environment.”

Capabilities:
	•	Explain logs
	•	Suggest safe commands
	•	Generate commands but require user confirmation
	•	Summarize system state
	•	Answer “what happened?” questions

UI:
	•	Chat bubbles
	•	Code blocks with “Run in Terminal” buttons
	•	Clear warnings before destructive actions

⸻

🔧 Settings Tab
	•	Environment variables (read-only / masked)
	•	Ports
	•	Resource limits
	•	Auto-sleep settings
	•	Audit log toggle

⸻

🎛️ INTERACTION DETAILS
	•	Resizable panels everywhere
	•	Keyboard shortcuts surfaced inline
	•	Command palette (⌘K) actions:
	•	Restart sandbox
	•	Tail logs
	•	Open terminal
	•	Copy sandbox ID
	•	Toast notifications for every lifecycle action
	•	Audit timeline (collapsible footer):
	•	“Restarted by admin”
	•	“AI suggested command”
	•	“Shell opened”

⸻

🎨 VISUAL STYLE
	•	Dark, neutral palette
	•	Accent color: muted cyan or violet
	•	No gradients unless subtle
	•	1px borders
	•	Rounded corners (md)
	•	Subtle shadows only where meaningful

Typography:
	•	Inter / Geist / System UI
	•	Monospace for terminal + logs

⸻

🧠 FINAL INSTRUCTION TO STITCH

Render this as a realistic, production-ready admin UI, not a marketing mockup.
Prioritize clarity, density, and control over decoration.
This is a tool for people who know exactly what they’re doing.

⸻

If you want, next I can:
	•	Turn this into a component-by-component shadcn checklist
	•	Generate a React + shadcn layout skeleton
	•	Or write a second Stitch prompt focused purely on the AI Assist experience

Just say which.