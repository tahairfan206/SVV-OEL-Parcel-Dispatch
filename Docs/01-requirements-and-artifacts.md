# Task 1: Requirement Analysis and Verification Artifact Preparation

## 1.1 System Requirements Specification

| Req ID | Requirement Statement | Priority |
| :--- | :--- | :--- |
| **REQ-01** | The system shall allow authenticated staff members to create a parcel dispatch request only when valid sender details (name, phone, address), recipient details (name, phone, address), and parcel weight are provided. | High |
| **REQ-02** | The system shall allow an authorized staff member to transition a parcel request status from `REQUESTED` to `ACCEPTED` after verifying physical parcel receipt and package integrity. | High |
| **REQ-03** | The system shall allow staff to assign an `ACCEPTED` parcel to an active collection point, provided the parcel is not currently assigned to any other active dispatch request. | High |
| **REQ-04** | The system shall restrict dispatch execution and confirmation generation strictly to parcels in the `READY_FOR_DISPATCH` state. | Critical |
| **REQ-05** | The system shall immediately transition a parcel to the `EXCEPTION` state, log the incident reason, and block dispatch operations if the parcel is reported `Damaged` or its assigned collection point becomes `Unavailable`. | Critical |
| **REQ-06** | The system shall generate and issue a unique, timestamped dispatch confirmation receipt upon successful transition of a parcel to the `DISPATCHED` state. | Medium |

---

## 1.2 Requirement Defect Log

| Defect ID | Req ID | Description | Defect Category | Severity | Suggested Correction |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **DEF-01** | `REQ-01` | The phrase *"valid sender details... and parcel weight"* does not define acceptable weight boundaries (min/max kg) or phone number formatting rules. | Ambiguity / Incompleteness | Major | Specify exact validation rules: weight must satisfy $0.05\text{ kg} \le w \le 50.0\text{ kg}$, and phone numbers must match E.164 format. |
| **DEF-02** | `REQ-02` | *"Verifying physical parcel receipt and package integrity"* describes a manual human check without specifying how the system verifies or records that check. | Unverifiability | Minor | Require the staff member to explicitly check an `"Integrity Verified"` boolean flag and scan the parcel barcode before `ACCEPTED` is permitted. |
| **DEF-03** | `REQ-05` | Does not specify recovery behavior or next steps after a parcel enters `EXCEPTION` (e.g., whether re-routing is allowed if the point is `Unavailable` vs. locked if `Damaged`). | Incompleteness | Major | Add sub-rules: if `EXCEPTION` is triggered by an `Unavailable` collection point, allow reassignment to an active point; if triggered by `Damaged`, lock the parcel for return/claim. |
| **DEF-04** | `REQ-03` | Does not explicitly define what constitutes an *"active dispatch request"* (e.g., whether `EXCEPTION` counts as active or closed). | Ambiguity | Major | Define *"active dispatch request"* in the glossary as any request in `REQUESTED`, `ACCEPTED`, or `READY_FOR_DISPATCH` states. |

---

## 1.3 Verification Artifact Register

| Artifact ID | Artifact Name | Version | Owner | Status | Change Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **ART-01** | Parcel Dispatch System Requirements Specification (SRS) | `v1.1` | V&V Lead | Baselined | Initial draft updated after static review (`DEF-01` to `DEF-04` logged). |
| **ART-02** | Behavioral State-Transition & Formal Model | `v1.0` | Formal Methods Eng. | Approved | Added 5 core states, transition guards, Hoare pre/postconditions, and invariants. |
| **ART-03** | Requirements Defect & Review Log | `v1.1` | QA Analyst | Active | Recorded 4 static analysis defects found during Task 1 requirement inspection. |
| **ART-04** | Release Validation Checklist & CI Evidence Register | `v1.0` | Release V&V Eng. | Verified | Linked 8 user-level test cases to automated CI pipeline execution logs. |

---

## 1.4 Domain Glossary

* **Accepted:** A verified state indicating that a parcel request has passed data validation, the physical package has been received by staff, and no damage was detected at intake.
* **Active Dispatch Request:** Any dispatch record associated with a parcel whose current lifecycle state is `REQUESTED`, `ACCEPTED`, or `READY_FOR_DISPATCH`.
* **Collection Point:** A designated physical hub, locker, or courier staging facility where accepted parcels are consolidated prior to transit.
* **Dispatched:** A terminal operational state confirming that a parcel has left the collection point in transit and a formal dispatch confirmation has been issued.
* **Damaged:** An exception condition indicating physical compromise to a parcel's packaging or contents, prohibiting transit and forcing the parcel into the `EXCEPTION` state.
* **Unavailable:** An operational status of a collection point (due to capacity overflow, closure, or system outage) that prevents new parcel assignments or dispatches from that location.
