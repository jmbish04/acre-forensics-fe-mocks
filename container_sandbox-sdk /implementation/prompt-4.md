
---

### **Phase 4: The "Dual Engine" (Sandbox SDK Integration)**

**Goal:** Integrate `sandbox-sdk` as a parallel provider alongside the raw `containers` logic, accessible via the same UI.

**Prompt:**

```markdown
@Workspace context
We want to support `sandbox-sdk` as an alternative execution engine for specialized tasks (e.g., code interpretation).

**Objective:** Integrate `sandbox-sdk` into the backend and expose it to the Mission Control UI.

**Tasks:**
1.  **Backend Factory:** Create a `ForensicsProvider` interface in `src/services/provider.ts`.
    * Methods: `spawn()`, `kill()`, `exec()`, `connectTerminal()`.
    * Implement `ContainerProvider` (using existing `src/containers` logic).
    * Implement `SandboxProvider` (using `sandbox-sdk`).
2.  **Sandbox Implementation:**
    * In `SandboxProvider`, map `connectTerminal` to `sandbox.execStream()` or `sandbox.startTerminal()`.
    * **Crucial:** Mount the "Evidence Locker" (R2 Bucket) using `sandbox-sdk`'s file system mounting capabilities.
3.  **Frontend Update:**
    * Update the "Environment Picker" in `MissionControl.tsx` to group by Provider (e.g., "Raw Containers" vs "Sandbox Sessions").
    * The UI should remain identical regardless of the provider; the backend abstracts the difference.

**Deliverable:** You should be able to select "Sandbox-1" in the dropdown, and the xterm window connects to the Sandbox SDK instance instead of the raw container.

```
