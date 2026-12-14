# FreeRTOS V10.5.1 Port & Cyclic Scheduler for Infineon AURIX™ TC222L (TC2xx)

![Target](https://shields.io)
![Core](https://shields.io)
![RTOS](https://shields.io)
![IDE](https://shields.io)
![License](https://shields.io)

## Overview

Official FreeRTOS examples provided on the Infineon Developer Portal target the **AURIX™ TC3xx** family (`TC1.6.2P`), leaving **TC2xx (`TC1.6E`)** microcontrollers without an out-of-the-box RTOS port.

This repository provides a **hardware-verified FreeRTOS V10.5.1 port** for the **Infineon SAK-TC222L-16F133N**, built using **AURIX™ Development Studio (ADS)** and the **TASKING VX-Toolset**. It includes a deterministic **Rate-Monotonic cyclic task scheduler** (`1 ms`, `10 ms`, `100 ms`, `1000 ms`) designed for automotive ECU applications, verified in both **live debug mode** and **standalone cold-boot flash mode**.

---

## Key Porting Changes (TC3xx → TC22x)

Adapting the official TC3xx FreeRTOS port to the TC222L (`TC22A` iLLD) required resolving several critical hardware and memory-map differences:

| Subsystem | TC3xx Reference Port | TC222L (TC2xx) Port Implementation |
| :--- | :--- | :--- |
| **Core Architecture** | TriCore `TC1.6.2P` | TriCore `TC1.6E` (`__CPU__=tc22x`) |
| **System Timer (`STM0`) Base** | `0xF0001000` | `0xF0000000` (`MODULE_STM0`) |
| **STM0 Clock Frequency** | `100 MHz` | `66.5 MHz` (`f_SYS / 2` at `133 MHz` CPU clock), queried dynamically via `IfxStm_getFrequency()` |
| **STM0 Compare Window** | Partial bitmask (`MSTART0=6, MSIZE0=14`) | Full 32-bit compare (`MSTART0=0, MSIZE0=31`) + signed rollover catch-up loop |
| **Debug Halt Behavior** | Unconfigured (`configTICK_STM_DEBUG` mismatch) | `MODULE_STM0.OCS.U = 0x12000000UL` (freezes `STM0` cleanly when debugger suspends CPU) |
| **Interrupt Router (`SRC`)** | TC3xx `SRC` offsets (`0xF0038990` / `0xF0038300`) | TC22A iLLD registers: `MODULE_SRC.STM.STM[0].SR0` (Tick) & `MODULE_SRC.GPSR.GPSR[0].SR0` (Context Switch) |
| **Task Yield Mechanism** | `__syscall(0)` trap frame walk | Direct `GPSR0` software interrupt trigger (`portYIELD_FROM_ISR(1)`) for zero-frame-depth context switching |
| **Standalone Cold Boot** | Debugger-assisted PC entry | Valid `BootModeHeader_0` (`0x80000000`) & `BootModeHeader_1` (`0x80020000`) with `STADBM = 0x80000020` and IEEE 802.3 CRC32 |

---

## Hardware & Pinout Configuration

* **Target Microcontroller:** Infineon `SAK-TC222L-16F133N` (133 MHz CPU, 1 MB PFLASH0, 88 KB DSPR0)
* **Compiler / Toolchain:** TASKING VX-Toolset for TriCore (included with AURIX™ Development Studio)

| Peripheral / Pin | TC222L Assignment | Configuration | Function |
| :--- | :--- | :--- | :--- |
| **Status LED** | **Port 02, Pin 0 (`P02.0`)** | Push-Pull Output, Active Low | Visual heartbeat / task execution indicator |
| **OS Tick Timer** | **`STM0` Comparator 0** | `1 ms` periodic tick, Priority `2` | Drives `xTaskIncrementTick()` |
| **Context Switch IRQ** | **`GPSR0` SR0** | Software-triggered IRQ, Priority `1` | Executes `vPortSystemContextHandler()` (`PCXI`/`FCX` CSA switch) |
| **CSA Memory Pool** | **`dsram0` (`0x70013C00`–`0x70015C00`)** | `8 KB` (128 CSAs, 64-byte aligned) | Hardware TriCore Context Save Areas |

---

## Software Architecture & Project Structure

```text
TC222_RTOS/
├── Cpu0_Main.c                                 # Watchdog init, LED setup, scheduler launch
├── App/
│   ├── App_Scheduler.h                         # Cyclic periods, priorities, and runnable prototypes
│   └── App_Scheduler.c                         # Rate-Monotonic periodic tasks (1ms / 10ms / 100ms / 1000ms)
├── iLED/
│   ├── iLed.h                                  # GPIO LED driver interface
│   └── iLed.c                                  # P02.0 push-pull control (initLed, LedON, LedOFF, LedToggle)
├── Configurations/
│   ├── FreeRTOSConfig.h                        # TC222L FreeRTOS configuration (133 MHz CPU, 66.5 MHz STM, 1 kHz tick)
│   ├── Ifx_Cfg.h                               # iLLD hardware configuration
│   └── Debug/sync_on_halt.c                    # OCDS debug synchronization
├── OS/FreeRTOS/
│   ├── tasks.c, queue.c, list.c, timers.c ...  # FreeRTOS V10.5.1 core kernel
│   └── portable/
│       ├── MemMang/heap_1.c                    # Static-like deterministic heap allocator
│       └── Tasking/TC2xx/
│           ├── portmacro.h                     # TriCore SFR macros, critical sections, GPSR0 yield
│           └── port.c                          # CSA stack init, STM0 tick ISR, context switch handler
├── Libraries/
│   └── iLLD/TC22A/                             # Infineon TC22A Low-Level Drivers & Startup (IfxCpu_CStart0.c)
└── Lcf_Tasking_Tricore_Tc.lsl                  # TASKING linker script (BMHD0/1, vector tables, CSA, DSPR0)
```

---

## Cyclic Task Scheduler Design

To support multi-rate automotive workloads without timing drift, `Src/App_Scheduler.c` implements a **Rate-Monotonic Priority** schedule using `vTaskDelayUntil()`:

| RTOS Task | Period | Priority | Stack Size | Purpose / Runnables |
| :--- | :--- | :--- | :--- | :--- |
| `vTask_1ms` | `1 ms` | `6` (Highest) | `256` words | Fast control loops & high-frequency signal processing (`Runnable_Task1..3`) |
| `vTask_10ms` | `10 ms` | `5` | `256` words | Medium-rate periodic signals & state machines (`Runnable_Task4..5`) |
| `vTask_100ms` | `100 ms` | `4` | `256` words | Slow cyclic monitoring & housekeeping (`Runnable_Task6`) |
| `vTask_1000ms` | `1000 ms` | `3` (Lowest) | `256` words | Background tasks & status LED heartbeat (`Runnable_Task7..8`) |

---

## How to Build & Flash

### 1. Import & Build in AURIX™ Development Studio
1. Open **AURIX™ Development Studio**.
2. Select **File → Import → General → Existing Projects into Workspace** and browse to the `TC222_RTOS` directory.
3. Right-click the project and select **Build Project** (`TriCore Debug (TASKING)` or `TriCore Release (TASKING)`).
4. Verify the console reports **0 errors** and generates `TC222_RTOS.elf` and `TC222_RTOS.hex`.

### 2. Run in Debug Mode
1. Connect your TC222L board via **miniWiggler / DAP**.
2. Click **Debug** to flash `TC222_RTOS.elf` and halt at `core0_main()`.
3. Click **Resume (F8)** to run freely. You can pause and resume at any time—`STM0` automatically suspends during debug halts and resumes without losing ticks.
4. Add `g_SchedStats` and `testTick` to the **Expressions** view to observe real-time execution counters (`1000` ticks/sec).

### 3. Standalone Flash (Cold Boot Without Debugger)
1. Open **Infineon MemTool** (or your standalone programmer) and load `TC222_RTOS.hex`.
2. Erase and program **PFLASH0 (`0x80000000`)**.
3. Disconnect the debugger cable and power-cycle the board (or press **PORST**).
4. The BootROM validates `BootModeHeader_0` at `0x80000000`, jumps to `_START` (`0x80000020`), initializes the PLL (`133 MHz`), and starts the FreeRTOS scheduler automatically.

---

## Verification Summary

* **Free-Run Debug Mode:** Confirmed continuous execution across all four cyclic tasks (`1 ms`, `10 ms`, `100 ms`, `1000 ms`) with `testTick` incrementing at `1 kHz`.
* **Debug Pause / Resume Stability:** Verified zero tick-timer stalls or rollover lockups after repeated debugger halts and resumes.
* **Standalone Flash Cold Boot:** Verified deterministic startup and LED operation after power-cycling with no debugger attached.

---

## Future Roadmap
* **ISO 26262 Functional Safety Extension:** Hardware TriCore MPU (`PRS0`/`PRS1`) User-1 task spatial isolation, 100% static allocation (`configSUPPORT_DYNAMIC_ALLOCATION = 0`), `STM0` Worst-Case Execution Time (WCET) deadline monitoring, and hardware Watchdog Alive Supervision.

---

## License
* **FreeRTOS Kernel & Portable Layer (`OS/FreeRTOS/`):** Licensed under the [MIT License](https://opensource.org).
* **Infineon iLLD & Application Files:** Licensed under the [Boost Software License 1.0](https://boost.org).

