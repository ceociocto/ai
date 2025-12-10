```mermaid
flowchart TD
    A[Start: Define Objectives & Roles] --> B[Data Collection]

    B --> B1[Survey Data]
    B --> B2[Qualitative Interviews]
    B --> B3[AI Tool Telemetry]

    %% Survey Data Collection
    B1 --> B1a[Task Frequency & Categories]
    B1 --> B1b[Self-reported Time & Output Changes]
    B1 --> B1c[Delegation & Trust Levels]
    B1 --> B1d[Skill Development & Psychological Metrics]

    %% Interview Data Collection
    B2 --> B2a[Task Delegation Strategies]
    B2 --> B2b[Trust Progression & Verification]
    B2 --> B2c[Skill Expansion / Atrophy]
    B2 --> B2d[Collaboration & Mentorship Dynamics]
    B2 --> B2e[Career Outlook & Adaptation]

    %% Telemetry Data Collection
    B3 --> B3a["Task Complexity (1-5 scale)"]
    B3 --> B3b[AI Consecutive Actions]
    B3 --> B3c[Human Intervention Counts]
    B3 --> B3d[Task Category & Distribution]
    B3 --> B3e[Papercut / Small Fixes]

    %% Data Processing
    B1 --> C[Data Cleaning & Aggregation]
    B2 --> C
    B3 --> C

    %% Analysis
    C --> C1[Quantitative Analysis]
    C --> C2[Qualitative Analysis]
    C --> C3[Cross-Role / Cross-Team Synthesis]

    %% Metrics Generation
    C1 --> D1[Usage Metrics: % tasks AI-assisted, adoption]
    C1 --> D2[Productivity Metrics: time saved, output increase]
    C1 --> D3[Task Distribution Trends Over Time]

    C2 --> D4[Thematic Insights: delegation, trust, skill impact]
    C2 --> D5[Collaboration & Cultural Patterns]

    C3 --> D6[Combined Insights for Teams & Roles]

    %% Visualization / Reporting
    D1 --> E[Generate Figures & Dashboards]
    D2 --> E
    D3 --> E
    D4 --> E
    D5 --> E
    D6 --> E
    E --> E1[Figure 1: Daily Task Usage Proportion]
    E --> E2[Figure 2: Time & Output Impact by Task]
    E --> E3[Figure 3: Task Complexity & AI Autonomy Over Time]
    E --> E4["Figure 4: Task Distribution Changes (6 months)"]
    E --> E5[Figure 5: Team-specific Task Distributions]

    E --> F[Deliver Reports & Recommendations]
```
