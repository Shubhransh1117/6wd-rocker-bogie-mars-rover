# Option A: ElectroCraze 20D-BD Dual-Channel ESC Wiring

The **ElectroCraze 20D-BD** is a dual-channel brushed ESC rated at **20A continuous (45A peak)** per channel on 11V–17V (3S–4S LiPo), with an integrated **5V 100mA BEC** and built-in signal-loss failsafe.

## Parallel Motor Wiring (3 Left + 3 Right)
- **Left Bank (M1):** Connect `+` terminals of Front-Left, Mid-Left, and Rear-Left motors together to **ESC Motor A+**. Connect all three `-` terminals to **ESC Motor A-**.
- **Right Bank (M2):** Connect `+` terminals of Front-Right, Mid-Right, and Rear-Right motors together to **ESC Motor B+**. Connect all three `-` terminals to **ESC Motor B-**.
- Use **16 AWG silicone wire** for main bus lines and route coiled wires neatly through or along the PVC tubes (as shown in the build photo) so suspension articulation does not snag cables.

## Receiver & Power Connections
| ElectroCraze 20D Pin | Connects To | Notes |
| :--- | :--- | :--- |
| **B+ / B- (14 AWG)** | 3S LiPo Battery (11.1V–12.6V) | Add a 30A inline blade fuse and XT60 switch |
| **CH1 Signal (White/Yellow)** | RC Receiver CH1 (Aileron/Steering) | Check Mix/Mirror DIP switch or transmitter mix |
| **CH2 Signal (White/Yellow)** | RC Receiver CH2 (Elevator/Throttle) | Standard 1100–1900µs PWM (1500µs neutral) |
| **5V BEC (+ / -)** | RC Receiver VCC & GND | **Warning:** 100mA limit—do not power heavy servos from this BEC |
