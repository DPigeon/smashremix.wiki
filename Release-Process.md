**Release Process Automation**

```mermaid
sequenceDiagram
    actor U as User
    participant A as Private_Repo
    participant B as Public_Repo
    U->>A: workflow_dispatch: [Version, HEX_CRC]
    loop git log
        A->>A: Find updated files since last release
    end
    A->>B: push
    A->>B: release
```


