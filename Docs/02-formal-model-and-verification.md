# Task 2: Formal Modeling and Behavioral Verification

## 2.1 System States & State-Transition Table

**Identified States:** `REQUESTED`, `ACCEPTED`, `READY_FOR_DISPATCH`, `DISPATCHED`, `EXCEPTION`

```mermaid
stateDiagram-v2
    [*] --> REQUESTED : createRequest(details) [valid]
    REQUESTED --> ACCEPTED : acceptParcel(parcelID) [intact]
    REQUESTED --> EXCEPTION : reportDamage(parcelID)
    ACCEPTED --> READY_FOR_DISPATCH : assignCollectionPoint(parcelID, cpID) [cp Available & activeReq == 1]
    ACCEPTED --> EXCEPTION : reportDamage(parcelID)
    READY_FOR_DISPATCH --> DISPATCHED : dispatchParcel(parcelID) [cp Available & !damaged]
    READY_FOR_DISPATCH --> EXCEPTION : cpUnavailable(cpID) / reportDamage(parcelID)
    DISPATCHED --> [*]
