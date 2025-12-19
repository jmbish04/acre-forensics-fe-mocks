
---

### **Phase 3: The "Mac Daddy" UI (Frontend Structure)**

**Goal:** Scaffolding the ShadCN + KiboUI "Mission Control" interface.

**Prompt:**

```markdown
@Workspace context
We are building the "Mission Control" frontend in `client/`.
Stack: Vite, React, ShadCN UI, Kibo UI (if available), Lucide Icons.

**Objective:** Create the "Container Dashboard" layout.

**Tasks:**
1.  **Layout Architecture:** Create a new page `src/pages/MissionControl.tsx`.
    * Use `react-resizable-panels`.
    * **Top Bar:** "Environment Picker" (Select Container), Status Badge (Running/Stopped), Controls (Start, Stop, Restart Buttons).
    * **Main Split:**
        * **Left Panel (60%):** The Terminal Window.
        * **Right Panel (40%):** A Tabbed Interface.
            * *Tab 1: Logs* (ScrollArea with real-time log stream).
            * *Tab 2: Health* (CPU/RAM usage visualizations).
            * *Tab 3: AI Assist* (Chat interface).
            * *Tab 4: Testing* (Test suite controls).
2.  **Terminal Component:** Integrate `xterm-for-react` (or raw `xterm.js`).
    * Create a component `src/components/terminal/XTermConsole.tsx`.
    * Include the `FitAddon` to handle resizing.
    * Hook it up to the WebSocket endpoint `ws://<worker>/api/containers/:name/terminal`.
3.  **State Management:** Use a React Context or Hook (`useContainerState`) to poll `GET /api/containers/list` and update the Status Badge and Controls availability.

**Style Guide:** Dark mode default. Use "Zinc" or "Slate" color palette for a professional forensic tool look.

```
