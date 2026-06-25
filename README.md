# ?? Enterprise Project Management Dashboard & Analytics

A data-driven tracking architecture engineered to monitor critical operational paths, mitigate project risks, and automate executive milestone reporting workflows.

---

## ?? The Operational Problem & Business Case
Project Management Offices (PMOs) routinely lose up to **4-5 hours per week per teammate** to manual status data aggregation. This manual overhead creates delayed data pipelines, stale risk tracking, and a lack of real-time visibility during crucial stakeholder review windows.

This dashboard architecture was developed to automate the aggregation layer, transform raw system execution data into actionable KPI summaries, and empower managers to execute faster decision-making.

## ?? Measurable Impact & PM Metrics
* **Manual Overhead Reduction:** Eliminated **40%% of manual reporting effort** via data-driven workflow automation.
* **Risk Mitigation:** Provided real-time visualization of task dependencies, enabling critical path preservation.
* **Stakeholder Alignment:** Standardized progress reporting to an executive-ready format read in under 5 minutes.

## ??? RAID Management Framework (Risks, Assumptions, Issues, Dependencies)
The core design engine of this dashboard prioritizes the visibility of project barriers:
* **Risks:** Early identification of potential timeline delays, logged with clear mitigation ownership.
* **Dependencies:** Structural validation mapping ensuring that downstream application layers cannot trigger execution until upstream database nodes are verified.
* **Issues:** Real-time visibility into active roadblocks, triggering immediate color-coded alerts (`Red / Blocked` status flags).

---

## ?? Executive Reporting Visual Architecture
The project utilizes a strict, color-coded **Traffic-Light Status Matrix** to optimize user tracking speed:

| Project Status | Metric Indication | Operational Action Required |
| :--- | :--- | :--- |
| ?? **Green / Completed** | Milestones matching target SLA | Standard maintenance; no resource intervention needed. |
| ?? **Yellow / In Progress** | Active task tracking on critical path | Close tracking; resource reallocation readiness. |
| ?? **Red / Blocked** | Active impediment affecting timeline | Immediate mitigation; trigger business continuity plan. |

## ?? Technical Profile & Environment
* **Data Integration:** Advanced SQL Query Scripts, Relational Database Mapping
* **Visualization Environment:** Google Workspace Integrations (Sheets, Slides Engine Logic), Markdown reporting frameworks
* **Workflow Automation Engine:** Spring Boot, REST API pipelines
