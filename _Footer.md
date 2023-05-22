```mermaid 
graph TD; 
    A-->B; 
    A-->C; 
    B-->D; 
    씨-->디; 


---
title: Order example
---
erDiagram
    CUSTOMER ||--o{ ORDER : places
    ORDER ||--|{ LINE-ITEM : contains
    CUSTOMER }|..|{ DELIVERY-ADDRESS : uses

```

플로우차트를 그려보자???