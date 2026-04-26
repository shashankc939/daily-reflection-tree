# Tree Diagram (Mermaid)

```mermaid
graph TD

START --> A1_Q1
A1_Q1 --> A1_D1

A1_D1 -->|Productive/Mixed| A1_Q2_HIGH
A1_D1 -->|Challenging/Frustrating| A1_Q2_LOW

A1_Q2_HIGH --> A1_R1
A1_Q2_LOW --> A1_R2

A1_R1 --> BRIDGE_1
A1_R2 --> BRIDGE_1B

BRIDGE_1 --> A2_Q1
BRIDGE_1B --> A2_Q1

A2_Q1 --> A2_D1

A2_D1 -->|Helped/Extra Work| A2_Q2_HIGH
A2_D1 -->|Expected/Felt Others| A2_Q2_LOW

A2_Q2_HIGH --> A2_R1
A2_Q2_LOW --> A2_R2

A2_R1 --> BRIDGE_2
A2_R2 --> BRIDGE_2B

BRIDGE_2 --> A3_Q1
BRIDGE_2B --> A3_Q1

A3_Q1 --> A3_Q2
A3_Q2 --> A3_R1

A3_R1 --> SUMMARY
SUMMARY --> END
```
