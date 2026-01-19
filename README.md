# Interrupt-Driven LED Pattern Controller (STM32)

**Status:** Completed and hardware-validated | STM32F446RE  
**Project Type:** Self-designed, interrupt-driven embedded system

---

## What It Does
An **interrupt-driven LED pattern controller** built to demonstrate how **external interrupts and timer interrupts** can be combined to generate **deterministic, non-blocking behavior**.

- Button presses cycle through predefined LED modes
- Mode changes are handled via **EXTI**
- LED patterns are executed via **TIM2**
- No blocking delays, no polling loops
- Timing behavior is fully deterministic

The project focuses on separating **interrupt-driven event handling** from **time-based execution**, mirroring real embedded firmware design patterns.

---

## System Architecture
- **MCU:** STM32F446RE (Nucleo)
- **Input:** Push button (GPIO + EXTI)
- **Output:** LED (GPIO)
- **Timing:** TIM2 periodic interrupt
- **Debug:** ST-Link

---

## Implemented Modes
The system cycles through the following modes on each button press:

- **OFF** — LED permanently off  
- **ON** — LED permanently on  
- **SINGLE BLINK** — periodic single blink  
- **DOUBLE BLINK** — two quick blinks followed by a pause  
- **TRIPLE BLINK** — three quick blinks followed by a pause  

Each pattern is implemented using counters and state tracking rather than delays.

---

## Software Design

### Two-Level State Architecture

#### 1. System Mode (Interrupt-Driven)
```c
MODE_OFF
MODE_ON
MODE_SINGLE_BLINK
MODE_DOUBLE_BLINK
MODE_TRIPLE_BLINK
```

- Updated **only** inside the EXTI callback  
- Contains no timing or LED control logic  
- Ensures deterministic and atomic mode transitions  

---

#### 2. Blink Execution State (Time-Driven)
```c
PAUSE
BLINKING
```

- Active only in blink modes  
- Driven **only** by TIM2  
- Controls *when* blinking occurs, not *which* mode is active  

This naturally forms a **hierarchical state machine**, even without a formal FSM framework.

---

## Interrupt Responsibility Model

| Interrupt | Responsibility |
|----------|----------------|
| **EXTI** | Update system mode and reset state |
| **TIM2** | Execute LED behavior over time |

EXTI never toggles the LED.  
TIM2 owns all LED behavior.

---

## Timing Model
- TIM2 provides a fixed time base  
- `tickCounter` tracks elapsed time  
- `blinkCounter` tracks pattern progress  

Changing blink speed or pause duration requires modifying constants only, not logic.

---

## Key Engineering Decisions

### Interrupt-Driven Mode Switching
Button presses update **state only**, never behavior directly.

**Takeaway:** Interrupts change state; timer-driven logic acts on state.

---

### Single Point of Output Control
All LED writes occur from a single location inside the timer ISR.

**Takeaway:** Clear peripheral ownership prevents race conditions and undefined behavior.

---

### Explicit State Reset
On every mode transition:
- Counters are reset  
- LED state is cleared  
- Sub-state is reinitialized  

This prevents state leakage and ghost behavior.

---

## What I Learned
- How to design non-blocking, interrupt-driven systems  
- Proper ISR responsibility boundaries  
- How timers act as time bases, not delay mechanisms  
- How hierarchical behavior emerges in real firmware  
- How to debug hardware vs logic issues methodically  

---

## Limitations
- No automatic mode timeout  
- No button debouncing  
- Single LED output  

These limitations were intentional to keep focus on **interrupt architecture and timing behavior**.

---

## Possible Extensions
- Add mode timeout / automatic state decay  
- Implement timer-based debouncing  
- Add UART-based control or diagnostics  
- Generalize the blink engine for arbitrary patterns  

---

## Tools & Environment
- STM32CubeIDE  
- STM32 HAL  
- Linux development environment  
- Git & GitHub for version control  

---

## Repository Structure
```
Interrupt_Driven_LED_Pattern_Controller/
├── Core/
│   ├── Src/
│   └── Inc/
├── README.md
└── ...
```

---

## Status
Completed and tested on hardware.
