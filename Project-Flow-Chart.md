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
          F -->|Yes| G@{ shape: rect, label: "Process Data"}
          G --> H@{ shape: rect, label: "Visualize Data"}
          H --> I@{ shape: doc, label: "Prelim Report : <br> Lab KPI Prelim Dashboard MM-DD-YY.html"}
          I --> J@{shape: bow-rect, label: "Shared Drive"}
          F -->|No| K@{ shape: doc, label: "Empty Prelim Report : <br> Lab KPI Prelim Dashboard MM-DD-YY.html"} -->J
          J --> L@{shape : stadium, label: "E-mail Report"}
      end

```

## Weekly Data Migration
```mermaid
  graph LR;
       R([Receive Data in E-Mail]) --> A
       R --> B
      subgraph Manual Process
          A@{ shape: doc, label: "SCC Data", animation: true} --> E@{shape: bow-rect, label: "Shared Drive"}
          B@{ shape: doc, label: "Power Path Data"} --> E
      end
      subgraph Automated Reporting
          E --> F@{ shape: diam, label: "All Files for  Present?"}
          F -->|Yes| G@{ shape: rect, label: "Process Data"}
          G --> H@{ shape: rect, label: "Visualize Data"}
          H --> I@{ shape: doc, label: "Prelim Report : <br> Lab KPI Prelim Dashboard MM-DD-YY.html"}
          I --> J@{shape: bow-rect, label: "Shared Drive"}
          F -->|No| K@{ shape: doc, label: "Empty Prelim Report : <br> Lab KPI Prelim Dashboard MM-DD-YY.html"} -->J
          J --> L@{shape : stadium, label: "E-mail Report"}
      end

```

## Database Schema
