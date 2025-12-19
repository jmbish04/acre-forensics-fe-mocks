
---

### **Phase 5: The "Verification Suite" (Testing Integration)**

**Goal:** The "Test" tab in the UI that runs verification scripts inside the active container.

**Prompt:**

```markdown
@Workspace context
Trust but verify. We need to run validation tests *inside* the live containers from the UI.

**Objective:** Implement the "Testing" tab functionality in Mission Control.

**Tasks:**
1.  **Test Runner Script:** Create a Python script `forensics_fastapi/scripts/verify_health.py`.
    * Checks: Database connection, R2 mount access, Gmail API token validity.
    * Output: JSON string with pass/fail status for each check.
2.  **Backend Execution:** Add an endpoint `POST /api/containers/:name/verify`.
    * This endpoint uses the Provider's `exec()` method to run `python verify_health.py` inside the container.
    * It returns the parsed JSON result.
3.  **Frontend Integration:**
    * In the "Testing" tab of `MissionControl.tsx`, add a "Run Diagnostics" button.
    * Display the results in a ShadCN `Table` component.
    * If a check fails, show a "Fix with AI" button that prompts the AI Agent (in Tab 3) with the error log.

**Final Polish:** Ensure that clicking "Run Diagnostics" does not interrupt the active Terminal session (they should run in parallel processes).

```