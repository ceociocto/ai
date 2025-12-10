```mermaid
flowchart TD
    A[Define Objectives] --> B[Data Collection]

    B --> B1[Quantitative Surveys]
    B --> B2[Qualitative Interviews]
    B --> B3[AI Usage Telemetry]

    %% Role-specific survey metrics
    B1 --> B1a[Developers: task frequency, delegation, productivity]
    B1 --> B1b[QA/Test: test generation, verification, output volume]
    B1 --> B1c[Business Analysts: data analysis, reporting, documentation]
    B1 --> B1d[PMs: planning, decision support, workflow efficiency]
    B1 --> B1e[Cross-role: skill changes, collaboration, psychological impact]

    %% Role-specific interview metrics
    B2 --> B2a[Developers: delegation strategy, skill atrophy/expansion]
    B2 --> B2b[QA/Test: trust in AI outputs, cognitive load]
    B2 --> B2c[Business Analysts: AI-assisted insights vs human judgment]
    B2 --> B2d[PMs: reliance on AI for coordination, strategy, planning]
    B2 --> B2e[Cross-role: social dynamics, mentorship, career adaptation]

    %% Telemetry metrics
    B3 --> B3a[Developers: code complexity, consecutive AI actions, human oversight]
    B3 --> B3b[QA/Test: automated test runs, error detection, intervention counts]
    B3 --> B3c[Business Analysts: AI query types, model assistance frequency]
    B3 --> B3d[PMs: AI prompts for planning, scenario simulation]
    B3 --> B3e[All roles: papercut fixes, small productivity gains]

    B1 & B2 & B3 --> C[Data Analysis]

    C --> C1[Quantitative Analysis]
    C --> C2[Qualitative Analysis]
    C --> C3[Synthesis & Cross-role Mapping]

    %% Quantitative analysis
    C1 --> C1a[Compare pre-AI vs post-AI metrics]
    C1 --> C1b[Correlate AI usage with productivity]
    C1 --> C1c[Identify high adopters & task distribution]

    %% Qualitative analysis
    C2 --> C2a[Code interview themes by role]
    C2 --> C2b[Delegation & trust progression patterns]
    C2 --> C2c[Skill development & atrophy per role]
    C2 --> C2d[Collaboration & social dynamics]

    %% Synthesis
    C3 --> C3a[Integrate survey, interview, telemetry data]
    C3 --> C3b[Map findings by team & role]
    C3 --> C3c[Highlight role-specific challenges & opportunities]

    C3 --> D[Metrics & Reporting]

    %% Metrics
    D --> D1[Usage Metrics: task coverage, acceptance rates, delegation levels]
    D --> D2[Productivity Metrics: time, output volume, new work enabled]
    D --> D3[Skill Metrics: breadth, depth, supervision capability]
    D --> D4[Collaboration Metrics: mentoring, team interactions, knowledge sharing]
    D --> D5[Psychological & Career Metrics: confidence, satisfaction, uncertainty]

    D --> E[Recommendations & Dashboard]

    %% Recommendations
    E --> E1[Visualize AI adoption & delegation by role]
    E --> E2[Cross-role insights, best practices & workflow adjustments]
    E --> E3[Training, reskilling, and skill retention plans]
    E --> E4[Optional: real-time monitoring dashboard for AI impact]
```
