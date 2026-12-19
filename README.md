# Circuit Bench

A small, browser-based electronics study tool for exploring three common ideas:

- **LED resistor:** estimate the ideal current-limiting resistance and the next E12 value.
- **Voltage divider:** see how two resistors set an unloaded output voltage.
- **PWM:** explore duty cycle, ideal average voltage, period, and on-time.

The diagrams and values update in the browser. This is an educational calculator, not a circuit simulator or a substitute for component datasheets, safe wiring, or instructor guidance. No hardware is connected.

## Run it

Open `index.html` directly, or serve this folder with any static web server. The project has no build step, dependencies, or external services.

## Notes

- The LED estimate assumes a constant forward voltage and a supply above that voltage.
- The voltage-divider calculation does not account for a load connected to the output.
- The PWM average assumes an ideal square wave switching between zero and the selected supply.
