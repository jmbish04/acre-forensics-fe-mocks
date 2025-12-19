
---

### **Phase 2: The "Nerve Center" (Terminal Backend)**

**Goal:** Implement the WebSocket logic required to pipe a secure PTY (Pseudo-Terminal) from the Worker to the Container.

**Prompt:**

```markdown
@Workspace context
We need to enable interactive terminal sessions for our forensics containers.

**Objective:** Implement the server-side WebSocket handling for xterm.js.

**Tasks:**
1.  **Container-Side Server:** In `src/containers/terminal/server.js` (or a new TypeScript equivalent injected into the container), implement a WebSocket server using `node-pty` (if Node) or `ptyprocess` (if Python). 
    * *Note:* Since our container runs Python, we might need a small sidecar script or use the `sandbox-sdk` pattern of `execStream`. If we stick to the `containers` repo pattern, ensure `server.js` runs alongside the FastAPI app.
2.  **Worker-Side Forwarding:** Update `src/containers/common/container.ts` (The Durable Object):
    * Add a `fetch` handler case for `/websocket`.
    * When a request comes in with `Upgrade: websocket`, accept it.
    * Establish a connection to the internal container's WebSocket port.
    * Pipe messages bi-directionally between the Client WebSocket and the Container WebSocket.
3.  **Security:** Ensure only requests with a valid internal `Session-Token` can establish this WebSocket connection.

**Deliverable:** A `connectTerminal(containerName)` function in the Worker that returns a WebSocket compatible with xterm.js.

```
