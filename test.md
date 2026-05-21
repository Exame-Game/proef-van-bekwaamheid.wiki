flowchart TD
    A([Player turn starts]) --> B[Player moves icon]
    B --> C{Icons match?}
    C -- No --> D[Icon returns to start]
    D --> E[Move/next turn]
    C -- Yes --> F[Player matches icons]
    F --> G{Combo modifier?}
    G -- Yes --> H[Combo modifier applies]
    G -- No --> I[Calculate points]
    H --> I
    I --> J[POINTS!]
    J --> K[Player animation]
    K --> L([Player turn over])
    L --> M[Calculate illness damage]
    M --> N[Win condition]
    M --> O[Lose condition]
    N --> P{Points req. met?}
    O --> Q{Points req. met?}
    P -- Yes --> R[You win!]
    Q -- No --> S[Illness HP runs out]
    R --> T[Next level unlocked]
    S --> U[Losing animation]
    T --> V[Victory scene]
