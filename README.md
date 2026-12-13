# EchoBlueprint

**Alexa Devices Low-Level Design**

An object-oriented design in Java for a family of Amazon Alexa devices (Echo Show, Echo Dot, Amazon Echo) with different input, output and power modes.

## Business problem
Hardware product lines keep growing. Each new device mixes features differently (screen or no screen, battery or plug-in, voice or typing). If every device is coded as a one-off, each launch gets slower and buggier.

## The problem
Design classes that can:
- handle different input modes (voice, typing) and output modes (sound, display),
- handle different power modes (battery, plugged in),
- answer "what's my battery status?" correctly for each device: "X% charged" for battery devices, "plugged in" otherwise, shown or spoken depending on the device.

## The solution
- **Composition over inheritance:** each device is built from interchangeable `InputMode` (`VoiceInput`, `TypingInput`), `OutputMode` (`SoundOutput`, `DisplayOutput`) and `PowerMode` (`BatteryPower`, `PluggedInPower`) components.
- **Device hierarchy:** `Device` / `SmartDevice` / `AlexaDevice` with concrete `AmazonEcho`, `EchoDotDevice`, `EchoShow` and `IPadDevice` classes.
- **Polymorphic battery status:** each device delegates to its power mode for the message and to its output mode for how it's delivered.

![Class diagram](https://github.com/user-attachments/assets/7df546a4-b9d3-4f97-bfb3-664aa24622a5)

## Impact
- A new device is a new combination of existing parts, not new logic.
- New modes (for example solar power or gesture input) plug in without touching existing devices (Open/Closed Principle).
- Behavior is easy to unit test one component at a time.

## Tech stack
Java, object-oriented design (SOLID, Strategy-style composition)

## How to run
```bash
javac *.java
java Main
```
