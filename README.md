
# Sentinel++ Design & Development Document — v1.0

## 1.0 Project Charter

### 1.1 Problem Statement

Current open-loop automation scripts are fragile and unreliable due to:

* **Imprecision:** Rely on hardcoded coordinates or simple text matching, failing in dynamic or complex UIs.
* **No Error Handling:** Actions continue blindly on failure, causing cascading faults.
* **No Verification:** No mechanism to verify success or impact of executed actions.

### 1.2 Solution: The *Sentinel++* Architecture

A complete ground-up rewrite introducing a *closed-loop*, perception-driven automation agent that:

| Capability              | Description                                                                                          |
| ----------------------- | ---------------------------------------------------------------------------------------------------- |
| **Sees & Understands**  | Fuses *ground truth* (UIA), *visual geometry* (YOLO), and *text* (OCR) into a unified “world model.” |
| **Acts with Precision** | Uses an *Augmented UI Overlay* for visual target lock before executing actions.                      |
| **Verifies Everything** | Executes a *Propose–Confirm–Act–Verify* loop for every interaction.                                  |
| **Self-Healing**        | Detects failure and triggers *contingency plans* (e.g., keyboard fallback).                          |

### 1.3 Key Objectives (OKRs)

| Objective                                 | Key Results                                                                                                                                                         |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1. Achieve >99.9% Action Precision**    | - Implement Input Triad (UIA, YOLO, OCR) and Fusion Engine (F-Core).<br>- Build Augmented UI Overlay.<br>- Implement N-Verify Loop for every click/type.            |
| **2. Transactional & Self-Healing Agent** | - FSM with Plan → Preconfirm → Lock-In → Execute → Verify → Commit/Rollback.<br>- Differential Validation (before/after diff).<br>- Contingency Intelligence layer. |
| **3. High-Performance, Real-Time System** | - Sentinel Eye watchdog at 120 Hz.<br>- Perception pipeline latency < 80 ms.<br>- Self-learning Experience Table.                                                   |

---

## 2.0 Core Architecture: Sentinel++

A modular, service-based system orchestrated by a central **Finite State Machine (FSM)**.

### 2.1 FSM Overview

Each user objective flows through a strict verification-driven process monitored by the **Sentinel Eye** (120 Hz watchdog).
The FSM transitions through:
`PLAN → PRECONFIRM → LOCK-IN → EXECUTE → VALIDATE → COMMIT / ROLLBACK`

*(Refer to flow diagram in documentation or internal wiki for visualization.)*

### 2.2 Core Component Breakdown

| Component         | Module               | Description                                             |
| ----------------- | -------------------- | ------------------------------------------------------- |
| **Input Triad**   | `UIA_Service`        | Ground truth handles from OS (Model 0).                 |
|                   | `YOLO_Service`       | Visual geometry detection (Model 1).                    |
|                   | `OCR_Service`        | Text extraction (Model 2).                              |
| **Fusion Engine** | `Perception_Service` | F-Core — fuses Triad data into a unified “Master List.” |
| **FSM Core**      | `Sentinel_FSM`       | Manages lifecycle states and transitions.               |
| **Controller**    | `Control_Service`    | Executes human-like inputs (mouse/keyboard).            |
| **Overlay**       | `Overlay_Service`    | Augmented visual feedback window.                       |
| **Watchdog**      | `Watchdog_Service`   | 120 Hz delta monitor for ABORT interrupts.              |
| **LLM**           | `LLM_Service`        | Strategic planner (plan, confirm, assess).              |
| **Memory**        | `Experience_DB`      | Logs actions, outcomes, and self-optimizes.             |

---

## 3.0 Key Data Structures

### 3.1 `Element.json` — Fused Object

Output of the *F-Core* (Perception_Service).

```json
{
  "id": "uia-1a2b",
  "label": "Save",
  "type": "Button",
  "source": "UIA_fused_OCR",
  "bbox": [100, 50, 180, 80],
  "center": [140, 65],
  "is_enabled": true,
  "is_focused": false,
  "confidence_score": 0.98,
  "temporal_id": "element_12"
}
```

### 3.2 `Plan.json` — Strategist Output

```json
{
  "objective": "Save the file and close the app.",
  "main_plan": [
    {
      "step": 1,
      "action": "propose_click",
      "target_id": "uia-1a2b",
      "label": "Save",
      "reason": "To save the current file."
    },
    {
      "step": 2,
      "action": "propose_click",
      "target_id": "yolo-3c4d",
      "label": "Close Icon (X)",
      "reason": "To close the application."
    }
  ],
  "contingency_plan_for": {
    "uia-1a2b": {
      "priority": 1,
      "action": "press_keys",
      "keys": ["ctrl", "s"],
      "reason": "Click failed — using Save hotkey."
    },
    "yolo-3c4d": {
      "priority": 1,
      "action": "press_keys",
      "keys": ["alt", "f4"],
      "reason": "Click failed — using Close hotkey."
    }
  }
}
```

---

## 4.0 Core Module Specifications

All new modules reside under:

```
operate/services/
```

| File                      | Purpose               | Key Functions                                                                       |
| ------------------------- | --------------------- | ----------------------------------------------------------------------------------- |
| **perception_service.py** | Fuses UIA, YOLO, OCR  | `get_fused_state()` → async parallel run<br>`_fuse_data()` → merge + track elements |
| **uia_service.py**        | UI ground truth       | `get_uia_tree()` — return element tree                                              |
| **yolo_service.py**       | Visual detector       | `detect_visual_elements()` — run YOLOv8                                             |
| **ocr_service.py**        | Text extractor        | `get_all_text()` — run OCR full-screen                                              |
| **overlay_service.py**    | Augmented UI          | `draw_overlay()`, `clear_overlays()`                                                |
| **control_service.py**    | Input simulation      | `intelligent_move()`, `mouse_down/up()`, `press_keys()`                             |
| **watchdog_service.py**   | Screen change monitor | `run()`, `_check_for_change()`, `send_interrupt()`                                  |
| **llm_service.py**        | LLM-driven reasoning  | `get_strategic_plan()`, `confirm_proposal()`, `assess_impact()`                     |

---

## 5.0 FSM Core Logic

> Full definitions in Section 7.0.

State transitions:

```
PLAN → PRECONFIRM → LOCK-IN → EXECUTE → VALIDATE → COMMIT
                              ↘
                              ROLLBACK → PLAN (retry or fail)
```
```
[User Objective]
       |
       v
[Sentinel FSM: PLAN]
       |
       +-----> [Sentinel Eye (120Hz Watchdog Thread)] --(ABORT)--> [PLAN]
       |
       v
[Perception Service (F-Core)]
       |
  [Run in Parallel]
  +--> [UIA_Service (Model 0)]
  +--> [YOLO_Service (Model 1)]
  +--> [OCR_Service (Model 2)]
       |
       v
[Fused "Master List" JSON]
       |
       v
[LLM_Service (Strategist)] -> [Plan.json]
       |
       v
[FSM: PRECONFIRM] -> [Overlay_Service: draw_overlay()]
       |
       v
[Take Screenshot 2 (with overlay)]
       |
       v
[LLM_Service: confirm_proposal(SS_2)]
       |
 (YES) v
[FSM: LOCK-IN] -> (Check Sentinel Eye for ABORT)
       |
 (OK)  v
[FSM: EXECUTE] -> [Control_Service: intelligent_move(), mouse_down(), mouse_up()]
       |
 (Action) v
[Take Screenshot 3, 4 (Hover, Press)] -> (Internal Micro-Verification)
       |
       v
[FSM: VALIDATE] -> [Take Screenshot 5 (Result)]
       |
       v
[Perception_Service.get_fused_state(SS_5)] -> [Generate Diff Report]
       |
       v
[LLM_Service: assess_impact(diff_report)]
       |
+-(SUCCESS)--> [FSM: COMMIT] -> [Experience_DB: Log Success] -> [PLAN]
|
+-(FAILURE)--> [FSM: ROLLBACK] -> [Experience_DB: Log Fail] -> [Load Contingency Plan] -> [PRECONFIRM]

```
---

## 6.0 Implementation Plan (Sprints)

| Sprint | Weeks | Deliverables                                             |
| ------ | ----- | -------------------------------------------------------- |
| **1**  | 1–2   | FSM skeleton, service directory, Control + LLM services. |
| **2**  | 3–4   | Input Triad: UIA, YOLO, OCR + dataset training.          |
| **3**  | 5–6   | Fusion Engine + Overlay Service.                         |
| **4**  | 7–8   | FSM logic (Plan → Execute).                              |
| **5**  | 9–10  | Validation, Commit, Rollback, Watchdog integration.      |
| **6**  | 11–12 | Contingency Intelligence + Experience DB learning.       |

---

## 7.0 FSM State Definitions

| State          | Purpose                                                 | Key Transition            |
| -------------- | ------------------------------------------------------- | ------------------------- |
| **PLAN**       | Capture environment, run perception, call LLM for plan. | → PRECONFIRM              |
| **PRECONFIRM** | Verify overlay target via LLM + UIA parity.             | → LOCK-IN / ROLLBACK      |
| **LOCK-IN**    | Check for environment change (Watchdog).                | → EXECUTE / PLAN          |
| **EXECUTE**    | Perform action, run micro-verification (hover/press).   | → VALIDATE                |
| **VALIDATE**   | Compare before/after, assess with LLM.                  | → COMMIT / ROLLBACK       |
| **COMMIT**     | Log success, continue next step.                        | → PRECONFIRM / END        |
| **ROLLBACK**   | Execute contingency or replan.                          | → PRECONFIRM / PLAN / END |

---

## 8.0 Performance Targets

* **Perception latency:** ≤ 80 ms
* **Watchdog frequency:** 120 Hz
* **Action success rate:** > 99.9%
* **UI diff accuracy:** > 98% consistency between frames

---

## 9.0 Deliverables

* Fully modular `operate/` directory with service-based architecture.
* Self-verifying automation pipeline with LLM-guided intelligence.
* Experience-driven self-optimization for future tasks.

