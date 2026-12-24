# Mermaid Visuals Showcase

A single, beginner-friendly reference demonstrating **18 Mermaid diagram types** using simple everyday examples. Use this as a visual pattern picker whenever you want to choose the clearest shape for a new note.

---

## 1. Flowchart (`flowchart LR` / `TD`) — Steps & Decisions

**Best for:** step-by-step processes, decision trees, and workflows with distinct shapes (pill, parallelogram, double box, diamond, cylinder).

```mermaid
flowchart LR
    T(["Feeling Hungry"]) --> F[/"Check Fridge"/]
    F --> P[["Make a Decision"]]
    P --> G{"Groceries ready?"}
    G -->|"Yes"| COOK[("Cook Dinner")]
    G -->|"No"| ORD[("Order Takeout")]
```

Follow left to right: the diamond splits the path cleanly based on one yes/no check.

---

## 2. Sequence Diagram (`sequenceDiagram`) — Back-and-Forth Over Time

**Best for:** conversations, handoffs, and requests flowing between people or systems over time.

```mermaid
sequenceDiagram
    participant You
    participant Barista
    participant Machine as Espresso Machine
    You->>Barista: Order iced latte
    Barista->>Machine: Pull espresso shot
    Machine-->>Barista: Hot espresso ready
    Barista-->>You: Hand over iced latte
```

Read top to bottom: each arrow shows who acts first and what comes back.

---

## 3. Git Graph (`gitGraph`) — Parallel Drafts & Merges

**Best for:** timelines where a side draft branches off a main track and merges back in.

```mermaid
gitGraph
    commit id: "Outline"
    branch draft/chapter-2
    checkout draft/chapter-2
    commit id: "Rough draft"
    commit id: "Edit"
    checkout main
    merge draft/chapter-2 id: "Publish" tag: "v1.0"
```

Work happens on a separate branch and rejoins `main` once ready, tagged with a milestone.

---

## 4. Entity-Relationship Diagram (`erDiagram`) — Connected Tables

**Best for:** showing how things relate (`one-to-many`) and what details each one stores.

```mermaid
erDiagram
    CUSTOMER ||--o{ ORDER : places
    ORDER ||--|{ ORDER_ITEM : includes
    CUSTOMER {
        int customer_id PK
        string name
    }
    ORDER {
        int order_id PK
        int customer_id FK
        date order_date
    }
    ORDER_ITEM {
        int item_id PK
        int order_id FK
        int quantity
    }
```

One customer places zero or many orders (`||--o{`), and every order includes one or more items (`||--|{`).

---

## 5. Block Diagram (`block-beta`) — Layered Stacks

**Best for:** grouping items side-by-side on top of a shared base layer.

```mermaid
block-beta
    columns 3
    a["Kitchen"] b["Living Room"] c["Bedroom"]
    space:3
    base["House Foundation & Utilities"]:3
```

Three rooms sit neatly across the top above one shared foundation spanning all three columns.

---

## 6. State Diagram (`stateDiagram-v2`) — Status Lifecycles

**Best for:** tracking every valid status an item can move through and what triggers each change.

```mermaid
stateDiagram-v2
    [*] --> Ordered
    Ordered --> Preparing : Kitchen starts
    Preparing --> Delivered : Driver drops off
    Preparing --> Cancelled : Out of stock
    Delivered --> [*]
    Cancelled --> [*]
```

Shows the exact allowed path from start (`[*]`) to finish with clear transition labels.

---

## 7. Mindmap (`mindmap`) — Topic Overview

**Best for:** brainstorming or mapping broad categories before zooming into details.

```mermaid
mindmap
  root((Weekend Trip))
    Packing
      Clothes
      Charger
    Booking
      Hotel
      Train tickets
    Food
      Breakfast spot
      Snacks
```

Great for a quick bird's-eye view — switch to `flowchart` whenever order or decisions matter.

---

## 8. Timeline (`timeline`) — Ordered Phases

**Best for:** simple chronological milestones without lots of connecting arrows.

```mermaid
timeline
    title Planning a Birthday Dinner
    2 Weeks Before : Pick date & guest list : Book restaurant
    1 Week Before : Send invites : Confirm allergies
    1 Day Before : Order cake : Buy flowers
    Event Day : Decorate table : Celebrate
```

Groups tasks by stage so you immediately see what happens first, next, and last.

---

## 9. Quadrant Chart (`quadrantChart`) — 2×2 Trade-Offs

**Best for:** comparing options across two scales (like effort vs. enjoyment, or cost vs. speed).

```mermaid
quadrantChart
    title Weeknight Dinner Options
    x-axis Low Effort --> High Effort
    y-axis Low Cost --> High Cost
    quadrant-1 Special Treat
    quadrant-2 Quick Splurge
    quadrant-3 Easy & Cheap
    quadrant-4 Time-Consuming
    "Scrambled Eggs": [0.20, 0.20]
    "Homemade Pasta": [0.55, 0.30]
    "Delivery Pizza": [0.15, 0.70]
    "3-Course Roast": [0.85, 0.80]
```

Plots four choices by Effort vs. Cost so the easiest budget-friendly pick stands out instantly.

---

## 10. Class Diagram (`classDiagram`) — Blueprints & Actions

**Best for:** defining a thing's properties, actions, and how objects hold other objects.

```mermaid
classDiagram
    class Library {
        +str name
        +add_book(book)
        +find_book(title) Book
    }
    class Book {
        +str title
        +str author
        +bool checked_out
        +borrow()
    }
    Library "1" --> "*" Book : holds
```

Shows what each object knows (attributes), what it can do (methods), and how many relate (`1` library holds `*` books).

---

## 11. Gantt Chart (`gantt`) — Schedules & Dependencies

**Best for:** tracking task durations and showing which steps wait for earlier ones.

```mermaid
gantt
    title Morning Routine
    dateFormat HH:mm
    axisFormat %H:%M
    section Start
    Wake up & stretch    :t1, 07:00, 15m
    section Prep
    Shower & dress       :t2, after t1, 20m
    Make breakfast       :t3, after t2, 15m
    section Go
    Commute to work      :t4, after t3, 30m
```

Displays exact time blocks along a clock where `after t1` chains dependent steps automatically.

---

## 12. Pie Chart (`pie`) — Simple Proportions

**Best for:** quick percentage or budget splits at a glance.

```mermaid
pie showData
    title Monthly Household Budget (%)
    "Rent" : 40
    "Groceries" : 20
    "Utilities & Transit" : 15
    "Savings" : 15
    "Fun" : 10
```

Adding `showData` prints each raw value next to its slice for quick comparisons.

---

## 13. XY Chart (`xychart-beta`) — Bar & Line Comparisons

**Best for:** plotting numbers across categories or months directly in Markdown.

```mermaid
xychart-beta
    title "Steps Walked per Weekday (thousands)"
    x-axis ["Mon", "Tue", "Wed", "Thu", "Fri"]
    y-axis "Steps (k)" 0 --> 12
    bar [6, 8, 5, 10, 7]
```

Turns simple tables into readable bar or line charts with zero external images.

---

## 14. User Journey (`journey`) — Experience & Pain Points

**Best for:** walking through an everyday experience and scoring how smooth each step feels.

```mermaid
journey
    title Visiting a Coffee Shop
    section Arrival
      Find parking: 2: Driver
      Join short line: 4: Customer
    section Order
      Pick a drink: 5: Customer
      Pay by tap: 5: Customer, Barista
    section Enjoy
      Grab seat & sip: 5: Customer
```

Scores run from `1` (frustrating) to `5` (great), highlighting where friction happens (`Find parking`).

---

## 15. Requirement Diagram (`requirementDiagram`) — Rules & Checks

**Best for:** linking a rule or goal directly to the item that satisfies or verifies it.

```mermaid
requirementDiagram

    requirement road_safety {
        id: 1
        text: Bike must have front light at night
        risk: High
        verifymethod: Inspection
    }

    element led_light {
        type: equipment
    }

    led_light - satisfies -> road_safety
```

Connects *what* must be true directly to *what* fulfills it.

---

## 16. C4 Context Diagram (`C4Context`) — Big-Picture Boundaries

**Best for:** zooming way out to show a person, a service, and the outside helpers it relies on.

```mermaid
C4Context
    title Local Bakery Ordering System
    Person(customer, "Customer", "Orders cakes online")
    System(shop, "Bakery Website", "Takes orders and sends updates")
    System_Ext(pay, "Payment App", "Processes card payments")
    Rel(customer, shop, "Places order", "Web")
    Rel(shop, pay, "Charges card", "HTTPS")
```

Focuses strictly on people, boundaries, and interactions without cluttering the picture with inner details.

---

## 17. Sankey Diagram (`sankey-beta`) — Flow Amounts

**Best for:** visualizing how a total splits and flows into smaller buckets.

```mermaid
sankey-beta

Monthly Income,Needs,50
Monthly Income,Wants,30
Monthly Income,Savings,20
Needs,Rent,35
Needs,Groceries,15
```

Band thickness scales with quantity so the biggest slices jump off the screen immediately.

---

## 18. Architecture Diagram (`architecture-beta`) — Grouped Components

**Best for:** neat boxed icons showing how parts connect inside a clear boundary.

```mermaid
architecture-beta
    group home(cloud)[SmartHome]

    service router(server)[Router] in home
    service hub(server)[HomeHub] in home
    service storage(database)[Backup] in home

    router:R -- L:hub
    hub:R -- L:storage
```

Connects named icons inside a boundary group using explicit sides (`:R`, `:L`, `:T`, `:B`). *(Note: `architecture-beta` requires **Mermaid v11.1+** — older v10 previewers will show a parse error.)*

---

# Part 2: Spatial Layout Patterns (Compact Flow Shapes)

Use these layout archetypes (distilled from `tools/Visual_Patterns_Dictionary.md`) when a plain flowchart gets too wide, skinny, or tangled.

## 19. 2×2 S-Shape (`block-beta columns 3`) — Compact 4-Step Flow

**Best for:** folding a 4-step linear pipeline into two neat rows so text stays large and readable.

```mermaid
block-beta
    columns 3
    S1(["1. Start"]) space S2["2. Check"]
    space space space
    S4["4. Done"] space S3["3. Process"]

    S1 -- "Forward" --> S2
    S2 -- "Proceed" --> S3
    S3 -- "Deliver" --> S4
```

Reverse the bottom row (`S4` left, `S3` right) so arrows snake in a true S-shape instead of crisscrossing.

---

## 20. Lateral Decision Split (`curve: 'stepAfter'`) — Clean Side Exits

**Best for:** yes/no branching where branches leave cleanly from the left/right edges instead of crowded diagonal bottom arrows.

```mermaid
%%{init: {'flowchart': {'curve': 'stepAfter'}}}%%
flowchart TD
    Q{"Meets criteria?"}
    NO["Fallback Action"]
    YES["Primary Action"]

    Q -->|"No"| NO
    Q -->|"Yes"| YES
```

---

## 21. Validation Loop & Quarantine Sink — Quality Gate

**Best for:** dead-letter queues, retry/repair flows, and data quality gates.

```mermaid
flowchart LR
    RAW["Input"] --> GATE{"Valid?"}
    GATE -->|"Pass"| CLEAN["Approved Output"]
    GATE -->|"Fail"| QUAR["Quarantine"]
    QUAR -.->|"Fix"| REPAIR["Repair"]
    REPAIR -.->|"Resubmit"| RAW
```

---

## 22. Cause → Mechanism → Fix — Troubleshooting Trio

**Best for:** post-mortems, runbooks, and anti-pattern notes in strictly 3 boxes.

```mermaid
flowchart LR
    SYM["Observed Symptom"] --> CAUSE["Root Cause"] --> FIX["Resolution"]
```

---

## 23. Hourglass Funnel & Disperse — Many-to-One-to-Many

**Best for:** multiple inputs converging into one shared engine, then fanning out to several outputs.

```mermaid
flowchart TB
    subgraph IN ["1. Intake"]
        direction LR
        A["Stream A"]
        B["Batch B"]
        C["Event C"]
    end
    CORE{{"Central Engine"}}
    subgraph OUT ["2. Targets"]
        direction LR
        T1["Analytics"]
        T2["Archive"]
        T3["API Cache"]
    end
    A & B & C --> CORE
    CORE --> T1 & T2 & T3
```

---

## 24. Parallel Fan-Out & Convergence — Split-Apply-Merge

**Best for:** one dispatcher splitting work across parallel lanes and recombining into a single output.

```mermaid
flowchart TB
    SRC["Incoming Item"] --> DISP{{"Dispatcher"}}
    subgraph LANES ["Parallel Lanes"]
        direction LR
        L1["Lane A"]
        L2["Lane B"]
        L3["Lane C"]
    end
    COLL["Collector"] --> SINK["Unified Output"]
    DISP --> L1 & L2 & L3
    L1 & L2 & L3 --> COLL
```

---

## 25. Boundary Gateway & Enclave — Protected Zone

**Best for:** firewalls, private endpoints, or inspection gates shielding an internal zone.

```mermaid
flowchart TB
    EXT["External Caller"] --> GATE{{"Boundary Gate"}}
    subgraph ZONE ["Protected Zone"]
        direction LR
        FRONT["Front Interface"] --> CORE["Internal Core"]
    end
    GATE -->|"Verified"| ZONE
```

---

## 26. Active-Standby Redundancy — Mirrored Failover Pair

**Best for:** high-availability pairs sharing synchronized state.

```mermaid
flowchart TD
    R{{"Traffic Dispatcher"}}
    subgraph PAIR [" "]
        direction LR
        ACT["Unit A (Active)"]
        STB["Unit B (Standby)"]
    end
    STATE[("Shared State")]
    R ==>|"Active"| ACT
    R -.->|"Failover"| STB
    ACT <-->|"Sync"| STB
    ACT --> STATE
    STB -.-> STATE
```

---

*(Newer experimental types in `mermaid-js/mermaid` that may lag on some renderers: `packet-beta`, `kanban`, `treemap-beta`, `radar-beta`, `treeview`, `agentflow`, `ishikawa`, `eventmodeling`, and `zenuml`.)*
