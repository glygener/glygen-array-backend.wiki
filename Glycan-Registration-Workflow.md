```mermaid
flowchart TD
    A(["Add Glycan"])
    A --> T{Input Type}
    T --> |Composition| C[Convert to WURCS]
    T --> |GWS| C[Convert to WURCS]
    T --> |GlycoCT| C[Convert to WURCS]
    T --> |Wurcs| V
    C --> V[Validate]
    V --> W[Standardized WURCS]
    W --> G{"Retrieve GlyTouCan Id"}
    G --> |API Failure| AA{"Retrieve GlyTouCan Id using Alternate API"}
    AA --> S
    G --> |No GlyToucan|R["Register Glycan"]
    G --> |GlyTouCan ID| S["Add Glycan to Repository"]
    R --> S
```