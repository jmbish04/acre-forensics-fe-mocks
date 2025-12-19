Got it. Here’s bullet 1 (component-by-component shadcn checklist) and bullet 3 (AI Assist–focused Stitch dream prompt). No fluff.

⸻

1️⃣ Component-by-Component shadcn / Kibo UI Checklist

This is the build order I’d actually use for a Cloudflare Container / Sandbox Mission Control.

App Shell
	•	Sidebar (optional, collapsed by default)
	•	NavigationMenu (top bar)
	•	Select (Environment / Sandbox selector)
	•	Badge (status: Running / Paused / Stopped)
	•	Button
	•	variant=default | destructive | secondary
	•	Tooltip (every destructive action)
	•	AlertDialog (Stop / Restart / Kill process)

⸻

Layout / Resizing
	•	ResizablePanelGroup
	•	ResizablePanel
	•	Separator
	•	ScrollArea

You want horizontal split: Terminal | Control Panel
And vertical split inside Control Panel for dense tabs

⸻

Terminal Pane

(shadcn + raw xterm.js)
	•	Card (optional chrome)
	•	DropdownMenu (terminal actions)
	•	Button icons:
	•	Clear
	•	Reconnect
	•	Reset
	•	xterm.js mounted directly (don’t abstract too much)
	•	Toast (connect / disconnect / error)

⸻

Control Panel Tabs
	•	Tabs
	•	Logs
	•	Processes
	•	Files
	•	AI Assist
	•	Settings

⸻

Logs Tab
	•	Table (dense)
	•	Input (search)
	•	Select (log level filter)
	•	Toggle (pause stream)
	•	Badge (level)
	•	ScrollArea
	•	Skeleton (initial load)

⸻

Processes Tab
	•	DataTable (TanStack under shadcn)
	•	Columns:
	•	PID
	•	Command
	•	CPU
	•	Memory
	•	Uptime
	•	Row actions:
	•	DropdownMenu
	•	Inspect
	•	Kill (destructive)

⸻

Files Tab
	•	TreeView (Kibo UI if available, otherwise custom)
	•	Tabs (Preview / Metadata)
	•	Textarea (read-only)
	•	Badge (file size warning)
	•	CodeBlock (syntax highlight)

⸻

AI Assist Tab (important)
	•	Card
	•	ScrollArea
	•	Avatar
	•	Textarea (prompt input)
	•	Button (Send)
	•	Badge (AI / System / User)
	•	Alert (warnings before execution)
	•	CodeBlock + “Run in Terminal” CTA

⸻

Global UX
	•	Command (⌘K palette)
	•	Toast
	•	Skeleton
	•	HoverCard
	•	ContextMenu

⸻

Non-negotiables (admin-grade)
	•	Keyboard navigation everywhere
	•	Zero animations that slow perception
	•	Dense spacing (compact variants)
	•	Everything accessible without mouse

⸻

3️⃣ AI Assist – Dream-State Stitch Prompt

This is only for the AI Assist panel. Drop this directly into Stitch.

⸻

🧠 Stitch Prompt: AI Ops Copilot (Dream State)

SYSTEM CONTEXT

Design a high-trust AI operations copilot embedded inside a Cloudflare Container / Sandbox Mission Control UI.

This assistant operates inside a live environment.
It must feel safe, restrained, and accountable — not chatty.

⸻

ROLE & BEHAVIOR

The AI:
	•	Observes logs, process state, container metadata
	•	Explains failures clearly
	•	Suggests safe, minimal actions
	•	Never executes commands automatically
	•	Requires explicit human confirmation

Think:
	•	GitHub Copilot for Ops
	•	Stripe internal tooling
	•	SRE copilots, not consumer chatbots

⸻

UI STRUCTURE

Header
	•	Title: AI Assist
	•	Subtext: Context-aware • Read-only by default
	•	Status badge: “Connected to sandbox”

⸻

Conversation Area
	•	Chat bubbles:
	•	User (right)
	•	AI (left, muted accent)
	•	System (neutral gray, italic)
	•	Messages are concise and structured
	•	No emoji. No fluff.

⸻

AI Responses Include:
	•	Short explanation
	•	Optional sections:
	•	What’s happening
	•	Why
	•	Suggested action
	•	Code blocks with:
	•	Language hint (bash)
	•	Inline warning banner if destructive
	•	CTA button: “Run in Terminal”

⸻

Safety UX
Before execution:
	•	Inline Alert:
	•	“This will restart the sandbox”
	•	Requires explicit confirmation
	•	Shows exact command to be run
	•	Logs action to audit timeline

⸻

INPUT AREA
	•	Multiline input
	•	Placeholder:
“Ask about logs, errors, or request a safe command…”
	•	Keyboard:
	•	Enter = send
	•	Shift+Enter = newline

⸻

EXAMPLES SHOWN IN UI (preloaded)
	•	“Why did the container restart?”
	•	“Explain the last error”
	•	“Suggest a safe way to inspect disk usage”
	•	“Summarize system health”

⸻

VISUAL STYLE
	•	Calm, muted, professional
	•	Clear hierarchy
	•	Strong separation between suggestion and execution
	•	Looks like it belongs in a SOC / SRE console

⸻

FINAL STITCH INSTRUCTION

Design this as if it were shipping to production tomorrow.
No gimmicks. No marketing language.
This AI must feel trustworthy, conservative, and precise.

⸻

If you want, next I can:
	•	Generate a React component skeleton for the AI Assist tab
	•	Or produce a second checklist just for terminal + WebSocket state handling

Say the word.