🔧 Project Overview

This circuit uses an Arduino UNO to control three 7-segment displays.
Each 7-segment display is driven directly from Arduino digital pins.
A push button is used as an input (for counting / increment / control logic).

🧠 Components Used

Arduino UNO (ATmega328P)

3 × Seven Segment Displays (Common Cathode)

Push Button

Connecting Wires

Ground (GND)

📟 Seven Segment Display Type

✔ Common Cathode

All cathode pins are connected to GND

Segment glows when Arduino pin = HIGH

This is confirmed because each display’s common pin is connected directly to ground.

🔌 Pin Connections (Explanation)
🔹 Segment Connections

Each 7-segment display has 8 pins:

a, b, c, d, e, f, g, dp

In this circuit:

Arduino digital pins are directly connected to segment pins

Same segment pins of different displays are not multiplexed
(each display uses separate Arduino pins)

👉 This is direct driving, not multiplexing.

🔹 Arduino Digital Pins Used

Digital pins D2 to D13 are used

Each segment gets one dedicated pin

Arduino outputs HIGH/LOW to form numbers (0–9)

🔹 Ground Connections

All common cathode pins → GND

Arduino GND → circuit ground

🔘 Push Button Working

One side → Arduino digital pin

Other side → GND

Used with internal pull-up resistor or external resistor

Button Logic:

Pressed → LOW

Released → HIGH

Used for:

Increment counter

Change displayed number

Reset or control logic

🔢 Display Working Principle

Each number is displayed by turning ON specific segments.

Example:

Number	Segments ON
0	a b c d e f
1	b c
2	a b d e g
3	a b c d g
8	a b c d e f g

Arduino sets:

HIGH → Segment ON
LOW  → Segment OFF

⚙️ Working of Entire Circuit (Step-by-Step)

Arduino powers ON

Pin modes set as OUTPUT for segments

Button pin set as INPUT_PULLUP

On button press:

Counter increases

Digits are split (hundreds, tens, units)

Corresponding segment pattern is sent to each display

Numbers appear on 3 displays

🧪 Simulation Software

✔ Proteus

Arduino UNO simulated

7-segment displays connected virtually

Real-time visual output

❌ Limitations of This Design

❌ High pin usage (3 displays × 7 pins = 21 pins)

❌ No multiplexing → not scalable

❌ No current-limiting resistors (unsafe in real hardware)
