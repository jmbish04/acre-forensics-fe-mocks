### **Phase 1: The "Iron" Integration (Backend Core)**

**Goal:** Wire the copied `containers` library into your `CommonContainerManager` and ensure it can spawn your `forensics_fastapi` workload.

**Prompt:**

```markdown
@Workspace context
We have copied the `cloudflare/containers` repository into `src/containers`.
We have a Python FastAPI application in `forensics_fastapi/`.

**Objective:** Fully integrate the local `src/containers` library into our `src/containers/common/manager.ts` and ensure it can launch the forensics engine.

**Tasks:**
1.  **Refactor Imports:** Update `src/containers/common/manager.ts` and `src/containers/common/container.ts` to import directly from the local `src/containers/src/index.ts` (or relevant exports) instead of the `@cloudflare/containers` npm package if referenced.
2.  **Define the Workload:** Modify the `ContainerStartupOptions` in our Manager to point to the `forensics_fastapi` code.
    * Ensure the container's `image` or `dockerfile` builds the Python environment defined in `forensics_fastapi/requirements.txt`.
    * The entry point command must start the FastAPI server (e.g., `python -m forensics.api`).
3.  **Endpoint Exposure:** Create a new Worker API route at `src/routes/containers.ts`:
    * `POST /api/containers/provision`: Calls `manager.newContainer()`.
    * `GET /api/containers/list`: Calls `manager.listContainers()`.
    * `POST /api/containers/:name/stop`: Calls `manager.rmContainer()` (or the internal stop RPC).
4.  **Verification:** Ensure `wrangler.jsonc` has the correct `durable_objects` bindings mapping to the classes exported in `src/containers`.

**Constraint:** Do not worry about the frontend yet. Return `curl` commands I can use to verify I can start a container running the forensics engine.

```
