⚡ Electronics Basics — Foundational Circuit Projects

A collection of beginner-level electronics projects developed while exploring the fundamentals of analog and digital circuit design. These projects helped me understand essential concepts such as timing circuits, digital counters, and voltage regulation before transitioning toward microcontroller-based development (my current focus is Desk Buddy).

🔋 Mini 5V Power Supply Board

A compact regulated power supply circuit designed to convert a 9V DC input into a steady 5V output using a 7805 voltage regulator. It provides a reliable power source for basic electronic circuits and small embedded projects.

Components Used:

7805 Voltage Regulator
9V Battery
220Ω Resistor
LED
0.33µF and 0.1µF Capacitors
Input and Output Connectors

Applications:

Supplying power to Arduino and ESP32 boards
Providing a 5V source for small breadboard experiments
🚦 Traffic Light Controller (555 Timer + CD4017)

A simple automatic traffic signal circuit designed using basic digital ICs instead of a microcontroller. The NE555 timer operates in astable mode to produce clock pulses, which are supplied to the CD4017 decade counter. The counter activates the LEDs in a repeating sequence of Red → Yellow → Green, representing a basic traffic light system.

Components Used:

NE555 Timer IC
CD4017 Decade Counter
Red, Yellow, and Green LEDs
Resistors
Capacitors
Transistor for LED driving

Project Visualization:
(Add circuit diagram or simulation screenshot here)

🎲 Electronic Digital Dice (555 Timer + CD4017)

An electronic dice circuit that generates random-looking number selections through LED combinations. The NE555 timer continuously produces clock signals for the CD4017 decade counter, which cycles through different LED states. A push button is used to stop the counting process, displaying a number between 1 and 6, similar to rolling a traditional dice.

Components Used:

NE555 Timer IC
CD4017 Decade Counter
LEDs
Push Button
Resistors
Capacitors

Project Image:
(Add project or circuit simulation image here)

🛠️ Tools & Software

The following tools were used for circuit design, simulation, and practical testing:

KiCad
Tinkercad
Digital
