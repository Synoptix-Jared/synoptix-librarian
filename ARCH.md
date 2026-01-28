# ARCH.md - System Architecture & Schemas (v1.1)

## 1. Directory Structure
/src
  /api            # FastAPI routes
  /ui             # Streamlit Cockpit
  /core           # Config & Model Selector
  /ingest         # Parsing logic
  /knowledge      # The "Brain" (Vector DB + SQL)
  /database       # SQLite Connection (Persistence)
/data
  /raw            # Storage for artifacts

## 2. Infrastructure
* **Backend:** FastAPI (Port 8000) with `BackgroundTasks` for ingestion.
* **Frontend:** Streamlit (Port 8501) with `st.session_state` synced to DB.
* **Database:** SQLite (file-based) for persisting the Review Queue.
* **Tunnel:** ngrok (Exposes Port 8000 to n8n).

## 3. Data Models (Strict JSON Schemas)

### 3.1 ReviewItem (The UI Task)
```json
{
  "task_id": "uuid",
  "status": "PENDING | APPROVED | REJECTED | EDITED",
  # ARCH.md - System Architecture & Schemas (v1.1)

  ## 1. Directory Structure
  ```
  /src
    /api            # FastAPI routes
    /ui             # Streamlit Cockpit
    /core           # Config & Model Selector
    /ingest         # Parsing logic
    /knowledge      # The "Brain" (Vector DB + SQL)
    /database       # SQLite Connection (Persistence)
  /data
    /raw            # Storage for artifacts
  ```

  ## 2. Infrastructure
  - **Backend:** FastAPI (default port 8000). Use `BackgroundTasks`, a job queue (RQ/Celery), or worker processes for long-running ingestion.
  - **Frontend:** Streamlit (default port 8501). Streamlit is primarily synchronous—offload long processing to the backend and poll job status from the UI.
  - **Database:** SQLite (file-based) for persisting the Review Queue and job metadata; use a vector DB for semantic search in `/knowledge` if needed.
  - **Tunnel:** ngrok or similar to expose local services to external orchestrators (e.g., n8n).

  ## 3. Data Models (Examples)
  Below are example JSON instances (use JSON Schema where strict validation is required).

  ### 3.1 ReviewItem (example)
  ```json
  {
    "task_id": "550e8400-e29b-41d4-a716-446655440000",
    "status": "PENDING",
    "source_artifact_id": "d290f1ee-6c54-4b01-90e6-d701748f0851",
    "detected_conflict": {
      "topic": "Product Pricing",
      "old_statement": "Price was $9.99",
      "new_statement": "Price is $11.99"
    },
    "user_correction": null,
    "evidence_anchor": {
      "url": "https://example.com/video.mp4",
      "start_time": 120
    }
  }
  ```

  ### 3.2 IngestionJob (example)
  ```json
  {
    "job_id": "8f14e45f-ceea-4c2a-9f7a-1a2b3c4d5e6f",
    "filename": "meeting_2026-01-28.mp4",
    "status": "QUEUED",
    "error_message": null,
    "progress_pct": 0
  }
  ```

  ### 3.3 KnowledgeCard (example)
  ```json
  {
    "card_id": "a1b2c3d4-e5f6-7a8b-9c0d-112233445566",
    "topic": "Refund Policy",
    "content_summary": "Customers may request refunds within 30 days.",
    "evidence": [
      {
        "artifact_id": "d290f1ee-6c54-4b01-90e6-d701748f0851",
        "start_seconds": 120,
        "end_seconds": 145,
        "source_url_deep_link": "https://example.com/video.mp4#t=120"
      }
    ]
  }
  ```

  ## 4. API Contract (Recommendations & Examples)
  Design ingest as an asynchronous API: accept the file, enqueue a job, and return immediately with job metadata and a polling location.

  POST /api/ingest
  - Request: multipart/form-data (file) or JSON with artifact metadata.
  - Success response: `202 Accepted` with JSON body and `Location` header pointing to `/api/ingest/{job_id}`.

  Example response (202):
  ```json
  {
    "job_id": "8f14e45f-ceea-4c2a-9f7a-1a2b3c4d5e6f",
    "status": "QUEUED"
  }
  ```

  GET /api/ingest/{job_id}
  - Returns current job status and progress. Use this endpoint for UI polling.

  Example response (200):
  ```json
  {
    "job_id": "8f14e45f-ceea-4c2a-9f7a-1a2b3c4d5e6f",
    "status": "PROCESSING",
    "progress_pct": 42,
    "error_message": null
  }
  ```

  POST /api/reviews/{id}/resolve
  - Request body: `{"decision": "APPROVE" | "REJECT" | "EDIT", "correction": "..."}`
  - Response: `200 OK` with updated review state. Optionally return the updated `ReviewItem`.

  Notes & constraints:
  - Do not perform heavy CPU-bound or blocking I/O in the request thread; use `BackgroundTasks`, worker queues (RQ/Celery), or separate worker processes.
  - Streamlit should call the FastAPI endpoints to trigger jobs and poll job state; avoid relying on `st.session_state` as the sole source of truth for cross-session coordination.

  ## 5. Developer run commands
  ```
  # Run FastAPI (dev)
  uvicorn src.api.main:app --reload --port 8000

  # Run Streamlit UI
  streamlit run src/ui/main.py --server.port 8501
  ```

  ## 6. Suggested next improvements
  - Provide formal JSON Schema files under `/src/api/schemas/` for server-side validation.
  - Add a `GET /api/reviews` and `GET /api/reviews/{id}` for UI listing and detail views.
