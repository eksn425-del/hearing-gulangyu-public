# From a question to a route

```mermaid
flowchart TD
    A[Visitor question and location] --> B{Is the place clear?}
    B -->|No| C[Ask for a landmark or direction]
    C --> A
    B -->|Yes| D[Compare distance, slope and surface]
    D --> E[Explain the options]
    E --> F[Visitor chooses a route]
```

The [routing example](route_example.md) shows how the detour can receive a lower score. The [simulation](../README.md#route-comparison) tests how the two paths differ in use.
