---
title: Embedded C Programming — CMEEE
---

# Embedded C Programming: foundations

**CMEEE Engineering Community · Omdurman Islamic University**

Learn portable C11 using short, well-commented exercises modeled on embedded systems. All examples execute on a normal computer with simulated ADC samples and register values. This course teaches firmware thinking without assuming a particular microcontroller, compiler vendor, or board.

**Duration:** 12–18 hours. **Prerequisites:** basic computer use; Arduino Basics is helpful but optional.  
**Download:** [All ten standalone C programs](embedded-c-examples.zip). Extract the archive into a folder. The programs below are also shown in full.

## Setup

Install a C compiler supporting C11 (GCC or Clang) and a text editor. On Windows, use a GCC toolchain or WSL; on macOS, Clang may already be available with developer tools; on Linux, use the distribution's compiler package. In a terminal inside the extracted folder, confirm `gcc --version` or `clang --version`.

Compile one file at a time:

```sh
gcc -std=c11 -Wall -Wextra -Wpedantic lesson01_hello.c -o lesson01
./lesson01
```

On Windows PowerShell with GCC, use `-o lesson01.exe` and run `.\lesson01.exe`. If using Clang, replace `gcc` with `clang`. A clean build is a useful baseline but does not prove behavior; run test cases too.

## What you will learn

- Compilation, data types, arithmetic, decisions, loops and arrays.
- Functions, tests, pointers, structs and enums.
- Bit manipulation with a virtual register.
- Fixed-size buffers and explicit state transitions.
- Boundary conditions and safe, reviewable firmware-style code.

## Important boundaries

The examples are standard hosted C, not Arduino sketches. Do not access real hardware registers until you study your target datasheet, toolchain, startup code, linker script and peripheral behavior. Avoid assumptions about integer widths, register side effects, timing, memory layout, endianness and interrupts. Do not use the classroom state machine as a safety controller.

## Course outline

1. First C program and the build process
2. Types, units and integer arithmetic
3. Conditions and Boolean logic
4. Loops, arrays and statistics
5. Functions, reusable conversions and tests
6. Bitwise operations and virtual registers
7. Pointers and passing a value by address
8. Structs, enums and sensor records
9. Fixed-size ring buffer
10. Capstone: sensor status state machine

---

## 01 — First C program and the build process

**Goal:** Compile and run a small portable application.

### Key concept

C is compiled into machine instructions. The preprocessor resolves includes and macros; the compiler checks syntax and types; the linker combines compiled objects and libraries. A hosted C program begins in main(). Embedded firmware often has device-specific startup code.

### Example: `lesson01_hello.c`

```c
#include <stdio.h>  // Declaration of printf() and puts()

int main(void)
{
    puts("CMEEE Embedded C");
    puts("First program");
    return 0;      // Success status returned to the host
}
```

### Try it

```sh
gcc -std=c11 -Wall -Wextra -Wpedantic lesson01_hello.c -o lesson01_hello
./lesson01_hello
```

**Expected result:** Two lines: CMEEE Embedded C, then First program.

**Practice challenge:** Add a third line with your name and compile again. Remove a semicolon temporarily to observe the compiler diagnostic.

---

## 02 — Types, units and integer arithmetic

**Goal:** Choose fixed-width types and scale simulated ADC readings.

### Key concept

The widths of native types can differ by target. stdint.h supplies exact-width types when supported, and inttypes.h supplies portable print-format macros. Integer division discards the fractional part. Promote before multiplication so an intermediate value does not overflow a smaller type.

### Example: `lesson02_types.c`

```c
#include <stdint.h>
#include <inttypes.h>
#include <stdio.h>

int main(void)
{
    const uint16_t adc = 512;           // Simulated 10-bit ADC reading
    const uint32_t reference_mv = 5000; // Nominal 5 V in millivolts

    // Multiply in 32-bit arithmetic; add half the divisor for rounding.
    uint32_t mv = ((uint32_t)adc * reference_mv + 511u) / 1023u;

    printf("ADC: %" PRIu16 "\n", adc);
    printf("Approx voltage: %" PRIu32 " mV\n", mv);
    return 0;
}
```

### Try it

```sh
gcc -std=c11 -Wall -Wextra -Wpedantic lesson02_types.c -o lesson02_types
./lesson02_types
```

**Expected result:** ADC: 512; approximate voltage: 2502 mV.

**Practice challenge:** Change adc to 0 and 1023; compare to 0 and 5000 mV. Why is rounding added before integer division?

---

## 03 — Conditions and Boolean logic

**Goal:** Classify readings using if, else if and Boolean conditions.

### Key concept

Use == for equality and = for assignment. Conditions can be combined with && (AND), || (OR) and ! (NOT). Order overlapping conditions from specific to general. Use bool from stdbool.h for two-state data.

### Example: `lesson03_conditions.c`

```c
#include <stdbool.h>
#include <stdio.h>

int main(void)
{
    int sample = 72;        // Simulated temperature, degrees C
    bool sensor_ok = true;

    // Invalid sensor readings take priority over temperature checks.
    if (!sensor_ok) {
        puts("SENSOR ERROR");
    } else if (sample >= 80) {
        puts("HIGH");
    } else if (sample >= 60) {
        puts("WARNING");
    } else {
        puts("NORMAL");
    }
    return 0;
}
```

### Try it

```sh
gcc -std=c11 -Wall -Wextra -Wpedantic lesson03_conditions.c -o lesson03_conditions
./lesson03_conditions
```

**Expected result:** WARNING.

**Practice challenge:** Test sample values 59, 60, 79, 80 and sensor_ok=false. Record the expected label for each.

---

## 04 — Loops, arrays and statistics

**Goal:** Process several ADC samples without out-of-bounds access.

### Key concept

Arrays use zero-based indexing. An array with N entries has valid indices 0 through N−1. sizeof(arr)/sizeof(arr[0]) gives the count only where arr is the actual array, not a function parameter that has decayed to a pointer.

### Example: `lesson04_arrays.c`

```c
#include <stddef.h>
#include <stdint.h>
#include <inttypes.h>
#include <stdio.h>

int main(void)
{
    const uint16_t samples[] = {100, 200, 300, 400, 500};
    const size_t count = sizeof(samples) / sizeof(samples[0]);
    uint32_t sum = 0; // Wider than each sample: safe for this fixed array

    for (size_t i = 0; i < count; ++i) {
        sum += samples[i];
    }

    printf("Average: %" PRIu32 "\n", sum / (uint32_t)count);
    return 0;
}
```

### Try it

```sh
gcc -std=c11 -Wall -Wextra -Wpedantic lesson04_arrays.c -o lesson04_arrays
./lesson04_arrays
```

**Expected result:** Average: 300.

**Practice challenge:** Add two samples and compute minimum and maximum using a loop. Initialize min/max from the first valid sample.

---

## 05 — Functions, reusable conversions and tests

**Goal:** Write a small function and test its boundaries.

### Key concept

A function name, parameter types and return type define an interface. Use const for inputs that should not change. Test boundary values, not just ordinary examples. A unit conversion or clamp can be written without depending on any hardware.

### Example: `lesson05_functions.c`

```c
#include <assert.h>
#include <stdint.h>
#include <inttypes.h>
#include <stdio.h>

static uint16_t clamp_adc(int32_t value)
{
    // A 10-bit ADC code must stay in the range 0..1023.
    if (value < 0) return 0;
    if (value > 1023) return 1023;
    return (uint16_t)value;
}

int main(void)
{
    assert(clamp_adc(-3) == 0);
    assert(clamp_adc(0) == 0);
    assert(clamp_adc(512) == 512);
    assert(clamp_adc(1023) == 1023);
    assert(clamp_adc(1500) == 1023);

    printf("Clamped: %" PRIu16 "\n", clamp_adc(1500));
    puts("All clamp tests passed.");
    return 0;
}
```

### Try it

```sh
gcc -std=c11 -Wall -Wextra -Wpedantic lesson05_functions.c -o lesson05_functions
./lesson05_functions
```

**Expected result:** Clamped: 1023; All clamp tests passed.

**Practice challenge:** Add the boundary tests −1 and 1024. Write a function converting a bounded 10-bit sample to integer percentage.

---

## 06 — Bitwise operations and virtual registers

**Goal:** Set, clear, toggle and read individual bits safely.

### Key concept

Embedded devices use bits to configure peripherals. Bitwise operators |, &, ^ and ~ differ from logical operators. A mask selects a bit; shifts are valid only within the operand width. This example is a simulated byte, not a real microcontroller register.

### Example: `lesson06_bitwise.c`

```c
#include <stdint.h>
#include <stdio.h>
#include <assert.h>

int main(void)
{
    uint8_t reg = 0;
    const uint8_t bit3 = (uint8_t)(1u << 3);

    reg |= bit3;                         // Set
    assert((reg & bit3) != 0);
    printf("Set: 0x%02X\n", (unsigned)reg);

    reg ^= bit3;                         // Toggle
    assert((reg & bit3) == 0);
    printf("Toggle: 0x%02X\n", (unsigned)reg);

    reg |= bit3;
    reg &= (uint8_t)~bit3;                // Clear, preserving all other bits
    assert(reg == 0);
    printf("Clear: 0x%02X\n", (unsigned)reg);
    return 0;
}
```

### Try it

```sh
gcc -std=c11 -Wall -Wextra -Wpedantic lesson06_bitwise.c -o lesson06_bitwise
./lesson06_bitwise
```

**Expected result:** Set: 0x08; Toggle: 0x00; Clear: 0x00.

**Practice challenge:** Set bits 0 and 7 with one mask. Clear bit 0 without changing bit 7. On actual devices, read-modify-write can have side effects; check the register specification.

---

## 07 — Pointers and passing a value by address

**Goal:** Modify a reading through a pointer while checking validity.

### Key concept

A pointer stores the address of an object. & obtains an address and * accesses the referenced object. Check a pointer before dereferencing it, and never assume a pointer points to a live object or an array of a given length. Arrays passed to functions need an explicit count.

### Example: `lesson07_pointers.c`

```c
#include <stdint.h>
#include <stdbool.h>
#include <stddef.h>
#include <inttypes.h>
#include <stdio.h>
#include <assert.h>

static bool apply_offset(uint16_t *value, int16_t offset)
{
    if (value == NULL) return false;

    // Use a wider signed type so negative offsets are handled correctly.
    int32_t adjusted = (int32_t)*value + offset;
    if (adjusted < 0 || adjusted > 1023) return false;

    *value = (uint16_t)adjusted;
    return true;
}

int main(void)
{
    uint16_t sample = 400;
    bool updated = apply_offset(&sample, -10);
    assert(updated);
    assert(sample == 390);
    printf("Adjusted ADC: %" PRIu16 "\n", sample);

    updated = apply_offset(&sample, -500);
    assert(!updated);
    updated = apply_offset(NULL, 10);
    assert(!updated);
    assert(sample == 390); // Failed update leaves original value intact
    return 0;
}
```

### Try it

```sh
gcc -std=c11 -Wall -Wextra -Wpedantic lesson07_pointers.c -o lesson07_pointers
./lesson07_pointers
```

**Expected result:** Adjusted ADC: 390; assertions pass.

**Practice challenge:** Test sample 1020 and offset +5. Write a function that takes an array pointer and count, and reports its maximum without reading beyond the count.

---

## 08 — Structs, enums and sensor records

**Goal:** Group related data and represent statuses without magic numbers.

### Key concept

A struct groups fields of different types; an enum names a finite set of categories. Use a function to convert the status to a human-readable label. Avoid assuming a struct’s exact byte layout when serializing it: padding and endianness may vary.

### Example: `lesson08_structs.c`

```c
#include <stdint.h>
#include <inttypes.h>
#include <stdio.h>

typedef enum { SENSOR_OK, SENSOR_ERROR } SensorStatus;

typedef struct {
    uint16_t adc;
    uint32_t timestamp_ms;
    SensorStatus status;
} SensorReading;

static const char *status_name(SensorStatus status)
{
    switch (status) {
    case SENSOR_OK: return "OK";
    case SENSOR_ERROR: return "ERROR";
    default: return "UNKNOWN";
    }
}

int main(void)
{
    SensorReading reading = { .adc = 512, .timestamp_ms = 1000,
                              .status = SENSOR_OK };
    printf("t=%" PRIu32 " ms ADC=%" PRIu16 " %s\n",
           reading.timestamp_ms, reading.adc, status_name(reading.status));
    return 0;
}
```

### Try it

```sh
gcc -std=c11 -Wall -Wextra -Wpedantic lesson08_structs.c -o lesson08_structs
./lesson08_structs
```

**Expected result:** t=1000 ms ADC=512 OK.

**Practice challenge:** Add a channel number and a second reading. Print both with a loop over an array of SensorReading records.

---

## 09 — Fixed-size ring buffer

**Goal:** Store recent samples without dynamic memory allocation.

### Key concept

Embedded programs often use bounded buffers. This ring stores the most recent four readings, using head as the next write index and count as the number of valid samples. Once full, new samples overwrite the oldest. The average does not depend on chronological order.

### Example: `lesson09_ring_buffer.c`

```c
#include <stdint.h>
#include <stddef.h>
#include <stdbool.h>
#include <inttypes.h>
#include <stdio.h>
#include <assert.h>

#define CAPACITY 4u

typedef struct {
    uint16_t values[CAPACITY];
    size_t head;
    size_t count;
} Ring;

static void push(Ring *r, uint16_t value)
{
    r->values[r->head] = value;
    r->head = (r->head + 1u) % CAPACITY;
    if (r->count < CAPACITY) ++r->count;
}

static bool mean(const Ring *r, uint32_t *result)
{
    if (r->count == 0 || result == NULL) return false;
    uint32_t sum = 0;
    // Valid entries are 0..count-1 until full; thereafter all are valid.
    for (size_t i = 0; i < r->count; ++i) sum += r->values[i];
    *result = sum / (uint32_t)r->count;
    return true;
}

int main(void)
{
    Ring r = {0};  // Zero-initialize data and indices
    uint32_t avg = 0;
    bool has_mean = mean(&r, &avg);
    assert(!has_mean);
    for (uint16_t i = 1; i <= 5; ++i) push(&r, i * 100u);
    has_mean = mean(&r, &avg);
    assert(has_mean);
    assert(avg == 350);
    printf("Recent mean: %" PRIu32 "\n", avg);
    return 0;
}
```

### Try it

```sh
gcc -std=c11 -Wall -Wextra -Wpedantic lesson09_ring_buffer.c -o lesson09_ring_buffer
./lesson09_ring_buffer
```

**Expected result:** Recent mean: 350 (200, 300, 400, 500).

**Practice challenge:** Change CAPACITY to 3 and adjust expected average for the latest three samples. Add a function to clear the ring.

---

## 10 — Capstone: sensor status state machine

**Goal:** Combine enums, thresholds, hysteresis and repeatable tests.

### Key concept

A finite-state machine has an explicit current state and transition rules. This classroom model classifies simulated ADC inputs into NORMAL, WARNING or ALERT. Rising warning threshold = 600, rising alert = 800; falling thresholds = 550 and 750. The hysteresis bands retain the previous status near boundaries. Inputs are synthetic, and output is text, not real safety hardware.

### Example: `lesson10_state_machine.c`

```c
#include <stdint.h>
#include <stddef.h>
#include <stdio.h>
#include <assert.h>

typedef enum { NORMAL, WARNING, ALERT } State;

static State next_state(State current, uint16_t sample)
{
    // Escalation takes priority at the highest threshold.
    if (sample >= 800) return ALERT;
    if (current == ALERT && sample > 750) return ALERT;
    if (sample >= 600) return WARNING;
    if (current == WARNING && sample > 550) return WARNING;
    if (current == ALERT && sample > 550) return WARNING;
    return NORMAL;
}

static const char *name(State state)
{
    switch (state) {
    case NORMAL: return "NORMAL";
    case WARNING: return "WARNING";
    case ALERT: return "ALERT";
    default: return "UNKNOWN";
    }
}

int main(void)
{
    const uint16_t input[] = {500, 650, 580, 850, 780, 740, 520};
    const State expected[] = {NORMAL, WARNING, WARNING, ALERT,
                              ALERT, WARNING, NORMAL};
    const size_t n = sizeof(input) / sizeof(input[0]);
    State state = NORMAL;

    for (size_t i = 0; i < n; ++i) {
        state = next_state(state, input[i]);
        assert(state == expected[i]); // Automatic transition test
        printf("%u -> %s\n", (unsigned)input[i], name(state));
    }
    puts("All state transition tests passed.");
    return 0;
}
```

### Try it

```sh
gcc -std=c11 -Wall -Wextra -Wpedantic lesson10_state_machine.c -o lesson10_state_machine
./lesson10_state_machine
```

**Expected result:** 500 NORMAL; 650 WARNING; 580 WARNING; 850 ALERT; 780 ALERT; 740 WARNING; 520 NORMAL; all tests pass.

**Practice challenge:** Add boundary-value tests for 550, 551, 599, 600, 749, 750, 751, 799 and 800 with three starting states. Draw the transition diagram and justify the expected state in each case.

---

## Knowledge check

1. What is the difference between compiling and linking?
2. Why cast to uint32_t before multiplying a 10-bit ADC code by 5000?
3. Why does `i <= count` risk invalid array access?
4. How do `|` and `||` differ?
5. What does `&sample` produce?
6. Why check for NULL and validate buffer lengths?
7. What benefit does an enum provide when implementing states?
8. What happens to the oldest ring-buffer reading once the buffer is full?
9. Why use separate rising and falling thresholds?
10. Does a successful desktop test prove a firmware application works on its hardware?

<details><summary>Answers</summary>

1. Compilation translates source into object instructions; linking resolves references to create an executable.
2. To ensure the intermediate arithmetic fits the chosen width before division.
3. Last valid index is count−1.
4. Bitwise OR changes individual bits; logical OR evaluates truth values.
5. The address of sample.
6. To avoid dereferencing an invalid pointer or accessing beyond allocated bounds.
7. It assigns meaningful names to a finite set of states.
8. It is overwritten on the next insertion.
9. Hysteresis avoids oscillation near a boundary.
10. No. The target requires its own build, timing/circuit tests and validation.

</details>

## Capstone assessment

Submit a state transition table, updated source, compiler output and test log. Include at least ten boundary cases and document how invalid input would be handled in a real application. Classroom examples have no safety certification.

## Next topics

Microcontroller toolchains, memory-mapped I/O, volatile, interrupts, timers, UART, I2C and SPI; bare-metal code; hardware debugging; unit testing with mocks; RTOS tasks and concurrency.

## References

- [GCC: C language dialect options](https://gcc.gnu.org/onlinedocs/gcc/C-Dialect-Options.html)
- [GCC: warning options](https://gcc.gnu.org/onlinedocs/gcc/Warning-Options.html)
- [GCC: supported C standards](https://gcc.gnu.org/onlinedocs/gcc/Standards.html)
- [GNU C language introduction and reference](https://www.gnu.org/software/c-intro-and-ref/manual/)

[Back to CMEEE](https://cmeee-oiu.github.io/)
