# Portfolio architecture — private review

The diagrams below reflect educational prototypes, not deployed production systems. See the [contribution record](CONTRIBUTIONS.md) for development context. Individual repositories own setup, tests, evidence and limitations.

## Security triage
```mermaid
flowchart LR
  A[Fictional logs] --> B[TF-IDF classifier]
  B --> C[FAISS runbook retrieval]
  C --> D[Evidence and confidence checks]
  D --> E[FastAPI report]
  D --> F[Manual review]
```

## Telemetry experiments
```mermaid
flowchart LR
  A[Synthetic train windows] --> B[Train-only normalization]
  B --> C[1D CNN]
  D[Independent test windows] --> E[Clean and perturbed evaluation]
  C --> E
  E --> F[Metrics artifact]
  G[UCI office sensor data] --> H[Separate logistic baseline comparison]
  H --> I[External metrics]
```

## Job search ranking
```mermaid
flowchart LR
  A[Fictional job pages] --> B[Parse and validate]
  B --> C[Normalize and deduplicate]
  C --> D[TF-IDF and FAISS]
  Q[Query and preferences] --> E[Hard filters and context rank]
  D --> E
  E --> F[Ranked results]
```

## Wellness, healthcare and sleep
```mermaid
flowchart TD
  A[Mock wellness chat] --> B[Bounded conversation state]
  B --> C[Mock provider]
  D[Fictional appointment proposal] --> E[Confirmation gate]
  E --> F[Simulated calendar]
  G[Sleep CSV] --> H[Grouped split]
  H --> I[Regression and baseline]
  I --> J[Dashboard]
```

## Coursework demos
```mermaid
flowchart LR
  A[Fictional hospital rows] --> B[SQLite constraints]
  B --> C[SQL reports]
  D[Input size] --> E[C nested loops]
  E --> F[Operation count and CPU-time CSV]
  G[Static website pages] --> H[Navigation and media]
  H --> I[Link and JavaScript checks]
```

## Delivery and validation
```mermaid
flowchart LR
  A[Repository commit] --> B[GitHub Actions]
  B --> C[Tests and evaluation]
  B --> D[Container build]
  C --> E[Logs and metrics artifacts]
  D --> F[Local runnable demo]
  E --> G[Owner review before publication]
  F --> G
```

No public deployment is claimed. Private repository visibility remains unchanged.
