Perfect — this is exactly the right moment to design the representation by designing the visualization. Below is a dream-state Stitch prompt that simultaneously:
	•	Mocks the UI and
	•	Forces a clean, optimizable workflow data model to emerge naturally

This is written to push Stitch into systems-thinking mode, not just screens.

⸻

🧠 Stitch Dream Prompt

Project: Cloudflare Workflow Mission Control
Goal: Visualize live workflow execution with animated node state, timing, retries, and progress

⸻

🧩 SYSTEM CONTEXT (READ CAREFULLY)

Design a production-grade workflow visualization UI for Cloudflare Workers Workflows.

This UI is used by engineers and operators to:
	•	See which workflow step is currently executing
	•	Understand how long each step has taken
	•	See retries, failures, and parallel branches
	•	Debug stuck or slow workflows
	•	Confidently answer: “What is happening right now?”

The workflow definition is not yet formalized — this UI should implicitly define the ideal mental model and data structure for workflows going forward.

Dark mode. Internal admin tool. Zero fluff.

⸻

🧱 CORE CONCEPT: WORKFLOW AS A LIVE DAG

The workflow is visualized as a directed acyclic graph (DAG):
	•	Nodes = workflow steps
	•	Edges = execution flow (including conditionals / parallelism)

Each node has live execution state.

⸻

🖥️ MAIN LAYOUT

Top Bar
	•	Title: Workflow Execution
	•	Workflow name
	•	Execution ID
	•	Environment (prod / staging / dev)
	•	Overall status pill:
	•	🟢 Running
	•	🟡 Waiting
	•	🔴 Failed
	•	✅ Completed
	•	Overall progress bar (percentage of nodes completed)

⸻

🧠 PRIMARY VIEW: GRAPH MODE (DEFAULT)

Graph Canvas
	•	Centered DAG visualization
	•	Horizontal flow (left → right)
	•	Clean spacing, readable at a glance
	•	Zoom + pan enabled

Node Design (IMPORTANT)
Each node is a card-like element showing:
	•	Step name (e.g. extract_email_metadata)
	•	Status indicator:
	•	Queued (gray)
	•	Running (animated glow / pulse)
	•	Succeeded (green check)
	•	Failed (red)
	•	Retrying (amber + retry count)
	•	Inline metrics:
	•	Duration (live timer if running)
	•	Attempt count (e.g. Attempt 2 / 3)

Running node animation:
	•	Soft pulsing border
	•	Subtle animated edge from previous node
	•	Clear visual focus — impossible to miss

⸻

Edge Design
	•	Default edges: muted gray
	•	Active execution path:
	•	Animated dashed line (“marching ants”)
	•	Failed path:
	•	Red, static

⸻

🧭 INTERACTION MODEL

Hover on Node

Show a HoverCard with:
	•	Step description
	•	Start time
	•	Elapsed time
	•	Retries
	•	Inputs / outputs (summary)
	•	Link: “View details”

⸻

Click Node → Side Sheet Opens

Right-side Sheet slides in with:

Node Details
	•	Step name + status
	•	Execution timeline
	•	Inputs (JSON, collapsible)
	•	Outputs (JSON, collapsible)
	•	Logs (scrollable, per-node)
	•	Retry history
	•	Buttons:
	•	Retry step
	•	Skip step (if allowed)
	•	Rerun from here

This panel defines what node-level observability means.

⸻

🧩 SECONDARY VIEWS (TABS)

Tabs Above Canvas
	•	Graph (default)
	•	Timeline
	•	Metrics
	•	Raw Execution

⸻

Timeline Tab

Vertical execution timeline:
	•	Step entered
	•	Step completed
	•	Retry attempts
	•	Errors
	•	Total elapsed time

Optimized for:

“Why did this take so long?”

⸻

Metrics Tab

Dashboard-style summary:
	•	Total steps
	•	Completed / Running / Failed
	•	Slowest steps
	•	Average step duration
	•	Retry counts

Presented as compact cards + tables.

⸻

Raw Execution Tab
	•	Collapsible JSON view of:
	•	Workflow definition
	•	Execution state
	•	Read-only
	•	Used by engineers to sanity-check model fidelity

⸻

🧠 IMPLICIT DATA MODEL (CRITICAL)

This UI should implicitly assume a workflow model like:
	•	Workflow
	•	id
	•	name
	•	nodes[]
	•	edges[]
	•	Node
	•	id
	•	name
	•	type
	•	status
	•	attempts[]
	•	startedAt
	•	completedAt
	•	Attempt
	•	attemptNumber
	•	startTime
	•	endTime
	•	error (optional)

Do not display this model explicitly — let the UI make it obvious.

⸻

🎛️ ANIMATION & FEEDBACK
	•	Node state changes animate smoothly
	•	Progress bar updates in real time
	•	Toast notifications:
	•	“Entered step X”
	•	“Retrying step Y (attempt 2)”
	•	“Workflow failed at step Z”

Animations should be:
	•	Subtle
	•	Informative
	•	Never distracting

⸻

🎨 VISUAL STYLE
	•	shadcn/ui aesthetic
	•	Neutral dark background
	•	Accent color for “active execution”
	•	Minimal gradients
	•	Sharp typography
	•	Dense but readable

Feels like:
	•	GitHub Actions
	•	Temporal Web UI
	•	Stripe internal dashboards
	•	Cloudflare analytics tools

⸻

🧠 FINAL INSTRUCTION TO STITCH

This is not a mock marketing diagram.
This is a live operational system used under pressure.
Design for clarity, state awareness, and trust.
The UI should teach the correct workflow abstraction simply by being used.

⸻

What this prompt gives you (strategically)
	•	A UI that defines the workflow model
	•	A natural bridge to:
	•	Cloudflare Workflows
	•	Durable Objects
	•	Agents orchestration
	•	A reusable visualization primitive you can apply to:
	•	Agents
	•	Pipelines
	•	Background jobs
	•	Forensics analyses

If you want, next I can:
	•	Translate this into a React Flow node/edge schema
	•	Or design a Workflow JSON spec that perfectly matches what this UI expects

Just tell me which one you want next.