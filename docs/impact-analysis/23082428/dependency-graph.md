```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#000000", "primaryColor": "#002c50", "primaryTextColor": "#9acbfa", "primaryBorderColor": "#10456b", "lineColor": "#a0a0a0", "edgeLabelBackground": "#000000", "fontFamily": "Arial"}}}%%
flowchart TD
    A("TradeRouteInputPanel:<br/>Destination Selector (SIS)")
    B("Player.getColonyList()")
    C("Colony.getName()")
    D("Settlement.getName()")
    E("FreeCol.getLocale()")
    F("addSelectedStops()")
    G("DestinationCellRenderer")

    A --> L1(["Gets colony list"]) --> B
    A --> L2(["Sort comparator"]) --> C
    C --> L3(["Inherited method"]) --> D
    A --> L4(["Gets locale for sorting"]) --> E

    A -.-> L5(["Retest selection behaviour"]) -.-> F
    A -.-> L6(["Retest displayed labels"]) -.-> G

    classDef entity fill:#002c50,stroke:#10456b,color:#9acbfa,stroke-width:1px,rx:24,ry:24;
    classDef relation fill:#00111f,stroke:#10456b,color:#9acbfa,stroke-width:1px;
    class A,B,C,D,E,F,G entity;
    class L1,L2,L3,L4,L5,L6 relation;
```