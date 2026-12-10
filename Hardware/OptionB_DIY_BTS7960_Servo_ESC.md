# Option B: DIY 43A Brushed ESC (BTS7960 + Servo PCB)

By replacing a micro servo's small H-bridge output with a **BTS7960 43A half-bridge driver**, you get a high-current bidirectional RC ESC with proportional speed control and zero coding.

## Step 1: Prepare the Salvaged Servo PCB
1. Open an SG90/MG90S servo and desolder the tiny DC motor and the 3-wire potentiometer.
2. **Lock the Neutral Point:** Solder two matched **10kΩ (or 4.7kΩ) resistors** in series across the outer potentiometer pads (`VCC` and `GND`), and connect their center junction to the middle wiper pad. This simulates a permanently centered potentiometer (1500µs neutral).
   - *Alternative:* Keep the potentiometer wired, power on the RC transmitter at center stick, adjust the pot until motor output stops, and glue it in place.
3. Solder two signal wires to the servo PCB's original **Motor+** and **Motor-** pads. These outputs now generate directional PWM signals!

## Step 2: Wire Servo PCB to BTS7960 Module
Repeat this circuit twice (once for the Left 3 motors, once for the Right 3 motors):

| Source Pin | BTS7960 Pin | Function |
| :--- | :--- | :--- |
| **Servo PCB Motor Out A** | `RPWM` | Forward PWM drive signal |
| **Servo PCB Motor Out B** | `LPWM` | Reverse PWM drive signal |
| **Regulated 5V (`7805`)** | `R_EN` + `L_EN` + `VCC` | Enables both half-bridges and powers `74HC244` buffer |
| **Common Ground** | `GND` (Pin 8) | Tie logic GND to battery negative at a single star point |
| **Battery + (12V)** | `B+` | High-current screw terminal (12–14 AWG wire) |
| **Battery - (GND)** | `B-` | High-current screw terminal (12–14 AWG wire) |
| **Parallel Motors (+ / -)** | `M+` / `M-` | Output to the 3 parallel motors on that side |

## Crucial Engineering Notes (Avoid Burning Boards!)
1. **Use a Linear `7805` Regulator (Not a Cheap Switching Buck):** High-frequency switching noise from cheap buck converters can damage the BTS7960's onboard `74HC244` logic buffer IC over extended runs. Use an **LM7805** with a `0.33µF` input cap and `0.1µF` output cap to feed `5V` to both the BTS7960 logic pins and the servo PCB.
2. **Isolate the Aluminum Heatsink:** On some BTS7960 clones, the heatsink screws or via holes sit very close to the MOSFET drain tabs (`M+`/`M-`). Verify with a multimeter in continuity mode that the heatsink is **not shorted** to `M+`, `M-`, or `B+` before powering up.
3. **Add Flyback / Decoupling Capacitors:** Solder a **1000µF 25V electrolytic capacitor** directly across `B+` and `B-` on each BTS7960 to absorb voltage spikes when reversing 3 motors simultaneously.
