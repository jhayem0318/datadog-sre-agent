# Architecture

```mermaid
flowchart TD
 A[User or scheduler] --> B[Agent runtime and skill]
 B --> C[Authorized Datadog tools]
 C --> D[Cross-signal correlation]
 D --> E[Health and impact assessment]
 E --> F[Recommendations]
 F --> G{Explicit approved write?}
 G -->|Yes| H[Execute and verify]
 G -->|No| I[Report]
 H --> I
```

Runtime integrations, scheduling and authentication are external dependencies. No external production remediation is authorized by a health check.
