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
          E --> F@{ shape: diam, label: "All Files/Data Present?"}
          F -->|Yes| G@{ shape: rect, label: "Process Data"}
          G --> H@{ shape: rect, label: "Visualize Data"}
          H --> I@{ shape: doc, label: "Prelim Report : <br> Lab KPI Prelim Dashboard MM-DD-YY.html"}
          I --> J@{shape: bow-rect, label: "Shared Drive"}
          F -->|No| K@{ shape: doc, label: "Empty Prelim Report : <br> Lab KPI Prelim Dashboard MM-DD-YY.html"} -->J
          J --> L@{shape : stadium, label: "E-mail Report"}
          T@{ shape: cyl, label: "PATH_ORDER_RESULT_V"} --> F
      end
      style T fill:#d3d3d3,stroke:#f66


```

## Weekly Data Migration
```mermaid
  graph LR;
      subgraph R Script
          E@{shape : stadium, label: "Start"} --> F@{ shape: rect, label: "Get list of all files the SCC and Power Path Data"}
          F --> G@{ shape: rect, label: "Process Data using mapping tables"}
          G -->|SCC| H@{ shape: cyl, label: "LAB_KPI_PREPROCESSED_DAILY"}
          G -->|Power Path| M@{ shape: cyl, label: "LAB_KPI_POWERPATH_CYTO_BIOPSY"}
          H --> J@{shape: rect, label: "Check and report/files for missing days"}
          M --> J@{shape: rect, label: "Check and report/files for missing days"}
          J --> L@{shape : stadium, label: "E-mail Report"}
     end
    subgraph Oracle
          H --> O@{ shape: cyl, label: "LAB_KPI_CP_DAILY_VIEW"}
          H --> P@{ shape: cyl, label: "LAB_KPI_CP_WEEKLY_VIEW"}
          H --> Q@{ shape: cyl, label: "LAB_KPI_CP_MONTHLY_VIEW"}
          H --> R@{ shape: cyl, label: "DTP_SYSTEM_SCORECARD_LAB_KPI_METRICS"}
          H --> S@{ shape: cyl, label: "BSC_LAB_KPI_METRICS"}
          H ==> T@{ shape: cyl, label: "BSC_LAB_KPI_SYSTEM_METRICS"}
          M ==>T
    end
    style O fill:#d3d3d3,stroke:#f66
    style P fill:#d3d3d3,stroke:#f66
    style Q fill:#d3d3d3,stroke:#f66
    style R fill:#d3d3d3,stroke:#f66
    style S fill:#d3d3d3,stroke:#f66
    style H fill:#d3d3d3,stroke:#f66
    style M fill:#d3d3d3,stroke:#f66
    style T fill:#d3d3d3,stroke:#f66



```

## Database Schema
