# CivicFlow | Interactive client demonstration

Prepared by Dlamini House. This is a static, client-side showcase of the proposed CivicFlow municipal service request platform. All municipalities, users and requests are fictional. Do not enter actual personal information.

## Publish on GitHub Pages
1. Create a repository named `civicflow-demo` (public if using free public Pages hosting).
2. Extract the ZIP and upload its contents directly into the repository root. Ensure `index.html` is at the root, not inside a second folder.
3. Open Settings → Pages → Build and deployment → Deploy from a branch. Select `main` and `/ (root)`, then Save.
4. Use the published URL shown in Pages settings. The typical project URL is `https://YOUR-USERNAME.github.io/civicflow-demo/`.

No npm installation, build command, backend, API keys or cloud account is required. The demo uses relative paths. For local development, run `python -m http.server 8000` in this folder and open `http://localhost:8000`.

## Client walkthrough
- Open Demo guide in the sidebar, or begin at the Agent dashboard.
- Switch to Citizen (top role selector). Report a water leak using a fictional address and optional sample photo.
- Switch to Agent. Search for the new request, inspect AI-style suggestions, set status to Assigned and assign Thabo M. Save.
- Switch to Field Technician. Open the assigned job, change status to In Progress or Resolved, and provide a resolution note.
- Switch back to Citizen to see the timeline and rate the completed request.
- Explore the SLA centre, GIS overlays, analytics, Municipality Administrator and Super Admin.
- Switch between fictional municipalities to see separate demo datasets. Reset from the sidebar to restore the original sample data.

## Coverage and limitations
- FR-3, FR-4: role and tenant selectors, configuration and role directory. Not real authentication or access control.
- FR-5, FR-6: report submission, local attachment preview, local drafts, status and assignment updates, transfer reasons, timeline, internal comments, search/filter, bulk assignment, ratings, CSV export and print summary. Full workflow rules, duplicate merging and complete CRUD are not implemented.
- FR-7: illustrative SLA progress, risk and breach dashboard, manual simulated escalation check. No real business-hour calculation or worker.
- FR-8: schematic map, selectable pins, heat-style overlays and ward outlines. No actual map provider, GPS or directions.
- FR-9: calculated record counts and ratings, sample trends and benchmark timings; CSV export. Not full PDF/Excel dashboard reporting.
- FR-10: local in-app notification history, no external delivery.
- FR-11: responsive layout, manifest and offline app-shell service worker; local draft storage. Installation and offline behaviour require hosted browser testing.
- FR-12: rule-based routing, priority suggestions, possible duplicate candidates and scripted help. Not a real AI service or image recognition.
- FR-13: tenant portfolio, plan/status/feature configuration and audit preview. No real billing, provisioning, quota enforcement or suspension.
- FR-1, FR-2, FR-14: proposed architecture shown in system health; no deployed API, database, monitoring or production controls.

The production backend retains ASP.NET Core and EF Core, consistent with the original FRS's implied stack. GCP Johannesburg through a reseller and Identity Platform are proposed alternatives to the original Azure deployment and authentication approach, subject to approval and residency checks. The demo itself is not hosted in GCP and does not implement production security or POPIA compliance.

Data changes are local to each browser, not shared between viewers. Use only fictional input. Browser storage may be cleared at any time. The client-side role switch is intentionally unrestricted.
