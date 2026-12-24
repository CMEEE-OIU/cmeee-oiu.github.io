---
title: Arduino Basics — CMEEE
---

# Arduino Basics: from first sketch to a sensor project

**CMEEE Engineering Community · Omdurman Islamic University**

A practical, self-paced introductory course for students with no prior Arduino programming experience. All sketches use the Arduino UNO R3 (ATmega328P), the Arduino IDE 2, and the standard Arduino API. Other Arduino boards can behave differently; check their pinout, voltage and PWM support before adapting the examples.

**Duration:** approximately 10–15 hours (ten lessons of 45–90 minutes).  
**Prerequisites:** basic computer use; elementary voltage, current and resistance concepts are helpful but not required.  
**Sketch archive:** [Download all 10 Arduino sketches](arduino-basics-sketches.zip). Extract the ZIP and open each lesson's `.ino` file from its own matching folder. The code is also included within each lesson.

## Learning outcomes

- Select a board and port, verify and upload a sketch.
- Explain the purpose of setup(), loop(), variables, constants, decisions, arrays and functions.
- Wire and test LEDs, pushbuttons, a potentiometer and an LDR safely.
- Read analog inputs, use PWM and interpret Serial Monitor messages.
- Debounce switches, use millis() for independent tasks, and implement hysteresis.
- Assemble, calibrate and test a small light-sensing project.

## Equipment

| Component | Quantity |
|---|---:|
| Arduino UNO R3 or compatible ATmega328P UNO | 1 |
| USB data cable suitable for the board | 1 |
| Solderless breadboard | 1 |
| Male-to-male jumper wires | 15–20 |
| Standard LEDs (assorted colours) | 3–4 |
| 330 Ω resistors (1/4 W is sufficient) | 4 |
| 10 kΩ resistors | 2 |
| 10 kΩ linear potentiometer | 1 |
| Momentary pushbutton | 1 |
| LDR (photoresistor) | 1 |
| Multimeter (optional, useful for debugging) | 1 |

## Before connecting anything

- Use USB as the board supply. Disconnect USB before changing wiring.
- Never connect mains electricity, automotive voltage, a battery above the input rating, or an external voltage source directly to an I/O pin.
- For this course, keep every signal between GND and the UNO's 5 V supply. Breadboard rails may be split in the middle; check continuity and use a common GND.
- Use a separate 330 Ω resistor in series with each LED. For a typical red LED with about 2 V forward drop, (5 − 2) / 330 ≈ 9 mA. Do not short an output pin to 5 V or GND; do not connect motors, solenoids, heaters or relays directly to I/O pins.
- Pin labels matter: A0–A5 are analog inputs, D0–D13 are digital I/O, and the ~ marks identify PWM-capable pins. The classic UNO R3 has 14 digital I/O pins, six analog inputs and six PWM-capable outputs.
- LED polarity: the longer leg is usually the anode, and the shorter leg or flat edge is usually the cathode. Check the actual component before connecting it.

## Install and use Arduino IDE 2

1. Download Arduino IDE 2 from the [official Arduino software page](https://www.arduino.cc/en/software/).
2. Connect the board using a USB data cable (a charge-only cable will not work).
3. Select **Arduino Uno** as the board and select the detected USB serial port. If prompted, install the Arduino AVR Boards package using Boards Manager.
4. Create a new sketch, paste one full example, and save it in a folder whose name matches its .ino filename.
5. Click **Verify** to check compilation; click **Upload** to flash the board.
6. Open **Serial Monitor** for lessons that print data; select the baud rate in the code (9600).

Always try one lesson at a time. Do not paste all ten programs into the same sketch; each contains its own setup() and loop().

## Course outline

- 01 — First sketch: blink an LED
- 02 — Variables, data types and Serial Monitor
- 03 — Digital input: button-controlled LED
- 04 — Switch bounce and one-press toggle
- 05 — Analog inputs and the potentiometer
- 06 — PWM and LED brightness
- 07 — Arrays, loops and reusable functions
- 08 — Non-blocking timing with millis()
- 09 — LDR light sensing and threshold logic
- 10 — Capstone: adjustable light-level alarm

---

## 01 — First sketch: blink an LED

**Goal:** Upload your first program and distinguish setup from loop.

**Parts:** Arduino UNO R3, USB data cable. No external circuit needed.

### Wiring

Use the onboard LED marked L. Plug the board into a computer using a USB data cable.

### Key concept

The Arduino runtime calls `setup()` once after reset and then calls `loop()` repeatedly. A digital output can be HIGH (near 5 V on an UNO R3) or LOW (near 0 V). `delay()` waits in milliseconds. Constants make timing easy to change.

### Sketch: `Lesson01_Blink.ino`

```cpp
/*
  CMEEE Arduino Basics | Lesson 01: Blink
  Board: Arduino UNO R3
  Hardware: onboard LED (no breadboard required).
*/
const unsigned long ON_MS = 500;   // Half a second
const unsigned long OFF_MS = 500;

void setup() {
  // LED_BUILTIN is defined by the selected board.
  pinMode(LED_BUILTIN, OUTPUT);
}

void loop() {
  digitalWrite(LED_BUILTIN, HIGH);  // Turn the onboard LED on
  delay(ON_MS);                    // Wait before the next instruction

  digitalWrite(LED_BUILTIN, LOW);   // Turn the LED off
  delay(OFF_MS);
  // The Arduino runtime calls loop() again.
}
```

### Expected result

The L LED turns on for 0.5 seconds and off for 0.5 seconds, repeating about once per second.

### Practice challenge

Change ON_MS to 100 and OFF_MS to 900. Predict the duty cycle before uploading. Why does the total period remain 1 second?

---

## 02 — Variables, data types and Serial Monitor

**Goal:** Store values, perform arithmetic, and inspect program output.

**Parts:** Arduino UNO R3, USB data cable.

### Wiring

No external circuit. Open the Serial Monitor in the IDE and choose 9600 baud.

### Key concept

Use `const` for values that should not change, `int` for whole numbers, `bool` for true/false, `float` for approximate decimal values, and `unsigned long` for long timing values. On an UNO R3, int is 16-bit and unsigned long is 32-bit. The Serial Monitor is a useful debugging channel. Do not use D0/D1 for external devices while using USB serial.

### Sketch: `Lesson02_SerialCounter.ino`

```cpp
/*
  CMEEE Arduino Basics | Lesson 02: Serial counter
  Open Serial Monitor at 9600 baud.
*/
const int STEP = 2;      // Number added each cycle
int count = 0;          // Variable whose value changes
const int LIMIT = 10;   // Reset point

void setup() {
  Serial.begin(9600);   // Configure the serial link
  Serial.println("CMEEE: counter started");
}

void loop() {
  Serial.print("Count = "); // print() stays on the current line
  Serial.println(count);    // println() ends the line

  count = count + STEP;     // Store the result back in count

  if (count > LIMIT) {      // A decision: has the count exceeded LIMIT?
    count = 0;
  }

  delay(1000);              // Send a new line each second
}
```

### Expected result

The Serial Monitor prints 0, 2, 4, 6, 8, 10, then repeats. If output is garbled, check its baud rate.

### Practice challenge

Change the program to count from 5 down to 0, then repeat. Hint: use a negative step or subtract 1 and change the comparison.

---

## 03 — Digital input: button-controlled LED

**Goal:** Read a pushbutton with an internal pull-up and use a conditional.

**Parts:** 1 pushbutton, 1 LED, 1 × 330 Ω resistor, breadboard and jumper wires.

### Wiring

| Component | Connection |
|---|---|
| Pushbutton, terminal 1 | D2 |
| Pushbutton, opposite terminal | GND |
| LED anode (+, usually longer leg) | D8 through a 330 Ω series resistor |
| LED cathode (−, usually shorter leg or flat edge) | GND |

Place a four-leg tactile button across the breadboard centre gap; the legs on each same side may already be connected internally. Check its pin layout.

```text
D8 ── 330 Ω ── LED (anode → cathode) ── GND
D2 ─────────── pushbutton ───────────── GND
```

### Key concept

An unconnected input can change randomly. `INPUT_PULLUP` enables an internal resistor so the released button reads HIGH. Pressing the button connects the input to ground, so it reads LOW (active-low). This is safe because D2 is configured as an input.

### Sketch: `Lesson03_ButtonLED.ino`

```cpp
/*
  CMEEE Arduino Basics | Lesson 03: Button-controlled LED
  Button: D2 to GND. LED: D8 -> 330 ohm -> LED -> GND.
*/
const uint8_t BUTTON_PIN = 2;
const uint8_t LED_PIN = 8;

void setup() {
  pinMode(BUTTON_PIN, INPUT_PULLUP);
  pinMode(LED_PIN, OUTPUT);
  digitalWrite(LED_PIN, LOW);   // Start with the LED off
}

void loop() {
  // With a pull-up, LOW means the user is pressing the button.
  bool pressed = (digitalRead(BUTTON_PIN) == LOW);

  if (pressed) {
    digitalWrite(LED_PIN, HIGH);
  } else {
    digitalWrite(LED_PIN, LOW);
  }
}
```

### Expected result

The external LED turns on while the button is held and turns off when released.

### Practice challenge

Invert the behavior: LED on by default, off when pressed. Explain why the button reads LOW when pressed.

---

## 04 — Switch bounce and one-press toggle

**Goal:** Recognize changing inputs, detect a falling edge, and debounce a mechanical switch.

**Parts:** Same circuit as Lesson 03.

### Wiring

Keep the D2 button and D8 LED circuit unchanged.

### Key concept

Mechanical contacts can open and close several times during one press. A debounce filter accepts a new state only after it remains unchanged for 30 ms. Detect the transition from released to pressed rather than toggling whenever the input is LOW. `millis()` returns elapsed milliseconds; unsigned subtraction handles the counter wraparound.

### Sketch: `Lesson04_DebounceToggle.ino`

```cpp
/*
  CMEEE Arduino Basics | Lesson 04: Debounced LED toggle
  One button press changes the LED once; holding it does not repeat.
*/
const uint8_t BUTTON_PIN = 2;
const uint8_t LED_PIN = 8;
const unsigned long DEBOUNCE_MS = 30;

bool ledOn = false;
int lastRaw = HIGH;         // Last unfiltered button reading
int stableState = HIGH;     // Last accepted button state
unsigned long changedAt = 0;

void setup() {
  pinMode(BUTTON_PIN, INPUT_PULLUP);
  pinMode(LED_PIN, OUTPUT);
  digitalWrite(LED_PIN, LOW);

  // Initialize the filter from the actual pin state.
  lastRaw = digitalRead(BUTTON_PIN);
  stableState = lastRaw;
  changedAt = millis();
}

void loop() {
  const unsigned long now = millis();
  const int raw = digitalRead(BUTTON_PIN);

  // Restart the stability timer whenever the input changes.
  if (raw != lastRaw) {
    lastRaw = raw;
    changedAt = now;
  }

  // Accept only a state that has stayed unchanged for long enough.
  if ((now - changedAt >= DEBOUNCE_MS) && (raw != stableState)) {
    const int previous = stableState;
    stableState = raw;

    // Falling edge: released (HIGH) to pressed (LOW).
    if (previous == HIGH && stableState == LOW) {
      ledOn = !ledOn;
      digitalWrite(LED_PIN, ledOn ? HIGH : LOW);
    }
  }
}
```

### Expected result

Press once: LED remains on. Press again: LED remains off. Hold the button: the LED should change only once.

### Practice challenge

Try 5 ms and 100 ms debounce intervals. Compare missed short presses or accidental multiple toggles. Return to 30 ms for normal use.

---

## 05 — Analog inputs and the potentiometer

**Goal:** Read an analog voltage and convert an ADC result into an approximate voltage.

**Parts:** 1 × 10 kΩ linear potentiometer, 3 jumper wires, breadboard.

### Wiring

| Potentiometer pin | Arduino UNO |
|---|---|
| One outer terminal | 5V |
| Middle terminal (wiper) | A0 |
| Other outer terminal | GND |

```text
5V ───[ potentiometer ]─── GND
              │
              └────────── A0 (wiper)
```

### Key concept

The UNO R3 has a 10-bit ADC, producing 1024 possible codes from 0 to 1023. The default reference is nominally 5 V. Multiply the code by 5.0/1023 for an approximate voltage display. The actual reference may differ from 5 V, so this is not a calibrated voltmeter.

### Sketch: `Lesson05_AnalogRead.ino`

```cpp
/*
  CMEEE Arduino Basics | Lesson 05: Read a potentiometer
  Serial Monitor: 9600 baud.
*/
const uint8_t POT_PIN = A0;
const float REF_VOLTS = 5.0f;   // Nominal reference; measure for calibration

void setup() {
  Serial.begin(9600);
}

void loop() {
  const int raw = analogRead(POT_PIN);  // UNO R3: 0 to 1023
  const float volts = raw * (REF_VOLTS / 1023.0f);

  Serial.print("ADC=");
  Serial.print(raw);
  Serial.print("  Approx V=");
  Serial.println(volts, 2);           // Two decimal places

  delay(200);                         // Five readings per second
}
```

### Expected result

Rotate the knob. Near one end the ADC reading approaches 0, at the middle roughly 512, and near the other end 1023. Real readings can vary by a few counts.

### Practice challenge

Report the raw ADC code and displayed voltage at three knob positions. Explain why the displayed voltage is approximate.

---

## 06 — PWM and LED brightness

**Goal:** Convert an analog input into an 8-bit PWM duty cycle.

**Parts:** 10 kΩ potentiometer, LED, 330 Ω resistor, breadboard and wires.

### Wiring

Keep the potentiometer connected to 5V, A0 and GND as in Lesson 05. Connect D9 → 330 Ω → LED anode; LED cathode → GND. D9 is marked ~ on UNO R3.

### Key concept

PWM switches an output on and off quickly. A larger fraction of time on gives a brighter LED. On UNO R3, `analogWrite()` accepts values 0–255 on PWM-capable pins (D3, D5, D6, D9, D10, D11). It does not generate a true continuously variable analog voltage. `map()` returns a long integer.

### Sketch: `Lesson06_PWM.ino`

```cpp
/*
  CMEEE Arduino Basics | Lesson 06: Potentiometer LED dimmer
  Potentiometer wiper -> A0, external LED -> D9 through 330 ohm.
*/
const uint8_t POT_PIN = A0;
const uint8_t PWM_PIN = 9;

void setup() {
  pinMode(PWM_PIN, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  const int raw = analogRead(POT_PIN);

  // Convert ADC scale (0-1023) to PWM scale (0-255).
  const int duty = (int)map(raw, 0, 1023, 0, 255);
  analogWrite(PWM_PIN, duty);

  Serial.print("ADC=");
  Serial.print(raw);
  Serial.print(" PWM=");
  Serial.println(duty);

  delay(50);  // Update smoothly without flooding the Serial Monitor
}
```

### Expected result

The LED brightness changes as you turn the knob. PWM values 0, about 128 and 255 represent 0%, roughly 50% and 100% duty cycle. Perceived brightness is not linear.

### Practice challenge

Reverse the direction by swapping the output bounds in map(). At ADC 512, what PWM value do you expect?

---

## 07 — Arrays, loops and reusable functions

**Goal:** Control three LEDs using an array and a for loop.

**Parts:** 3 LEDs, 3 × 330 Ω resistors, breadboard and wires.

### Wiring

Connect one LED to each of D8, D9 and D10 through its own 330 Ω resistor. Connect each LED cathode to GND. Do not share one resistor between LEDs.

### Key concept

An array groups related values. Index 0 is the first element. A for loop can iterate over each item. A function packages a task so you do not duplicate instructions. This sequence uses blocking delay() for simplicity; later lessons remove that restriction.

### Sketch: `Lesson07_LEDSequence.ino`

```cpp
/*
  CMEEE Arduino Basics | Lesson 07: LED sequence
  Three external LEDs on D8, D9 and D10, each with its own resistor.
*/
const uint8_t LED_PINS[] = {8, 9, 10};
const uint8_t LED_COUNT = sizeof(LED_PINS) / sizeof(LED_PINS[0]);
const unsigned long STEP_MS = 300;

// Turn off every LED, then turn on the selected LED.
void showOnly(uint8_t index) {
  for (uint8_t i = 0; i < LED_COUNT; i++) {
    digitalWrite(LED_PINS[i], (i == index) ? HIGH : LOW);
  }
}

void setup() {
  // Configure every pin listed in the array.
  for (uint8_t i = 0; i < LED_COUNT; i++) {
    pinMode(LED_PINS[i], OUTPUT);
    digitalWrite(LED_PINS[i], LOW);
  }
}

void loop() {
  for (uint8_t i = 0; i < LED_COUNT; i++) {
    showOnly(i);
    delay(STEP_MS);
  }
}
```

### Expected result

Only one LED is lit at a time; the active LED moves from D8 to D9 to D10 and repeats.

### Practice challenge

Make the sequence run backwards using a signed int loop index. Add a fourth LED by updating LED_PINS and adding another resistor.

---

## 08 — Non-blocking timing with millis()

**Goal:** Run two independent activities in the same loop without long delays.

**Parts:** 1 pushbutton, 1 LED, 330 Ω resistor, breadboard and wires.

### Wiring

Use the D2-to-GND pushbutton and D8 external LED circuit from Lesson 03. The onboard L LED will blink separately.

### Key concept

`delay(500)` prevents the loop from checking new inputs for at least half a second. Instead, record the last time an action occurred and compare times every loop. The expression `now - last >= interval` is safe across unsigned millis() wraparound when checked regularly.

### Sketch: `Lesson08_MillisTasks.ino`

```cpp
/*
  CMEEE Arduino Basics | Lesson 08: Two tasks, no delay()
  Task 1: blink onboard LED every 500 ms.
  Task 2: continuously mirror the D2 button on the D8 LED.
*/
const uint8_t BUTTON_PIN = 2;
const uint8_t BUTTON_LED = 8;
const unsigned long BLINK_MS = 500;

unsigned long lastBlink = 0;
bool blinkOn = false;

void setup() {
  pinMode(LED_BUILTIN, OUTPUT);
  pinMode(BUTTON_LED, OUTPUT);
  pinMode(BUTTON_PIN, INPUT_PULLUP);

  digitalWrite(LED_BUILTIN, LOW);
  digitalWrite(BUTTON_LED, LOW);
  lastBlink = millis();
}

void loop() {
  const unsigned long now = millis();

  // Task 1: update the blink only when its interval has elapsed.
  if (now - lastBlink >= BLINK_MS) {
    lastBlink = now;
    blinkOn = !blinkOn;
    digitalWrite(LED_BUILTIN, blinkOn ? HIGH : LOW);
  }

  // Task 2: update the external LED on every pass.
  const bool pressed = (digitalRead(BUTTON_PIN) == LOW);
  digitalWrite(BUTTON_LED, pressed ? HIGH : LOW);

  // No blocking delay: loop() immediately checks both tasks again.
}
```

### Expected result

The onboard LED blinks while the external LED follows the pushbutton. Press the button at different points in the blink cycle; the button does not have to wait for the blink.

### Practice challenge

Add a second timer that prints the button status every 250 ms. Do not add delay().

---

## 09 — LDR light sensing and threshold logic

**Goal:** Build a voltage divider and use hysteresis to avoid flickering near a threshold.

**Parts:** 1 photoresistor (LDR), 1 × 10 kΩ resistor, 1 LED, 1 × 330 Ω resistor, wires.

### Wiring

| Connection | Wiring |
|---|---|
| Divider top | 5V → LDR |
| Divider midpoint | A0, between LDR and 10 kΩ resistor |
| Divider bottom | 10 kΩ → GND |
| Indicator | D8 → 330 Ω → LED anode; cathode → GND |

```text
5V ── LDR ──┬── 10 kΩ ── GND
            └── A0
D8 ── 330 Ω ── LED ───── GND
```

### Key concept

An LDR usually has lower resistance in brighter light. In this specific divider, more light produces a higher ADC reading. Set a lower threshold for turning on a darkness indicator and a higher threshold for turning it off. Two thresholds (hysteresis) prevent frequent toggling near the boundary. Values vary with the sensor and room conditions.

### Sketch: `Lesson09_LightSensor.ino`

```cpp
/*
  CMEEE Arduino Basics | Lesson 09: Darkness indicator
  Divider: 5V -> LDR -> A0 -> 10k resistor -> GND.
*/
const uint8_t LIGHT_PIN = A0;
const uint8_t LED_PIN = 8;

// Adjust these after observing the Serial Monitor in your room.
const int DARK_ON = 350;    // Switch on at or below this value
const int LIGHT_OFF = 450;  // Switch off at or above this value

bool dark = false;

void setup() {
  pinMode(LED_PIN, OUTPUT);
  digitalWrite(LED_PIN, LOW);
  Serial.begin(9600);
}

void loop() {
  const int light = analogRead(LIGHT_PIN);

  if (!dark && light <= DARK_ON) {
    dark = true;
  } else if (dark && light >= LIGHT_OFF) {
    dark = false;
  }
  // Between the thresholds retain the previous output state.
  digitalWrite(LED_PIN, dark ? HIGH : LOW);

  Serial.print("Light ADC=");
  Serial.print(light);
  Serial.print("  Status=");
  Serial.println(dark ? "DARK" : "BRIGHT");

  delay(100);
}
```

### Expected result

Cover the LDR with your hand; the reading should decrease and the LED should eventually turn on. Illuminate the LDR; the reading should rise and the LED should turn off. Adjust thresholds if the room is too dark or bright.

### Practice challenge

Record ADC readings in darkness and ordinary room light. Pick two thresholds between the measured values, with the on threshold below the off threshold.

---

## 10 — Capstone: adjustable light-level alarm

**Goal:** Combine two analog inputs, digital input, hysteresis, non-blocking timing, functions and debugging.

**Parts:** 1 LDR, 1 × 10 kΩ resistor, 1 × 10 kΩ potentiometer, 1 pushbutton, 1 LED, 1 × 330 Ω resistor, breadboard and wires.

### Wiring

| Input/output | Arduino wiring |
|---|---|
| LDR divider | 5V → LDR → A0 → 10 kΩ → GND |
| Potentiometer | Outer terminals 5V and GND; wiper to A1 |
| Test button | D2 to GND through button |
| Alarm indicator | D8 → 330 Ω → LED anode; cathode to GND |

Only one low-voltage LED is used as an alarm indicator. This is an educational prototype, not a certified safety or security device.

### Key concept

The knob selects a trip threshold. A lower measured light level triggers the alarm. A 25-count margin above the trip threshold clears it; limits on the threshold ensure that the reset value stays within the ADC range. The test button lights the LED temporarily without altering alarm state. Sample and report periodically without blocking other checks.

### Sketch: `Lesson10_LightAlarm.ino`

```cpp
/*
  CMEEE Arduino Basics | Lesson 10: Adjustable light alarm
  Board: UNO R3 | Serial Monitor: 9600 baud.
  A0: LDR divider. A1: potentiometer. D2: test button. D8: LED.
*/
const uint8_t LIGHT_PIN = A0;
const uint8_t POT_PIN = A1;
const uint8_t TEST_PIN = 2;
const uint8_t LED_PIN = 8;

const int HYSTERESIS = 25;
const unsigned long SAMPLE_MS = 100;
const unsigned long REPORT_MS = 500;

int light = 0;
int trip = 0;
bool alarm = false;
unsigned long lastSample = 0;
unsigned long lastReport = 0;

// Apply hysteresis: turn on at trip, and off only above trip + margin.
void updateAlarm() {
  light = analogRead(LIGHT_PIN);
  const int knob = analogRead(POT_PIN);

  // Keep trip away from the ADC endpoints so it can always clear.
  trip = (int)map(knob, 0, 1023, 50, 973);

  if (!alarm && light <= trip) {
    alarm = true;
  } else if (alarm && light >= trip + HYSTERESIS) {
    alarm = false;
  }
}

void setup() {
  pinMode(TEST_PIN, INPUT_PULLUP);
  pinMode(LED_PIN, OUTPUT);
  digitalWrite(LED_PIN, LOW);
  Serial.begin(9600);

  updateAlarm();    // Read the actual inputs before starting the timers
  lastSample = millis();
  lastReport = lastSample;
}

void loop() {
  const unsigned long now = millis();

  // Task 1: refresh sensor and threshold readings every 100 ms.
  if (now - lastSample >= SAMPLE_MS) {
    lastSample = now;
    updateAlarm();
  }

  // Task 2: test button is active-low; it does not change alarm memory.
  const bool testPressed = (digitalRead(TEST_PIN) == LOW);
  digitalWrite(LED_PIN, (alarm || testPressed) ? HIGH : LOW);

  // Task 3: report values every 500 ms for calibration/debugging.
  if (now - lastReport >= REPORT_MS) {
    lastReport = now;
    Serial.print("light=");
    Serial.print(light);
    Serial.print(" trip=");
    Serial.print(trip);
    Serial.print(" alarm=");
    Serial.println(alarm ? "ON" : "OFF");
  }
}
```

### Expected result

With light on the LDR, the indicator should be off for a suitable knob setting. Cover the sensor to trigger the LED. Restore light above trip + 25 to clear it. Press the test button in normal light: the LED lights only while pressed. Serial Monitor displays light, trip and alarm state.

### Practice challenge

Calibrate the knob so normal room light does not trigger the alarm, but covering the sensor does. Record a test table for bright, dark, borderline, button pressed and button released.

---

## Capstone test checklist

Record your actual readings and outcomes.

| Test | Expected behavior | Your result |
|---|---|---|
| Bright light, light reading above trip + 25 | Alarm clears, LED off | |
| LDR covered, light reading at or below trip | Alarm on, LED on | |
| Reading between trip and trip + 25 | Prior alarm state retained | |
| Test button pressed in bright light | LED on without changing alarm | |
| Test button released, alarm clear | LED off | |
| Rotate threshold potentiometer | Trip changes from about 50 to 973 | |
| Reset the board | Current sensor measurements are taken again | |

**Deliverables:** working prototype, wiring photo or diagram, your modified sketch, recorded test results, and a short note explaining one problem you encountered and how you solved it. Safety or security applications require independent engineering validation; this prototype is only a classroom exercise.

## Troubleshooting

| Symptom | Check |
|---|---|
| No serial port | Try a known USB data cable, another USB port and the correct board driver. |
| Sketch fails to compile | Read the first error, check semicolons, braces and the selected board. Use only one setup() and loop(). |
| Upload fails | Verify the correct board and port; close other serial applications. Avoid using D0/D1 for external circuitry. |
| Serial output unreadable | Match the Serial Monitor baud rate to Serial.begin(). |
| LED stays off | Check polarity, series resistor, pin number, wires and shared GND. |
| Button appears inverted | INPUT_PULLUP means pressed = LOW, released = HIGH. Check button orientation. |
| Analog value is unpredictable | Ensure the analog input is wired to the divider or wiper and GND is shared. An open analog input floats. |
| PWM brightness does not change | Check the pin has ~ marking; use a supported PWM pin and values 0–255. |
| Light alarm chatters | Choose suitable thresholds with hysteresis and ensure stable connections. |
| Board resets or overheats | Disconnect USB immediately and inspect for shorts or inappropriate loads before reconnecting. |

## Quick knowledge check

1. How many times does setup() execute after reset?
2. What value does a released INPUT_PULLUP button produce?
3. What is the approximate LED current for a 5 V output, 2 V red LED and 330 Ω resistor?
4. What is the UNO R3's default ADC code range?
5. At 50% PWM duty cycle, is the pin continuously at 2.5 V?
6. What is switch bounce, and how does the debounce timer address it?
7. Why does the Lesson 08 sketch use millis() instead of delay()?
8. With the Lesson 09 divider, does the reading increase or decrease in brighter light?
9. What problem does hysteresis solve?
10. Why should you avoid using pins D0/D1 while debugging over USB serial?

<details>
<summary>Answer key</summary>

1. Once, before loop() runs repeatedly.
2. HIGH; pressing it connects the pin to GND and produces LOW.
3. (5 − 2) / 330 ≈ 0.0091 A = 9.1 mA.
4. 0–1023 inclusive.
5. No. PWM alternates HIGH and LOW; it is not a true analog output.
6. Mechanical contacts can create several transitions; a stable-time filter accepts a new state only after the input stops changing for the selected interval.
7. It allows the loop to check button input and execute other tasks while waiting for the blink interval.
8. Increase: LDR resistance falls as light increases; the midpoint rises with this orientation.
9. It prevents rapid switching near a single threshold by requiring separate activation and reset levels.
10. These pins are used by the UNO's UART, so external hardware can interfere with uploads or serial communication.

</details>

## Where to learn next

After the capstone, explore interrupts, I2C sensors, SPI, UART communication, sensor calibration, finite-state machines, and external transistor or MOSFET driver circuits under appropriate supervision. Keep each new circuit low voltage and test its individual functions first.

## Official references

- [Arduino UNO R3 specifications and pinout](https://docs.arduino.cc/hardware/uno-rev3/)
- [Arduino UNO board anatomy](https://docs.arduino.cc/tutorials/uno-rev3/board-anatomy/)
- [Arduino IDE 2: verify and upload a sketch](https://docs.arduino.cc/software/ide-v2/tutorials/getting-started/ide-v2-uploading-a-sketch/)
- [Arduino API and function reference](https://docs.arduino.cc/learn/programming/reference)
- [Digital pin modes and internal pull-ups](https://docs.arduino.cc/language-reference/en/variables/constants/inputOutputPullup/)
- [Arduino language reference](https://docs.arduino.cc/language-reference/en/)

The sketches here were written for this course using the documented Arduino API. Course examples are educational; check component ratings and confirm behavior on your hardware.

[Back to CMEEE](https://cmeee-oiu.github.io/)


## Virtual learning companion: Robotics Lab

[Open the Arduino UNO in Robotics Lab](https://robotics-lab-app.vercel.app/#uno).

Robotics Lab provides interactive 3D models of eight controller boards. Rotate and zoom into the UNO to locate the microcontroller, USB connector, digital and analog headers, 5V and GND pins. Try the component-identification quiz and virtual assembly exercise. Its workbench also offers guided circuit missions and free wiring where those features are available.

Suggested activities for this course:

- Before Lesson 01, identify the microcontroller and USB connector.
- Before Lessons 03–06, locate D2, D8, D9, A0, GND and 5V; compare them with the official UNO pinout.
- Try the available LED and sensor missions, then build the lesson's actual circuit using the stated resistor values and wiring instructions.
- Take the component quiz and try the virtual assembly challenge as a review.

Use this resource for learning and planning. It does not replace the Arduino IDE, official documentation, or physical verification of your circuit. The workbench may be under development; feature availability can vary.
