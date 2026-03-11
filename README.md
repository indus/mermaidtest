# mermaidtest

```mermaid
flowchart TD
    A[Start] --> B{Is the input valid?}
    B -- Yes --> C[Process request]
    B -- No --> D[Return error]
    C --> E{Need additional processing?}
    E -- Yes --> F[Run extra step]
    E -- No --> G[Finish]
    F --> G[Finish]
```
