## Daily Report Process
```mermaid
  graph LR;
       R([Receive Data in E-Mail]) --> A
       R --> B
       R --> C
      subgraph Manual Process
          A@{ shape: doc, label: "SCC Data", animation: true} --> E@{shape: bow-rect, label: "Shared Drive"}
          B@{ shape: doc, label: "Power Path Data"} --> E
          C@{ shape: doc, label: "Backlog Data"} --> E 
      end
      subgraph Automated Reporting
          E --> F@{ shape: diam, label: "All Files Present?"}
      end

```

## Weekly Report Process


## Weekly Data Migration


## Database Schema
