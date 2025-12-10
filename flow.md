```mermaid
flowchart TD
    A[Define Objectives] --> B[Data Collection]

    B --> B1[Quantitative Surveys]
    B --> B2[Qualitative Interviews]
    B --> B3[AI Usage Telemetry]

    B1 --> B1a[Measure AI usage frequency per task type]
    B1 --> B1b[Measure delegation levels]
    B1 --> B1c[Self-reported productivity gains]
    B1 --> B1d[Skill changes & collaboration patterns]
    B1 --> B1e[Psychological & career perceptions]

    B2 --> B2a[Delegation strategies & trust evolution]
    B2 --> B2b[Skill atrophy & skill expansion]
    B2 --> B2c[Workflow patterns & cognitive load]
    B2 --> B2d[Collaboration & mentoring changes]
    B2 --> B2e[Career uncertainty & adaptation]

    B3 --> B3a["Task complexity analysis (1-5 scale)"]
    B3 --> B3b[Autonomous AI actions per task]
    B3 --> B3c[Human intervention counts]
    B3 --> B3d[Task distribution across roles]
    B3 --> B3e[Minor fixes & quality-of-life improvements]

    B1 --> C
    B2 --> C
    B3 --> C[Data Analysis]

    C --> C1[Quantitative Analysis]
    C --> C2[Qualitative Analysis]
    C --> C3[Synthesis & Cross-team Mapping]

    C1 --> C1a[Compare pre-AI vs post-AI metrics]
    C1 --> C1b[Correlate AI usage with productivity]
    C1 --> C1c[Identify power users & adoption trends]

    C2 --> C2a[Code interview themes]
    C2 --> C2b[Identify delegation & trust patterns]
    C2 --> C2c[Skill development & atrophy]
    C2 --> C2d[Social and collaboration dynamics]

    C3 --> C3a[Integrate survey, interview, telemetry]
    C3 --> C3b[Map findings by team/role]
    C3 --> C3c[Highlight opportunities & challenges]

    C3 --> D[Metrics & Reporting]

    D --> D1[Usage Metrics: task coverage, acceptance rates]
    D --> D2[Productivity: time spent, output volume]
    D --> D3[Skill Metrics: breadth & depth]
    D --> D4[Collaboration Metrics: mentoring, interactions]
    D --> D5[Psychological Metrics: career confidence, satisfaction]

    D --> E[Recommendations & Dashboard]
    E --> E1[AI adoption & delegation visualization]
    E --> E2[Cross-team insights & best practices]
    E --> E3[Training & reskilling recommendations]
    E --> E4[Optional real-time monitoring dashboard]
```
